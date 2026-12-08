# Incident Report — Kelompok 13

## 1. Informasi Laporan

| Atribut | Detail |
|---|---|
| Standar acuan | NIST SP 800-61 Rev. 2 |
| Incident ID | `IR-K13-001` |
| Judul insiden | Unauthorized Administrative Access pada ThingsBoard |
| Disusun oleh | Blue Team, Kelompok 13 |
| Tanggal insiden | 29 November 2026 |
| Status dokumen | Final |
| Lingkungan | Simulasi laboratorium |
| Tingkat keparahan | High |

> Laporan ini mendokumentasikan simulasi insiden pada lingkungan laboratorium
> milik kelompok. Tidak ada sistem produksi, data pribadi, atau sistem pihak
> lain yang menjadi target pengujian.

---

## 2. Executive Summary

Red Team berhasil memperoleh akses ke akun **System Administrator** pada
platform ThingsBoard yang berjalan di Target Node `ksserver`.

Akses diperoleh menggunakan kredensial default bawaan vendor yang belum diganti
sejak instalasi awal. Request autentikasi menghasilkan HTTP `200` dan token
autentikasi, sehingga membuktikan bahwa akun administrator dapat diakses
menggunakan kredensial bawaan.

Pengujian juga menemukan bahwa service ThingsBoard pada port `8080/TCP` dapat
diakses langsung tanpa melalui Nginx reverse proxy. Kondisi tersebut memperluas
attack surface dan memungkinkan kontrol HTTPS serta security headers pada
Nginx dilewati.

Blue Team melakukan containment dengan membatasi akses langsung menuju port
8080 dan mengarahkan akses aplikasi melalui Nginx. Akar masalah dihilangkan
dengan mengganti password default System Administrator.

Pada pengujian ulang, password lama tidak lagi diterima dan akses langsung
menuju port 8080 telah dibatasi.

---

## 3. Preparation

### 3.1 Lingkungan Pengujian

| Komponen | Detail |
|---|---|
| Attacker Node | `labvm` |
| IP Attacker | `192.168.13.1` |
| Target Node | `ksserver` |
| IP Target | `192.168.13.5` |
| Monitoring Node | Security Onion |
| Jalur konektivitas | Tailscale VPN |
| IoT Platform | ThingsBoard |
| Database | PostgreSQL |
| Reverse Proxy | Nginx |
| MQTT Broker | Mosquitto |
| Data | Dummy atau sintetis |

### 3.2 Scope

#### In Scope

- Target Node `192.168.13.5`
- ThingsBoard
- Nginx
- PostgreSQL
- Mosquitto MQTT Broker
- SSH
- UFW
- Security Onion
- Tailscale VPN

#### Out of Scope

- Sistem produksi
- Infrastruktur kampus di luar lingkungan lab
- Perangkat atau akun pihak lain
- Data pribadi atau data produksi
- Malware deployment
- Persistence
- Denial-of-service

### 3.3 Kontrol Awal

Kontrol keamanan yang telah disiapkan sebelum simulasi insiden meliputi:

- SSH public-key authentication
- Password authentication SSH dinonaktifkan
- Direct root login dinonaktifkan
- Fail2Ban untuk SSH
- UFW dengan default `deny incoming`
- PostgreSQL dibatasi ke localhost
- HTTPS melalui Nginx
- Perlindungan hak akses file konfigurasi ThingsBoard

Dokumentasi hardening tersedia pada:

`../hardening/hardening-plan.md`

---

## 4. Detection and Analysis

### 4.1 Deskripsi Insiden

Insiden berupa akses tidak sah terhadap akun **System Administrator**
ThingsBoard menggunakan kredensial default bawaan vendor.

Username administrator yang diuji:

`sysadmin@thingsboard.org`

Password tidak dicantumkan dalam laporan final dan ditulis sebagai:

`[REDACTED — default vendor credential]`

Insiden ditemukan melalui pengujian penetrasi internal yang dijalankan Red Team
sebagai bagian dari Attack Plan Fase 2. Pengujian ini bukan serangan dari pihak
eksternal, tetapi tetap didokumentasikan menggunakan alur incident response.

### 4.2 Timeline

> Seluruh waktu menggunakan WIB atau UTC+7. Timestamp perlu disesuaikan jika
> evidence asli menggunakan zona waktu berbeda.

