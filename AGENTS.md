# TradeCourt — Agent instructions

## Mission
Build and verify a **local-first trading-decision review application**, not a signal provider. A user writes a price/stop/target hypothesis, asks subscribed AI websites to argue *for* and *against* using user-initiated copy/open, stores the manually pasted responses, then records a **paper-trade** outcome.

## Hard boundaries
- **No LLM API keys, billing APIs, session-cookie reuse, browser automation of ChatGPT/Claude/Gemini/Grok, credential scraping or unauthorized subscription automation.** Only copy text, open official websites and paste the response back.
- **No order placement, broker integration, live inventory/finance writes, guarantees of returns or auto-trading** in the MVP. Never label paper data as real executions.
- Never fabricate candles, market prices, AI assessments or test results. All sample data must be clearly labeled synthetic.
- Do not deploy the API publicly. There is no authentication yet. Wrangler must run locally only. Add auth, isolation and deployment safeguards as a separate, reviewed milestone.
- Public MIT-licensed repository: do not commit secrets, user trade journals, CSVs, screenshots, private prompts, tokens, .env files or local D1 state.
- No new GitHub Actions workflows by default: control CI usage/cost. Run local tests.
- No unnecessary infra (Containers, Queues, R2, cron jobs, paid market feeds) for MVP.

## Architecture
- pnpm monorepo: `apps/web` Preact/Vite (native `preact` + `preact/hooks`, no compat layer; use `onInput` for text inputs); `apps/api` Hono Cloudflare Worker and local D1; `packages/core` Zod schemas, deterministic R:R math and prompt generation.
- API owns persistence; never let UI read/write D1 directly. Use typed DTOs and validated inputs.
- D1 migrations are additive and versioned in `apps/api/migrations`. Local migrations first. Use parameterized queries.
- Port contracts: web `127.0.0.1:5173`, Worker `127.0.0.1:8787`, Vite proxies `/api`.
- Initially USD/JPY only, LONG/SHORT and 1h/4h/1d; extend via explicit contracts. A scenario becomes an immutable snapshot after creation.
- Store AI responses **only after manual paste**, with provider and BULL/BEAR role metadata. An AI review is commentary, never verified market evidence.
- External market data: only the optional, user-initiated reference quote (`GET /api/quote/usdjpy`, made by the API, never by the browser, never on load/background/schedule). Label it with provider, date and "not real-time"; keep `QUOTE_PROVIDER=off` working; tests use `synthetic` (no network). No paid feeds or keys.
- i18n: every user-visible UI string goes through `t()` with keys in both `apps/web/src/i18n/ja.ts` and `en.ts` (type-checked). Core text generators take `Lang`. Docs and code comments are in English (README.ja.md is the Japanese overview).
- Level drafts are deterministic rules applied to the user's own past candles; the user always chooses the direction. Never generate buy/sell recommendations.
- An outcome is **user-entered paper data**, not an externally confirmed trade or broker fill. Keep this distinction in DB and UI.

## Verify before declaring complete
1. `corepack pnpm install` and `corepack pnpm db:migrate:local`.
2. `corepack pnpm test && corepack pnpm typecheck && corepack pnpm build`.
3. `corepack pnpm dev`; GET `/api/health`, create & list a synthetic scenario, generate both prompts, paste and persist a review, record a paper outcome, reload and verify persistence.
4. Check invalid stop/target, missing fields, missing ID, repeated outcome, and no external AI/broker call.
5. Report PASS/FAIL/NOT RUN with exact commands, environment, and evidence; no assumed success.

Shortcuts (macOS/Linux): `make verify` covers 1–2 plus the isolated browser E2E; `make start`, `make smoke`, `make e2e-dev`, `make stop` cover 3–4 against the running app. Run `make` for all targets.

## Change discipline
- Read README, docs/ARCHITECTURE.md, docs/ROADMAP.md first.
- Small cohesive PRs; note risks and verification. Don't silently widen scope into auto-execution or OAuth.
- Respect existing user work, no force pushes, no production deployments. Update documentation when contract or command changes.

## 課金暴走の防止（Denial of Wallet）

公開経路や従量課金処理を変更するときは、該当する項目を確認し、対象外の理由と未検証の範囲を記録する。

- 独自ドメイン、既定URL、プレビュー、オリジンで認証と制限が一致するか確認する。不要な公開経路と未使用の探索対象パスは入口で拒否する。単発のアクセスで共有IPを永久遮断しない。
- 静的配信では不要な動的処理を避ける。応答が同一と確認した公開コンテンツだけキャッシュキーを正規化する。署名、認証、検索、成果計測を壊さず、個人別応答を共有しない。
- 高コスト処理は実行前に利用者・テナント・全体の予算を原子的に確保する。残高不足や判定不能時は有料処理を開始しない。請求通知、CPU上限、IP制限だけで総額保証としない。
- CPU時間、入力サイズ、AI出力、同時実行、再試行、ジョブの連鎖に上限を設ける。重複配送を冪等に扱い、緊急停止中は再試行や定期実行からも課金処理を開始しない。
- 外部課金をモックし、上限直前・超過・並行実行・重複・停止と復旧をテストする。実データや秘密値をログに残さない。配備後の確認とコード上の確認を区別する。
