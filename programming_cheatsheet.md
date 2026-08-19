````md
# Programming

Programming mencakup konsep dasar pemrograman, Object Oriented Programming (OOP), Data Structure & Algorithm (DSA), serta analisis kompleksitas algoritma.

---

# Object Oriented Programming (OOP)

## Pengertian OOP

Object Oriented Programming (OOP) adalah paradigma pemrograman yang berorientasi pada objek.

Objek adalah sesuatu yang memiliki:

- Attribute (data/properti)
- Method (perilaku/fungsi)

Contoh objek dalam game:

**Character Hero**

Attribute:

- Nama = Arthas
- Level = 10
- HP = 1000
- Attack = 150

Method:

- Attack()
- Heal()
- LevelUp()

---

# Konsep Dasar OOP

## Class

Class adalah cetakan (template) untuk membuat object.

Contoh:

```text
Class Hero
````

Attribute:

* Nama
* HP
* Attack

Method:

* Attack()
* Heal()
* LevelUp()

---

## Object

Object adalah hasil instansiasi dari class.

Contoh:

```text
Hero1 = Arthas
Hero2 = Jaina
Hero3 = Thrall
```

Semua dibuat dari Class Hero tetapi memiliki nilai yang berbeda.

---

## Attribute (Property)

Attribute adalah data yang dimiliki objek.

Contoh:

| Attribute | Nilai  |
| --------- | ------ |
| Nama      | Arthas |
| HP        | 1000   |
| Mana      | 500    |
| Level     | 10     |

---

## Method (Behavior)

Method adalah aksi yang dapat dilakukan oleh objek.

Contoh:

```text
Attack()
Heal()
LevelUp()
CastSkill()
```

---

## Constructor

Constructor adalah method khusus yang dijalankan saat object dibuat.

Contoh:

```php
$hero = new Hero("Arthas", 1000, 150);
```

Ketika object dibuat:

```text
Nama = Arthas
HP = 1000
Attack = 150
```

langsung terisi.

---

# Contoh OOP Lengkap dengan PHP

```php
<?php

class Character
{
    protected string $nama;
    protected int $hp;
    protected int $attack;

    public function __construct(string $nama, int $hp, int $attack)
    {
        $this->nama = $nama;
        $this->hp = $hp;
        $this->attack = $attack;
    }

    public function attack(): void
    {
        echo "{$this->nama} menyerang dengan damage {$this->attack}";
    }

    public function getNama(): string
    {
        return $this->nama;
    }
}

$hero = new Character("Arthas", 1000, 150);

echo $hero->getNama();
```

Output:

```text
Arthas
```

Keterangan:

* Character = Class
* $hero = Object
* nama, hp, attack = Attribute
* attack(), getNama() = Method
* __construct() = Constructor

---

# 4 Pilar OOP

## 1. Abstraction

### Pengertian

Abstraction adalah menyederhanakan dunia nyata dengan hanya mengambil atribut dan method yang penting.

### Contoh Game Character

Karakter game sebenarnya memiliki:

* Tinggi badan
* Berat badan
* Golongan darah
* Warna mata
* Nomor sepatu
* HP
* Mana
* Attack

Tetapi game RPG hanya membutuhkan:

```text
Nama
HP
Mana
Attack
Defense
```

Data lain diabaikan.

### Contoh PHP

```php
class Hero
{
    public string $nama;
    public int $hp;
    public int $attack;
}
```

Hanya data yang dibutuhkan game yang dimasukkan ke dalam class.

### Inti

> Ambil yang penting, sembunyikan yang tidak diperlukan.

---

## 2. Encapsulation

### Pengertian

Encapsulation adalah menyembunyikan data dan proses internal objek agar tidak dapat diubah sembarangan dari luar.

### Contoh Game Character

Misalnya HP tidak boleh bernilai negatif.

Salah:

```php
$hero->hp = -1000;
```

Dengan Encapsulation:

```php
$hero->setHp(-1000);
```

### Contoh PHP

```php
<?php

class Hero
{
    private int $hp;

    public function setHp(int $hp): void
    {
        if ($hp < 0) {
            $this->hp = 0;
        } else {
            $this->hp = $hp;
        }
    }

    public function getHp(): int
    {
        return $this->hp;
    }
}

$hero = new Hero();

$hero->setHp(-100);

