# ⚡ Kudostack All-in-One Admin Hub

Aplikasi web full-stack (Node.js + Express) untuk manajemen servis/bisnis:
dashboard, proyek & foto before/after, kas keuangan, laporan PDF colorful,
tanda tangan digital, garansi, content planner medsos, template WhatsApp,
login multi-role (superadmin/admin/anggota/medsos/customer).

## 🚀 Cara Menjalankan

```bash
# 1. Install dependencies
npm install

# 2. Jalankan server
node server.js

# Server jalan di http://localhost:3000
# (ubah port: PORT=8080 node server.js)
```

## 👤 Akun Login (username saja, tanpa password)

| Username    | Role       |
|-------------|------------|
| superadmin  | Super Admin (bisa kelola user) |
| admin       | Admin      |
| teknisi1    | Anggota    |
| timmedsos   | Medsos     |
| pelanggan1  | Customer   |

> Ganti/hapus akun contoh di menu **Kelola User** setelah login sebagai `superadmin`.

## 📁 Struktur

```
kudostack/
├── server.js          # Backend Express (API + PDF)
├── db.js              # Modul database JSON
├── package.json
├── public/
│   ├── index.html     # Frontend lengkap
│   └── logo.jpg       # Logo Kudostack
├── data/              # Database JSON (otomatis dibuat, JANGAN dihapus)
│   ├── db.json        # Proyek, transaksi, counters
│   ├── users.json     # Akun user
│   └── plans.json     # Content planner
└── uploads/           # Foto proyek (otomatis dibuat)
```

## 🌐 Hosting Sendiri (VPS / server rumahan)

1. Upload folder ini ke server, `npm install --production`
2. Jalankan dengan PM2 agar persisten:
   ```bash
   npm install -g pm2
   pm2 start server.js --name kudostack
   pm2 save && pm2 startup
   ```
3. Expose ke internet (pilih salah satu):
   - **Cloudflare Tunnel (gratis):** `cloudflared tunnel --url http://localhost:3000`
   - **Nginx reverse proxy + domain + HTTPS** (disarankan untuk produksi)
   - **ngrok / localtunnel** untuk tes cepat

## 📝 Catatan

- Data tersimpan sebagai file JSON di `data/` — backup folder itu + `uploads/` secara berkala.
- Nomor admin resmi: **+62 851-6585-9837** (sudah terpasang di header, PDF, & template WA).
- Sosmed tertaut: Instagram & TikTok **@kudo_stack**.
