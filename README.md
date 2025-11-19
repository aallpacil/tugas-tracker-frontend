# Tugas Tracker – Frontend

Proyek ini adalah aplikasi **task tracker** sederhana yang digunakan untuk mencatat, mengelola, dan melacak tugas.

Frontend dibuat menggunakan **React + Vite** sesuai ketentuan Checkpoint 1 (CP1).  
Pada tahap ini, aplikasi belum memiliki fitur, karena CP1 hanya mewajibkan saya untuk inisialisasi proyek & struktur folder.

# Struktur Folder Frontend

tugas-tracker-frontend/
│
├── public/
│   └── vite.svg             # Logo default Vite
│
├── src/
│   ├── assets/              # Asset (gambar, ikon, dll)
│   ├── App.jsx              # Komponen utama aplikasi
│   ├── App.css              # Style untuk App.jsx
│   ├── main.jsx             # Entry point React
│   └── index.css            # Global CSS
│
├── index.html               # HTML utama aplikasi
├── package.json             # Daftar dependencies & scripts
├── vite.config.js           # Konfigurasi Vite
└── README.md                # Dokumentasi proyek

# Penjelasan Setiap Folder dan File

### **`public/`**
Berisi file statis yang dapat diakses langsung oleh browser.  
File pada folder ini tidak diolah oleh React/Vite.  
- `vite.svg` → ikon default dari template Vite.

### **`src/`**
Folder utama tempat semua kode frontend React berada.

#### **`assets/`**
Tempat untuk menyimpan asset seperti gambar atau ikon yang digunakan dalam komponen.

#### **`App.jsx`**
Komponen utama aplikasi (**root component**) yang akan dirender pertama kali saat aplikasi dijalankan.

#### **`App.css`**
File CSS yang berisi styling khusus untuk komponen `App.jsx`.

#### **`main.jsx`**
Entry point aplikasi React.  
Di sinilah React melakukan *mount* aplikasi ke elemen `#root` di `index.html`.

#### **`index.css`**
Berisi **global styling** yang berlaku untuk seluruh aplikasi.

### **`index.html`**
File HTML utama di mana React dirender.  
React akan masuk ke dalam elemen `<div id="root"></div>` di file ini.

### **`package.json`**
File konfigurasi proyek yang berisi:
- daftar dependency (React, Vite, dsb.)
- script seperti `npm run dev` dan `npm run build`

### **`vite.config.js`**
Konfigurasi untuk Vite.  
Biasanya dibiarkan default untuk project dasar.

### **`README.md`**
Dokumentasi proyek yang menjelaskan deskripsi singkat dan struktur folder.
