# PDF → Excel Pro (Next.js + TypeScript, OCR) — No-logger TS Fix

- Hindari error TS pada `createWorker({ logger })` dengan memanggil `createWorker()` tanpa options.
- `pdfjs-dist` di-load via dynamic import agar bebas dari path legacy.

## Jalankan
1) `npm i`
2) `npm run dev`
3) http://localhost:3000

## Deploy
Import repo ke Vercel → `next build` → Deploy.
