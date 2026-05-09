# Bay Bay Food

Buxoro Jondordagi fastfud yetkazib berish uchun mobil-friendly veb-ilova.

## Stack
- React 18 + Vite + TypeScript + TailwindCSS + shadcn/ui
- Supabase (auth + Postgres + RLS)
- Vercel Serverless (Telegram bildirishnomalar va parolni tiklash)

## Local dev
```bash
bun install
bun run dev
```

`.env` namunasi:
```
VITE_SUPABASE_URL=...
VITE_SUPABASE_PUBLISHABLE_KEY=...
VITE_SUPABASE_PROJECT_ID=...
```

## Database
Bir martalik SQL'ni Supabase SQL editorda ishga tushuring:
- `db/username_recovery.sql`

## Vercel deploy
1. GitHub'ga push qiling, Vercel'da "Import Project".
2. Framework: **Vite**. Build: `vite build`. Output: `dist`.
3. **Environment Variables** (Vercel sozlamalarida):
   - `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`
   - `SUPABASE_SERVICE_ROLE_KEY` — Supabase Dashboard → Project Settings → API → service_role
   - `TELEGRAM_BOT_TOKEN` — (default kodga zashitalangan, lekin env orqali qayta yozsa bo'ladi)
   - `TELEGRAM_CHAT_ID` — admin chat ID (buyurtmalar shu yerga keladi)

## Telegram
- `api/notify-telegram.js` — buyurtma va ro'yxatdan o'tish admin'ga yuboriladi.
- `api/auth/request-code.js` — foydalanuvchining shaxsiy TG chat ID'siga 6 xonali kod yuboradi.
- `api/auth/reset-with-code.js` — kodni tekshiradi va parolni yangilaydi.

## Parolni tiklash flow
1. Foydalanuvchi `/forgot-password`'da telefon/username/email kiritadi.
2. Server profil → telegram_chat_id'ni topadi va botdan kod yuboradi.
3. Foydalanuvchi kod + yangi parolni kiritadi → server tekshirib parolni yangilaydi.

> **Eslatma:** chat ID'ni olish uchun foydalanuvchi @userinfobot'ga `/start` yozadi.
