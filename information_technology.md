# 📘 Cheatsheet Information Technology
> **Mata Kuliah:** Information Technology | **Program Studi:** Teknik Informatika Kelas A & B
> Kompilasi dari: Hardware Komputer + Jaringan Komputer + Topik Tambahan

---

# BAGIAN 1 — HARDWARE KOMPUTER

## Pengertian Hardware

Hardware adalah seluruh komponen **fisik** komputer yang dapat dilihat dan disentuh secara langsung.

> Contoh: Processor, RAM, Motherboard, HDD, SSD, PSU, VGA, Monitor, Keyboard, Mouse

---

## Klasifikasi Hardware

| Kategori | Contoh | Fungsi |
|----------|--------|--------|
| **Input Device** | Keyboard, Mouse, Scanner, Webcam, Mikrofon | Memasukkan data ke komputer |
| **Process Device** | CPU, GPU | Memproses data |
| **Output Device** | Monitor, Printer, Speaker, Projector | Menampilkan hasil pengolahan |
| **Storage Device** | HDD, SSD, Flashdisk, CD/DVD | Menyimpan data |

```text
Input Device --> Process Device --> Output Device
                      |
               Storage Device
```

---

## Motherboard

Papan sirkuit utama tempat **seluruh komponen** komputer terhubung.

```text
Motherboard
├── CPU       → Otak komputer
├── RAM       → Memori sementara
├── VGA       → Pengolah grafis
├── SSD/HDD   → Penyimpan data
└── PSU       → Penyedia daya
```

**Fungsi:** Menghubungkan komponen, menyediakan jalur komunikasi, slot ekspansi.

---

## Processor (CPU)

CPU (**Central Processing Unit**) adalah otak komputer yang menjalankan instruksi dan melakukan perhitungan.

**Contoh:** Intel Core i3/i5/i7, AMD Ryzen 5/7

### Komponen CPU

| Komponen | Fungsi |
|----------|--------|
| **ALU** (Arithmetic Logic Unit) | Operasi aritmatika & logika |
| **CU** (Control Unit) | Mengambil, mengatur, dan mengontrol eksekusi instruksi |
| **Register** | Memori sangat kecil & cepat di dalam CPU untuk data sementara |

### Siklus Kerja CPU (Fetch-Decode-Execute)

```text
Memory
  |
1. FETCH   → Mengambil instruksi dari memori
  |
2. DECODE  → Menerjemahkan instruksi
  |
3. EXECUTE → Menjalankan instruksi
```

### Core vs Thread

| Istilah | Penjelasan |
|---------|------------|
| **Core** | Unit pemrosesan fisik (4 Core = 4 unit fisik) |
| **Thread** | Jalur eksekusi logis (4 Core 8 Thread = 8 jalur proses) |

---

## Memori

### RAM (Random Access Memory)

Memori **sementara** yang digunakan saat program berjalan.

- Cepat, bersifat **volatile** (data hilang jika listrik mati)
- Jenis: **DDR3 -> DDR4 -> DDR5** (semakin baru = semakin cepat)

**Contoh:** Saat membuka Chrome, VS Code, Word, data sementara tersimpan di RAM.

### ROM (Read Only Memory)

Memori **permanen** yang menyimpan firmware.

- Tidak hilang saat listrik mati
- Contoh: **BIOS**, **UEFI**

### Cache Memory

Memori **tercepat** yang berada dekat dengan CPU.

```text
Kecepatan: L1 > L2 > L3 > RAM

L1 Cache  → Paling cepat, paling kecil
L2 Cache  → Lebih besar dari L1
L3 Cache  → Dibagi antar core
RAM       → Lebih besar tapi lebih lambat
```

### Perbandingan Memori

