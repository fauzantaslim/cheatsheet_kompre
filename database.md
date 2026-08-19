# 📗 Cheatsheet Database
> **Mata Kuliah:** Database | **Program Studi:** Teknik Informatika Kelas A & B
> Kompilasi dari: Basis Data (Teori) + MySQL (Praktik)

---

# BAGIAN 1 — KONSEP BASIS DATA

## Bahasa Basis Data

| Kategori | Kepanjangan | Perintah |
|----------|-------------|---------|
| **DDL** | Data Definition Language | CREATE, ALTER, DROP, TRUNCATE |
| **DML** | Data Manipulation Language | SELECT, INSERT, UPDATE, DELETE |
| **DCL** | Data Control Language | GRANT, REVOKE |
| **TCL** | Transaction Control Language | COMMIT, ROLLBACK, SAVEPOINT |

---

## Model Data & ERD

### Komponen ERD (Entity Relationship Diagram)

| Komponen | Simbol | Penjelasan |
|----------|--------|------------|
| **Entity** | Kotak / Persegi | Individu yang mewakili data nyata |
| **Attribute** | Oval / Elips | Data yang mendeskripsikan entity |
| **Relationship** | Belah Ketupat | Hubungan antar entity |

### Jenis Attribute

| Jenis | Penjelasan | Contoh |
|-------|------------|--------|
| **Key Attribute** | Identitas unik entity | NIM, NIK, Email |
| **Simple Attribute** | Tidak bisa diuraikan lagi | Nama, Usia |
| **Composite Attribute** | Masih bisa diuraikan | Alamat (jalan, kota, kode pos) |
| **Single Value** | Satu nilai saja | Tanggal lahir |
| **Multi Value** | Lebih dari satu nilai | No. telepon (bisa lebih dari satu) |
| **Mandatory** | Wajib diisi (NOT NULL) | Nama pelanggan |
| **Derived** | Dihitung dari attribute lain | Usia (dari tanggal lahir) |

---

## Kardinalitas / Derajat Relasi

Menunjukkan **jumlah entity** yang dapat berelasi dengan entity lainnya.

| Jenis | Penjelasan | Contoh |
|-------|------------|--------|
| **One-to-One (1:1)** | A hanya berhubungan dengan 1 B, dan sebaliknya | Mahasiswa - KTM |
| **One-to-Many (1:N)** | A bisa berhubungan dengan banyak B | Dosen - Mahasiswa |
| **Many-to-One (N:1)** | Banyak A hanya berhubungan dengan 1 B | Mahasiswa - Jurusan |
| **Many-to-Many (M:N)** | Banyak A bisa berhubungan dengan banyak B | Mahasiswa - Mata Kuliah |

### Notasi Crow's Foot (ERD Modern)

```text
|o--   = Zero or One
||--   = Exactly One
}o--   = Zero or Many
}|--   = One or Many
```

---

## Jenis-Jenis Key

### Tabel Mahasiswa (Contoh)

| NIM | NIK | Nama |
|-----|-----|------|
| 2301001 | 3275010101010001 | Budi |
| 2301002 | 3275010101010002 | Ani |

| Jenis Key | Penjelasan | Contoh |
|-----------|------------|--------|
| **Super Key** | Satu/lebih atribut yang mengidentifikasi baris secara unik | NIM, NIK, NIM+Nama, NIM+NIK |
| **Candidate Key** | Super Key paling minimal | NIM, NIK |
| **Primary Key** | Candidate Key yang dipilih sebagai identitas utama | NIM |
| **Foreign Key** | Atribut yang merujuk ke Primary Key tabel lain | id_jurusan di tabel Mahasiswa |
| **Composite Key** | Primary Key dari gabungan 2+ kolom | (NoFaktur, KodeBarang) |

### Karakteristik Primary Key
- Nilainya harus **unik**
- **Tidak boleh NULL**
- Setiap tabel hanya memiliki **satu** Primary Key

### Karakteristik Foreign Key
- Merujuk ke **Primary Key** tabel lain
- Nilainya **boleh berulang**
- Menjaga **Referential Integrity**

---

## Normalisasi Data

