# Web System and Technology

## Pengertian Web

Web adalah sistem informasi yang dapat diakses melalui jaringan internet menggunakan web browser.

Contoh:

```text
User
  ↓
Web Browser
  ↓
Internet
  ↓
Web Server
  ↓
Database
```

Contoh web:

- Website
- Web Application
- E-Commerce
- Sistem Informasi
- Dashboard
- Blog

---

# Internet vs Web

## Internet

Internet adalah jaringan global yang menghubungkan berbagai perangkat dan jaringan komputer.

Contoh layanan:

- Web
- Email
- FTP
- VoIP

## Web

Web adalah salah satu layanan yang berjalan di atas Internet.

Contoh:

```text
Internet
│
├── Web
├── Email
├── FTP
└── VoIP
```

### Inti

> Internet adalah infrastrukturnya, sedangkan Web adalah salah satu layanan yang berjalan di atas Internet.

---

# Client-Server

## Pengertian

Model Client-Server adalah arsitektur di mana client meminta layanan atau data kepada server.

```text
Client
  │
  │ Request
  ↓
Server
  │
  │ Response
  ↓
Client
```

### Client

Perangkat atau aplikasi yang meminta layanan.

Contoh:

- Web Browser
- Mobile Application

### Server

Komputer atau sistem yang menyediakan layanan.

Contoh:

- Web Server
- Database Server
- API Server

---

# Web Browser

Web Browser adalah aplikasi yang digunakan untuk mengakses dan menampilkan halaman web.

Contoh:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

Fungsi:

- Mengirim HTTP Request
- Menerima HTTP Response
- Menampilkan HTML
- Menjalankan CSS
- Menjalankan JavaScript

---

# Web Server

Web Server adalah software atau komputer yang menerima request dari client dan memberikan response.

Contoh software:

- Apache
- Nginx
- Microsoft IIS

Contoh:

```text
Browser
   ↓
Nginx / Apache
   ↓
PHP Application
   ↓
MySQL
```

---

# Frontend dan Backend

## Frontend

Bagian aplikasi yang dilihat dan digunakan oleh user.

Teknologi utama:

```text
HTML
CSS
JavaScript
```

Contoh:

- Form Login
- Tombol
- Navbar
- Dashboard
- Tabel

---

## Backend

Bagian aplikasi yang berjalan di server.

Tugas:

- Memproses request
- Menjalankan business logic
- Mengakses database
- Melakukan authentication
- Mengirim response

Contoh teknologi:

- PHP
- Laravel
- Node.js
- Python
- Java

---

# HTML

## Pengertian

HTML (HyperText Markup Language) digunakan untuk membuat struktur halaman web.

Contoh:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Website</title>
</head>
<body>

    <h1>Hello World</h1>
    <p>Ini adalah halaman web.</p>

</body>
</html>
```

### HTML digunakan untuk

- Heading
- Paragraph
- Image
- Link
- Table
- Form
- Button

---

# Semantic HTML

Semantic HTML menggunakan tag berdasarkan maknanya.

Contoh:

```html
<header>
<nav>
<main>
<section>
<article>
<footer>
```

Contoh struktur:

```text
<header>
    <nav>
    </nav>
</header>

<main>
    <section>
        <article>
        </article>
    </section>
</main>

<footer>
</footer>
```

Keuntungan:

- Struktur lebih jelas
- Lebih mudah dipelihara
- Membantu accessibility
- Membantu SEO

---

# CSS

## Pengertian

CSS (Cascading Style Sheets) digunakan untuk mengatur tampilan halaman web.

Contoh:

```css
h1 {
    color: blue;
    font-size: 30px;
}
```

CSS mengatur:

- Warna
- Font
- Ukuran
- Margin
- Padding
- Layout
- Responsive Design

---

# CSS Box Model

Setiap elemen HTML dianggap sebagai sebuah box.

```text
┌──────────────────────┐
│       Margin         │
│  ┌────────────────┐  │
│  │    Border      │  │
│  │ ┌────────────┐ │  │
│  │ │  Padding   │ │  │
│  │ │ ┌────────┐ │ │  │
│  │ │ │ Content│ │ │  │
│  │ │ └────────┘ │ │  │
│  │ └────────────┘ │  │
│  └────────────────┘  │
└──────────────────────┘
```

Urutan:

```text
Content
↓
Padding
↓
Border
↓
Margin
```

---

# JavaScript

## Pengertian

JavaScript adalah bahasa pemrograman yang digunakan untuk membuat halaman web menjadi interaktif dan dinamis.

Contoh:

```html
<button onclick="alert('Hello')">
    Klik
