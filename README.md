# BukuBalik

**Buku Lama, Kesempatan Baru.** Marketplace buku kuliah bekas untuk mahasiswa Indonesia: jual, beli, dan tukar buku.

## Teknologi
TanStack Start (React 19 + Vite + TypeScript), Tailwind CSS 4, shadcn/ui, lucide-react, sonner. Deploy di Netlify.

## Menjalankan lokal
```bash
pnpm install
npm run dev   # http://localhost:3000
```

## Status
Seluruh UI dan alur sudah berfungsi dalam mode demo (data disimpan di browser). Lihat [PLAN.md](PLAN.md) untuk roadmap: database + RLS, autentikasi, penyimpanan foto, pesan, dasbor admin, dan monetisasi/QRIS.

## Supabase backend setup

See [`SUPABASE_SETUP.md`](./SUPABASE_SETUP.md) for project configuration, environment variables, the SQL migration, RLS/admin setup, and verification steps. Supabase credentials are intentionally not included in this repository.