| Jenis | Kecepatan | Kapasitas | Permanen? |
|-------|-----------|-----------|-----------|
| Register | Sangat Cepat | Sangat kecil | Tidak |
| Cache L1 | Sangat Cepat | Sangat kecil | Tidak |
| Cache L2 | Cepat | Kecil | Tidak |
| RAM | Sedang | Menengah | Tidak |
| ROM | Lambat | Kecil | Ya |
| SSD | Sedang | Besar | Ya |
| HDD | Lambat | Sangat besar | Ya |

---

## Storage Device

### HDD vs SSD

| Fitur | HDD | SSD |
|-------|-----|-----|
| Teknologi | Piringan magnetik (mekanik) | Chip flash memory |
| Kecepatan | Lebih lambat | Sangat cepat |
| Harga | Murah | Lebih mahal |
| Ketahanan | Rentan guncangan | Tahan guncangan |
| Kapasitas | Sangat besar | Besar |

---

## GPU (Graphics Processing Unit)

Bertugas mengolah **grafis dan tampilan visual**.

- Contoh: NVIDIA RTX/GTX, AMD Radeon
- Kegunaan: Gaming, Rendering, AI, Machine Learning

---

## Power Supply (PSU)

Mengubah listrik **AC menjadi DC** untuk menyuplai daya ke seluruh komponen.

---

## BIOS dan UEFI

| | BIOS | UEFI |
|--|------|------|
| Kepanjangan | Basic Input Output System | Unified Extensible Firmware Interface |
| Generasi | Lama | Modern |
| Keunggulan | Standar | Lebih cepat, dukung disk besar |

**Fungsi:** Mengecek hardware saat booting, menjalankan sistem operasi.

---

## POST (Power On Self Test)

Pemeriksaan hardware **saat komputer dinyalakan**.

- Yang dicek: RAM, CPU, Keyboard, Storage
- Jika POST gagal: Bunyi Beep Error

---

## Port Komputer

| Port | Kegunaan |
|------|----------|
| **USB** | Flashdisk, Keyboard, Mouse |
| **HDMI** | Video + Audio ke Monitor |
| **VGA** | Video (generasi lama) |
| **LAN / RJ45** | Jaringan komputer |
| **Audio Jack** | Speaker, Headset, Mikrofon |

---

## Satuan Data

| Satuan | Nilai |
|--------|-------|
| 1 Bit | 0 atau 1 |
| 1 Byte | 8 Bit |
| 1 KB | 1.024 Byte |
| 1 MB | 1.024 KB |
| 1 GB | 1.024 MB |
| 1 TB | 1.024 GB |

---

## Generasi Komputer

| Generasi | Teknologi | Era |
|----------|-----------|-----|
| 1 | Tabung Vakum | 1940-an |
| 2 | Transistor | 1950-an |
| 3 | Integrated Circuit (IC) | 1960-an |
| 4 | Microprocessor | 1970-an |
| 5 | Artificial Intelligence (AI) | Sekarang |

---

## Troubleshooting Hardware

| Masalah | Periksa |
|---------|---------|
| Komputer tidak menyala | Kabel listrik, PSU, tombol power |
| Menyala tapi tidak ada tampilan | RAM, VGA, kabel monitor |
| Komputer lambat | RAM kurang, HDD lambat, terlalu banyak program |
| Overheating | Fan kotor, thermal paste kering, ventilasi buruk |

---

## Ringkasan Cepat Hardware

```text
CPU          → Otak komputer (Fetch-Decode-Execute)
RAM          → Memori sementara (volatile)
ROM          → Memori permanen (firmware/BIOS)
Cache        → Memori tercepat (L1 > L2 > L3)
Motherboard  → Penghubung seluruh komponen
HDD          → Storage magnetik (lambat, murah)
SSD          → Storage flash (cepat, mahal)
GPU          → Pengolah grafis
PSU          → Penyedia daya (AC ke DC)
BIOS/UEFI   → Firmware booting
POST         → Cek hardware saat booting
```

---
---

# BAGIAN 2 — JARINGAN KOMPUTER

## Pengertian Jaringan

Jaringan komputer adalah kumpulan **dua atau lebih perangkat** yang saling terhubung untuk bertukar data dan berbagi sumber daya.

