# Taskflow: Daftar Tugas

Aplikasi daftar tugas dengan database cloud gratis (Supabase). Data tersinkronisasi di berbagai perangkat menggunakan username.

## Fitur

- CRUD lengkap: tambah, edit, hapus, dan ubah status tugas (aktif, proses, selesai)
- Sinkronisasi lintas perangkat menggunakan username yang sama
- Pencarian dan filter real-time berdasarkan status atau tanggal selesai
- Prioritas, kategori, sub-task, dan tugas harian (daily reset)
- Tenggat waktu dengan penanda terlambat
- Ringkasan statistik jumlah tugas
- Export dan import JSON
- Tema terang dan gelap yang dapat diganti
- Tata letak responsif dan navigasi keyboard

## Setup Database (Supabase)

### Langkah 1: Buat Akun Supabase

1. Buka **https://supabase.com** lalu pilih **"Start your project"**.
2. Login dengan GitHub.
3. Klik **"New Project"**.
4. Isi nama project (misal: `taskflow`), atur password, pilih region `Southeast Asia`.
5. Klik **"Create new project"** lalu tunggu hingga selesai.

### Langkah 2: Buat Tabel `todos`

1. Di dashboard Supabase, buka **SQL Editor** (menu kiri).
2. Klik **"New query"**.
3. Tempel SQL berikut lalu klik **"Run"**:

```sql
CREATE TABLE todos (
    id BIGSERIAL PRIMARY KEY,
    username TEXT NOT NULL,
    title TEXT NOT NULL,
    completed BOOLEAN DEFAULT FALSE,
    status TEXT DEFAULT 'active',
    priority TEXT DEFAULT 'medium',
    category TEXT DEFAULT 'personal',
    due_date DATE,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Jika tabel sudah ada tapi belum ada kolom status, jalankan ini:
-- ALTER TABLE todos ADD COLUMN status TEXT DEFAULT 'active';

-- Index untuk query berdasarkan username
CREATE INDEX idx_todos_username ON todos(username);

-- Aktifkan Row Level Security
ALTER TABLE todos ENABLE ROW LEVEL SECURITY;

-- Policy: Semua orang bisa CRUD (menggunakan anon key)
CREATE POLICY "Allow all operations" ON todos
    FOR ALL
    USING (true)
    WITH CHECK (true);
```

### Langkah 3: Ambil URL dan Key

1. Buka **Settings**, lalu **API** (di sidebar kiri).
2. Catat:
   - **Project URL**: `https://xxxxxxx.supabase.co`
   - **anon public key**: `eyJhbGciOiJIUzI1NiIs...`

### Langkah 4: Konfigurasi di Aplikasi

1. Buka aplikasi Taskflow.
2. Jika kredensial belum diisi di kode, modal **Konfigurasi Supabase** akan muncul.
3. Masukkan **URL** dan **Anon Key**.
4. Klik **Simpan konfigurasi**.
5. Masukkan username untuk mulai menggunakan aplikasi.

Gunakan username yang sama di semua perangkat untuk sinkronisasi data.

## Deploy ke GitHub Pages

```bash
git add .
git commit -m "Update Taskflow UI and accessibility"
git push origin main
```

Buka: Settings, Pages, Source: `main`, lalu Save.

Akses di: `https://wahyudi-komite.github.io/todo-list`

## Struktur File

```text
todo-list/
├── index.html   : Halaman utama, login, dan modal
├── style.css    : Styling Quiet Workspace (terang dan gelap)
├── app.js       : Logika aplikasi dan integrasi Supabase
└── README.md    : Dokumentasi
```

## Teknologi

- HTML5, CSS3, dan Vanilla JavaScript
- Supabase (PostgreSQL database)
- Google Fonts (Inter)
- SortableJS v1.15.6 (drag-and-drop urutan tugas)
