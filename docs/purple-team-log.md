# Purple Team Log — Kelompok 13

## 1. Informasi Proyek

| Komponen | Detail |
|---|---|
| Proyek IoT | Replika backend IoT berbasis ThingsBoard dan PostgreSQL |
| Target Node | `ksserver` |
| IP Target | `192.168.13.5` |
| Attacker Node | CyberOps Workstation |
| Hostname Attacker | `labvm` |
| User Attacker | `devasc` |
| IP Attacker | `192.168.13.1` |
| Monitoring Node | Security Onion `so-mon-kel13` |
| Akses Monitoring | `https://100.114.146.117` |
| Jalur konektivitas | Tailscale VPN |
| Status dokumen | Living document |

Dokumen ini mencatat siklus Purple Team:

`Serang → Deteksi → Analisis → Respons → Verifikasi`

Setiap hasil pada dokumen ini harus didukung oleh output command, screenshot,
log Target Node, atau event pada Security Onion.

---

## 2. Aturan Status

Status yang digunakan:

- **Planned:** Pengujian belum dilaksanakan.
- **Executed:** Aktivitas Red Team telah dijalankan.
- **Detected:** Aktivitas terlihat pada Monitoring Node.
- **Not Detected:** Pengujian sudah dilakukan tetapi telemetry tidak ditemukan.
- **Partially Verified:** Sebagian hasil sudah terbukti, tetapi masih memerlukan
  pengujian tambahan.
- **Verified:** Serangan, deteksi, mitigasi, dan pengujian ulang sudah memiliki
  bukti yang konsisten.
- **Invalid Evidence:** Bukti tidak dapat digunakan, misalnya karena target IP
  salah atau konteks pengujian tidak dapat diverifikasi.

---

# Skenario 1 — Reconnaissance: Port and Service Scanning

## Informasi Skenario

| Atribut | Detail |
|---|---|
| ID | AP-01 |
| Kategori | Reconnaissance |
| Tools | Nmap |
| Target | `192.168.13.5` |
| Tujuan | Memetakan attack surface dan memverifikasi efektivitas UFW |

## Tahap 1 — Serang Baseline

Perintah yang dijalankan:

`nmap -sV -p 22,2222,80,443,8080,1883,8883,5432 192.168.13.5`

`sudo nmap -sS -p 1-1000 192.168.13.5`

Hasil baseline:

| Port | Status | Service | Keterangan |
|---:|---|---|---|
| 22/TCP | Filtered | SSH | Port SSH default tidak dapat diakses |
| 80/TCP | Open | HTTP/Nginx | Reverse proxy |
| 443/TCP | Open | HTTPS/Nginx | Reverse proxy TLS |
| 1883/TCP | Filtered pada hasil Nmap | MQTT | Hasil perlu dibandingkan dengan tes MQTT |
| 2222/TCP | Open | OpenSSH | SSH menggunakan port non-default |
| 5432/TCP | Filtered | PostgreSQL | Database tidak dapat diakses langsung |
| 8080/TCP | Open | ThingsBoard | Backend dapat diakses langsung |
| 8883/TCP | Filtered | Secure MQTT | Tidak dapat diakses dari Attacker Node |

Hasil SYN scan port 1–1000 menunjukkan port `80/TCP` dan `443/TCP` terbuka,
sedangkan 998 port lain berada dalam status filtered.

Port `8080/TCP` tidak termasuk hasil scan port 1–1000 karena nomor port tersebut
berada di luar rentang pengujian.

## Tahap 2 — Deteksi

Query Security Onion:

`source.ip:192.168.13.1 AND event.module:suricata`

Query khusus port 8080:

`source.ip:192.168.13.1 AND destination.ip:192.168.13.5 AND destination.port:8080`

Security Onion menemukan event dari:

- Source IP: `192.168.13.1`
- Destination IP: `192.168.13.5`
- Destination port: `8080/TCP`
- Dataset: `zeek.conn`
- Dataset: `suricata.alert`

Beberapa event Suricata memicu signature:

`ET EXPLOIT VMware Spring Cloud Directory Traversal (CVE-2020-5410)`

dan:

`ET HUNTING curl User-Agent to Dotted Quad`

Bukti monitoring:

`![Suricata Alert Port 8080](./monitoring/assets/MON-02-suricata-alert-port-8080.jpeg)`

`![Zeek dan Suricata Port 8080](./monitoring/assets/MON-04-port-8080-zeek-suricata.jpeg)`

