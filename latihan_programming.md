# 📝 Soal Latihan Aktif — Programming
> **Format:** Koding PHP + Tebak Output Looping
> Ada 2 bagian: OOP/DSA (koding) dan Looping (tebak output)

---

# BAGIAN A — TEBAK OUTPUT (Looping & Kondisional)

> Tulis output yang dihasilkan tanpa menjalankan kode!

---

## 🔴 Soal L1 — For Loop Dasar

```php
<?php
for ($i = 1; $i <= 5; $i++) {
    echo $i . " ";
}
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
1 2 3 4 5 
```

**Penjelasan:** Loop dari i=1 sampai i<=5, setiap iterasi cetak nilai i diikuti spasi.

</details>

---

## 🔴 Soal L2 — For Loop Mundur + Kondisi

```php
<?php
for ($i = 10; $i >= 1; $i -= 2) {
    echo $i . "\n";
}
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
10
8
6
4
2
```

**Penjelasan:** Mulai dari 10, setiap iterasi dikurangi 2. Berhenti saat i < 1.
Urutan: 10 → 8 → 6 → 4 → 2 → (0 tidak masuk karena 0 < 1)

</details>

---

## 🔴 Soal L3 — While Loop + Akumulasi

```php
<?php
$total = 0;
$i = 1;

while ($i <= 5) {
    $total += $i;
    $i++;
}

echo "Total: " . $total;
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
Total: 15
```

**Penjelasan:** Akumulasi: 1+2+3+4+5 = 15
| i | total |
|---|-------|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |

</details>

---

## 🔴 Soal L4 — Nested Loop (Loop Bersarang)

```php
<?php
for ($i = 1; $i <= 3; $i++) {
    for ($j = 1; $j <= 3; $j++) {
        echo $i * $j . " ";
    }
    echo "\n";
}
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
1 2 3 
2 4 6 
3 6 9 
```

**Penjelasan:** Ini adalah tabel perkalian 3×3.
- Baris 1 (i=1): 1×1=1, 1×2=2, 1×3=3
- Baris 2 (i=2): 2×1=2, 2×2=4, 2×3=6
- Baris 3 (i=3): 3×1=3, 3×2=6, 3×3=9

</details>

---

## 🔴 Soal L5 — Foreach + Array

```php
<?php
$nilai = [85, 72, 90, 68, 95];
$jumlah = 0;

foreach ($nilai as $n) {
    if ($n >= 80) {
        echo $n . " lulus\n";
    } else {
        echo $n . " tidak lulus\n";
    }
    $jumlah += $n;
}

echo "Rata-rata: " . ($jumlah / count($nilai));
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
85 lulus
72 tidak lulus
90 lulus
68 tidak lulus
95 lulus
Rata-rata: 82
```

**Penjelasan:**
- 85 >= 80 → lulus
- 72 < 80 → tidak lulus
- 90 >= 80 → lulus
- 68 < 80 → tidak lulus
- 95 >= 80 → lulus
- Jumlah: 85+72+90+68+95 = 410
- Rata-rata: 410/5 = 82

</details>

---

## 🔴 Soal L6 — Loop + Break & Continue

```php
<?php
for ($i = 1; $i <= 10; $i++) {
    if ($i % 2 == 0) {
        continue;   // lewati bilangan genap
    }
    if ($i > 7) {
        break;      // berhenti jika lebih dari 7
    }
    echo $i . " ";
}
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
1 3 5 7 
```

**Penjelasan:**
- i=1: ganjil, tidak > 7 → cetak 1
- i=2: genap → `continue` (lewati)
- i=3: ganjil, tidak > 7 → cetak 3
- i=4: genap → `continue`
- i=5: ganjil, tidak > 7 → cetak 5
- i=6: genap → `continue`
- i=7: ganjil, tidak > 7 → cetak 7
- i=8: genap → `continue`
- i=9: ganjil, 9 > 7 → `break` (berhenti!)

</details>

---

## 🔴 Soal L7 — Do-While + Input Simulasi

```php
<?php
$angka = 1;

do {
    echo "Angka: " . $angka . "\n";
    $angka *= 2;
} while ($angka <= 16);

echo "Selesai!";
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
Angka: 1
Angka: 2
Angka: 4
Angka: 8
Angka: 16
Selesai!
```

**Penjelasan:**
- do-while selalu dieksekusi **minimal 1 kali** meski kondisi salah
- Urutan: 1 → 2 → 4 → 8 → 16 → (32 > 16, berhenti)

</details>

---

## 🔴 Soal L8 — Loop + Pola Bintang

