---
title: "Cloudera 4 Nodes Down - Root Partition Read-Only"
platform: "cloudera-manager"
service: "cm"
env: "prod"
severity: "S1"
status: "Solved"
date_opened: "2025-05-26T15:01+07:00"
date_closed: "2025-05-27T08:10+07:00"
owners: ["Nio"]
tags: ["cloudera-manager", "agent", "os", "read-only-root", "nodes-down"]
related_tickets: ["1111780"]
---

## Ringkasan
Pada **26 Mei 2025**, ditemukan **4 server down** pada cluster Cloudera:  
- `<NODE_1>`  
- `<NODE_2>`  
- `<NODE_3>`  
- `<NODE_4>`  

Kondisi ini membuat cluster tidak bekerja optimal. Setelah dihidupkan ulang, 2 server (`<NODE_3>`, `<NODE_4>`) gagal menjalankan Cloudera Agent karena **partisi root berubah menjadi read-only**.

---

## Gejala & Log Penting
- Cloudera Manager menampilkan 4 node **status down**.
- Service Cloudera Agent gagal start di 2 node (`<NODE_3>`, `<NODE_4>`).
- Log menunjukkan error permission karena root filesystem read-only.

---

## Environment
- Cluster: `<CLUSTER_NAME>` (production)
- 4 node terdampak.
- OS: Linux (RHEL-based).
- Komponen: Cloudera Agent, CM Server.

---

## Analisis / Root Cause
- 4 server down secara bersamaan, cluster tidak optimal.
- Setelah dinyalakan kembali, 2 server bermasalah karena **root partition berubah dari read-write menjadi read-only**.
- Hal ini membuat service Cloudera Agent gagal berjalan.

---

## Solusi / Workaround
1. Hidupkan ulang server yang down (`<NODE_1>`, `<NODE_2>`, `<NODE_3>`, `<NODE_4>`).
2. Pada server dengan partisi root read-only, lakukan:
   ```bash
   mount -o remount,rw /
   reboot
   ```
3. Setelah reboot, verifikasi kembali status service Cloudera Agent:
   ```bash
   systemctl status cloudera-scm-agent
   ```

---

## Hasil
- Setelah perbaikan, semua node kembali normal.
- Cluster Cloudera kembali dalam kondisi **Good Health** pada 27 Mei 2025 pukul 08:10 WIB.

---

## Pencegahan
- Monitor status filesystem secara rutin menggunakan `mount` atau `df -h`.
- Tambahkan alerting untuk mendeteksi jika ada partisi berubah menjadi read-only.
- Investigasi lebih lanjut penyebab perubahan permission filesystem (misalnya karena error I/O disk atau kernel panic).
