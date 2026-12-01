# Pembahasan UAS — Anstat · Pemsis · Optimisasi

Pembahasan lengkap soal-soal Ujian Akhir Semester untuk tiga mata kuliah, ditulis ulang
dari nol dengan bahasa yang sederhana dan langkah yang runut.

**Buka di sini → https://ryo13-ai.github.io/pembahasan-uas/**

---

## Isinya

| Halaman | Isi |
|---|---|
| **Analisis Statistika** | 4 soal UAS 2021 — ANOVA dua faktor dengan interaksi, fractional factorial 2⁵⁻¹, response surface (CCD), dan ANCOVA |
| **Metodologi & Pemodelan Sistem** | 7 soal UAS 2020 dan 2022 — berpikir sistem, lingkaran setan kemiskinan, analisis logistik Agroindo, bauran produk Cabwood, PINECAMP, antrean tongkang PT Therindo, dan pendekatan heuristik |
| **Metode Optimisasi** | 7 soal UAS 2020 dan 2021 — simpleks, branch & bound, genetic algorithm, simulated annealing, transportasi, Dijkstra, pemrograman dinamis, dan orienteering |
| **Latihan soal** | 24 soal buatan sendiri (8 per mata kuliah) dengan pembahasan yang bisa dibuka-tutup, plus lembar rumus kilat |

## Cara pembahasannya disusun

Setiap soal mengikuti pola yang sama:

1. **Soal aslinya** — naskah ujian apa adanya
2. **"Sebenarnya ini nanya apa, sih?"** — soal diterjemahkan ke bahasa sehari-hari
3. **Analogi** — gambaran sederhana supaya idenya melekat
4. **Hitungan langkah demi langkah** — setiap angka bisa ditelusuri asalnya
5. **Jawaban akhir** dalam kotak hijau
6. **"Awas · jebakan di soal seperti ini"** — kesalahan yang paling sering terjadi

## Catatan tentang ketepatan angka

Seluruh hitungan **diverifikasi ulang dari nol**, tidak menyalin kunci jawaban yang beredar.
Beberapa di antaranya diperiksa dengan **enumerasi menyeluruh**, sehingga hasilnya pasti:

- TSP rute wisata — 120 permutasi diperiksa seluruhnya → optimum **24**
- Tata letak QAP — 720 penempatan diperiksa seluruhnya → optimum **2.800**
- Orienteering — Held–Karp atas 1.024 himpunan bagian → optimum **311**
- Jaringan Dijkstra — 12 lintasan dienumerasi → peluang terbesar **0,3944**

Dari pemeriksaan itu ditemukan **tujuh tempat** di mana kunci jawaban yang beredar keliru,
mulai dari kesalahan pembacaan parameter sampai kesalahan konversi satuan 10×.
Semuanya dirangkum di tabel koreksi pada halaman beranda, dengan penjelasan penuh
di halaman masing-masing.

## Teknis

Situs statis murni — HTML, CSS, dan JavaScript biasa, tanpa kerangka kerja apa pun
dan tanpa proses *build*. Rumus matematika dirender dengan
[KaTeX](https://katex.org/) dari CDN.

Fitur: mode terang/gelap, daftar isi otomatis yang mengikuti posisi baca, bar progres,
penyaringan latihan soal per mata kuliah, tombol buka-semua-pembahasan, dan gaya cetak
yang rapi.

Untuk menjalankan secara lokal:

```
python -m http.server 8000
```

lalu buka `http://localhost:8000`.

## Lisensi

Bebas dipakai dan dibagikan untuk keperluan belajar.
