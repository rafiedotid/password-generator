# Password Generator

🌐 **Coba langsung: https://rafiedotid.github.io/password-generator/**

Buat password kuat secara acak. Password dibuat di browser dengan `crypto.getRandomValues` — tidak dikirim ke server mana pun.

## Cara pakai

1. Klik **Putar Kombinasi** untuk membuat password baru.
2. Atur **panjang** (8–64 karakter) dan jenis karakter: huruf kecil, huruf besar, angka, simbol.
3. Centang **hindari karakter mirip** kalau password bakal diketik manual (l, 1, I, O, 0 dihapus).
4. Klik **Salin** untuk menyalin password.

## Fitur

- Acak kriptografis (`crypto.getRandomValues`), bukan `Math.random`.
- Setiap jenis karakter yang dipilih dijamin muncul minimal sekali.
- Meter kekuatan berdasarkan perkiraan entropi (bit): Lemah / Sedang / Kuat / Sangat kuat.
- 100% berjalan di browser — tanpa server, tanpa daftar.

## Lisensi

MIT — lihat file `LICENSE`.

Dibuat oleh [rafiedotid](https://github.com/rafiedotid), sponsored by [Mirai Pedia](https://mirai-pedia.com).