**Status deteksi:** Detected

> Catatan: Kemunculan signature CVE hanya membuktikan bahwa pola traffic cocok
> dengan rule Suricata. Alert tidak otomatis membuktikan bahwa Target Node
> rentan terhadap CVE tersebut atau bahwa eksploitasi berhasil.

## Tahap 3 — Analisis

Nmap digunakan untuk mengidentifikasi port dan service yang dapat dijangkau dari
Attacker Node.

Sebagian besar port sudah dibatasi oleh UFW. Port SSH default, PostgreSQL, dan
secure MQTT tidak dapat diakses langsung.

Temuan utama adalah port `8080/TCP` masih dapat diakses langsung dari jaringan.
Port tersebut menyediakan akses langsung menuju ThingsBoard tanpa melalui
reverse proxy Nginx pada port 80 atau 443.

Root cause:

- Rule UFW masih mengizinkan akses menuju `8080/TCP`.
- Service ThingsBoard listen pada interface yang dapat dijangkau jaringan.
- Arsitektur reverse proxy belum sepenuhnya memaksa seluruh akses melewati
  Nginx.

## Tahap 4 — Respons

Mitigasi yang diterapkan:

`sudo ufw delete allow 8080/tcp`

`sudo ufw allow 80/tcp`

`sudo ufw allow 443/tcp`

`sudo ufw reload`

`sudo ufw status verbose`

Akses web diarahkan melalui Nginx sebagai reverse proxy.

## Tahap 5 — Verifikasi

Perintah verifikasi:

`nmap -p 80,443,8080 192.168.13.5`

Hasil:

| Port | Status setelah mitigasi |
|---:|---|
| 80/TCP | Open |
| 443/TCP | Open |
| 8080/TCP | Filtered |

Port `8080/TCP` tidak lagi dapat diakses langsung. Akses web tetap tersedia
melalui Nginx pada port 80 dan 443.

**Status skenario:** Verified

---

# Skenario 2 — Exploitation and Access

## Informasi Skenario

| Atribut | Detail |
|---|---|
| ID | AP-02 |
| Kategori | Exploitation / Access |
| Tools | Hydra dan curl |
| Target | SSH dan ThingsBoard |
| Tujuan | Menguji hardening SSH dan kredensial default ThingsBoard |

---

## Skenario 2A — SSH Brute-Force

### Tahap 1 — Serang

Perintah:

`hydra -l kelompok13 -P /tmp/pass.txt -s 2222 ssh://192.168.13.5 -t 2 -f`

Hasil:

`target ssh://192.168.13.5:2222/ does not support password authentication`

Hydra tidak dapat melanjutkan percobaan password karena server tidak menawarkan
password authentication.

### Tahap 2 — Deteksi

Query Security Onion:

`source.ip:192.168.13.1 AND destination.ip:192.168.13.5 AND destination.port:2222`

Hasil query:

- Total event: `0`
- Tidak ada data yang ditemukan pada rentang waktu yang digunakan.

Bukti:

`![SSH Port 2222 No Events](./monitoring/assets/MON-03-ssh-port-2222-no-events.jpeg)`

**Status deteksi:** Not Detected

Hasil ini tidak digunakan sebagai bukti keberhasilan monitoring SSH.

Kemungkinan penyebab:

- Hydra ditolak pada tahap negosiasi sebelum menghasilkan rangkaian percobaan
  password.
- Traffic tidak berada dalam rentang waktu query.
- Interface Monitoring Node tidak menerima traffic tersebut.
- Filter field atau timestamp perlu disesuaikan.

### Tahap 3 — Analisis

Kontrol SSH yang sudah berlaku:

- `PasswordAuthentication no`
- `PubkeyAuthentication yes`
- `PermitRootLogin no`
- SSH menggunakan port `2222/TCP`
- `MaxAuthTries` dikurangi dari 6 menjadi 3
- Fail2Ban jail `sshd` sudah aktif

Hydra tidak gagal karena salah satu password ditolak. Hydra gagal karena metode
password authentication tidak tersedia pada level protokol.

Kontrol utama yang menahan pengujian adalah public-key-only authentication.

### Tahap 4 — Respons

Tidak diperlukan mitigasi tambahan terhadap password brute-force karena
password authentication sudah dinonaktifkan.

Kontrol yang tetap dipertahankan:

- SSH public key authentication
- Direct root login disabled
- Fail2Ban
- UFW
- Port SSH non-default

