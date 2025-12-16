# 📚 Dokumentasi Meta-Workflow System

**Versi:** 1.0  
**Tanggal:** 2025-12-16  
**Lokasi:** `.agent/workflows/`

---

## 🎯 Ikhtisar Sistem

Meta-Workflow System adalah kumpulan workflow terstruktur yang dirancang untuk membantu AI Agent bekerja sebagai asisten produktivitas. Sistem ini menggunakan pendekatan **Agent OS** dengan manajemen Topic, Plan, dan Finding.

### Struktur Folder Agent OS
```
agent-workspace/
├── Topic/          # Topik diskusi & eksplorasi
├── Plan/           # Rencana implementasi
├── Find/           # Temuan bug/isu
└── Log/            # Log aktivitas
```

---

## 📋 Daftar Workflow

| # | Workflow | Slash Command | Kategori | Deskripsi Singkat |
|---|----------|---------------|----------|-------------------|
| 1 | `init_project.md` | `/init_project` | 🏗️ Setup | Inisialisasi struktur folder Agent OS |
| 2 | `create_topic.md` | `/create_topic` | 📝 CRUD | Membuat Topic baru |
| 3 | `create_plan.md` | `/create_plan` | 📝 CRUD | Membuat Plan baru |
| 4 | `create_finding.md` | `/create_finding` | 📝 CRUD | Membuat Finding baru |
| 5 | `discussion_cycle.md` | `/discussion_cycle` | 💬 Interaksi | Diskusi & catat intisari |
| 6 | `deep_research.md` | `/deep_research` | 🔍 Riset | Riset mendalam via web |
| 7 | `deep_thinking_review.md` | `/deep_thinking_review` | 🧠 Analisis | Review mendalam cari blind spot |
| 8 | `recursive_thinking.md` | `/recursive_thinking` | 🔄 Meta | Iterasi perbaikan rekursif |
| 9 | `cloudflare_automation.md` | `/cloudflare_automation` | ☁️ DevOps | Otomatisasi deploy Cloudflare |

---

## 🏗️ Kategori: Setup

### 1. `/init_project` - Inisialisasi Project
**File:** `init_project.md`

**Tujuan:** Membuat struktur folder dan file index untuk project baru.

**Kapan Digunakan:**
- Saat pertama kali setup project baru
- Sebelum menggunakan workflow CRUD lainnya

**Langkah Utama:**
1. Buat folder: `Topic/`, `Plan/`, `Find/`, `Log/`
2. Buat file index untuk masing-masing folder
3. Verifikasi semua file bisa dibaca

**Output:**
- `agent-workspace/Topic/index.md`
- `agent-workspace/Plan/index.md`
- `agent-workspace/Find/index.md`
- `agent-workspace/Log/aktivitas.md`

---

## 📝 Kategori: CRUD (Create/Read/Update/Delete)

### 2. `/create_topic` - Buat Topic Baru
**File:** `create_topic.md`

**Tujuan:** Membuat Topic baru untuk eksplorasi ide atau diskusi.

**Kapan Digunakan:**
- Memulai diskusi tentang ide baru
- Eksplorasi konsep atau teknologi
- Mencatat hasil riset

**Langkah Utama:**
1. Cek index, tentukan ID baru (`TOPIC_NNN`)
2. Minta/tentukan judul dan deskripsi
3. Buat file `TOPIC_{NNN}.md` dengan template
4. Update `Topic/index.md`
5. Log aktivitas
6. **Auto-trigger:** `/discussion_cycle`

**Template Output:**
```markdown
# {Judul}

**ID:** TOPIC_{NNN} | **Status:** 💬 Aktif | **Prioritas:** 🟡 Normal
**Dibuat:** {YYYY-MM-DD} | **Update:** {YYYY-MM-DD}

## Deskripsi
{Description}

## Poin Penting
- 

## Terkait
Find: - | Plan: -
```

---

### 3. `/create_plan` - Buat Plan Baru
**File:** `create_plan.md`

**Tujuan:** Membuat rencana implementasi terstruktur.

**Kapan Digunakan:**
- Merencanakan fitur baru
- Membuat roadmap implementasi
- Breakdown task kompleks

**Langkah Utama:**
1. Cek index, tentukan ID baru (`PLAN-XXX`)
2. Minta/tentukan judul dan tujuan
3. Buat file `PLAN-{XXX}.md` dengan template
4. Update `Plan/index.md`
5. Log aktivitas

