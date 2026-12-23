# Bilasin 🧺

**Bilasin** adalah aplikasi web full-stack modern berbasis Next.js App Router yang dirancang untuk mengelola bisnis laundry secara cerdas, transparan, dan efisien. 

Sistem ini memiliki dua portal utama:
1. **Public Customer Tracking Portal**: Pelanggan dapat mencari status cucian menggunakan nomor resi unik tanpa perlu login, lengkap dengan estimasi sisa waktu pengerjaan dan status pembayaran.
2. **Admin Dashboard Portal**: Petugas outlet dapat mendaftarkan cucian baru, memperbarui antrean pengerjaan lewat papan antrean visual (Kanban), mengelola katalog harga layanan, meninjau laporan keuangan, dan mencetak nota struk fisik/digital (dilengkapi QR Code pelacakan).

---

## 🔑 Kredensial Default Administrator
- **Email**: `admin@bilasin.local`
- **Password**: `admin12345`

---

## 🛠️ Tech Stack & Arsitektur
- **Frontend/Backend**: Next.js 15 (React 19, App Router, Server Actions)
- **Database ORM**: Prisma ORM dengan PostgreSQL (Cloud SQL / Neon)
- **Styling**: Tailwind CSS v4 (Desain visual premium dengan tema Navy Dark dan Emerald)
- **Keamanan**: Autentikasi Admin terproteksi menggunakan Signed JWT HTTP-Only Cookies (via `jose`) di Edge Middleware
- **Algoritma Estimasi Antrean**: Perhitungan dinamis sisa durasi pengerjaan berdasarkan akumulasi beban kg antrean berjalan dan slot kerja mesin paralel maksimal.

---

## 💻 Panduan Instalasi Lokal

### 1. Prasyarat
- Node.js versi 18 ke atas
- PostgreSQL (aktif lokal atau cloud)

### 2. Langkah Penginstalan
1. Install seluruh dependensi:
   ```bash
   npm install --legacy-peer-deps
   ```
2. Buat berkas `.env` dari salinan `.env.example`:
   ```bash
   copy .env.example .env
   ```
3. Sesuaikan koneksi database `DATABASE_URL` di berkas `.env`. Contoh:
   ```env
   DATABASE_URL="postgresql://postgres:postgres@localhost:5432/bilasin"
   JWT_SECRET="ganti_dengan_kode_rahasia_jwt_minimal_32_karakter"
   APP_URL="http://localhost:3000"
   ```
4. Jalankan sinkronisasi skema database Prisma:
   ```bash
   npx prisma db push
   ```
5. Isi database dengan data admin awal & contoh data transaksi:
   ```bash
   npm run db:seed
   ```
6. Jalankan server pengembangan lokal:
   ```bash
   npm run dev
   ```
7. Buka [http://localhost:3000](http://localhost:3500).

---