### Tahap 5 — Verifikasi

Perintah yang sama dapat dijalankan kembali:

`hydra -l kelompok13 -P /tmp/pass.txt -s 2222 ssh://192.168.13.5 -t 2 -f`

Expected result:

`does not support password authentication`

Pengujian lain yang masih diperlukan:

1. Login user non-root menggunakan public key yang sah.
2. Percobaan direct root login.
3. Korelasi log autentikasi pada Target Node.
4. Query Security Onion dengan rentang waktu absolut sekitar waktu pengujian.

**Status skenario:** Partially Verified

Hardening SSH terbukti efektif, tetapi deteksi Security Onion belum berhasil
diverifikasi.

---

## Skenario 2B — Kredensial Default ThingsBoard

### Tahap 1 — Serang Baseline

Perintah:

`curl -s -i --max-time 10 -X POST http://192.168.13.5:8080/api/auth/login -H "Content-Type: application/json" -d '{"username":"sysadmin@thingsboard.org","password":"sysadmin"}'`

Hasil baseline:

- HTTP status: `200`
- Token autentikasi diterbitkan.
- Login berhasil sebagai System Administrator menggunakan kredensial default.

Kredensial default juga dapat digunakan melalui endpoint ThingsBoard yang
tersedia selama kondisi baseline.

### Tahap 2 — Deteksi

Query Security Onion:

`destination.port:8080 AND source.ip:192.168.13.1`

Security Onion menemukan traffic dari:

- Source: `192.168.13.1`
- Destination: `192.168.13.5`
- Destination port: `8080/TCP`

Event terlihat pada dataset:

- `zeek.conn`
- `suricata.alert`

Bukti:

`![Zeek dan Suricata Port 8080](./monitoring/assets/MON-04-port-8080-zeek-suricata.jpeg)`

**Status deteksi:** Detected

Telemetry membuktikan koneksi menuju ThingsBoard terlihat oleh Monitoring Node.
Telemetry tidak secara langsung membuktikan bahwa login berhasil. Keberhasilan
login dibuktikan oleh response HTTP 200 dan token ThingsBoard.

### Tahap 3 — Analisis

Kredensial default:

- Username: `sysadmin@thingsboard.org`
- Password awal: credential bawaan instalasi

berhasil digunakan untuk memperoleh akses System Administrator.

Dampak potensial:

- Mengelola tenant.
- Mengubah konfigurasi sistem.
- Mengakses data dan perangkat.
- Membuat atau menghapus resource.
- Membuat account atau token tambahan.

Root cause:

- Password bawaan vendor belum diganti setelah instalasi.
- Checklist hardening pada level aplikasi belum selesai.
- Hardening jaringan dan SSH tidak melindungi akun aplikasi yang masih
  menggunakan credential default.

### Tahap 4 — Respons

Password System Administrator diganti melalui mekanisme perubahan password
ThingsBoard.

Credential baru tidak dituliskan dalam repository, screenshot, atau dokumen.

Akses langsung menuju port 8080 juga dibatasi dan layanan web diarahkan melalui
Nginx HTTPS.

### Tahap 5 — Verifikasi

Verifikasi password lama:

- Expected result: HTTP `401 Unauthorized`

Verifikasi password baru:

- Expected result: HTTP `200`
- Token autentikasi diterbitkan.

Hasil yang dicatat:

- Password lama tidak lagi dapat digunakan.
- Password baru berhasil digunakan.
- Credential sensitif tidak didokumentasikan.

**Status skenario:** Verified

---

# Skenario 3 — Web, API, dan Protokol IoT

## Informasi Skenario

| Atribut | Detail |
|---|---|
| ID | AP-03 |
| Kategori | Web / API / Protokol IoT |
| Tools | Mosquitto client, Nikto, dan Gobuster |
| Target | MQTT broker dan ThingsBoard |
| Tujuan | Menguji akses MQTT dan permukaan aplikasi web |

---

## Skenario 3A — MQTT Broker Test

### Tahap 1 — Serang

Red Team mencoba melakukan subscription tanpa username, password, atau access
token menuju seluruh topic menggunakan wildcard `#`.

Perintah:

`mosquitto_sub -h 192.168.13.5 -p 1883 -t "#" -v -W 10`

Hasil:

`Connection error: Connection Refused: identifier rejected.`

Bukti:

`./redteam/evidence/AP-03-mqtt-subscribe-identifier-rejected.jpeg`

