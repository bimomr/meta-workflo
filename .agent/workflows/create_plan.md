---
description: Membuat Plan baru (Rencana Implementasi) di Agent OS
---

1.  **Cek Index Plan**
    - Baca `agent-workspace/Plan/index.md`.
    - Identifikasi ID terakhir yang digunakan.
    - Tentukan ID berikutnya (Format: `PLAN-XXX`, misal `PLAN-001`).

2.  **Minta/Tentukan Detail**
    - Pastikan memiliki **Judul Rencana** dan **Tujuan**.

3.  **Buat File Plan**
    - Buat file baru di `agent-workspace/Plan/PLAN-{XXX}.md`.
    - Gunakan template berikut:
      ```markdown
      # {Judul}

      **ID:** PLAN-{XXX} | **Status:** 📋 Backlog | **Prioritas:** 🟡 Normal
      **Dibuat:** {YYYY-MM-DD} | **Update:** {YYYY-MM-DD}

      ## 🎯 Tujuan
      {Jelaskan tujuan dari plan ini}

      ## 🛠️ Strategi Implementasi
      1. [ ] Langkah 1
      2. [ ] Langkah 2

      ## ✅ Kriteria Sukses
      - Build berhasil
      - Bug teratasi / Fitur berjalan

      ## 🔗 Terkait
      Find: -
      Topic: -
      ```

4.  **Update Index Plan**
    - Edit `agent-workspace/Plan/index.md`.
    - Tambahkan baris baru di tabel bagian `## 📋 Backlog`:
      `| PLAN-{XXX} | {Judul} | 🟡 Normal | - |`
    - Update baris **Ringkasan** di bawah (tambah jumlah 📋).

5.  **Log Aktivitas**
    - Tambahkan entri baru di `agent-workspace/Log/aktivitas.md`:
      `| {HH:mm} | Buat Plan | PLAN-{XXX} | {Judul} |`
