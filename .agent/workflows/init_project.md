---
description: Menginisialisasi struktur folder dan file index untuk Agent OS di project baru
---

Workflow ini digunakan sekali saat **pertama kali** setup project baru agar siap mendukung workflow `create_topic`, `create_plan`, dan `create_finding`.

## 1. Buat Struktur Folder
Pastikan direktori berikut ada (buat jika belum ada):
- `agent-workspace/Topic`
- `agent-workspace/Plan`
- `agent-workspace/Find`
- `agent-workspace/Log`

## 2. Inisialisasi File Index

### A. Topic Index
File: `agent-workspace/Topic/index.md`
Konten Default:
```markdown
# Index Topik

## 💬 Aktif
| ID | Judul | Prioritas |
| :--- | :--- | :--- |

## 📦 Arsip
| ID | Judul | Status |
| :--- | :--- | :--- |

**Ringkasan:** 💬 0 Aktif | 📦 0 Arsip
```

### B. Plan Index
File: `agent-workspace/Plan/index.md`
Konten Default:
```markdown
# Index Plan

## 📋 Backlog
| ID | Judul | Prioritas | Status |
| :--- | :--- | :--- | :--- |

## 📦 Arsip
| ID | Judul | Status |
| :--- | :--- | :--- |

**Ringkasan:** 📋 0 Backlog | 📦 0 Arsip
```

### C. Find (Finding) Index
File: `agent-workspace/Find/index.md`
Konten Default:
```markdown
# Index Finding

## 🔍 Investigasi
| ID | Judul | Prioritas |
| :--- | :--- | :--- |

## 📦 Selesai
| ID | Judul | Solusi |
| :--- | :--- | :--- |

**Ringkasan:** 🔍 0 Investigasi | 📦 0 Selesai
```

### D. Activity Log
File: `agent-workspace/Log/aktivitas.md`
Konten Default:
```markdown
# Log Aktivitas

| Waktu | Aktivitas | ID | Keterangan |
| :--- | :--- | :--- | :--- |
```

## 3. Verifikasi
- Pastikan semua file di atas bisa dibaca.
- Jika sudah ada file lama, **JANGAN DI-OVERWRITE** kecuali User meminta reset total.