**Tujuan:** Berbagi data, printer, internet, dan komunikasi.

---

## Jenis Jaringan Berdasarkan Area

| Jenis | Area | Contoh |
|-------|------|--------|
| **LAN** (Local Area Network) | Kecil (1 gedung) | Rumah, sekolah, lab |
| **MAN** (Metropolitan Area Network) | Satu kota | Kampus A ke Kampus B |
| **WAN** (Wide Area Network) | Sangat luas | Internet |
| **PAN** (Personal Area Network) | Perangkat pribadi | Bluetooth, USB |

---

## Topologi Jaringan

| Topologi | Kelebihan | Kekurangan |
|----------|-----------|------------|
| **Bus** | Murah, sederhana | Kabel putus = semua terganggu |
| **Star** | Mudah dikelola | Switch mati = semua mati |
| **Ring** | Teratur | 1 node mati = terganggu |
| **Mesh** | Sangat andal | Mahal, kompleks |
| **Tree** | Scalable | Root mati = cabang mati |

**Topologi paling umum digunakan: Star**

---

## Model OSI (Open System Interconnection)

7 lapisan referensi komunikasi jaringan.

```text
7. Application   → HTTP, FTP, SMTP, DNS
6. Presentation  → Enkripsi, kompresi (JPEG, SSL)
5. Session       → Manajemen sesi (login session)
4. Transport     → TCP, UDP (port)
3. Network       → IP Address (Router)
2. Data Link     → MAC Address (Switch)
1. Physical      → Kabel UTP, Fiber Optic (Hub)
```

**Mnemonic (7 ke 1):** All People Seem To Need Data Processing

| Layer | Nama | Alamat | Perangkat |
|-------|------|--------|-----------|
| 3 | Network | IP Address | Router |
| 2 | Data Link | MAC Address | Switch |
| 1 | Physical | - | Hub, Kabel |

---

## TCP/IP Model

| TCP/IP | OSI Equivalent |
|--------|----------------|
| Application | Layer 5, 6, 7 |
| Transport | Layer 4 |
| Internet | Layer 3 |
| Network Access | Layer 1, 2 |

---

## IP Address

### IPv4 vs IPv6

| | IPv4 | IPv6 |
|--|------|------|
| Panjang | 32 bit | 128 bit |
| Format | 192.168.1.1 | 2001:db8::1 |
| Jumlah alamat | ~4,3 miliar | ~340 undecillion |

### Kelas IP Address (IPv4)

| Kelas | Range | Subnet Default | Contoh |
|-------|-------|----------------|--------|
| **A** | 1-126 | /8 (255.0.0.0) | 10.0.0.1 |
| **B** | 128-191 | /16 (255.255.0.0) | 172.16.0.1 |
| **C** | 192-223 | /24 (255.255.255.0) | 192.168.1.1 |
| **D** | 224-239 | Multicast | - |
| **E** | 240-255 | Eksperimental | - |

> IP 127.x.x.x = Loopback (localhost)

### Private IP Address

| Kelas | Range |
|-------|-------|
| A | 10.0.0.0 - 10.255.255.255 |
| B | 172.16.0.0 - 172.31.255.255 |
| C | 192.168.0.0 - 192.168.255.255 |

---

## Subnet Mask & CIDR

Menentukan **Network ID** dan **Host ID**.

```text
IP Address  : 192.168.1.10
Subnet Mask : 255.255.255.0
CIDR        : 192.168.1.10/24
```

| CIDR | Subnet Mask | Jumlah Host |
|------|-------------|-------------|
| /24 | 255.255.255.0 | 254 |
| /16 | 255.255.0.0 | 65.534 |
| /8 | 255.0.0.0 | 16.777.214 |

---

## MAC Address

Alamat **fisik** perangkat jaringan (bekerja di Layer 2).

```text
Contoh: 00:1A:2B:3C:4D:5E
```

---

## Perangkat Jaringan