</button>
```

JavaScript dapat digunakan untuk:

- Validasi form
- Manipulasi HTML
- Event handling
- AJAX
- Fetch API
- Mengubah tampilan secara dinamis

---

# DOM

## Document Object Model

DOM adalah representasi struktur HTML dalam bentuk object/tree yang dapat dimanipulasi menggunakan JavaScript.

HTML:

```html
<h1 id="judul">Hello</h1>
```

JavaScript:

```javascript
document.getElementById("judul").textContent = "Hello World";
```

---

# HTTP

## Pengertian

HTTP (HyperText Transfer Protocol) adalah protocol yang digunakan untuk komunikasi antara client dan server pada web.

```text
Client
  ↓
HTTP Request
  ↓
Server
  ↓
HTTP Response
  ↓
Client
```

---

# HTTP Request

Request dikirim oleh client ke server.

Contoh:

```http
GET /products HTTP/1.1
Host: example.com
```

Komponen request:

- Method
- URL
- Header
- Body

---

# HTTP Response

Response dikirim server ke client.

Contoh:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Komponen:

- Status Code
- Header
- Body

---

# HTTP Method

| Method | Fungsi |
|----------|----------|
| GET | Mengambil data |
| POST | Membuat data |
| PUT | Mengganti data |
| PATCH | Mengubah sebagian data |
| DELETE | Menghapus data |

Contoh:

```http
GET /products
```

Mengambil data produk.

```http
POST /products
```

Membuat produk baru.

```http
PUT /products/1
```

Mengubah seluruh data produk.

```http
PATCH /products/1
```

Mengubah sebagian data produk.

```http
DELETE /products/1
```

Menghapus produk.

---

# HTTP Status Code

## 1xx - Informational

Informasi sementara.

---

## 2xx - Success

### 200 OK

Request berhasil.

### 201 Created

Resource berhasil dibuat.

### 204 No Content

Request berhasil tetapi tidak ada response body.

---

## 3xx - Redirection

### 301 Moved Permanently

Resource dipindahkan secara permanen.

### 302 Found

Redirect sementara.

---

## 4xx - Client Error

### 400 Bad Request

Request tidak valid.

### 401 Unauthorized

Belum terautentikasi.

### 403 Forbidden

Tidak memiliki izin.

### 404 Not Found

Resource tidak ditemukan.

### 422 Unprocessable Content

Data request tidak memenuhi validasi.

---

## 5xx - Server Error

### 500 Internal Server Error

Terjadi kesalahan pada server.

### 502 Bad Gateway

Server menerima response yang tidak valid dari server lain.

### 503 Service Unavailable

Server sedang tidak tersedia.

---

# HTTPS

## Pengertian

HTTPS adalah HTTP yang menggunakan TLS untuk mengamankan komunikasi antara client dan server.

```text
HTTP
↓
Tidak terenkripsi

HTTPS
↓
Terenkripsi dengan TLS
```

Keuntungan:

- Data lebih aman
- Mencegah penyadapan
- Melindungi data login
- Menjaga integritas komunikasi

Port:

```text
HTTP  → 80
HTTPS → 443
```

---

# URL

URL (Uniform Resource Locator) adalah alamat resource di web.

Contoh:

```text
https://example.com/products?id=10
```

Bagian:

```text
https://
    ↓
Protocol

example.com
    ↓
Domain

/products
    ↓
Path

?id=10
    ↓
Query Parameter
```

---

# Domain

Domain adalah nama yang digunakan untuk mengakses website.

Contoh:

```text
google.com
github.com
example.com
```

---

# DNS

## Domain Name System

DNS menerjemahkan domain menjadi IP Address.

```text
example.com
      ↓
DNS
      ↓
93.184.216.34
```

Tanpa DNS, user harus mengingat IP Address server.

---

# Hosting

Hosting adalah layanan yang menyediakan server dan resource agar website dapat diakses melalui internet.

Contoh:

```text
Website
   ↓
Hosting
   ↓
Internet
```

---

# Web Application

Web Application adalah aplikasi yang dijalankan melalui web browser.

Contoh:

- Sistem Informasi Akademik
- E-Commerce
- Dashboard
- Banking
- CMS

Perbedaan dengan website sederhana:

```text
Website
→ Fokus menampilkan informasi

