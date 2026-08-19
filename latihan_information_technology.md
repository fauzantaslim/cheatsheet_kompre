# 📝 Soal Latihan Aktif — Information Technology
> **Format:** Soal pilihan ganda + essay singkat — seperti ujian tertulis
> Coba jawab dulu SEBELUM buka jawaban!

---

## 🔵 Soal 1 — Komponen Hardware

**Soal:**
Sebutkan dan jelaskan **3 komponen CPU** beserta fungsinya masing-masing!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Komponen | Kepanjangan | Fungsi |
|----------|-------------|--------|
| **ALU** | Arithmetic Logic Unit | Melakukan operasi aritmatika (penjumlahan, pengurangan) dan logika (perbandingan) |
| **CU** | Control Unit | Mengambil, menerjemahkan, dan mengontrol eksekusi instruksi |
| **Register** | — | Memori sangat kecil & cepat di dalam CPU untuk menyimpan data sementara selama proses |

**Bonus:** Siklus kerja CPU = **Fetch → Decode → Execute**

</details>

---

## 🔵 Soal 2 — Siklus CPU

**Soal:**
Jelaskan apa yang terjadi pada setiap tahap siklus CPU (Fetch–Decode–Execute)!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```text
Memory
  ↓
1. FETCH   → CPU mengambil instruksi dari memori utama (RAM)
  ↓
2. DECODE  → CPU menerjemahkan instruksi tersebut
             (apa yang harus dilakukan, operand apa yang dibutuhkan)
  ↓
3. EXECUTE → CPU menjalankan instruksi menggunakan ALU atau unit lain
```

</details>

---

## 🔵 Soal 3 — Hierarki Memori

**Soal:**
Urutkan jenis memori berikut dari **paling cepat ke paling lambat**, dan sebutkan mana yang bersifat volatile dan mana yang permanen:

`RAM | L1 Cache | HDD | SSD | L3 Cache | L2 Cache | Register`

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Urutan | Jenis | Kecepatan | Sifat |
|--------|-------|-----------|-------|
| 1 | **Register** | Sangat Cepat | Volatile |
| 2 | **L1 Cache** | Sangat Cepat | Volatile |
| 3 | **L2 Cache** | Cepat | Volatile |
| 4 | **L3 Cache** | Cepat | Volatile |
| 5 | **RAM** | Sedang | Volatile (hilang saat mati) |
| 6 | **SSD** | Sedang | Permanen |
| 7 | **HDD** | Lambat | Permanen |

**Volatile** = data hilang saat listrik mati (Register, Cache, RAM)

</details>

---

## 🔵 Soal 4 — HDD vs SSD

**Soal:**
Apa perbedaan utama antara HDD dan SSD? Sebutkan minimal **3 perbedaan**!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Fitur | HDD | SSD |
|-------|-----|-----|
| Teknologi | Piringan magnetik (mekanik, berputar) | Chip NAND Flash Memory |
| Kecepatan | Lebih lambat (~100 MB/s) | Sangat cepat (~500 MB/s+) |
| Harga | Lebih murah per GB | Lebih mahal per GB |
| Ketahanan | Rentan guncangan (ada komponen bergerak) | Tahan guncangan (tidak ada komponen bergerak) |
| Kapasitas | Sangat besar (hingga beberapa TB murah) | Besar tapi lebih mahal |

</details>

---

## 🔵 Soal 5 — Model OSI

**Soal:**
Sebutkan **7 layer model OSI** dari atas ke bawah beserta contoh protokol/perangkat di setiap layer!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Mnemonic: All People Seem To Need Data Processing**

| Layer | Nama | Contoh Protokol/Perangkat |
|-------|------|--------------------------|
| 7 | **Application** | HTTP, HTTPS, FTP, SMTP, DNS |
| 6 | **Presentation** | SSL/TLS, JPEG, PNG, enkripsi |
| 5 | **Session** | Login session, NetBIOS |
| 4 | **Transport** | TCP, UDP, Port |
| 3 | **Network** | IP Address, Router, ICMP |
| 2 | **Data Link** | MAC Address, Switch, Ethernet |
| 1 | **Physical** | Kabel UTP, Fiber Optic, Hub |