| Tahap | Waktu |
|---|---|
| Percobaan login dengan kredensial default | 29 November 2026, sekitar 12:51–12:52 WIB |
| Konfirmasi akses berhasil dan token diperoleh | 29 November 2026, sekitar 12:51–12:52 WIB |
| Traffic menuju port 8080 dianalisis | 29 November 2026, setelah autentikasi |
| Password administrator diganti | 29 November 2026, setelah temuan dikonfirmasi |
| Password lama diuji ulang | 29 November 2026 |
| Password baru diuji | 29 November 2026 |
| Akses langsung port 8080 diuji ulang | 29 November 2026 |

Rangkaian menunjukkan bahwa akses administratif dapat diperoleh dalam waktu
singkat setelah Target Node dapat dijangkau dari jaringan lab.

### 4.3 Aset Terdampak

#### Akun System Administrator ThingsBoard

Akun memiliki tingkat privilege tertinggi pada platform dan dapat digunakan
untuk:

- Mengelola tenant
- Mengelola user
- Mengelola perangkat
- Mengakses dashboard
- Melihat atau mengubah konfigurasi sistem
- Membuat resource dan token tambahan

#### Data Operasional IoT

Data perangkat, telemetry, dan dashboard berpotensi dibaca atau diubah karena
akun administrator mempunyai akses luas terhadap platform.

#### Backend API

Endpoint berikut berkaitan langsung dengan insiden:

- `/api/auth/login`
- `/api/auth/changePassword`

#### Service ThingsBoard

Service dapat diakses langsung melalui port `8080/TCP` sebelum mitigasi,
sehingga akses tidak harus melewati Nginx reverse proxy.

### 4.4 Metode Deteksi

Insiden pertama kali diidentifikasi oleh Red Team saat menjalankan pengujian
kredensial default.

Keberhasilan autentikasi dibuktikan oleh:

- Response HTTP `200`
- Token autentikasi dari ThingsBoard
- Akses menggunakan akun System Administrator

Monitoring jaringan menggunakan query:

`destination.port:8080 AND source.ip:192.168.13.1`

Security Onion menemukan traffic:

- Source IP: `192.168.13.1`
- Destination IP: `192.168.13.5`
- Destination port: `8080/TCP`
- Dataset: `zeek.conn`
- Dataset: `suricata.alert`

Evidence monitoring:

`../monitoring/assets/MON-02-suricata-alert-port-8080.jpeg`

`../monitoring/assets/MON-04-port-8080-zeek-suricata.jpeg`

> Event Security Onion membuktikan adanya koneksi menuju ThingsBoard.
> Keberhasilan autentikasi tidak ditentukan dari event jaringan tersebut,
> tetapi dari response HTTP dan token ThingsBoard.

### 4.5 Tingkat Keparahan

**Severity: High**

Dasar penilaian:

- Akses yang diperoleh memiliki privilege administratif tertinggi.
- Penggunaan kredensial default tidak membutuhkan eksploitasi kompleks.
- Dampak potensial mencakup confidentiality, integrity, dan availability.
- Lingkungan simulasi menggunakan data dummy sehingga dampak aktual terbatas.
- Tidak ditemukan perubahan data, persistence, atau gangguan service aktual.

### 4.6 Impact Assessment

#### Confidentiality

Pihak tidak sah berpotensi melihat data perangkat, telemetry, dashboard, user,
tenant, dan konfigurasi platform.

#### Integrity

Pihak tidak sah berpotensi mengubah atau menghapus konfigurasi, user, device,
dashboard, dan resource lain.

#### Availability

Pihak tidak sah berpotensi menonaktifkan service, menghapus resource, atau
mengubah konfigurasi sehingga backend tidak dapat digunakan.

#### Dampak Aktual

- Tidak ada sistem produksi yang terdampak.
- Tidak ada data nyata yang digunakan.
- Tidak ada persistence yang dibuat.
- Tidak ada data yang sengaja dihapus atau dimodifikasi.
- Akses digunakan hanya untuk membuktikan kelemahan dan melakukan mitigasi.

### 4.7 Root Cause Analysis

#### Root Cause Utama

Kredensial default System Administrator ThingsBoard belum diganti setelah
instalasi awal.