Web Application
→ Memiliki interaksi dan proses bisnis
```

---

# PHP

## Pengertian

PHP adalah bahasa pemrograman server-side yang banyak digunakan untuk pengembangan web.

Contoh:

```php
<?php

$name = "Fauzan";

echo "Hello " . $name;
```

PHP diproses di server.

```text
Browser
   ↓
Request
   ↓
PHP Server
   ↓
PHP diproses
   ↓
HTML Response
   ↓
Browser
```

---

# Server-Side vs Client-Side

## Client-Side

Kode dijalankan di browser.

Contoh:

```text
HTML
CSS
JavaScript
```

## Server-Side

Kode dijalankan di server.

Contoh:

```text
PHP
Python
Java
Node.js
```

---

# Form HTML

Form digunakan untuk menerima input dari user.

```html
<form method="POST" action="/login">
    <input type="email" name="email">
    <input type="password" name="password">

    <button type="submit">
        Login
    </button>
</form>
```

---

# GET vs POST

| GET | POST |
|----------|----------|
| Mengambil data | Mengirim data |
| Data dapat terlihat di URL | Data berada di request body |
| Cocok untuk pencarian | Cocok untuk form |
| Dapat di-bookmark | Tidak digunakan untuk bookmark data |

Contoh GET:

```text
/products?search=laptop
```

Contoh POST:

```http
POST /login
```

Body:

```json
{
    "email": "user@example.com",
    "password": "123456"
}
```

> POST bukan berarti otomatis aman. Keamanan data tetap membutuhkan HTTPS dan validasi yang benar.

---

# Cookie

Cookie adalah data kecil yang disimpan pada browser.

Contoh penggunaan:

- Menyimpan session identifier
- Preferensi user
- Remember Me

Visualisasi:

```text
Server
  ↓
Set-Cookie
  ↓
Browser
  ↓
Cookie
```

---

# Session

Session digunakan untuk menyimpan informasi user selama sesi berlangsung.

Contoh:

```text
Login
 ↓
Server membuat session
 ↓
Browser menyimpan session identifier
 ↓
User berpindah halaman
 ↓
Server mengenali user
```

Contoh PHP:

```php
<?php

session_start();

$_SESSION['user_id'] = 10;
```

Mengambil session:

```php
echo $_SESSION['user_id'];
```

---

# Cookie vs Session

| Cookie | Session |
|----------|----------|
| Disimpan di browser | Data session umumnya disimpan di server |
| Dikirim pada request sesuai aturan cookie | Server menggunakan session identifier |
| Cocok untuk preferensi | Cocok untuk status login |

---

# Authentication vs Authorization

## Authentication

Proses memverifikasi siapa user.

Pertanyaan:

```text
"Siapa kamu?"
```

Contoh:

```text
Login menggunakan email dan password
```

---

## Authorization

Proses menentukan apa yang boleh dilakukan user.

Pertanyaan:

```text
"Apa yang boleh kamu lakukan?"
```

Contoh:

```text
Admin → dapat menghapus user
User  → tidak dapat menghapus user
```

### Hafalan

```text
Authentication
→ Siapa kamu?

Authorization
→ Apa yang boleh kamu lakukan?
```

---

# Password Security

Password tidak boleh disimpan dalam bentuk plaintext.

Salah:

```text
password = "123456"
```

Sebaiknya password di-hash menggunakan algoritma yang sesuai.

Contoh PHP:

```php
$password = "123456";