**Kunci hafalan perangkat:**
- Hub = Layer 1
- Switch = Layer 2
- Router = Layer 3

</details>

---

## 🔵 Soal 6 — TCP vs UDP

**Soal:**
Jelaskan perbedaan TCP dan UDP! Berikan contoh penggunaan masing-masing!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Fitur | TCP | UDP |
|-------|-----|-----|
| Koneksi | Connection-Oriented (3-way handshake) | Connectionless |
| Kecepatan | Lebih lambat | Lebih cepat |
| Konfirmasi | Ada ACK (acknowledgment) | Tidak ada |
| Urutan data | Dijaga | Tidak dijaga |

**Contoh TCP:** HTTP/HTTPS, FTP, SSH, Email (SMTP, POP3, IMAP)
→ Digunakan ketika **akurasi data penting**

**Contoh UDP:** Live Streaming, Game Online, VoIP, DNS
→ Digunakan ketika **kecepatan lebih penting dari akurasi**

</details>

---

## 🔵 Soal 7 — Port & Protokol

**Soal:**
Pasangkan protokol berikut dengan port yang benar:

| Protokol | Port |
|----------|------|
| HTTPS | ? |
| SSH | ? |
| FTP | ? |
| SMTP | ? |
| DNS | ? |
| HTTP | ? |
| POP3 | ? |
| IMAP | ? |

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Protokol | Port | Fungsi |
|----------|------|--------|
| **HTTP** | **80** | Web tidak terenkripsi |
| **HTTPS** | **443** | Web terenkripsi (SSL/TLS) |
| **FTP** | **21** | Transfer file |
| **SSH** | **22** | Remote server aman |
| **SMTP** | **25** | Kirim email |
| **DNS** | **53** | Resolusi domain ke IP |
| **POP3** | **110** | Ambil email dari server |
| **IMAP** | **143** | Sinkronisasi email |

**Hafalan cepat:** HTTP=80, HTTPS=443, SSH=22, FTP=21, DNS=53

</details>

---

## 🔵 Soal 8 — Subnetting & IP Address

**Soal:**
Diberikan informasi:
- IP Address: `192.168.10.25`
- Subnet Mask: `255.255.255.0`

Jawab pertanyaan berikut:
a) IP ini termasuk kelas berapa?
b) Apakah ini IP private atau public?
c) Berapa notasi CIDR-nya?
d) Berapa banyak host yang bisa digunakan dalam subnet ini?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

a) **Kelas C** (range 192–223 di oktet pertama)

b) **Private** — range `192.168.0.0 – 192.168.255.255` adalah private IP kelas C

c) **192.168.10.25/24** (255.255.255.0 = 24 bit)

d) **254 host** (2⁸ - 2 = 256 - 2 = 254)
   - Dikurangi 2: satu untuk Network Address (192.168.10.0) dan satu untuk Broadcast (192.168.10.255)

</details>

---

## 🔵 Soal 9 — Cloud Computing

**Soal:**
Jelaskan perbedaan **IaaS, PaaS, dan SaaS** dengan contoh nyata masing-masing!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Model | Kepanjangan | Yang Dikelola Provider | Contoh |
|-------|------------|----------------------|--------|
| **IaaS** | Infrastructure as a Service | Hardware, networking, storage | AWS EC2, Google Compute Engine, DigitalOcean |
| **PaaS** | Platform as a Service | OS + Runtime + Database + Tools | Google App Engine, Heroku, Railway |
| **SaaS** | Software as a Service | Seluruh aplikasi siap pakai | Gmail, Google Docs, Zoom, Figma |

**Analogi Pizza:**
- IaaS = Oven & bahan mentah disediakan, kamu masak sendiri
- PaaS = Adonan pizza disediakan, kamu tinggal isi topping
- SaaS = Pizza sudah jadi, tinggal makan

</details>

---

## 🔵 Soal 10 — Topologi Jaringan & Perangkat

**Soal:**
Sebuah kantor ingin membangun jaringan untuk 50 komputer di satu gedung. Mereka ingin jaringannya:
- Mudah dikelola
- Jika 1 komputer rusak, komputer lain tidak terganggu

