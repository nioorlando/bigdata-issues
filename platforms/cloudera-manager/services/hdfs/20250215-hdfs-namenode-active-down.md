---
title: "HDFS Namenode Active Down due to OOM"
platform: "cloudera-manager"
service: "hdfs"
env: "prod"
severity: "S1"
status: "Solved"
date_opened: "2025-02-15T08:05+07:00"
date_closed: "2025-02-15T10:50+07:00"
owners: ["Nio"]
tags: ["hdfs", "namenode", "oom", "checkpoint", "heap-memory"]
related_tickets: ["DLA-2408"]
---

## Ringkasan
**Namenode Active HDFS down** sehingga job tidak bisa berjalan. Investigasi menemukan **Out Of Memory (OOM)** pada proses Namenode akibat ukuran fsimage & edit log yang membesar signifikan.

---

## Gejala & Log Penting
- Job gagal dengan error connection refused.
- CM menunjukkan beberapa node error, cluster sempat merah.
- Log Namenode: menerima **SIGTERM** karena OOM Killer.
- Checkpoint delay hingga 9 jam 30 menit (normalnya ±1 jam).
- Heap memory 24 GB penuh, menyebabkan proses dihentikan.

---

## Environment
- Cluster: `<CLUSTER_NAME>` production
- HDFS Namenode Active/Standby (HA enabled)
- Heap memory awal: 24 GB

---

## Analisis / Root Cause
- Heap memory 24 GB tidak cukup menampung fsimage & edit log.
- Checkpoint menumpuk → fsimage membengkak → Namenode kehabisan memori.
- Kernel OOM Killer menghentikan proses Namenode.
- Akibatnya Namenode Active mati, job gagal.

---

## Solusi / Workaround
1. Restart Namenode Active agar cluster kembali normal.
2. Tingkatkan **Java Heap Size of Namenode** dari 24 GB → 31 GB melalui Cloudera Manager:
   - Service HDFS → Configuration → `Java Heap Size of NameNode in Bytes`
   - Save Changes → Restart stale configuration.
3. Monitor penggunaan memori Namenode dengan:
   ```bash
   free -h
   jmap -heap <pid_namenode>
   ```
4. Evaluasi frekuensi checkpoint agar tidak menumpuk edit log.

---

## Hasil
- Setelah restart, cluster kembali **Good Health**.
- Heap memory Namenode ditingkatkan, mencegah OOM serupa.
- SLA penanganan terpenuhi.

---

## Pencegahan
- Set parameter checkpoint agar sesuai best practice (misal tiap 1 jam).
- Monitor ukuran fsimage & edit log secara berkala.
- Review kapasitas heap Namenode secara periodik seiring pertumbuhan data.