**Template Output:**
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

---

### 4. `/create_finding` - Buat Finding Baru
**File:** `create_finding.md`

**Tujuan:** Mendokumentasikan bug, error, atau isu yang ditemukan.

**Kapan Digunakan:**
- Menemukan bug/error
- Deploy gagal
- Runtime error
- Behavior tidak sesuai ekspektasi

**Langkah Utama:**
1. Cek index, tentukan ID baru (`FIND-XXX`)
2. Minta/tentukan judul dan deskripsi masalah
3. Buat file `FIND-{XXX}.md` dengan template
4. Update `Find/index.md`
5. Log aktivitas

**Template Output:**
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

---

## 💬 Kategori: Interaksi

### 5. `/discussion_cycle` - Siklus Diskusi
**File:** `discussion_cycle.md`

**Tujuan:** Berdiskusi dan mencatat intisari ke file Topic.

**Kapan Digunakan:**
- Setelah `/create_topic` (auto-trigger)
- Melanjutkan diskusi yang tertunda
- Brainstorming dengan AI

**Langkah Utama:**
1. Pastikan konteks Topic jelas
2. Diskusi interaktif dengan user
3. Ringkas poin-poin penting
4. Update file `TOPIC_{NNN}.md`
5. Log aktivitas
6. Konfirmasi ke user

**Format Catatan:**
```markdown
### [{YYYY-MM-DD HH:mm}]
- Poin diskusi 1...
- Poin diskusi 2...
```

---

## 🔍 Kategori: Riset

### 6. `/deep_research` - Riset Mendalam
**File:** `deep_research.md`

**Tujuan:** Melakukan riset online mendalam menggunakan MCP tools.

**Kapan Digunakan:**
- Butuh informasi teknis detail
- Eksplorasi teknologi baru
- Validasi arsitektur/pendekatan

**Langkah Utama:**
1. Klarifikasi goal riset dengan user
2. Initial web search (`search_web`)
3. Pilih 3-5 URL terbaik
4. Deep dive dengan `read_url_content` atau `browser_subagent`
5. Sintesis & buat laporan
6. (Optional) Simpan ke Agent OS sebagai Topic/Finding

**Struktur Laporan:**
- **Summary:** Jawaban langsung
- **Key Details:** Detail teknis
- **Code/Examples:** Snippet relevan
- **References:** Daftar URL dengan deskripsi

---

## 🧠 Kategori: Analisis

### 7. `/deep_thinking_review` - Review Mendalam
**File:** `deep_thinking_review.md`

**Tujuan:** Menemukan blind spot dan risiko dalam dokumen Topic/Plan.

**Kapan Digunakan:**
- Sebelum implementasi besar
- Review arsitektur
- Audit keamanan/skalabilitas

**Strategi yang Dijalankan:**

| # | Strategi | Fokus |
|---|----------|-------|
| 1 | **Pre-Mortem Analysis** | Simulasi kegagalan: skalabilitas, biaya, keamanan, DX |
| 2 | **Invisible Requirements Scan** | Observability, Resilience, Compliance, Operations |
| 3 | **Integration Gap Hunter** | Type safety, Auth handover, N+1 problem |

**Langkah Utama:**
1. Baca dokumen target
2. Jalankan 3 strategi analisis
3. **Validasi temuan dengan `/deep_research`** (wajib!)
4. Generate laporan
5. Tanyakan tindak lanjut ke user

**Struktur Laporan:**
```markdown
🚨 Risiko Fatal (Tervalidasi) - *Sertakan bukti riset*
👻 Blind Spots (Invisible Reqs)
🔗 Celah Integrasi
✅ Rekomendasi Mitigasi
```

---

## 🔄 Kategori: Meta-Workflow

### 8. `/recursive_thinking` - Pemikiran Rekursif
**File:** `recursive_thinking.md`

**Tujuan:** Framework iteratif untuk perbaikan dokumen secara rekursif.

**Kapan Digunakan:**
- Ingin memperbaiki dokumen secara bertahap
- Iterasi multiple pass dengan strategi tertentu
- Validasi fakta secara mendalam

**Parameter:**
- **Target:** File yang akan diproses
- **Strategy:** Workflow lain sebagai "otak" (default: Standard Fact Validation)
- **Iterations:** Jumlah siklus (default: 1)

