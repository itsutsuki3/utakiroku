# ウタキロク

Cloudflare Pages（utakiroku.pages.dev）から移行した静的サイトです。Cloudflare Workers の Static Assets として公開します。

- Workers: https://utakiroku.itsutsuki33.workers.dev/
- サブドメイン配下: https://sub.itsuki-campuslife.com/utakiroku/

## Cloudflare Workers で公開する

GitHub リポジトリを Cloudflare の Workers & Pages から接続し、Worker 名は `utakiroku`、Production branch は `main`、Deploy command は `npx wrangler deploy` を使います。`main` への push で自動デプロイされます。
