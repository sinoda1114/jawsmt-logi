# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
## テストの絞り込み実行（Vitest）

- 作業中の確認は、影響を受けるテストだけに絞ってよい。
  - `npx vitest run --changed`: 未コミットの変更が影響するテスト
  - `npx vitest run --changed origin/HEAD`: 既定ブランチとの差分が影響するテスト
  - Vitest 5.1 以上のみ: `npx vitest run --since-last-run`（前回実行以降の変更と前回の失敗。実験的機能。4.x 以下では `Unknown option` で止まる）
- push 前・CI では絞らず全件を流す。
