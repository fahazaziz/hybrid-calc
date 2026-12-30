# Kalkulator Sizing & Simulasi PLTS Hybrid (BESS + Genset / PLN)

Aplikasi web statis untuk sizing dan simulasi sistem **PLTS Hybrid (PV + BESS + Genset Multi-Unit dan/atau PLN)** lengkap dengan perhitungan **penghematan BBM solar (kurva Willans)**, tarif PLN WBP/LWBP, simulasi padam PLN (outage), diagram alir daya real-time, dan simulasi 1 tahun (8.760 jam).

- **Live Demo (GitHub Pages):** https://fahazaziz.github.io/hybrid-calc/

## Fitur Utama
- **3 Mode Arsitektur Hybrid:** PLTS + BESS + Genset, PLTS + BESS + PLN, dan Tri-Hybrid (PLTS + BESS + PLN + Genset).
- **Armada Genset Multi-Unit:** Pengaturan kapasitas per unit (kVA), Power Factor, jumlah unit (`1–20`), unit standby (`N+1`), auto-staging, Min Load / Max Prime, serta strategi *Cycle Charging* vs *Load Following*.
- **Analisis Penghematan Solar & Ekonomi:** Perbandingan Baseline vs Hybrid (Liter/hari, Liter/tahun, biaya BBM & O&M, tagihan PLN, reduksi CO₂, kurva SFC, dan estimasi Payback).
- **Import/Export Excel (`.xlsx`) & CSV** termasuk profil 24 jam, generator beban sintetis kWh/hari, dan time-series 8.760 jam.
