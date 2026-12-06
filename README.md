# Kamus Mini: Terjemahan Inggris ke Indonesia

Kamus Mini adalah program desktop dengan tampilan GUI yang dibuat memakai Java.
Pengguna mengetik sebuah kata bahasa Inggris, lalu program menampilkan
artinya dalam bahasa Indonesia. Seluruh data kata disimpan dengan kelas
java.util.HashMap.

## Tim Pengembang
| Nama | NIM |
|------|-----|
| (Fredy Yusuf Habibi S) | (202510370110279) |
| (Thoyfatul Najiyah) | (202510370110292) |

## Kemampuan Program
- **Cari arti lewat GUI:** isi kolom Kata, lalu tekan tombol Terjemahkan,
  dan arti kata tampil di kolom Terjemahan.
- **Penyimpanan dengan HashMap:** kata Inggris menjadi key, sedangkan arti
  bahasa Indonesia menjadi value, sehingga pencarian dilakukan dengan get().
- **Koleksi kata:** tersedia (jumlah) kosakata Inggris dan terjemahannya.
- **Penanganan exception:** bila get(k) mengembalikan null, program
  menampilkan peringatan "Kata tidak ada di kamus".

## Cuplikan Layar

Saat kata berhasil ditemukan:

![Kata ditemukan](kata_ditemukan.png)

Saat kata tidak ada di kamus:

![Kata tidak ada](kata_tidak_di_temukan.png)

## Menjalankan Program
Buka proyek dengan IntelliJ IDEA, lalu jalankan file KamusMini.java.