a) Topologi apa yang paling cocok? Jelaskan alasannya!

b) Perangkat jaringan apa yang dibutuhkan? Sebutkan minimal 3!

c) Jenis jaringan apa ini (LAN/MAN/WAN)?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**a) Topologi Star**
- Alasan: Setiap komputer terhubung langsung ke switch pusat secara independen
- Jika 1 komputer mati, tidak mempengaruhi komputer lain
- Mudah untuk menambah/mengurangi perangkat
- Mudah dikelola dan troubleshoot

**b) Perangkat yang dibutuhkan:**
1. **Switch** (Layer 2) — untuk menghubungkan 50 komputer berdasarkan MAC Address
2. **Router** (Layer 3) — untuk menghubungkan ke internet / jaringan luar
3. **Access Point** (Layer 2) — untuk koneksi WiFi
4. **Kabel UTP** + **RJ45 connector** — media fisik
5. **Firewall** — keamanan jaringan

**c) LAN (Local Area Network)** — jaringan dalam 1 gedung (area kecil)

</details>

---

## 🔵 Bonus — CIA Triad Keamanan Informasi

**Soal:**
Apa itu CIA Triad dalam keamanan informasi? Berikan contoh penerapan setiap pilarnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Pilar | Kepanjangan | Penjelasan | Contoh Penerapan |
|-------|------------|------------|-----------------|
| **C** | Confidentiality | Data hanya bisa diakses oleh pihak yang berwenang | Enkripsi data, Password, Hak akses user |
| **I** | Integrity | Data tidak boleh dimodifikasi tanpa izin | Hash (SHA-256), Digital Signature, Checksum |
| **A** | Availability | Sistem harus tersedia saat dibutuhkan | Server backup, UPS, Load Balancing, Disaster Recovery |

**Contoh serangan terhadap CIA Triad:**
- **Confidentiality** → Serangan: Man-in-the-Middle, Eavesdropping
- **Integrity** → Serangan: SQL Injection, Data tampering
- **Availability** → Serangan: DDoS (Distributed Denial of Service)

</details>

---

## 📊 Ringkasan Cepat untuk Review

```text
HARDWARE:
  CPU = ALU + CU + Register → Fetch → Decode → Execute
  Cache: L1 > L2 > L3 > RAM (kecepatan)
  RAM = volatile | ROM = permanen
  HDD = magnetik (lambat) | SSD = flash (cepat)
  POST = cek hardware saat boot | BIOS/UEFI = firmware

JARINGAN:
  Hub=L1 | Switch=L2(MAC) | Router=L3(IP)
  LAN=1 gedung | MAN=kota | WAN=internet
  TCP=akurat(connection) | UDP=cepat(connectionless)

PORT WAJIB HAFAL:
  HTTP=80 | HTTPS=443 | SSH=22 | FTP=21
  SMTP=25 | DNS=53 | POP3=110 | IMAP=143

IP:
  Kelas A: 1-126 | Kelas B: 128-191 | Kelas C: 192-223
  Private C: 192.168.x.x
  IPv4=32bit | IPv6=128bit

CLOUD:
  IaaS=infrastruktur | PaaS=platform | SaaS=software siap pakai

KEAMANAN:
  CIA = Confidentiality + Integrity + Availability
```

---
---

# BAGIAN C — SOAL TEORI & UJIAN LISAN

> Latih kemampuan verbal — jawab keras-keras sebelum buka jawaban!

---

## 💬 T1 — Apa itu Hardware dan Software?

**Pertanyaan:** Jelaskan perbedaan Hardware dan Software! Berikan contoh masing-masing!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | Hardware | Software |
|--|---------|---------|
| Definisi | Komponen fisik komputer yang bisa disentuh | Program/instruksi yang berjalan di atas hardware |
| Sifat | Tangible (bisa dipegang) | Intangible (tidak bisa dipegang) |
| Contoh | CPU, RAM, HDD, Monitor, Keyboard | Windows, Microsoft Word, MySQL, PHP |

