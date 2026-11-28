# TidarMart Data Platform - Proyek Akhir Praktikum Big Data

- **Nama:** Nabilla Dwi Putri Paraswati
- **NPM:** 2505060059 | **SEED:** 60059 | **VARIAN:** 0 (pembatalan dan logistik)
- **Environment:** VirtualBox, Ubuntu, conda env `bigdata`, Hadoop 3.4.3, PySpark 3.5.9, MongoDB 8.0

## Cara menjalankan ulang
1. `start-dfs.sh` dan `sudo systemctl start mongod`
2. `conda activate bigdata && cd ~/praktikum-bigdata/proyek-akhir`
3. `python generator_data_proyek.py` (NPM sudah terisi; menghasilkan `data_proyek/`, tidak di-commit)
4. Buka `2505060059_Nabilla_Dwi_Putri_Paraswati_Proyek.ipynb`, lalu jalankan **Run All** dari atas.

## Struktur HDFS
`/tidarmart/raw/{transaksi,pelanggan,produk,stream_input}`, `/tidarmart/stream_input`,
`/tidarmart/curated`, `/tidarmart/models`

## Riwayat pengerjaan
Satu commit per tahap (lihat `git log --oneline`).
