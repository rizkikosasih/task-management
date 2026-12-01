# Developer Log - Desember 2026

## 2026-12-01

### Worker Antrean Multi-Kanal Redis, Notifikasi In-App & Orkestrator Dev Native PHP

- **Arsitektur Notifikasi Multi-Kanal Terisolasi (`backend`):** Mengganti listener `SendTaskAssignedNotification` menjadi pengirim sinkron menuju `TaskAssignedNotification` (`ShouldQueue`) pada kanal antrean khusus `notifications` dengan isolasi job independen untuk kanal `mail` (`TaskAssignedMail` beserta template Blade HTML/teks Bahasa Indonesia bebas CDN dan anti-XSS) serta kanal `database` (tabel `notifications` berkolom `CHAR(36)` UUID dan dua indeks B-Tree komposit *equality-first*).
- **Pencegahan Duplikasi, Stale Reassignment & Penugasan Mandiri:** Memicu `TaskAssigned` pada `TaskService::create` dan delegasi ulang di `TaskService::update`, mengecualikan penugasan mandiri (`assigned_to === Auth::id()`), menerapkan `afterCommit()`, serta memverifikasi penerima terkini di `TaskAssignedNotification::shouldSend()`.
- **Resilient Fallback Redis & Logging Kegagalan:** Menambahkan `AppServiceProvider::configureQueueConnection()` untuk pengalihan otomatis driver `redis` ke `database` apabila Redis luring, saluran log harian terisolasi `notifications`, dan `LogFailedNotification` pada event `NotificationFailed`.
- **REST API Notifikasi In-App (`/api/notifications`):** Menyediakan `GET /api/notifications` dengan keyset cursor pagination (`ApiResponse::cursorPaginated`), filter `unread_only`, dan `meta.unread_count`, serta `PATCH /api/notifications/{notification}/read` (proteksi anti-IDOR HTTP 403) dan `PATCH /api/notifications/read-all`.
- **Orkestrator Pengembangan Paralel Native PHP (`composer dev`):** Membangun `DevServeCommand` (`app:dev`) berbasis `symfony/process` yang menjalankan server HTTP API dan worker antrean serentak tanpa ketergantungan Node.js (patuh ADR-003).
- **Penyelarasan Dokumentasi & Verifikasi:** Mengarsipkan log November 2026 ke `docs/dev-logs/DEV_LOG-2026-11.md`, menambahkan ADR-007 pada `docs/DECISION_LOG.md`, memperkaya `docs/KNOWN_ISSUES.md` dan `PRD.md`, serta memverifikasi kelulusan 75 pengujian PHPUnit, Larastan level 5 (0 errors), Pint, migrasi SQLite lokal, dan uji langsung ke `local-redis` serta `local-mailpit`.