```php
<?php
for ($i = 1; $i <= 4; $i++) {
    for ($j = 1; $j <= $i; $j++) {
        echo "*";
    }
    echo "\n";
}
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
*
**
***
****
```

**Penjelasan:**
- i=1: cetak 1 bintang
- i=2: cetak 2 bintang
- i=3: cetak 3 bintang
- i=4: cetak 4 bintang

**Varian soal yang mungkin keluar — pola terbalik:**
```php
for ($i = 4; $i >= 1; $i--) {
    for ($j = 1; $j <= $i; $j++) {
        echo "*";
    }
    echo "\n";
}
// Output:
// ****
// ***
// **
// *
```

</details>

---

## 🔴 Soal L9 — Rekursi (Tebak Output)

```php
<?php
function hitung($n) {
    if ($n <= 0) {
        return 0;
    }
    return $n + hitung($n - 1);
}

echo hitung(5);
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
15
```

**Penjelasan:** Fungsi rekursif menghitung penjumlahan 1 sampai n:
```text
hitung(5) = 5 + hitung(4)
          = 5 + 4 + hitung(3)
          = 5 + 4 + 3 + hitung(2)
          = 5 + 4 + 3 + 2 + hitung(1)
          = 5 + 4 + 3 + 2 + 1 + hitung(0)
          = 5 + 4 + 3 + 2 + 1 + 0
          = 15
```

</details>

---

## 🔴 Soal L10 — Tebak Output: Loop + String

```php
<?php
$kata = ["kucing", "anjing", "burung", "ikan"];

foreach ($kata as $index => $hewan) {
    if ($index % 2 == 0) {
        echo strtoupper($hewan) . "\n";
    } else {
        echo $hewan . "\n";
    }
}
```

**Output adalah?**

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```
KUCING
anjing
BURUNG
ikan
```

**Penjelasan:**
- index 0 (kucing): 0%2=0, genap → UPPERCASE → `KUCING`
- index 1 (anjing): 1%2=1, ganjil → normal → `anjing`
- index 2 (burung): 2%2=0, genap → UPPERCASE → `BURUNG`
- index 3 (ikan): 3%2=1, ganjil → normal → `ikan`

</details>

---

# BAGIAN B — OOP & DSA (Koding)

---

## 🔵 Soal 1 — OOP: Buat Class Sederhana

**Soal:**
Buat class `Mahasiswa` dengan:
- Attribute `private`: `nim`, `nama`, `ipk`
- Constructor yang menerima 3 parameter
- Method getter untuk setiap attribute
- Method `getPredikat()`:
  - IPK ≥ 3.5 → "Cumlaude"
  - IPK ≥ 3.0 → "Sangat Memuaskan"
  - IPK < 3.0 → "Memuaskan"

Buat 1 object dan tampilkan nama + predikat.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```php
<?php

class Mahasiswa
{
    private string $nim;
    private string $nama;
    private float $ipk;

    public function __construct(string $nim, string $nama, float $ipk)
    {
        $this->nim  = $nim;
        $this->nama = $nama;
        $this->ipk  = $ipk;
    }

    public function getNim(): string  { return $this->nim; }
    public function getNama(): string { return $this->nama; }
    public function getIpk(): float   { return $this->ipk; }

    public function getPredikat(): string
    {
        if ($this->ipk >= 3.5)      return 'Cumlaude';
        elseif ($this->ipk >= 3.0)  return 'Sangat Memuaskan';
        else                         return 'Memuaskan';
    }
}

$mhs = new Mahasiswa('2301001', 'Fauzan', 3.75);
echo $mhs->getNama() . " - " . $mhs->getPredikat();
// Output: Fauzan - Cumlaude
```

</details>

---

## 🔵 Soal 2 — Inheritance & Polymorphism

**Soal:**
Buat hierarki: `Kendaraan` → `Mobil`, `Motor`
- Override method `bergerak()` di setiap child
- Buat array berisi objek campuran, panggil `bergerak()` dengan loop

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```php
<?php

class Kendaraan
{
    protected string $merk;

    public function __construct(string $merk)
    {
        $this->merk = $merk;
    }

    public function bergerak(): void
    {
        echo "{$this->merk} bergerak\n";
    }
}

class Mobil extends Kendaraan
{
    public function bergerak(): void
    {
        echo "Mobil {$this->merk} melaju di jalan raya\n";
    }
}

class Motor extends Kendaraan
{
    public function bergerak(): void
    {
        echo "Motor {$this->merk} melaju di gang kecil\n";
    }
}

$kendaraan = [
    new Mobil('Toyota'),
    new Motor('Honda'),
    new Mobil('BMW'),
];

foreach ($kendaraan as $k) {
    $k->bergerak();
}
// Mobil Toyota melaju di jalan raya
// Motor Honda melaju di gang kecil
// Mobil BMW melaju di jalan raya
```