| Perangkat | Layer OSI | Cara Kerja | Keterangan |
|-----------|-----------|------------|------------|
| **Hub** | Layer 1 | Broadcast ke semua port | Tidak cerdas |
| **Switch** | Layer 2 | Berdasarkan MAC Address | Lebih efisien |
| **Router** | Layer 3 | Berdasarkan IP Address | Hubungkan jaringan berbeda |
| **Access Point** | Layer 2 | Wireless ke jaringan | WiFi |
| **Modem** | Layer 1 | Analog ke Digital | Koneksi ISP |
| **Firewall** | Layer 3-7 | Filter paket | Keamanan |

---

## DNS dan DHCP

### DNS (Domain Name System)

Mengubah nama domain menjadi IP Address.

```text
google.com  →  142.250.xxx.xxx
```

### DHCP (Dynamic Host Configuration Protocol)

Memberikan **IP Address otomatis** ke perangkat.

```text
Router (DHCP Server) → memberikan IP ke Laptop secara otomatis
```

---

## TCP vs UDP

| Fitur | TCP | UDP |
|-------|-----|-----|
| Koneksi | Connection-Oriented | Connectionless |
| Kecepatan | Lebih lambat | Lebih cepat |
| Akurasi | Ada konfirmasi (ACK) | Tidak ada konfirmasi |
| Penggunaan | HTTP, HTTPS, FTP, Email | Game online, VoIP, Streaming |

---

## Protokol Penting dan Port

| Protocol | Port | Fungsi |
|----------|------|--------|
| **HTTP** | 80 | Web |
| **HTTPS** | 443 | Web Secure (SSL/TLS) |
| **FTP** | 21 | Transfer file |
| **SSH** | 22 | Remote server aman |
| **Telnet** | 23 | Remote (tidak aman) |
| **SMTP** | 25 | Kirim email |
| **DNS** | 53 | Resolusi domain |
| **DHCP** | 67/68 | IP otomatis |
| **POP3** | 110 | Ambil email |
| **IMAP** | 143 | Sinkronisasi email |
| **RDP** | 3389 | Remote Desktop |

---

## HTTP Methods

| Method | Fungsi |
|--------|--------|
| **GET** | Ambil data |
| **POST** | Tambah data baru |
| **PUT** | Update data (seluruh) |
| **PATCH** | Update sebagian data |
| **DELETE** | Hapus data |

---

## Keamanan Jaringan

### Ancaman Umum

| Ancaman | Penjelasan |
|---------|------------|
| **Malware** | Software berbahaya (virus, trojan, worm) |
| **Phishing** | Penipuan untuk mencuri informasi |
| **DDoS** | Serangan membanjiri server dengan request |
| **Man-in-the-Middle** | Penyadapan komunikasi |
| **SQL Injection** | Injeksi perintah SQL berbahaya |

### Mekanisme Perlindungan

| Mekanisme | Fungsi |
|-----------|--------|
| **Firewall** | Menyaring paket jaringan |
| **VPN** | Enkripsi koneksi |
| **SSL/TLS** | Enkripsi data HTTP menjadi HTTPS |
| **Antivirus** | Deteksi dan hapus malware |
| **IDS/IPS** | Deteksi/pencegahan intrusi |

---

## Ringkasan Cepat Jaringan

```text
LAN      → Area kecil (1 gedung)
MAN      → Satu kota
WAN      → Sangat luas (Internet)

Hub      → Layer 1 (broadcast semua)
Switch   → Layer 2 (berdasarkan MAC)
Router   → Layer 3 (berdasarkan IP)

DNS      → Domain → IP
DHCP     → Bagi IP otomatis

TCP      → Akurat (connection-oriented)
UDP      → Cepat (connectionless)

IPv4 = 32 bit | IPv6 = 128 bit

HTTP  = 80  | HTTPS = 443
FTP   = 21  | SSH   = 22
SMTP  = 25  | DNS   = 53
POP3  = 110 | IMAP  = 143

OSI 7 Layer:
  7=Application, 6=Presentation, 5=Session
  4=Transport, 3=Network, 2=DataLink, 1=Physical
```