**Jenis Software:**
- **System Software** — mengelola hardware (OS: Windows, Linux, macOS)
- **Application Software** — digunakan langsung oleh user (Word, Chrome, Zoom)
- **Utility Software** — perawatan sistem (Antivirus, Disk Cleaner)

**Jawaban singkat:**
> "Hardware adalah komponen fisik komputer seperti CPU, RAM, dan monitor. Software adalah program yang berjalan di atas hardware seperti sistem operasi dan aplikasi. Keduanya saling bergantung — hardware tidak berguna tanpa software, software tidak bisa berjalan tanpa hardware."

</details>

---

## 💬 T2 — Jelaskan komponen CPU dan cara kerjanya!

**Pertanyaan:** Sebutkan komponen utama CPU dan jelaskan siklus kerjanya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Komponen CPU:**

| Komponen | Fungsi |
|----------|--------|
| **ALU** (Arithmetic Logic Unit) | Operasi aritmatika (tambah, kurang, kali) dan logika (AND, OR, NOT) |
| **CU** (Control Unit) | Mengambil, mendekode, dan mengontrol eksekusi instruksi |
| **Register** | Memori sangat kecil & cepat di dalam CPU untuk data sementara |

**Siklus Kerja CPU (Fetch–Decode–Execute):**
```text
1. FETCH   → Ambil instruksi dari RAM ke CPU
2. DECODE  → Terjemahkan instruksi (apa yang harus dilakukan?)
3. EXECUTE → Jalankan instruksi menggunakan ALU
4. (Ulangi terus menerus)
```

**Faktor yang mempengaruhi kecepatan CPU:**
- Clock Speed (GHz) — semakin tinggi semakin cepat
- Jumlah Core — multi-core bisa proses paralel
- Cache Size — semakin besar cache, semakin jarang akses RAM

</details>

---

## 💬 T3 — Jelaskan hierarki memori!

**Pertanyaan:** Urutkan hierarki memori dari tercepat ke terlambat dan jelaskan perbedaan volatile vs non-volatile!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```text
        TERCEPAT / TERMAHAL / TERKECIL
               Register
                L1 Cache
                L2 Cache
                L3 Cache
                  RAM
                  SSD
                  HDD
        TERLAMBAT / TERMURAH / TERBESAR
```

**Volatile vs Non-volatile:**

| Kategori | Contoh | Ciri |
|----------|--------|------|
| **Volatile** | Register, Cache, RAM | Data **hilang** saat listrik mati |
| **Non-volatile** | HDD, SSD, ROM, Flash | Data **tetap** ada saat listrik mati |

**Perbedaan HDD vs SSD:**
- HDD = piringan magnetik yang berputar → lebih lambat, lebih murah per GB
- SSD = chip NAND Flash Memory → lebih cepat, lebih tahan banting, lebih mahal

**Jawaban singkat:**
> "Hierarki memori dari tercepat: Register → Cache (L1,L2,L3) → RAM → SSD → HDD. Register dan Cache adalah volatile — data hilang saat mati. HDD dan SSD non-volatile — data tetap tersimpan."

</details>

---

## 💬 T4 — Apa itu Model OSI? Sebutkan 7 layer-nya!

**Pertanyaan:** Jelaskan model OSI dan fungsi setiap layer-nya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Model OSI** adalah model referensi yang membagi komunikasi jaringan menjadi 7 layer agar lebih mudah dipahami dan dikembangkan.

**Mnemonic:** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing

| Layer | Nama | Fungsi | Contoh |
|-------|------|--------|--------|
| 7 | **Application** | Antarmuka dengan aplikasi user | HTTP, HTTPS, FTP, SMTP, DNS |
| 6 | **Presentation** | Format data, enkripsi, kompresi | SSL/TLS, JPEG, PNG |
| 5 | **Session** | Mengelola sesi komunikasi | NetBIOS, Login session |
| 4 | **Transport** | Transfer data end-to-end, error checking | TCP, UDP, Port |
| 3 | **Network** | Routing dan logical addressing | IP, Router, ICMP |
| 2 | **Data Link** | Physical addressing (MAC) | MAC Address, Switch, Ethernet |
| 1 | **Physical** | Transmisi bit melalui media fisik | Kabel UTP, Fiber, Hub |