$hash = password_hash(
    $password,
    PASSWORD_DEFAULT
);
```

Verifikasi:

```php
password_verify($password, $hash);
```

---

# REST API

## Pengertian

REST API adalah API yang menggunakan prinsip REST untuk menyediakan dan mengakses resource melalui HTTP.

Contoh resource:

```text
/products
/users
/orders
```

---

# Contoh REST API

```text
GET    /products
POST   /products
GET    /products/1
PUT    /products/1
PATCH  /products/1
DELETE /products/1
```

Artinya:

| Request | Fungsi |
|----------|----------|
| GET /products | Semua produk |
| POST /products | Membuat produk |
| GET /products/1 | Produk ID 1 |
| PUT /products/1 | Mengganti produk ID 1 |
| PATCH /products/1 | Mengubah sebagian produk ID 1 |
| DELETE /products/1 | Menghapus produk ID 1 |

---

# JSON

## Pengertian

JSON (JavaScript Object Notation) adalah format pertukaran data yang ringan dan banyak digunakan pada API.

Contoh:

```json
{
    "id": 1,
    "nama": "Keyboard",
    "harga": 75000
}
```

Data dapat berupa:

- String
- Number
- Boolean
- Array
- Object
- Null

---

# API Request dan Response

Contoh request:

```http
POST /api/products
Content-Type: application/json
```

Body:

```json
{
    "nama": "Keyboard",
    "harga": 75000
}
```

Response:

```json
{
    "message": "Produk berhasil dibuat",
    "data": {
        "id": 1,
        "nama": "Keyboard",
        "harga": 75000
    }
}
```

---

# AJAX dan Fetch API

## AJAX

Teknik untuk melakukan komunikasi dengan server tanpa harus melakukan reload seluruh halaman.

Contoh:

```text
Browser
  ↓
Request AJAX
  ↓
Server
  ↓
Response
  ↓
Update bagian halaman
```

---

## Fetch API

JavaScript modern untuk melakukan HTTP request.

```javascript
fetch('/api/products')
    .then(response => response.json())
    .then(data => {
        console.log(data);
    });
```

---

# MVC

## Model-View-Controller

Pola arsitektur untuk memisahkan bagian aplikasi.

```text
        User
          ↓
      Controller
       ↙       ↘
   Model       View
     ↓           ↓
 Database      HTML
```

### Model

Mengelola:

- Data
- Database
- Business logic tertentu

### View

Mengelola tampilan.

Contoh:

```text
HTML
CSS
Template
```

### Controller

Menerima request dan mengatur alur aplikasi.

```text
Request
  ↓
Controller
  ↓
Model
  ↓
Database
  ↓
Controller
  ↓
View
  ↓
Response
```

---

# Framework

Framework adalah kerangka kerja yang menyediakan struktur dan fitur untuk membantu pengembangan aplikasi.

Contoh PHP:

- Laravel
- CodeIgniter

Contoh JavaScript:

- React
- Vue
- Angular

Keuntungan:

- Struktur aplikasi lebih jelas
- Menyediakan fitur umum
- Mempercepat pengembangan
- Memudahkan pemeliharaan

---

# Responsive Web Design

Responsive Web Design adalah pendekatan untuk membuat tampilan web menyesuaikan berbagai ukuran layar.

Contoh:

```text
Desktop
   ↓
Tablet
   ↓
Mobile
```

Teknik:

- CSS Media Query
- Flexible Layout
- Flexbox
- CSS Grid

Contoh:

```css
@media (max-width: 768px) {
    .container {
        width: 100%;
    }
}
```

---

# Web Security

## 1. SQL Injection

Serangan dengan memasukkan SQL berbahaya melalui input aplikasi.

Contoh masalah:

```text
Input user
    ↓
Query SQL langsung
    ↓
Database
```

Pencegahan:

- Prepared Statement
- Parameterized Query
- Validasi input

---

## 2. XSS

Cross-Site Scripting adalah serangan dengan menyisipkan script berbahaya ke halaman web.

Pencegahan:

- Escape output
- Validasi input
- Content Security Policy

---

## 3. CSRF

Cross-Site Request Forgery adalah serangan yang memanfaatkan session user untuk mengirim request yang tidak diinginkan.

Pencegahan:

- CSRF Token
- SameSite Cookie
- Validasi request

---

## 4. Password Security

Gunakan:

```text
Password Hashing
```

Jangan menyimpan:

```text
Plaintext Password
```

PHP:

```php
password_hash();
password_verify();
```

---

# CORS

## Cross-Origin Resource Sharing

Mekanisme browser yang mengatur apakah suatu origin boleh mengakses resource dari origin lain.

Contoh:

```text
Frontend
https://frontend.com
       ↓
       API