Proses **menghilangkan data redundan** dan tidak konsisten.

### Alur Normalisasi

```text
UNF (Unnormalized Form)
  ↓  Tiap sel hanya satu nilai
1NF (First Normal Form)
  ↓  Hilangkan Partial Dependency
2NF (Second Normal Form)
  ↓  Hilangkan Transitive Dependency
3NF (Third Normal Form)
```

---

## 1NF (First Normal Form)

### Syarat:
- Setiap atribut memiliki nilai **atomik** (satu nilai per sel)
- Tidak ada **repeating group** (kelompok data berulang)
- Setiap baris dapat diidentifikasi secara unik (punya primary key)
- Setiap atribut memiliki tipe data konsisten

### Contoh — Sebelum 1NF (UNF):

| No Faktur | Kode Barang | Nama Barang |
|-----------|-------------|-------------|
| 035 | DVD17, KBD09 | DVD Blank, Keyboard |

**Masalah:** Satu sel berisi lebih dari satu nilai.

### Setelah 1NF:

| No Faktur | Kode Barang | Nama Barang |
|-----------|-------------|-------------|
| 035 | DVD17 | DVD Blank |
| 035 | KBD09 | Keyboard |

---

## 2NF (Second Normal Form)

### Syarat:
- Sudah memenuhi **1NF**
- Tidak ada **Partial Dependency** (setiap atribut non-key bergantung **penuh** pada primary key)
- Jika primary key **komposit**, semua atribut harus bergantung pada **seluruh** primary key

### Contoh — Data 1NF dengan PK = (NoFaktur, KodeBarang):

**Ketergantungan parsial yang ditemukan:**
- `KodeBarang → NamaBarang, Satuan` (hanya bergantung pada sebagian PK)
- `NoFaktur → Tgl, Nama, Alamat, NoHP` (hanya bergantung pada sebagian PK)

### Hasil 2NF — pisahkan ke tabel berbeda:

**Tabel Barang:**

| KodeBarang (PK) | NamaBarang | Satuan |
|------------|------------|--------|
| DVD17 | DVD Blank | keping |
| KBD09 | Keyboard | buah |

**Tabel Faktur:**

| NoFaktur (PK) | Tgl | Nama | Alamat | NoHP |
|------------|-----|------|--------|------|
| 035 | 30/6/26 | Polan | Jl. Abc 7 | 0812345678 |

**Tabel Detail Faktur:**

| NoFaktur (FK) | KodeBarang (FK) | Jumlah | HargaSatuan |
|------------|------------|--------|------------|
| 035 | DVD17 | 10 | 3.000 |

---

## 3NF (Third Normal Form)

### Syarat:
- Sudah memenuhi **2NF**
- Tidak ada **Transitive Dependency** (atribut non-key tidak bergantung pada atribut non-key lain)

### Contoh — Ketergantungan Transitif:

```text
NoFaktur → NoHP → Nama, Alamat
```

Karena Nama dan Alamat bergantung pada NoHP (bukan langsung NoFaktur), ini adalah **transitive dependency**.

### Hasil 3NF — pisahkan:

**Tabel Faktur:**

| NoFaktur (PK) | Tgl | NoHP (FK) |
|------------|-----|-----------|
| 035 | 30/6/26 | 0812345678 |

**Tabel Pelanggan:**

| NoHP (PK) | Nama | Alamat |
|-----------|------|--------|
| 0812345678 | Polan | Jl. Abc 7 |

---

## Ringkasan Normalisasi

| Bentuk Normal | Yang Dihilangkan | Syarat Tambahan |
|---------------|------------------|-----------------|
| **1NF** | Repeating Group & Multi-value cell | Nilai atomik, ada PK |
| **2NF** | Partial Dependency | Sudah 1NF |
| **3NF** | Transitive Dependency | Sudah 2NF |

---

## Denormalisasi Data

Proses **menggabungkan kembali** tabel-tabel yang telah dinormalisasi untuk meningkatkan performa query.

### Kapan Digunakan:
- Data lebih sering **dibaca** (read) daripada diubah (write)
- Query kompleks dengan banyak JOIN
- Performa menjadi prioritas

