---
description: Melakukan review mendalam (Deep Thinking) terhadap Topik atau Plan untuk menemukan Blind Spot dan Risiko.
---

1. **Persiapan Context**
   - Baca dokumen yang akan direview (Topic atau Plan) secara menyeluruh menggunakan `view_file`.
   - Identifikasi tujuan utama dan keputusan kunci dalam dokumen tersebut.

2. **Jalankan Strategi "The Pre-Mortem Analysis"**
   - Lakukan simulasi mental: "Bayangkan proyek ini gagal total dalam 6 bulan."
   - Identifikasi minimal 3 penyebab spesifik kegagalan yang mungkin terjadi berdasarkan keputusan arsitektur/teknis saat ini.
   - *Fokus pada:* Skalabilitas (Database lock?), Biaya (Function invocation loop?), Keamanan (Data leak?), atau DX (Waktu build terlalu lama?).

3. **Jalankan Strategi "The Invisible Requirements Scan"**
   - Audit dokumen untuk hal-hal non-fungsional ("boring stuff") yang fatal jika luput.
   - *Checklist Wajib:*
     - **Observability:** Di mana logs disimpan? Bagaimana tracing error?
     - **Resilience:** Apa yang terjadi jika API pihak ketiga down? Ada retry mechanism?
     - **Compliance:** Apakah data user perlu dihapus (Right to be forgotten)?
     - **Operations:** Strategi Backup & Restore? CI/CD pipeline?

4. **Jalankan Strategi "The Integration Gap Hunter"**
   - Periksa titik pertemuan (joints) antar sistem. Di sini bug sering bersembunyi.
   - *Fokus:*
     - Type Safety (End-to-end type safety dari DB ke UI).
     - Authentication Handover (Bagaimana session berpindah antar sistem?).
     - Network Latency (Apakah ada N+1 problem di perbatasan ini?).

5. **Validasi Temuan dengan /deep-research (Wajib)**
   - Jangan hanya berasumsi. Verifikasi risiko yang ditemukan menggunakan `search_web`.
   - *Target Validasi:*
     - **Limitasi Teknis:** Cari "Cloudflare D1 write limits 2025" atau "Remix Hono integration known issues".
     - **Isu Komunitas:** Cari issue github terkait library kunci (misal: "better-auth cloudflare d1 issues").
     - **Benchmarking:** Cari data performa riil jika ada keraguan tentang latensi.
   - Jika riset menunjukkan risiko tersebut sudah diperbaiki di versi terbaru, hapus dari daftar risiko.
   - Jika riset mengonfirmasi risiko, tambahkan URL referensi/bukti ke dalam laporan.

6. **Generate Deep Review Report**
   - Rangkum temuan dalam format markdown.
   - Tampilkan laporan kepada User dengan struktur:
     - **🚨 Risiko Fatal (Tervalidasi)** - *Sertakan bukti riset*
     - **👻 Blind Spots (Invisible Reqs)**
     - **🔗 Celah Integrasi**
     - **✅ Rekomendasi Mitigasi**

7. **Tindak Lanjut**
   - Tanyakan kepada user: "Apakah Anda ingin saya memperbarui dokumen Topic/Plan ini dengan poin-poin mitigasi di atas, atau membuat Finding baru?"