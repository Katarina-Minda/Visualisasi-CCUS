# Spesifikasi SDD — Lab Virtual CCUS: CO₂ menjadi Beton

Dec 3, 2026 · @feridianakatarinam@gmail.com

## 1. Ringkasan dan tujuan

Yang dibangun adalah satu halaman web mandiri (HTML + JavaScript) berjudul **Lab Virtual CCUS: CO₂ menjadi Beton**. Halaman ini menampilkan satu alur CCUS utuh, mulai dari tiga sumber CO₂ sampai CO₂ terkunci di beton atau tersimpan di bawah tanah. Semua angkanya dihitung ulang seketika setiap kali masukan diubah.

Dokumen ini direkonstruksi dari kode `proto 23.html` dan berfungsi sebagai spesifikasi SDD (Spec-Driven Development). Siapa pun yang memegang dokumen ini harus bisa membangun ulang visualisasi yang setara tanpa melihat kode aslinya.

**Pengguna:** siswa SMA dan mahasiswa Fisika semester 1. Ada dua tingkat tampilan: **SMA** (rumus dan hasil) dan **Universitas** (ditambah substitusi angka, rumus adiabatik, dan jumlah partikel).

**Tujuan belajar.** Setelah memakai lab ini, pengguna dapat:

1. Menghitung berapa CO₂ yang tertangkap dan berapa yang lepas ke udara (neraca massa).
2. Menghitung energi listrik untuk menekan CO₂ dan membandingkannya antarsumber (kWh per ton).
3. Menentukan kedalaman minimal agar CO₂ berwujud superkritis (h\_min).
4. Menghitung berapa CO₂ yang terkunci sebagai CaCO₃ di dalam beton.
5. Menulis spesifikasi sendiri dan mengujinya (mode inkuiri).

**Batasan model:**

- Model statis, tidak bergantung waktu. Satu set masukan menghasilkan satu set hasil.
- Gas diperlakukan sebagai gas ideal. Wujud CO₂ ditentukan dengan aturan sederhana, tanpa persamaan keadaan nyata.
- Partikel pada tampilan 3D hanya ilustrasi arah aliran. Yang tepat adalah perbandingan cabangnya (η dan α), bukan jumlah partikelnya.
- Nilai awal tiap sumber adalah contoh ilustratif dan perlu diganti dengan data penelitian.

## 2. Alur proses yang dimodelkan

CO₂ dari sumber melewati satu jalur pipa dan bercabang dua kali: di penangkap (bagian η tertangkap, sisanya lepas ke udara) dan setelah kompresor (bagian α ke beton, sisanya disimpan di bawah tanah).

&#91;embedded content: alur CO₂ di lab · 5 tahap, 2 percabangan\]

Neraca massa berlaku di setiap cabang: m = mₜ + m\_lepas dan mₜ = m\_b + m\_s. Penyimpanan baru dianggap berhasil bila CO₂ di kedalaman h berwujud superkritis.

## 3. Tiga sumber CO₂

Pengguna memilih satu sumber lewat menu pilihan. Memilih sumber mengisi ulang empat masukan sumber (m, y, T, P₁) dengan nilai awalnya, sedangkan masukan lain tetap seperti yang sudah diatur.

| Sumber | m (kg) | y (fraksi CO₂) | T (K) | P₁ (Pa) | Catatan yang tampil di panel | Tampilan 3D |
| --- | --- | --- | --- | --- | --- | --- |
| Kebakaran hutan | 1000 | 0,005 | 400 | 101325 | Sumber area, asap panas dan sangat encer. Hood besar adalah model konseptual; di dunia nyata asap kebakaran hampir tidak mungkin ditangkap. | Pohon terbakar, api, bara, asap, cahaya api berkedip, tanah hangus, hood raksasa di atas api |
| Limbah kopi (dekomposisi) | 100 | 0,03 | 330 | 101325 | Ampas kopi terurai di komposter tertutup. CO₂ keluar perlahan, gas hangat (±50–60 °C), dialirkan lewat pipa ventilasi. | Rumah komposter berjendela, tumpukan ampas, karung kopi, pipa ventilasi |
| Knalpot mobil | 50 | 0,13 | 420 | 101325 | Sumber titik, gas buang panas dengan CO₂ cukup pekat (±13%). | Mobil merah di jalan, knalpot tersambung pipa ke absorber |

