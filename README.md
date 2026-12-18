<p align="center">
  <img src="gambar/ikon.png" alt="Ikon Notchi" width="104">
</p>

<h1 align="center">Notchi</h1>

<p align="center">
  <b>Notch MacBook Anda, kini jadi pusat kendali.</b><br>
  Musik, acara hari ini, perapian folder, suhu, timer, AI Chat, dan banyak lagi — satu panel yang turun dari notch.
</p>

<p align="center">
  <a href="https://notchi.rlyno.web.id/"><b>Situs web</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/rlyno/notchi/releases/latest"><b>Unduh versi terbaru</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/rlyno/notchi/issues">Laporkan masalah</a>
</p>

<p align="center">
  <a href="https://github.com/rlyno/notchi/releases/latest"><img src="https://img.shields.io/github/v/release/rlyno/notchi?style=flat-square&amp;label=versi&amp;color=4f7df3" alt="Versi terbaru"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B-black?style=flat-square&amp;logo=apple&amp;logoColor=white" alt="macOS 26 atau lebih baru">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%26%20Intel-black?style=flat-square" alt="Apple Silicon & Intel">
  <img src="https://img.shields.io/badge/freeware-gratis-2ea44f?style=flat-square" alt="Gratis">
  <img src="https://img.shields.io/badge/telemetri-tidak%20ada-2ea44f?style=flat-square" alt="Tanpa telemetri">
</p>

<p align="center">
  <img src="gambar/01-sayap-timer.png" alt="Notch yang diam dengan sisa waktu Pomodoro di samping kamera" width="620">
</p>

**Semuanya berjalan di Mac Anda.** Tanpa akun, tanpa telemetri, tanpa iklan. Notchi tidak
menyentuh jaringan kecuali Anda sendiri yang menyalakan pemeriksa versi, Cuaca, atau AI Chat —
dan AI Chat mengirim pesan langsung ke penyedia pilihan Anda, tidak lewat server Notchi.

<p align="center">
  <img src="gambar/02-dashboard.png" alt="Modul Dashboard" width="49%">
  <img src="gambar/07-sistem.png" alt="Modul Sistem" width="49%">
  <img src="gambar/06-sensor.png" alt="Modul Sensor" width="49%">
  <img src="gambar/08-fokus.png" alt="Modul Fokus" width="49%">
</p>

