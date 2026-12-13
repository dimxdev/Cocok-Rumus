[English](README.md) | **Bahasa Indonesia**

# Cocok Rumus

Cocok Rumus adalah permainan kartu memori desktop yang ditulis dengan Java dan Swing. Pemain membuka dua kartu sekaligus dan mencoba memasangkan kartu yang menampilkan nama sebuah konsep matematika dengan kartu yang menampilkan rumusnya, misalnya "Hukum Pythagoras" dengan a kuadrat ditambah b kuadrat sama dengan c kuadrat. Pasangan kartu berasal dari daftar 20 rumus bawaan yang juga ditampilkan pada menu Kamus di dalam permainan.

Permainan ini ditujukan bagi pelajar yang ingin menghafal rumus umum geometri, aljabar, dan kombinatorika dengan cara yang lebih menyenangkan daripada membaca daftar. Proyek ini dibuat oleh tim beranggotakan tiga orang sebagai latihan membangun aplikasi GUI dengan Java berorientasi objek.

## Tampilan

### Menu utama
![Menu](screenshots/menu.png)

### Mode Easy
![Game Easy](screenshots/game-easy.png)

### Mode Hard
![Game Hard](screenshots/game-hard.png)

### Kamus
![Kamus](screenshots/kamus.png)

## Fitur

- Mencocokkan kartu: setiap ronde mengacak 20 pasangan nama dan rumus, dan pemain membuka dua kartu sekaligus. Pasangan yang cocok tetap terbuka.
- Dua tingkat kesulitan: Easy dengan 16 kartu dan Hard dengan 36 kartu.
- Pengatur waktu selama satu ronde, dengan tombol main dan jeda, serta penghitung jumlah percobaan.
- Skor di akhir ronde yang dihitung dari jumlah kartu pada level tersebut, waktu yang dipakai, dan jumlah percobaan (percobaan yang lebih sedikit dan waktu yang lebih singkat menghasilkan skor yang lebih tinggi).
- Tabel skor tertinggi yang menyimpan 10 skor teratas, disimpan ke `high_scores.txt` di folder home pengguna.
- Dialog untuk menang, keluar, dan kembali ke menu utama.
- Layar tambahan: Kamus (20 rumus), Aturan Bermain, dan About Us (anggota tim).

## Teknologi

- Java (dapat dikompilasi dengan JDK terbaru; README lama menyebut Java 8 atau lebih baru)
- Java Swing untuk antarmuka grafis
- Desain berorientasi objek, dengan kelas terpisah untuk mesin permainan, kartu, pengatur waktu, dan setiap dialog

## Cara kerja

- `GameEngine` membuat pasangan dengan mengacak angka 1 sampai 20 dan memetakan kartu `Nama(i)` ke kartu `Rumus(i)`. Sebuah thread latar belakang memantau kartu yang aktif. Ketika dua kartu diklik, kedua kartu dibuka, menunggu setengah detik, lalu tetap terbuka jika berpasangan atau dibalik kembali jika tidak.
- `CardsPanel` dan `Card` menggambar kartu dan menangani klik, memakai gambar di `src/images`.
- `PapanPermainan` adalah papan permainan dengan panel samping (waktu, percobaan, skor tertinggi). `Timer` menghitung waktu yang berjalan.
- `CocokRumus` adalah titik masuk program. Kelas ini membuka menu utama melalui `menu.UkuranFrame`.

## Struktur proyek

```
CocokRumus.jar         JAR siap pakai
screenshots/           gambar untuk README ini
src/
  CocokRumus.java      titik masuk program
  game/                mesin permainan, kartu, papan, timer, dialog, level
  menu/                menu utama dan frame
  aboutus/             panel About Us
  rules/               panel Aturan Bermain
  kamus/               kamus rumus
  images/              gambar kartu, latar belakang, dan ikon
```

## Memulai

### Prasyarat

Java Runtime Environment (untuk menjalankan JAR) atau JDK (untuk mengompilasi dari kode sumber).

### Menjalankan JAR

```bash
java -jar CocokRumus.jar
```

### Kompilasi dari kode sumber

Kode memuat gambar dari class path, sehingga `src` harus ikut dimasukkan ke class path di samping kelas hasil kompilasi.

```bash
javac -encoding UTF-8 -d bin $(find src -name "*.java")
java -cp bin:src CocokRumus
```

Di Windows, gunakan `;` sebagai pengganti `:` pada class path (`-cp bin;src`).

## Tim

Dikembangkan oleh:

- [@dimxdev](https://github.com/dimxdev)
- [@Alfe1n](https://github.com/Alfe1n)
- [@Jrew14](https://github.com/Jrew14)

## Konteks

Proyek tim yang dibuat saat belajar membangun aplikasi Java berbasis GUI.

## Lisensi

Dibuat untuk keperluan edukasi. Dilarang diperjualbelikan ulang tanpa izin.