https://api.example.com
```

Server API harus memberikan aturan CORS yang sesuai jika browser mengizinkan akses lintas origin.

---

# Same-Origin Policy

Browser membatasi akses resource antar origin yang berbeda.

Origin terdiri dari:

```text
Protocol + Domain + Port
```

Contoh:

```text
https://example.com:443
```

Perbedaan salah satu komponen dapat membuat origin berbeda.

---

# Web Storage

## Local Storage

Menyimpan data pada browser tanpa waktu kedaluwarsa otomatis.

```javascript
localStorage.setItem("nama", "Fauzan");
```

Mengambil:

```javascript
localStorage.getItem("nama");
```

---

## Session Storage

Data tersedia selama session halaman/tab.

```javascript
sessionStorage.setItem("nama", "Fauzan");
```

---

# Local Storage vs Session Storage

| Local Storage | Session Storage |
|----------|----------|
| Bertahan setelah browser ditutup | Hilang ketika session/tab berakhir |
| Tidak otomatis dikirim ke server | Tidak otomatis dikirim ke server |
| Cocok untuk data lokal sederhana | Cocok untuk data sementara |

---

# Deployment Web

Deployment adalah proses menempatkan aplikasi agar dapat diakses oleh user.

Contoh:

```text
Local Development
       ↓
Git Repository
       ↓
Server / Cloud
       ↓
Domain
       ↓
User
```

Komponen yang umum:

- Domain
- DNS
- Hosting / Server
- Web Server
- Database
- SSL/TLS

---

# Domain, Hosting, dan DNS

```text
Domain
   ↓
DNS
   ↓
IP Server
   ↓
Hosting
   ↓
Web Application
```

### Domain

Nama/alamat website.

### DNS

Mengarahkan domain ke IP atau resource yang sesuai.

### Hosting

Tempat aplikasi dijalankan.

---

# Web Architecture

## Monolithic

Frontend dan backend berada dalam satu aplikasi.

```text
User
 ↓
Web Application
 ├── Frontend
 ├── Backend
 └── Database
```

---

## Client-Server

Client dan server memiliki tanggung jawab berbeda.

```text
Client
 ↓
Server
 ↓
Database
```

---

## API-Based

Frontend berkomunikasi dengan backend melalui API.

```text
React / Mobile App
        ↓
      REST API
        ↓
     Backend
        ↓
     Database
```

---

# Ringkasan Cepat 

| Konsep | Inti |
|----------|----------|
| Internet | Jaringan global |
| Web | Layanan yang berjalan di Internet |
| Client | Meminta layanan |
| Server | Menyediakan layanan |
| Frontend | Tampilan dan interaksi user |
| Backend | Logic dan proses server |
| HTML | Struktur halaman |
| CSS | Tampilan halaman |
| JavaScript | Interaksi dan logika client |
| PHP | Pemrograman server-side |
| HTTP | Komunikasi web |
| HTTPS | HTTP dengan TLS |
| DNS | Domain → IP |
| Hosting | Tempat aplikasi berjalan |
| API | Penghubung antar aplikasi |
| REST API | API berbasis prinsip REST |
| JSON | Format pertukaran data |
| MVC | Model, View, Controller |
| Cookie | Data kecil di browser |
| Session | Menyimpan status sesi |
| Authentication | Verifikasi identitas |
| Authorization | Menentukan hak akses |
| CORS | Aturan akses antar origin |
| XSS | Penyisipan script berbahaya |
| CSRF | Request palsu menggunakan sesi user |
| SQL Injection | Manipulasi query SQL |
| Local Storage | Penyimpanan browser |
| Responsive | Tampilan menyesuaikan layar |

---

# HTTP Method Cheat Sheet

```text
GET
→ Mengambil data

POST
→ Membuat data

PUT
→ Mengganti data

PATCH
→ Mengubah sebagian data

DELETE
→ Menghapus data
```

---

# HTTP Status Code Cheat Sheet

```text
200 → OK
201 → Created
204 → No Content

301 → Moved Permanently
302 → Found

400 → Bad Request
401 → Unauthorized
403 → Forbidden
404 → Not Found
422 → Unprocessable Content

500 → Internal Server Error
502 → Bad Gateway
503 → Service Unavailable
```

---

# Hafalan 10 Detik

```text
HTML
→ Struktur

CSS
→ Tampilan

JavaScript
→ Interaksi

PHP
→ Server-side

HTTP
→ Komunikasi Web

HTTPS
→ HTTP + TLS

DNS
→ Domain → IP

API
→ Penghubung aplikasi

JSON
→ Format pertukaran data

Authentication
→ Siapa kamu?

Authorization
→ Apa yang boleh kamu lakukan?

MVC
→ Model + View + Controller

GET
→ Ambil

POST
→ Buat

PUT
→ Ganti

PATCH
→ Ubah sebagian

DELETE
→ Hapus
```
