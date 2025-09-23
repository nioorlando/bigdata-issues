---
title: "Job Execution Failed: Directed to HDFS Namenode Standby"
platform: "cloudera-manager"
service: "hdfs"
env: "prod"
severity: "S3"
status: "Solved"
date_opened: "2025-02-15T08:05+07:00"
date_closed: "2025-02-15T17:20+07:00"
owners: ["Nio"]
tags: ["hdfs", "namenode", "standby", "talend", "nameservice"]
related_tickets: ["DLA-2415"]
---

## Ringkasan
Job gagal dieksekusi karena diarahkan ke **Namenode Standby**, yang bersifat **read-only**. Akibatnya eksekusi job tidak bisa dilakukan hingga diarahkan ke Namenode Active.

---

## Gejala & Log Penting
- Job Talend gagal dengan error connection ke Namenode Standby.
- Jobs berjalan normal jika diarahkan langsung ke IP Namenode Active.
- Nameservice tidak dikenali saat diakses dari Talend.
- Cluster sempat menampilkan dua entry nameservice akibat integrasi migrasi CDH → CDP.

---

## Environment
- Cluster: `<CLUSTER_NAME>` production
- Komponen: HDFS, Namenode Active/Standby, Talend
- Tool: Talend ETL

---

## Analisis / Root Cause
- Job masih menggunakan **hardcoded hostname** mengarah ke Namenode Standby.
- Talend tidak mengenali nameservice karena belum diinject **client config dari Cloudera**.
- Migrasi CDH → CDP sebelumnya menghasilkan 2 cluster entry di nameservice, membingungkan client.

---

## Solusi / Workaround
1. Pastikan jobs diarahkan ke **Namenode Active** (`<ACTIVE_IP>` atau `<ACTIVE_ALIAS>`).
2. Unduh **Client Configuration** dari Cloudera Manager.
3. Deploy config tersebut ke server Talend agar resolve otomatis ke Namenode Active via nameservice.
4. Hindari penggunaan **hardcoded hostname** dalam job.

---

## Hasil
- Jobs kembali normal setelah diarahkan ke Namenode Active.
- Setelah client config di-deploy ke Talend, nameservice dikenali.
- SLA penanganan terpenuhi.

---

## Pencegahan
- Selalu gunakan **nameservice** dalam konfigurasi client/job.
- Deploy ulang **client config Cloudera** ke semua middleware/ETL tools setelah migrasi.
- Dokumentasikan dependency Talend agar konsisten dengan config cluster.