Tidak terdapat prosedur deployment yang mewajibkan penggantian seluruh
kredensial bawaan sebelum service dihubungkan ke jaringan lab.

#### Faktor Pendukung

1. Port `8080/TCP` dapat diakses langsung tanpa melewati Nginx.
2. Checklist hardening awal lebih berfokus pada SSH dan firewall host.
3. Belum tersedia alert khusus untuk autentikasi administratif ThingsBoard.
4. Rate limiting atau account lockout pada autentikasi aplikasi belum
   diverifikasi.
5. Validasi kredensial default baru dilakukan setelah service tersedia.

---

## 5. Containment

Containment dilakukan untuk membatasi akses langsung menuju ThingsBoard.

Perintah yang digunakan:

~~~bash
sudo ufw delete allow 8080/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw reload
sudo ufw status verbose
~~~

Tujuan containment:

- Menghapus akses langsung menuju ThingsBoard pada port `8080/TCP`
- Mengarahkan akses web melalui Nginx
- Mempertahankan layanan HTTP untuk redirect
- Mempertahankan layanan HTTPS pada port 443

Akses langsung ke database PostgreSQL juga tetap dibatasi pada localhost.

---

## 6. Eradication

Akar masalah dihilangkan dengan mengganti password default System Administrator
ThingsBoard.

Proses perubahan password menggunakan endpoint resmi ThingsBoard.

Contoh request yang telah disanitasi:

~~~bash
curl -X POST https://192.168.13.5/api/auth/changePassword \
  -H "Content-Type: application/json" \
  -H "X-Authorization: Bearer [REDACTED]" \
  -d '{
    "currentPassword": "[REDACTED]",
    "newPassword": "[REDACTED]"
  }'
~~~

Tindakan eradication:

1. Mengganti password default administrator.
2. Memastikan password baru tidak tersimpan di repository.
3. Memastikan token autentikasi tidak terlihat pada screenshot.
4. Membatasi akses langsung menuju backend.
5. Mempertahankan HTTPS melalui Nginx.
6. Meninjau credential default pada PostgreSQL dan Mosquitto.

---

## 7. Recovery and Verification

### 7.1 Verifikasi Autentikasi

Pengujian ulang dilakukan terhadap endpoint autentikasi ThingsBoard.

Expected result:

| Pengujian | Hasil yang Diharapkan |
|---|---|
| Login menggunakan password lama | HTTP `401 Unauthorized` |
| Login menggunakan password baru | HTTP `200` dan token diterbitkan |

Status hanya dinyatakan **Verified** apabila response tersebut tersedia sebagai
evidence dalam repository.

### 7.2 Verifikasi Network Exposure

Pengujian ulang dilakukan menggunakan Nmap:

~~~bash
nmap -p 80,443,8080 192.168.13.5
~~~

Expected result:

| Port | Expected Status |
|---:|---|
| 80/TCP | Open |
| 443/TCP | Open |
| 8080/TCP | Filtered atau tidak dapat diakses |

### 7.3 Verifikasi Service

Setelah containment dan eradication:

- ThingsBoard tetap dapat diakses melalui Nginx HTTPS.
- PostgreSQL tetap dapat digunakan oleh aplikasi secara lokal.
- SSH administrator tetap menggunakan public key.
- UFW tetap aktif.
- Security Onion tetap menerima telemetry untuk traffic yang terlihat.

### 7.4 Status Verifikasi

| Kontrol | Status |
|---|---|
| Password default diganti | Implemented |
| Password lama ditolak | Verified jika evidence tersedia |
| Password baru berhasil | Verified jika evidence tersedia |
| Port 8080 dibatasi | Verified jika output Nmap tersedia |
| Port 80 dan 443 tetap tersedia | Verified jika output Nmap tersedia |
| Traffic port 8080 terlihat di Security Onion | Verified |
| PostgreSQL tidak dapat diakses remote | Verified |

---

## 8. Post-Incident Activity

### 8.1 Lessons Learned

1. Kredensial default harus diganti segera setelah instalasi.
2. Hardening jaringan tidak menggantikan application security.
3. Reverse proxy hanya efektif jika akses langsung ke backend dibatasi.
4. Alert IDS tidak otomatis membuktikan bahwa autentikasi atau eksploitasi
   berhasil.
