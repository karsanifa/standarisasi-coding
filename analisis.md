Identifikasi Masalah: Tidak ada branch strategy (rawan konflik & main rusak), tidak ada code review, tidak ada CI/CD, coverage rendah (25%), dan tidak ada quality gate — akar masalahnya adalah kurangnya standarisasi proses integrasi kode.

Standar Prioritas:

Minggu 1–2: Branch Protection + Code Review (wajib 1 reviewer).

Minggu 3–4: CI sederhana (lint + test otomatis).

Minggu 5–8: Naikkan coverage bertahap (+10% per 2 minggu).

Minggu 9–12: Quality Gate penuh + CD ke staging.

Roadmap 3 Bulan: Bulan 1 (Fondasi), Bulan 2 (Peningkatan ke coverage 50% & refactor modul kritis), Bulan 3 (Otomasi penuh & coverage 70%).

Metrik Keberhasilan: Bandingkan baseline (coverage 25%, ~5 bug/minggu) dengan target 3 bulan (coverage ≥70%, <1 bug/minggu, 0 broken main, waktu merge <1 hari).