**Nilai awal bersama** (dipakai saat pertama dibuka dan saat “Reset semua”): η = 0,9; P₂ = 1 × 10⁷ Pa; η\_k = 0,75; α = 0,4; u = 20 kg/m³; h = 1000 m; T₀ = 300 K; Γ = 0,03 K/m; ρ\_f = 1030 kg/m³.

Semua angka di tabel ini contoh ilustratif. Ganti dengan data penelitianmu sebelum dipakai untuk analisis.

## 4. Variabel

Variabel dibagi tiga: **masukan bebas** yang diubah pengguna, **konstanta** yang dikunci, dan **turunan** yang hanya dibaca. Variabel bertanda *tambahan* tidak ada di dokumen “Variabel yang Dapat Diubah”; variabel itu usulan untuk tahap beton dan perlu dicek.

### 4.1 Masukan bebas

Setiap masukan punya slider dan kotak isian. Angka boleh ditulis dengan koma desimal (gaya Indonesia). Nilai yang melanggar syarat ditolak: kotaknya merah, muncul pesan, dan nilai lama tetap dipakai.

| Kelompok | Nama | Simbol | Satuan | Slider min–maks (langkah) | Syarat nilai | Keterangan tambahan |
| --- | --- | --- | --- | --- | --- | --- |
| Sumber gas | Massa CO₂ | m | kg | 1–5000 (1) | > 0 | — |
| Sumber gas | Persentase CO₂ dalam gas | y | tanpa satuan | 0–1 (0,001) | 0 sampai 1 | tampil juga sebagai % |
| Sumber gas | Suhu gas | T | K | 250–1000 (1) | > 0 | tampil juga dalam °C |
| Sumber gas | Tekanan awal | P₁ | Pa | 50000–500000 (1000) | > 0 | tampil juga dalam bar |
| Penangkapan | Efisiensi penangkapan | η | tanpa satuan | 0–1 (0,01) | 0 sampai 1 | tampil sebagai % |
| Kompresi | Tekanan setelah ditekan | P₂ | Pa | 2×10⁵–2×10⁷ (10⁵) | > P₁ | jika P₂ ≤ P₁: peringatan kuning, energi tidak dihitung |
| Kompresi | Efisiensi kompresor | η\_k | tanpa satuan | 0,05–1 (0,01) | > 0 sampai 1 | tampil sebagai % |
| Pemanfaatan: beton | Porsi ke beton (*tambahan*) | α | tanpa satuan | 0–1 (0,01) | 0 sampai 1 | “…% ke beton, …% disimpan” |
| Pemanfaatan: beton | Serapan CO₂ per m³ beton (*tambahan*) | u | kg/m³ | 1–100 (1) | > 0 | nilai contoh, perlu dicek |
| Penyimpanan | Kedalaman penyimpanan | h | m | 0–4000 (10) | ≥ 0 | tampil juga dalam km |
| Penyimpanan | Suhu permukaan tanah | T₀ | K | 270–320 (0,5) | > 0 | tampil juga dalam °C |
| Penyimpanan | Landaian suhu bumi | Γ | K/m | 0–0,06 (0,001) | ≥ 0 | tampil juga dalam °C/km |
| Penyimpanan | Massa jenis air tanah | ρ\_f | kg/m³ | 1000–1200 (1) | > 0 | bawaan 1030 |

Khusus mode Universitas ada pilihan rumus energi kompresi: **suhu tetap** (isotermal, rumus 6) atau **tanpa pertukaran panas** (adiabatik, rumus 6b).

### 4.2 Konstanta (dikunci)

| Nama | Simbol | Nilai |
| --- | --- | --- |
| Tetapan gas | R | 8,314 J/(mol·K) |
| Percepatan gravitasi | g | 9,81 m/s² |
| Massa molar CO₂ | M | 0,04401 kg/mol |
| Suhu kritis CO₂ | T\_c | 304,13 K |
| Tekanan kritis CO₂ | P\_c | 7,377 × 10⁶ Pa |
| Rasio kapasitas kalor CO₂ | γ | 1,29 |
| Massa molar CaO (*tambahan*) | M\_CaO | 0,05608 kg/mol |
| Massa molar CaCO₃ (*tambahan*) | M\_CaCO₃ | 0,10009 kg/mol |
| Bilangan Avogadro (mode Universitas) | N\_A | 6,022 × 10²³ /mol |

