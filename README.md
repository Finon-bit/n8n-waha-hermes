# Simple WhatsApp Controller untuk Hermes AI Automation
![Tampilan Workflow Waha-Intake](SIMPLE-WAHA-INTAKE.png)
![Tampilan Workflow SIMPLE-WORKER](SIMPLE-WORKER.png)
Controller WhatsApp → Hermes → n8n yang sederhana, durable, dan mudah dipantau.

**Status:** Selesai / Produksi Aktif  
**Tanggal:** 25 Desember 2026  
**Disusun oleh:** Pengarah Teknis  
**Basis bukti:** audit read-only, DDL terverifikasi, uji 5 kasus webhook, E2E simulasi, uji pesan WhatsApp nyata, verifikasi notifikasi terkirim.

> Catatan keamanan: README ini tidak memuat nomor WhatsApp asli, domain internal, credential ID, secret, atau password. Gunakan placeholder environment Anda sendiri.

---

## Ringkasan

Controller ini membangun alur WhatsApp → Hermes → n8n dengan komponen berikut:

- **2 tabel** di PostgreSQL schema `simple`
- **3 workflow** n8n: intake, worker, progress hook
- **1 worker periodik** dengan 4 branch independen
- **PostgreSQL sebagai sumber kebenaran**
- **Retry, dedupe, lease, dan reaper** tersedia
- **Notifikasi WhatsApp per milestone**: accepted, submitted, final
- Webhook WAHA diarahkan ke intake controller ini
- Progress hook Hermes disiapkan sebagai webhook terpisah dan belum diaktifkan

Alur produksi:

```text
WhatsApp Pemilik
  → WAHA
  → POST /webhook/simple-waha-intake
  → simple.jobs + simple.notifications
  → SIMPLE-WORKER
      ├─ Submit  → Hermes /v1/runs
      ├─ Poll    → Hermes /v1/runs/{id}
      ├─ Send    → WAHA /api/sendText
      └─ Reaper  → pemulihan lease/retry/stuck
  → WhatsApp Pemilik
