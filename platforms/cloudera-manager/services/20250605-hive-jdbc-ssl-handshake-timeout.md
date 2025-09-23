---
title: "Hive JDBC SSL Handshake Timeout"
platform: "cloudera-manager"
service: "hive"
env: "prod"
severity: "Major"
status: "Solved"
date: "2025-06-05"
owners: ["Nio"]
tags: ["hive", "jdbc", "ssl", "handshake", "truststore", "troubleshooting"]
---

## Ringkasan
Koneksi JDBC ke HiveServer2 dengan SSL gagal melakukan **handshake**. Client menerima error `SSLHandshakeException`.

---

## Gejala
- Koneksi JDBC ke Hive gagal.  
- Error:
  ```
  javax.net.ssl.SSLHandshakeException: Remote host terminated the handshake
  ```

---

## Root Cause
Kemungkinan penyebab:  
1. Sertifikat SSL HiveServer2 invalid atau expired.  
2. Truststore di sisi client tidak berisi CA certificate yang benar.  
3. Firewall/network memblokir port 10000 untuk SSL traffic.  

---

## Penanganan
1. Pastikan HiveServer2 dijalankan dengan SSL:
   ```properties
   hive.server2.use.SSL=true
   ```
2. Validasi sertifikat server (cek tanggal expired).  
3. Tambahkan CA certificate ke truststore client:
   ```bash
   keytool -import -alias hiveCA -file ca.crt -keystore truststore.jks
   ```
4. Uji koneksi SSL layer dengan OpenSSL:
   ```bash
   openssl s_client -connect <HOST>:10000
   ```
5. Cek log Hive di `/var/log/hive` untuk detail error handshake.  

---

## Hasil
- Setelah truststore diperbaiki dan sertifikat valid, koneksi JDBC berhasil.  

---

## Pencegahan
- Monitor expiry date SSL certificate dan perbarui sebelum kedaluwarsa.  
- Standardisasi truststore untuk semua client yang mengakses Hive.  
- Pastikan firewall membuka port 10000 untuk SSL traffic.  