**Hafalan perangkat:**
- Hub = Layer 1 (Physical)
- Switch = Layer 2 (Data Link) — berdasarkan MAC
- Router = Layer 3 (Network) — berdasarkan IP

</details>

---

## 💬 T5 — Apa perbedaan TCP dan UDP?

**Pertanyaan:** Jelaskan perbedaan TCP dan UDP! Kapan masing-masing digunakan?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Fitur | TCP | UDP |
|-------|-----|-----|
| Kepanjangan | Transmission Control Protocol | User Datagram Protocol |
| Jenis koneksi | **Connection-Oriented** (3-way handshake) | **Connectionless** |
| Keandalan | Ada ACK, data terjamin sampai | Tidak ada ACK, bisa hilang |
| Urutan data | Dijaga | Tidak dijaga |
| Kecepatan | Lebih lambat (overhead kontrol) | Lebih cepat |
| Error checking | Ya | Minimal |

**3-Way Handshake TCP:**
```text
Client → SYN    → Server
Client ← SYN-ACK← Server
Client → ACK    → Server
(Koneksi terbentuk!)
```

**Kapan menggunakan:**
- **TCP** → akurasi penting: HTTP/HTTPS, FTP, SSH, Email (SMTP/POP3/IMAP)
- **UDP** → kecepatan penting: Live Streaming, Game Online, VoIP, DNS

**Jawaban singkat:**
> "TCP adalah connection-oriented dengan acknowledgment sehingga data dijamin terkirim tapi lebih lambat. UDP adalah connectionless tanpa acknowledgment sehingga lebih cepat tapi bisa kehilangan data. TCP untuk web dan email, UDP untuk streaming dan game."

</details>

---

## 💬 T6 — Apa itu IP Address dan kelas-kelasnya?

**Pertanyaan:** Jelaskan apa itu IP Address, kelas-kelasnya, dan perbedaan IP private vs public!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**IP Address** adalah alamat unik yang mengidentifikasi setiap perangkat dalam jaringan.

**IPv4** = 32 bit = 4 oktet (contoh: `192.168.1.1`)
**IPv6** = 128 bit = lebih banyak kombinasi (contoh: `2001:db8::1`)

**Kelas IP Address:**

| Kelas | Range Oktet Pertama | Default Subnet | Penggunaan |
|-------|---------------------|----------------|-----------|
| **A** | 1 – 126 | /8 (255.0.0.0) | Jaringan sangat besar |
| **B** | 128 – 191 | /16 (255.255.0.0) | Jaringan besar/menengah |
| **C** | 192 – 223 | /24 (255.255.255.0) | Jaringan kecil (LAN) |

**IP Private (tidak bisa diakses internet langsung):**
- Kelas A: `10.0.0.0 – 10.255.255.255`
- Kelas B: `172.16.0.0 – 172.31.255.255`
- Kelas C: `192.168.0.0 – 192.168.255.255`

**IP Loopback:** `127.0.0.1` = localhost (merujuk ke diri sendiri)

**Subnet /24 = 254 host:** 2⁸ - 2 = 256 - 2 (network + broadcast) = 254

</details>

---

## 💬 T7 — Apa itu Topologi Jaringan? Sebutkan jenisnya!

**Pertanyaan:** Jelaskan jenis-jenis topologi jaringan beserta kelebihan dan kekurangannya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Topologi | Bentuk | Kelebihan | Kekurangan |
|---------|--------|-----------|-----------|
| **Bus** | Satu kabel utama, semua terhubung ke sana | Murah, sederhana | Jika kabel utama putus, semua mati |
| **Ring** | Melingkar, data mengalir satu arah | Performa stabil | Jika satu node rusak, jaringan terganggu |
| **Star** | Semua terhubung ke switch/hub pusat | **Mudah dikelola**, jika 1 node rusak tidak pengaruh lain | Jika switch pusat rusak, semua mati |
| **Mesh** | Setiap node terhubung ke semua node lain | Sangat handal, banyak jalur alternatif | Mahal, kabel banyak |
| **Tree** | Hierarki bertingkat (Star yang bertingkat) | Skalabel, mudah dikembangkan | Jika node induk rusak, cabang di bawahnya mati |