### 4.3 Turunan (hanya dibaca)

m\_t dan massa lepas, n, V, ρ, P\_CO₂, W (isotermal/adiabatik), E dan kWh, e per ton, P(h), T(h), wujud, h\_min, serta tambahan m\_b, m\_s, m\_CaO, m\_CaCO₃, V\_b. Rumusnya ada di bagian 5.

## 5. Model matematis

Setiap perubahan masukan menghitung ulang rumus 1–15 secara berurutan. Semua satuan memakai SI (kg, mol, Pa, K, J, m).

**Penangkapan**

```latex
(1)\quad m_t = \eta\, m, \qquad m_{lepas} = (1-\eta)\, m
```

**Sifat gas di permukaan (gas ideal)**

```latex
(2)\quad n = \frac{m_t}{M} \qquad (3)\quad V = \frac{nRT}{P_1} \qquad (4)\quad \rho = \frac{P_1 M}{RT} \qquad (5)\quad P_{CO_2} = y\, P_1
```

Mode Universitas juga menampilkan jumlah partikel n × N\_A.

**Kompresi** (hanya dihitung bila P₂/P₁ > 1)

```latex
(6)\quad W_{iso} = nRT \ln\frac{P_2}{P_1}
```

```latex
(6b)\quad W_{adi} = \frac{\gamma}{\gamma-1}\, nRT \left[\left(\frac{P_2}{P_1}\right)^{(\gamma-1)/\gamma} - 1\right]
```

```latex
(7)\quad E = \frac{W}{\eta_k}, \quad E_{kWh} = \frac{E}{3{,}6\times10^{6}} \qquad (8)\quad e = \frac{E}{m_t/1000}\ \text{(J/ton)}
```

W memakai rumus 6, kecuali di mode Universitas dengan pilihan “tanpa pertukaran panas” (rumus 6b). Dengan γ = 1,29, faktor γ/(γ−1) ≈ 4,45 dan pangkat (γ−1)/γ ≈ 0,225.

**Penyimpanan bawah tanah**

```latex
(9)\quad P(h) = P_1 + \rho_f\, g\, h \qquad (10)\quad T(h) = T_0 + \Gamma\, h
```

(11) Aturan wujud: **superkritis** bila P(h) ≥ P\_c dan T(h) ≥ T\_c; **cair** bila P(h) ≥ P\_c dan T(h) < T\_c; selain itu **gas**.

```latex
(12)\quad h_{min} = \max\left\{0,\ \frac{P_c - P_1}{\rho_f g},\ \frac{T_c - T_0}{\Gamma}\right\}
```

Bila Γ = 0: suku suhu bernilai 0 jika T₀ ≥ T\_c, dan tak hingga (∞) jika T₀ < T\_c.

**Pemanfaatan menjadi beton** (*tambahan*)

```latex
(13)\quad m_b = \alpha\, m_t, \qquad m_s = (1-\alpha)\, m_t
```

```latex
(14)\quad \mathrm{CaO + CO_2 \rightarrow CaCO_3}: \quad m_{CaO} = m_b \frac{M_{CaO}}{M}, \quad m_{CaCO_3} = m_b \frac{M_{CaCO_3}}{M}
```

```latex
(15)\quad V_b = \frac{m_b}{u}
```

**Format angka.** Angka memakai gaya Indonesia (koma desimal, titik ribuan). Nilai ≥ 10⁷ atau < 10⁻³ ditulis dalam notasi ilmiah, misalnya 1,23 × 10⁸. Nilai ≥ 100 dibulatkan tanpa desimal, nilai 1–100 dua desimal, dan nilai < 1 tiga angka penting. Nilai yang tidak terhitung ditampilkan sebagai “—”.

## 6. Spesifikasi (SPEC) dan kriteria penerimaan

Ada tujuh spesifikasi, masing-masing dengan satu tugas (task) dan satu kriteria yang diuji otomatis setiap kali angka berubah. Hasil uji tampil sebagai **PASS** (hijau), **FAIL** (merah), atau **tunggu** (kuning, bila tidak ada yang bisa diuji).

