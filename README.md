# Repro: non-Latin-1 route group crashes with `InvalidCharacterError` (Next.js 16)

```
app/(안녕)/hello/page.tsx
```

- `npm install && npm run dev` → open http://localhost:3000/hello → **500**, `Error [InvalidCharacterError]: Invalid character`
- `npm run build` → prerender of `/hello` fails with the same error

Works on Next.js 15 (`npm i next@15` → 200 / build succeeds).
