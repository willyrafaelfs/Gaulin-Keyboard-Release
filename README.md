<p align="center">
  <img src="assets/banner.png" alt="Gaulin Keyboard: ketik baku, kirim gaul" width="100%">
</p>

<p align="center">
  <a href="https://github.com/willyrafaelfs/Gaulin-Keyboard-Release/releases/latest"><img src="https://img.shields.io/github/v/release/willyrafaelfs/Gaulin-Keyboard-Release?style=for-the-badge&label=Unduh%20APK&color=6A3DE8&logo=android&logoColor=white" alt="Unduh APK"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/AI-Gemini-8B5CF6?logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Bahasa-Indonesia-E11D48" alt="Bahasa Indonesia">
  <img src="https://img.shields.io/github/downloads/willyrafaelfs/Gaulin-Keyboard-Release/total?label=Unduhan&color=6A3DE8" alt="Jumlah unduhan">
</p>

**Gaulin Keyboard** adalah keyboard Android yang menulis ulang kalimat baku bahasa Indonesia menjadi gaya **Jaksel** atau **Wibu**. Ketik seperti biasa, pilih gayanya, lalu tekan **Ubah**. Hasilnya bisa langsung dipakai di aplikasi chat mana pun.

## Contoh

<table>
  <tr>
    <td><b>Baku</b></td>
    <td>Saya sedang mempertimbangkan keputusan ini dengan matang.</td>
  </tr>
  <tr>
    <td><b>Jaksel</b></td>
    <td>Literally gue lagi mikirin banget sih soal decision ini, jujurly agak overthinking tapi yaudah lah ya.</td>
  </tr>
  <tr>
    <td><b>Wibu</b></td>
    <td>Etto... watashi lagi mikirin keputusan ini dengan matang banget desu, yabai ne~ (◕‿◕)</td>
  </tr>
</table>

## Tampilan

<table>
  <tr>
    <td align="center"><img src="screenshots/jaksel.png" width="240" alt="Pratinjau hasil gaya Jaksel di atas keyboard"><br><sub><b>Gaya Jaksel</b></sub></td>
    <td align="center"><img src="screenshots/wibu.png" width="240" alt="Pratinjau hasil gaya Wibu di atas keyboard"><br><sub><b>Gaya Wibu</b></sub></td>
    <td align="center"><img src="screenshots/mengetik.png" width="240" alt="Mengetik dengan popup huruf di atas jari"><br><sub><b>Mengetik</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/model.png" width="240" alt="Daftar model Gemini yang bisa dipilih"><br><sub><b>Pilih model Gemini</b></sub></td>
    <td align="center"><img src="screenshots/pengaturan.png" width="240" alt="Layar pengaturan Gaulin Keyboard"><br><sub><b>Pengaturan</b></sub></td>
    <td align="center"><img src="screenshots/simbol.png" width="240" alt="Layar angka dan simbol"><br><sub><b>Angka &amp; simbol</b></sub></td>
  </tr>
</table>

## Fitur

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/icons/wand.svg" width="32" alt=""><br>
      <b>Ubah dalam satu ketukan</b><br>
      Pilih Jaksel atau Wibu, tekan <b>Ubah</b>. Teks yang dipilih, atau seluruh isi kolom, langsung ditulis ulang.
    </td>
    <td width="50%" valign="top">
      <img src="assets/icons/eye.svg" width="32" alt=""><br>
      <b>Pratinjau sebelum dipakai</b><br>
      Hasil tampil di atas keyboard dan baru menggantikan teks setelah <b>Pakai</b> ditekan.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="assets/icons/sparkles.svg" width="32" alt=""><br>
      <b>AI dengan kamus cadangan</b><br>
      Dengan API key Gemini, kalimat ditulis ulang secara natural. Tanpa key atau internet, kamus offline tetap bekerja.
    </td>
    <td valign="top">
      <img src="assets/icons/sliders.svg" width="32" alt=""><br>
      <b>Pilih model sendiri</b><br>
      Daftar model diambil langsung dari akun Gemini, dan label hasil menunjukkan model yang menjawab.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="assets/icons/keyboard.svg" width="32" alt=""><br>
      <b>Tata letak QWERTY standar</b><br>
      Huruf, angka &amp; simbol, shift dan caps lock, kapital otomatis di awal kalimat, serta hapus berulang saat ditahan.
    </td>
    <td valign="top">
      <img src="assets/icons/zap.svg" width="32" alt=""><br>
      <b>Nyaman diketik cepat</b><br>
      Huruf masuk begitu jari menyentuh tombol, dengan popup huruf di atas jari dan efek tekan instan.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="assets/icons/shield.svg" width="32" alt=""><br>
      <b>Privasi terjaga</b><br>
      API key disimpan terenkripsi di perangkat. Kolom password tidak bisa diterjemahkan, dan teks hanya dikirim ke AI saat <b>Ubah</b> ditekan.
    </td>
    <td valign="top">
      <img src="assets/icons/contrast.svg" width="32" alt=""><br>
      <b>Tema terang &amp; gelap</b><br>
      Tampilan keyboard dan pengaturan mengikuti tema perangkat.
    </td>
  </tr>
</table>

## <img src="assets/icons/download.svg" width="26" alt=""> Cara pasang

1. Unduh file `.apk` terbaru dari halaman [Releases](https://github.com/willyrafaelfs/Gaulin-Keyboard-Release/releases/latest), lalu buka untuk memasang. Izinkan pemasangan dari sumber tidak dikenal bila diminta.
2. Buka aplikasi **Gaulin Keyboard**, ketuk **Buka pengaturan keyboard**, lalu aktifkan **Gaulin (Jaksel/Wibu)**.
3. Ketuk **Pilih keyboard**, lalu pilih **Gaulin**.
4. *(Opsional)* Buat API key gratis di [Google AI Studio](https://aistudio.google.com/apikey), tempel di aplikasi, tekan **Simpan**, lalu pilih model pada daftar **Model Gemini**.
5. Buka aplikasi chat apa saja, ketik kalimat baku, pilih gayanya, tekan **Ubah**, lalu **Pakai**.

## <img src="assets/icons/phone.svg" width="26" alt=""> Kebutuhan

<table>
  <tr><td><b>Sistem</b></td><td>Android 8.0 (Oreo) atau lebih baru</td></tr>
  <tr><td><b>Internet</b></td><td>Hanya untuk mode AI; mode kamus bekerja offline</td></tr>
  <tr><td><b>API key</b></td><td>Opsional, API key Gemini dari Google AI Studio</td></tr>
</table>
