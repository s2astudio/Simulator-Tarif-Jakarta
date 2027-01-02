# Simulator Tarif Jakarta

Gim web semi 3D untuk menghitung ongkos Transjakarta, Mikrotrans, Transjabodetabek, MRT, dan LRT Jakarta dengan tarif yang berlaku mulai 2 Januari 2027.

Versi 2.0: daftar rute dan pencari rute bisa disaring dengan centang per jenis layanan.

Situs statis, tanpa database. Cukup aktifkan GitHub Pages dari branch `main`, folder `/ (root)`.

- `index.html`: halaman dan seluruh logika
- `rute.json`, `halte.json`: data rute dan halte dari GTFS Transjakarta (berkas 20 November 2026), tarif dan tabel MRT dan LRT dari JakLingko (31 Desember 2026)
- `kicir.mp3`: nada saat sampai tujuan
- `vendor/three.min.js`: three.js r128 (lisensi MIT)

Ini bukan kalkulator resmi. Cek tarif di https://jaklingkoindonesia.co.id/simulasi-tarif
