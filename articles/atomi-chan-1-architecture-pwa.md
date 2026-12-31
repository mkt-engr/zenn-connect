---
title: "LINEにURLを送る「あとで読む」アプリの構成とPWA対応（Cloudflare Workers）"
emoji: "🔖"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Cloudflare", "PWA", "Nextjs", "Hono", "ServiceWorker"]
published: false
---

## はじめに

「あとで読もう」と思ったページを、そのまま忘れてしまうことはありませんか？

自分は X、Instagram、TikTok、ブログ記事、YouTube など、あとで見たいものがいろいろありました。それを簡単にためておける仕組みが欲しくて、LINE に URL を送ると保存できる「アトミちゃん」を作りました。開発は Claude Code と一緒に進めています。

この記事は全3回の1回目で、全体の構成と PWA 対応をまとめます。

### この記事でわかること

- Cloudflare Workers と D1 で個人開発アプリを動かす構成
- PWA にして、スマホの共有メニューから保存する方法
- オフラインでも最後に見た一覧を出す方法
- Service Worker の navigation preload ではまったこと

### 主に利用したライブラリとそのバージョン

| ライブラリ   | バージョン |
| ------------ | ---------- |
| Next.js      | 16.5.3     |
| vinext       | 1.4.9      |
| React        | 19.3.1     |
| Hono         | 5.0.6      |
| Drizzle ORM  | 0.45.4     |
| Better Auth  | 1.7.32     |
| Tailwind CSS | 4.3.5      |

vinext は、Next.js の書き方のまま Vite でビルドして動かすためのものです。

## 作ったもの

- LINE に URL を送ると、タイトルを取って保存する
- ブラウザでは「読む前・読み中・読了」の3つに分けて整理する
- ホーム画面に追加して、スマホの共有メニューから送る

## 構成

```mermaid
flowchart LR
  LINE -->|URLを送る| Webhook["Hono: LINE Webhook"]
  Web["ブラウザ / PWA"] --> Pages["Server Components / Server Actions"]
  Web -->|共有メニュー| Share["Hono: 共有の受け口"]
  Webhook --> D1[(D1)]
  Pages --> D1
  Share --> D1
```

| 役割           | 使っているもの          |
| -------------- | ----------------------- |
| 実行環境       | Cloudflare Workers      |
| DB             | Cloudflare D1           |
| ログイン       | Better Auth（LINE、Google） |
| 入力の検証     | valibot                 |
| テスト・確認   | Vitest、MSW、Storybook  |

Web の一覧はサーバーコンポーネントで読み、保存・更新・削除は Server Actions にしています。API は、LINE の Webhook や共有メニューのように、外から呼ばれる入口が中心です。

### 運用費はドメイン代だけ

お金を払っているサービスは独自ドメインだけです。Workers と D1 は無料プランで動かしていて、LINE は返信しか使わないので通数もかかりません。

:::message
開発に使っている Claude Code の料金は別です。
:::

## PWA: 共有メニューから送る

ホーム画面に追加すると、スマホの共有メニューにアプリが出ます。マニフェストに `share_target` を書きます。

```ts
display: "standalone",
share_target: {
  action: "/api/share",
  method: "POST",
  enctype: "application/x-www-form-urlencoded",
  params: { title: "title", text: "text", url: "url" },
},
```

`display: "standalone"` がないと、Chrome はアプリとしてインストールせず、共有メニューにも出ません。

Android は URL を `url` ではなく `text` に入れて渡すことが多いです。そこで、`url` が別に来たときだけ本文に足しています。

```ts
const toSharedText = ({ title, text, url }) =>
  (text.includes(url) ? text : [text, url].filter(Boolean).join("\n")) || title;
```

受け口は、保存できてもできなくても 303 でトップに戻し、結果を画面で知らせます。

なお、Android の Brave はこのインストールに対応していないので、Chrome で追加します。

## オフラインでも、最後に見た一覧を出す

Service Worker は、ページや API の応答をキャッシュしません。電波がないときだけ、オフライン用のページを返します。

```js
async function openPage(request) {
  try {
    return await fetch(request);
  } catch {
    return fromCache(OFFLINE_URL);
  }
}
```

一覧は、ログイン中のトップに JSON として埋め込み、ブラウザ側で Cache API に保存しています。そのための API 呼び出しは増えません。ログインしていない状態でトップを開くと消します。

## はまったこと: navigation preload でログインが失敗する

最初は、ページを開くのが遅くならないように navigation preload を有効にしていました。すると、ログインの最後に `state_mismatch` のエラーが出るようになりました。

本番のログを見ると、同じ端末からコールバックがほぼ同時に2回届いていました。`/api/` はブラウザに任せて `respondWith` を呼んでいなかったため、先読みの分と合わせて2回取りに行っていたのです。ログインのコールバックは1回しか使えないので、2回目が失敗します。

直し方は、先読みをやめることです。

```js
await self.registration.navigationPreload?.disable();
```

設定は端末に残るので、`enable()` の行を消すだけでは直りません。`disable()` を呼ぶ必要があります。

## まとめ

- `share_target` を書くと、ネイティブアプリを作らずに共有メニューから保存できる
- オフラインは、画面に埋め込んだデータを保存するだけでも形になる
- navigation preload を使うなら、先読みの結果を使わないリクエストに注意する

【作ってみた感想や、次にやりたいことを1〜2文】

次の回は、画面と LINE の使い勝手の工夫をまとめます。

## 参考

- [Speed up service worker with navigation preloads](https://web.dev/navigation-preload/)

:::message
この記事のアプリ「アトミちゃん」は無料で使えます。
https://atomi-chan.com/
:::
