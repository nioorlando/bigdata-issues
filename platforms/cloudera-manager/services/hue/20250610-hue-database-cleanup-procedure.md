---
title: "Hue Database Cleanup Procedure"
platform: "cloudera-manager"
service: "hue"
category: "solution"
status: "Tested"
date: "2025-06-10"
owners: ["Nio"]
tags: ["hue", "mysql", "cleanup", "housekeeping"]
---

## Tujuan
Melakukan **housekeeping database Hue** agar jumlah historical query dan object di tabel tidak menumpuk, sehingga performa Hue tetap optimal.

---

## Langkah Utama

### 1. Pengecekan Jumlah Object
Login ke MySQL database Hue:
```bash
mysql -u <USER> -p
use cdh_hue;
```

Jalankan query:
```sql
select count(*), 'desktop_document' from desktop_document
UNION ALL
select count(*), 'desktop_document2' from desktop_document2
UNION ALL
select count(*), 'beeswax_session' from beeswax_session
UNION ALL
select count(*), 'beeswax_savedquery' from beeswax_savedquery
UNION ALL
select count(*), 'beeswax_queryhistory' from beeswax_queryhistory
UNION ALL
select count(*), 'oozie_job' from oozie_job;
```

- Jika ada tabel > 30.000 object → perlu dilakukan housekeeping.

### 2. Pengecekan Historical Query
Cek tanggal modifikasi query Hive & Impala:
```sql
select DISTINCT DATE(last_modified)
from desktop_document2
where type='query-hive' AND data like '%"is_history": true%'
group by last_modified;

select DISTINCT DATE(last_modified)
from desktop_document2
where type='query-impala' AND data like '%"is_history": true%'
group by last_modified;
```

### 3. Housekeeping Database Hue
Masuk ke direktori Hue:
```bash
cd /opt/cloudera/parcels/CDH/lib/hue
```

Jalankan perintah cleanup:
```bash
DESKTOP_DEBUG=True ./build/env/bin/hue desktop_document_cleanup --keep-days 90 --cm-managed
```

- `--keep-days 90` artinya hanya menyimpan data 90 hari terakhir.  
- Sesuaikan nilai agar jumlah object per tabel ≤ 20.000.  

### 4. Jalankan di Background (Opsional)
Jika ingin jalan di background:
```bash
screen -S hue-cleanup
nohup DESKTOP_DEBUG=True ./build/env/bin/hue desktop_document_cleanup --keep-days 90 --cm-managed &
```

---

## Hasil
- Data lama berhasil dibersihkan.  
- Jumlah object pada tabel kembali di bawah threshold (≤ 20.000).  
- Performa query Hue lebih ringan.  

---

## Catatan
- Lakukan backup database sebelum cleanup.  
- Jalankan prosedur ini secara berkala (misalnya tiap 3 bulan).  
- Dokumentasikan nilai `--keep-days` yang dipakai agar konsisten di semua cluster.  