echo $hero->getHp();
```

Output:

```text
0
```

### Keuntungan

* Data lebih aman
* Validasi lebih mudah
* Mengurangi bug

### Inti

> Lindungi data dari perubahan yang tidak valid.

---

## 3. Inheritance

### Pengertian

Inheritance adalah pewarisan attribute dan method dari class lain.

### Contoh Hierarki Karakter Game

```text
Character
│
├── Warrior
├── Mage
└── Archer
```

### Base Class

```text
Character
```

Memiliki:

Attribute:

* Nama
* HP
* Level

Method:

* Attack()
* Move()

### Subclass Warrior

Mewarisi semua milik Character.

Tambahan:

```text
SkillBerserk()
```

### Subclass Mage

Tambahan:

```text
CastFireball()
```

### Subclass Archer

Tambahan:

```text
ShootArrow()
```

### Contoh PHP

```php
<?php

class Character
{
    protected string $nama;

    public function __construct(string $nama)
    {
        $this->nama = $nama;
    }

    public function move(): void
    {
        echo "{$this->nama} bergerak";
    }
}

class Warrior extends Character
{
    public function berserk(): void
    {
        echo "{$this->nama} menggunakan Berserk";
    }
}

$warrior = new Warrior("Arthas");

$warrior->move();
$warrior->berserk();
```

### Relasi

```text
Warrior adalah Character
Mage adalah Character
Archer adalah Character
```

Disebut hubungan:

```text
IS-A Relationship
```

### Inti

> Turunan mewarisi sifat induknya.

---

## 4. Polymorphism

### Pengertian

Polymorphism berarti method yang sama dapat memiliki perilaku berbeda pada object yang berbeda.

### Contoh

Class Character memiliki:

```text
Attack()
```

Tetapi implementasinya berbeda.

### Warrior

```text
Attack()
=> Menebas dengan pedang
```

### Mage

```text
Attack()
=> Menembakkan Fireball
```

### Archer

```text
Attack()
=> Menembakkan panah
```

### Contoh PHP

```php
<?php

class Character
{
    public function attack(): void
    {
        echo "Basic Attack";
    }
}

class Warrior extends Character
{
    public function attack(): void
    {
        echo "Sword Slash";
    }
}

class Mage extends Character
{
    public function attack(): void
    {
        echo "Fireball";
    }
}

class Archer extends Character
{
    public function attack(): void
    {
        echo "Arrow Shot";
    }
}

$warrior = new Warrior();
$mage = new Mage();
$archer = new Archer();

$warrior->attack();
$mage->attack();
$archer->attack();
```

Output:

```text
Sword Slash
Fireball
Arrow Shot
```

### Visualisasi

```text
Character
│
├── Warrior -> Attack() = Sword Slash
├── Mage -> Attack() = Fireball
└── Archer -> Attack() = Arrow Shot
```

### Inti

> Method sama, perilaku berbeda.

---

# Access Modifier

Access Modifier digunakan untuk menentukan siapa yang boleh mengakses property atau method.

| Modifier  | Dalam Class | Child Class | Luar Class |
| --------- | ----------- | ----------- | ---------- |
| public    | ✔           | ✔           | ✔          |
| protected | ✔           | ✔           | ✖          |
| private   | ✔           | ✖           | ✖          |

Contoh:

```php
public string $nama;
protected int $hp;
private string $password;
```

### Public

Dapat diakses dari mana saja.

```php
class Hero
{
    public string $nama = "Arthas";
}

$hero = new Hero();

echo $hero->nama;
```

### Protected

Hanya dapat diakses oleh class itu sendiri dan turunannya.

```php
class Character
{
    protected int $hp = 100;
}