**Yang paling umum digunakan:** **Star Topology** — praktis untuk kantor dan kampus.

</details>

---

## 💬 T8 — Apa perbedaan Hub, Switch, dan Router?

**Pertanyaan:** Jelaskan fungsi Hub, Switch, dan Router serta di layer OSI mana mereka bekerja!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Perangkat | Layer OSI | Cara Kerja | Ciri Khas |
|-----------|----------|------------|-----------|
| **Hub** | Layer 1 (Physical) | Broadcast data ke **semua** port | Tidak cerdas, menimbulkan collision |
| **Switch** | Layer 2 (Data Link) | Forward data berdasarkan **MAC Address** ke port yang tepat | Lebih efisien dari hub, tidak broadcast |
| **Router** | Layer 3 (Network) | Mengarahkan paket berdasarkan **IP Address** antar jaringan | Menghubungkan LAN ke internet |

**Analogi:**
- Hub = Kantor pos yang kirim surat ke semua rumah
- Switch = Kantor pos yang kirim ke alamat yang tepat (MAC)
- Router = Petugas pos yang tahu harus ke kota mana (IP)

**Jawaban singkat:**
> "Hub bekerja di Layer 1, membroadcast data ke semua port — tidak efisien. Switch di Layer 2, meneruskan data berdasarkan MAC Address ke port yang tepat. Router di Layer 3, mengarahkan paket antar jaringan berdasarkan IP Address."

</details>

---

## 💬 T9 — Apa itu DNS dan bagaimana cara kerjanya?

**Pertanyaan:** Jelaskan fungsi DNS dan alur kerjanya ketika user mengakses sebuah website!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**DNS (Domain Name System)** adalah sistem yang menerjemahkan **nama domain** (contoh: google.com) menjadi **IP Address** (contoh: 142.250.xxx.xxx), karena komputer berkomunikasi menggunakan IP bukan nama.

**Alur DNS Resolution:**
```text
User ketik: www.google.com
        ↓
1. Browser cek cache lokal
        ↓
2. Tidak ada → tanya ke OS (hosts file)
        ↓
3. Tidak ada → tanya ke DNS Resolver (dari ISP)
        ↓
4. DNS Resolver tanya ke Root DNS Server
        ↓
5. Root Server → arahkan ke TLD Server (.com)
        ↓
6. TLD Server → arahkan ke Authoritative DNS google.com
        ↓
7. Dapat IP Address → browser buka website
        ↓
8. IP disimpan di cache untuk request berikutnya
```

**Port DNS:** 53 (UDP untuk query cepat, TCP untuk transfer zona)

</details>

---

## 💬 T10 — Apa itu Cloud Computing?

**Pertanyaan:** Jelaskan apa itu cloud computing, beserta model layanan IaaS, PaaS, SaaS!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Cloud Computing** adalah penyediaan layanan komputasi (server, storage, database, software) melalui **internet** (cloud) dengan model bayar sesuai pemakaian.

**Karakteristik Cloud Computing:**
- On-demand self-service
- Broad network access (bisa diakses dari mana saja)
- Resource pooling (sumber daya berbagi)
- Rapid elasticity (bisa naik/turun sesuai kebutuhan)
- Measured service (bayar sesuai pemakaian)

**Model Layanan:**

| Model | Kepanjangan | Yang Dikelola Provider | Contoh |
|-------|------------|----------------------|--------|
| **IaaS** | Infrastructure as a Service | Hardware, networking, virtualization | AWS EC2, Google Compute Engine, DigitalOcean |
| **PaaS** | Platform as a Service | + OS, runtime, database, middleware | Heroku, Google App Engine, Railway |
| **SaaS** | Software as a Service | Seluruh stack hingga aplikasi | Gmail, Google Docs, Figma, Zoom |

**Model Deployment:**
- **Public Cloud** — milik provider, dipakai banyak user
- **Private Cloud** — milik sendiri/organisasi
- **Hybrid Cloud** — gabungan public + private

