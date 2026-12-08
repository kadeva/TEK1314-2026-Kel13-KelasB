# PBL Keamanan Siber TEK1314  
## Simulasi Purple Team pada Replika Backend IoT

Repository ini berisi dokumentasi akhir Project-Based Learning mata kuliah **TEK1314 Keamanan Siber** Kelompok 13.

Proyek menerapkan pendekatan **Purple Team** pada replika backend sistem IoT monitoring suhu dan kelembapan. Lingkungan simulasi terdiri dari Attacker Node, Target Node, dan Monitoring Node yang digunakan untuk melakukan hardening, pengujian keamanan, monitoring, mitigasi, dan verifikasi ulang.

Seluruh pengujian dilakukan pada lingkungan laboratorium milik kelompok menggunakan data dummy. Tidak ada sistem produksi, data pribadi, atau perangkat pihak lain yang menjadi target pengujian.

---

## Anggota Kelompok

| Anggota | Peran | Tanggung Jawab |
|---|---|---|
| Kabirudevalzah Koharu | Project Lead | Koordinasi, integrasi dokumentasi, repository, topologi, logbook, presentasi, dan finalisasi artefak |
| Izzy Ahnaf | Infrastructure / Blue Team | Target Node, ThingsBoard, PostgreSQL, Security Onion, dan konfigurasi service |
| Bintang Afdhal Ramadani | Blue Team | Hardening, monitoring, baseline traffic, dan analisis evidence |
| Syahrial Iskandar | Red Team | Attack Plan, eksekusi pengujian, pencatatan hasil, dan evidence Red Team |

Kontribusi aktual setiap anggota dicatat secara kronologis pada *A potentially unsafe link has been removed*.

---

# 1. Ringkasan Proyek

Sistem IoT yang direplikasi adalah sistem monitoring suhu dan kelembapan menggunakan sensor DHT11/DHT22.

Alur sistem secara konseptual:

```text
DHT11/DHT22
      ↓
IoT Device / Gateway
      ↓ HTTP REST / MQTT
Backend IoT
      ↓
Database
      ↓
Web Dashboard
```

Pada lingkungan laboratorium, data sensor digantikan dengan data dummy yang merepresentasikan:

- Device ID
- Nilai suhu
- Nilai kelembapan
- Timestamp
- Status perangkat

Backend replika dibangun pada Ubuntu Server menggunakan ThingsBoard, PostgreSQL, Nginx, dan Mosquitto MQTT Broker.

---

# 2. Tujuan Proyek

Proyek ini bertujuan untuk:

1. Membangun replika backend IoT yang aman dan terisolasi.
2. Mengidentifikasi attack surface pada service backend.
3. Menerapkan hardening pada sistem operasi, SSH, firewall, database, dan aplikasi.
4. Menyusun serta menjalankan skenario pengujian Red Team.
5. Memonitor aktivitas pengujian menggunakan Security Onion.
6. Melakukan analisis, mitigasi, dan pengujian ulang melalui Purple Team Loop.
7. Mendokumentasikan evidence sebelum, sesudah, dan setelah verifikasi kontrol.

---

# 3. Arsitektur Simulasi

Lingkungan simulasi terdiri dari tiga node utama:

| Node | Hostname | Platform | IP | Fungsi |
|---|---|---|---|---|
| Attacker Node | `RED-KALI` / `labvm` | Kali Linux / CyberOps Workstation | `192.168.13.1` | Menjalankan pengujian Red Team |
| Target Node | `SRV-IOT` / `ksserver` | Ubuntu Server | `192.168.13.5` | Menjalankan replika backend IoT |
| Monitoring Node | `SOC-ONION` | Security Onion | Tailscale IP | Monitoring traffic dan alert |

Diagram topologi tersedia pada:

*A potentially unsafe link has been removed*

Dokumen desain:

- *A potentially unsafe link has been removed*
- *A potentially unsafe link has been removed*

---

# 4. Tech Stack

| Lapisan | Teknologi | Fungsi |
|---|---|---|
| Sistem Operasi | Ubuntu Server | Target Node |
| IoT Platform | ThingsBoard | Dashboard dan manajemen perangkat IoT |
| Reverse Proxy | Nginx | HTTPS, redirect, dan security headers |
| Database | PostgreSQL | Penyimpanan data backend |
| MQTT Broker | Mosquitto | Komunikasi publish/subscribe IoT |
| Remote Administration | OpenSSH | Administrasi server berbasis public key |
| Host Firewall | UFW | Pembatasan koneksi masuk |
| Brute-force Protection | Fail2Ban | Pembatasan percobaan autentikasi SSH |
| Monitoring | Security Onion | Zeek metadata dan Suricata alert |
| Private Network | Tailscale | Konektivitas privat antarnode |
| Red Team Tools | Nmap, Hydra, curl, Gobuster, Nikto, Mosquitto client | Security testing |