### Trade-off:
| Normalisasi | Denormalisasi |
|-------------|---------------|
| Mengurangi redundansi | Meningkatkan performa |
| INSERT/UPDATE cepat | SELECT lebih cepat |
| Konsistensi data terjaga | Risiko inkonsistensi data |

### Jenis-Jenis Denormalisasi

| Jenis | Penjelasan | Contoh |
|-------|------------|--------|
| **Derived Attribute** | Simpan hasil perhitungan | Kolom `Total = Qty x Harga` |
| **Additional Attribute** | Salin atribut dari tabel lain | Tambah `NamaPelanggan` di tabel Faktur |
| **Summary Table** | Tabel ringkasan | Tabel `PenjualanBulanan` |
| **Attribute for Search** | Atribut khusus pencarian | Kolom `KataKunci` |
| **Immutable Table** | Data tidak berubah | Log aktivitas, histori transaksi |

---

## Model Data Lainnya

| Model | Penjelasan | Contoh |
|-------|------------|--------|
| **Weak Entity** | Entity tidak bisa berdiri sendiri | Dompet (bergantung pada Pembeli) |
| **Sub Entity** | Entity turunan dengan attribute berbeda | ISA diagram (mirip inheritance OOP) |
| **Unary Relation** | Relasi pada entitas dirinya sendiri | Fitur referral (Pelanggan mereferensikan Pelanggan) |
| **Multi Relation** | Relasi lebih dari dua entitas | - |
| **Redundant Relation** | Relasi antar entitas lebih dari satu | Pembeli-Barang: membeli dan menyukai |

---
---

# BAGIAN 2 — MySQL PRAKTIK

## Koneksi ke MySQL

```bash
# Koneksi standar
mysql -u root -p

# Koneksi melalui host tertentu (Docker)
mysql -h 127.0.0.1 -P 3306 -u root -p
```

---

## Manajemen Database

```sql
SHOW DATABASES;                    -- Lihat semua database
CREATE DATABASE nama_database;     -- Buat database
DROP DATABASE nama_database;       -- Hapus database
USE nama_database;                 -- Pilih database
SHOW ENGINES;                      -- Lihat storage engine
```

---

## Manajemen Tabel

```sql
-- Membuat Tabel
CREATE TABLE customers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Melihat Struktur Tabel
DESCRIBE nama_table;
DESC nama_table;
SHOW CREATE TABLE nama_table;

-- Mengubah Struktur Tabel
ALTER TABLE barang
  ADD COLUMN nama_column TEXT,
  DROP COLUMN nama_column,
  RENAME COLUMN nama TO nama_baru,
  MODIFY nama VARCHAR(100) AFTER jumlah;

-- Menghapus Isi Tabel
TRUNCATE nama_table;

-- Menghapus Tabel
DROP TABLE nama_table;
```

---

## Manipulasi Data (CRUD)

### INSERT

```sql
-- Insert satu data
INSERT INTO customers(name, email)
VALUES ('Fauzan', 'fauzan@gmail.com');

-- Insert banyak data
INSERT INTO customers(name, email)
VALUES
  ('Fauzan', 'fauzan@gmail.com'),
  ('Budi', 'budi@gmail.com'),
  ('Ani', 'ani@gmail.com');
```

### UPDATE

```sql
UPDATE products
SET category = 'Makanan'
WHERE id = 'P001';

UPDATE products
SET id_category = 'C003'
WHERE id IN ('P009', 'P010', 'P011', 'P012');
```

### DELETE

```sql
DELETE FROM products
WHERE id = 'P003';
```

---

## SELECT Statement

### Alias

```sql
-- Alias Kolom
SELECT
  id AS 'Kode',
  name AS 'Nama',
  price AS 'Harga'
FROM products;

-- Alias Tabel
SELECT p.id, p.name
FROM products AS p;
```

### Operator Filter

