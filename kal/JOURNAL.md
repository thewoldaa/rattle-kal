# 2026-12-23 - T1 - Baseline - SELESAI

Jalur: B, dijalankan dengan GitHub Actions

Dikerjakan:
- Menambahkan workflow manual `.github/workflows/kal-baseline.yml`.
- Menjalankan build release AnTT dan gate `--landing` pada `ubuntu-latest`.
- Mencatat hasil apa adanya di `kal/BASELINE.md`.
- Menambahkan pemeriksaan `pipefail` agar kegagalan build/gate tidak disembunyikan oleh `tee`.

Akar masalah:
- Lingkungan lokal WSL hanya menyediakan 7 GiB RAM, sehingga Jalur B tidak dapat diuji lokal.
- GitHub Actions menyediakan 16 GiB dan AVX2 sehingga cocok untuk baseline AnTT.

File diubah:
- `.github/workflows/kal-baseline.yml`
- `ROADMAP-KAL.md`
- `kal/BASELINE.md`
- `kal/JOURNAL.md`

Bukti:
- Build: GitHub Actions run 51341975236 -> exit `0`; 4 core, 16 GiB, AVX2;
  waktu 12:19.95; memori maksimum 6,297,412 KiB.
- Landing sebelum koreksi workflow: run 51344606655 -> langkah nyatanya exit `1`;
  `tools/paste-back/paste_back.py --cases` melaporkan 2 kasus salah.
- Landing setelah koreksi: run 51348693679 -> `conclusion=failure`, exit `1`;
  `tools/paste-back/paste_back.py --cases` tetap melaporkan 2 kasus salah.

Belum diuji:
- Compiler Rattle belum dibuild karena memerlukan Jalur A dan lebih banyak RAM.
- Landing rerun dengan pipeline yang benar sudah dijalankan dan gagal pada baseline yang ada.
- Tidak ada perubahan AnTT yang dibuat untuk memperbaiki kegagalan baseline.

Langkah berikutnya:
- Jalankan ulang workflow landing setelah koreksi `pipefail` dan gunakan conclusion yang benar.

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
- T0 telah selesai; T1 dilanjutkan di GitHub Actions.