class Warrior extends Character
{
    public function showHp()
    {
        return $this->hp;
    }
}
```

### Private

Hanya dapat diakses oleh class itu sendiri.

```php
class Hero
{
    private int $gold = 1000;
}
```

---

# Istilah Penting OOP

## Instance

Object yang dibuat dari class.

Contoh:

```php
$hero1 = new Hero();
$hero2 = new Hero();
```

Hero1 dan Hero2 adalah instance dari Hero.

---

## State

Nilai attribute yang dimiliki object saat ini.

Contoh:

```text
Hero:
Nama = Arthas
HP = 500
Level = 20
```

Kumpulan nilai tersebut disebut state object.

---

## Interface

Kontrak yang menentukan method apa saja yang harus dimiliki class.

Contoh:

```php
interface Attackable
{
    public function attack();
}
```

Class yang mengimplementasikan interface wajib memiliki method tersebut.

```php
class Warrior implements Attackable
{
    public function attack()
    {
        echo "Sword Slash";
    }
}
```

---

## Override

Mengganti implementasi method yang diwarisi.

Parent:

```php
class Character
{
    public function attack()
    {
        echo "Basic Attack";
    }
}
```

Child:

```php
class Mage extends Character
{
    public function attack()
    {
        echo "Fireball";
    }
}
```

Ini disebut Method Overriding.

---

# Ringkasan OOP

| Konsep        | Inti                                        |
| ------------- | ------------------------------------------- |
| Class         | Template pembuat object                     |
| Object        | Hasil instansiasi class                     |
| Attribute     | Data yang dimiliki object                   |
| Method        | Aksi yang dilakukan object                  |
| Constructor   | Method saat object dibuat                   |
| Abstraction   | Ambil yang penting                          |
| Encapsulation | Sembunyikan dan lindungi data               |
| Inheritance   | Pewarisan dari parent ke child              |
| Polymorphism  | Method sama, perilaku berbeda               |
| Instance      | Object yang dibuat dari class               |
| State         | Nilai attribute object saat ini             |
| Override      | Mengganti method parent                     |
| Interface     | Kontrak method yang wajib diimplementasikan |
| Public        | Bisa diakses dari mana saja                 |
| Protected     | Bisa diakses parent dan child               |
| Private       | Hanya bisa diakses class sendiri            |

---

# Data Structure & Algorithm (DSA)

## Pengertian DSA

DSA (Data Structure and Algorithm) adalah konsep untuk mengatur data dan menyelesaikan masalah secara efisien.

* Data Structure → cara menyimpan dan mengorganisasi data.
* Algorithm → langkah-langkah untuk menyelesaikan masalah.
* Time Complexity → mengukur efisiensi algoritma.

Tujuan:

* Menghemat memori
* Mempercepat proses
* Membuat kode lebih efisien

---

# Data Structure

Data Structure dibagi menjadi dua kelompok utama:

```text
Data Structure
│
├── Linear
│   ├── Array
│   ├── Linked List
│   ├── Stack
│   └── Queue
│
└── Non-Linear
    ├── Tree
    ├── Binary Search Tree
    ├── Graph
    └── Hash Table
```

---

# Linear Data Structure

Struktur data yang elemen-elemennya tersusun secara berurutan.

Visualisasi:

```text
A → B → C → D
```

---

## 1. Array

Array adalah kumpulan data yang disimpan secara berurutan.

Contoh:

```text
Index : 0   1   2   3
Value : 10  20  30  40
```

PHP:

```php
$numbers = [10, 20, 30, 40];
```

### Operasi Array

| Operasi         | Complexity |
| --------------- | ---------- |
| Access          | O(1)       |
| Search          | O(n)       |
| Insert (akhir)  | O(1)       |
| Insert (tengah) | O(n)       |
| Delete          | O(n)       |

### Kelebihan

* Akses sangat cepat
* Mudah digunakan

### Kekurangan

* Insert dan delete di tengah lambat

---

## 2. Linked List

Setiap node menyimpan:

* Data
* Pointer ke node berikutnya

Visualisasi:

```text
[10] → [20] → [30] → [40]
```

### Complexity

| Operasi | Complexity |
| ------- | ---------- |
| Access  | O(n)       |
| Search  | O(n)       |
| Insert  | O(1)       |
| Delete  | O(1)       |

### Kelebihan

* Insert dan delete cepat

### Kekurangan

* Tidak bisa akses langsung seperti Array

---

## 3. Stack

Prinsip:

```text
LIFO
(Last In First Out)
```

Data terakhir masuk keluar lebih dulu.

Visualisasi:

```text
C ← Top
B
A
```

Contoh:

```text
Push A
Push B
Push C

Pop
```

Hasil:

```text
C
```

### Penggunaan

* Undo
* Browser Back
* Call Stack

### Operasi

```text
Push()
Pop()
Peek()
```

### Complexity

| Operasi | Complexity |
| ------- | ---------- |
| Push    | O(1)       |
| Pop     | O(1)       |
| Peek    | O(1)       |

---

## 4. Queue

Prinsip:

```text
FIFO
(First In First Out)
```

Data pertama masuk keluar lebih dulu.

Visualisasi:

```text
Masuk:
A → B → C

