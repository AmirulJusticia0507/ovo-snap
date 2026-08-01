# OVO SNAP Integration SDK (Fullstack MERN + Flutter)

Repositori ini berisi implementasi lengkap integrasi API **OVO SNAP** berdasarkan standar **Bank Indonesia API Service National (BI SNAP)**. 

Sistem ini dibangun dengan arsitektur multi-platform:
- **Backend API Gateway**: Node.js & Express.js
- **Database Layer**: MySQL (Auto Token Caching 14 Menit & Audit Logs)
- **Web Dashboard**: React.js + Tailwind CSS
- **Mobile Client App**: Flutter (4 Modul Utama)

---

## 📌 Daftar Isi
- [Arsitektur Sistem](#arsitektur-sistem)
- [Fitur Utama](#fitur-utama)
- [Struktur Folder Proyek](#struktur-folder-proyek)
- [Prasyarat & Konfigurasi (.env)](#prasyarat--konfigurasi-env)
- [Setup Database MySQL](#setup-database-mysql)
- [Panduan Jalankan Aplikasi](#panduan-jalankan-aplikasi)
- [Lisensi](#lisensi)

---

## 🛡️ Arsitektur Sistem

┌─────────────────────────┐                 ┌─────────────────────────┐
│     FLUTTER MOBILE      │                 │    REACT.JS DASHBOARD   │
│  (Inquiry, Topup, Auth) │                 │  (Tailwind CSS UI)      │
└────────────┬────────────┘                 └────────────┬────────────┘
│                                           │
└───────────────────┬───────────────────────┘
│ HTTP API Requests
v
┌─────────────────────────────────────────────────────────────────────┐
│                         EXPRESS.JS BACKEND                          │
│  • Token B2B Manager (RSA-SHA256 Sign + MySQL Caching)              │
│  • Transaction Signature Generator (HMAC-SHA512)                     │
└──────────────┬───────────────────────────────┬──────────────────────┘
│                               │
v                               v
┌─────────────────────────────┐  ┌────────────────────────────────────┐
│       MYSQL DATABASE        │  │        OVO SNAP API GATEWAY        │
│ • ovo_tokens (Cache 14 min) │  │ • /access-token/b2b                │
│ • ovo_transactions (Audit)  │  │ • /emoney/account-inquiry          │
└─────────────────────────────┘  │ • /emoney/topup                    │
└────────────────────────────────────┘

---

## 🚀 Fitur Utama

1. **Auto B2B Token Management**: Penanganan otomatis B2B Access Token (RSA-SHA256) dengan *caching* 14 menit di MySQL.
2. **Dynamic HMAC-SHA512 Signature Generator**: Pembuatan tanda tangan digital transaksi sesuai rumus baku BI SNAP.
3. **Opsional Total Hit Endpoint**: Parameter `totalHit` (default = 1) untuk melakukan pengujian eksekusi berulang (*batch loop*).
4. **Responsive React + Tailwind Dashboard**: Monitoring audit log transaksi real-time dengan antarmuka bersih dan modern.
5. **Mobile Flutter App**: 4 Modul utama (Dashboard, Cek Inquiry, Top Up, Logout).

---

## 📂 Struktur Folder Proyek

```text
ovo-snap-fullstack/
├── backend/                  # Node.js & Express.js API
│   ├── config/               # Koneksi MySQL (mysql2/promise)
│   ├── keys/                 # RSA Keys (private_key.pem & public_key.pem)
│   ├── utils/                # Token Cache & Signature Helper
│   ├── controllers/          # Controller Inquiry, Topup & Audit Logs
│   └── server.js
├── frontend-dashboard/       # React.js + Tailwind CSS
│   ├── src/
│   │   ├── components/       # Table Logs, Cards, Navbar
│   │   ├── App.jsx
│   │   └── index.css         # Import Tailwind CSS Directives
│   ├── tailwind.config.js
│   └── package.json
└── mobile_app/               # Flutter Mobile App
    ├── lib/
    │   ├── screens/          # Dashboard, Inquiry, TopUp, Auth Screens
    │   ├── services/         # OvoService (HTTP Handler)
    │   └── main.dart