| ID | Nama | Modul / wilayah di 3D | Kebutuhan | Kriteria penerimaan (uji otomatis) | Status “tunggu” bila | Task | Rumus |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SPEC-01 | Sumber & validasi masukan | Sumber CO₂ | Pengguna memilih satu dari tiga sumber; setiap masukan diperiksa terhadap syarat nilai. | Tidak ada masukan yang ditolak dan P₂ > P₁. FAIL menyebut simbol yang ditolak. | — | T1 | loadSource(), syarat nilai |
| SPEC-02 | Penangkapan | Unit penangkap (absorber) | m\_t = η·m; sisanya (1 − η)m lepas ke udara. | Neraca massa: m\_t + m\_lepas = m | — | T2 | 1 |
| SPEC-03 | Sifat gas di permukaan | Model gas ideal (tanpa kotak 3D) | Hitung n, V, ρ, P\_CO₂ dengan gas ideal. | ρ · V = m\_t | m\_t = 0 | T3 | 2–5 |
| SPEC-04 | Kompresi | Kompresor | Energi menekan gas dari P₁ ke P₂ dan E = W/η\_k. | P₂ > P₁, W ≥ 0, dan E ≥ W | — | T4 | 6–8 |
| SPEC-05 | Pembagian | Percabangan (katup) | Porsi α ke pabrik beton, sisanya disimpan. | m\_b + m\_s = m\_t | — | T5 | 13 |
| SPEC-06 | Beton (mineralisasi) | Pabrik beton | CaO + CO₂ → CaCO₃ di dalam beton. | Kekekalan massa: m\_CaO + m\_b = m\_CaCO₃ (toleransi 10⁻⁴) | α = 0 | T6 | 14–15 |
| SPEC-07 | Penyimpanan superkritis | Sumur injeksi & reservoir | CO₂ disimpan di kedalaman h dalam wujud superkritis. | Wujud di h = superkritis (h ≥ h\_min) | m\_s = 0 | T7 | 9–12 |

Perbandingan “sama dengan” memakai toleransi relatif 10⁻⁹, kecuali SPEC-06. **SPEC-07 sengaja bisa FAIL** supaya siswa mencari sendiri kedalaman yang cukup. Saat FAIL, pesannya menyebut wujud sekarang dan h\_min yang dibutuhkan.

**Daftar tugas** (ditampilkan sebagai kotak centang di langkah 3 · Tasks):

1. T1 Pilihan sumber, nilai awal, dan validasi masukan
2. T2 Penangkapan dan CO₂ yang lepas ke udara
3. T3 Sifat gas di permukaan (gas ideal)
4. T4 Kompresi dan energi listrik
5. T5 Pembagian beton / penyimpanan
6. T6 Mineralisasi menjadi beton
7. T7 Kedalaman, wujud CO₂, dan h\_min

**Uji manual yang disarankan** setelah membangun ulang (nilai awal kebakaran hutan dan nilai awal bersama):

- [ ] m\_t = 900 kg, lepas 100 kg
- [ ] h\_min = maks{(7,377×10⁶ − 101325)/(1030 × 9,81); (304,13 − 300)/0,03} = maks{720,1; 137,7} ≈ 720 m, sehingga h = 1000 m menghasilkan superkritis dan SPEC-07 PASS
- [ ] h diturunkan ke 500 m: wujud menjadi gas, SPEC-07 FAIL
- [ ] P₂ diisi lebih kecil dari P₁: peringatan kuning, energi “—”, SPEC-01 dan SPEC-04 FAIL
- [ ] Massa CO₂ diisi −5: kotak merah, ditolak, nilai lama tetap dipakai

## 7. Antarmuka dan visualisasi

Halaman berupa satu gulir panjang dengan navigasi lengket di atas: Materi · Lab Virtual · Rumus & Hasil · Proses SDD · Inkuiri. Tautan yang aktif menyala sesuai bagian yang sedang terlihat.

### 7.1 Urutan bagian