Keluar:
A
```

### Penggunaan

* Antrian Bank
* Printer Queue
* Ticketing System

### Operasi

```text
Enqueue()
Dequeue()
Front()
```

### Complexity

| Operasi | Complexity |
| ------- | ---------- |
| Enqueue | O(1)       |
| Dequeue | O(1)       |
| Front   | O(1)       |

---

# Non-Linear Data Structure

Struktur data yang tidak tersusun secara berurutan.

Visualisasi:

```text
       A
      / \
     B   C
    / \
   D   E
```

---

## 5. Tree

Struktur data berbentuk hirarki.

Contoh:

```text
            CEO
           /   \
      Manager1 Manager2
        /          \
    Staff1       Staff2
```

### Istilah Penting

| Istilah | Keterangan       |
| ------- | ---------------- |
| Root    | Node paling atas |
| Parent  | Node induk       |
| Child   | Node anak        |
| Leaf    | Node tanpa anak  |

### Penggunaan

* Struktur Folder
* DOM HTML
* Organisasi Perusahaan

---

## 6. Binary Search Tree (BST)

Aturan:

```text
Kiri < Root
Kanan > Root
```

Contoh:

```text
        50
       /  \
     30    70
    / \   / \
   20 40 60 80
```

### Complexity

| Operasi | Average  |
| ------- | -------- |
| Search  | O(log n) |
| Insert  | O(log n) |
| Delete  | O(log n) |

---

## 7. Graph

Terdiri dari:

* Vertex (Node)
* Edge (Hubungan)

Contoh:

```text
A ---- B
|      |
|      |
C ---- D
```

### Penggunaan

* Google Maps
* Social Network
* Routing Internet

---

## 8. Hash Table

Menyimpan data dalam bentuk:

```text
Key => Value
```

PHP:

```php
$user = [
    "nama" => "Fauzan",
    "umur" => 22
];
```

### Complexity

| Operasi | Average |
| ------- | ------- |
| Search  | O(1)    |
| Insert  | O(1)    |
| Delete  | O(1)    |

### Penggunaan

* Session Login
* Cache
* Dictionary

---

# Algorithm

Algorithm adalah langkah-langkah untuk menyelesaikan masalah.

---

## Linear Search

Mencari data satu per satu.

Data:

```text
[10,20,30,40,50]
```

Cari:

```text
40
```

Proses:

```text
10 ❌
20 ❌
30 ❌
40 ✔
```

PHP:

```php
foreach ($numbers as $number) {
    if ($number == 40) {
        echo "Ditemukan";
    }
}
```

### Complexity

```text
O(n)
```

---

## Binary Search

Syarat:

```text
Data harus terurut
```

Data:

```text
[10,20,30,40,50]
```

Cari:

```text
40
```

Proses:

```text
30
 ↓
40
```

### Complexity

```text
O(log n)
```

---

# Sorting Algorithm

## Bubble Sort

Menukar elemen yang salah posisi.

Contoh:

```text
5 3 4 1
```

Hasil:

```text
1 3 4 5
```

Complexity:

```text
O(n²)
```

---

## Merge Sort

Membagi data menjadi bagian kecil lalu digabung kembali.

Complexity:

```text
O(n log n)
```

---

## Quick Sort

Menggunakan Pivot.

Complexity:

```text
O(n log n)
```

Worst Case:

```text
O(n²)
```

---

# Time Complexity

## Pengertian

Time Complexity adalah ukuran pertumbuhan jumlah operasi terhadap jumlah data.

Bukan menghitung detik.

Melainkan menghitung efisiensi algoritma.

---

## O(1) - Constant Time

Selalu sama.

PHP:

```php
echo $numbers[0];
```

Visual:

```text
10 data      = 1 operasi
100 data     = 1 operasi
1000 data    = 1 operasi
```

---

## O(log n) - Logarithmic Time

Pertumbuhan sangat lambat.

Contoh:

Binary Search.

Visual:

```text
1000
 ↓
500
 ↓
250
 ↓
125
 ↓
62
```

---

## O(n) - Linear Time

Sejalan dengan jumlah data.

PHP:

```php
foreach($numbers as $number){
    echo $number;
}
```

Visual:

```text
n = 10
10 operasi

