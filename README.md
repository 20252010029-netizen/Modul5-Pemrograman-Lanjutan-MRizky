# Modul 5 - Pemrograman Lanjutan

Repository ini berisi contoh latihan Python untuk materi Modul 5, khususnya tentang tipe data, casting (konversi tipe data), input pengguna, konversi koleksi, dan penanganan error.

Repository ini cocok untuk pemula yang sedang belajar dasar Python karena setiap file memuat contoh yang sederhana dan mudah dicoba.

## Materi yang Dipelajari

- Tipe data dasar: integer, float, string, dan boolean
- Casting implisit dan eksplisit
- Konversi tipe data dari input pengguna
- Konversi antara `list`, `tuple`, `set`, dan `dict`
- Penanganan error dengan `try-except`
- Latihan penggunaan casting

## Daftar File

| File | Keterangan |
|---|---|
| `TipeData.py` | Contoh tipe data dasar Python |
| `CastingImplisit.py` | Contoh perubahan tipe data secara implisit |
| `CastingEksplisit.py` | Contoh konversi tipe data secara eksplisit |
| `CastingInput.py` | Menggunakan hasil input dalam perhitungan |
| `CastingInt().py` | Contoh konversi ke integer |
| `CastingPloat().py` | Contoh konversi ke float (nama file mengikuti contoh modul) |
| `CastingStr().py` | Contoh konversi ke string |
| `KonversiList().py` | Contoh konversi menjadi list |
| `KonversiTuple().py` | Contoh konversi menjadi tuple |
| `KonversiSet().py` | Contoh konversi menjadi set |
| `KonversiDict().py` | Contoh konversi menjadi dictionary |
| `ErrorHandeling.py` | Contoh penanganan error (nama file mengikuti contoh modul) |
| `LatihanCasting.py` | Latihan menghitung luas dengan casting |
| `LatihanCasting2.py` | Latihan casting tambahan |

Catatan: beberapa nama file pada repository ini menggunakan tanda kurung atau ejaan yang tidak biasa, misalnya `CastingPloat().py` dan `ErrorHandeling.py`. Nama tersebut sengaja dipertahankan agar sesuai dengan file asli dari modul.

## Persyaratan

- Python 3
- Terminal atau Command Prompt
- Editor teks atau IDE, misalnya VS Code

## Cara Menjalankan

1. Pastikan Python sudah terpasang:

   ```bash
   python --version
   ```

2. Buka terminal, lalu masuk ke folder project:

   ```bash
   cd "lokasi/folder/project"
   ```

3. Jalankan salah satu file. Contoh:

   ```bash
   python TipeData.py
   ```

   Jika nama file mengandung tanda kurung, tulis nama file lengkap dengan tanda kutip pada terminal:

   ```bash
   python "CastingInt().py"
   ```

Beberapa program meminta input dari pengguna. Ketik nilai yang diminta lalu tekan Enter.

## Contoh Output

Contoh untuk `TipeData.py`:

```text
# Program hanya menampilkan nilai ketika diprint
10
3.14
Hai
True
```

Output yang sebenarnya dapat berbeda bergantung pada isi program yang dijalankan. Beberapa file juga belum menggunakan `print()` dan dapat terlihat tidak menghasilkan output.

## Penanganan Error

Python dapat menampilkan pesan error ketika program menerima data yang tidak sesuai. Pada materi ini, `try-except` digunakan untuk menangkap error tertentu agar program tidak berhenti secara tiba-tiba dan dapat menampilkan pesan yang lebih mudah dipahami.

## Tips untuk Pemula

- Jalankan satu file pada satu waktu.
- Baca komentar pada file untuk memahami alur program.
- Coba ubah nilai atau input, lalu jalankan kembali untuk melihat hasilnya.
- Jika muncul error, periksa baris yang disebutkan pada pesan error dan jenis data yang digunakan.
- Simpan perubahan pada editor sebelum menjalankan file.

## Lisensi

Project ini dibuat untuk keperluan pembelajaran. Sesuaikan lisensi jika repository nanti akan digunakan atau dibagikan secara publik.