</details>

---

## 🔵 Soal 3 — Encapsulation & Validasi

**Soal:**
Buat class `RekeningBank`:
- `private`: `noRek`, `nama`, `saldo`
- `setor(int $jumlah)` → tambah saldo, validasi > 0
- `tarik(int $jumlah)` → kurangi saldo, validasi tidak boleh minus
- `getSaldo()` → return saldo

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```php
<?php

class RekeningBank
{
    private string $noRek;
    private string $nama;
    private int $saldo;

    public function __construct(string $noRek, string $nama, int $saldoAwal = 0)
    {
        $this->noRek = $noRek;
        $this->nama  = $nama;
        $this->saldo = $saldoAwal;
    }

    public function setor(int $jumlah): void
    {
        if ($jumlah <= 0) {
            echo "Jumlah setor harus lebih dari 0\n";
            return;
        }
        $this->saldo += $jumlah;
        echo "Setor Rp {$jumlah} berhasil. Saldo: Rp {$this->saldo}\n";
    }

    public function tarik(int $jumlah): void
    {
        if ($jumlah <= 0) {
            echo "Jumlah tarik harus lebih dari 0\n";
            return;
        }
        if ($jumlah > $this->saldo) {
            echo "Saldo tidak mencukupi\n";
            return;
        }
        $this->saldo -= $jumlah;
        echo "Tarik Rp {$jumlah} berhasil. Saldo: Rp {$this->saldo}\n";
    }

    public function getSaldo(): int { return $this->saldo; }
}

$rek = new RekeningBank('001', 'Fauzan', 500000);
$rek->setor(200000);   // Setor Rp 200000 berhasil. Saldo: Rp 700000
$rek->tarik(100000);   // Tarik Rp 100000 berhasil. Saldo: Rp 600000
$rek->tarik(1000000);  // Saldo tidak mencukupi
```

</details>

---

## 🔵 Soal 4 — Stack (LIFO) & Queue (FIFO)

**Soal:**
a) Simulasikan **Undo** (Stack — LIFO): push 3 aksi, lalu undo 2 kali

b) Simulasikan **antrian kasir** (Queue — FIFO): tambah 3 orang, layani 2

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```php
<?php

// a) STACK - LIFO (Undo)
class UndoStack {
    private array $stack = [];

    public function push(string $aksi): void {
        $this->stack[] = $aksi;
        echo "Aksi: {$aksi}\n";
    }

    public function undo(): void {
        if (empty($this->stack)) { echo "Tidak ada aksi\n"; return; }
        $aksi = array_pop($this->stack);  // Ambil dari ATAS
        echo "Undo: {$aksi}\n";
    }
}

$stack = new UndoStack();
$stack->push('Ketik A');
$stack->push('Ketik B');
$stack->push('Ketik C');
$stack->undo();   // Undo: Ketik C
$stack->undo();   // Undo: Ketik B

echo "---\n";

// b) QUEUE - FIFO (Antrian)
class AntrianKasir {
    private array $queue = [];

    public function enqueue(string $nama): void {
        $this->queue[] = $nama;
        echo "{$nama} masuk antrian\n";
    }

    public function dequeue(): void {
        if (empty($this->queue)) { echo "Antrian kosong\n"; return; }
        $nama = array_shift($this->queue);  // Ambil dari DEPAN
        echo "{$nama} dilayani\n";
    }
}

$antrian = new AntrianKasir();
$antrian->enqueue('Budi');
$antrian->enqueue('Ani');
$antrian->enqueue('Cici');
$antrian->dequeue();  // Budi dilayani
$antrian->dequeue();  // Ani dilayani
```

**Kunci:**
- Stack → `array_pop()` (ambil dari ATAS/belakang)
- Queue → `array_shift()` (ambil dari DEPAN)

</details>

---

## 🔵 Soal 5 — Binary Search

**Soal:**
Implementasikan Binary Search untuk mencari nilai 45 dalam array:
`[5, 12, 23, 38, 45, 67, 89]`

Tampilkan langkah-langkah pencariannya.

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

