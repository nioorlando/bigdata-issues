---
title: "Sqoop Export Failed to PostgreSQL"
platform: "cloudera-manager"
service: "sqoop"
env: "prod"
severity: "Major"
status: "Solved"
date_opened: "2025-06-02T14:39+07:00"
date_closed: "2025-06-03T13:33+07:00"
owners: ["Nio"]
tags: ["sqoop", "postgresql", "authentication", "configuration"]
---

## Ringkasan
Proses **Sqoop export dari HDFS ke PostgreSQL** gagal berjalan. Analisis menunjukkan masalah pada konfigurasi **PostgreSQL** sehingga koneksi dari Sqoop ditolak.

---

## Gejala
- Sqoop export gagal saat mencoba koneksi ke PostgreSQL.  
- Error mengindikasikan kegagalan autentikasi.  
- Service PostgreSQL aktif, namun koneksi dari luar (Sqoop host) ditolak.

---

## Root Cause
1. **Listen Addresses**  
   - PostgreSQL hanya menerima koneksi dari `localhost`.  
   - Sehingga koneksi eksternal (Sqoop → PostgreSQL) ditolak.

2. **Password Encryption**  
   - PostgreSQL default ke `scram-sha-256`.  
   - JDBC driver yang dipakai Sqoop tidak mendukung SCRAM.  

3. **Authentication (pg_hba.conf)**  
   - Konfigurasi awal belum mengizinkan akses eksternal via `md5`.  

4. **User Password**  
   - Password aplikasi masih tersimpan dalam format `scram-sha-256`, sehingga walau config sudah diubah, login tetap gagal sampai password di-reset.

---

## Penanganan
1. Ubah konfigurasi **postgresql.conf**:
   ```conf
   listen_addresses = '*'
   password_encryption = md5
   ```
2. Ubah **pg_hba.conf** agar mengizinkan autentikasi `md5`.  
3. Restart service PostgreSQL.  
4. Reset password user aplikasi agar tersimpan dengan format `md5`.  
5. Uji koneksi ulang → Sqoop export berhasil.  

---

## Hasil
- Sqoop export berjalan normal.  
- Data berhasil masuk ke PostgreSQL tanpa error.  

---

## Pencegahan
- Pastikan konfigurasi `listen_addresses` selalu terbuka untuk host yang relevan.  
- Gunakan metode enkripsi password yang kompatibel dengan driver yang digunakan.  
- Dokumentasikan perubahan konfigurasi PostgreSQL untuk integrasi dengan Sqoop/ETL tools.  