```sql
-- LIKE (pencarian pola)
SELECT * FROM products WHERE name LIKE '%bakso%';
SELECT * FROM products WHERE name LIKE 'nasi%';    -- Dimulai 'nasi'
SELECT * FROM products WHERE name LIKE '%goreng';  -- Diakhiri 'goreng'

-- NULL
SELECT * FROM products WHERE description IS NULL;
SELECT * FROM products WHERE description IS NOT NULL;

-- BETWEEN
SELECT * FROM products WHERE price BETWEEN 0 AND 5000;
SELECT * FROM products WHERE price NOT BETWEEN 0 AND 5000;

-- IN
SELECT * FROM products WHERE category IN ('Makanan', 'Minuman');
SELECT * FROM products WHERE category NOT IN ('Makanan', 'Minuman');
```

### Sorting & Limit

```sql
-- ORDER BY
SELECT * FROM products ORDER BY price ASC, id DESC;

-- LIMIT
SELECT * FROM products LIMIT 5;
SELECT * FROM products LIMIT 5 OFFSET 5;  -- Skip 5, ambil 5

-- DISTINCT (nilai unik)
SELECT DISTINCT category FROM products;
```

---

## Aggregate Function

```sql
SELECT
  COUNT(id)    AS 'Total',
  AVG(price)   AS 'Rata-rata Harga',
  SUM(price)   AS 'Total Harga',
  MAX(price)   AS 'Harga Tertinggi',
  MIN(price)   AS 'Harga Terendah'
FROM products;
```

### GROUP BY & HAVING

```sql
-- GROUP BY
SELECT category, COUNT(id) AS 'Total'
FROM products
GROUP BY category;

-- HAVING (filter setelah GROUP BY)
SELECT category, COUNT(id) AS 'Total'
FROM products
GROUP BY category
HAVING Total > 3;
```

> **WHERE** = filter **sebelum** GROUP BY
> **HAVING** = filter **setelah** GROUP BY (untuk hasil agregasi)

---

## SQL Execution Order

Urutan eksekusi query SQL:

```text
1. FROM
2. JOIN
3. WHERE
4. GROUP BY
5. HAVING
6. SELECT
7. ORDER BY
8. LIMIT
```

---

## CASE Expression

```sql
SELECT
  name,
  CASE
    WHEN quantity > 100 THEN 'Banyak'
    WHEN quantity > 50  THEN 'Sedang'
    ELSE 'Sedikit'
  END AS status_stok
FROM products;
```

---

## JOIN

| Jenis JOIN | Penjelasan | Gambar Konsep |
|------------|------------|---------------|
| **INNER JOIN** | Hanya data yang ada di kedua tabel | A ∩ B |
| **LEFT JOIN** | Semua data kiri + data kanan yang cocok | A + (A ∩ B) |
| **RIGHT JOIN** | Semua data kanan + data kiri yang cocok | B + (A ∩ B) |
| **CROSS JOIN** | Semua kombinasi baris (kartesian) | A x B |

```sql
-- INNER JOIN
SELECT p.id, p.name, w.description
FROM wishlist w
JOIN products p ON p.id = w.id_product;

-- LEFT JOIN
SELECT * FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;

-- RIGHT JOIN
SELECT * FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;

-- CROSS JOIN
SELECT * FROM customers CROSS JOIN products;
```

---

## Subquery

```sql
-- Subquery di WHERE
SELECT *
FROM products
WHERE price > (
    SELECT AVG(price)
    FROM products
);

-- Subquery di FROM
SELECT avg_table.avg_price
FROM (SELECT AVG(price) AS avg_price FROM products) AS avg_table;
```

---

## VIEW

```sql
-- Membuat View
CREATE VIEW product_view AS
SELECT id, name, price FROM products;

-- Menggunakan View
SELECT * FROM product_view;

-- Menghapus View
DROP VIEW product_view;
```

---

## Transaction

```sql
-- Commit (simpan perubahan)
START TRANSACTION;
UPDATE products SET price = 5000 WHERE id = 'P001';
COMMIT;

-- Rollback (batalkan perubahan)
START TRANSACTION;
UPDATE products SET price = 5000 WHERE id = 'P001';
ROLLBACK;

-- Savepoint
START TRANSACTION;
INSERT INTO products VALUES (...);
SAVEPOINT titik1;
UPDATE products SET price = 10000;
ROLLBACK TO titik1;  -- Kembali ke titik1
COMMIT;
```

---

## Constraints