5. Aktivitas Red Team dan Blue Team harus menggunakan timestamp yang
   disinkronkan.
6. Setiap kontrol harus memiliki evidence before, after, dan verification.
7. Secret, password, token, serta private key tidak boleh masuk repository.
8. Monitoring harus diuji per service dan protokol.

### 8.2 Rekomendasi Prioritas Tinggi

- Wajibkan penggantian seluruh kredensial default setelah instalasi.
- Batasi akses langsung menuju port backend seperti `8080/TCP`.
- Arahkan akses web melalui HTTPS.
- Terapkan checklist deployment untuk seluruh service.
- Audit credential ThingsBoard, PostgreSQL, dan Mosquitto.
- Tambahkan alert untuk autentikasi administratif ThingsBoard.

### 8.3 Rekomendasi Prioritas Menengah

- Terapkan rate limiting atau account lockout pada endpoint autentikasi.
- Korelasikan login berhasil dan gagal dengan source IP.
- Aktifkan audit log administratif ThingsBoard.
- Review rule UFW secara berkala.
- Verifikasi konfigurasi MQTT menggunakan client ID dan access token.
- Uji visibility Security Onion untuk setiap service.

---

## 9. Evidence Index

| ID | Evidence | Lokasi |
|---|---|---|
| EV-01 | Suricata alert untuk traffic port 8080 | `../monitoring/assets/MON-02-suricata-alert-port-8080.jpeg` |
| EV-02 | Metadata Zeek dan Suricata port 8080 | `../monitoring/assets/MON-04-port-8080-zeek-suricata.jpeg` |
| EV-03 | UFW sebelum diaktifkan | `../hardening/assets/H-05-ufw-before.jpeg` |
| EV-04 | UFW setelah diaktifkan | `../hardening/assets/H-05-ufw-after.jpeg` |
| EV-05 | Hardening SSH sebelum perubahan | `../hardening/assets/H-02-H-04A-ssh-before.jpeg` |
| EV-06 | Hardening SSH setelah perubahan | `../hardening/assets/H-02-H-04A-ssh-after.jpeg` |
| EV-07 | PostgreSQL dibatasi ke localhost | `../hardening/assets/H-09-postgres-localhost.jpeg.jpeg` |
| EV-08 | Verifikasi PostgreSQL tidak dapat diakses remote | `../hardening/assets/H-09-postgresql-restriction.jpeg` |

Evidence berikut perlu ditambahkan menggunakan nama file aktual:

| ID | Evidence | Status |
|---|---|---|
| EV-09 | Login default ThingsBoard menghasilkan HTTP 200 | Pending path |
| EV-10 | Login password lama menghasilkan HTTP 401 | Pending path |
| EV-11 | Login password baru menghasilkan HTTP 200 | Pending path |
| EV-12 | Nmap sebelum mitigasi port 8080 | Pending path |
| EV-13 | Nmap setelah mitigasi port 8080 | Pending path |

---

## 10. Referensi Silang

Dokumen teknis terkait:

- Purple Team Log: `../purple-team-log.md`
- Attack Plan: `../redteam/attack_plan.md`
- Hardening Plan: `../hardening/hardening-plan.md`
- Monitoring Plan: `../monitoring/monitoring-plan.md`
- Monitoring Evidence: `../monitoring/assets/`
- Hardening Evidence: `../hardening/assets/`
- Red Team Evidence: `../redteam/evidence/`

---

## 11. Kesimpulan

Simulasi insiden membuktikan bahwa penggunaan kredensial default pada akun
System Administrator ThingsBoard menciptakan risiko akses administratif tidak
sah dengan dampak potensial terhadap confidentiality, integrity, dan
availability.

Insiden berhasil dibatasi dengan menutup akses langsung menuju port 8080 dan
mengarahkan akses aplikasi melalui Nginx HTTPS. Akar masalah ditangani dengan
mengganti password default administrator.

Security Onion memberikan visibility terhadap traffic menuju port 8080 melalui
event Zeek dan Suricata. Namun, keberhasilan autentikasi tetap harus dibuktikan
melalui response aplikasi dan token ThingsBoard.

Insiden dinyatakan **Contained and Remediated** dalam lingkungan simulasi.
Status **Verified** hanya diberikan untuk kontrol yang telah memiliki evidence
pengujian ulang di repository.
