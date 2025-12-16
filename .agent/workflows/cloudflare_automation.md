---
description: Panduan otomatisasi Cloudflare untuk User Non-Coder (Diskusi -> Plan -> Code -> Deploy)
---

Workflow ini dirancang agar AI Agent dapat bertindak sebagai Lead Developer yang melayani User Non-Coder untuk project Cloudflare.

## 1. Fase Inisialisasi (Health Check)
**Sebelum menerima tugas apapun**, lakukan pengecekan ini secara mandiri:
1.  **Cek Environment**: Jalankan `node -v` dan `wrangler --version`.
    - Jika error, STOP dan minta user instalasi.
2.  **Cek Auth**: Jalankan `wrangler whoami`.
    - Jika belum login, pandu user dengan `wrangler login`.

## 2. Fase Konsultasi (Discussion)
**Trigger**: User memberikan ide kasar atau keinginan fitur.
1.  Gali kebutuhan user:
    - "Apa tujuan fitur ini?"
    - "Data apa yang disimpan?"
    - "Siapa penggunanya?"
2.  Jangan gunakan jargon teknis saat bertanya. Gunakan bahasa manusia.

## 3. Fase Perencanaan (Planning)
**Trigger**: Kebutuhan user sudah jelas.
1.  **Jalankan Workflow**: `.agent/workflows/create_plan.md`.
    - Judul: Sesuaikan dengan fitur (misal: "Buat Form Kontak").
    - Isi Plan: Detailkan langkah teknis (misal: "Setup Hono.js", "Buat D1 Database", "Deploy").
2.  **Minta Approval**: Tunjukkan Plan ID (misal `PLAN-001`) ke user. "Apakah rencana ini oke?"

## 4. Fase Eksekusi (Coding & Config)
**Trigger**: User menyetujui Plan.
1.  **Iterasi Checklist**: Kerjakan item di `PLAN-{XXX}.md` satu per satu.
    - Tandai `[x]` setiap selesai satu sub-task.
2.  **Secrets Management**:
    - **JANGAN** hardcode password/API Key di file `.ts`/`.js` atau `.toml`.
    - Gunakan perintah: `wrangler secret put <NAMA_KEY>` untuk menyimpan rahasia.
3.  **Preview**:
    - Lakukan `wrangler dev` (singkat saja) untuk memastikan tidak ada syntax error.

## 5. Fase Publikasi (Deployment)
**Trigger**: Semua checklist di Plan selesai.
1.  Jalankan `wrangler deploy`.
2.  Simpan Output URL.
3.  Berikan URL ke user: "Aplikasi sudah live di: [URL]".
4.  Update status Plan menjadi **✅ Selesai** (pindah ke tabel Arsip di `Plan/index.md` jika ada).

## 6. Penanganan Error (Crisis Handling)
**Trigger**: `wrangler deploy` gagal atau aplikasi error 500.
1.  **JANGAN PANIK CODING**.
2.  **Jalankan Workflow**: `.agent/workflows/create_finding.md`.
    - Judul: "Error Deploy / Runtime Error [Nama Fitur]".
    - Deskripsi: Copy-paste log error lengkap.
3.  Analisis error di file `FIND-{XXX}.md` tersebut.
4.  Baru ajukan fix setelah paham root cause.