</details>

---

## 💬 T11 — Apa itu Firewall dan VPN?

**Pertanyaan:** Jelaskan fungsi Firewall dan VPN dalam keamanan jaringan!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Firewall:**
- Sistem keamanan yang **memfilter lalu lintas jaringan** berdasarkan aturan yang ditentukan
- Memblokir akses yang tidak diizinkan, memperbolehkan akses yang sah
- Bisa berbasis hardware atau software

```text
Internet  →  [FIREWALL]  →  Jaringan Internal
          ← Filter aturan →
          ← Blokir yang bahaya
          ← Izinkan yang sah
```

**VPN (Virtual Private Network):**
- Membuat **terowongan terenkripsi** antara perangkat dan server VPN
- Menyembunyikan IP asli user, mengenkripsi data

```text
User → [Enkripsi] → Tunnel VPN → [Dekripsi] → Server Tujuan
```

**Perbedaan:**

| | Firewall | VPN |
|--|---------|-----|
| Fungsi | Memfilter traffic jaringan | Mengenkripsi koneksi & sembunyikan IP |
| Arah perlindungan | Dari luar ke dalam | Dari dalam ke luar |
| Contoh | iptables, pfSense, Windows Firewall | OpenVPN, WireGuard, NordVPN |

</details>

---

## 💬 T12 — Apa itu CIA Triad?

**Pertanyaan:** Jelaskan CIA Triad dalam keamanan informasi! Berikan contoh ancaman terhadap setiap pilar!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**CIA Triad** adalah tiga prinsip utama keamanan informasi:

| Pilar | Makna | Tujuan | Contoh Implementasi |
|-------|-------|--------|---------------------|
| **C — Confidentiality** | Kerahasiaan | Data hanya bisa diakses pihak yang berwenang | Enkripsi data, password, hak akses user |
| **I — Integrity** | Integritas | Data tidak boleh diubah tanpa izin | Hashing (SHA-256), Digital Signature, Checksum |
| **A — Availability** | Ketersediaan | Sistem harus selalu tersedia saat dibutuhkan | Server backup, UPS, Load Balancing, CDN |

**Ancaman terhadap CIA Triad:**

| Pilar | Ancaman |
|-------|---------|
| Confidentiality | Eavesdropping, Man-in-the-Middle, Data Breach |
| Integrity | SQL Injection, Data Tampering, Malware |
| Availability | DDoS (Distributed Denial of Service), Hardware failure |

**Jawaban singkat:**
> "CIA Triad adalah tiga pilar keamanan informasi: Confidentiality memastikan data hanya diakses pihak berwenang, Integrity memastikan data tidak diubah tanpa izin, Availability memastikan sistem selalu dapat diakses saat dibutuhkan."

</details>

---

## 💬 T13 — Apa itu Protokol? Jelaskan protokol-protokol penting!

**Pertanyaan:** Apa yang dimaksud protokol jaringan? Sebutkan minimal 5 protokol dan fungsinya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Protokol** adalah sekumpulan **aturan** yang mengatur bagaimana data dikirim, diterima, dan diformat dalam komunikasi jaringan.

| Protokol | Port | Fungsi |
|---------|------|--------|
| **HTTP** | 80 | Transfer halaman web (tidak terenkripsi) |
| **HTTPS** | 443 | HTTP + SSL/TLS — web terenkripsi |
| **FTP** | 21 | Transfer file antar komputer |
| **SSH** | 22 | Remote akses server secara aman (terenkripsi) |
| **SMTP** | 25 | Mengirim email |
| **POP3** | 110 | Mengunduh email dari server |
| **IMAP** | 143 | Sinkronisasi email dengan server |
| **DNS** | 53 | Resolusi domain ke IP |
| **DHCP** | 67/68 | Memberikan IP otomatis ke perangkat |
| **ICMP** | - | Diagnostic jaringan (ping, traceroute) |

</details>

---

## 💬 T14 — Apa itu LAN, MAN, dan WAN?

