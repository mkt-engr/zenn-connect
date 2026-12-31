---
title: "個人開発アプリの使い勝手の工夫：LINEログイン・ダークモード・多言語対応"
emoji: "✨"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["React", "Nextjs", "LINE", "BetterAuth", "i18n"]
published: false
---

## はじめに

個人開発のアプリは、最初に触ったところでつまずくと、もう使ってもらえないかもしれません。

LINE に URL を送ると保存できる「あとで読む」アプリ「アトミちゃん」を個人開発しています。この記事では、画面と LINE の使い勝手の工夫をまとめます。アプリは、Next.js の書き方を Vite で動かす vinext で作り、Cloudflare Workers と D1 に載せています。

### この記事でわかること

- LINE ボットを返信だけで完結させる作り
- LINE ログインが別のブラウザで失敗する問題の避け方
- 読み込み中やエラーを、一覧の部分だけに出す方法
- ちらつかないダークモードと言語の切り替え

## LINE ボット

### 返信だけで完結させる

ボットは Reply API だけを使い、こちらから送るプッシュは使っていません。返信は通数の上限を使わないので、無料で続けやすいです。

Webhook は署名を確かめてから処理します。処理に失敗しても LINE には 200 を返し、再送されないようにしています。

### 最初の1件を迷わせない

友だち追加のあいさつに「試しに保存してみる」ボタンを置いています。

```ts
export const buildTryButton = (appUrl: string, label: string) => ({
  type: "button",
  style: "primary",
  color: COLORS.brand,
  height: "md",
  action: { type: "message", label, text: `${appUrl}/` },
});
```

`message` アクションなので、押すと利用者が URL を送ったことになり、そのまま保存されます。

### タイトルの取り方を分ける

- YouTube と TikTok は oEmbed
- そのほかのサイトは OGP
- X と Instagram は規約を守るため取りに行かず、保存日時をタイトルにする

OGP の取得で使う HTMLRewriter は、属性値の文字参照を元に戻しません。`&#x308a;` のようなタイトルが残るので、自分で戻しています。

同じ URL は二重に保存しません。ボタンの2回押しや、送り直しへの対策です。

## ログインのつまずきを減らす

### 自動ログインが別のブラウザに戻る

LINE の自動ログインでは、LINE アプリから端末の既定ブラウザに戻ります。既定でないブラウザでログインを始めると、戻り先にログイン開始時の Cookie がなく、`state_mismatch` になりました。

自動ログインは便利なので緑のボタンは残し、下に「このブラウザでログイン」を足しました。

```ts
const signIn = (additionalParams?: Record<string, string>) =>
  authClient.signIn.social({
    provider,
    callbackURL: window.location.pathname,
    additionalParams,
  });

// 「このブラウザでログイン」
signIn({ disable_auto_login: "true" });
```

ブラウザ名の判定はしていません。新しいブラウザが出るたびに直さなくて済むようにするためです。

### アプリ内ブラウザでは案内を出す

X や Instagram などのアプリ内ブラウザでは、ログインが通らないことがあります。こちらは User-Agent で見分けて、「ブラウザで開く」を案内しています。

## 画面

### 読み込み中とエラーは、一覧の部分だけ

ヘッダーは先に出して、一覧だけを `Suspense` と Error Boundary で囲みます。

```tsx
<ListErrorBoundary message={t("bookmarkListError")}>
  <Suspense fallback={<BookmarkListSkeleton />}>
    <MyBookmarks userId={session.user.id} share={share} />
  </Suspense>
</ListErrorBoundary>
```

`ListErrorBoundary` は、Next.js の `catchError` で作っています。失敗しても一覧の場所がやり直しボタンに変わるだけで、ほかの部分は使えます。

### 保存を待たずに画面へ反映する

ドラッグ、チェック、削除は、`useOptimistic` で先に画面を変えます。保存は `useActionState` に任せるので、続けて操作しても順番に処理されます。

```ts
const change = (next: Change) =>
  startTransition(() => {
    applyOptimistic(next);
    save({ change: next, isFirst: !isPending });
  });
```

保存に失敗すると、画面は元の状態に戻ります。

### 並び順は、動かした1件だけ更新する

各ブックマークに `position` を持たせ、100万ずつ間をあけます。並べ替えたら、上下の値の中間を、動かした項目だけに付けます。

```ts
if (above !== undefined && below !== undefined) return Math.floor((above + below) / 2);
```

間がなくなったときだけ、そのグループを振り直します。D1 はパラメータが100個までなので、ID は JSON にまとめて `json_each` で渡します。

## ダークモードはちらつかせない

選んだテーマは Cookie に保存し、サーバーで `<html>` に付けます。読み込んだ瞬間から正しい色になります。

```tsx
const theme = parseSavedTheme((await cookies()).get(THEME_COOKIE)?.value);

return <html lang={locale} data-theme={theme}>{/* ... */}</html>;
```

`data-theme` がなければ、CSS で OS の設定に従います。

切り替えるときは View Transitions API でふわっと変えます。

```ts
if (document.startViewTransition) document.startViewTransition(apply);
else apply();
```

メニューは popover とラジオボタンで作っていて、開閉も選択の状態もブラウザに任せています。

:::message
`cookieStore.set` の既定は `SameSite=Strict` です。ホーム画面に追加したアプリでテーマが残らないことがあり、これが原因と考えて `lax` にしています。
:::

## 多言語対応もちらつかせない

翻訳ライブラリは使わず、部品の隣に `messages.ja.ts` と `messages.en.ts` を置いています。日本語の形を元にした型を付けているので、キーの不足や差し込み名の間違いは型エラーになります。

```ts
export const en: Translation<typeof ja> = {
  x: "X post (saved {time})",
  instagram: "Instagram post (saved {time})",
};
```

言語の切り替えは Server Action で Cookie を書くだけです。ページ全体を読み込み直さず、文と画像だけが差し替わるので、ちらつきません。

LINE では、メニューで選んだ言語、なければ LINE アプリの言語で返します。

## まとめ

- 最初の1件は、ボタン1つで試せるようにする
- ログインは、失敗する場面を先に案内する
- 読み込み中とエラーは、影響する部分だけに出す
- テーマと言語は Cookie をサーバーで読むと、ちらつかない

【使い勝手でこだわったことや、使ってみての気づきを1〜2文】

## 参考

- [LINEログインをウェブアプリに組み込む](https://developers.line.biz/ja/docs/line-login/integrate-line-login/)

:::message
この記事のアプリ「アトミちゃん」は無料で使えます。
https://atomi-chan.com/
:::