| Bagian | Isi |
| --- | --- |
| Beranda (hero) | Judul “Dari asap menjadi beton”, paragraf pembuka, tombol “Mulai lab virtual” dan “Pelajari materinya”, ilustrasi SVG beranimasi (sumber → menara tangkap → beton → lapisan superkritis) |
| Materi | Pengertian CCUS; tiga kartu sumber, masing-masing dengan tombol “Lihat di lab” yang memilih sumber itu lalu menggulir ke lab; empat kartu perjalanan CO₂ (Tangkap, Tekan, Manfaatkan, Simpan); kotak “Mengapa harus superkritis?” |
| Lab virtual | Kiri: diorama 3D, legenda, 9 kotak ringkasan. Kanan (lebar 350 px): panel masukan per kelompok + tombol “Nilai awal sumber ini”. Tombol atas: SMA / Universitas, Mode SDD ON/OFF, Jeda/Lanjut, Reset semua |
| Rumus & hasil | Tabel turunan (No, Hasil, Rumus, Nilai, Catatan); mode Universitas menambah baris substitusi angka di bawah rumus. Tabel konstanta 🔒 dan tabel jenis variabel |
| Proses SDD | Lima tombol langkah: 1 Specify, 2 Plan, 3 Tasks, 4 Implement, 5 Validate (isinya di 7.4) |
| Mode inkuiri | Siswa memilih metrik, operator (≤/≥), target, dan prediksi, lalu menekan “Uji spesifikasi”. Hasil masuk ke tabel log dan teks CSV yang bisa disalin |
| Kaki halaman | Judul, sumber rumus, catatan bahwa nilai awal ilustratif dan 3D butuh internet |

**Kotak ringkasan lab:** CO₂ dari sumber; Tertangkap; Lepas ke udara (disorot oranye); Energi listrik kompresi (kWh); Energi per ton CO₂; Ke beton (kg → m³); Disimpan di bawah tanah; Wujud CO₂ di h; h minimal superkritis.

### 7.2 Diorama 3D

Bentuknya potongan blok tanah (40 × 14 × 16 satuan) dengan lapisan batuan bertekstur, permukaan rumput, dan langit senja. Dari kiri ke kanan:

1. **Sumber** (berganti sesuai pilihan, lihat bagian 3).
2. **Absorber**: menara baja tinggi dengan cincin, tangga, dan pita cairan hijau bercahaya.
3. **Kompresor**: blok biru, motor, dan kipas berputar.
4. **Pipa utama** ke titik percabangan: bola cyan dan katup kuning berputar.
5. **Pabrik beton**: gedung, dua silo, ban berjalan, molen berputar, dan tumpukan bata beton yang bertambah (maks. 24 bata).
6. **Sumur injeksi**: kepala sumur merah dengan roda katup, casing turun ke reservoir.
7. **Reservoir**: lapisan ungu di bawah caprock abu-abu. Kedalamannya mengikuti h, warnanya mengikuti wujud: ungu terang = superkritis, biru = cair, ungu pucat = gas.
8. **Penggaris kedalaman** di muka potongan (tiap 500 m atau 1000 m) dan **garis putus-putus kuning h\_min** berlabel. Skala kedalaman menyesuaikan otomatis: maks{1500, 1,15h, 1,15h\_min}, dibulatkan ke 500 m terdekat, paling dalam 8000 m.

Kamera bisa diputar dan di-zoom (seret, gulir, atau cubit), dengan sudut terbatas dan tanpa geser, plus tombol “↺ Sudut kamera”. Bila WebGL tidak ada atau three.js gagal dimuat dalam 12 detik, muncul pesan, dan semua angka tetap berfungsi.

### 7.3 Partikel dan warna

| Warna | Arti | Perilaku |
| --- | --- | --- |
| Biru muda | Gas dari sumber | Muncul tiap 0,085 s di sumber, mengalir ke absorber |
| Hijau | CO₂ tertangkap | Dari absorber lewat kompresor ke percabangan |
| Oranye | CO₂ lepas ke udara | Keluar dari puncak absorber lalu memudar |
| Kuning | CO₂ ke beton | Masuk pabrik, menambah bata |
| Ungu | CO₂ disimpan | Turun lewat sumur, menetap di reservoir (maks. 300 titik) |

Pembagian cabang memakai **akumulator**, bukan acak. Setiap partikel menambah (1 − η) ke penghitung lepas; bila penghitung ≥ 1, partikel itu dilepas. Cara yang sama berlaku untuk α di percabangan. Dengan begitu perbandingan warna tepat sama dengan η dan α.

