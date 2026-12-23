# 2026-12-23 - T0 - Identity - SELESAI

Jalur: C

Dikerjakan:
- Membuat checkout Linux di WSL dan memverifikasi lingkungan: 12 core, sekitar 7 GiB RAM,
  sekitar 954 GiB disk, AVX2 tersedia.
- Membaca `AGENTS.md` dan `rattle/README.md`.
- Membuat cabang `kal/T0-identity`.
- Menambahkan identitas repositori independen, status eksperimen, sumber awal, lisensi,
  atribusi, dan perubahan di roadmap.
- Menambahkan catatan rattle-kal paling atas pada README root.

Akar masalah:
- Repositori asal dan repositori turunan awalnya tidak dibedakan secara eksplisit.
- Tidak ada jadwal kerja atau log handoff yang mempertahankan konteks antar-sesi.

File diubah:
- `README.md`
- `FORK.md`
- `ROADMAP-KAL.md`
- `kal/JOURNAL.md`

Bukti:
- Pemeriksaan lingkungan: `nproc` -> `12`; `free -g` -> sekitar `7 GiB`;
  `df -h .` -> sekitar `954 GiB` tersedia; `/proc/cpuinfo` -> `avx2`.
- Checkout Git: commit local `3237c1496bb7566637d2bacf51c67d8c984d4e56`.
- Remote: `origin` mengarah ke `https://github.com/thewoldaa/rattle-kal.git`.
- Pemeriksaan lisensi: `LICENSE` tetap Apache 2.0 dan `NOTICE` tetap tidak diubah.
- Branch: `git push origin refs/heads/t0-identity:refs/heads/kal/T0-identity`
  -> exit `0`, branch tersedia di GitHub.
- Pull request: https://github.com/thewoldaa/rattle-kal/pull/1 -> exit `0`.

Belum diuji:
- Build compiler tidak dijalankan karena RAM WSL di bawah jalur A.
- Build AnTT tidak dijalankan karena RAM WSL di bawah jalur B.
- Tidak ada test dokumen; verifikasi dilakukan melalui pemeriksaan diff Git.

Langkah berikutnya:
- Pilih tugas T1 jika build baseline dapat dijalankan, atau T0 ditinjau dan dipush dulu.
