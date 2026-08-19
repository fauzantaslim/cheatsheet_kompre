<div align="center">

# 📚 Cheatsheet Komprehensif
### Ujian Komprehensif — Program Studi Teknik Informatika

![Markdown](https://img.shields.io/badge/Format-Markdown-blue?style=flat-square&logo=markdown)
![PHP](https://img.shields.io/badge/Language-PHP-777BB4?style=flat-square&logo=php)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql)
![Status](https://img.shields.io/badge/Status-Siap%20Ujian-brightgreen?style=flat-square)

> Kumpulan materi ringkas + soal latihan aktif untuk persiapan ujian komprehensif.
> Dirancang untuk mendukung **passive learning** (baca cheatsheet) sekaligus **active learning** (kerjakan soal).

</div>

---

## 🗂️ Daftar Mata Kuliah

| Mata Kuliah | Kelas | Cheatsheet | Soal Latihan |
|-------------|-------|-----------|--------------|
| 🗃️ **Database** | A & B | [database.md](./database.md) | [latihan_database.md](./latihan_database.md) |
| 💻 **Programming** | A & B | [programming_cheatsheet.md](./programming_cheatsheet.md) | [latihan_programming.md](./latihan_programming.md) |
| 🌐 **Information Technology** | A & B | [information_technology.md](./information_technology.md) | [latihan_information_technology.md](./latihan_information_technology.md) |
| 🔧 **Web System & Technology** | A | [web_system_and_technology_cheatsheet.md](./web_system_and_technology_cheatsheet.md) | [latihan_web_system.md](./latihan_web_system.md) |

---

## 📖 Panduan Belajar

Setiap mata kuliah memiliki **2 file**:

```
📁 cheatsheet_kompre/
├── 📄 [mk]_cheatsheet.md      ← Materi ringkas (baca ini dulu)
└── 📄 latihan_[mk].md         ← Soal latihan aktif (kerjakan ini)
```

### ✅ Cara Belajar yang Direkomendasikan

```
1. 📖 Baca cheatsheet terlebih dahulu
2. 💪 Kerjakan soal TANPA melihat jawaban
3. 🔍 Cek jawaban dengan klik "💡 Klik untuk lihat jawaban"
4. ❌ Tandai soal yang salah → kembali ke cheatsheet
5. 🔁 Ulangi soal yang salah keesokan harinya (Spaced Repetition)
```

---

## 📋 Ringkasan Isi Soal Latihan

### 🗃️ Database — [`latihan_database.md`](./latihan_database.md)

> **Studi Kasus: Sistem Perpustakaan Digital**

| Bagian | Topik | Jumlah |
|--------|-------|--------|
| **A** | SQL Query (SELECT, JOIN, Subquery, CASE, Transaction, VIEW, DDL) | 10 soal |
| **B** | Normalisasi ERD Perpustakaan (UNF → 3NF) | 1 soal bonus |
| **C** | Teori & Ujian Lisan (DB, ERD, Normalisasi, Keys, ACID, Index, JOIN, VIEW) | 15 soal |

<details>
<summary>📌 Lihat topik Bagian C - Database</summary>

- T1: Database vs DBMS
- T2: ERD & komponennya
- T3: Jenis-jenis Kardinalitas (1:1, 1:N, M:N)
- T4: Super Key → Candidate Key → Primary Key → Foreign Key
- T5: Normalisasi & 3 jenis Anomali
- T6: 1NF vs 2NF vs 3NF
- T7: Denormalisasi — kapan digunakan
- T8: DDL vs DML vs DCL vs TCL
- T9: Transaction & sifat **ACID**
- T10: DELETE vs TRUNCATE vs DROP
- T11: WHERE vs HAVING
- T12: INDEX — cara kerja & trade-off
- T13: INNER JOIN vs LEFT JOIN vs RIGHT JOIN
- T14: VIEW — definisi & kelebihan
- T15: Referential Integrity & FK Actions (CASCADE/RESTRICT/SET NULL)

</details>

---

### 💻 Programming — [`latihan_programming.md`](./latihan_programming.md)

| Bagian | Topik | Jumlah |
|--------|-------|--------|
| **A** | Tebak Output (for, while, do-while, foreach, nested loop, break/continue, rekursi) | 10 soal |
| **B** | Koding OOP & DSA (Class, Inheritance, Encapsulation, Stack/Queue, Binary Search) | 5 soal |
| **C** | Teori & Ujian Lisan (OOP, DSA, Big O, Algoritma) | 15 soal |

<details>
<summary>📌 Lihat topik Bagian C - Programming</summary>

- T1: OOP vs Pemrograman Prosedural
- T2: Class vs Object — perbedaan & analogi
- T3: 4 Pilar OOP (Abstraction, Encapsulation, Inheritance, Polymorphism)
- T4: Access Modifier (public, protected, private)
- T5: Inheritance (`extends`) vs Interface (`implements`)
- T6: Data Structure — Linear vs Non-Linear
- T7: Stack (LIFO) vs Queue (FIFO)
- T8: Binary Search Tree (BST)
- T9: Big O Notation — urutan dari terbaik ke terburuk
- T10: Linear Search vs Binary Search
- T11: Sorting Algorithm (Bubble, Merge, Quick Sort)
- T12: Rekursi — Base Case & Recursive Case
- T13: Hash Table — cara kerja O(1)
- T14: Array vs Linked List
- T15: Graph — jenis & penggunaan

</details>

---

### 🌐 Information Technology — [`latihan_information_technology.md`](./latihan_information_technology.md)

| Bagian | Topik | Jumlah |
|--------|-------|--------|
| **A** | Soal Essay & Pemahaman (Hardware, OSI, TCP/UDP, IP, Cloud, Topologi) | 10 soal |
| **C** | Teori & Ujian Lisan | 15 soal |

<details>
<summary>📌 Lihat topik Bagian C - Information Technology</summary>

- T1: Hardware vs Software
- T2: Komponen CPU (ALU, CU, Register) & Siklus Fetch-Decode-Execute
- T3: Hierarki Memori — Volatile vs Non-volatile
- T4: Model OSI 7 Layer
- T5: TCP vs UDP — 3-Way Handshake
- T6: IP Address & Kelas (A, B, C) — Private vs Public
- T7: Topologi Jaringan (Bus, Ring, Star, Mesh, Tree)
- T8: Hub vs Switch vs Router — Layer OSI masing-masing
- T9: DNS — cara kerja resolusi domain
- T10: Cloud Computing — IaaS, PaaS, SaaS
- T11: Firewall vs VPN
- T12: CIA Triad (Confidentiality, Integrity, Availability)
- T13: Protokol Jaringan & Port penting
- T14: LAN vs MAN vs WAN
- T15: BIOS vs UEFI & Proses Booting

</details>

---

### 🔧 Web System & Technology — [`latihan_web_system.md`](./latihan_web_system.md)

| Bagian | Topik | Jumlah |
|--------|-------|--------|
| **A** | Soal Konsep & Desain API (HTTP, REST, MVC, Security, Cookie/Session) | 10 soal |
| **C** | Teori & Ujian Lisan | 15 soal |

<details>
<summary>📌 Lihat topik Bagian C - Web System</summary>

- T1: Cara kerja Web (Client-Server flow)
- T2: HTTP vs HTTPS — SSL/TLS
- T3: HTTP Methods (GET, POST, PUT, PATCH, DELETE)
- T4: HTTP Status Code (2xx, 4xx, 5xx)
- T5: GET vs POST — keamanan & penggunaan
- T6: REST API — prinsip & format endpoint
- T7: MVC Architecture
- T8: Cookie vs Session
- T9: Authentication vs Authorization
- T10: SQL Injection & Prepared Statement
- T11: XSS & CSRF — serangan & pencegahan
- T12: JSON — struktur & penggunaan di API
- T13: Responsive Web Design — Media Query, Flexbox, Grid
- T14: Framework vs Library
- T15: SSR vs CSR (Server-Side vs Client-Side Rendering)

</details>

---

## 💡 Port Wajib Hafal

| Protokol | Port | Fungsi |
|---------|------|--------|
| HTTP | **80** | Web tidak terenkripsi |
| HTTPS | **443** | Web terenkripsi (SSL/TLS) |
| SSH | **22** | Remote server aman |
| FTP | **21** | Transfer file |
| SMTP | **25** | Kirim email |
| DNS | **53** | Resolusi domain ke IP |
| POP3 | **110** | Ambil email dari server |
| IMAP | **143** | Sinkronisasi email |

---

## ⚡ Hafalan Cepat

<details>
<summary>🗃️ Database</summary>

```
DDL = CREATE, ALTER, DROP, TRUNCATE
DML = SELECT, INSERT, UPDATE, DELETE
TCL = COMMIT, ROLLBACK, SAVEPOINT

WHERE  → filter SEBELUM GROUP BY
HAVING → filter SETELAH GROUP BY

INNER JOIN → data ada di kedua tabel (irisan)
LEFT JOIN  → semua kiri + kanan yang cocok (NULL jika tidak ada)

Normalisasi:
  1NF → nilai atomik (tidak ada multi-value dalam 1 sel)
  2NF → tidak ada Partial Dependency
  3NF → tidak ada Transitive Dependency

Anomali tanpa normalisasi:
  Insert Anomaly | Update Anomaly | Delete Anomaly

ACID Transaction:
  Atomicity | Consistency | Isolation | Durability
```

</details>

<details>
<summary>💻 Programming</summary>

```
4 Pilar OOP:
  Abstraction   → Ambil yang penting
  Encapsulation → Lindungi data (private + getter/setter)
  Inheritance   → Turunan mewarisi parent (extends) — IS-A
  Polymorphism  → Method sama, perilaku berbeda (override)

Access Modifier:
  public    → semua bisa akses
  protected → class sendiri + child
  private   → class sendiri saja

Stack = LIFO → Push/Pop → array_pop()   → Undo, Browser Back
Queue = FIFO → Enqueue/Dequeue → array_shift() → Antrian

Big O (terbaik → terburuk):
  O(1) → O(log n) → O(n) → O(n log n) → O(n²)

Linear Search = O(n), tidak perlu terurut
Binary Search = O(log n), HARUS terurut
```

</details>

<details>
<summary>🌐 Information Technology</summary>

```
CPU = ALU + CU + Register
Siklus: Fetch → Decode → Execute

Hierarki (tercepat): Register → Cache → RAM → SSD → HDD
Volatile: Register, Cache, RAM
Non-volatile: HDD, SSD, ROM

OSI 7 Layer (All People Seem To Need Data Processing):
  7-Application | 6-Presentation | 5-Session
  4-Transport   | 3-Network      | 2-Data Link | 1-Physical

Hub=L1(broadcast) | Switch=L2(MAC) | Router=L3(IP)

TCP = Connection-Oriented, akurat, ACK
UDP = Connectionless, cepat, no ACK

IP Kelas: A(1-126) | B(128-191) | C(192-223)
Private:  10.x | 172.16-31.x | 192.168.x.x

Cloud: IaaS=infrastruktur | PaaS=platform | SaaS=software
CIA:   Confidentiality + Integrity + Availability
```

</details>

<details>
<summary>🔧 Web System & Technology</summary>

```
HTTP Methods:
  GET=ambil | POST=buat | PUT=update semua
  PATCH=update sebagian | DELETE=hapus

Status Code:
  2xx=sukses | 4xx=client error | 5xx=server error
  200=OK | 201=Created | 401=Unauthorized
  403=Forbidden | 404=Not Found | 500=Server Error

REST: gunakan NOUN bukan verb
  GET /buku | POST /buku | GET /buku/{id}

MVC:
  Model=data | View=tampilan | Controller=alur

Auth:
  Authentication = "Siapa kamu?" (login)
  Authorization  = "Boleh apa?" (hak akses)

Cookie = di browser | Session = di server

Keamanan:
  SQL Injection → Prepared Statement
  XSS           → htmlspecialchars()
  CSRF          → CSRF Token
  Password      → password_hash() bcrypt
```

</details>

---

## 📁 Struktur File

```
📁 cheatsheet_kompre/
│
├── 📄 README.md                              ← Kamu di sini
│
├── 🗃️  DATABASE
│   ├── 📄 database.md                        ← Cheatsheet Database (teori + MySQL)
│   └── 📄 latihan_database.md                ← Soal latihan (SQL query + teori lisan)
│
├── 💻  PROGRAMMING
│   ├── 📄 programming_cheatsheet.md          ← Cheatsheet Programming (OOP + DSA)
│   └── 📄 latihan_programming.md             ← Soal latihan (tebak output + koding)
│
├── 🌐  INFORMATION TECHNOLOGY
│   ├── 📄 information_technology.md          ← Cheatsheet IT (Hardware + Jaringan)
│   └── 📄 latihan_information_technology.md  ← Soal latihan IT
│
└── 🔧  WEB SYSTEM & TECHNOLOGY
    ├── 📄 web_system_and_technology_cheatsheet.md ← Cheatsheet Web
    └── 📄 latihan_web_system.md              ← Soal latihan Web
```

---

<div align="center">

**Semangat ujian komprehensifnya! 🎓**

*"Belajar bukan untuk mengingat, tapi untuk memahami."*

</div>
