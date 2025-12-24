# Dokumentasi Teknikal - Job Position Management API

## Table of Contents

- [Introduction](#introduction)
- [Architecture](#architecture)
  - [Struktur Folder](#struktur-folder)
  - [Request Flow](#request-flow)
- [API Documentation](#api-documentation)
  - [Create Job Position](#1-create-job-position)
  - [Get All Job Positions](#2-get-all-job-positions)
  - [Get Job Position by ID](#3-get-job-position-by-id)
  - [Update Job Position](#4-update-job-position)
  - [Delete Job Position](#5-delete-job-position)
- [Database Schema](#database-schema)
  - [Tabel JobPositions](#1-tabel-jobpositions)
  - [Tabel JobPosition_Requirements](#2-tabel-jobposition_requirements)
  - [Relasi Antar Tabel](#relasi-antar-tabel)
  - [Entity Relationship Diagram](#entity-relationship-diagram)

---

## Introduction

**Job Position Management API** adalah sistem backend REST API yang dibangun untuk mengelola data posisi pekerjaan (job position) dalam sebuah organisasi. Sistem ini memungkinkan pengelolaan informasi lengkap mengenai posisi jabatan, termasuk deskripsi, persyaratan, level jabatan, divisi, dan atasan langsung.

### Tujuan Sistem

- Menyediakan CRUD (Create, Read, Update, Delete) untuk data posisi pekerjaan
- Mengelola relasi antar posisi jabatan dengan divisi, level jabatan, dan atasan
- Menyimpan persyaratan khusus untuk setiap posisi (pendidikan, masa kerja, performa)
- Mendukung struktur organisasi yang kompleks dengan hierarki jabatan

### Teknologi Utama

- **Runtime**: Node.js
- **Framework**: Express.js
- **ORM**: Sequelize
- **Database**: PostgreSQL
- **Data Format**: JSON/JSONB

---

## Architecture

### Struktur Folder

Proyek ini mengikuti arsitektur **layered architecture** dengan pemisahan tanggung jawab yang jelas:

```
itdevintern_test/
├── controllers/          # Business logic dan request handling
├── routes/              # Definisi endpoint API
├── models/              # Sequelize models (schema definition)
├── repositories/        # Data access layer
└── migrations/          # Database migration files
```

#### Penjelasan Setiap Folder:

**1. `routes/`**

- Mendefinisikan endpoint API dan HTTP methods
- Menghubungkan URL path dengan controller functions
- Menerapkan middleware untuk autentikasi/validasi

**2. `controllers/`**

- Menghandle request dari client
- Berisi business logic aplikasi
- Melakukan validasi data
- Mengembalikan response ke client

**3. `repositories/`**

- Layer abstraksi untuk akses database
- Menyediakan fungsi-fungsi query yang reusable
- Memisahkan logic database dari business logic

**4. `models/`**

- Mendefinisikan struktur tabel database menggunakan Sequelize
- Mendefinisikan relasi antar tabel
- Menentukan validasi dan constraint

**5. `migrations/`**

- File-file untuk version control database schema
- Memungkinkan rollback perubahan database
- Mendokumentasikan evolusi struktur database

### Request Flow

Alur request dalam aplikasi ini mengikuti pattern berikut:

```
Client Request
    ↓
[Route Layer]
    ↓ (routing ke controller)
[Controller Layer]
    ↓ (business logic)
[Repository/Model Layer]
    ↓ (query database)
[PostgreSQL Database]
    ↓ (return data)
[Controller Layer]
    ↓ (format response)
Client Response
```

**Penjelasan Detail:**

1. **Client** mengirim HTTP request ke endpoint tertentu
2. **Route** menerima request dan meneruskan ke controller yang sesuai
3. **Controller** memproses request:
   - Validasi input
   - Memanggil repository/model untuk operasi database
   - Menangani error
4. **Repository/Model** melakukan query ke database
5. **Database** mengembalikan hasil query
6. **Controller** memformat response dan mengirim kembali ke client

---

## API Documentation

Base URL untuk semua endpoint Job Position: `/settings/jobposition`

### 1. Create Job Position

Membuat posisi pekerjaan baru beserta deskripsi dan persyaratannya.

**Endpoint:**

```
POST /settings/jobposition
```

**Request Body:**

```json
{
  "title": "Senior Software Engineer",
  "joblevel_id": 3,
  "division_id": 2,
  "superior_id": 5,
  "purpose": "Memimpin pengembangan aplikasi backend dan mentoring junior developer",
  "requirements": [
    "Minimal S1 Teknik Informatika",
    "Pengalaman 5+ tahun di backend development",
    "Menguasai Node.js dan PostgreSQL"
  ],
  "descriptions": [
    "Merancang dan mengembangkan REST API",
    "Melakukan code review",
    "Mentoring tim developer junior"
  ]
}
```

**Response Success (201):**

```json
{
  "status": true,
  "message": "Success create a new Job Position and its Description",
  "data": {
    "id": 15,
    "title": "Senior Software Engineer",
    "descriptions": [
      "Merancang dan mengembangkan REST API",
      "Melakukan code review",
      "Mentoring tim developer junior"
    ],
    "createdAt": "2024-12-24T01:30:00.000Z",
    "updatedAt": "2024-12-24T01:30:00.000Z"
  }
}
```

**Response Error (400):**

```json
{
  "status": false,
  "message": "Job Title already exists. Consider editing the the job or use another name."
}
```

**Logic Khusus:**

- Sistem melakukan pengecekan duplikasi berdasarkan `title`
- Jika title sudah ada, request akan ditolak dengan error 400

---

### 2. Get All Job Positions

Mengambil semua data posisi pekerjaan beserta relasi lengkapnya.

**Endpoint:**

```
GET /settings/jobposition
```

**Request Body:** Tidak ada

**Response Success (200):**

```json
{
  "status": true,
  "message": "success find all data",
  "data": [
    {
      "id": 15,
      "title": "Senior Software Engineer",
      "joblevel_id": 3,
      "joblevel_name": "Senior Level",
      "division_id": 2,
      "division_name": "Engineering",
      "superior_id": 5,
      "superior_name": "John Doe",
      "purpose": "Memimpin pengembangan aplikasi backend dan mentoring junior developer",
      "requirements": [
        "Minimal S1 Teknik Informatika",
        "Pengalaman 5+ tahun di backend development"
      ],
      "descriptions": [
        "Merancang dan mengembangkan REST API",
        "Melakukan code review"
      ],
      "careerForm": [
        {
          "id": 1,
          "jobposition_id": 15,
          "education": "S1 Teknik Informatika",
          "length_service": 5,
          "performance": "Excellent"
        }
      ],
      "createdAt": "2024-12-24T01:30:00.000Z",
      "updatedAt": "2024-12-24T01:30:00.000Z"
    }
  ]
}
```

**Logic Khusus:**

- Data diurutkan berdasarkan `job_level.id` secara ascending
- Menyertakan relasi dengan tabel:
  - `Division` (divisi)
  - `JobLevel` (level jabatan)
  - `User` (atasan)
  - `JobPosition_Requirement` (persyaratan karir)

---

### 3. Get Job Position by ID

Mengambil detail satu posisi pekerjaan berdasarkan ID.

**Endpoint:**

```
GET /settings/jobposition/:id
```

**URL Parameters:**

- `id` (integer, required) - ID posisi pekerjaan

**Request Body:** Tidak ada

**Response Success (200):**

```json
{
  "status": true,
  "message": "success find data",
  "data": {
    "id": 15,
    "title": "Senior Software Engineer",
    "joblevel_id": 3,
    "joblevel_name": "Senior Level",
    "division_id": 2,
    "division_name": "Engineering",
    "superior_id": 5,
    "superior_name": "John Doe",
    "purpose": "Memimpin pengembangan aplikasi backend dan mentoring junior developer",
    "requirements": [
      "Minimal S1 Teknik Informatika",
      "Pengalaman 5+ tahun di backend development"
    ],
    "descriptions": [
      "Merancang dan mengembangkan REST API",
      "Melakukan code review"
    ],
    "careerForm": [
      {
        "id": 1,
        "jobposition_id": 15,
        "education": "S1 Teknik Informatika",
        "length_service": 5,
        "performance": "Excellent"
      }
    ]
  }
}
```

**Logic Khusus:**

- Menyertakan semua relasi (Division, JobLevel, User, JobPosition_Requirement)
- Response tidak menyertakan `createdAt` dan `updatedAt`

---

### 4. Update Job Position

Mengupdate data posisi pekerjaan dan persyaratan karirnya.

**Endpoint:**

```
PUT /settings/jobposition/:id
```

**URL Parameters:**

- `id` (integer, required) - ID posisi pekerjaan yang akan diupdate

**Request Body:**

```json
{
  "title": "Lead Software Engineer",
  "joblevel_id": 4,
  "division_id": 2,
  "superior_id": 5,
  "purpose": "Memimpin tim engineering dan strategic planning",
  "requirements": [
    "Minimal S1 Teknik Informatika",
    "Pengalaman 7+ tahun di software development"
  ],
  "descriptions": [
    "Merancang arsitektur sistem",
    "Memimpin tim developer",
    "Strategic planning teknologi"
  ],
  "careerForm": {
    "education": "S1 Teknik Informatika",
    "length_service": 7,
    "performance": "Outstanding"
  }
}
```

**Response Success (200):**

```json
{
  "status": true,
  "message": "Success update Jobdesc",
  "data": [1]
}
```

**Logic Khusus:**

1. **Update JobPosition**: Mengupdate data utama posisi pekerjaan
2. **Handle JobPosition_Requirement**:
   - Jika `careerForm` belum ada: **CREATE** data baru dengan transaction
   - Jika `careerForm` sudah ada: **UPDATE** data yang existing
3. Menggunakan repository pattern untuk operasi JobPosition_Requirement
4. Transaction digunakan saat create untuk menjaga data consistency

---

### 5. Delete Job Position

Menghapus posisi pekerjaan berdasarkan ID.

**Endpoint:**

```
DELETE /settings/jobposition
```

**Request Body:**

```json
{
  "id": 15
}
```

**Response Success (200):**

```json
{
  "status": true,
  "message": "success delete job position",
  "data": 1
}
```

**Response Error (204):**

```json
{
  "status": false,
  "message": "id job position not found"
}
```

**Logic Khusus:**

- Menggunakan soft delete atau hard delete (tergantung konfigurasi Sequelize)
- Mengembalikan jumlah record yang terhapus (1 jika sukses)
- Cascade delete akan menghapus relasi terkait (JobPosition_Requirement)

---

## Database Schema

### 1. Tabel JobPositions

Tabel utama yang menyimpan informasi posisi pekerjaan dalam organisasi.

| Kolom          | Tipe Data | Constraint                  | Deskripsi                                  |
| -------------- | --------- | --------------------------- | ------------------------------------------ |
| `id`           | INTEGER   | PRIMARY KEY, AUTO_INCREMENT | ID unik posisi pekerjaan                   |
| `title`        | STRING    | UNIQUE                      | Nama/judul posisi pekerjaan                |
| `joblevel_id`  | INTEGER   | FOREIGN KEY                 | Referensi ke tabel JobLevels               |
| `division_id`  | INTEGER   | FOREIGN KEY                 | Referensi ke tabel Divisions               |
| `superior_id`  | INTEGER   | FOREIGN KEY, NULLABLE       | Referensi ke tabel Users (atasan langsung) |
| `purpose`      | STRING    | -                           | Tujuan/purpose dari posisi ini             |
| `requirements` | JSONB     | DEFAULT []                  | Array persyaratan dalam format JSON        |
| `descriptions` | JSONB     | DEFAULT []                  | Array deskripsi tugas dalam format JSON    |
| `createdAt`    | DATE      | NOT NULL                    | Timestamp pembuatan record                 |
| `updatedAt`    | DATE      | NOT NULL                    | Timestamp update terakhir                  |

**Penjelasan Kolom:**

- **title**: Nama posisi yang unik, contoh: "Senior Software Engineer"
- **joblevel_id**: Menentukan level/tingkat jabatan (Junior, Senior, Lead, dll)
- **division_id**: Menentukan divisi tempat posisi ini berada
- **superior_id**: ID user yang menjadi atasan langsung, bisa NULL untuk posisi tertinggi
- **purpose**: Penjelasan singkat tujuan posisi ini dalam organisasi
- **requirements**: Array berisi persyaratan umum (pendidikan, skill, dll) dalam format JSONB
- **descriptions**: Array berisi deskripsi tugas dan tanggung jawab dalam format JSONB

**Catatan Migrasi:**

- Kolom `requirements` dan `descriptions` awalnya menggunakan tipe `ARRAY(STRING)`
- Diubah menjadi `JSONB` melalui migration `change-jobposition-array.js` untuk fleksibilitas lebih tinggi

---

### 2. Tabel JobPosition_Requirements

Tabel yang menyimpan persyaratan spesifik untuk pengembangan karir pada setiap posisi.

| Kolom            | Tipe Data | Constraint                  | Deskripsi                                     |
| ---------------- | --------- | --------------------------- | --------------------------------------------- |
| `id`             | INTEGER   | PRIMARY KEY, AUTO_INCREMENT | ID unik requirement                           |
| `jobposition_id` | INTEGER   | FOREIGN KEY, NOT NULL       | Referensi ke tabel JobPositions               |
| `education`      | STRING    | -                           | Persyaratan pendidikan minimal                |
| `length_service` | INTEGER   | -                           | Lama masa kerja yang dibutuhkan (dalam tahun) |
| `performance`    | STRING    | -                           | Level performa yang diharapkan                |
| `createdAt`      | DATE      | NOT NULL                    | Timestamp pembuatan record                    |
| `updatedAt`      | DATE      | NOT NULL                    | Timestamp update terakhir                     |

**Penjelasan Kolom:**

- **jobposition_id**: Foreign key yang menghubungkan dengan tabel JobPositions
- **education**: Persyaratan pendidikan, contoh: "S1 Teknik Informatika"
- **length_service**: Minimal masa kerja dalam tahun, contoh: 5 (berarti 5 tahun)
- **performance**: Standar performa yang diharapkan, contoh: "Excellent", "Outstanding"

**Use Case:**
Tabel ini digunakan untuk mendefinisikan kriteria promosi atau persyaratan untuk menduduki posisi tertentu. Misalnya, untuk menjadi "Senior Software Engineer", seseorang harus memiliki pendidikan S1, masa kerja minimal 5 tahun, dan performa "Excellent".

---

### Relasi Antar Tabel

#### JobPositions → JobPosition_Requirements

- **Tipe**: One-to-Many (1:N)
- **Foreign Key**: `jobposition_id` di tabel JobPosition_Requirements
- **Cascade**: ON UPDATE CASCADE, ON DELETE CASCADE
- **Asosiasi Sequelize**:
  - JobPosition `hasMany` JobPosition_Requirement (alias: `jobposition_req`)
  - JobPosition_Requirement `belongsTo` JobPosition (alias: `jobposition`)

#### JobPositions → Divisions

- **Tipe**: Many-to-One (N:1)
- **Foreign Key**: `division_id` di tabel JobPositions
- **Asosiasi Sequelize**: JobPosition `belongsTo` Division (alias: `division`)

#### JobPositions → JobLevels

- **Tipe**: Many-to-One (N:1)
- **Foreign Key**: `joblevel_id` di tabel JobPositions
- **Asosiasi Sequelize**: JobPosition `belongsTo` JobLevel (alias: `job_level`)

#### JobPositions → Users (Superior)

- **Tipe**: Many-to-One (N:1)
- **Foreign Key**: `superior_id` di tabel JobPositions
- **Asosiasi Sequelize**: JobPosition `belongsTo` User (alias: `superior`)

#### JobPositions → Users (Employees)

- **Tipe**: One-to-Many (1:N)
- **Foreign Key**: `jobposition_id` di tabel Users
- **Asosiasi Sequelize**: JobPosition `hasMany` User (alias: `jobposition`)

#### JobPositions → NumberCodes

- **Tipe**: One-to-Many (1:N)
- **Foreign Key**: `jobposition_id` di tabel NumberCodes
- **Asosiasi Sequelize**: JobPosition `hasMany` NumberCode (alias: `numbercode`)

#### JobPositions → NumberRequests

- **Tipe**: One-to-Many (1:N)
- **Foreign Key**: `signer_id` di tabel NumberRequests
- **Asosiasi Sequelize**: JobPosition `hasMany` NumberRequest (alias: `assigned_number_request`)

#### JobPositions → GroupMatrix_Members

- **Tipe**: One-to-Many (1:N)
- **Foreign Key**: `job_position_id` di tabel GroupMatrix_Members
- **Asosiasi Sequelize**: JobPosition `hasMany` GroupMatrix_Member (alias: `competency`)

---

### Entity Relationship Diagram

![ERD](./docs/erd.png)

**Diagram ERD** menunjukkan relasi antar tabel dalam sistem Job Position Management. Tabel `JobPositions` menjadi tabel sentral yang berelasi dengan berbagai tabel lain untuk membentuk struktur organisasi yang lengkap.

---

## Kesimpulan

Sistem Job Position Management API ini menyediakan solusi komprehensif untuk mengelola struktur organisasi dan posisi pekerjaan. Dengan arsitektur yang terstruktur dan pemisahan tanggung jawab yang jelas, sistem ini mudah untuk di-maintain dan dikembangkan lebih lanjut.

### Fitur Utama:

✅ CRUD lengkap untuk Job Position  
✅ Manajemen persyaratan karir (Career Requirements)  
✅ Relasi kompleks dengan divisi, level jabatan, dan atasan  
✅ Validasi duplikasi title  
✅ Support untuk JSONB data type (fleksibel)  
✅ Transaction handling untuk data consistency

---

**Dokumentasi ini dibuat berdasarkan analisis kode yang ada pada tanggal 24 Desember 2024**
