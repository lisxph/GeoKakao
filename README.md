
# GeoKaKao

**Dinamika Spasio-Temporal Luas, Produksi, dan Produktivitas Kakao di Provinsi Lampung Tahun 2019–2023 Berbasis WebGIS**

## Deskripsi Proyek

GeoKaKao merupakan aplikasi Web Geographic Information System (WebGIS) yang dikembangkan untuk memvisualisasikan dan menganalisis dinamika luas areal, produksi, dan produktivitas kakao di Provinsi Lampung selama periode 2019–2023.

Aplikasi ini menggunakan unit analisis kabupaten/kota dengan metode tren dan perubahan antarwaktu. GeoKaKao juga menyajikan informasi persebaran fasilitas pascapanen kakao serta perkembangan harga produsen kakao sebagai informasi pendukung.

Pengembangan aplikasi ini bertujuan untuk membantu Dinas Perkebunan Provinsi Lampung dan pemerintah kabupaten/kota dalam melakukan pemantauan dan evaluasi perkembangan komoditas kakao berdasarkan informasi spasial dan temporal.

## Identitas Kelompok

Proyek Akhir Mata Kuliah Sistem Informasi Geografis  
Program Studi S1 Ilmu Komputer  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Lampung - 2026

**Kelompok IK-13**

1. Elisa Tisya Nugraha (2417051018)
2. Alyssa Putri Hermawan (2417051051)
3. Ikbal Feri Amanda (2417051031)
4. 
## Fitur Utama

- Peta interaktif wilayah kabupaten/kota di Provinsi Lampung.
- Visualisasi distribusi luas areal perkebunan kakao.
- Visualisasi distribusi produksi kakao.
- Visualisasi produktivitas kakao.
- Pemetaan potensi pengembangan komoditas kakao.
- Persebaran tujuh titik fasilitas pascapanen dan pengolahan kakao.
- Slider waktu untuk menampilkan perkembangan data tahun 2019–2023.
- Grafik perkembangan harga produsen kakao.
- Informasi statistik komoditas kakao berdasarkan wilayah.
- Pengujian pembaruan periode menggunakan data simulasi tahun 2024.


## Sumber Data

| Data | Sumber |
|---|---|
| Luas areal kakao 2019–2023 | [Satu Data Lampung](https://opendata.lampungprov.go.id/dataset/luas-areal-kakao-20192023) |
| Produksi kakao 2019–2023 | [Satu Data Lampung](https://opendata.lampungprov.go.id/dataset/produksi-kakao-20192023) |
| Produktivitas kakao 2019–2023 | [Satu Data Lampung](https://opendata.lampungprov.go.id/dataset/produktivitas-kakao-20192023) |
| Batas administrasi kabupaten/kota | [Badan Informasi Geospasial](https://tanahair.indonesia.go.id/portal-web/) |
| Harga produsen kakao | [Statistik Harga Komoditas Pertanian Tahun 2024](https://satudata.pertanian.go.id/assets/docs/publikasi/BUKU_STATISTIK_HARGA_KOMODITAS_PERTANIAN_TAHUN_2024_VINAL.pdf) |
| Fasilitas pascapanen kakao | Digitasi mandiri berdasarkan citra satelit, Google Maps, dan informasi pendukung |

## Cara Instalasi dan Menjalankan Aplikasi

### 1. Clone Repository

```bash
git clone https://github.com/lisxph/GeoKakao.git
```

### 2. Masuk ke Direktori Proyek

```bash
cd GeoKakao/WEBGIS_DINAMIS
```

### 3. Jalankan Aplikasi

- Buka folder proyek menggunakan Visual Studio Code.
- Instal ekstensi Live Server apabila belum tersedia.
- Buka file halaman utama aplikasi.
- Klik kanan, kemudian pilih **Open with Live Server**.
- Aplikasi akan ditampilkan melalui browser.

Pastikan koneksi internet tersedia untuk mengakses pustaka eksternal dan basemap yang digunakan.


## Data Simulasi

Data tahun 2024 merupakan data simulasi yang digunakan untuk menguji kemampuan pembaruan data, responsivitas slider waktu, dan perubahan visualisasi peta pada WebGIS.

Data tersebut diberi label **SIMULASI** dan bukan merupakan data statistik resmi tahun 2024.

## Live Demo

Aplikasi GeoKaKao dapat diakses melalui tautan berikut:

**[Akses WebGIS GeoKaKao](https://geokakao.infinityfreeapp.com/?i=2)**


