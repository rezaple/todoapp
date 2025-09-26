# Todo App - Full Stack Application

Todo application yang dibangun dengan React + Vite untuk frontend dan Express.js + PostgreSQL untuk backend.

## 📋 Daftar Isi

- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Proyek](#struktur-proyek)
- [Setup Project](#setup-project)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)

## Teknologi yang Digunakan

### Frontend (todoappfe)
- **React** - Library JavaScript untuk UI
- **Vite** - Build tool yang cepat untuk development
- **Axios** - HTTP client dengan interceptor setup

### Backend (todoappbe)
- **Express.js** - Web framework untuk Node.js
- **PostgreSQL** - Database relational
- **Sequelize** - ORM untuk PostgreSQL
- **JSON Web Token (JWT)** - Untuk autentikasi dan autorisasi

## 📁 Struktur Proyek

```
todo-app/
├── todoappfe/                 # Frontend React + Vite
│   ├── src/
│   │   ├── components/        # Komponen React reusable
│   │   ├── config/            # Konfigurasi aplikasi
│   │   ├── pages/             # Halaman-halaman utama
│   │   ├── utils/             # file utilitas, untuk sekarang hanya ada Axios interceptor
│   │   ├── Home.jsx           # Halaman utama
│   │   ├── index.css          
│   │   ├── main.jsx          
│   ├── .env.example           # Template environment variables
│   └── package.json
│
├── todoappbe/                # Backend Express.js
|   ├──src
│   │  ├── config/               # Konfigurasi database & app
│   │  ├── controllers/          # Logic bisnis aplikasi
│   │  ├── middleware/           # Custom middleware
│   │  ├── migrations/           # Database migrations
│   │  ├── models/               # Model Sequelize
│   │  ├── routes/               # API routes
│   │  ├── validations/          # Request validations
│   ├── .env.example             # Environment variables (create this)
│   ├── package.json
|   └── .sequelizerc
├── package.json              # Root package.json untuk menjalankan kedua app
└── README.md
```

## ⚙️ Setup Project

### Prerequisites

Pastikan Anda telah menginstall:
- **Node.js** (v16 atau lebih tinggi)
- **PostgreSQL** (v12 atau lebih tinggi)
- **npm** atau **yarn**

### 1. Clone Repository

```bash
git clone https://github.com/rezaple/todoapp.git
cd todoapp
```

### 2. Setup Backend (todoappbe)

#### a. Navigate ke folder backend
```bash
cd todoappbe
```

#### b. Install dependencies
```bash
npm install
```

#### c. Setup Database
Buat database PostgreSQL baru:
```sql
-- Login ke PostgreSQL
psql -U postgres

-- Buat database
CREATE DATABASE todoapp;
```

#### d. Setup Environment Variables
Buat file `.env` di folder `todoappbe`:
```env

APP_NAME="todoappbe"
NODE_ENV="development"
PORT=3000
JWT_SECRET_KEY=

# Database Configuration
DB_USERNAME=""
DB_PASSWORD=""
DB_NAME=""
DB_HOST="localhost"
DB_CONNECTION="postgres"

# Database Configuration for Testing
DB_TEST_USERNAME=""
DB_TEST_PASSWORD=""
DB_TEST_NAME=""
DB_TEST_HOST="localhost"
DB_TEST_CONNECTION="postgres"
```

#### e. Jalankan Migrations
```bash
# Jalankan semua migrations
npx sequelize-cli db:migrate
```

### 3. Setup Frontend (todoappfe)

#### a. Navigate ke folder frontend
```bash
cd ../todoappfe
```

#### b. Install dependencies
```bash
npm install
```

#### c. Setup Environment Variables
Salin `.env.example` menjadi `.env`:
```bash
cp .env.example .env
```

Edit file `.env` sesuai kebutuhan:
```env
VITE_APP_API_URL="http://localhost:3000/api"
VITE_APP_PORT="5173"
```

## Menjalankan Aplikasi

### Quick Start (Recommended)

Proyek ini sudah dilengkapi dengan `package.json` di root folder untuk menjalankan kedua aplikasi sekaligus menggunakan `npm-run-all`.

#### 1. Install semua dependencies:
```bash
# Di root folder
npm run install
```

#### 2. Jalankan kedua aplikasi bersamaan:
```bash
# Di root folder
npm run dev
```

Aplikasi akan berjalan di:
- **Backend**: `http://localhost:3000`
- **Frontend**: `http://localhost:5173`

### Root Package.json

File `package.json` di root folder sudah tersedia dengan konfigurasi, bisa disesuaikan dengan kebutuhan:

```json
{
  "name": "fullstack-app",
  "version": "1.0.0",
  "scripts": {
    "dev": "npm-run-all --parallel dev:server dev:client",
    "dev:server": "cd todoappbe && npm run dev",
    "dev:client": "cd todoappfe && npm run dev",
    "install:server": "cd todoappbe && npm install",
    "install:client": "cd todoappfe && npm install",
    "install:all": "npm-run-all --parallel install:server install:client",
    "build": "cd todoappfe && npm run build"
  },
  "devDependencies": {
    "npm-run-all": "^4.1.5"
  }
}
```

### Available Scripts (Root Level)

```bash
# Install dependencies untuk backend saja
npm run install:server

# Install dependencies untuk frontend saja
npm run install:client

# Install semua dependencies sekaligus (parallel)
npm run install:all

# Jalankan backend saja
npm run dev:server

# Jalankan frontend saja
npm run dev:client

# Jalankan kedua aplikasi bersamaan (parallel)
npm run dev

# Build frontend untuk production
npm run build
```

### Opsi Alternatif: Jalankan Secara Manual

Jika ingin menjalankan secara terpisah:

#### Terminal 1 - Backend:
```bash
cd todoappbe
npm run dev
```

#### Terminal 2 - Frontend:
```bash
cd todoappfe
npm run dev
```

## API Documentation

### Authentication Endpoints
```
POST /api/auth/register    # Registrasi user baru
POST /api/auth/login       # Login user
POST /api/auth/verify      # Cek apakah token masih berlaku
```

### Todo Endpoints
```
GET    /api/todos                       # Ambil semua todos
POST   /api/todos                       # Buat todo baru
GET    /api/todos/:id                   # Ambil todo berdasarkan ID
PUT    /api/todos/:id                   # Update todo
DELETE /api/todos/:id                   # Hapus todo
POST   /api/todos/:id/chang-status      # Update status todo
```


## Development Commands


### Backend Commands
```bash
cd todoappbe

# Jalankan migrations
npx sequelize-cli db:migrate

# Development mode dengan auto-reload
npm run dev

# Production mode
npm start
```

### Frontend Commands
```bash
cd todoappfe

# Development server
npm run dev

# Build untuk production
npm run build
```