---
---

# BAGIAN 3 — SISTEM INFORMASI & TOPIK TAMBAHAN

## Sistem Informasi

Sistem yang mengumpulkan, memproses, menyimpan, dan mendistribusikan **informasi** untuk mendukung pengambilan keputusan.

```text
Data → Diproses → Informasi → Pengambilan Keputusan
```

### Jenis Sistem Informasi

| Jenis | Singkatan | Fungsi |
|-------|-----------|--------|
| TPS | Transaction Processing System | Proses transaksi harian |
| MIS | Management Information System | Laporan manajerial |
| DSS | Decision Support System | Bantu pengambilan keputusan |
| EIS | Executive Information System | Ringkasan strategis eksekutif |
| ERP | Enterprise Resource Planning | Integrasi seluruh sistem bisnis |

---

## Sistem Bilangan

| Sistem | Basis | Digit |
|--------|-------|-------|
| **Binary** | 2 | 0, 1 |
| **Octal** | 8 | 0-7 |
| **Decimal** | 10 | 0-9 |
| **Hexadecimal** | 16 | 0-9, A-F |

**Konversi Cepat:**
```text
Desimal 10  = Binary 1010     = Hex A
Desimal 255 = Binary 11111111 = Hex FF
```

---

## Keamanan Informasi (CIA Triad)

| Pilar | Penjelasan | Contoh |
|-------|------------|--------|
| **Confidentiality** | Data hanya bisa diakses yang berwenang | Enkripsi, password |
| **Integrity** | Data tidak boleh dimodifikasi tanpa izin | Hash, digital signature |
| **Availability** | Sistem harus tersedia saat dibutuhkan | Backup, redundansi |

---

## Cloud Computing

### Model Layanan

| Model | Kepanjangan | Yang Dikelola Provider | Contoh |
|-------|------------|----------------------|--------|
| **IaaS** | Infrastructure as a Service | Hardware & Networking | AWS EC2, Google Compute |
| **PaaS** | Platform as a Service | OS + Runtime + Tools | Google App Engine, Heroku |
| **SaaS** | Software as a Service | Seluruh aplikasi | Gmail, Google Docs, Zoom |

### Model Deployment

| Model | Penjelasan |
|-------|------------|
| **Public Cloud** | Infrastruktur milik provider, dipakai banyak |
| **Private Cloud** | Infrastruktur khusus satu organisasi |
| **Hybrid Cloud** | Kombinasi public + private |
| **Multi-Cloud** | Menggunakan lebih dari satu provider |

---

## Sistem Operasi (OS)

Software yang mengelola **hardware dan software** pada komputer.

| Jenis | Contoh |
|-------|--------|
| **Desktop** | Windows 11, macOS, Ubuntu |
| **Server** | Windows Server, Linux Server |
| **Mobile** | Android, iOS |

**Fungsi OS:** Manajemen proses, memori, file system, I/O device, keamanan.

---

## Hafalan Final

```text
HARDWARE:
  CPU = Fetch → Decode → Execute
  L1 > L2 > L3 > RAM (kecepatan cache)
  DDR3 < DDR4 < DDR5 (generasi RAM)
  HDD = magnetik (lambat) | SSD = flash (cepat)
  BIOS/UEFI = firmware | POST = cek saat boot

JARINGAN:
  Hub=L1 | Switch=L2 (MAC) | Router=L3 (IP)
  TCP = akurat | UDP = cepat
  HTTP=80 | HTTPS=443 | SSH=22 | FTP=21
  DNS = domain ke IP | DHCP = bagi IP otomatis
  IPv4=32bit | IPv6=128bit

CLOUD:
  IaaS = infrastruktur | PaaS = platform | SaaS = software

KEAMANAN:
  CIA = Confidentiality + Integrity + Availability
```
