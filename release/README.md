# release

Aplikasi CoWorkHub siap jalan.

| File | Keterangan |
|---|---|
| `CoWorkHub.jar` | Aplikasi (runnable .jar, Main-Class `gui.LoginForm`) |
| `lib/mysql-connector-j-26.10.0.jar` | Library pendukung: driver JDBC MySQL |

## Cara menjalankan
1. Pastikan MySQL sudah jalan dan `database/db_warnet.sql` sudah di-import.
2. Jalankan:
   ```bash
   java -jar CoWorkHub.jar
   ```
   Atau klik dua kali `CoWorkHub.jar` (jika Java terpasang).
3. Login: `admin` / `admin123`

Folder `lib/` wajib berada di samping `CoWorkHub.jar`.