```sql
-- PRIMARY KEY
ALTER TABLE customers ADD PRIMARY KEY(id);

-- FOREIGN KEY
ALTER TABLE wishlist
ADD CONSTRAINT fk_wishlist_product
FOREIGN KEY(id_product) REFERENCES products(id);

-- UNIQUE
ALTER TABLE customers
ADD CONSTRAINT email_unique UNIQUE(email);

-- CHECK
ALTER TABLE products
ADD CONSTRAINT price_check CHECK(price >= 1000);

-- NOT NULL
ALTER TABLE customers
MODIFY name VARCHAR(100) NOT NULL;
```

---

## Foreign Key Actions

| Action | ON DELETE | ON UPDATE | Penjelasan |
|--------|-----------|-----------|------------|
| **CASCADE** | Hapus child otomatis | Update child otomatis | Ikut parent |
| **RESTRICT** | Tolak hapus parent | Tolak update parent | Proteksi |
| **SET NULL** | Set child ke NULL | Set child ke NULL | Lepas relasi |
| **NO ACTION** | Sama dengan RESTRICT | Sama dengan RESTRICT | Default |

```sql
-- Contoh penggunaan
ALTER TABLE orders
ADD CONSTRAINT fk_orders_customer
FOREIGN KEY(customer_id) REFERENCES customers(id)
ON DELETE CASCADE
ON UPDATE CASCADE;
```

---

## Index

```sql
-- Membuat Index
ALTER TABLE sellers ADD INDEX name_index(name);

-- Membuat Fulltext Index
ALTER TABLE products ADD FULLTEXT(name, description);

-- Menghapus Index
ALTER TABLE sellers DROP INDEX name_index;
```

**Index Trade-off:**
- Mempercepat SELECT
- Memperlambat INSERT, UPDATE, DELETE
- Menambah penggunaan storage

### Full Text Search

```sql
-- Natural Language Mode
SELECT *
FROM products
WHERE MATCH(name, description)
AGAINST('ayam' IN NATURAL LANGUAGE MODE);

-- Boolean Mode
SELECT *
FROM products
WHERE MATCH(name, description)
AGAINST('+ayam -bakso' IN BOOLEAN MODE);
```

---

## Tipe Data MySQL

### Numerik

| Tipe | Rentang | Keterangan |
|------|---------|------------|
| TINYINT | -128 s/d 127 | 1 byte |
| SMALLINT | -32.768 s/d 32.767 | 2 byte |
| INT | -2,1M s/d 2,1M | 4 byte |
| BIGINT | -9,2T s/d 9,2T | 8 byte |
| FLOAT | Desimal presisi rendah | 4 byte |
| DOUBLE | Desimal presisi tinggi | 8 byte |
| DECIMAL(p,s) | Desimal tepat | Keuangan |

### String

| Tipe | Keterangan |
|------|------------|
| CHAR(n) | Panjang tetap n karakter |
| VARCHAR(n) | Panjang fleksibel maks n |
| TEXT | Teks panjang |
| ENUM | Pilihan nilai tertentu |

### Tanggal & Waktu

| Tipe | Format |
|------|--------|
| DATE | YYYY-MM-DD |
| TIME | HH:MM:SS |
| DATETIME | YYYY-MM-DD HH:MM:SS |
| TIMESTAMP | YYYY-MM-DD HH:MM:SS (auto update) |
| YEAR | YYYY |

---

## Perbandingan Penting

### DELETE vs TRUNCATE vs DROP

| | DELETE | TRUNCATE | DROP |
|--|--------|----------|------|
| Fungsi | Hapus data (baris) | Hapus semua data | Hapus tabel |
| WHERE | Bisa | Tidak bisa | Tidak ada |
| Kategori | DML | DDL | DDL |
| Rollback | Bisa | Tidak bisa | Tidak bisa |
| Auto_increment | Tidak reset | Reset | Reset |

### CHAR vs VARCHAR

| CHAR | VARCHAR |
|------|---------|
| Panjang tetap | Panjang fleksibel |
| Lebih cepat | Lebih hemat memori |
| Cocok untuk kode tetap (kode pos, kode produk) | Cocok untuk nama, email |

