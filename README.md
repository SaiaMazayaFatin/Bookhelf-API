# Bookshelf API

API sederhana untuk mengelola koleksi buku menggunakan Hapi.js framework.

## Deskripsi

Bookshelf API adalah RESTful API yang memungkinkan pengguna untuk melakukan operasi CRUD (Create, Read, Update, Delete) pada koleksi buku. API ini dibangun menggunakan Node.js dan Hapi.js framework.

## Fitur

- ✅ Menambahkan buku baru
- ✅ Menampilkan semua buku
- ✅ Menampilkan detail buku berdasarkan ID
- ✅ Mengubah data buku berdasarkan ID
- ✅ Menghapus buku berdasarkan ID
- ✅ Validasi input data
- ✅ CORS enabled

## Teknologi yang Digunakan

- **Node.js** - JavaScript runtime
- **Hapi.js** - Web framework
- **Nanoid** - ID generator
- **Nodemon** - Development tool untuk auto-reload

## Instalasi

1. Clone repository ini
```bash
git clone <repository-url>
cd Bookshelf-API
```

2. Install dependencies
```bash
npm install
```

## Cara Menjalankan

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

Server akan berjalan di `http://localhost:9000`

## API Endpoints

### 1. Menambahkan Buku
**Endpoint:** `POST /books`

**Request Body:**
```json
{
  "name": "string (required)",
  "year": "number",
  "author": "string",
  "summary": "string",
  "publisher": "string",
  "pageCount": "number",
  "readPage": "number",
  "reading": "boolean"
}
```

**Response Success (201):**
```json
{
  "status": "success",
  "message": "Buku berhasil ditambahkan",
  "data": {
    "bookId": "string"
  }
}
```

**Response Fail (400):**
```json
{
  "status": "fail",
  "message": "Gagal menambahkan buku. Mohon isi nama buku"
}
```
atau
```json
{
  "status": "fail",
  "message": "Gagal menambahkan buku. readPage tidak boleh lebih besar dari pageCount"
}
```

### 2. Menampilkan Semua Buku
**Endpoint:** `GET /books`

**Response Success (200):**
```json
{
  "status": "success",
  "data": {
    "books": [
      {
        "id": "string",
        "name": "string",
        "publisher": "string"
      }
    ]
  }
}
```

### 3. Menampilkan Detail Buku
**Endpoint:** `GET /books/{id}`

**Response Success (200):**
```json
{
  "status": "success",
  "data": {
    "book": {
      "id": "string",
      "name": "string",
      "year": "number",
      "author": "string",
      "summary": "string",
      "publisher": "string",
      "pageCount": "number",
      "readPage": "number",
      "finished": "boolean",
      "reading": "boolean",
      "insertedAt": "string",
      "updatedAt": "string"
    }
  }
}
```

**Response Fail (404):**
```json
{
  "status": "fail",
  "message": "Buku tidak ditemukan"
}
```

### 4. Mengubah Data Buku
**Endpoint:** `PUT /books/{id}`

**Request Body:**
```json
{
  "name": "string (required)",
  "year": "number",
  "author": "string",
  "summary": "string",
  "publisher": "string",
  "pageCount": "number",
  "readPage": "number",
  "reading": "boolean"
}
```

**Response Success (200):**
```json
{
  "status": "success",
  "message": "Buku berhasil diperbarui",
  "data": {
    "bookId": "string"
  }
}
```

**Response Fail (400):**
```json
{
  "status": "fail",
  "message": "Gagal memperbarui buku. Mohon isi nama buku"
}
```
atau
```json
{
  "status": "fail",
  "message": "Gagal memperbarui buku. readPage tidak boleh lebih besar dari pageCount"
}
```

**Response Fail (404):**
```json
{
  "status": "fail",
  "message": "Buku tidak ditemukan"
}
```

### 5. Menghapus Buku
**Endpoint:** `DELETE /books/{id}`

**Response Success (200):**
```json
{
  "status": "success",
  "message": "Buku berhasil dihapus"
}
```

**Response Fail (404):**
```json
{
  "status": "fail",
  "message": "Buku gagal dihapus. Id tidak ditemukan"
}
```

## Struktur Project

```
Bookshelf-API/
├── src/
│   ├── books.js       # Data storage (array)
│   ├── handler.js     # Request handlers
│   ├── routes.js      # Route definitions
│   └── server.js      # Server configuration
├── package.json
├── .gitignore
└── README.md
```

## Validasi

### Validasi Menambahkan Buku
- `name` wajib diisi
- `readPage` tidak boleh lebih besar dari `pageCount`

### Validasi Mengubah Buku
- `name` wajib diisi
- `readPage` tidak boleh lebih besar dari `pageCount`

## Properti Otomatis

Beberapa properti akan dibuat otomatis oleh sistem:
- `id` - Generated menggunakan nanoid
- `finished` - `true` jika `readPage` === `pageCount`, selain itu `false`
- `insertedAt` - Timestamp saat buku ditambahkan
- `updatedAt` - Timestamp saat buku terakhir diupdate

## Testing

Anda dapat menggunakan tools seperti:
- **Postman** - untuk testing manual
- **cURL** - untuk testing via command line
- **REST Client VS Code Extension** - untuk testing dalam VS Code

### Contoh Request dengan cURL

#### Menambahkan Buku
```bash
curl -X POST http://localhost:9000/books -H "Content-Type: application/json" -d "{\"name\":\"Buku Test\",\"year\":2024,\"author\":\"Penulis Test\",\"summary\":\"Summary test\",\"publisher\":\"Publisher Test\",\"pageCount\":100,\"readPage\":50,\"reading\":true}"
```

#### Mendapatkan Semua Buku
```bash
curl http://localhost:9000/books
```

#### Mendapatkan Buku by ID
```bash
curl http://localhost:9000/books/{bookId}
```

#### Update Buku
```bash
curl -X PUT http://localhost:9000/books/{bookId} -H "Content-Type: application/json" -d "{\"name\":\"Buku Updated\",\"year\":2024,\"author\":\"Penulis Updated\",\"summary\":\"Summary updated\",\"publisher\":\"Publisher Updated\",\"pageCount\":100,\"readPage\":100,\"reading\":false}"
```

#### Hapus Buku
```bash
curl -X DELETE http://localhost:9000/books/{bookId}
```

## Catatan Penting

⚠️ **Perbaikan yang Diperlukan:**

1. **Import nanoid**: Di `handler.js`, import nanoid perlu diperbaiki:
   ```javascript
   // Dari:
   const nanoid = require('nanoid');
   
   // Menjadi:
   const { nanoid } = require('nanoid');
   ```

2. **Register Routes**: Di `server.js`, routes belum di-register:
   ```javascript
   const routes = require('./routes');
   server.route(routes);
   ```

3. **Update finished property**: Di `editBookByIdHandler`, properti `finished` perlu di-recalculate saat update.

## Lisensi

ISC

## Kontribusi

Silakan buat pull request atau buka issue untuk perbaikan dan saran.

## Author

Your Name
