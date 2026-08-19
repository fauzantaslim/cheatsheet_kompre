# 📝 Soal Latihan Aktif — Database
> **Studi Kasus: Sistem Perpustakaan Digital**
> Format: Ujian tertulis → Buat query SQL dari studi kasus
> Kerjakan tanpa melihat cheatsheet dulu, lalu periksa jawabannya!

---

## 📋 Skema Database Perpustakaan

```sql
-- anggota (id, nim, nama, jurusan, angkatan, email)
-- buku (id, isbn, judul, pengarang, penerbit, tahun, stok)
-- kategori (id, nama_kategori)
-- buku_kategori (id_buku FK, id_kategori FK)
-- peminjaman (id, id_anggota FK, id_buku FK, tgl_pinjam, tgl_kembali, tgl_dikembalikan, denda)
-- petugas (id, nama, nip, jabatan)
```

**Relasi:**
- Satu anggota bisa meminjam banyak buku → **One-to-Many**
- Satu buku bisa dipinjam berkali-kali → **One-to-Many**
- Satu buku bisa punya banyak kategori & sebaliknya → **Many-to-Many**

---

## 🔵 Soal 1 — SELECT Dasar

**Studi Kasus:**
Tampilkan semua buku yang diterbitkan **setelah tahun 2015**, diurutkan berdasarkan **tahun terbaru** ke terlama. Hanya tampilkan kolom: `judul`, `pengarang`, `penerbit`, `tahun`.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
SELECT judul, pengarang, penerbit, tahun
FROM buku
WHERE tahun > 2015
ORDER BY tahun DESC;
```

**Konsep:** SELECT kolom tertentu, WHERE dengan kondisi angka, ORDER BY DESC

</details>

---

## 🔵 Soal 2 — Aggregate & GROUP BY

**Studi Kasus:**
Tampilkan **jumlah anggota per jurusan**, tetapi hanya tampilkan jurusan yang memiliki **lebih dari 10 anggota**, diurutkan dari jumlah terbanyak.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
SELECT
    jurusan,
    COUNT(id) AS total_anggota
FROM anggota
GROUP BY jurusan
HAVING total_anggota > 10
ORDER BY total_anggota DESC;
```

**Konsep:** COUNT(), GROUP BY, HAVING (filter setelah agregasi), ORDER BY

> ⚠️ WHERE tidak bisa dipakai di sini karena filter dilakukan SETELAH GROUP BY → harus pakai HAVING

</details>

---

## 🔵 Soal 3 — INNER JOIN

**Studi Kasus:**
Tampilkan **data peminjaman aktif** (belum dikembalikan / `tgl_dikembalikan` masih NULL). Tampilkan kolom: `nama anggota`, `nim`, `judul buku`, `tgl_pinjam`, `tgl_kembali` (batas kembali).

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
SELECT
    a.nama       AS nama_anggota,
    a.nim,
    b.judul      AS judul_buku,
    p.tgl_pinjam,
    p.tgl_kembali AS batas_kembali
FROM peminjaman p
JOIN anggota a ON a.id = p.id_anggota
JOIN buku b    ON b.id = p.id_buku
WHERE p.tgl_dikembalikan IS NULL
ORDER BY p.tgl_kembali ASC;
```

**Konsep:** INNER JOIN 2 tabel, filter IS NULL, alias kolom & tabel

</details>

---

## 🔵 Soal 4 — LEFT JOIN

**Studi Kasus:**
Tampilkan **semua anggota** beserta jumlah buku yang pernah mereka pinjam. Anggota yang belum pernah meminjam tetap ditampilkan dengan jumlah **0**.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
SELECT
    a.nim,
    a.nama,
    a.jurusan,
    COUNT(p.id) AS total_pinjam
FROM anggota a
LEFT JOIN peminjaman p ON a.id = p.id_anggota
GROUP BY a.id, a.nim, a.nama, a.jurusan
ORDER BY total_pinjam DESC;
```

**Konsep:** LEFT JOIN — semua anggota tampil meskipun belum pernah pinjam (COUNT akan 0, bukan NULL)

> **Kenapa LEFT JOIN, bukan INNER JOIN?**
> Karena INNER JOIN hanya menampilkan anggota yang **sudah pernah** pinjam. LEFT JOIN menampilkan **semua** anggota.

</details>

---

## 🔵 Soal 5 — Subquery

