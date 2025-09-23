---
title: "Delete User OS Error - Duplicate Entry in /etc/group"
platform: "os"
service: "user-management"
env: "prod"
severity: "S3"
status: "Solved"
date_opened: "2025-02-10T06:23+07:00"
date_closed: "2025-02-10T12:10+07:00"
owners: ["Nio"]
tags: ["os", "user-management", "group-file", "duplicate-entry"]
related_tickets: []
---

## Ringkasan
Proses **delete user OS** di cluster `<CLUSTER_NAME>` gagal dilakukan pada beberapa node. Investigasi menemukan adanya **duplicate entry di file `/etc/group`** sehingga operasi manajemen user tidak bisa dieksekusi normal.

---

## Gejala & Log Penting
- Saat menjalankan perintah delete user → error muncul, user tidak bisa dihapus.
- Cluster `<CLUSTER_NAME>` terdampak, terutama pada node:
  ```
  node15 ... node26
  ```
- Hasil pengecekan dengan `grpck` menampilkan duplicate entry:
  ```
  dialout:x:18:user1,user2
  dialout:x:18:user3
  video:x:44:user1,user2
  video:x:44:user3
  ```

---

## Environment
- Cluster: `<CLUSTER_NAME>` (production)
- Node terdampak: `node15` s/d `node26`
- OS: Linux (RHEL-based)

---

## Analisis / Root Cause
- File `/etc/group` di 11 node memiliki **duplicate entry** untuk grup `dialout` dan `video`.
- Hal ini menyebabkan command `userdel` gagal karena validasi grup tidak konsisten.

---

## Solusi / Workaround
1. Jalankan pengecekan integritas group file:
   ```bash
   grpck -r /etc/group
   ```
   → tampilkan entri yang duplicate.

2. Edit manual `/etc/group` di server terdampak:
   ```bash
   vi /etc/group
   ```
   Tambahkan tanda `#` pada baris duplikat, contoh:
   ```bash
   # dialout:x:18:user3
   # video:x:44:user3
   ```

3. Simpan perubahan dan jalankan ulang `grpck` untuk memastikan tidak ada duplikat.

4. Ulangi proses **delete user**:
   ```bash
   userdel -r <USERNAME>
   ```
   → sekarang berjalan normal.

---

## Cara Cepat (Script untuk Multiple Node)
```bash
#!/usr/bin/env bash
set -euo pipefail

for host in node15 node16 node17 node18 node19 node20 node21 node22 node23 node24 node25 node26; do
  echo "[INFO] Fixing /etc/group on $host ..."
  ssh $host "sudo cp /etc/group /etc/group.bak.$(date +%F)"
  ssh $host "sudo sed -i '/dialout/s/^/#/' /etc/group"
  ssh $host "sudo sed -i '/video/s/^/#/' /etc/group"
  ssh $host "sudo grpck -r /etc/group || true"
done
```

---

## Hasil
- Setelah duplicate entry di-comment, user deletion kembali normal.
- SLA penanganan terpenuhi (selesai < 6 jam).

---

## Pencegahan
- Tambahkan pengecekan otomatis `grpck` ke script hardening/healthcheck cluster.
- Standardisasi konfigurasi `/etc/group` menggunakan Ansible/Puppet agar konsisten antar node.
- Dokumentasikan prosedur restore dari backup (`/etc/group.bak`) jika salah edit.