**Langkah Utama:**
1. Konfigurasi loop (target, strategy, iterations)
2. **Start Recursion Cycle (Loop 1 to N):**
   - A. Jalankan Strategy Logic
   - B. Logging ke `## Riwayat Perubahan & Validasi`
   - C. Self-Correction
3. Termination & Final Summary

**Mode Strategy:**

| Mode | Deskripsi |
|------|-----------|
| **Standard (Default)** | Analisis → Web Search Validasi → Update File |
| **External Workflow** | Jalankan workflow lain (misal: `deep_thinking_review`) lalu auto-apply rekomendasi |

**Format Log:**
```markdown
### [YYYY-MM-DD HH:MM] - Recursive Cycle #N ([Strategy Name])
- **Fokus**: [Apa yang diperbaiki di cycle ini]
- **Temuan**: [Risiko/Error yang ditemukan]
- **Tindakan**: [Perubahan yang dilakukan]
```

---

## ☁️ Kategori: DevOps

### 9. `/cloudflare_automation` - Otomatisasi Cloudflare
**File:** `cloudflare_automation.md`

**Tujuan:** Panduan end-to-end untuk deploy aplikasi Cloudflare (Non-Coder friendly).

**Kapan Digunakan:**
- Deploy aplikasi ke Cloudflare
- Setup Worker, D1, atau Pages
- User non-teknis butuh bantuan deploy

**Fase Workflow:**

| Fase | Trigger | Aksi |
|------|---------|------|
| **1. Inisialisasi** | Sebelum tugas apapun | Health check: `node -v`, `wrangler --version`, `wrangler whoami` |
| **2. Konsultasi** | User beri ide kasar | Gali kebutuhan dengan bahasa manusia |
| **3. Perencanaan** | Kebutuhan jelas | Jalankan `/create_plan`, minta approval |
| **4. Eksekusi** | Plan disetujui | Kerjakan checklist, kelola secrets, preview lokal |
| **5. Publikasi** | Checklist selesai | `wrangler deploy`, berikan URL ke user |
| **6. Penanganan Error** | Deploy gagal | JANGAN PANIK → `/create_finding` → Analisis → Fix |

**Best Practices:**
- ❌ JANGAN hardcode secrets di file kode
- ✅ Gunakan `wrangler secret put <NAMA_KEY>`
- ✅ Preview dengan `wrangler dev` sebelum deploy

---

## 🔗 Diagram Relasi Workflow

```
                    ┌─────────────────┐
                    │  /init_project  │ (Sekali saja)
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
  │/create_topic│    │ /create_plan│    │/create_find │
  └──────┬──────┘    └─────────────┘    └─────────────┘
         │                   ▲                   ▲
         │ (auto)            │                   │
         ▼                   │                   │
  ┌──────────────┐           │                   │
  │/discussion_  │           │                   │
  │   cycle      │           │                   │
  └──────────────┘           │                   │
                             │                   │
  ┌──────────────┐ ──────────┴───────────────────┘
  │  /cloudflare │     (trigger saat error)
  │  _automation │
  └──────────────┘

  ┌──────────────┐     ┌───────────────────┐
  │/deep_research│ ◄── │/deep_thinking_    │
  └──────────────┘     │     review        │
                       └─────────┬─────────┘
                                 │
                                 ▼
                       ┌───────────────────┐
                       │/recursive_thinking│ (Meta-wrapper)
                       └───────────────────┘
```

---

## 💡 Tips Penggunaan

### Untuk User Baru
1. Mulai dengan `/init_project` untuk setup struktur
2. Gunakan `/create_topic` untuk memulai eksplorasi ide
3. Diskusi akan otomatis dimulai via `/discussion_cycle`

### Untuk Riset & Analisis
1. `/deep_research` untuk mencari informasi baru
2. `/deep_thinking_review` untuk mengaudit dokumen yang sudah ada
3. `/recursive_thinking` untuk iterasi perbaikan bertahap

### Untuk Development Cloudflare
1. Gunakan `/cloudflare_automation` sebagai panduan utama
2. Ikuti fase secara berurutan
3. Jika error, selalu buat Finding dulu sebelum fix

---

## 📝 Catatan Maintenance

- **Lokasi Workflow:** `.agent/workflows/`
- **Format File:** Markdown dengan YAML frontmatter
- **Naming Convention:** `snake_case.md`
- **Slash Command:** Sama dengan nama file tanpa `.md`

---

*Dokumentasi ini di-generate secara otomatis berdasarkan isi semua file workflow.*
