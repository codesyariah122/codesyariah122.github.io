---
layout: post
title: "Membangun System Monitoring Server VPS Production Di local dengan runtime dan secara realtime monitoring"
author: "puji"
categories: [Server VPS, Linux, Ubuntu, SysAdmin, Cyber Security]
image: assets/images/post/membangun-system-infrastructure-monitor-di-vps-server-production/cover-social.jpg
hero_image: assets/images/post/membangun-system-infrastructure-monitor-di-vps-server-production/cover-social.jpg
og_image_width: 1200
og_image_height: 630
og_image_type: image/jpeg
tags: [vps, security, python, linux, server]
opening: بسم الله الرحمن الرحيم
summary: "Setelah beberapa kejadian project yang sudah stable di production mengalami down, sudah hampir setiap awal minggu di bulan ini saya melakukan fixing di senin pagi, karena laporan keluhan client yang memberi kabar aplikasi mereka error, tidak bisa akses, sampai data tidak muncul."
---

# Membangun System Informasi Untuk Monitoring Server Production
halo coders semuanya ....  
Kali ini saya ingin membagikan pengalaman saya baru baru ini, tepat nya di 2 bulang terakhir ini , setiap minggu, awal minggu tepatnya saya selalu menerima laporan keluhan dari client saya yang projectnya berjalan di server production perusahaanku. 
Beranjak dari laporan keluhan itu , saya merasa kayanya ini harus ada system yang melakukan realtime monitor secara berkala secara komprehensif. Kalau laporan dari satu atau dua client sih mungkin saya merasa aman aman saja , tapi ini ada ratusan client laporan keluhan dari client, dari situ lah saya berpikir sepertinya selain melakukan hardening akses vps melalui port ssh dan atau port port lain yang rawan terekspose public, saya juga sepertinya harus membangun system monitoring otomatis yang berjalan on background secara realtime, akhirnya saya terpikir untuk membuatnya menggunakan python, yah bahasa pemrograman python yang saat ini mudah di jangkau di device saya macbook pro, ok kita mulai saja step by step nya bisa ikuti dokumentasi berikut :

##### System Infrastructure Monitor

> Dokumentasi teknis dan operasional — edisi publik (sanitized)  
> Tanggal dokumentasi: 9 Desember 2026  
> Status: dashboard lokal dan pengambilan laporan telah diuji; pengujian restart dan notifikasi insiden otomatis masih diperlukan.

Sistem monitoring infrastruktur VPS berbasis Python, Bash, SSH, systemd, dan macOS LaunchAgent. Sistem ini dirancang untuk memantau kesehatan server development melalui MacBook tanpa database tambahan, layanan SMTP, atau framework web eksternal.

##### Daftar isi