```php
<?php

function binarySearch(array $data, int $target): int
{
    $kiri  = 0;
    $kanan = count($data) - 1;
    $step  = 1;

    while ($kiri <= $kanan) {
        $tengah = intdiv($kiri + $kanan, 2);
        echo "Step {$step}: index={$tengah}, nilai={$data[$tengah]}\n";
        $step++;

        if ($data[$tengah] === $target)      return $tengah;
        elseif ($data[$tengah] < $target)    $kiri = $tengah + 1;
        else                                  $kanan = $tengah - 1;
    }
    return -1;
}

$data = [5, 12, 23, 38, 45, 67, 89];
$idx  = binarySearch($data, 45);
echo "Ditemukan di index: {$idx}";

// Output:
// Step 1: index=3, nilai=38   (38 < 45, cari ke kanan)
// Step 2: index=5, nilai=67   (67 > 45, cari ke kiri)
// Step 3: index=4, nilai=45   (ketemu!)
// Ditemukan di index: 4
```

**Syarat Binary Search:** Array **harus terurut** | Kompleksitas: O(log n)

</details>

---

## 📊 Ringkasan Looping PHP

| Loop | Kapan digunakan | Perbedaan |
|------|-----------------|-----------|
| `for` | Tahu jumlah iterasi | Paling umum untuk angka |
| `while` | Iterasi sampai kondisi salah | Cek kondisi DULU |
| `do-while` | Pasti dieksekusi minimal 1x | Cek kondisi SETELAH |
| `foreach` | Loop array/collection | Otomatis iterasi semua elemen |

**Kontrol flow dalam loop:**
- `break` → keluar dari loop sepenuhnya
- `continue` → lewati iterasi saat ini, lanjut ke berikutnya

**Fungsi string yang sering muncul di soal:**
```php
strtoupper($str)   // UPPERCASE
strtolower($str)   // lowercase
strlen($str)       // panjang string
count($array)      // jumlah elemen array
array_pop($arr)    // ambil & hapus dari belakang (Stack)
array_shift($arr)  // ambil & hapus dari depan (Queue)
```

## 📊 Ringkasan Kompleksitas Algoritma

| Struktur | Akses | Search | Insert | Delete |
|----------|-------|--------|--------|--------|
| Array | O(1) | O(n) | O(1) akhir / O(n) tengah | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Stack | O(n) | O(n) | O(1) push | O(1) pop |
| Queue | O(n) | O(n) | O(1) enqueue | O(1) dequeue |
| BST (avg) | O(log n) | O(log n) | O(log n) | O(log n) |
| Hash Table | O(1) | O(1) | O(1) | O(1) |

| Algoritma | Kompleksitas | Syarat |
|-----------|-------------|--------|
| Linear Search | O(n) | Tidak perlu urut |
| Binary Search | O(log n) | **Harus terurut!** |
| Bubble Sort | O(n²) | - |
| Merge Sort | O(n log n) | - |
| Quick Sort | O(n log n) avg | - |

```text
4 PILAR OOP:
  Abstraction   → Ambil yang penting
  Encapsulation → Lindungi data (private + getter/setter)
  Inheritance   → Turunan mewarisi parent (extends)
  Polymorphism  → Method sama, perilaku berbeda (override)

Stack  = LIFO → Push/Pop → array_pop()   → Undo, Back
Queue  = FIFO → Enqueue/Dequeue → array_shift() → Antrian
```

---
---

# BAGIAN C — SOAL TEORI & UJIAN LISAN

> Latih kemampuan verbal — jawab keras-keras sebelum buka jawaban!

---

## 💬 T1 — Apa itu OOP dan mengapa digunakan?

**Pertanyaan:** Jelaskan apa itu OOP, mengapa digunakan, dan apa kelebihannya dibanding pemrograman prosedural!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**OOP (Object-Oriented Programming)** adalah paradigma pemrograman yang mengorganisir kode berdasarkan **objek** — yaitu entitas yang memiliki data (attribute) dan perilaku (method).

**Perbandingan dengan Prosedural:**

| Aspek | Prosedural | OOP |
|-------|-----------|-----|
| Organisasi | Berdasarkan fungsi/prosedur | Berdasarkan objek |
| Data | Terpisah dari fungsi | Terikat dalam objek |
| Reusability | Terbatas | Tinggi (inheritance) |
| Maintainability | Sulit di proyek besar | Lebih mudah |

**Kelebihan OOP:**
- **Reusability** — class bisa dipakai ulang
- **Maintainability** — kode terorganisir, mudah diubah
- **Scalability** — mudah dikembangkan
- **Encapsulation** — data terlindungi

**Jawaban singkat:**
> "OOP adalah paradigma pemrograman berbasis objek yang memiliki atribut dan method. Kelebihannya dibanding prosedural adalah kode lebih terorganisir, mudah di-reuse lewat inheritance, dan data lebih aman lewat encapsulation."

</details>

---

## 💬 T2 — Apa itu Class dan Object? Apa bedanya?

