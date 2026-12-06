# Integrasi API dengan MongoDB Atlas

## 1. Deskripsi Proyek

Proyek ini merupakan hasil praktikum LKP-4B dengan materi **Integrasi Database MongoDB**. Aplikasi dibangun menggunakan Node.js dan Express.js sebagai backend, MongoDB Atlas sebagai database, serta Mongoose sebagai ODM (Object Data Modeling) untuk menghubungkan aplikasi dengan database.

Aplikasi menyediakan REST API untuk mengelola data barang melalui operasi CRUD (Create, Read, Update, Delete).

## 2. Teknologi yang Digunakan

| No. | Teknologi     | Keterangan                                     |
| --- | ------------- | ---------------------------------------------- |
| 1   | Node.js       | Runtime JavaScript untuk menjalankan backend   |
| 2   | Express.js    | Framework untuk membangun server dan REST API  |
| 3   | MongoDB Atlas | Database NoSQL berbasis cloud                  |
| 4   | Mongoose      | ODM untuk menghubungkan Node.js dengan MongoDB |
| 5   | Dotenv        | Mengelola konfigurasi melalui file `.env`      |
| 6   | Nodemon       | Menjalankan ulang server secara otomatis       |
| 7   | Postman       | Menguji endpoint REST API                      |
| 8   | Git           | Mengelola versi kode program                   |
| 9   | GitHub        | Menyimpan repository proyek secara online      |

## 3. Struktur Folder

```text
lpk-4b/
│
├── models/
│   └── Item.js
│
├── routes/
│   └── items.js
│
├── screenshot/
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

**Keterangan:**

- `models/Item.js` : Mendefinisikan schema dan model data barang.
- `routes/items.js` : Mengatur endpoint REST API untuk operasi CRUD.
- `.env` : Menyimpan konfigurasi database dan port server.
- `.gitignore` : Mengabaikan file atau folder yang tidak perlu diunggah ke GitHub.
- `package.json` : Menyimpan informasi proyek dan daftar dependensi.
- `server.js` : File utama untuk menjalankan server Express.js.
- `README.md` : Dokumentasi proyek.

## 4. Persyaratan Instalasi

Sebelum menjalankan proyek, pastikan perangkat telah memiliki:

- Node.js dan NPM.
- Visual Studio Code.
- Akun MongoDB Atlas.
- Postman atau Postman Extension.
- Git.

## 5. Instalasi Proyek

Clone repository GitHub atau buka folder proyek melalui Visual Studio Code. Kemudian, buka terminal dan masuk ke direktori proyek:

```bash
cd lpk-4b
```

Instal seluruh dependensi yang dibutuhkan:

```bash
npm install
```

Jika dependensi belum tersedia di dalam proyek, instal menggunakan perintah berikut:

```bash
npm install express mongoose dotenv
npm install --save-dev nodemon
```

## 6. Konfigurasi Database

Buat file `.env` pada direktori utama proyek dan masukkan konfigurasi berikut:

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/pbp_db
PORT=3000
```

Ganti bagian connection string dengan URI MongoDB Atlas milik masing-masing. Pastikan database user dan pengaturan Network Access telah dikonfigurasi agar aplikasi dapat terhubung ke MongoDB Atlas.

**Catatan:** File `.env` berisi informasi koneksi database sehingga tidak boleh diunggah ke repository GitHub.

## 7. Menjalankan Aplikasi

Jalankan aplikasi melalui terminal Visual Studio Code dengan langkah-langkah berikut:

Pilih menu Terminal → New Terminal.

Pada pilihan jenis terminal, pilih Command Prompt (CMD).

Masuk ke direktori proyek dengan mengetik perintah:

```bash
cd lpk-4b
```

Jalankan server menggunakan perintah:

```bash
npm run dev
```

Jika koneksi berhasil, terminal akan menampilkan pesan:

```text
MongoDB terhubung
Server berjalan di http://localhost:3000
```

## 8. Endpoint REST API

Endpoint berikut digunakan untuk mengelola data barang.

| No. | Metode | Endpoint         | Fungsi                          |
| --- | ------ | ---------------- | ------------------------------- |
| 1   | GET    | `/api/items`     | Menampilkan seluruh data barang |
| 2   | POST   | `/api/items`     | Menambahkan data barang         |
| 3   | GET    | `/api/items/:id` | Menampilkan data berdasarkan ID |
| 4   | PUT    | `/api/items/:id` | Mengubah data berdasarkan ID    |
| 5   | DELETE | `/api/items/:id` | Menghapus data berdasarkan ID   |

## 9. Contoh Data Barang

Data berikut digunakan untuk pengujian API:

```json
[
  {
    "nama": "Laptop ASUS",
    "harga": 8500000,
    "kategori": "Elektronik"
  },
  {
    "nama": "Mouse Logitech",
    "harga": 250000,
    "kategori": "Aksesoris Komputer"
  },
  {
    "nama": "Keyboard Mechanical",
    "harga": 650000,
    "kategori": "Aksesoris Komputer"
  },
  {
    "nama": "Monitor Samsung",
    "harga": 2200000,
    "kategori": "Elektronik"
  },
  {
    "nama": "Headset Razer",
    "harga": 1200000,
    "kategori": "Aksesoris Komputer"
  },
  {
    "nama": "Flashdisk Kingston",
    "harga": 100000,
    "kategori": "Penyimpanan"
  }
]
```

## 10. Pengujian API

Pengujian dilakukan menggunakan Postman dengan langkah berikut:

1. Jalankan server Express.js.
2. Buka Postman.
3. Masukkan endpoint sesuai metode HTTP yang akan diuji.
4. Untuk POST dan PUT, pilih Body → raw → JSON.
5. Klik Send untuk mengirim permintaan.
6. Periksa status respons dan data JSON yang ditampilkan.

Pengujian meliputi GET All, POST, GET by ID, PUT, dan DELETE.

## 11. Hasil Praktikum

Berdasarkan pengujian yang dilakukan, aplikasi berhasil menjalankan operasi CRUD menggunakan REST API. Data barang dapat ditambahkan, ditampilkan, diperbarui, dan dihapus melalui endpoint yang telah dibuat. Koneksi aplikasi dengan MongoDB Atlas juga berhasil dilakukan menggunakan Mongoose.