**Studi Kasus:**
Tampilkan buku-buku yang **stoknya di bawah rata-rata stok semua buku**. Tampilkan judul, pengarang, dan stoknya.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
SELECT judul, pengarang, stok
FROM buku
WHERE stok < (
    SELECT AVG(stok)
    FROM buku
)
ORDER BY stok ASC;
```

**Konsep:** Subquery di dalam WHERE, AVG()

</details>

---

## 🔵 Soal 6 — CASE Expression (Tebak Output!)

**Studi Kasus:**
Tampilkan status keterlambatan pengembalian buku:
- Sudah dikembalikan tepat waktu atau lebih awal → `"Tepat Waktu"`
- Belum dikembalikan dan masih dalam batas → `"Sedang Dipinjam"`
- Belum dikembalikan dan sudah melewati batas → `"TERLAMBAT"`

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
SELECT
    a.nama           AS nama_anggota,
    b.judul          AS judul_buku,
    p.tgl_pinjam,
    p.tgl_kembali,
    p.tgl_dikembalikan,
    CASE
        WHEN p.tgl_dikembalikan IS NOT NULL
             THEN 'Tepat Waktu'
        WHEN p.tgl_dikembalikan IS NULL
             AND CURDATE() <= p.tgl_kembali
             THEN 'Sedang Dipinjam'
        WHEN p.tgl_dikembalikan IS NULL
             AND CURDATE() > p.tgl_kembali
             THEN 'TERLAMBAT'
    END AS status_pengembalian
FROM peminjaman p
JOIN anggota a ON a.id = p.id_anggota
JOIN buku b    ON b.id = p.id_buku;
```

**Konsep:** CASE WHEN THEN ELSE END, CURDATE(), IS NULL, IS NOT NULL, JOIN

</details>

---

## 🔵 Soal 7 — INSERT, UPDATE, DELETE (DML)

**Studi Kasus:**

**a)** Tambahkan buku baru:
- ISBN: `978-602-123-456-7`
- Judul: `Pemrograman Web dengan Laravel`
- Pengarang: `Reza Pratama`
- Penerbit: `Informatika`
- Tahun: `2024`
- Stok: `5`

**b)** Anggota dengan ID 7 mengembalikan buku peminjaman ID 12 hari ini. Update `tgl_dikembalikan` dan kurangi denda jika ada (asumsikan denda sudah 0).

**c)** Hapus semua data peminjaman yang sudah dikembalikan **lebih dari 2 tahun lalu**.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
-- a) INSERT buku baru
INSERT INTO buku (isbn, judul, pengarang, penerbit, tahun, stok)
VALUES ('978-602-123-456-7', 'Pemrograman Web dengan Laravel',
        'Reza Pratama', 'Informatika', 2024, 5);

-- b) UPDATE pengembalian buku
UPDATE peminjaman
SET tgl_dikembalikan = CURDATE(),
    denda = 0
WHERE id = 12
  AND id_anggota = 7;

-- c) DELETE peminjaman lama (lebih dari 2 tahun lalu)
DELETE FROM peminjaman
WHERE tgl_dikembalikan IS NOT NULL
  AND tgl_dikembalikan < DATE_SUB(CURDATE(), INTERVAL 2 YEAR);
```

**Konsep:** INSERT INTO, UPDATE SET WHERE, DELETE WHERE, CURDATE(), DATE_SUB(), INTERVAL

</details>

---

## 🔵 Soal 8 — Transaction

**Studi Kasus:**
Ketika anggota **meminjam buku**, sistem harus:
1. Menambah record ke tabel `peminjaman`
2. Mengurangi `stok` buku sebanyak 1

Jika salah satu operasi gagal (misal: stok sudah 0), **batalkan semua perubahan**.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
START TRANSACTION;

-- 1. Cek stok tersedia (dilakukan di level aplikasi)
-- Jika stok = 0 maka ROLLBACK

-- 2. Tambah record peminjaman
INSERT INTO peminjaman (id_anggota, id_buku, tgl_pinjam, tgl_kembali)
VALUES (3, 7, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 7 DAY));

-- 3. Kurangi stok buku
UPDATE buku
SET stok = stok - 1
WHERE id = 7;

-- Jika semua berhasil
COMMIT;

-- Jika ada error
-- ROLLBACK;
```

**Konsep:** START TRANSACTION, COMMIT, ROLLBACK, DATE_ADD(), INTERVAL

> ⚠️ **Kenapa pakai Transaction?**
> Karena 2 operasi ini harus berjalan bersama (atomik). Tidak boleh stok berkurang tapi data peminjaman tidak tersimpan, atau sebaliknya.

</details>

---

## 🔵 Soal 9 — VIEW