---

# 5. Fase Proyek

## Fase 1: Baseline dan Hardening

Aktivitas utama:

- Perancangan topologi dan IP plan
- Deployment Target Node
- Instalasi dan konfigurasi backend IoT
- Hardening SSH
- Aktivasi Fail2Ban
- Aktivasi UFW
- Pembatasan akses PostgreSQL
- Aktivasi HTTPS melalui Nginx
- Perlindungan file konfigurasi ThingsBoard
- Penyusunan baseline dan evidence before-after

Dokumen terkait:

- *A potentially unsafe link has been removed*
- *A potentially unsafe link has been removed*

## Fase 2: Vulnerability Assessment

Aktivitas utama:

- Port dan service reconnaissance
- Pengujian autentikasi SSH
- Pengujian kredensial default ThingsBoard
- Pengujian web dan API
- Pengujian protokol MQTT
- Monitoring traffic melalui Security Onion
- Analisis temuan dan root cause

Dokumen terkait:

- *A potentially unsafe link has been removed*
- *A potentially unsafe link has been removed*

## Fase 3: Incident Response

Aktivitas utama:

- Klasifikasi insiden
- Penyusunan timeline
- Analisis dampak
- Root cause analysis
- Containment
- Eradication
- Recovery
- Verification
- Lessons learned
- Rekomendasi pengembangan

Artefak akhir:

- *A potentially unsafe link has been removed*
- *A potentially unsafe link has been removed*

---

# 6. Hardening yang Diterapkan

## Access and Authentication

- Direct root login melalui SSH dinonaktifkan.
- SSH menggunakan public-key authentication.
- Password authentication SSH dinonaktifkan.
- `MaxAuthTries` dikurangi dari 6 menjadi 3.
- `MaxStartups` diperketat dari `10:30:100` menjadi `5:30:20`.
- SSH dipindahkan ke port `2222/TCP`.
- Fail2Ban diaktifkan untuk service SSH.
- Fail2Ban menggunakan `maxretry = 5` dan `bantime = 3600` detik.

## Network and Services

- UFW diaktifkan.
- Default incoming policy menggunakan `deny`.
- Logging UFW diaktifkan.
- Port service dibatasi berdasarkan kebutuhan.
- Akses langsung menuju ThingsBoard pada port 8080 dibatasi.
- Akses web diarahkan melalui Nginx pada port 80 dan 443.
- PostgreSQL dibatasi agar hanya listen pada localhost.

## Data and Application

- HTTPS diaktifkan melalui Nginx.
- HTTP diarahkan menuju HTTPS.
- Credential tidak ditampilkan dalam repository.
- Hak akses file konfigurasi ThingsBoard dibatasi.
- Password default System Administrator ThingsBoard diganti.
- PostgreSQL tidak dapat diakses langsung dari Attacker Node.
- Security headers diterapkan melalui reverse proxy.
- Informasi versi Nginx dibatasi menggunakan `server_tokens off`.

Evidence hardening tersedia pada:

*A potentially unsafe link has been removed*

---

# 7. Attack Plan dan Hasil Pengujian

## AP-01: Network Reconnaissance

**Tools:** Nmap  
**Target:** Target Node `192.168.13.5`

Tujuan:

- Mengidentifikasi port terbuka.
- Mengidentifikasi service aktif.
- Memverifikasi efektivitas UFW.
- Memetakan attack surface.

Temuan utama:

- Port 80 dan 443 tersedia untuk layanan web.
- SSH menggunakan port 2222.
- PostgreSQL tidak dapat diakses langsung.
- Port 8080 sebelumnya dapat diakses langsung dan kemudian dibatasi.

## AP-02: Exploitation and Access

**Tools:** Hydra dan curl  
**Target:** SSH dan autentikasi ThingsBoard

Hasil:

- Hydra tidak dapat menjalankan brute force karena password authentication SSH tidak tersedia.
- Kredensial default ThingsBoard berhasil digunakan pada kondisi baseline.
- Password default kemudian diganti.
- Password lama tidak lagi diterima setelah mitigasi.

## AP-03: Web, API, dan Protokol IoT

**Tools:** Gobuster, Nikto, curl, dan Mosquitto client

Hasil:

- Gobuster menghasilkan wildcard response sehingga hasil enumerasi tidak dianggap sebagai kerentanan terkonfirmasi.
- Percobaan koneksi MQTT menghasilkan `identifier rejected`.
- Hasil MQTT masih memerlukan pengujian tambahan menggunakan client ID dan credential yang valid.
- Akses aplikasi diarahkan melalui Nginx HTTPS.

Detail lengkap tersedia pada:

*A potentially unsafe link has been removed*

---

# 8. Monitoring dan Detection

Security Onion digunakan untuk mencari traffic dari Attacker Node menuju Target Node.

Monitoring berhasil menemukan traffic:

```text
Source IP      : 192.168.13.1
Destination IP : 192.168.13.5
Destination    : 8080/TCP
```

Event ditemukan pada:

- `zeek.conn`
- `suricata.alert`

Beberapa signature Suricata yang muncul:

- `ET EXPLOIT VMware Spring Cloud Directory Traversal (CVE-2020-5410)`
- `ET HUNTING curl User-Agent to Dotted Quad`

Kemunculan signature hanya menunjukkan bahwa pola traffic cocok dengan rule Suricata. Alert tidak otomatis membuktikan bahwa eksploitasi berhasil atau Target Node rentan terhadap CVE tersebut.

Query monitoring untuk SSH port 2222 belum menemukan event. Oleh karena itu, monitoring SSH dicatat sebagai **Not Detected**, bukan sebagai keberhasilan deteksi.

Evidence monitoring tersedia pada:

*A potentially unsafe link has been removed*

---

# 9. Temuan Utama

## 9.1 Kredensial Default ThingsBoard

Kredensial default System Administrator masih aktif pada kondisi baseline.

Risiko:

- Pengambilalihan akun administrator
- Perubahan konfigurasi sistem
- Akses terhadap device dan data IoT
- Pembuatan account atau token tambahan

Mitigasi:

- Mengganti password default.
- Tidak menyimpan credential baru dalam repository.
- Melakukan verifikasi bahwa password lama tidak lagi diterima.

## 9.2 Eksposur Langsung Port 8080

ThingsBoard sebelumnya dapat diakses langsung melalui port `8080/TCP`.

Risiko:

- Bypass reverse proxy Nginx
- Bypass HTTPS dan security headers
- Penambahan attack surface

Mitigasi:

- Menghapus akses langsung port 8080 dari UFW.
- Mengarahkan akses melalui Nginx.
- Mempertahankan layanan web pada port 80 dan 443.

## 9.3 Monitoring Tidak Merata

Traffic port 8080 berhasil ditemukan di Security Onion, sedangkan traffic SSH port 2222 belum ditemukan.

Implikasi:

- Visibility harus diuji per service.
- Timestamp Red Team dan Blue Team perlu disinkronkan.
- Monitoring tidak boleh diasumsikan bekerja untuk seluruh protokol.

## 9.4 MQTT Belum Terverifikasi Sepenuhnya

Respons `identifier rejected` membuktikan bahwa client identifier ditolak, tetapi belum membuktikan bahwa anonymous access, credential, access token, dan ACL topic bekerja secara lengkap.

---

# 10. Purple Team Loop

Siklus yang digunakan:

```text
Attack
  ↓
Detection
  ↓
Analysis
  ↓
Mitigation
  ↓
Retest
```

Contoh penerapan:

```text
Port 8080 ditemukan terbuka
→ Traffic terlihat di Security Onion
→ Exposure langsung dianalisis
→ Rule UFW diperketat
→ Nmap dijalankan kembali
→ Port 8080 menjadi filtered
```

```text
Credential default ThingsBoard berhasil digunakan
→ Traffic autentikasi terlihat menuju port 8080
→ Konfigurasi default dianalisis
→ Password administrator diganti
→ Password lama diuji kembali
→ Password lama ditolak
```

---

# 11. Incident Response

Insiden utama yang didokumentasikan adalah:

> **Risiko akses administratif tidak sah akibat kredensial default ThingsBoard dan eksposur langsung service pada port 8080.**

Incident Report mencakup:

- Executive Summary
- Scope
- Timeline
- Detection and Analysis
- Root Cause
- Impact Assessment
- Containment
- Eradication
- Recovery
- Verification
- Lessons Learned
- Recommendations

Incident Report final:

*A potentially unsafe link has been removed*

---

# 12. Artefak Final

| Artefak | Lokasi |
|---|---|
| Incident Report | *A potentially unsafe link has been removed* |
| Video Demo | **Tambahkan tautan video di bagian ini** |
| Final Presentation | *A potentially unsafe link has been removed* |
| Purple Team Log | *A potentially unsafe link has been removed* |
| Hardening Plan | *A potentially unsafe link has been removed* |
| Monitoring Plan | *A potentially unsafe link has been removed* |
| Attack Plan | *A potentially unsafe link has been removed* |
| Topologi | *A potentially unsafe link has been removed* |
| Project Logbook | *A potentially unsafe link has been removed* |