**Pertanyaan:** Jelaskan perbedaan Class dan Object, beserta analogi dunia nyata!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | Class | Object |
|--|-------|--------|
| Definisi | Cetakan / Blueprint / Template | Hasil instansiasi dari class |
| Analogi | Denah rumah | Rumah yang sudah dibangun |
| Analogi 2 | Resep kue | Kue yang sudah jadi |
| Di kode | `class Hero { ... }` | `$hero = new Hero()` |

**Hubungan:** Satu class bisa menghasilkan banyak object.

```php
class Hero { ... }        // Class = cetakan

$hero1 = new Hero("Arthas");  // Object 1
$hero2 = new Hero("Jaina");   // Object 2
$hero3 = new Hero("Thrall");  // Object 3
// Semua dari class yang sama, tapi data berbeda
```

**Jawaban singkat:**
> "Class adalah cetakan atau template untuk membuat object. Object adalah hasil nyata dari class tersebut. Analoginya, class seperti denah rumah, object adalah rumah yang dibangun berdasarkan denah itu — bisa banyak rumah dari satu denah."

</details>

---

## 💬 T3 — Jelaskan 4 Pilar OOP!

**Pertanyaan:** Sebutkan dan jelaskan 4 pilar OOP beserta contoh singkatnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Pilar | Inti | Contoh |
|-------|------|--------|
| **Abstraction** | Sembunyikan kompleksitas, tampilkan yang penting saja | Class `Mahasiswa` hanya punya atribut yang relevan: nim, nama, ipk — bukan tinggi badan, golongan darah |
| **Encapsulation** | Lindungi data dari akses/modifikasi sembarangan | Atribut `private $hp`, diakses hanya via `getHp()` dan `setHp()` dengan validasi |
| **Inheritance** | Turunan mewarisi atribut & method dari parent | `Warrior extends Character` → Warrior otomatis punya method `move()` dari Character |
| **Polymorphism** | Method yang sama berperilaku berbeda di class yang berbeda | `attack()` di Warrior = "Sword Slash", di Mage = "Fireball", di Archer = "Arrow Shot" |

**Jawaban singkat:**
> "4 pilar OOP: Abstraction — ambil yang penting dan sembunyikan yang tidak perlu. Encapsulation — lindungi data dengan access modifier. Inheritance — pewarisan sifat dari parent ke child. Polymorphism — method sama bisa berperilaku berbeda tergantung objectnya."

</details>

---

## 💬 T4 — Apa itu Access Modifier?

**Pertanyaan:** Jelaskan 3 jenis access modifier dan perbedaan aksesnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Modifier | Dalam Class Sendiri | Child Class | Luar Class |
|----------|--------------------|-----------  |------------|
| **public** | ✅ Bisa | ✅ Bisa | ✅ Bisa |
| **protected** | ✅ Bisa | ✅ Bisa | ❌ Tidak bisa |
| **private** | ✅ Bisa | ❌ Tidak bisa | ❌ Tidak bisa |

**Kapan menggunakan:**
- `public` → Method/property yang memang boleh diakses dari mana saja (getter, method publik)
- `protected` → Property yang perlu diwarisi child class tapi tidak boleh diakses dari luar
- `private` → Property sensitif yang hanya boleh diubah dari dalam class sendiri (dengan validasi)

**Pola umum (Encapsulation):**
```php
class Hero {
    private int $hp;      // Data disembunyikan
    
    public function getHp(): int { return $this->hp; }     // Getter
    public function setHp(int $hp): void {                  // Setter dengan validasi
        $this->hp = max(0, $hp);
    }
}
```

</details>

---

## 💬 T5 — Apa perbedaan Inheritance dan Interface?

**Pertanyaan:** Kapan menggunakan `extends` (inheritance) dan kapan menggunakan `implements` (interface)?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | Inheritance (`extends`) | Interface (`implements`) |
|--|------------------------|------------------------|
| Fungsi | Mewarisi implementasi dari parent | Kontrak — mendefinisikan method yang WAJIB ada |
| Isi | Bisa ada implementasi method | Hanya deklarasi method (tanpa isi) |
| Multiple | Hanya bisa extends 1 class | Bisa implements banyak interface |
| Relasi | IS-A (Warrior IS-A Character) | CAN-DO (Warrior CAN Attack) |

```php
// Inheritance: Warrior mewarisi sifat Character
class Warrior extends Character { ... }

// Interface: Kontrak bahwa class HARUS punya method ini
interface Attackable {
    public function attack(): void;
}

class Warrior extends Character implements Attackable {
    public function attack(): void { echo "Sword Slash"; }
}
```