### Tahap 2 — Deteksi

Belum tersedia bukti Security Onion yang secara spesifik menunjukkan koneksi
MQTT menuju `1883/TCP`.

**Status deteksi:** Not Verified

### Tahap 3 — Analisis

Broker memberikan respons penolakan. Artinya, request mencapai endpoint atau
service MQTT pada kondisi pengujian tersebut.

Pesan `identifier rejected` secara spesifik menunjukkan client identifier
ditolak.

Hasil ini belum cukup untuk menyimpulkan bahwa:

- Anonymous access sepenuhnya dinonaktifkan.
- Username dan password diwajibkan.
- Access token ThingsBoard diwajibkan.
- ACL pada setiap topic bekerja.
- Publish telemetry palsu pasti ditolak.

Koneksi dapat dihentikan sebelum tahapan pemeriksaan credential dilakukan.

Terdapat perbedaan antara dua hasil:

- Nmap menunjukkan `1883/TCP filtered`.
- Mosquitto client menerima respons `identifier rejected`.

Perbedaan ini kemungkinan berasal dari perubahan kondisi UFW, waktu pengujian,
atau jalur koneksi. Urutan konfigurasi harus dicatat sebelum membuat kesimpulan
final.

### Tahap 4 — Respons

Belum ada mitigasi baru yang dapat diklaim hanya berdasarkan evidence ini.

Konfigurasi yang perlu diperiksa:

- Aturan client ID.
- Anonymous access.
- Device access token.
- Username dan password MQTT.
- ACL topic.
- Rule UFW port 1883.
- Interface tempat broker listen.

### Tahap 5 — Verifikasi

Ulangi pengujian menggunakan client identifier eksplisit:

`mosquitto_sub -h 192.168.13.5 -p 1883 -i redteam-test -t "#" -v -W 10`

Lakukan pembanding menggunakan credential atau access token perangkat yang sah.

Interpretasi:

- Jika koneksi tanpa credential ditolak tetapi koneksi sah berhasil, kontrol
  autentikasi bekerja.
- Jika koneksi tanpa credential berhasil, anonymous access masih tersedia.
- Jika tetap `identifier rejected`, konfigurasi client identifier perlu
  diperiksa.
- Jika timeout atau TCP connection refused, akses jaringan atau broker tidak
  tersedia.

**Status skenario:** Partially Verified

---

## Skenario 3B — Web Vulnerability Scan

### Tahap 1 — Serang

Perintah yang direncanakan atau dijalankan:

`nikto -h http://192.168.13.5:8080`

`gobuster dir -u http://192.168.13.5:8080 -w /tmp/common.txt -t 10`

### Tahap 2 — Hasil

Gobuster mendeteksi wildcard response. ThingsBoard sebagai single-page
application dapat memberikan response yang mirip untuk path yang tidak ada,
sehingga hasil enumerasi menjadi tidak reliable tanpa penanganan wildcard.

Nikto pada endpoint tertentu tidak berhasil memperoleh hasil pengujian yang
dapat digunakan sebagai temuan.

### Tahap 3 — Analisis

Pengujian belum membuktikan adanya direktori atau endpoint sensitif yang bocor.

Wildcard response bukan kerentanan, tetapi karakteristik routing aplikasi yang
membuat directory enumeration konvensional menghasilkan false positive.

### Tahap 4 — Respons

Tidak ada mitigasi baru yang diterapkan berdasarkan hasil ini.

Hardening web yang tetap dipertahankan:

- Nginx reverse proxy.
- Redirect HTTP menuju HTTPS.
- TLS pada port 443.
- `server_tokens off`.
- Security headers.
- Pembatasan akses langsung ke port 8080.

### Tahap 5 — Verifikasi Lanjutan

Pengujian berikutnya sebaiknya diarahkan pada:

- Endpoint API ThingsBoard yang spesifik.
- Validasi session dan token.
- Error handling API.
- HTTP security headers.
- Response pada path acak.
- Pengujian autentikasi dengan account dummy.

**Status skenario:** Partially Verified

---

# Ringkasan Status

