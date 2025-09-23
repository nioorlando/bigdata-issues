---
title: "Merge Small Files on Hive External Table"
platform: "cloudera-manager"
service: "hive"
category: "solution"
status: "Tested"
date: "2025-04-16"
owners: ["Nio"]
tags: ["hive", "hdfs", "small-files", "performance"]
---

## Tujuan
Mengurangi jumlah small files pada Hive External Table dengan cara melakukan **merge partisi** menggunakan temporary table.

---

## Langkah Utama

### 1. Backup Partisi
```bash
hdfs dfs -mkdir -p /tmp/backup/people
hdfs dfs -cp /warehouse/.../people/tanggal=20250416 /tmp/backup/people/
hdfs dfs -cp /warehouse/.../people/tanggal=20250417 /tmp/backup/people/
```

### 2. Siapkan Temporary Table
Buat table `people_migrate` dengan struktur sama seperti `people`, lokasi berbeda.

### 3. Merge Data
Set parameter merge:
```sql
SET hive.merge.tezfiles=true;
SET hive.merge.size.per.task = 256000000;
SET hive.merge.smallfiles.avgsize = 134217728;

INSERT INTO people_migrate SELECT * FROM people WHERE tanggal='20250416';
INSERT INTO people_migrate SELECT * FROM people WHERE tanggal='20250417';
```

### 4. Replace Partisi Lama
Hapus partisi existing, lalu copy hasil merge dari table migrate ke table utama.

### 5. Verifikasi
- Cek data partisi via `hdfs dfs -ls`  
- Jalankan query di Hive & Impala untuk memastikan data valid.

### 6. Cleanup
```sql
DROP TABLE people_migrate;
hdfs dfs -rm -r -f -skipTrash /tmp/backup/people;
```

---

## Hasil
- File kecil digabung menjadi file parquet lebih besar.  
- Query di Hive & Impala berjalan lebih cepat.  

---

## Catatan
- Selalu lakukan **backup partisi** sebelum eksekusi.  
- Tes dulu di environment dev/test sebelum production.  
- Atur parameter merge sesuai ukuran file target.