Seluruh fitur, FAQ, dan tangkapan layar lainnya ada di situs web:
**[notchi.rlyno.web.id](https://notchi.rlyno.web.id/)**. Halaman ini versi ringkasnya.

## Baru di 1.4.0

- **AI Chat di notch** — tanya Claude, Gemini, layanan yang kompatibel dengan OpenAI, atau Ollama
  di Mac ini, langsung dari notch, plus mode **Terjemah** untuk 20 bahasa. Bila Claude Code sudah
  terpasang, AI Chat memakai login-nya — tanpa kunci API.
- **Claude Code di notch** — saat Claude Code minta izin atau bertanya, notch membuka dengan kartu
  yang bisa dijawab di situ, lalu mengabarkan saat Claude selesai.
- **Teleprompter** — naskah bergulir tepat di bawah kamera, kecepatannya dalam kata per menit dan
  bisa diubah sambil membaca, supaya mata tetap dekat lensa.
- **Rapat berikutnya** — lima menit sebelum rapat Zoom, Google Meet, Teams, Webex, atau FaceTime,
  notch diam menampilkan ikon video dan sisa menitnya, dengan tombol **Gabung**.
- **Pengingat kesehatan** — istirahatkan mata (aturan 20-20-20), bergerak, dan minum; mati secara
  bawaan dan bisa diatur di **Pengaturan → Fokus**.
- **Perkecil foto dan PDF di Rak** — klik kanan berkas di rak → *Perkecil*; aslinya tidak disentuh.

## Unduh

1. Unduh `Notchi.dmg` dari [halaman rilis terbaru](https://github.com/rlyno/notchi/releases/latest).
2. Buka `.dmg`, lalu seret **Notchi** ke folder **Applications**.
3. Buka **Terminal**, salin-tempel baris ini, lalu tekan Enter:

   ```bash
   xattr -rd com.apple.quarantine /Applications/Notchi.app
   ```

4. Buka Notchi. Panelnya muncul di notch — tekan `⌥⌘N` atau klik notch untuk membukanya.

Langkah 3 sifatnya **sementara**: ia menghapus tanda *quarantine* yang dipasang macOS pada
aplikasi unduhan. Tidak mau menyentuh Terminal? Lewati langkah itu, buka Notchi, lalu saat macOS
menolaknya buka **System Settings → Privacy & Security** dan tekan **Open Anyway**.

Mulai 1.1, memperbarui jauh lebih mudah: nyalakan pemeriksaan versi di **Pengaturan → Umum**, dan
saat versi baru ada tekan **Unduh & pasang**. Izin dan setelan Anda tetap utuh.

Pemakai macOS 14 dan 15 berhenti di [0.9.3](https://github.com/rlyno/notchi/releases/tag/v0.9.3),
yang tetap tersedia.

## Yang bisa dilakukan

Tiga belas modul, dan tiap modul bisa dimatikan serta diurutkan ulang di **Pengaturan → Modul**.

| Modul | Isi |
| --- | --- |
| **Dashboard** | Kisi kartu dengan empat profil — Cepat, Kerja, Pribadi, Fokus — berisi musik, acara, pintasan, dan sakelar cepat |
| **Hari Ini** | Garis waktu satu jalur: acara, pengingat, tugas, dan penanda tidur |
| **Fokus** | Pomodoro, stopwatch dengan putaran, alarm jam yang bisa diketik waktunya, dan pengingat istirahat mata, bergerak, serta minum |
| **Sistem** | CPU, GPU, memori, penyimpanan, jaringan, kesehatan baterai beserta jumlah siklusnya, dan lima proses terberat |
| **Sensor** | Suhu tiap sensor, sparkline, keadaan termal mesin, dan RPM kipas; kontrol kipas — Otomatis, RPM tetap, atau kurva berbasis sensor — lewat helper |
| **Rapikan** | Pindai folder yang berantakan, tinjau rencananya, rapikan, dan batalkan kapan saja |
| **Rak** | Jatuhkan berkas ke notch dan ia menunggu di rak; foto dan PDF di rak bisa diperkecil |
| **Papan Klip** | Riwayat salinan — perekamannya mati sampai Anda menyalakannya |
| **Bluetooth** | Perangkat yang dipasangkan beserta baterainya, tanpa izin apa pun |
| **AI Chat** | Tanya Claude, Gemini, layanan kompatibel OpenAI, atau Ollama; plus mode Terjemah untuk 20 bahasa |
| **Claude Code** | Izin dan pertanyaan Claude Code muncul sebagai kartu di notch, dan notch mengabarkan saat Claude selesai |
| **Teleprompter** | Naskah yang bergulir tepat di bawah kamera, supaya mata tetap dekat lensa |
| **Menu Bar** | Menyembunyikan dan menata item menu bar (di macOS 27 fitur ini diurus macOS sendiri) |

Di luar modul:

- **Panel notch** — diintip saat kursor lewat, dibuka dengan klik, `⌥⌘N`, atau usapan dua jari ke
  bawah. Di Mac tanpa notch ia jadi pil mengambang di tengah atas layar.
- **Notch yang diam** — mengabarkan satu hal pada satu waktu: lagu yang diputar (berwarna
  sampulnya), sisa waktu Pomodoro, kabel daya yang dicolok, kamera atau mikrofon yang sedang
  dipakai, headphone Bluetooth yang baru tersambung, perubahan volume, unduhan yang selesai, dan
  rapat daring yang segera dimulai — dengan tombol **Gabung**. Saat tidak mengabarkan apa pun, ia
  tersembunyi di balik notch — tidak ikut terpotret, dan tidak ikut meluncur saat Desktop digeser.
- **Sematkan** (`⌥⌘P`) supaya panel tetap terbuka, atau **tidurkan** (`⌥⌘S`) saat sedang mengganggu.
- Setelan opsional di **Pengaturan → Notch**, semuanya mati sampai Anda nyalakan: **warna panel**,
  **cermin kamera** untuk berkaca sebelum rapat, **perubahan volume** di notch (bisa juga
  menggantikan indikator volume macOS), dan **unduhan selesai**.

<details>
<summary><b>Tampilan tiap modul</b></summary>

<br>

Tangkapan modul dengan data contoh (versi 1.1–1.3.3).

**Notch yang diam** — terlihat seperti notch asli, dan mengabarkan satu hal pada satu waktu. Di sini: Pomodoro yang berjalan.

<img src="gambar/01-sayap-timer.png" width="400" alt="Notch yang diam dengan sayap Pomodoro: lambang timer oranye di kiri kamera, sisa waktu di kanan">

**Dashboard**

<img src="gambar/02-dashboard.png" width="720" alt="Modul Dashboard pada profil Cepat">

**Hari Ini**

<img src="gambar/03-hari-ini.png" width="720" alt="Modul Hari Ini: garis waktu berisi tugas dan penanda waktu tidur">

**Rapikan**

<img src="gambar/04-rapikan.png" width="720" alt="Modul Rapikan: berkas lepas di Downloads">

**Menu Bar** — tampilan di macOS 26; di macOS 27 menu bar diurus macOS sendiri.

<img src="gambar/05-menu-bar.png" width="720" alt="Modul Menu Bar: delapan item di kiri pemisah akan disembunyikan, empat di kanan tetap terlihat">

**Sensor**

<img src="gambar/06-sensor.png" width="720" alt="Modul Sensor: suhu tertinggi, sparkline, dan RPM kipas">

**Sistem**

<img src="gambar/07-sistem.png" width="720" alt="Modul Sistem: CPU, memori, penyimpanan, jaringan, dan baterai">

**Fokus**

<img src="gambar/08-fokus.png" width="720" alt="Modul Fokus pada mode Pomodoro">

**Papan Klip**

<img src="gambar/09-papan-klip.png" width="720" alt="Modul Papan Klip">

**Rak**

<img src="gambar/10-rak.png" width="720" alt="Modul Rak">

**Bluetooth**

<img src="gambar/11-bluetooth.png" width="720" alt="Modul Bluetooth">

**Pengaturan → Modul**

<img src="gambar/12-pengaturan.png" width="720" alt="Jendela Pengaturan halaman Modul">

</details>

## Izin

Notchi meminta izin **hanya saat fiturnya dipakai**, tidak pernah saat dibuka pertama kali.
Semuanya bisa ditolak; yang mati hanya bagian itu.

| Izin | Untuk apa | Kapan diminta |
| --- | --- | --- |
| Akses folder | Membaca dan merapikan folder pilihan Anda, dan mengabarkan unduhan selesai | Saat folder ditambahkan, atau kabar unduhan dinyalakan |
| Kalender & Pengingat | Acara dan pengingat hari ini | Saat Anda menekan tombol izinnya |
| Kamera | Cermin kamera — hanya pratinjau, tidak ada yang direkam | Saat tombol kamera pertama ditekan |
| Accessibility | Menggantikan indikator volume macOS; menggeser item menu bar | Saat fitur itu dinyalakan |
| Automation (Music/Spotify) | Mengendalikan pemutar musik | Saat sumber musik dipatok di Pengaturan |
| Screen Recording | Menggambar item menu bar yang tersembunyi (Ice Bar) | Saat Ice Bar dinyalakan |
| Lokasi | Cuaca otomatis | Saat lokasi otomatis dipilih |

AI Chat dan Claude Code tidak meminta izin macOS. Memasang hook Claude Code mengubah
`~/.claude/settings.json` setelah Anda menekan tombolnya; salinan lamanya disimpan di sebelahnya.

**Tanpa izin sama sekali:** panel dan `⌥⌘N`, suhu dan kipas, modul Sistem dan Bluetooth, dan
seluruh kabar di notch yang diam selain unduhan — kabel daya, kamera atau mikrofon yang sedang
dipakai aplikasi lain, headphone yang tersambung, dan perubahan volume.

## Baik diketahui

- **Mengatur RPM kipas butuh daemon dipasang sekali** (`sudo`); modul Sensor menyediakan tombol
  untuk menyalin perintahnya. Tanpa itu, suhu dan RPM tetap terbaca — hanya kontrolnya yang belum
  aktif. Di Mac tanpa kipas (MacBook Air), modul Sensor menampilkan keadaan termal sebagai
  gantinya.
- **Nama sensor di Apple Silicon sebagian masih mentah** (`Tg05`, `TCMz`, …). Nama baru dipasang
  setelah ada bukti pembandingan sungguhan, bukan tebakan.
- **Modul Menu Bar** bergantung pada perilaku macOS yang tidak dijamin stabil antar versi, dan
  susun ulang item tidak berhasil pada semua aplikasi.
- **AI Chat, Claude Code, dan Teleprompter mati secara bawaan** — nyalakan dulu di
  **Pengaturan → Modul** (atau **Pengaturan → AI** untuk penyedia AI Chat).
- **Belum dinotarisasi**, karena itu ada langkah 3 di bagian Unduh.

<details>
<summary><b>Kontrol kipas</b></summary>

<br>

Daemon kipas dipasang dengan:

```bash
sudo /Applications/Notchi.app/Contents/Resources/install-helper.sh
```

Daemon memeriksa sidik salinan aplikasi yang dipasang, jadi jalankan lagi perintah itu setiap
kali Notchi diperbarui. Mencopotnya: `sudo …/Contents/Resources/uninstall-helper.sh`.

</details>

## Mencopot

Seret **Notchi** ke Trash. Setelan tersimpan di `~/Library/Preferences` dan
`~/Library/Application Support/Notchi` — hapus kalau ingin bersih total. Folder yang sudah
dirapikan tidak berubah; berkasnya tetap di tempat barunya.

## Umpan balik & tautan

| | |
| --- | --- |
| Situs web | <https://notchi.rlyno.web.id/> |
| Unduhan & rilis | <https://github.com/rlyno/notchi/releases/latest> |
| Laporan galat & usulan | <https://github.com/rlyno/notchi/issues> |

Laporan galat dan usulan lewat [Issues](https://github.com/rlyno/notchi/issues). Sertakan versi
macOS, model Mac, dan versi Notchi (ada di **Pengaturan → Umum**).

## Lisensi

Notchi adalah **freeware** — gratis dipakai, termasuk untuk keperluan komersial. Kode sumbernya
tertutup; repositori ini hanya berisi halaman unduhan, dokumentasi, dan pelacak isu.

Notchi ditulis dari nol. Ice dan boring.notch dipakai sebagai **referensi perilaku** saja — tidak
ada baris kode dari keduanya yang disalin.

© 2026 RLYNO