**Jawaban singkat:**
> "Inheritance dipakai saat ada relasi IS-A — Warrior adalah Character, sehingga mewarisi semua atribut dan method-nya. Interface dipakai sebagai kontrak — mendefinisikan method apa yang wajib dimiliki tanpa menentukan implementasinya."

</details>

---

## 💬 T6 — Apa itu Data Structure? Sebutkan jenisnya!

**Pertanyaan:** Jelaskan apa itu Data Structure dan sebutkan minimal 6 jenis struktur data!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Data Structure** adalah cara mengorganisir dan menyimpan data agar bisa diakses dan dimodifikasi secara efisien.

```text
Data Structure
├── Linear (elemen tersusun berurutan)
│   ├── Array
│   ├── Linked List
│   ├── Stack
│   └── Queue
└── Non-Linear (tidak berurutan)
    ├── Tree
    ├── Binary Search Tree (BST)
    ├── Graph
    └── Hash Table
```

| Struktur | Analogi | Ciri Khas |
|---------|---------|-----------|
| Array | Loker berurutan | Akses langsung via index O(1) |
| Linked List | Rantai | Insert/delete cepat O(1) |
| Stack | Tumpukan piring | LIFO — terakhir masuk, pertama keluar |
| Queue | Antrian bank | FIFO — pertama masuk, pertama keluar |
| Tree | Pohon hierarki | Root, Parent, Child, Leaf |
| Hash Table | Kamus | Key-Value, akses O(1) |

</details>

---

## 💬 T7 — Jelaskan Stack dan Queue! Apa bedanya?

**Pertanyaan:** Jelaskan perbedaan Stack dan Queue beserta contoh penggunaannya di dunia nyata!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | Stack | Queue |
|--|-------|-------|
| Prinsip | **LIFO** — Last In First Out | **FIFO** — First In First Out |
| Analogi | Tumpukan piring — ambil dari atas | Antrian kasir — dilayani dari depan |
| Operasi masuk | `push()` | `enqueue()` |
| Operasi keluar | `pop()` (dari atas) | `dequeue()` (dari depan) |
| PHP | `array_pop()` | `array_shift()` |

**Contoh penggunaan Stack:**
- Fitur **Undo** (Ctrl+Z) di editor
- **Browser Back** button
- **Call Stack** saat program memanggil fungsi

**Contoh penggunaan Queue:**
- **Antrian kasir** atau antrian bank
- **Print Queue** (antrian printer)
- **Ticketing system**
- **Message Queue** di sistem terdistribusi

**Visualisasi:**
```text
Stack (LIFO):        Queue (FIFO):
  [C] ← TOP           MASUK →  [A][B][C]  → KELUAR
  [B]                  Enqueue           Dequeue
  [A]
Pop → C keluar        Dequeue → A keluar
```

</details>

---

## 💬 T8 — Apa itu Binary Search Tree? Jelaskan aturannya!

**Pertanyaan:** Jelaskan apa itu BST, aturan penempatan node, dan kompleksitasnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Binary Search Tree (BST)** adalah struktur data tree dengan aturan:
- Node **kiri** selalu lebih **kecil** dari root/parent
- Node **kanan** selalu lebih **besar** dari root/parent

```text
        50
       /  \
     30    70
    / \   / \
   20 40 60  80
```

**Aturan:**
- 30 < 50 → kiri ✅
- 70 > 50 → kanan ✅
- 20 < 30 → kiri dari 30 ✅
- 60 < 70 → kiri dari 70 ✅

**Keuntungan:** Pencarian lebih efisien daripada Array biasa

| Operasi | Rata-rata | Worst Case |
|---------|-----------|------------|
| Search | O(log n) | O(n) jika tidak seimbang |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

**Jawaban singkat:**
> "BST adalah tree di mana setiap node memiliki aturan: nilai kiri lebih kecil dari root, nilai kanan lebih besar. Ini membuat pencarian efisien dengan kompleksitas rata-rata O(log n)."

</details>

---

## 💬 T9 — Apa itu Big O Notation?

**Pertanyaan:** Apa yang dimaksud dengan Big O Notation? Urutkan dari terbaik ke terburuk!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Big O Notation** adalah cara untuk mengukur **efisiensi algoritma** — seberapa banyak waktu/memori yang dibutuhkan seiring bertambahnya ukuran input (n).

**Urutan dari terbaik (tercepat) ke terburuk (terlambat):**

```text
O(1)      → Konstan   — selalu sama, tidak terpengaruh n
O(log n)  → Logaritmik — sangat efisien (Binary Search)
O(n)      → Linear    — berbanding lurus dengan n
O(n log n)→ Linear-log — algoritma sort efisien (Merge Sort)
O(n²)     → Kuadratik — cukup lambat (Bubble Sort, nested loop)
O(2ⁿ)     → Eksponensial — sangat lambat (brute force)
```

