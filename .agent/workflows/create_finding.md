---
description: Membuat Finding baru (Temuan/Bug/Isu) di Agent OS
---

1.  **Cek Index Finding**
    - Baca `agent-workspace/Find/index.md`.
    - Identifikasi ID terakhir yang digunakan (lihat tabel atau nama file).
    - Tentukan ID berikutnya (Format: `FIND-XXX`, misal `FIND-001`).

2.  **Minta/Tentukan Detail**
    - Pastikan memiliki **Judul** dan **Deskripsi Masalah**.
    - Jika belum ada, minta user atau ekstrak dari konteks percakapan.

3.  **Buat File Finding**
    - Buat file baru di `agent-workspace/Find/FIND-{XXX}.md`.
    - Gunakan template berikut:
      ```markdown
      # {Judul}

      **ID:** FIND-{XXX} | **Status:** 🔍 Investigasi | **Prioritas:** 🟡 Normal
      **Dibuat:** {YYYY-MM-DD} | **Update:** {YYYY-MM-DD}

      ## 📝 Deskripsi Masalah
      {Jelaskan apa yang terjadi, error message, atau behavior yang salah}

      ## 🕵️ Analisis & Hipotesis
      - [ ] Cek file terkait
      - [ ] Analisis root cause

      ## 💡 Ide Solusi
      -

      ## 🔗 Terkait
      Topic: -
      ```

4.  **Update Index Finding**
    - Edit `agent-workspace/Find/index.md`.
    - Tambahkan baris baru di tabel bagian `## 🔍 Investigasi`:
      `| FIND-{XXX} | {Judul} | 🟡 Normal |`
    - Update baris **Ringkasan** di bawah (tambah jumlah 🔍).

5.  **Log Aktivitas**
    - Tambahkan entri baru di `agent-workspace/Log/aktivitas.md`:
      `| {HH:mm} | Buat Finding | FIND-{XXX} | {Judul} |`