---

# 13. Video Demo

Video demonstrasi mencakup:

1. Penjelasan topologi.
2. Kondisi Target Node.
3. Hardening utama.
4. Eksekusi skenario Red Team.
5. Monitoring pada Security Onion.
6. Mitigasi.
7. Pengujian ulang.
8. Kesimpulan.

Tautan video:

```text
Tambahkan tautan OneDrive, Google Drive, atau YouTube Unlisted di sini.
```

Jika file video berukuran kecil dan disimpan dalam repository:

*A potentially unsafe link has been removed*

---

# 14. Struktur Repository

```text
.
├── README.md
├── LOGBOOK.md
└── docs/
    ├── design/
    │   ├── topology.jpeg
    │   ├── ip-plan.md
    │   └── architecture.md
    │
    ├── hardening/
    │   ├── hardening-plan.md
    │   └── assets/
    │
    ├── monitoring/
    │   ├── monitoring-plan.md
    │   └── assets/
    │
    ├── redteam/
    │   ├── attack_plan.md
    │   └── evidence/
    │
    ├── blueteam/
    │   └── evidence/
    │
    ├── purple-team-log.md
    │
    ├── final/
    │   ├── incident_report.pdf
    │   └── video_demo.mp4
    │
    └── presentation-final/
        └── slides.pdf
```

Folder lama tetap dipertahankan agar riwayat proyek sejak Fase 1 dapat ditelusuri.

---

# 15. Status Akhir

| Komponen | Status |
|---|---|
| Replikasi Target Node | Completed |
| SSH Hardening | Implemented |
| Fail2Ban | Implemented |
| UFW | Implemented |
| PostgreSQL Restriction | Implemented |
| HTTPS Reverse Proxy | Implemented |
| ThingsBoard Credential Mitigation | Implemented |
| Nmap Reconnaissance | Completed |
| SSH Authentication Test | Completed |
| ThingsBoard Credential Test | Completed |
| MQTT Test | Partially Verified |
| Security Onion Monitoring Port 8080 | Detected |
| Security Onion Monitoring SSH | Not Detected |
| Purple Team Log | Completed |
| Incident Report | In Progress |
| Video Demo | In Progress |
| Final Presentation | In Progress |

---

# 16. Batasan

- Monitoring Security Onion belum merata pada seluruh service.
- SSH port 2222 belum berhasil ditemukan pada Security Onion Hunt.
- Pengujian autentikasi MQTT belum sepenuhnya terverifikasi.
- Beberapa evidence masih membutuhkan korelasi timestamp.
- Hasil Suricata tidak digunakan sebagai bukti eksploitasi berhasil tanpa validasi tambahan.
- Seluruh hasil hanya berlaku untuk lingkungan simulasi kelompok.

---

# 17. Lessons Learned

1. Credential default harus diganti segera setelah instalasi.
2. Service internal tidak boleh terekspos langsung jika sudah menggunakan reverse proxy.
3. Firewall dan SSH hardening tidak menggantikan application security.
4. Alert IDS harus divalidasi sebelum dinyatakan sebagai insiden.
5. Monitoring harus diuji per service dan protokol.
6. Perbedaan antara `Implemented` dan `Verified` harus didokumentasikan.
7. Evidence before-after diperlukan untuk membuktikan perubahan.
8. Purple Team Loop membantu menghubungkan hasil pengujian dengan perbaikan yang terukur.

---

# 18. Kesimpulan

Proyek berhasil membangun lingkungan simulasi Purple Team untuk replika backend IoT berbasis ThingsBoard.

Hardening SSH, Fail2Ban, UFW, PostgreSQL, HTTPS, dan file konfigurasi berhasil mengurangi attack surface Target Node. Pengujian Red Team menemukan dua temuan utama, yaitu eksposur langsung port 8080 dan penggunaan kredensial default ThingsBoard.

Mitigasi dilakukan dengan membatasi port backend, mengarahkan akses melalui Nginx HTTPS, dan mengganti password default. Pengujian ulang menunjukkan peningkatan keamanan tanpa menghilangkan fungsi utama backend IoT.

Security Onion berhasil memberikan visibility terhadap traffic port 8080 melalui Zeek dan Suricata. Namun, monitoring SSH dan verifikasi autentikasi MQTT masih menjadi pekerjaan lanjutan.