**Contoh:**

| Kompleksitas | Algoritma/Operasi |
|--------------|-------------------|
| O(1) | Akses array via index, Hash Table search |
| O(log n) | Binary Search, BST operations |
| O(n) | Linear Search, traverse array |
| O(n log n) | Merge Sort, Quick Sort (avg) |
| O(n²) | Bubble Sort, nested loop |

</details>

---

## 💬 T10 — Apa perbedaan Linear Search dan Binary Search?

**Pertanyaan:** Kapan menggunakan Linear Search dan kapan Binary Search?

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| | Linear Search | Binary Search |
|--|--------------|---------------|
| Cara kerja | Cek satu per satu dari awal | Bagi dua, bandingkan tengah, cari ke kiri/kanan |
| Kompleksitas | O(n) | O(log n) |
| Syarat data | **Tidak perlu terurut** | **Harus terurut** |
| Cocok untuk | Data kecil, data tidak terurut | Data besar yang sudah terurut |

**Contoh perbandingan kecepatan:**
```text
Array 1.000.000 elemen, cari angka tertentu:
Linear Search → worst case 1.000.000 pengecekan
Binary Search → worst case ~20 pengecekan (log₂ 1.000.000 ≈ 20)
```

**Jawaban singkat:**
> "Linear Search memeriksa satu per satu sehingga O(n), cocok untuk data tidak terurut. Binary Search membagi data menjadi dua dan mencari ke bagian yang relevan sehingga O(log n), tapi WAJIB data terurut dulu."

</details>

---

## 💬 T11 — Apa itu Sorting Algorithm? Sebutkan dan bandingkan!

**Pertanyaan:** Sebutkan minimal 3 algoritma sorting dan bandingkan kompleksitasnya!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Algoritma | Cara Kerja | Best | Average | Worst |
|-----------|------------|------|---------|-------|
| **Bubble Sort** | Bandingkan & tukar elemen berdekatan berulang | O(n) | O(n²) | O(n²) |
| **Selection Sort** | Cari minimum, taruh di depan | O(n²) | O(n²) | O(n²) |
| **Insertion Sort** | Sisipkan elemen ke posisi yang benar | O(n) | O(n²) | O(n²) |
| **Merge Sort** | Bagi dua, urutkan, gabung kembali (divide & conquer) | O(n log n) | O(n log n) | O(n log n) |
| **Quick Sort** | Pilih pivot, partisi | O(n log n) | O(n log n) | O(n²) |

**Kapan pakai apa:**
- Data kecil → Insertion Sort / Bubble Sort (sederhana)
- Data besar → Merge Sort (stabil, konsisten O(n log n))
- Rata-rata cepat → Quick Sort

**Visualisasi Bubble Sort:**
```text
Input:  [5, 3, 4, 1]
Pass 1: [3, 4, 1, 5]  → 5 sudah di posisi
Pass 2: [3, 1, 4, 5]  → 4 sudah di posisi
Pass 3: [1, 3, 4, 5]  → selesai
```

</details>

---

## 💬 T12 — Apa itu Rekursi? Kapan digunakan?

**Pertanyaan:** Jelaskan konsep rekursi dan apa yang wajib ada dalam fungsi rekursif!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Rekursi** adalah teknik di mana sebuah fungsi **memanggil dirinya sendiri** untuk menyelesaikan masalah yang lebih kecil.

**Dua komponen WAJIB dalam rekursi:**
1. **Base Case** — kondisi berhenti (tanpa ini → infinite loop / stack overflow)
2. **Recursive Case** — pemanggilan dirinya sendiri dengan input yang lebih kecil

```php
function faktorial(int $n): int
{
    // Base case — kondisi berhenti
    if ($n <= 1) return 1;
    
    // Recursive case — panggil diri sendiri
    return $n * faktorial($n - 1);
}

// faktorial(5) = 5 × 4 × 3 × 2 × 1 = 120
```

**Trace rekursi:**
```text
faktorial(5)
= 5 × faktorial(4)
= 5 × 4 × faktorial(3)
= 5 × 4 × 3 × faktorial(2)
= 5 × 4 × 3 × 2 × faktorial(1)
= 5 × 4 × 3 × 2 × 1
= 120
```

**Kapan pakai rekursi:**
- Masalah yang bisa dipecah menjadi sub-masalah serupa
- Tree traversal, Fibonacci, Faktorial, Merge Sort

</details>

---

## 💬 T13 — Apa itu Hash Table dan bagaimana cara kerjanya?