**Pertanyaan:** Jelaskan perbedaan LAN, MAN, dan WAN beserta contoh nyata!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Jenis | Kepanjangan | Cakupan Area | Contoh |
|-------|------------|--------------|--------|
| **LAN** | Local Area Network | Satu gedung/ruangan | Jaringan lab kampus, kantor |
| **MAN** | Metropolitan Area Network | Satu kota | Jaringan antar kampus dalam satu kota |
| **WAN** | Wide Area Network | Antar kota/negara/benua | Internet, jaringan perusahaan multinasional |

**Karakteristik:**

| | LAN | MAN | WAN |
|--|-----|-----|-----|
| Jangkauan | < 1 km | 5–50 km | > 50 km |
| Kecepatan | Sangat tinggi (Gbps) | Tinggi (100 Mbps+) | Bervariasi |
| Biaya | Murah | Sedang | Mahal |
| Contoh media | Kabel UTP, WiFi | Fiber Optic | Kabel bawah laut, Satelit |

**Jawaban singkat:**
> "LAN adalah jaringan lokal dalam satu gedung seperti lab komputer. MAN mencakup satu kota seperti jaringan antar kampus. WAN adalah jaringan yang mencakup antar kota atau negara — internet adalah WAN terbesar."

</details>

---

## 💬 T15 — Apa itu BIOS/UEFI dan Proses Booting?

**Pertanyaan:** Jelaskan proses booting komputer dari pertama dinyalakan sampai OS siap digunakan!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Proses Booting:**

```text
1. Power ON
        ↓
2. CPU aktif → jalankan BIOS/UEFI dari ROM/Flash Memory
        ↓
3. POST (Power-On Self Test)
   → Cek hardware: CPU, RAM, keyboard, drive
   → Jika ada error → bunyi beep / pesan error
        ↓
4. BIOS/UEFI cari Boot Loader di storage (HDD/SSD)
        ↓
5. Boot Loader dimuat ke RAM
   (GRUB untuk Linux, Windows Boot Manager untuk Windows)
        ↓
6. Boot Loader memuat Kernel OS ke RAM
        ↓
7. OS melakukan inisialisasi driver dan layanan
        ↓
8. Login screen / Desktop tampil
```

**Perbedaan BIOS vs UEFI:**

| | BIOS | UEFI |
|--|------|------|
| Kepanjangan | Basic Input Output System | Unified Extensible Firmware Interface |
| Tampilan | Teks, keyboard saja | GUI, bisa mouse |
| Dukungan disk | Max 2 TB (MBR) | > 2 TB (GPT) |
| Keamanan | Tidak ada | Ada Secure Boot |
| Kecepatan boot | Lebih lambat | Lebih cepat |

</details>

---

## 🎤 Tips Ujian Lisan Information Technology

```text
STRUKTUR JAWABAN YANG BAIK:
  1. Definisi singkat + kepanjangan (jika ada)
  2. Fungsi / tujuan
  3. Contoh nyata / analogi
  4. Perbedaan dengan konsep serupa

KATA KUNCI WAJIB DISEBUT:
  HARDWARE:
  → CPU = ALU + CU + Register
  → Siklus: Fetch → Decode → Execute
  → Volatile (RAM) vs Non-volatile (HDD/SSD)
  → HDD = magnetik, SSD = flash memory

  JARINGAN:
  → OSI 7 layer — hafal nama dan contohnya
  → Hub=L1 broadcast | Switch=L2 MAC | Router=L3 IP
  → TCP = connection, akurat | UDP = cepat, bisa hilang
  → DNS = translasi domain ke IP, port 53

  PORT WAJIB HAFAL:
  → HTTP=80, HTTPS=443, SSH=22, FTP=21
  → SMTP=25, DNS=53, POP3=110, IMAP=143

  IP:
  → Kelas A (1-126), B (128-191), C (192-223)
  → Private: 10.x, 172.16-31.x, 192.168.x.x
  → IPv4=32bit, IPv6=128bit

  CLOUD:
  → IaaS=infrastruktur, PaaS=platform, SaaS=software

  KEAMANAN:
  → CIA = Confidentiality + Integrity + Availability
  → Firewall = filter traffic | VPN = enkripsi koneksi
```