Label nilai melayang di 3D: sumber, lepas ke udara, tertangkap, energi kompresor, ke beton, kondisi reservoir (h, MPa, K, wujud; merah bila bukan superkritis), dan h\_min.

### 7.4 Mode SDD dan langkah SDD

Saat **Mode SDD ON**, kotak putus-putus muncul di sekitar wilayah SPEC-01, 02, 04, 05, 06, dan 07, masing-masing dengan label. Isi label mengikuti langkah yang dipilih:

| Langkah | Panel bawah | Label kotak 3D |
| --- | --- | --- |
| 1 · Specify | Tujuan + tabel ID, kebutuhan, kriteria | ID · nama spec |
| 2 · Plan | Tabel spec → modul → rumus; pembagian variabel; catatan arsitektur | Plan · nama modul |
| 3 · Tasks | Bilah kemajuan + kotak centang T1–T7 | Task · nama |
| 4 · Implement | Tabel spec, task, bagian kode, nilai langsung | Nama fungsi |
| 5 · Validate | Bilah kemajuan x/7 lulus + tabel hasil uji | ID + PASS/FAIL, warna kotak ikut status |

### 7.5 Mode inkuiri

Metrik yang bisa dipilih: CO₂ lepas ke udara (kg), persentase lepas (%), energi listrik kompresi (kWh), energi per ton (kWh/ton), kedalaman minimal superkritis (m), dan volume beton (m³). Setiap uji mencatat nomor, sumber, cuplikan pengaturan (m, η, P₂, h, α), spesifikasi, prediksi, hasil, dan PASS/FAIL. Bila ada prediksi, selisihnya juga ditampilkan. Kolom CSV: `no,sumber,pengaturan,metrik,operator,target,prediksi,hasil,status`.

### 7.6 Gaya tampilan

Tema malam: latar biru gelap #0a1220, panel #111d36, aksen cyan #22d3ee, hijau #34d399, oranye #fb923c, kuning #facc15, ungu #a78bfa, merah #f87171. Huruf system-ui. Tata letak responsif: di bawah 1000 px panel masukan pindah ke bawah, dan di bawah 600 px sebagian label 3D disembunyikan. Animasi berhenti otomatis bila pengguna memilih *reduced motion*.

## 8. Arsitektur kode dan teknologi

Semuanya ada di satu file HTML: CSS di `<style>`, lalu tiga skrip. Satu-satunya pustaka luar adalah three.js 0.160.0 dari CDN jsdelivr (lewat importmap), dipakai hanya untuk tampilan 3D.

| Skrip | Isi utama | Keterangan |
| --- | --- | --- |
| Skrip 1 (JS biasa) | Konstanta `K`, data sumber `SRC`, nilai awal `COMMON`, daftar masukan `INPUTS`, status `S`, `fmt()` dan `parse()`, model `calc()`, `renderSide()`, `setVal()`, `loadSource()`, tabel `DER`, `SPECS`, `TASKS`, `renderSDD()`, inkuiri, `update()` | Membuka objek `window.APP` agar dibaca skrip 3D |
| Skrip 2 (modul three.js) | Adegan, cahaya, kamera + OrbitControls, blok tanah, peralatan, sumber (`SRCDEF` dengan `build()` dan `spawn()`), sistem partikel bershader, kotak SDD (`REG`), label CSS2D, loop animasi | Hanya membaca `APP.S` dan `APP.S.o`; tidak menghitung fisika sendiri |
| Skrip 3 (JS biasa) | Tombol “Lihat di lab” dan penanda navigasi aktif | — |

**Aliran data:** masukan diubah → `setVal()` → `update()` → `calc()` menghasilkan objek hasil `S.o` → ringkasan, tabel, dan SDD digambar ulang. Loop 3D membaca `S.o` setiap frame dan memperbarui label setiap 5 frame. Mengganti sumber menaikkan `APP.gen`, sehingga adegan sumber dibangun ulang dan semua partikel dikosongkan.

**Aturan penting untuk pembangun ulang:**

- Fisika hanya dihitung di `calc()`. Tampilan 3D tidak boleh punya rumus sendiri.
- Nilai yang ditolak validasi tidak pernah masuk ke `S.in`.
- Tabel, ringkasan, dan uji SPEC semuanya membaca objek hasil yang sama, sehingga angkanya selalu konsisten.
- Langkah animasi dibatasi maks. 0,05 s per frame agar tidak melompat saat tab tidak aktif.

