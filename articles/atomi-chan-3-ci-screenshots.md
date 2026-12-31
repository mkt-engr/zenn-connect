---
title: "個人開発のGitHub Actionsを節約しつつ、PRに画面のスクショを自動で貼る"
emoji: "📸"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["GitHubActions", "Storybook", "Playwright", "CI", "Cloudflare"]
published: false
---

## はじめに

個人開発で非公開リポジトリを使っていると、GitHub Actions の無料枠が気になりませんか？

LINE に URL を送ると保存できる「あとで読む」アプリ「アトミちゃん」を個人開発しています。この記事では、CI を節約する工夫と、開発を楽にする仕組みをまとめます。アプリは、Next.js の書き方を Vite で動かす vinext で作り、Cloudflare Workers と D1 に載せています。コードは実際に使っているものを短くしています。

### この記事でわかること

- GitHub Actions の実行時間を減らす書き方
- PR の概要欄に、変わった部品のスクショを自動で貼る方法
- モックを減らした D1 のテストと、安全なデプロイ

## CI を節約する

GitHub Actions はジョブの時間を分単位で切り上げて数えます。そこで、ジョブの数と時間を減らしています。

### 4つの確認を1つのジョブで同時に動かす

lint、型チェック、テスト、ビルドは、ジョブを分けずに並列で動かします。

```bash
declare -A commands=(
  [lint]="pnpm run lint"
  [typecheck]="pnpm typecheck"
  [test]="pnpm test --run"
  [build]="pnpm run build"
)
declare -A pids
for name in "${!commands[@]}"; do
  ${commands[$name]} > "$RUNNER_TEMP/$name.log" 2>&1 &
  pids[$name]=$!
done
```

このあと `wait` で1つずつ結果を集め、失敗があればジョブを失敗にします。

### ほかにやっていること

- `paths` で、関係するファイルが変わったときだけ動かす
- Chromatic は週1回で、画面の変更がない週は何もしない
- スクショと Chromatic は3分で打ち切る

## PR にスクショを自動で貼る

PR で画面が変わると、変わった部品の Storybook の story を撮り、概要欄に貼ります。

まず、変わったファイルと同じフォルダに story があるかを調べます。なければ、依存のインストールもせずに終わります。

```bash
gh api --paginate "repos/$REPO/pulls/$PR/files" --jq '.[].filename' > "$RUNNER_TEMP/changed.txt"
found=false
while read -r dir; do
  if compgen -G "$dir/*.stories.tsx" > /dev/null; then found=true; fi
done < <(grep '^src/' "$RUNNER_TEMP/changed.txt" | grep -vE '\.(spec|test)\.' | xargs -rd '\n' dirname | sort -u)
echo "found=$found" >> "$GITHUB_OUTPUT"
```

撮るときの工夫は次のとおりです。

- スマホと PC の2つの幅で撮り、同じ見た目なら1枚にする
- 部品が描かれている範囲だけを切り抜く
- 画像は専用のブランチに置き、main には入れない
- Playwright はこのジョブの中だけで入れ、`package.json` には足さない

## テストとデプロイ

### D1 はモックしない

wrangler の `getPlatformProxy` でメモリ上のローカル D1 を用意し、本番と同じマイグレーションの SQL を流してテストします。外への通信だけを MSW で差し替えています。

```ts
const { getPlatformProxy } = await loadWrangler();
const platform = await getPlatformProxy<{ DB: D1Database }>({
  configPath: path.join(root, "wrangler.jsonc"),
  persist: false,
  remoteBindings: false,
});
```

### コードより先に DB を変える

デプロイでは、Worker を入れ替える前に D1 のマイグレーションを流します。失敗したらデプロイは止まります。

入れ替わるまでは古いコードが新しいテーブルを使うので、列の削除や名前の変更は2回に分けます。

### dev 環境を分ける

dev は Worker と D1 を本番と分け、許可した人だけが登録できます。main は週1回、金曜の夜に反映します。

### 依存の更新は Renovate に任せる

公開されたばかりの版は入れず、少なくとも1日待ちます。パッチとマイナーは自動でマージし、メジャーと Drizzle は手動で確認します。

## まとめ

- ジョブは増やさず、並列で動かす
- 重い作業は、必要かを調べてから始める
- 画面の確認は、PR を開くだけで済むようにする

【CI で試してやめたことや、これから直したいことを1〜2文】

:::message
この記事のアプリ「アトミちゃん」は無料で使えます。
https://atomi-chan.com/
:::
