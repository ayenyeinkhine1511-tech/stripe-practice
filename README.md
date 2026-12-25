# stripe-practice

ログインした人が商品を購入でき、購入した人だけがプレミアムページを見られるWebアプリです。
Next.js・Supabase・Stripeの演習として作成しました。

**公開ページ：** https://stripe-practice-rho.vercel.app

> 支払いはStripeのサンドボックス（テスト環境）だけを使います。本物のカードは使えず、お金も動きません。

## できること

- メールアドレスとパスワードでの新規登録・ログイン・ログアウト
- ログインした人だけが見られる会員ページ（`/private`）
- Stripeの支払いページでの購入（1人1回）
- 購入した人だけが見られるプレミアムページ（`/premium`）

## 使った技術

| 技術 | 役割 |
|---|---|
| Next.js / React / TypeScript | アプリ本体 |
| Tailwind CSS | デザイン |
| Supabase | ログイン、購入記録の保存、Realtimeでの通知 |
| Stripe | 商品と価格の管理、支払いページ、Webhook |
| Vercel | 公開 |

## 購入の流れ

1. 「購入する」を押すと、アプリがStripeに支払いページを作ってもらう
2. Stripeのページで支払い、`/success` に戻る
3. StripeがWebhookで「支払い完了」をアプリに知らせる
4. アプリが署名を確かめて、Supabaseの `purchases` に記録する
5. Realtimeで画面に「購入が確認できました」と表示される
6. `/premium` が見られるようになる

## 安全のための工夫

- `/success` を開いただけでは購入済みにならない。署名を確かめたWebhookの記録だけを使う
- RLSにより、ログインした人は自分の購入記録を読むことしかできない
- Supabaseの Secret key は、Webhookの処理の中だけで使う
- 秘密の鍵は環境変数に入れ、GitHubには載せない

## 主なファイル

| ファイル | 内容 |
|---|---|
| `proxy.ts` | ログインしていない人をログイン画面へ移す |
| `app/actions.ts` | ログイン、新規登録、ログアウト、購入の処理 |
| `app/api/stripe/webhook/route.ts` | Stripeからの知らせを受け取り、購入を記録する |
| `app/success/` | 支払い後に購入を確認するページ |
| `app/premium/page.tsx` | プレミアムページ |
| `utils/` | SupabaseとStripeにつなぐ部品 |

## 自分のPCで動かす方法

1. パッケージを入れる

   ```
   npm install
   ```

2. いちばん上のフォルダに `.env.local` を作り、次の6つの値を入れる

   ```
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
   SUPABASE_SECRET_KEY=
   STRIPE_SECRET_KEY=
   STRIPE_PRICE_LOOKUP_KEY=premium
   STRIPE_WEBHOOK_SECRET=
   ```

3. 起動して http://localhost:3000 を開く

   ```
   npm run dev
   ```

Supabaseの `purchases` テーブルと、Stripeの商品（lookup key：`premium`）も必要です。