## 9. Catatan terbuka dan prompt rekonstruksi

### 9.1 Temuan di kode proto 23 yang perlu diperbaiki atau dicek

- [ ] **Salah tulis di substitusi rumus 6b** (mode Universitas): teks menampilkan “6,45 × …”. Seharusnya γ/(γ−1) = 1,29/0,29 ≈ 4,45. Perhitungannya sudah benar; yang salah hanya teks tampilannya.
- [ ] **Teks langkah Plan** menyebut “HTML5 Canvas + JavaScript murni”, padahal tampilan 3D memakai three.js (WebGL). Samakan teksnya.
- [ ] **Aturan wujud** masih sementara karena bagian 5 PDF belum ada. Wilayah T ≥ T\_c dengan P < P\_c dianggap gas. Perlu diputuskan apakah cukup untuk SMA.
- [ ] **Nilai u** (serapan CO₂ per m³ beton) dan semua nilai awal sumber masih contoh. Ganti dengan data dari literatur atau data penelitianmu.
- [ ] **Variabel tambahan** (α, u, M\_CaO, M\_CaCO₃, rumus 13–15) belum ada di dokumen variabel resmi. Masukkan ke dokumen itu atau hapus tanda *tambahan*.
- [ ] SPEC-03 tidak punya kotak di 3D. Kotak centang Tasks juga tidak memengaruhi apa pun (hanya tampilan).
- [ ] Tampilan 3D butuh internet untuk memuat three.js. Bila akan dipakai di kelas tanpa internet, pustakanya perlu disimpan bersama file.

### 9.2 Pertanyaan perencanaan yang masih terbuka

- [ ] Metode capture: cukup satu angka η, atau dibedakan (amina, adsorpsi, membran)?
- [ ] Neraca energi: perlu grafik perbandingan kWh/ton antarsumber, atau angka saja cukup?
- [ ] Perlu diagram fase CO₂ (P–T) dengan titik kondisi reservoir?
- [ ] Pengotor gas (CO, partikulat, uap air) perlu ditampilkan per sumber?
- [ ] Limbah kopi: dekomposisi saja, atau tambahkan opsi pembakaran ampas?
- [ ] Data massa CO₂: tetap diisi manual, atau tambahkan tabel data bawaan?

### 9.3 Prompt untuk membangun ulang

Serahkan prompt berikut bersama dokumen ini kepada AI atau orang yang membantu:

```
Bangun satu file HTML mandiri "Lab Virtual CCUS: CO₂ menjadi Beton" persis sesuai dokumen spesifikasi terlampir (bagian 1–8).

Urutan kerja (SDD):
1. Baca bagian 4 (variabel) dan 5 (rumus). Tulis fungsi calc(input) yang mengembalikan semua variabel turunan, lalu uji dengan uji manual di bagian 6 sebelum membuat tampilan.
2. Buat panel masukan sesuai tabel 4.1: slider + kotak isian, koma desimal, validasi syarat nilai (ditolak = merah, nilai lama tetap dipakai).
3. Buat ringkasan, tabel rumus & hasil, tabel konstanta (bagian 7.1). Mode Universitas menampilkan substitusi angka dan rumus 6b.
4. Buat diorama 3D dengan three.js 0.160.0 dari jsdelivr (bagian 7.2–7.3): blok tanah terpotong, sumber yang bisa diganti, absorber, kompresor, percabangan, pabrik beton, sumur dan reservoir yang kedalamannya mengikuti h, garis h_min. Pembagian partikel memakai akumulator agar tepat mengikuti η dan α. 3D hanya membaca hasil calc().
5. Buat bagian Proses SDD (5 langkah) dan kotak SPEC di 3D (bagian 6 dan 7.4), dengan uji PASS/FAIL/tunggu otomatis.
6. Buat mode inkuiri dengan log dan ekspor CSV (bagian 7.5).
7. Terapkan gaya tema malam (bagian 7.6), bahasa Indonesia, responsif, dan pesan cadangan bila WebGL gagal.
8. Perbaiki temuan di bagian 9.1.

Jangan menambah rumus atau angka yang tidak ada di dokumen. Bila ada yang tidak jelas, catat sebagai pertanyaan, jangan menebak.
```
