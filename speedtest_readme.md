<div align="center">

# ⚡ SPEEDTEST
### *Uji Kecepatan Internet Real-Time, Akurat & Minimalis*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Powered_by-Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Single File](https://img.shields.io/badge/Architecture-Single_File-c4101b?style=for-the-badge)

**Speedtest** adalah aplikasi uji kecepatan internet berbasis web dalam **satu file HTML** dengan tema gelap-merah (*dark crimson*) yang dirancang untuk memberikan pengukuran *real-time* tanpa instalasi, tanpa iklan, dan penuh kontrol.

---

</div>

## ✨ Fitur Utama

| Fitur | Deskripsi |
| :--- | :--- |
| 🚀 **Pengukuran Live via Cloudflare** | Mengukur **Download**, **Upload**, **Ping**, **Jitter**, **Ping DL**, dan **Ping UL** langsung dari perangkat ke endpoint terdekat Cloudflare (`speed.cloudflare.com`). |
| 🎯 **Dual Gauge & Transisi Halus** | Tampilan gauge tunggal saat pengujian berjalan dan otomatis terbagi menjadi dua gauge (Download & Upload) saat selesai, dilengkapi animasi halus berbasis **GSAP**. |
| 📈 **Grafik Interaktif** | Arahkan kursor untuk melihat *crosshair* dan **klik grafik** untuk menampilkan detail kecepatan pada waktu tertentu beserta selisih perubahannya. |
| ⚙️ **Panel Settings Lengkap** | Atur jumlah koneksi paralel, durasi tes, pengukuran *loaded latency* saat upload, tampilan metrik, hingga penyimpanan konfigurasi per perangkat. |
| 🌐 **Deteksi Koneksi Otomatis** | Mendeteksi **Provider (ISP)**, **Lokasi**, dan **Alamat IP** secara otomatis menggunakan `ipwho.is` dan `api.ipify.org`. |
| 🏆 **Skor & Evaluasi Kualitas** | Memberikan penilaian otomatis untuk **Streaming video**, **Gaming**, **Rapat & upload**, serta skor total (`/100`). |
| 🕒 **Riwayat Lokal** | Menyimpan hingga 12 hasil tes terakhir secara otomatis di browser melalui `localStorage` tanpa memerlukan backend/database. |
| 🔄 **Ganti Satuan & Salin Hasil** | Mendukung peralihan cepat antara **Mbps** dan **MB/s**, serta tombol **Salin hasil** ke clipboard. |

---

## ⚙️ Pengaturan (Settings)

Klik tombol **Settings** di pojok kanan atas untuk menyesuaikan pengujian sesuai kebutuhan Anda:

- **Parallel connections (`Min` / `Max`):** Menentukan rentang koneksi paralel saat download dan upload (default: `Min: 1`, `Max: 8`, rentang valid `1–30`).
- **Test duration (`Min` / `Max` detik):** Menentukan durasi minimal sebelum tes boleh berhenti jika kecepatan stabil, dan durasi maksimal per fase (default: `Min: 5`, `Max: 30`, rentang valid `1–120`).
- **Measure loaded latency during upload:** Mengaktifkan pengukuran **Ping UL** saat proses upload berlangsung. *(Jika tidak dicentang, `Ping UL` akan menampilkan `—`.)*
- **Always show all metrics:** Menampilkan gauge Download & Upload secara bersamaan sejak awal pengujian.
- **Save config for this device:** Menyimpan konfigurasi di `localStorage` (`speedtest_pulse_config_v1`) agar tetap aktif saat halaman dimuat ulang.

> **Tombol Kontrol:**
> - **Reset** — Mengembalikan isi form ke nilai default.
> - **Save** — Menyimpan, menormalisasi, dan menerapkan konfigurasi.
> - **Cancel** — Membatalkan perubahan yang belum disimpan.

---

## 🚀 Cara Menggunakan

1. **Unduh** atau simpan file `speedtest-fix-v2.html` ke perangkat Anda.
2. **Buka** file tersebut langsung menggunakan browser modern (Chrome, Edge, Firefox, Safari).
3. *(Opsional)* Klik **Settings** untuk menyesuaikan koneksi paralel, durasi, atau mengaktifkan **Measure loaded latency during upload**.
4. Tekan tombol **GO** dan tunggu hingga proses Ping, Download, dan Upload selesai.
5. Gunakan tombol **Salin hasil**, **Uji ulang**, atau klik grafik untuk meninjau performa per detik.

---

## 🛠️ Teknologi & Arsitektur

- **Single-File App:** Seluruh HTML, CSS, JavaScript, dan aset ikon/logo (Base64) berada dalam satu file `.html`.
- **Tipografi:** `Saira` & `Saira Condensed` (Google Fonts).
- **Animasi:** `GSAP 3.12.5` & `ScrollTrigger`.
- **Penyimpanan Lokal:**
  - `speedtest_pulse_history_v1` — Riwayat hasil tes.
  - `speedtest_pulse_config_v1` — Pengaturan perangkat.
- **Desain Responsif:** Mendukung tampilan 1 kolom di perangkat mobile dan 2 kolom di layar desktop (`≥ 900px`), serta menghormati preferensi `prefers-reduced-motion`.

---

## ⚠️ Catatan & Privasi

- Satu kali pengujian dapat menggunakan **kuota data yang cukup besar**, terutama pada koneksi berkecepatan tinggi.
- Untuk menampilkan informasi Provider, Lokasi, dan IP, alamat IP Anda akan dikirim ke layanan pihak ketiga **`ipwho.is`** dan **`api.ipify.org`**.
- Seluruh riwayat dan konfigurasi tersimpan **lokal di browser** Anda dan dapat dihapus kapan saja melalui tombol **Hapus riwayat** atau dengan menonaktifkan **Save config for this device**.

---

<div align="center">

*Dibuat dengan fokus pada kecepatan, kejelasan visual, dan kontrol penuh.*

</div>