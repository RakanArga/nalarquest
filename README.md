<div align="center">
  <img width="102" height="50" alt="Icon" src="https://github.com/user-attachments/assets/25f03076-9f1f-4310-ba70-0f6209cb47e2" />



  <h1>Ruang Berbagi</h1>

  <p>
    Platform berbasis web untuk <strong>mentoring</strong> dan <strong>pertukaran keahlian (skill sharing)</strong> dengan sistem kesepakatan imbalan fleksibel (uang, jasa, atau tukar skill).
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16.4.6-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-19.3.0-149ECA?style=flat-square&logo=react&logoColor=white" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Prisma-6.19.3-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
    <img src="https://img.shields.io/badge/PostgreSQL-Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  </p>
</div>

---

## Tentang Proyek

**Ruang Berbagi** adalah aplikasi web *full-stack* yang dibangun sebagai proyek mata kuliah Rekayasa Perangkat Lunak (RPL). Platform ini mempertemukan pengguna untuk mempelajari keahlian baru, mendapatkan pengalaman mengajar, serta membangun relasi.

Platform ini mengusung model **peran ganda (*dual-role*)**: satu akun `User` dapat bertindak sebagai **Mentee** (pencari mentor / pemesan sesi) maupun **Mentor** (penyedia keahlian / penerima pesanan) tanpa perlu membuat dua akun terpisah.

---

---

## Tech Stack

- **Framework:** Next.js `16.4.6` (App Router) & React `19.3.0`
- **Bahasa:** TypeScript `5`
- **Styling:** Tailwind CSS `4`
- **Database & ORM:** PostgreSQL (Supabase) & Prisma `6.19.3`
- **Autentikasi & Keamanan:** `jose` (JWT `HS256`) & `bcryptjs`

---

## Struktur Proyek

```text
ruang-berbagi/
├── app/
│   ├── api/                 # Backend Route Handlers (Next.js App Router)
│   │   ├── catalog/         # Katalog & pencarian mentor
│   │   ├── login/           # Autentikasi masuk
│   │   ├── logout/          # Hapus sesi auth_token
│   │   ├── notifications/   # Pengingat jadwal (FR-09)
│   │   ├── profile/         # Ambil & perbarui profil (FR-07)
│   │   ├── register/        # Registrasi akun baru (FR-02)
│   │   ├── reports/         # Pelaporan masalah (FR-11)
│   │   ├── requests/        # Pemesanan & persetujuan (FR-04)
│   │   ├── reviews/         # Ulasan & profanity filter (FR-08)
│   │   ├── schedules/       # Slot jadwal & anti-bentrok (FR-04)
│   │   ├── sessions/        # Penyelesaian sesi & invoice (FR-10)
│   │   └── skills/          # CRUD kelas / skill
│   ├── buatkelas/           # Form pembuatan kelas baru
│   ├── dashboard/           # Dashboard utama pengguna
│   ├── editkelas/[skillId]/ # Edit & hapus kelas
│   ├── kelas/[skillId]/     # Detail kelas & ulasan
│   ├── login/               # Halaman login
│   ├── main/                # Landing page publik
│   ├── notifications/       # Halaman notifikasi pengingat
│   ├── pencarian/           # Halaman pencarian skill
│   ├── profil/              # Halaman profil pengguna
│   ├── report/              # Halaman pelaporan masalah
│   ├── sessions/            # Halaman sesi & invoice
│   └── signup/              # Halaman registrasi
├── lib/
│   ├── auth.ts              # Helper autentikasi & respons 401/403
│   ├── jwt.ts               # Utilitas sign & verify JWT
│   └── prisma.ts            # Singleton Prisma Client
├── prisma/
│   ├── migrations/          # Riwayat migrasi database
│   └── schema.prisma        # Definisi model & relasi database
├── public/                  # Aset statis & Logo.svg
├── middleware.ts            # Proteksi rute internal & redirect auth
└── PRD.md                   # Product Requirements Document
```

---

---

## Memulai (Getting Started)

### 1. Prasyarat
- **Node.js** versi 20+
- **npm**
- Database **PostgreSQL** (misalnya project [Supabase](https://supabase.com))

### 2. Instalasi

```bash
git clone <url-repository-anda>
cd ruang-berbagi
npm install
```

### 3. Konfigurasi Environment Variable

Buat file `.env` di root proyek dan isi variable berikut:

```env
DATABASE_URL="postgresql://postgres.<project-ref>:<password>@aws-0-<region>.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.<project-ref>:<password>@aws-0-<region>.pooler.supabase.com:5432/postgres"
JWT_SECRET="ganti-dengan-string-acak-yang-panjang-dan-aman"
```

### 4. Sinkronisasi Prisma & Database

```bash
npx prisma generate
npx prisma db push
```

### 5. Jalankan Server Pengembangan

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser Anda.

---

## Skrip yang Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server pengembangan Next.js. |
| `npm run build` | Membangun aplikasi untuk produksi. |
| `npm run start` | Menjalankan hasil build produksi. |
| `npm run lint` | Menjalankan pemeriksaan ESLint. |
| `npx tsc --noEmit` | Menjalankan pengecekan tipe TypeScript. |

---

## Dokumentasi Terkait

- [PRD.md](./PRD.md) — Spesifikasi kebutuhan fungsional, aturan bisnis, dan model data proyek.
- [AGENTS.md](./AGENTS.md) — Konteks arsitektur, batasan ruang lingkup, dan panduan pengembangan repositori.
