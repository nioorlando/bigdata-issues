---
title: "Client cannot authenticate via: [TOKEN, KERBEROS]"
platform: "cloudera-manager"
service: "kerberos"
env: "lab"
severity: "S2"
status: "Solved"
date_opened: "2025-09-23T09:00+07:00"
date_closed: "2025-09-23T09:30+07:00"
owners: ["Nio"]
tags: ["kerberos", "hdfs", "kcm", "file-cache", "authentication"]
related_tickets: []
---

## Ringkasan
Perintah `hdfs dfs -ls` gagal dengan pesan error:  
```
Client cannot authenticate via: [TOKEN, KERBEROS]
```
Masalah ini muncul karena **Kerberos ticket tersimpan di cache KCM**, sedangkan Java/Hadoop hanya membaca **FILE cache**. Akibatnya Hadoop tidak menemukan tiket meskipun `klist` menunjukkan tiket sudah ada.

---

## Gejala & Log Penting
- Output error:
  ```
  Client cannot authenticate via: [TOKEN, KERBEROS]
  ```
- `klist` menampilkan tiket aktif, tapi Hadoop tidak bisa menggunakannya.
- Perintah `hdfs dfs -ls /` selalu gagal.

---

## Environment
- CDP / Cloudera Manager lab environment
- OS: Linux (RHEL-based)
- Kerberos aktif (REALM: `DLA-TRAINING.LOCAL`)
- Tiket awal disimpan otomatis ke `KCM:0:xxxx`

---

## Analisis / Root Cause
- Secara default, `kinit` di environment ini menyimpan tiket ke **KCM (Keyring Credential Manager)**.
- JVM/Hadoop tidak membaca cache KCM, hanya mencari di **FILE:/tmp/krb5cc_<uid>**.
- Akibat mismatch ini, autentikasi gagal meskipun tiket ada.

---

## Solusi / Workaround
1. Hapus tiket lama:
   ```bash
   kdestroy -A
   ```
2. Lakukan `kinit` ulang menggunakan **FILE cache** dan keytab HDFS:
   ```bash
   kinit -c /tmp/krb5cc_0 -kt /run/cloudera-scm-agent/process/.../hdfs.keytab      hdfs/djp-training-sbox.dla-dataplatform.internal@DLA-TRAINING.LOCAL
   ```
3. Set environment agar Hadoop pakai cache FILE:
   ```bash
   export KRB5CCNAME=FILE:/tmp/krb5cc_0
   ```
4. Verifikasi:
   ```bash
   klist
   hdfs dfs -ls /
   ```

---

## Cara Cepat (One-liner Script)
Simpan sebagai `kinit-hdfs.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail

export KRB5CCNAME=FILE:/tmp/krb5cc_0
proc=$(ls -dt /var/run/cloudera-scm-agent/process/*-hdfs-NAMENODE | head -1)

if [[ -z "${proc:-}" || ! -f "$proc/hdfs.keytab" ]]; then
  echo "Gagal cari hdfs.keytab. Pastikan HDFS NameNode RUNNING di Cloudera Manager."
  exit 1
fi

kdestroy -A || true
kinit -c /tmp/krb5cc_0 -kt "$proc/hdfs.keytab"   hdfs/djp-training-sbox.dla-dataplatform.internal@DLA-TRAINING.LOCAL

echo "[OK] Tiket HDFS sudah dibuat di FILE:/tmp/krb5cc_0"
klist
```

Penggunaan:
```bash
chmod +x kinit-hdfs.sh
./kinit-hdfs.sh
hdfs dfs -ls /
```

---

## Catatan Tambahan
- Jika login sebagai admin biasa:
  ```bash
  kdestroy -A
  kinit admin@DLA-TRAINING.LOCAL
  ```
- Jika pakai principal `hdfs@REALM` (headless), user akan jadi superuser HDFS.
- Bisa tambahkan alias di `~/.bashrc` untuk mempermudah eksekusi `kinit`.
- Jangan lupa unset debug (`unset HADOOP_OPTS`) agar log tidak terlalu berisik.

---

## Pencegahan
- Standarkan penggunaan **FILE cache** untuk semua job yang butuh akses Hadoop.
- Tambahkan `export KRB5CCNAME=FILE:/tmp/krb5cc_0` ke profile user.
- Dokumentasikan script `kinit-hdfs.sh` agar bisa dipakai ulang jika error ini muncul kembali.
