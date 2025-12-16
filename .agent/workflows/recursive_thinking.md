---
description: Framework iteratif untuk perbaikan dokumen/kode secara rekursif dengan dukungan strategi modular.
---

Workflow ini adalah "Meta-Workflow" yang membungkus logika berpikir lain dalam loop rekursif.
**Parameter:**
- **Target**: File/Topik yang akan diproses.
- **Strategy**: Workflow lain yang digunakan sebagai "Otak" (Contoh: `deep_thinking_review`, `security_audit`). Jika kosong, gunakan *Standard Fact Validation*.
- **Iterations**: Berapa kali siklus dijalankan (Default: 1).

## Langkah Eksekusi

1. **Konfigurasi Loop**
   - Identifikasi **Target File** dan **Strategy** dari request user.
   - Jika User meminta "5 kali dengan deep_thinking_review", maka:
     - **Strategy**: `deep_thinking_review`
     - **Max Iterations**: 5

2. **Start Recursion Cycle (Loop 1 to N)**
   
   **A. Jalankan Strategy Logic**
   - **Jika Strategy = Standard (Default):**
     1. **Analisis**: Baca file, cari info usang/salah/kurang.
     2. **Verifikasi**: `web_search` untuk validasi asumsi.
     3. **Eksekusi**: Update file dengan fakta baru.
   
   - **Jika Strategy = External Workflow (misal: `deep_thinking_review`):**
     1. **Adaptasi**: Jalankan langkah analisis dari workflow tersebut (misal: "Pre-Mortem", "Invisible Req Scan").
     2. **Auto-Mitigation**: **JANGAN** berhenti di sekedar laporan. Ambil poin-poin "Rekomendasi Mitigasi" dari workflow tersebut dan **langsung terapkan/tuliskan** ke dalam dokumen Target.
        - *Override:* Abaikan langkah "Tanya User" di workflow asal. Bertindaklah sebagai agen otonom yang memperbaiki masalah yang ditemukan.

   **B. Logging (Penting)**
   - Wajib menambahkan/update section `## Riwayat Perubahan & Validasi` di bagian bawah file target.
   - Format Log:
     ```markdown
     ### [YYYY-MM-DD HH:MM] - Recursive Cycle #N ([Strategy Name])
     - **Fokus**: [Apa yang diperbaiki di cycle ini]
     - **Temuan**: [Risiko/Error yang ditemukan]
     - **Tindakan**: [Perubahan yang dilakukan]
     ```

   **C. Self-Correction**
   - Sebelum lanjut ke cycle berikutnya, baca ulang berubahan yang baru saja dibuat.
   - Apakah perubahan tersebut merusak konteks lain? Jika ya, perbaiki segera.

3. **Termination**
   - Ulangi langkah 2 sampai **Max Iterations** tercapai.
   - Setelah selesai, berikan **Final Summary** kepada user: "Selesai melakukan N iterasi dengan strategi X. Berikut ringkasan peningkatannya..."