**Pertanyaan:** Jelaskan cara kerja Hash Table dan mengapa aksesnya O(1)!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Hash Table** adalah struktur data yang menyimpan data dalam pasangan **Key → Value**, menggunakan **hash function** untuk menentukan posisi penyimpanan.

**Cara kerja:**
```text
Key "nama"
  ↓
Hash Function: hash("nama") = 3
  ↓
Disimpan di index 3: ["nama" → "Fauzan"]

Saat mengambil:
hash("nama") = 3 → langsung ke index 3 → O(1)!
```

**Kenapa O(1)?**
Karena hash function langsung menghitung **lokasi** data tanpa perlu mencari satu per satu.

**PHP Implementation:**
```php
$user = [
    "nama"  => "Fauzan",    // Key → Value
    "umur"  => 22,
    "email" => "f@mail.com"
];

echo $user["nama"];  // O(1) — langsung akses!
```

**Penggunaan:**
- Session/Cookie storage
- Cache system
- Dictionary/Kamus
- Database index

</details>

---

## 💬 T14 — Apa perbedaan Array dan Linked List?

**Pertanyaan:** Bandingkan Array dan Linked List dari sisi performa operasi!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

| Operasi | Array | Linked List |
|---------|-------|------------|
| **Akses (index)** | O(1) — langsung | O(n) — harus traverse |
| **Search** | O(n) | O(n) |
| **Insert (akhir)** | O(1) | O(1) jika ada tail pointer |
| **Insert (tengah)** | O(n) — geser elemen | O(1) — ubah pointer |
| **Delete** | O(n) — geser elemen | O(1) — ubah pointer |
| **Memory** | Kontinu, tetap | Tidak kontinu, dinamis |

**Kapan pakai Array:**
- Sering akses data via index
- Ukuran data sudah diketahui
- Butuh akses random yang cepat

**Kapan pakai Linked List:**
- Sering insert/delete di tengah
- Ukuran data dinamis
- Tidak perlu akses random

**Visualisasi:**
```text
Array:       [10][20][30][40] → berurutan di memori
Linked List: [10]→[20]→[30]→[40] → tersebar, dihubungkan pointer
```

</details>

---

## 💬 T15 — Apa itu Graph dan di mana digunakan?

**Pertanyaan:** Jelaskan struktur data Graph beserta jenisnya dan contoh penggunaan nyata!

<details>
<summary>💡 Klik untuk lihat jawaban</summary>

**Graph** adalah struktur data yang terdiri dari:
- **Vertex (Node)** — titik/entitas
- **Edge** — hubungan antar vertex

```text
A ---- B
|      |
|      |
C ---- D
```

**Jenis Graph:**

| Jenis | Penjelasan | Contoh |
|-------|------------|--------|
| **Directed Graph** | Edge punya arah (A→B bukan B→A) | Instagram follow, aliran air |
| **Undirected Graph** | Edge tidak punya arah (A↔B) | Facebook pertemanan |
| **Weighted Graph** | Edge punya bobot/nilai | Peta jalan (jarak), jaringan internet (bandwidth) |
| **Unweighted Graph** | Edge tidak punya bobot | Hubungan sosial sederhana |

**Contoh penggunaan di dunia nyata:**
- **Google Maps** — menemukan rute terpendek (Dijkstra algorithm)
- **Social Network** — relasi pertemanan (Facebook, LinkedIn)
- **Routing Internet** — jalur paket data antar router
- **Rekomendasi** — "orang yang mungkin kamu kenal"

</details>

---

## 🎤 Tips Ujian Lisan Programming

```text
STRUKTUR JAWABAN YANG BAIK:
  1. Definisi (1 kalimat jelas)
  2. Contoh konkret / analogi
  3. Kapan digunakan
  4. Perbedaan dengan konsep serupa

KATA KUNCI YANG HARUS DISEBUT:
  OOP:
  → Paradigma, objek, atribut, method
  → Encapsulation, Inheritance, Polymorphism, Abstraction
  → IS-A relationship (inheritance), CAN-DO (interface)
  → Access modifier: public, protected, private

  DSA:
  → Linear vs Non-Linear
  → Stack = LIFO, Queue = FIFO
  → O(1) konstan, O(log n) logaritmik, O(n) linear, O(n²) kuadratik
  → Binary Search WAJIB data terurut
  → Base case dan recursive case (rekursi)

HAFALAN KOMPLEKSITAS WAJIB:
  Array akses   = O(1)   | Array search = O(n)
  Hash Table    = O(1)   | BST avg      = O(log n)
  Linear Search = O(n)   | Binary Search= O(log n)
  Bubble Sort   = O(n²)  | Merge Sort   = O(n log n)
```
