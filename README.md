# Mood Drink

Program command line sederhana berbasis Python yang merekomendasikan minuman sesuai mood.

## Fitur

1. Rekomendasi minuman berdasarkan mood
2. Melihat daftar mood dan minumannya
3. Menambah mood baru
4. Menghapus mood
5. Melihat riwayat rekomendasi
6. Keluar dari program

## Daftar Mood Bawaan

| Mood | Minuman |
|---|---|
| senang | Es Teh Manis |
| sedih | Cokelat Hangat |
| lelah | Kopi Latte |
| semangat | Jus Jeruk |
| galau | Boba Brown Sugar |
| relax | Teh Chamomile |

## Cara Menjalankan

Pastikan Python 3 sudah terpasang.

```bash
git clone https://github.com/tegarprasetya-byte/MoodDrink.git
cd MoodDrink
python mooddrink/mooddrink.py
```

Pilih menu dengan mengetik angka 1 sampai 6.

## Catatan

- Riwayat rekomendasi disimpan di `riwayat.txt`, pada folder tempat program dijalankan.
- Mood yang ditambah atau dihapus hanya berlaku selama program berjalan.
- Gunakan huruf kecil saat menambah mood baru agar bisa ditemukan di menu rekomendasi.