n = 100
100 operasi
```

---

## O(n log n)

Contoh:

* Merge Sort
* Quick Sort

Visual:

```text
Lebih cepat dari O(n²)
Lebih lambat dari O(n)
```

---

## O(n²) - Quadratic Time

Biasanya Nested Loop.

PHP:

```php
for($i=0;$i<n;$i++){
    for($j=0;$j<n;$j++){
        echo $i.$j;
    }
}
```

Visual:

```text
n = 10
100 operasi

n = 100
10.000 operasi
```

---

## O(2ⁿ) - Exponential Time

Sangat lambat.

Contoh:

Recursive Fibonacci.

Visual:

```text
n=10 → 1024
n=20 → 1.048.576
```

---

# Big O Notation

## Pengertian

Big O digunakan untuk mengukur performa algoritma pada kondisi terburuk (Worst Case).

Tujuan:

* Membandingkan algoritma
* Memilih algoritma terbaik
* Mengukur efisiensi

---

## Urutan Big O (Tercepat → Terlambat)

```text
O(1)
↓
O(log n)
↓
O(n)
↓
O(n log n)
↓
O(n²)
↓
O(n³)
↓
O(2ⁿ)
↓
O(n!)
```

---

# Aturan Menghitung Big O

## 1. Abaikan Konstanta

```text
O(2n)
```

Menjadi:

```text
O(n)
```

---

## 2. Ambil Pangkat Tertinggi

```text
O(n² + n + 1)
```

Menjadi:

```text
O(n²)
```

---

## 3. Nested Loop

```php
for($i=0;$i<n;$i++){
    for($j=0;$j<n;$j++){
    }
}
```

Hasil:

```text
O(n²)
```

---

## 4. Loop Berurutan

```php
for($i=0;$i<n;$i++){
}

for($j=0;$j<n;$j++){
}
```

Hasil:

```text
O(n+n)
```

Disederhanakan:

```text
O(n)
```

---

# Ringkasan DSA

## Linear Data Structure

| Struktur Data | Karakteristik         |
| ------------- | --------------------- |
| Array         | Data berurutan        |
| Linked List   | Node saling terhubung |
| Stack         | LIFO                  |
| Queue         | FIFO                  |

## Non-Linear Data Structure

| Struktur Data | Karakteristik                          |
| ------------- | -------------------------------------- |
| Tree          | Struktur hirarki                       |
| BST           | Tree dengan aturan kiri < root < kanan |
| Graph         | Node dan Edge                          |
| Hash Table    | Key-Value                              |

## Complexity Penting

| Complexity | Contoh              |
| ---------- | ------------------- |
| O(1)       | Array Access        |
| O(log n)   | Binary Search       |
| O(n)       | Linear Search       |
| O(n log n) | Merge Sort          |
| O(n²)      | Bubble Sort         |
| O(2ⁿ)      | Recursive Fibonacci |

---

# Hafalan 10 Detik Programming

## OOP

```text
Class
→ Cetakan object

Object
→ Hasil dari class

Attribute
→ Data

Method
→ Perilaku

Constructor
→ Dijalankan saat object dibuat

Abstraction
→ Ambil yang penting

Encapsulation
→ Lindungi data

Inheritance
→ Pewarisan

Polymorphism
→ Method sama, perilaku berbeda

Interface
→ Kontrak

Override
→ Mengganti method parent
```

## DSA

```text
Array
→ Data berurutan

Linked List
→ Node saling terhubung

Stack
→ LIFO

Queue
→ FIFO

Tree
→ Hirarki

Graph
→ Node + Edge

Hash Table
→ Key + Value

Linear Search
→ O(n)

Binary Search
→ O(log n)

Bubble Sort
→ O(n²)

Merge Sort
→ O(n log n)
```

## Big O

```text
O(1)
→ Konstan

O(log n)
→ Logaritmik

O(n)
→ Linear

O(n log n)
→ Linearithmic

O(n²)
→ Quadratic

O(2ⁿ)
→ Exponential
```

## Hafalan Utama

```text
Stack
→ Last In First Out

Queue
→ First In First Out

Binary Search
→ Data harus terurut

Nested Loop
→ O(n²)

Array Access
→ O(1)

Big O
→ Mengukur pertumbuhan kompleksitas algoritma
```

```
```