### WHERE vs HAVING

| WHERE | HAVING |
|-------|--------|
| Filter **sebelum** GROUP BY | Filter **setelah** GROUP BY |
| Untuk filter baris | Untuk filter hasil agregasi |
| Tidak bisa pakai aggregate function | Bisa pakai COUNT, SUM, dll. |

### INNER JOIN vs LEFT JOIN vs RIGHT JOIN

| INNER | LEFT | RIGHT |
|-------|------|-------|
| Hanya data yang ada di keduanya | Semua data kiri | Semua data kanan |
| Tidak ada NULL | Bisa NULL di kolom kanan | Bisa NULL di kolom kiri |

---

## Fungsi String & Tanggal

```sql
-- String Functions
SELECT LOWER(name);             -- lowercase
SELECT UPPER(name);             -- UPPERCASE
SELECT LENGTH(name);            -- panjang string
SELECT CONCAT(first, ' ', last); -- gabung string
SELECT TRIM(name);              -- hapus spasi

-- Date Functions
SELECT NOW();                   -- datetime sekarang
SELECT CURDATE();               -- tanggal sekarang
SELECT CURTIME();               -- waktu sekarang
SELECT YEAR(created_at);
SELECT MONTH(created_at);
SELECT DAY(created_at);
```

---

## User Management & Backup

```sql
-- Membuat User
CREATE USER 'fauzan'@'localhost';
CREATE USER 'user'@'%';  -- akses dari mana saja

-- Memberikan Hak Akses
GRANT ALL PRIVILEGES ON nama_database.* TO 'fauzan'@'localhost';
FLUSH PRIVILEGES;

-- Mencabut Hak Akses
REVOKE ALL PRIVILEGES ON nama_database.* FROM 'fauzan'@'localhost';
```

```bash
# Backup
mysqldump nama_db --user root --password --result-file=/path/backup.sql

# Restore
mysql -u root -p nama_db < /path/backup.sql
```

---

## Storage Engine

| Engine | Keterangan |
|--------|------------|
| **InnoDB** | Default. Mendukung transaction & foreign key |
| **MyISAM** | Tidak mendukung transaction. Lebih cepat untuk read |

---

## Composite Primary Key

```sql
CREATE TABLE detail_faktur (
    no_faktur    VARCHAR(10),
    kode_barang  VARCHAR(10),
    jumlah       INT,

    PRIMARY KEY(no_faktur, kode_barang),
    FOREIGN KEY(no_faktur)   REFERENCES faktur(no_faktur),
    FOREIGN KEY(kode_barang) REFERENCES barang(kode_barang)
);
```

---

## Ringkasan Cepat Database

```text
DDL = CREATE, ALTER, DROP, TRUNCATE
DML = SELECT, INSERT, UPDATE, DELETE
DCL = GRANT, REVOKE
TCL = COMMIT, ROLLBACK, SAVEPOINT

NORMALISASI:
  1NF → Nilai atomik, tidak ada repeating group
  2NF → Hilangkan Partial Dependency
  3NF → Hilangkan Transitive Dependency

KEY TYPES:
  Super Key     → Semua atribut yang bisa mengidentifikasi unik
  Candidate Key → Super Key minimal
  Primary Key   → Candidate Key yang dipilih
  Foreign Key   → Merujuk ke PK tabel lain

JOIN:
  INNER JOIN → irisan (A ∩ B)
  LEFT JOIN  → semua kiri
  RIGHT JOIN → semua kanan
  CROSS JOIN → semua kombinasi

TRANSACTION:
  START TRANSACTION → COMMIT (simpan)
  START TRANSACTION → ROLLBACK (batalkan)
  SAVEPOINT titik1 → ROLLBACK TO titik1

SQL ORDER EKSEKUSI:
  FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

DELETE vs TRUNCATE vs DROP:
  DELETE   → hapus baris, bisa WHERE, DML
  TRUNCATE → hapus semua, tidak bisa WHERE, DDL
  DROP     → hapus tabel + struktur, DDL

WHERE vs HAVING:
  WHERE  → sebelum GROUP BY (filter baris)
  HAVING → setelah GROUP BY (filter agregasi)
```
