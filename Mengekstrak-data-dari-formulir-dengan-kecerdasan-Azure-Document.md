Welcome to the Mengekstrak-data-dari-formulir-dengan-kecerdasan-Azure-Document wiki!

# Perkenalan

Formulir digunakan untuk mengkomunikasikan informasi di setiap industri, setiap hari. Banyak orang masih mengekstrak data secara manual dari formulir untuk bertukar informasi.

![image](https://github.com/user-attachments/assets/50f3339c-3fe1-44b1-ae87-f19574cf306b)

Pertimbangkan beberapa contoh ketika seseorang perlu memproses data formulir:

* Saat mengajukan klaim
* Saat mendaftarkan pasien baru dalam sistem manajemen online
* Saat memasukkan data dari tanda terima ke laporan pengeluaran
* Saat meninjau laporan operasi untuk anomali
* Saat memilih data dari laporan untuk diberikan kepada pemangku kepentingan

Tanpa layanan AI, orang perlu menyortir dokumen formulir secara manual untuk mengidentifikasi informasi penting dan kemudian memasukkan kembali data secara manual untuk mencatatnya. Beberapa mungkin juga perlu menyelesaikan tugas-tugas ini secara real-time dengan pelanggan.

Layanan Azure Document Intelligence menyediakan blok penyusun untuk otomatisasi dengan menggunakan layanan cerdas untuk mengekstrak data dalam skala besar dan dengan akurasi. Azure Document Intelligence adalah API Vision yang mengekstrak pasangan kunci-nilai dan data tabel dari dokumen formulir.

Penggunaan layanan Azure Document Intelligence meliputi:

* Otomatisasi proses
* Penambangan pengetahuan
* Aplikasi khusus industri

Dalam modul ini, Anda akan mempelajari cara:
* Mengidentifikasi bagaimana analisis dokumen, model bawaan, dan kustom Azure Document Intelligence dapat mengotomatiskan proses
* Menggunakan kemampuan Pengenalan Karakter Optik (OCR) Azure Document Intelligence dengan SDK dan REST API
* Mengembangkan dan menguji model Azure Document Intelligence kustom

Untuk menyelesaikan modul ini, Anda memerlukan langganan Microsoft Azure. Jika Anda belum memilikinya, Anda dapat mendaftar untuk uji coba gratis di https://azure.microsoft.com/.

# Apa itu Azure Document Intelligence?

Azure Document Intelligence adalah salah satu dari banyak Azure AI Services, layanan kecerdasan buatan (AI) berbasis cloud dengan REST API dan SDK pustaka klien yang dapat digunakan untuk membangun kecerdasan ke dalam aplikasi Anda.

Azure Document Intelligence menggunakan kemampuan Pengenalan Karakter Optik (OCR) dan model pembelajaran mendalam untuk mengekstrak teks, pasangan nilai kunci, tanda pilihan, dan tabel dari dokumen.

![image](https://github.com/user-attachments/assets/1a760351-3b41-4f22-bccd-f5c4b413e8b9)

OCR menangkap struktur dokumen dengan membuat kotak pembatas di sekitar objek yang terdeteksi dalam gambar. Lokasi kotak pembatas dicatat sebagai koordinat dalam kaitannya dengan sisa halaman. Layanan Azure Document Intelligence mengembalikan data kotak pembatas dan informasi lainnya dalam bentuk terstruktur dengan hubungan dari file asli.

![image](https://github.com/user-attachments/assets/14ed4595-60fb-47d0-a3e4-da60cff387c3)

Untuk membangun model akurasi tinggi dari awal, orang perlu membangun model pembelajaran mendalam, menggunakan sumber daya komputasi dalam jumlah besar, dan menghadapi waktu pelatihan model yang lama. Faktor-faktor ini dapat membuat proyek tidak layak. Azure Document Intelligence menyediakan model dasar yang telah dilatih pada ribuan contoh formulir. Model yang mendasarinya memungkinkan Anda melakukan ekstraksi data akurasi tinggi dari formulir Anda dengan sedikit atau tanpa pelatihan model.

## Komponen layanan Azure Document Intelligence

Azure Document Intelligence terdiri dari layanan berikut:

* Model analisis dokumen: yang mengambil input file JPEG, PNG, PDF, dan TIFF dan mengembalikan file JSON dengan lokasi teks dalam kotak pembatas, konten teks, tabel, tanda pilihan (juga dikenal sebagai kotak centang atau tombol radio), dan struktur dokumen.

* Model bawaan: yang mendeteksi dan mengekstrak informasi dari gambar dokumen dan mengembalikan data yang diekstraksi dalam output JSON terstruktur. Azure Document Intelligence saat ini mendukung model bawaan untuk beberapa bentuk, termasuk:

  * Formulir W-2
  * Faktur
  * Tanda terima
  * Dokumen identitas
  * Kartu nama

* Model kustom: model kustom mengekstrak data dari formulir khusus untuk bisnis Anda. Model kustom dapat dilatih melalui [Azure Document Intelligence Studio](https://formrecognizer.appliedai.azure.com/studio).

> Beberapa fitur Azure Document Intelligence sedang dalam pratinjau, pada saat konten ini dibuat, dan akibatnya, fitur dan detail penggunaan mungkin berubah. Anda harus merujuk ke [halaman resmi](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview) untuk informasi terkini.

## Akses layanan dengan SDK pustaka klien atau REST API

Anda dapat mengakses layanan Azure Document Intelligence dengan menggunakan REST API, SDK pustaka klien, dan melalui Azure Document Intelligence Studio untuk mengintegrasikan layanan ke dalam alur kerja atau aplikasi Anda.

> Latihan modul ini berfokus pada SDK Python dan .NET. Layanan REST yang mendasarinya dapat digunakan oleh bahasa apa pun.

Lihat [dokumentasi](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api) untuk panduan memulai cepat tentang semua SDK dan REST API yang tersedia.

# Mulai menggunakan Azure Document Intelligence

