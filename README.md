# V2 / V3 LP Rebalance Evaluator

V2 LP、V3広め、V3狭めのAPRとリバランスコストを比較する単体HTMLです。

## Local preview

ブラウザで `index.html` を直接開けます。ローカルサーバーは不要です。

## Cloudflare Pages

### Git integration

Cloudflare Pagesでこのリポジトリを接続し、以下で設定します。

- Framework preset: None
- Build command: 空欄、または `exit 0`
- Build output directory: `.`

### Direct upload with Wrangler

Cloudflareにログイン済みの環境なら以下で直接アップロードできます。

```bash
pnpm dlx wrangler pages deploy . --project-name v2-v3-lp-rebalance-evaluator
```

Git連携で運用する場合は、Cloudflare側でGitHub/GitLabリポジトリを接続する方が自動デプロイに向いています。
