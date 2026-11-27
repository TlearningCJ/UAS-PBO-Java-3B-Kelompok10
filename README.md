# CoWork Hub — Sistem Manajemen Co-Working Space & Rental PC Gaming

Proyek UAS **Pemrograman Berorientasi Objek (SYS61516)** · Kelas **3B** · Semester Gasal 2026/2027
Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang · Dosen: Taufik Ridwan

## Identitas Kelompok

**Kelompok:** 10 · **Kelas:** 3B

| No | Nama | NIM |
|----|------|-----|
| 1  | Fatih Thoriq Basuki | 2510631250062 |
| 2  | Firman Hidayat | 2510631250032 |
| 3  | Kaila Rachmania Nareshwari | 2510631250035 |

**Tema:** No. 5 — Sistem Manajemen Co-Working Space & Rental PC Gaming

## Deskripsi Singkat

CoWork Hub adalah aplikasi desktop (Java Swing) untuk operator co-working space & rental PC gaming.
Operator dapat mengelola unit (PC Reguler, PC VIP, Meeting Room), menjalankan sesi pemakaian dengan
timer langsung, mengelola member bersaldo rupiah, top-up saldo, mencatat pembayaran Tunai / QRIS,
mencetak invoice, serta melihat riwayat dan rekap pendapatan bulanan. Data tersimpan di MySQL/MariaDB
melalui JDBC.

**Fitur utama**
- Login operator (password di-hash SHA-256)
- Sesi Aktif: peta unit berupa kartu, timer real-time, billing paket, berhenti otomatis
- CRUD Unit / Komputer dan CRUD Member + top-up saldo
- Riwayat transaksi dengan pencarian, filter, sorting, dan invoice (cetak / simpan PNG)
- Rekap bulanan dengan grafik interaktif dan ekspor CSV

**Penerapan PBO**
| Pilar | Contoh di kode |
|---|---|
| Encapsulation | Atribut `private final` + getter di `Member`, `Sesi`, `Invoice`, `Topup` |
| Inheritance | `PCReguler`, `PCVip`, `MeetingRoom` *extends* `Fasilitas`; rantai `MainFormCore → … → MainForm` |
| Polymorphism | `Fasilitas.hitungBiaya()` memanggil `getTarifPerJam()` milik subclass; override `toString()` |
| Abstraction | `abstract class Fasilitas` dan `abstract class MainFormCore` (method `muatSemua()`) |

## Kebutuhan Sistem

| Komponen | Versi |
|---|---|
| JDK | Java 8 atau lebih baru (dikembangkan dengan JDK 25) |
| DBMS | MySQL / MariaDB (diuji dengan MariaDB 10.4.32 bawaan XAMPP) |
| Driver JDBC | MySQL Connector/J 26.10.0 (sudah disertakan di `release/lib/`) |
| OS | Windows / macOS / Linux |

## Struktur Repositori

```
├── README.md          ← halaman ini
├── src/               ← source code Java
│   ├── gui/           ← tampilan (Swing): LoginForm, MainForm, dialog, komponen
│   ├── operasi/       ← model & logika bisnis: Fasilitas, Member, Sesi, Invoice, ...
│   └── database/      ← koneksi JDBC & DAO: KoneksiDB, MemberDAO, SesiDAO, ...
├── database/          ← dump database (.sql)
│   ├── db_warnet.sql        ← struktur tabel + data dummy (SATU FILE, pakai ini)
│   ├── struktur_tabel.sql   ← struktur tabel saja
│   └── data_dummy.sql       ← data dummy saja
├── docs/              ← laporan akhir (.pdf) & class diagram
└── release/           ← aplikasi siap jalan
    ├── CoWorkHub.jar                      ← aplikasi (runnable .jar)
    └── lib/mysql-connector-j-26.10.0.jar  ← library driver JDBC
```

## Cara Menjalankan

### 1. Siapkan database
1. Jalankan **MySQL** di XAMPP Control Panel.
2. Buka phpMyAdmin → tab **Import** → pilih `database/db_warnet.sql` → **Go**.
   Atau lewat terminal: `mysql -u root < database/db_warnet.sql`
3. Jika password MySQL `root` tidak kosong, ubah `PASS` di `src/database/KoneksiDB.java`.

### 2a. Jalankan versi rilis (.jar)
```bash
java -jar release/CoWorkHub.jar
```
Folder `release/lib/` harus ikut tersalin di samping `CoWorkHub.jar`, karena driver MySQL dimuat dari sana.

### 2b. Atau compile dari source
Windows (PowerShell):
```powershell
javac -encoding UTF-8 -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp "bin;mysql-connector-j.jar" gui.LoginForm
```
macOS / Linux:
```bash
javac -encoding UTF-8 -d bin $(find src -name "*.java")
java -cp "bin:mysql-connector-j.jar" gui.LoginForm
```

### 3. Login
| Username | Password |
|---|---|
| `admin` | `admin123` |

## Tarif

| Unit | Tarif per jam |
|---|---|
| PC Reguler | Rp 5.000 |
| PC VIP | Rp 8.000 |
| Meeting Room | Rp 25.000 |
