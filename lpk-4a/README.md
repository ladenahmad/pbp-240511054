# RESTful API Sederhana dengan Express.js

## Deskripsi Project

Project ini merupakan implementasi RESTful API sederhana menggunakan Node.js dan Express.js. API dibuat untuk mengelola data item melalui operasi CRUD (Create, Read, Update, Delete).

Data disimpan menggunakan array in-memory tanpa menggunakan database.

## Teknologi yang Digunakan

| Teknologi  | Fungsi                                   |
| ---------- | ---------------------------------------- |
| Node.js    | Runtime JavaScript di sisi server        |
| Express.js | Framework untuk membangun REST API       |
| NPM        | Package manager Node.js                  |
| Nodemon    | Menjalankan ulang server secara otomatis |
| Postman    | Menguji endpoint API                     |

## Struktur Project

```text
lpk-4a/
├── node_modules/
├── screenshot/
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Instalasi dan Menjalankan Project

**1. Instalasi Dependencies**

Jalankan perintah berikut pada terminal:

```bash
npm install
```

**2. Menjalankan Server**

```bash
npm run dev
```

**3. Alamat Server**

```text
http://localhost:3000
```

Apabila server berhasil dijalankan, terminal akan menampilkan pesan:

```text
Server berjalan di http://localhost:3000
```

## Dokumentasi Endpoint API

API menyediakan lima endpoint utama sebagai berikut:

| No. | Method | Endpoint         | Fungsi                          |
| --- | ------ | ---------------- | ------------------------------- |
| 1   | GET    | `/api/items`     | Menampilkan semua data          |
| 2   | GET    | `/api/items/:id` | Menampilkan data berdasarkan ID |
| 3   | POST   | `/api/items`     | Menambahkan data baru           |
| 4   | PUT    | `/api/items/:id` | Memperbarui data                |
| 5   | DELETE | `/api/items/:id` | Menghapus data                  |

## Contoh Penggunaan API

### 1. GET – Menampilkan Semua Data

**Endpoint:**

```http
GET http://localhost:3000/api/items
```

**Fungsi:** Menampilkan seluruh data item yang tersimpan.

### 2. GET – Menampilkan Data Berdasarkan ID

**Endpoint:**

```http
GET http://localhost:3000/api/items/1
```

**Fungsi:** Menampilkan satu data item berdasarkan ID.

### 3. POST – Menambahkan Data

**Endpoint:**

```http
POST http://localhost:3000/api/items
```

**Request Body (JSON):**

```json
{
  "nama": "Keyboard",
  "harga": 300000
}
```

**Fungsi:** Menambahkan item baru ke dalam penyimpanan data.

### 4. PUT – Memperbarui Data

**Endpoint:**

```http
PUT http://localhost:3000/api/items/1
```

**Request Body (JSON):**

```json
{
  "harga": 7500000
}
```

**Fungsi:** Memperbarui informasi item berdasarkan ID.

### 5. DELETE – Menghapus Data

**Endpoint:**

```http
DELETE http://localhost:3000/api/items/2
```

**Fungsi:** Menghapus item berdasarkan ID.

## HTTP Status Code

| Status Code               | Keterangan                     |
| ------------------------- | ------------------------------ |
| 200 OK                    | Permintaan berhasil diproses   |
| 201 Created               | Data baru berhasil ditambahkan |
| 400 Bad Request           | Input tidak sesuai             |
| 404 Not Found             | Data tidak ditemukan           |
| 500 Internal Server Error | Terjadi kesalahan pada server  |

## Pengujian API

Pengujian dilakukan menggunakan aplikasi Postman dengan lima jenis request:

1. GET semua data.
2. GET data berdasarkan ID.
3. POST untuk menambahkan data.
4. PUT untuk memperbarui data.
5. DELETE untuk menghapus data.

Seluruh pengujian dilakukan dengan mengakses server melalui `localhost:3000`.

## Kesimpulan

RESTful API berhasil dibangun menggunakan Express.js dengan menerapkan lima endpoint untuk operasi CRUD. Pengujian menggunakan Postman menunjukkan bahwa setiap endpoint dapat menjalankan fungsinya sesuai dengan kebutuhan. Project ini memberikan pemahaman dasar mengenai pengembangan Back-End menggunakan Node.js dan Express.js.