1. [Fitur](#fitur)
2. [Arsitektur](#arsitektur)
3. [Tech stack](#tech-stack)
4. [Struktur proyek](#struktur-proyek)
5. [Format laporan](#format-laporan)
6. [Instalasi dan konfigurasi](#instalasi-dan-konfigurasi)
7. [Pengoperasian](#pengoperasian)
8. [Notifikasi dan insiden](#notifikasi-dan-insiden)
9. [Keamanan](#keamanan)
10. [Troubleshooting](#troubleshooting)
11. [Resource dan pemeliharaan](#resource-dan-pemeliharaan)
12. [Pengujian dan batasan](#pengujian-dan-batasan)
13. [Roadmap](#roadmap)

#### Fitur

- Pengambilan laporan kesehatan VPS setiap 60 detik.
- Dashboard HTML/CSS dark mode, tersedia hanya melalui loopback MacBook.
- Refresh tampilan setiap 30 detik, tanpa koneksi SSH tambahan dari browser.
- Status layanan SSH, Nginx, MariaDB, PostgreSQL, Fail2ban, serta PHP-FPM.
- Informasi uptime, load average, RAM, swap, kapasitas disk dan statistik Fail2ban.
- Deteksi laporan kedaluwarsa, kegagalan pengambilan laporan, perubahan boot ID, perubahan hash authorized keys, dan perubahan status layanan.
- Penyimpanan laporan insiden lokal serta notifikasi desktop macOS.
- Background service yang dikonfigurasi untuk kembali aktif setelah pengguna login ke macOS.

#### Arsitektur

```mermaid
flowchart TD
    A[Systemd timer: 60 detik] --> B[Bash monitor pada VPS]
    B --> C[Snapshot status.txt]
    B --> D[Log kejadian pada VPS]
    C -->|SSH key authentication| E[Collector macOS: 60 detik]
    E --> F[current.txt dan previous.txt]
    E --> G[Incident reports]
    E --> H[Notifikasi macOS]
    F --> I[Python HTTP server pada loopback]
    G --> I
    I --> J[Browser: refresh 30 detik]
```

Tiga komponen berjalan secara independen:

| Komponen | Runtime | Fungsi |
|---|---|---|
| VPS monitor | systemd oneshot service + timer | Mengumpulkan status dan menulis snapshot secara atomik |
| Mac collector | LaunchAgent periodik | Mengambil snapshot melalui SSH dan membandingkan status |
| Dashboard | LaunchAgent dengan KeepAlive | Menampilkan file laporan melalui HTTP lokal |

Monitor VPS tetap berjalan saat MacBook dimatikan, selama VPS beroperasi. Collector dan dashboard lokal berhenti ketika MacBook shutdown; saat sleep pengambilan laporan dapat tertunda. Setelah login kembali, LaunchAgent dijadwalkan aktif jika background items diizinkan dan executable masih tersedia. Koneksi collector juga membutuhkan jaringan dan autentikasi SSH yang dapat berjalan tanpa interaksi.

#### Tech stack

| Layer | Teknologi |
|---|---|
| Server monitoring | Bash, systemd, journalctl, df, free, Fail2ban |
| Transport | OpenSSH dengan autentikasi key |
| Dashboard backend | Python 3.15.2 saat pengujian, standard library `http.server` |
| Frontend | HTML, CSS, meta refresh |
| Penyimpanan | Plain text, tanpa database |
| macOS scheduler | launchd / LaunchAgent |
| Desktop notification | AppleScript melalui osascript |
| Endpoint lokal | http://127.0.0.1:8765/ |

Tidak memerlukan Flask, Django, npm, Docker, database, ataupun SMTP.

#### Struktur proyek

MacBook (`~/Library/Application Support/Wangun-Security-Reports/`):

```text
Wangun-Security-Reports/
├── bin/
│   └── collector.sh
├── dashboard/
│   ├── server.py
│   └── error.log
├── incidents/
│   └── *.txt                   # Dibuat ketika insiden dicatat
└── state/
    ├── current.txt
    ├── previous.txt
    └── collector-error.log
```

LaunchAgent di `~/Library/LaunchAgents/`:

```text
co.wangun.security-monitor.plist
co.wangun.dashboard.plist
```

VPS:

```text
/usr/local/sbin/wangun-security-monitor
/etc/systemd/system/wangun-security-monitor.service
/etc/systemd/system/wangun-security-monitor.timer
/var/lib/wangun-security-monitor/status.txt
/var/log/wangun-security-monitor/events.log
```

Nama host, IP publik, akun SSH, port akses aktual, credential, fingerprint aktual, dan data IP yang diblokir sengaja tidak dicantumkan. Path teknis yang dicantumkan bukan credential.

#### Format laporan

Contoh ilustratif yang telah disanitasi (bukan data live):

```text
SERVER=<SERVER_ALIAS>
TIME=2026-12-09 09:55:54 WIB
BOOT_ID=<REDACTED>

=== UPTIME ===
[uptime dan load average]

=== CRITICAL SERVICES ===
SERVICE:ssh=active
SERVICE:nginx=active
SERVICE:mariadb=active
SERVICE:postgresql=active
SERVICE:fail2ban=active
SERVICE:php7.4-fpm=active
SERVICE:php8.0-fpm=active
SERVICE:php8.1-fpm=active
SERVICE:php8.2-fpm=active
SERVICE:php8.3-fpm=active

=== DISK STATUS ===
DISK_USAGE=92
[output df]

=== MEMORY STATUS ===
[output free]

=== SSH SECURITY ===
SSH_FAILED_5MIN=0
SSH_PASSWORD_LOGIN=0

=== RECENT SSH SECURITY EVENTS ===
[redacted]

=== FAIL2BAN ===
[statistik jail sshd; daftar IP disembunyikan]

=== ROOT SSH KEY FINGERPRINT ===
SSH_KEY_HASH=<REDACTED>

=== FAILED SYSTEMD SERVICES ===
[daftar unit gagal]

=== RECENT CRITICAL ERRORS ===
[log yang telah disanitasi]
```

`SSH_KEY_HASH` adalah hash file authorized keys yang dipantau, bukan private key dan bukan bukti bahwa seluruh akses SSH aman. Daftar versi PHP di atas mencerminkan lingkungan yang dipantau saat instalasi; tidak berarti seluruh versi tersebut masih didukung atau aman.

#### Instalasi dan konfigurasi

Bagian ini mendokumentasikan deployment yang sudah dibuat dan langkah untuk mengaktifkannya kembali. Ini bukan installer lengkap dari nol: source Bash collector, monitor VPS, dan Python dashboard harus tersedia dari instalasi lokal yang sah. Jangan menyalin konfigurasi SSH produksi ke repositori publik.

##### 1. Prasyarat

- VPS Linux dengan systemd dan tool pengumpulan status yang diperlukan.
- MacBook dengan Python 3, Bash, OpenSSH, curl, launchctl, dan osascript.
- Akses SSH yang sah, host key telah diverifikasi secara independen, dan autentikasi noninteraktif berfungsi.
- Hak baca laporan pada server serta hak tulis folder laporan lokal.
- Port loopback 8765 belum dipakai aplikasi lain.

##### 2. Konfigurasi monitor VPS

Service yang dipasang menggunakan tipe `oneshot`, menjalankan monitor Bash, dengan timeout 45 detik dan Nice 10. Timer dikonfigurasi dengan `OnBootSec=30s`, `OnUnitActiveSec=60s`, `AccuracySec=5s`, dan `WantedBy=timers.target`.

Pada VPS yang sudah memiliki unit dan script tersebut, administrator dapat memeriksa dan mengaktifkan timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wangun-security-monitor.timer
systemctl status wangun-security-monitor.timer --no-pager
systemctl list-timers --all wangun-security-monitor.timer
```

Verifikasi timestamp tanpa menampilkan seluruh log sensitif:

```bash
sudo grep '^TIME=' /var/lib/wangun-security-monitor/status.txt
```

Timer aktif tidak menjamin setiap eksekusi sukses; periksa juga journal service. `oneshot` dapat berstatus inactive setelah eksekusi selesai secara normal.

##### 3. Konfigurasi collector MacBook

Collector aktual menggunakan SSH noninteraktif, strict host-key checking, connection timeout, dan keepalive. Untuk dokumentasi publik, gunakan alias SSH privat, bukan alamat/akun produksi. Contoh pengujian transport berikut menggunakan placeholder dan bukan konfigurasi akses aktual:

```bash
ssh -n \
  -o BatchMode=yes \
  -o StrictHostKeyChecking=yes \
  -o ConnectTimeout=5 \
  -o ConnectionAttempts=1 \
  -o ServerAliveInterval=5 \
  -o ServerAliveCountMax=2 \
  '<PRIVATE_SSH_ALIAS>' \
  'cat /var/lib/wangun-security-monitor/status.txt' > /dev/null
```

Ganti placeholder secara lokal dengan alias yang sah; jangan menonaktifkan host-key checking. Untuk rancangan least privilege, gunakan akun khusus dengan akses baca terbatas pada laporan, bukan akses shell administrator.

Collector LaunchAgent memiliki konfigurasi `StartInterval=60`, `RunAtLoad=true`, program `/bin/bash` dan path absolut `collector.sh`. Error output diarahkan ke `state/collector-error.log`.

##### 4. Konfigurasi dashboard

Python dashboard menggunakan `HTTPServer` dan `BaseHTTPRequestHandler`, membaca snapshot serta maksimal 15 laporan insiden terakhir. Konten dinamis di-escape sebelum ditampilkan. Web server di-bind ke `127.0.0.1:8765`, hanya menyediakan route `/`, memeriksa Host header, mengirim `Cache-Control: no-store`, serta header CSP, X-Frame-Options dan X-Content-Type-Options.

Konfigurasi LaunchAgent dashboard:

| Key | Nilai |
|---|---|
| Label | `co.wangun.dashboard` |
| ProgramArguments | Path absolut interpreter Python dan `dashboard/server.py` |
| RunAtLoad | true |
| KeepAlive | true |
| ThrottleInterval | 10 |
| StandardOutPath | `/dev/null` |
| StandardErrorPath | Path absolut `dashboard/error.log` |

Gunakan path absolut yang valid pada plist; launchd tidak melakukan ekspansi `~` seperti shell. Instalasi awal menggunakan interpreter Homebrew yang tersedia saat itu. Setelah upgrade Python/Homebrew, periksa kembali path executable.

##### 5. Aktifkan kembali LaunchAgent jika belum dimuat

Jalankan di Terminal MacBook lokal, bukan di SSH VPS:

```bash
for LABEL in co.wangun.security-monitor co.wangun.dashboard; do
    PLIST="$HOME/Library/LaunchAgents/$LABEL.plist"
    plutil -lint "$PLIST" || continue
    if ! launchctl print "gui/$(id -u)/$LABEL" >/dev/null 2>&1; then
        launchctl bootstrap "gui/$(id -u)" "$PLIST"
    fi
done
```

Jangan menjalankan bootstrap berulang bila job sudah terdaftar. Pastikan item background yang relevan di System Settings > General > Login Items diizinkan.

#### Pengoperasian

##### Membuka dashboard

```bash
open 'http://127.0.0.1:8765/'
```

Bookmark URL tersebut di browser. Browser dan Terminal boleh ditutup tanpa menghentikan LaunchAgent. Browser tidak otomatis terbuka setelah restart, tetapi web server dijadwalkan aktif setelah login.

##### Melihat laporan dan membuka source lokal

```bash
BASE="$HOME/Library/Application Support/Wangun-Security-Reports"
cat "$BASE/state/current.txt"
open "$BASE"
# Jika VS Code CLI tersedia:
code "$BASE"
```

Jangan membagikan output laporan mentah ke repositori atau kanal publik.

##### Verifikasi status

```bash
BASE="$HOME/Library/Application Support/Wangun-Security-Reports"
for LABEL in co.wangun.security-monitor co.wangun.dashboard; do
    echo "=== $LABEL ==="
    launchctl print "gui/$(id -u)/$LABEL" |
        grep -E 'state =|runs =|last exit code|run interval'
done
curl -fsS --max-time 5 -o /dev/null \
    -w 'Dashboard HTTP: %{http_code}\n' http://127.0.0.1:8765/
date
grep -E '^(TIME|DISK_USAGE|SSH_FAILED_5MIN)=' "$BASE/state/current.txt"
```

Collector `state = not running` normal di antara eksekusi; perhatikan jumlah `runs`, exit code, dan timestamp laporan. Dashboard seharusnya running. HTTP 200 hanya membuktikan web server lokal merespons, bukan bahwa VPS sehat.

##### Menghentikan sementara dan mengaktifkan kembali

```bash
# Stop hanya dashboard, collector dan VPS monitor tetap berjalan:
launchctl bootout "gui/$(id -u)/co.wangun.dashboard"

# Start kembali dashboard:
launchctl bootstrap "gui/$(id -u)" \
    "$HOME/Library/LaunchAgents/co.wangun.dashboard.plist"
```

Untuk menghentikan collector sementara, gunakan prosedur yang sama dengan label `co.wangun.security-monitor`. Menghapus job dari sesi dengan bootout bukan uninstall permanen; plist masih tersedia untuk login berikutnya.

#### Notifikasi dan insiden

Konfigurasi collector saat instalasi:

| Sinyal | Kondisi |
|---|---|
| Koneksi gagal | Collector gagal mengambil laporan |
| Recovery | Pengambilan kembali berhasil setelah kegagalan |
| Stale report | Umur laporan lebih dari 180 detik |
| Reboot | Boot ID berubah |
| Service change | Status layanan berubah |
| SSH failure spike | Minimal 20 kegagalan dalam 5 menit |
| Password login | Minimal satu login password terdeteksi |
| Authorized keys change | Hash berubah |
| Disk warning | 95% atau lebih |
| Disk critical | 98% atau lebih |

Dashboard memberi warna peringatan disk mulai 90%, berbeda dengan ambang notifikasi collector. Status dashboard saat ini ditentukan dari freshness, indikator offline yang dibaca, dan status layanan. Unit systemd gagal di luar daftar critical services ditampilkan terpisah; status ONLINE tidak berarti semua unit sehat.

Uji notifikasi manual (tanpa mematikan VPS):

```bash
osascript -e 'display notification "Monitoring test" with title "Wangun Security Monitor" sound name "Glass"'
```

Tes manual telah berhasil menampilkan notifikasi. Pengiriman otomatis dari konteks LaunchAgent ketika insiden nyata belum diuji end-to-end. Jangan sengaja mematikan layanan production untuk menguji alarm.

Laporan insiden berada di `incidents/`. Dashboard saat ini menampilkan ringkasan nama/awal laporan, bukan grafik historis lengkap. Saat MacBook offline, kejadian sementara dapat terlewat karena collector hanya mengambil snapshot terbaru, bukan seluruh event log VPS.

#### Keamanan

##### Kontrol yang diterapkan

- Dashboard hanya mendengarkan loopback, tanpa akses publik yang sengaja dibuka.
- SSH memakai key authentication dan strict host-key checking.
- Folder laporan dan script privat dibuat dengan permission terbatas pada instalasi awal.
- Monitor VPS menulis laporan dengan akses terbatas.
- Dashboard tidak menyediakan endpoint perubahan konfigurasi server.
- UFW, Fail2ban dan SSH key-only telah diterapkan pada VPS yang dipantau.

##### Pengelolaan informasi sensitif

Dokumentasi ini menggunakan placeholder untuk akses remote. Jangan commit private key, password, token, konfigurasi SSH nyata, IP infrastruktur, daftar IP ban, boot ID, hash key aktual, maupun laporan mentah. Jangan menganggap `.gitignore` menghapus rahasia yang sudah masuk Git history.

Contoh `.gitignore` bila kode dikembangkan menjadi repository:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
*.log
__pycache__/
state/
incidents/
config.local.*
ssh_config.local
```

Sebelum commit, pindahkan nilai akses yang tertanam dalam source ke konfigurasi privat dan periksa staged diff. Jangan memasukkan script collector existing secara mentah ke repository publik sebelum sanitasi.

##### Risiko tersisa

Collector awal menggunakan akses administrator yang sudah tersedia. Ini meningkatkan dampak kebocoran akses; migrasi ke akun read-only dan SSH key khusus dengan pembatasan command adalah rekomendasi, belum diterapkan. Dashboard loopback tidak memiliki autentikasi aplikasi; proses lokal yang dapat menjangkau port mungkin dapat membaca laporan. Jangan expose melalui reverse proxy atau bind `0.0.0.0` tanpa desain autentikasi dan otorisasi baru.

Monitoring bukan pengganti firewall, patching, backup, atau incident response. Laporan yang dibuat oleh server yang telah dikuasai administrator jahat bisa dimanipulasi. Kegagalan SSH tidak membuktikan VPS mati, dan statistik percobaan login tidak membuktikan serangan berhasil. Penyebab reboot berulang belum dipastikan.

#### Troubleshooting

| Gejala | Pemeriksaan / tindakan |
|---|---|
| Browser Unable to connect | Periksa LaunchAgent dashboard, error.log dan listener port 8765 |
| Dashboard stale | Periksa timestamp, collector, koneksi, waktu sistem dan timer VPS |
| Permission denied (publickey) | Periksa alias, akses, SSH agent/Keychain dalam konteks launchd; jangan menghapus passphrase atau menurunkan keamanan |
| Host key berubah | Hentikan koneksi dan verifikasi perubahan melalui jalur tepercaya |
| Collector not running | Normal bila periodik; cek runs, exit code dan freshness |
| Notifikasi tidak muncul | Periksa izin Notifications dan Focus; uji notifikasi manual |
| Address already in use | Identifikasi proses listener; jangan membunuh proses lain tanpa verifikasi |
| Python tidak ditemukan setelah upgrade | Periksa interpreter aktif dan perbarui ProgramArguments plist secara lokal |
| Certbot renewal failed | Audit sertifikat aktif dan log renewal secara terpisah; jangan hapus sertifikat massal |

Perintah diagnosis lokal:

```bash
BASE="$HOME/Library/Application Support/Wangun-Security-Reports"
lsof -nP -iTCP:8765 -sTCP:LISTEN
command -v python3
python3 --version
tail -20 "$BASE/dashboard/error.log"
tail -20 "$BASE/state/collector-error.log"
```

Log dapat memuat informasi sensitif. Sanitasi sebelum membagikannya. Jika dashboard perlu dimulai ulang setelah perbaikan konfigurasi, gunakan bootout/bootstrap seperti bagian pengoperasian.

#### Resource dan pemeliharaan

Hasil pengukuran MacBook saat pengujian 9 Desember 2026:

| Metrik | Hasil |
|---|---:|
| RSS proses Python dashboard | 17.760 KiB (sekitar 17,3 MiB) |
| CPU dashboard saat sampel | 0,0% |
| Total folder monitoring | 40 KiB |
| RAM MacBook | 16 GiB |
| Ruang SSD setelah pembersihan | 20 GiB tersedia |

Angka tersebut adalah snapshot, bukan batas maksimum atau jaminan konsumsi jangka panjang. Belum termasuk biaya sementara proses collector/SSH atau browser. Sebelumnya storage MacBook hampir penuh dan swap sekitar 7,18 GiB; pembersihan cache terpilih dan simulator membebaskan ruang tanpa menyentuh Codex, project, VM atau backup.

Pemeriksaan resource berkala:

```bash
BASE="$HOME/Library/Application Support/Wangun-Security-Reports"
df -h /System/Volumes/Data
memory_pressure -Q
sysctl vm.swapusage
du -sh "$BASE"
ps -axo pid,pcpu,pmem,rss,command |
    grep -E 'dashboard/server.py|bin/collector.sh' | grep -v grep
```

Pertahankan ruang SSD kosong yang memadai (target operasional 20–30 GiB bila memungkinkan). Log kejadian VPS memiliki rotasi sekitar 5 MB pada implementasi awal; folder insiden dan error log lokal belum memiliki kebijakan retensi otomatis yang terverifikasi. Arsipkan insiden sesuai kebutuhan investigasi dan batasi retensi setelah kebijakan disepakati. Jangan menghapus bukti keamanan aktif.

#### Pengujian dan batasan

| Pengujian | Status saat dokumentasi |
|---|---|
| Monitor VPS menghasilkan laporan baru | Terverifikasi |
| Collector periodik berjalan, exit code 0 | Terverifikasi |
| Dashboard HTTP lokal dan tampilan browser | Terverifikasi |
| Sepuluh layanan utama tampil active pada sampel | Terverifikasi |
| Notifikasi manual macOS | Terverifikasi |
| Resource dashboard | Terukur pada satu snapshot |
| Auto-start setelah restart nyata | Dikonfigurasi, belum diuji |
| Notifikasi otomatis insiden/recovery | Belum diuji end-to-end |
| Riwayat serangan saat MacBook offline | Belum lengkap |
| HTTP health check semua project | Belum diterapkan |
| Grafik historis CPU/RAM/disk | Belum diterapkan |
| Penyebab reboot berulang | Belum terkonfirmasi |

Catatan implementasi: dashboard awal memeriksa file penanda offline tertentu; kesesuaian nama penanda tersebut dengan collector harus diverifikasi. Stale report tetap merupakan indikator penting. Pencatatan perubahan pada VPS awal tidak mencakup seluruh lonjakan SSH/password dalam signature event; hitungan dari journal SSH juga dapat berbeda dari Fail2ban yang menggunakan auth.log. Jangan menggunakan dashboard ini sebagai satu-satunya bukti audit keamanan.

Checklist setelah restart: login macOS, pastikan jaringan aktif, periksa kedua LaunchAgent, buka dashboard, konfirmasi timestamp baru (bukan snapshot lama), dan periksa error log. Untuk pengujian alarm, gunakan lingkungan/fixture uji terisolasi agar layanan VPS tetap berjalan.

#### Roadmap

Usulan pengembangan (belum diimplementasikan):

1. Dedicated SSH key dan akun read-only dengan pembatasan command.
2. Pengujian alarm otomatis serta konsistensi offline/stale marker.
3. Sinkronisasi event history VPS dan retensi log lokal.
4. Monitoring HTTP endpoint per project dan expiry SSL.
5. Grafik historis, pencatatan latency, CPU/RAM/disk dan uptime.
6. Multi-server dengan konfigurasi privat, tanpa credential di source code.
7. Pengujian parser dan dashboard menggunakan fixture laporan sintetis.
8. Pemisahan template HTML/CSS, konfigurasi, collector, dan backend Python.
9. Audit SSH flooding dan investigasi reboot melalui log VPS serta provider.

---

Dokumentasi ini disusun dari instalasi, script dan hasil pengujian dalam percakapan. Tidak mencakup audit langsung terhadap file aktual MacBook/VPS. Versi publik sengaja tidak memuat detail akses dan credential infrastruktur. Lisensi distribusi source belum ditentukan; jangan mengasumsikan izin publikasi kode internal.
