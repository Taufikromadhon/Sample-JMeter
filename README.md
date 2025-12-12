# JMeter Test Plan Repository

Repo ini berisi file **Test Plan JMeter** dengan nama `Test Plan JMeter.jmx`.

## 📌 Deskripsi

File `.jmx` ini merupakan konfigurasi lengkap untuk menjalankan pengujian menggunakan **Apache JMeter**. Di dalamnya terdapat elemen-elemen seperti Test Plan, Thread Group, Sampler, Listener, dan konfigurasi lainnya yang digunakan untuk melakukan load testing atau functional testing.

## 📁 Struktur File

* **Test Plan JMeter.jmx** — File utama yang berisi seluruh skenario pengujian.

## ▶️ Cara Menggunakan

1. Install **Apache JMeter** minimal versi terbaru.
2. Clone atau download repository ini.
3. Buka JMeter.
4. Pilih **File > Open** dan buka file `Test Plan JMeter.jmx`.
5. Sesuaikan konfigurasi bila diperlukan (URL, thread, delay, dsb).
6. Jalankan test dengan menekan tombol **Start** (ikon hijau).

## ⚙️ Pengaturan yang Perlu Dicek

* Jumlah Threads / Users.
* Ramp-Up Period.
* Loop Count.
* Endpoint URL pada HTTP Sampler.
* Listener (misalnya: View Results Tree, Summary Report, Aggregate Report).

## 📑 Catatan Tambahan

File ini dapat dimodifikasi sesuai kebutuhan pengujian Anda. Disarankan untuk menggunakan **JMeter Plugins Manager** jika diperlukan plugin tambahan.

## 📄 Lisensi

Repo ini menggunakan lisensi bebas sesuai kebutuhan pemilik repo.
