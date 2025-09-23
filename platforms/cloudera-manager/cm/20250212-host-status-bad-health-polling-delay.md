---
title: "Host Status Bad Health due to Polling Delay in Cloudera Manager"
platform: "cloudera-manager"
service: "cm"
env: "prod"
severity: "S3"
status: "Solved"
date_opened: "2025-02-12T11:41+07:00"
date_closed: "2025-02-12T12:35+07:00"
owners: ["Nio"]
tags: ["cloudera-manager", "agent", "host-monitor", "polling-delay", "bad-health"]
related_tickets: []
---

## Ringkasan
Pada **Cluster `<CLUSTER_NAME>`**, beberapa host menampilkan status **Bad Health** di Cloudera Manager. Masalah disebabkan oleh keterlambatan komunikasi antara **Cloudera Manager Agent** dan **Cloudera Manager Server**, meskipun koneksi ke Host Monitor tetap aktif.

---

## Gejala & Log Penting
- Cloudera Manager menampilkan **status Bad Health** pada beberapa host.
- Log Host Monitor memperlihatkan durasi polling melebihi target:
  ```
  Polling duration: 9472 ms, 9635 ms (expected: 1000 ms)
  ```
- Tidak ditemukan critical error lain pada log CM Agent maupun CM Server.
- Status host kembali normal secara otomatis dalam ±1 menit.

---

## Environment
- Cluster: `<CLUSTER_NAME>` (production)
- Komponen: Cloudera Manager Server, CM Agent, Host Monitor
- OS: Linux (RHEL-based)

---

## Analisis / Root Cause
- **CM Agent** mengalami keterlambatan komunikasi dengan CM Server.
- Kemungkinan penyebab:
  1. Latency jaringan sementara.
  2. Beban sementara di Cloudera Manager Server (misalnya GC Java atau load tinggi).
  3. Delay polling internal dari Host Monitor.
- Karena delay melebihi threshold (9–10 detik vs 1 detik), CM menandai host Bad Health meski masih reachable.

---

## Solusi / Workaround
1. Lakukan verifikasi log CM Agent, CM Server, dan Host Monitor.
2. Pastikan resource CM Server (CPU, heap memory) dalam kondisi normal.
3. Pantau apakah kejadian terulang:
   - Jika berulang, pertimbangkan **tuning polling interval** atau **optimasi heap memory** CM Server.
   - Jika GC Java menyebabkan delay, naikkan heap memory pada CM Server.
   - Pastikan konektivitas jaringan CM Agent ↔ CM Server tetap stabil.

---

## Hasil
- Status host otomatis kembali normal tanpa intervensi manual.
- SLA terpenuhi, incident ditutup pada 12 Februari 2025.

---

## Pencegahan
- Monitor performa CM Server secara rutin (CPU, memori, GC log).
- Jika insiden serupa sering muncul:
  - Lakukan tuning polling interval Host Monitor.
  - Sesuaikan konfigurasi heap memory Java untuk CM Server.
- Pastikan infrastruktur jaringan antar node cluster bebas latency spike.