| Skenario | Kategori | Deteksi Monitoring | Hasil Baseline | Mitigasi | Status |
|---|---|---|---|---|---|
| AP-01 Nmap scan | Reconnaissance | Detected pada port 8080 | Port 8080 terekspos | Port 8080 dibatasi | Verified |
| AP-02A SSH brute-force | Exploitation/Access | Not Detected | Ditolak pada level protokol | Kontrol existing dipertahankan | Partially Verified |
| AP-02B Default ThingsBoard credential | Exploitation/Access | Traffic 8080 detected | Login sysadmin berhasil | Password diganti dan 8080 dibatasi | Verified |
| AP-03A MQTT tanpa credential | IoT Protocol | Belum diverifikasi | Client identifier ditolak | Belum ada mitigasi baru | Partially Verified |
| AP-03B Web scan | Web/API | Belum diverifikasi | Tidak ada temuan signifikan | Hardening web dipertahankan | Partially Verified |

---

# Temuan Utama

## 1. Port ThingsBoard Terekspos Langsung

Port `8080/TCP` dapat diakses langsung pada kondisi baseline.

Mitigasi:

- Rule UFW untuk port 8080 dihapus.
- Akses web diarahkan melalui Nginx.
- Port 80 dan 443 tetap tersedia.
- Verifikasi menunjukkan port 8080 filtered.

## 2. Kredensial Default ThingsBoard

Credential bawaan ThingsBoard berhasil digunakan untuk memperoleh akses System
Administrator.

Mitigasi:

- Password diganti.
- Password lama tidak lagi diterima.
- Password baru berhasil digunakan.
- Credential tidak dituliskan dalam dokumentasi.

## 3. Hardening SSH Efektif

Hydra tidak dapat menjalankan password brute-force karena password
authentication tidak tersedia.

Kontrol:

- Public-key-only authentication.
- Direct root login disabled.
- Fail2Ban.
- UFW.
- SSH port non-default.

## 4. Monitoring Belum Merata

Security Onion berhasil melihat koneksi dan alert pada port 8080, tetapi query
port SSH 2222 tidak menemukan event.

Implikasi:

- Telemetry tidak boleh diasumsikan tersedia untuk seluruh service.
- Query harus menggunakan timestamp dan filter yang tepat.
- Visibility setiap service harus diuji secara terpisah.

## 5. MQTT Masih Membutuhkan Verifikasi

MQTT client ditolak dengan pesan `identifier rejected`, tetapi hasil tersebut
belum membuktikan autentikasi credential atau ACL topic secara lengkap.

---

# Evidence Index

## Red Team Evidence

| Evidence | Path |
|---|---|
| MQTT subscription rejected | `docs/redteam/evidence/AP-03-mqtt-subscribe-identifier-rejected.jpeg` |

## Monitoring Evidence

| Evidence | Path |
|---|---|
| Suricata alert port 8080 | `docs/monitoring/assets/MON-02-suricata-alert-port-8080.jpeg` |
| SSH port 2222 no event | `docs/monitoring/assets/MON-03-ssh-port-2222-no-events.jpeg` |
| Zeek and Suricata port 8080 | `docs/monitoring/assets/MON-04-port-8080-zeek-suricata.jpeg` |

## Hardening Evidence

Evidence hardening disimpan pada:

`docs/hardening/assets/`

Dokumen utama:

`docs/hardening/hardening-plan.md`

---

# Pekerjaan Lanjutan

1. Ulangi pengujian SSH dengan timestamp tercatat.
2. Cari log SSH pada Target Node dan Security Onion.
3. Ulangi MQTT test menggunakan client ID eksplisit.
4. Bandingkan koneksi MQTT tanpa credential dan dengan access token sah.
5. Dokumentasikan perubahan rule UFW secara kronologis.
6. Tambahkan screenshot login default ThingsBoard sebelum dan sesudah mitigasi.
7. Tambahkan output Nmap baseline dan verifikasi setelah port 8080 ditutup.
8. Pastikan seluruh evidence tidak memuat password, token, private key, atau
   credential sensitif.
9. Perbarui status hanya jika bukti implementasi dan verifikasinya tersedia.

---

# Kesimpulan

Purple Team Loop menunjukkan dua temuan yang sudah memiliki alur lengkap:

1. Port `8080/TCP` terekspos langsung dan berhasil dibatasi.
2. Kredensial default ThingsBoard berhasil digunakan dan kemudian diganti.

Hardening SSH terbukti efektif mencegah password brute-force, tetapi monitoring
SSH belum terverifikasi pada Security Onion.

Pengujian MQTT menunjukkan koneksi ditolak karena client identifier, tetapi
kontrol autentikasi MQTT masih memerlukan pengujian tambahan sebelum dapat
dinyatakan verified.
