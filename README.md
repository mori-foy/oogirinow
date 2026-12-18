<div align="center">

<img src="public/logo_oogirinow.png" alt="大喜利なう。" width="360" />

### 1日1つのお題に、5分で答える — 大喜利SNS

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore-orange?logo=firebase)](https://firebase.google.com)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)](https://oogirinow-alpha.vercel.app)

**[→ アプリを開く](https://oogirinow-alpha.vercel.app)**

<img src="docs/screenshot.png" alt="お題への回答画面" width="480" />

</div>

---

## コンセプト

[川柳なう。](https://github.com/mori-foy/senryunow) の仕組みを、**大喜利**に置き換えたスピンオフです。
毎日ひとつのお題が出て、開いた瞬間から5分のカウントダウンが始まります。
考えすぎずに出した一言を、みんなで笑い合う SNS です。

## 遊び方

```
1. アプリを開く（Googleでログイン）
         ↓
2. 今日のお題を見て、5分以内に回答する
         ↓
3. 投稿すると、みんなの回答が見られるようになる
         ↓
4. スタンプや「赤ペン」コメントでリアクション
```

## 主な機能

| 機能 | 説明 |
|------|------|
| **5分カウントダウン** | 時計回りに減るリングとデジタル看板で残り時間を表示 |
| **投稿するまで見られないフィード** | 自分が答えるまで、他の人の回答はぼかして隠す |
| **スタンプ** | 💯 😂 🔥 などで回答にリアクション |
| **赤ペンコメント** | 回答に赤ペンでツッコミを入れ、返信もできる |
| **プロフィール** | 過去の回答の一覧と、お気に入りの回答のピン留め |
| **アプリ内ブラウザ対策** | LINE や Instagram から開いた場合は、Safari / Chrome で開き直すよう案内 |

## 技術スタック

| 領域 | 技術 |
|------|------|
| フレームワーク | Next.js 16 (App Router) |
| UI | React 19 / Tailwind CSS v4 |
| 言語 | TypeScript |
| バックエンド | Firebase (Firestore + Google Auth) |
| 状態管理 | Zustand |
| ホスティング | Vercel |

## ローカルでの起動

```bash
npm install
npm run dev
```

`.env.local` に Firebase の設定を書いてください。

```env
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=...
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
```

## 仕様メモ

- 1日の区切りは **日本時間 15:00**（前日 15:00 〜 当日 14:59 が同じ「今日」）
- お題は試作段階のため、いまは固定の1件（`data/odai.ts`）

---

<div align="center">

個人開発（自主制作） / 2026.7
`#UI/UXデザイン` `#SNS` `#大喜利`

</div>