**Studi Kasus:**
Buat VIEW bernama `rekap_peminjaman` yang menampilkan:
- Nama anggota, NIM, jurusan
- Judul buku yang dipinjam
- Status: "Aktif" (belum dikembalikan) atau "Selesai"
- Denda (jika ada)

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
CREATE VIEW rekap_peminjaman AS
SELECT
    a.nim,
    a.nama          AS nama_anggota,
    a.jurusan,
    b.judul         AS judul_buku,
    p.tgl_pinjam,
    p.tgl_kembali,
    p.denda,
    CASE
        WHEN p.tgl_dikembalikan IS NULL THEN 'Aktif'
        ELSE 'Selesai'
    END AS status
FROM peminjaman p
JOIN anggota a ON a.id = p.id_anggota
JOIN buku b    ON b.id = p.id_buku;

-- Menggunakan VIEW:
SELECT * FROM rekap_peminjaman
WHERE status = 'Aktif'
ORDER BY tgl_kembali ASC;
```

**Konsep:** CREATE VIEW AS SELECT, CASE, JOIN, menggunakan view seperti tabel biasa

</details>

---

## 🔵 Soal 10 — DDL: Buat Tabel + Constraints

**Studi Kasus:**
Buat tabel `peminjaman` dengan ketentuan:
- `id` auto increment primary key
- `id_anggota` referensi ke `anggota.id` — jika anggota dihapus, **tolak penghapusan** (RESTRICT)
- `id_buku` referensi ke `buku.id` — jika buku dihapus, **tolak** juga
- `tgl_pinjam` wajib diisi (NOT NULL), default hari ini
- `tgl_kembali` wajib diisi
- `tgl_dikembalikan` boleh NULL (belum dikembalikan)
- `denda` nilainya tidak boleh negatif (CHECK), default 0

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```sql
CREATE TABLE peminjaman (
    id                 INT PRIMARY KEY AUTO_INCREMENT,
    id_anggota         INT NOT NULL,
    id_buku            INT NOT NULL,
    tgl_pinjam         DATE NOT NULL DEFAULT (CURDATE()),
    tgl_kembali        DATE NOT NULL,
    tgl_dikembalikan   DATE NULL,
    denda              INT NOT NULL DEFAULT 0,

    CONSTRAINT fk_peminjaman_anggota
        FOREIGN KEY (id_anggota) REFERENCES anggota(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,

    CONSTRAINT fk_peminjaman_buku
        FOREIGN KEY (id_buku) REFERENCES buku(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,

    CONSTRAINT chk_denda
        CHECK (denda >= 0)
);
```

**Konsep:** CREATE TABLE, PRIMARY KEY, AUTO_INCREMENT, FOREIGN KEY, ON DELETE RESTRICT, CHECK, NOT NULL, DEFAULT

</details>

---

## 🎯 Bonus — Normalisasi ERD Perpustakaan

**Studi Kasus:**
Diberikan tabel awal (belum dinormalisasi):

| TglPinjam | NIM | NamaAnggota | Jurusan | JudulBuku | Pengarang | Penerbit | Kategori |
|-----------|-----|-------------|---------|-----------|-----------|----------|----------|
| 01/08/26 | 2301001 | Budi | TI | Clean Code | Martin | O'Reilly | Pemrograman, OOP |
| 01/08/26 | 2301001 | Budi | TI | Laravel 10 | Taylor | Packt | PHP, Web |
| 05/08/26 | 2301002 | Ani | SI | Clean Code | Martin | O'Reilly | Pemrograman, OOP |

**Tentukan:**
a) Masalah di tabel ini sebelum dinormalisasi
b) Hasil setelah 1NF
c) Hasil setelah 3NF (tabel akhir + PK/FK)

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**a) Masalah (UNF):**
- Kolom `Kategori` berisi lebih dari satu nilai → tidak atomik
- Redundansi: NamaAnggota, Jurusan berulang; JudulBuku, Pengarang, Penerbit berulang

**b) Setelah 1NF** — pecah Kategori jadi per baris:

| TglPinjam | NIM | NamaAnggota | Jurusan | JudulBuku | Pengarang | Penerbit | Kategori |
|---|---|---|---|---|---|---|---|
| 01/08/26 | 2301001 | Budi | TI | Clean Code | Martin | O'Reilly | Pemrograman |
| 01/08/26 | 2301001 | Budi | TI | Clean Code | Martin | O'Reilly | OOP |

**c) Setelah 3NF:**

**Tabel anggota** (PK: NIM):

| NIM (PK) | NamaAnggota | Jurusan |
|---|---|---|

**Tabel buku** (PK: isbn/id):

| id (PK) | JudulBuku | Pengarang | Penerbit |
|---|---|---|---|

**Tabel kategori** (PK: id):

| id (PK) | NamaKategori |
|---|---|

**Tabel buku_kategori** (Many-to-Many junction):

| id_buku (FK) | id_kategori (FK) |
|---|---|

**Tabel peminjaman** (PK: id):

| id (PK) | NIM (FK) | id_buku (FK) | TglPinjam |
|---|---|---|---|

</details>

---

## 📊 Konsep Kunci yang Wajib Dikuasai

| Topik | Yang Sering Keluar |
|-------|-------------------|
| **SELECT + WHERE** | Kondisi IS NULL, BETWEEN, LIKE, IN |
| **Agregasi** | COUNT, SUM, AVG + GROUP BY + HAVING |
| **JOIN** | INNER JOIN vs LEFT JOIN — hafal perbedaannya! |
| **Subquery** | WHERE ... > (SELECT AVG...) |
| **CASE** | CASE WHEN ... THEN ... ELSE ... END |
| **DML** | INSERT, UPDATE, DELETE dengan WHERE |
| **Transaction** | START TRANSACTION → COMMIT / ROLLBACK |
| **VIEW** | CREATE VIEW, kemudian pakai seperti tabel biasa |
| **DDL + Constraint** | PRIMARY KEY, FOREIGN KEY, CHECK, NOT NULL |
| **Normalisasi** | 1NF → 2NF → 3NF dan alasannya |

```text
INGAT:
  WHERE  → filter SEBELUM GROUP BY (filter baris)
  HAVING → filter SETELAH GROUP BY (filter hasil agregasi)

  INNER JOIN → hanya data yang ada di kedua tabel
  LEFT JOIN  → semua data kiri, kanan bisa NULL

  COMMIT   → simpan transaksi permanen
  ROLLBACK → batalkan semua perubahan dalam transaksi
```

---
---

# BAGIAN C — SOAL TEORI & UJIAN LISAN

> Latih kemampuan verbal — jawab dengan suara keras sebelum buka jawaban!
> Format: pertanyaan langsung seperti yang biasa ditanyakan dosen saat ujian lisan.

---

## 💬 T1 — Apa itu Database dan DBMS?

**Pertanyaan:** Apa perbedaan antara **Database** dan **DBMS**? Berikan contoh!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | Database | DBMS |
|--|---------|------|
| Definisi | Kumpulan data yang terorganisir | Software untuk mengelola database |
| Analogi | Lemari arsip (tempat data) | Petugas arsip (yang mengelola) |
| Contoh | Data mahasiswa, data buku | MySQL, PostgreSQL, Oracle, SQL Server |

**Jawaban singkat untuk lisan:**
> "Database adalah kumpulan data yang terstruktur dan saling berhubungan. DBMS adalah software yang digunakan untuk membuat, mengelola, dan mengakses database tersebut. Contohnya: data mahasiswa adalah database-nya, MySQL adalah DBMS-nya."

</details>

---

## 💬 T2 — Apa itu ERD dan komponen-komponennya?

**Pertanyaan:** Jelaskan apa itu ERD dan sebutkan komponen-komponennya beserta simbolnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**ERD (Entity Relationship Diagram)** adalah diagram yang merepresentasikan struktur data dan hubungan antar data dalam sebuah sistem.

| Komponen | Simbol | Fungsi |
|----------|--------|--------|
| **Entity** | Kotak / Persegi | Objek nyata yang datanya disimpan (misal: Mahasiswa, Buku) |
| **Attribute** | Oval / Elips | Karakteristik/data dari entity (misal: nama, nim, email) |
| **Relationship** | Belah Ketupat | Hubungan antar entity (misal: "meminjam") |
| **Primary Key** | Oval bergaris bawah | Attribute yang menjadi identitas unik |
| **Weak Entity** | Kotak ganda | Entity yang tidak bisa berdiri sendiri |

**Jawaban singkat:**
> "ERD adalah diagram untuk memodelkan data. Komponennya ada tiga: Entity (kotak) sebagai objek, Attribute (oval) sebagai data dari entity, dan Relationship (belah ketupat) sebagai hubungan antar entity."

</details>

---

## 💬 T3 — Jelaskan jenis-jenis Kardinalitas!

**Pertanyaan:** Ada berapa jenis kardinalitas? Jelaskan masing-masing dengan contoh nyata!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Kardinalitas** = derajat relasi — menunjukkan berapa banyak entitas yang bisa berelasi.

| Jenis | Penjelasan | Contoh Nyata |
|-------|------------|-------------|
| **One-to-One (1:1)** | 1 entity A hanya berelasi dengan 1 entity B | Mahasiswa ↔ KTM (1 mahasiswa punya 1 KTM) |
| **One-to-Many (1:N)** | 1 entity A bisa berelasi dengan banyak B | Dosen → banyak Mahasiswa bimbingan |
| **Many-to-One (N:1)** | Banyak A berelasi dengan 1 B | Banyak Mahasiswa → 1 Jurusan |
| **Many-to-Many (M:N)** | Banyak A bisa berelasi dengan banyak B | Mahasiswa ↔ Mata Kuliah |

> **Catatan:** Many-to-Many selalu membutuhkan tabel penghubung (junction table).
> Contoh: tabel `krs` menghubungkan `mahasiswa` dan `matakuliah`.

</details>

---

## 💬 T4 — Apa perbedaan Super Key, Candidate Key, Primary Key, dan Foreign Key?

**Pertanyaan:** Jelaskan keempat jenis key tersebut dan hubungannya satu sama lain!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Contoh tabel Mahasiswa:**

| NIM | NIK | Email | Nama |
|-----|-----|-------|------|
| 2301001 | 3275010101010001 | budi@mail.com | Budi |

| Key | Definisi | Contoh |
|-----|---------|--------|
| **Super Key** | Satu atau lebih atribut yang dapat mengidentifikasi baris secara unik | NIM, NIK, Email, NIM+Nama, NIM+NIK |
| **Candidate Key** | Super Key yang **paling minimal** (tidak bisa dikurangi lagi) | NIM, NIK, Email |
| **Primary Key** | **Satu** Candidate Key yang **dipilih** sebagai identitas utama | NIM |
| **Foreign Key** | Atribut yang **merujuk ke Primary Key** tabel lain | `id_jurusan` di tabel Mahasiswa |

**Hubungan:** Super Key ⊃ Candidate Key ⊃ Primary Key

**Jawaban singkat untuk lisan:**
> "Super Key adalah semua atribut yang bisa mengidentifikasi baris secara unik. Candidate Key adalah Super Key yang minimal. Primary Key adalah Candidate Key yang dipilih sebagai identitas utama. Foreign Key adalah atribut yang merujuk ke Primary Key tabel lain untuk menjaga integritas referensial."

</details>

---

## 💬 T5 — Apa itu Normalisasi dan mengapa penting?

**Pertanyaan:** Jelaskan apa itu normalisasi, tujuannya, dan apa yang terjadi jika database tidak dinormalisasi!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Normalisasi** adalah proses merancang struktur tabel database untuk **menghilangkan redundansi (data duplikat)** dan **inkonsistensi data**.

**Tujuan Normalisasi:**
- Mengurangi duplikasi data
- Mencegah anomali saat INSERT, UPDATE, DELETE
- Menjaga konsistensi dan integritas data
- Menghemat storage

**Anomali yang terjadi jika tidak dinormalisasi:**

| Anomali | Penjelasan | Contoh |
|---------|------------|--------|
| **Insert Anomaly** | Tidak bisa menambah data tanpa data lain | Tidak bisa tambah mata kuliah baru tanpa ada mahasiswa |
| **Update Anomaly** | Harus update banyak baris untuk 1 perubahan | Ganti nama dosen → harus update semua baris |
| **Delete Anomaly** | Hapus data, data lain ikut terhapus | Hapus mahasiswa terakhir → info mata kuliah hilang |

**Jawaban singkat:**
> "Normalisasi adalah proses mengorganisir tabel database untuk menghilangkan redundansi dan mencegah anomali data. Penting karena jika tidak dinormalisasi, bisa terjadi insert anomaly, update anomaly, dan delete anomaly yang membuat data tidak konsisten."

</details>

---

## 💬 T6 — Jelaskan 1NF, 2NF, dan 3NF!

**Pertanyaan:** Apa syarat masing-masing bentuk normal? Apa yang dihilangkan di setiap tahap?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Bentuk Normal | Syarat | Yang Dihilangkan |
|---------------|--------|-----------------|
| **1NF** | Setiap nilai harus atomik (satu nilai per sel), ada primary key, tidak ada repeating group | Multi-value dalam satu sel |
| **2NF** | Sudah 1NF + tidak ada **Partial Dependency** (semua atribut non-key bergantung PENUH pada PK) | Partial Dependency |
| **3NF** | Sudah 2NF + tidak ada **Transitive Dependency** (atribut non-key tidak bergantung pada atribut non-key lain) | Transitive Dependency |

**Definisi Dependency:**
- **Partial Dependency:** Atribut non-key hanya bergantung pada **sebagian** primary key (terjadi saat PK komposit)
  - Contoh: PK=(NoFaktur, KodeBarang), tapi NamaBarang hanya bergantung pada KodeBarang saja
- **Transitive Dependency:** A → B → C (C bergantung pada B, B bergantung pada A)
  - Contoh: NoFaktur → NoHP → NamaPelanggan

**Jawaban singkat:**
> "1NF mensyaratkan nilai atomik dan tidak ada repeating group. 2NF mensyaratkan tidak ada partial dependency yaitu setiap atribut non-key harus bergantung penuh pada primary key. 3NF mensyaratkan tidak ada transitive dependency yaitu atribut non-key tidak boleh bergantung pada atribut non-key lainnya."

</details>

---

## 💬 T7 — Apa itu Denormalisasi? Kapan digunakan?

**Pertanyaan:** Jelaskan apa itu denormalisasi, kegunaannya, dan risikonya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Denormalisasi** adalah proses menggabungkan kembali tabel yang telah dinormalisasi untuk **meningkatkan performa query**.

| Aspek | Normalisasi | Denormalisasi |
|-------|-------------|---------------|
| Tujuan | Kurangi redundansi | Tingkatkan performa baca |
| INSERT/UPDATE | Lebih efisien | Lebih kompleks |
| SELECT | Butuh banyak JOIN | Lebih cepat (sedikit JOIN) |
| Storage | Hemat | Boros |
| Konsistensi | Terjaga | Risiko inkonsistensi |

**Kapan pakai denormalisasi:**
- Sistem lebih banyak **READ** daripada WRITE
- Query melibatkan banyak JOIN yang lambat
- Performa menjadi prioritas utama (misal: laporan/dashboard)

**Contoh teknik denormalisasi:**
- Derived Attribute → simpan hasil perhitungan (kolom `total`)
- Additional Attribute → salin kolom dari tabel lain untuk hindari JOIN
- Summary Table → tabel ringkasan laporan bulanan

</details>

---

## 💬 T8 — Apa perbedaan DDL, DML, DCL, dan TCL?

**Pertanyaan:** Sebutkan dan jelaskan 4 kategori perintah SQL beserta contoh perintahnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Kategori | Kepanjangan | Fungsi | Perintah |
|----------|-------------|--------|---------|
| **DDL** | Data Definition Language | Mendefinisikan struktur database | CREATE, ALTER, DROP, TRUNCATE |
| **DML** | Data Manipulation Language | Memanipulasi data dalam tabel | SELECT, INSERT, UPDATE, DELETE |
| **DCL** | Data Control Language | Mengatur hak akses pengguna | GRANT, REVOKE |
| **TCL** | Transaction Control Language | Mengatur transaksi | COMMIT, ROLLBACK, SAVEPOINT |

**Perbedaan penting:**
- DDL → otomatis COMMIT, tidak bisa di-ROLLBACK
- DML → bisa di-ROLLBACK dalam transaksi
- TCL → menentukan apakah DML disimpan atau dibatalkan

</details>

---

## 💬 T9 — Apa itu Transaction dan sifat ACID?

**Pertanyaan:** Jelaskan apa itu Transaction dan apa yang dimaksud dengan ACID!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Transaction** adalah serangkaian operasi SQL yang diperlakukan sebagai **satu unit kerja** — semua berhasil atau semua gagal.

**Sifat ACID:**

| Sifat | Kepanjangan | Penjelasan |
|-------|------------|------------|
| **A** | Atomicity | Semua operasi berhasil ATAU semua dibatalkan. Tidak ada yang setengah-setengah |
| **C** | Consistency | Database selalu dalam keadaan konsisten sebelum dan sesudah transaksi |
| **I** | Isolation | Transaksi yang berjalan bersamaan tidak saling mengganggu |
| **D** | Durability | Setelah COMMIT, data tersimpan permanen meskipun terjadi crash |

**Contoh nyata (transfer bank):**
```text
Transfer Rp 100.000 dari Rekening A ke B:
1. Kurangi saldo A sebesar 100.000
2. Tambah saldo B sebesar 100.000

Tanpa Transaction: jika langkah 1 berhasil tapi langkah 2 gagal
→ Uang hilang! (tidak konsisten)

Dengan Transaction + Atomicity:
→ Jika salah satu gagal, keduanya di-ROLLBACK
```

</details>

---

## 💬 T10 — Apa perbedaan DELETE, TRUNCATE, dan DROP?

**Pertanyaan:** Jelaskan perbedaan ketiga perintah SQL tersebut!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Fitur | DELETE | TRUNCATE | DROP |
|-------|--------|----------|------|
| **Fungsi** | Hapus baris tertentu | Hapus semua data | Hapus tabel beserta strukturnya |
| **WHERE** | Bisa digunakan | Tidak bisa | Tidak relevan |
| **Kategori** | DML | DDL | DDL |
| **ROLLBACK** | Bisa di-rollback | Tidak bisa | Tidak bisa |
| **Auto Increment** | Tidak reset | Reset ke 1 | Dihapus |
| **Trigger** | Mengaktifkan trigger | Tidak | Tidak |

```sql
DELETE FROM mahasiswa WHERE angkatan = 2015;  -- Hapus sebagian
TRUNCATE mahasiswa;                            -- Kosongkan semua isi
DROP TABLE mahasiswa;                          -- Hapus tabel sepenuhnya
```

**Jawaban cepat:** DELETE = hapus baris, TRUNCATE = kosongkan tabel, DROP = hapus tabel

</details>

---

## 💬 T11 — Apa perbedaan WHERE dan HAVING?

**Pertanyaan:** Kapan menggunakan WHERE dan kapan menggunakan HAVING?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | WHERE | HAVING |
|--|-------|--------|
| **Waktu eksekusi** | Sebelum GROUP BY | Setelah GROUP BY |
| **Untuk memfilter** | Baris individual | Hasil agregasi (COUNT, SUM, AVG...) |
| **Bisa pakai fungsi agregat?** | Tidak | Ya |

```sql
-- WHERE: filter data mentah sebelum dikelompokkan
SELECT jurusan, COUNT(*) AS total
FROM mahasiswa
WHERE angkatan = 2021          -- ← filter dulu (baris)
GROUP BY jurusan;

-- HAVING: filter hasil setelah dikelompokkan
SELECT jurusan, COUNT(*) AS total
FROM mahasiswa
GROUP BY jurusan
HAVING total > 20;             -- ← filter hasil agregasi

-- Bisa dipakai bersamaan
SELECT jurusan, COUNT(*) AS total
FROM mahasiswa
WHERE angkatan = 2021          -- ← filter baris dulu
GROUP BY jurusan
HAVING total > 10;             -- ← baru filter hasil
```

</details>

---

## 💬 T12 — Apa itu INDEX dan bagaimana cara kerjanya?

**Pertanyaan:** Jelaskan apa itu index pada database, keuntungan, dan kekurangannya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Index** adalah struktur data tambahan yang dibuat untuk **mempercepat pencarian** data tanpa harus scan seluruh tabel.

**Analogi:** Index buku — daripada baca seluruh buku untuk cari topik, cukup lihat daftar isi.

**Cara kerja:**
```text
Tanpa Index: SELECT * WHERE nama = 'Budi'
→ Scan semua baris dari atas ke bawah → O(n)

Dengan Index pada kolom 'nama':
→ Langsung ke lokasi data → O(log n)
```

**Trade-off Index:**

| Keuntungan | Kekurangan |
|------------|-----------|
| SELECT lebih cepat | INSERT lebih lambat (index harus diupdate) |
| - | UPDATE lebih lambat |
| - | DELETE lebih lambat |
| - | Butuh storage tambahan |

**Kapan pakai index:**
- Kolom yang sering dipakai di WHERE
- Kolom yang dipakai di JOIN
- Kolom yang dipakai di ORDER BY

**Jangan pakai index pada:**
- Tabel kecil
- Kolom yang jarang diquery
- Kolom yang sering berubah nilainya

```sql
-- Buat index
ALTER TABLE mahasiswa ADD INDEX idx_nama (nama);

-- Full-text index untuk pencarian teks
ALTER TABLE buku ADD FULLTEXT (judul, pengarang);
```

</details>

---

## 💬 T13 — Apa perbedaan INNER JOIN, LEFT JOIN, RIGHT JOIN, dan CROSS JOIN?

**Pertanyaan:** Jelaskan keempat jenis JOIN beserta kapan menggunakannya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| JOIN | Hasil | Diagram Venn |
|------|-------|-------------|
| **INNER JOIN** | Hanya baris yang ada di **kedua** tabel | A ∩ B |
| **LEFT JOIN** | Semua baris kiri + baris kanan yang cocok (NULL jika tidak ada) | A ∪ (A ∩ B) |
| **RIGHT JOIN** | Semua baris kanan + baris kiri yang cocok (NULL jika tidak ada) | B ∪ (A ∩ B) |
| **CROSS JOIN** | Semua kombinasi baris (kartesian product) | A × B |

**Kapan menggunakan:**
- **INNER JOIN** → ingin data yang berelasi di kedua tabel
- **LEFT JOIN** → ingin semua data dari tabel kiri, meski tidak punya relasi di kanan
  - Contoh: semua mahasiswa, termasuk yang belum punya KRS
- **RIGHT JOIN** → jarang dipakai (bisa diganti LEFT JOIN dengan urutan dibalik)
- **CROSS JOIN** → kombinasi semua data (misal: semua warna × semua ukuran baju)

**Contoh visual:**
```text
Tabel A (anggota): Budi, Ani, Cici
Tabel B (peminjaman): Budi→Buku1, Ani→Buku2

INNER JOIN → Budi, Ani           (yang punya peminjaman)
LEFT JOIN  → Budi, Ani, Cici     (Cici NULL di kolom buku)
```

</details>

---

## 💬 T14 — Apa itu VIEW? Apa kelebihan dan kekurangannya?

**Pertanyaan:** Jelaskan konsep VIEW dalam database!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**VIEW** adalah tabel **virtual** yang hasil dari query SELECT yang disimpan dengan nama tertentu. Data VIEW tidak disimpan secara fisik — VIEW hanya menyimpan definisi query-nya.

**Kelebihan VIEW:**
- **Keamanan** — bisa expose hanya kolom tertentu ke user
- **Simplifikasi** — menyembunyikan query kompleks, dipakai seperti tabel biasa
- **Reusability** — query yang sering dipakai tidak perlu ditulis ulang
- **Konsistensi** — perubahan query cukup di satu tempat

**Kekurangan VIEW:**
- Tidak selalu bisa dipakai untuk INSERT/UPDATE/DELETE
- Bisa lambat jika query dasarnya kompleks (setiap akses eksekusi query ulang)

```sql
-- Buat VIEW
CREATE VIEW anggota_aktif AS
SELECT a.nim, a.nama, COUNT(p.id) AS total_pinjam
FROM anggota a
LEFT JOIN peminjaman p ON a.id = p.id_anggota
GROUP BY a.id;

-- Pakai seperti tabel biasa
SELECT * FROM anggota_aktif WHERE total_pinjam > 5;

-- Hapus VIEW
DROP VIEW anggota_aktif;
```

</details>

---

## 💬 T15 — Apa itu Referential Integrity dan Foreign Key Action?

**Pertanyaan:** Jelaskan apa itu referential integrity dan apa saja foreign key action yang ada!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Referential Integrity** adalah aturan yang memastikan **hubungan antar tabel selalu konsisten** — nilai Foreign Key harus selalu merujuk ke Primary Key yang ada di tabel referensi.

Contoh: `id_anggota` di tabel `peminjaman` harus merujuk ke `id` yang ada di tabel `anggota`. Tidak boleh ada peminjaman dari anggota yang tidak terdaftar.

**Foreign Key Actions** (apa yang terjadi saat data di tabel parent dihapus/diupdate):

| Action | ON DELETE | ON UPDATE | Penjelasan |
|--------|-----------|-----------|------------|
| **CASCADE** | Child ikut terhapus | Child ikut terupdate | Perubahan parent "mengalir" ke child |
| **RESTRICT** | Tolak hapus parent | Tolak update parent | Proteksi — tidak bisa hapus jika masih ada child |
| **SET NULL** | FK child di-set NULL | FK child di-set NULL | Relasi dilepas, data child tetap ada |
| **NO ACTION** | Sama dengan RESTRICT | Sama dengan RESTRICT | Default di beberapa DBMS |

**Contoh pemilihan action:**
- Anggota dihapus → peminjaman ikut terhapus → `ON DELETE CASCADE`
- Buku dihapus → tolak jika masih ada di peminjaman aktif → `ON DELETE RESTRICT`
- Petugas dihapus → set NULL di kolom petugas → `ON DELETE SET NULL`

</details>

---

## 🎤 Tips Ujian Lisan Database

```text
STRUKTUR JAWABAN YANG BAIK:
  1. Definisi singkat (1-2 kalimat)
  2. Tujuan / kegunaan
  3. Contoh konkret
  4. Perbedaan dengan konsep lain (jika relevan)

KATA KUNCI YANG HARUS SERING DISEBUT:
  → Redundansi / duplikasi data
  → Integritas data (referential integrity)
  → Atomik (nilai tidak bisa dibagi lagi)
  → Anomali (insert, update, delete anomaly)
  → Ketergantungan fungsional (functional dependency)
  → Partial dependency vs Transitive dependency

URUTAN NORMALISASI WAJIB HAFAL:
  UNF → 1NF (nilai atomik)
      → 2NF (hilangkan partial dependency)
      → 3NF (hilangkan transitive dependency)

PERBEDAAN PENTING YANG SERING DITANYA:
  WHERE vs HAVING     → sebelum vs sesudah GROUP BY
  DELETE vs TRUNCATE  → DML bisa rollback vs DDL tidak bisa
  INNER vs LEFT JOIN  → irisan vs semua kiri
  PK vs FK            → identitas sendiri vs merujuk ke tabel lain
  Normalisasi vs Denormalisasi → konsistensi vs performa
```
