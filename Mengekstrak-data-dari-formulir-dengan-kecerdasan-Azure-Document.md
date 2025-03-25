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

Untuk memulai proyek dengan layanan Azure Document Intelligence, Anda perlu menyiapkan yang berikut ini:

* Langganan sumber daya Azure
* Pilihan file formulir untuk ekstraksi data

## Berlangganan sumber daya

Anda dapat mengakses layanan Azure Document Intelligence melalui:

* Sumber daya Azure AI Service: kunci langganan multi-layanan (digunakan di beberapa Azure AI Services)

atau

* Sumber daya Azure Document Intelligence: kunci langganan layanan tunggal (hanya digunakan dengan Azure AI Service tertentu)

> Buat sumber daya Azure AI Services jika Anda berencana untuk mengakses beberapa layanan Azure AI di bawah satu titik akhir/kunci. Hanya untuk akses Azure Document Intelligence, buat sumber daya Azure Document Intelligence. Harap dicatat bahwa Anda memerlukan sumber daya layanan tunggal jika Anda ingin menggunakan autentikasi Microsoft Entra.

Anda dapat berlangganan layanan di portal Microsoft Azure atau dengan Azure Command Line Interface (CLI). Anda dapat mempelajari selengkapnya tentang perintah CLI [di sini](https://learn.microsoft.com/en-us/cli/azure/cognitiveservices/account#commands).

## Memahami persyaratan input file Azure Document Intelligence

Azure Document Intelligence bekerja pada dokumen input yang memenuhi persyaratan berikut:

* Formatnya harus JPG, PNG, BMP, PDF (teks atau dipindai), atau TIFF.
* Ukuran file harus kurang dari 500 MB untuk tingkat berbayar (S0) dan 4 MB untuk tingkat gratis (F0).
* Dimensi gambar harus antara 50 x 50 piksel dan 10000 x 10000 piksel.
* Ukuran total kumpulan data pelatihan harus 500 halaman atau kurang.

Persyaratan input lainnya dapat ditemukan dalam [dokumentasi](https://learn.microsoft.com/en-us/azure/cognitive-services/form-recognizer/overview) untuk model tertentu.

## Memutuskan komponen Azure Document Intelligence apa yang akan digunakan

Setelah Anda mengumpulkan file Anda, putuskan apa yang perlu Anda capai.

* Untuk menggunakan kemampuan OCR untuk menangkap analisis dokumen, gunakan [model Tata Letak](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-model-overview#layout), [Model Baca](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-model-overview#read-preview), atau [model Dokumen Umum](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-model-overview#general-document-preview).

* Untuk membuat aplikasi yang mengekstrak data dari W-2, Faktur, Tanda Terima, dokumen ID, Asuransi kesehatan, vaksinasi, dan kartu nama, gunakan model bawaan. Model-model ini tidak perlu dilatih. Layanan Azure Document Intelligence menganalisis dokumen dan mengembalikan output JSON.

* Untuk membuat aplikasi untuk mengekstrak data dari formulir khusus industri Anda, buat model kustom. Model ini perlu dilatih pada dokumen sampel. Setelah pelatihan, model kustom dapat menganalisis dokumen baru dan mengembalikan output JSON.

# Melatih model kustom

Layanan Azure Document Intelligence Azure mendukung pembelajaran mesin yang diawasi. Anda dapat melatih model kustom dan membuat model komposit dengan dokumen formulir dan dokumen JSON yang berisi bidang berlabel.

![image](https://github.com/user-attachments/assets/82095055-aca8-426a-8e1d-a9c94f8d2a24)

Untuk melatih model kustom:

1. Simpan formulir sampel dalam kontainer blob Azure, bersama dengan file JSON yang berisi informasi bidang tata letak dan label.

   * Anda dapat menghasilkan file ocr.json untuk setiap formulir sampel menggunakan fungsi dokumen Analisis Azure Document Intelligence. Selain itu, Anda memerlukan satu file fields.json yang menjelaskan bidang yang ingin Anda ekstrak, dan file labels.json untuk setiap contoh formulir yang memetakan bidang ke lokasinya dalam formulir tersebut.

2. Buat URL keamanan akses bersama (SAS) untuk kontainer.
3. Gunakan fungsi REST API model build (atau metode SDK yang setara).
4. Gunakan fungsi Get model REST API (atau metode SDK yang setara) untuk mendapatkan ID model terlatih.

ATAU

5. Gunakan Azure Document Intelligence Studio untuk memberi label dan melatih. Ada dua jenis model yang mendasari untuk formulir kustom, model templat kustom, atau model saraf kustom.

    * Model templat kustom secara akurat mengekstrak pasangan nilai kunci, tanda pilihan, tabel, wilayah, dan tanda tangan berlabel dari dokumen. Pelatihan hanya membutuhkan waktu beberapa menit, dan lebih dari 100 bahasa didukung.
    * Model saraf kustom adalah model pembelajaran mendalam yang menggabungkan fitur tata letak dan bahasa untuk mengekstrak bidang berlabel secara akurat dari dokumen. Model ini paling baik untuk dokumen semi-terstruktur atau tidak terstruktur.


# Menggunakan model Azure Document Intelligence

## Menggunakan API

Untuk mengekstrak data formulir menggunakan model kustom, gunakan fungsi analisis dokumen dari SDK yang didukung, atau REST API, sambil menyediakan ID model (yang dihasilkan selama pelatihan model). Fungsi ini memulai analisis formulir. yang kemudian dapat Anda minta hasilnya untuk mendapatkan analisis.

Contoh kode untuk memanggil model Anda:

C#

```
string endpoint = "<endpoint>";
string apiKey = "<apiKey>";
AzureKeyCredential credential = new AzureKeyCredential(apiKey);
DocumentAnalysisClient client = new DocumentAnalysisClient(new Uri(endpoint), credential);

string modelId = "<modelId>";
Uri fileUri = new Uri("<fileUri>");

AnalyzeDocumentOperation operation = await client.AnalyzeDocumentFromUriAsync(WaitUntil.Completed, modelId, fileUri);
AnalyzeResult result = operation.Value;
```

Python

```
endpoint = "YOUR_DOC_INTELLIGENCE_ENDPOINT"
key = "YOUR_DOC_INTELLIGENCE_KEY"

model_id = "YOUR_CUSTOM_BUILT_MODEL_ID"
formUrl = "YOUR_DOCUMENT"

document_analysis_client = DocumentAnalysisClient(
    endpoint=endpoint, credential=AzureKeyCredential(key)
)

# Make sure your document's type is included in the list of document types the custom model can analyze
task = document_analysis_client.begin_analyze_document_from_url(model_id, formUrl)
result = task.result()
```

Respons JSON yang berhasil berisi analyzeResult yang berisi konten yang diekstrak dan array halaman yang berisi informasi tentang konten dokumen.

Contoh respons JSON dokumen analisasi:

JSON

```
{
	"status": "succeeded",
	"createdDateTime": "2023-10-18T23:39:50Z",
	"lastUpdatedDateTime": "2023-10-18T23:39:54Z",
	"analyzeResult": {
		"apiVersion": "2022-08-31",
		"modelId": "DocIntelModel",
		"stringIndexType": "utf16CodeUnit",
		"content": "Purchase Order\nHero Limited\nCompany Phone: 555-348-6512 Website: www.herolimited.com Email: accounts@herolimited.com\nPurchase Order\nDated As: 12/20/2020 Purchase Order #: 948284\nShipped To Vendor Name: Balozi Khamisi Company Name: Higgly Wiggly Books Address: 938 NE Burner Road Boulder City, CO 92848 Phone: 938-294-2949\nShipped From Name: Kidane Tsehaye Company Name: Jupiter Book Supply Address: 383 N Kinnick Road Seattle, WA 38383\nPhone: 932-299-0292\nDetails\nQuantity\nUnit Price\nTotal\nBindings\n20\n1.00\n20.00\nCovers Small\n20\n1.00\n20.00\nFeather Bookmark\n20\n5.00\n100.00\nCopper Swirl Marker\n20\n5.00\n100.00\nSUBTOTAL\n$140.00\nTAX\n$4.00\nTOTAL\n$144.00\nKidane Tsehaye\nManager\nKidane Tsehaye\nAdditional Notes: Do not Jostle Box. Unpack carefully. Enjoy. Jupiter Book Supply will refund you 50% per book if returned within 60 days of reading and offer you 25% off you next total purchase.",
		"pages": [
			{
				"pageNumber": 1,
				"angle": 0,
				"width": 1159,
				"height": 1486,
				"unit": "pixel",
				"words": [
					{
						"content": "Purchase",
						"polygon": [
							89,
							90,
							174,
							91,
							174,
							112,
							88,
							112
						],
						"confidence": 0.996,
						"span": {
							"offset": 0,
							"length": 8
						}
					},
					{
						"content": "Order",
						"polygon": [
							178,
							91,
							237,
							91,
							236,
							113,
							178,
							112
						],
						"confidence": 0.997,
						"span": {
							"offset": 9,
							"length": 5
						}
					},
                    ...
```

Jelajahi dokumentasi untuk [mulai cepat bahasa yang didukung](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api).

## Memahami skor kepercayaan diri

Jika nilai keyakinan analyzeResult rendah, coba tingkatkan kualitas dokumen input Anda.

Anda ingin memastikan bahwa formulir yang Anda analisis memiliki tampilan yang mirip dengan formulir dalam set pelatihan jika nilai kepercayaan rendah. Jika tampilan formulir bervariasi, pertimbangkan untuk melatih lebih dari satu model, dengan setiap model berfokus pada satu format formulir.

Bergantung pada kasus penggunaan, Anda mungkin menemukan bahwa skor kepercayaan 80% atau lebih tinggi dapat diterima untuk aplikasi berisiko rendah. Untuk kasus yang lebih sensitif, seperti membaca rekam medis atau laporan tagihan, skor 100% direkomendasikan.

# Menggunakan Azure Document Intelligence Studio

Selain SDK dan REST API, layanan Azure Document Intelligence dapat diakses melalui antarmuka pengguna yang disebut Azure Document Intelligence Studio (pratinjau), alat online untuk menjelajahi, memahami, dan mengintegrasikan fitur secara visual dari layanan Azure Document Intelligence. Studio dapat digunakan untuk menganalisis tata letak formulir, mengekstrak data dari model bawaan, dan melatih model kustom.

![image](https://github.com/user-attachments/assets/82a2bc37-6192-459a-b976-f08bc15a10aa)

Azure Document Intelligence Studio saat ini mendukung proyek berikut:

* Model analisis dokumen
   * Baca: Ekstrak baris teks cetak dan tulisan tangan, kata, lokasi, dan bahasa yang terdeteksi dari dokumen dan gambar.
   * Tata letak: Ekstrak teks, tabel, tanda pilihan, dan informasi struktur dari dokumen (PDF dan TIFF) dan gambar (JPG, PNG, dan BMP).
   * Dokumen Umum: Ekstrak pasangan nilai kunci, tanda pilihan, dan entitas dari dokumen.
* Model bawaan
* Model khusus

## Membangun proyek model analisis dokumen

Untuk mengekstrak teks, tabel, struktur, pasangan kunci-nilai, dan entitas bernama dengan model analisis dokumen:

* Membuat sumber daya Azure Document Intelligence atau Azure AI Services
* Pilih "Baca", "Tata Letak", atau "Dokumen Umum" di bawah kategori Model analisis dokumen
* Analisis dokumen Anda. Anda memerlukan titik akhir dan kunci layanan Azure Document Intelligence atau Azure AI.

## Membuat proyek model bawaan

Untuk mengekstrak data dari formulir umum dengan model bawaan:

* Membuat sumber daya Azure Document Intelligence atau Azure AI Services
* Pilih salah satu "model bawaan" termasuk W-2, Faktur, Tanda Terima, dokumen ID, asuransi kesehatan, vaksinasi, dan kartu nama.
* Analisis dokumen Anda. Anda memerlukan titik akhir dan kunci layanan Azure Document Intelligence atau Azure AI.

## Membuat proyek model kustom

Anda dapat menggunakan layanan kustom Azure Document Intelligence Studio untuk seluruh proses pelatihan dan pengujian model kustom.

Saat Anda menggunakan Azure Document Intelligence Studio untuk membangun model kustom, file ocr.json, file labels.json, dan file fields.json yang diperlukan untuk pelatihan secara otomatis dibuat dan disimpan di akun penyimpanan Anda.

Untuk melatih model kustom dan menggunakannya untuk mengekstrak data dengan model kustom:

* Membuat sumber daya Azure Document Intelligence atau Azure AI Services
* Kumpulkan setidaknya 5-6 contoh formulir untuk pelatihan dan unggah ke penampung akun penyimpanan Anda.
* Konfigurasikan berbagi sumber daya lintas domain (CORS). CORS memungkinkan Azure Document Intelligence Studio untuk menyimpan file berlabel dalam kontainer penyimpanan Anda.
* Buat proyek model kustom di Azure Document Intelligence Studio. Anda harus menyediakan konfigurasi yang menghubungkan kontainer penyimpanan dan sumber daya Azure Document Intelligence atau Azure AI Service ke proyek.
* Gunakan Azure Document Intelligence Studio untuk menerapkan label ke teks.
* Latih model Anda. Setelah model dilatih, Anda akan menerima ID Model dan Akurasi Rata-rata untuk tag.
* Uji model Anda dengan menganalisis formulir baru yang tidak digunakan dalam pelatihan.


![image](https://github.com/user-attachments/assets/e2b4f8b0-f36c-499a-ab56-357e69ba1c74)

## Ringkasan

Modul ini berfokus pada layanan bawaan Azure Document Intelligence, layanan kustom, serta SDK pustaka klien serta REST API-nya. Kami juga memperkenalkan Azure Document Intelligence Studio untuk memberi label dan melatih model Anda.

Layanan Azure Document Intelligence dapat diintegrasikan dengan Azure AI Services lainnya. Misalnya, Anda dapat mencoba menggunakan [tutorial ini](https://learn.microsoft.com/en-us/azure/search/cognitive-search-custom-skill-form) dengan Azure Document Intelligence dan Cognitive Search.

Kecerdasan dokumen hanyalah salah satu bagian dari keseluruhan API Visi di Azure AI Services. Layanan Azure Document Intelligence terus berkembang. Anda dapat membaca tentang pembaruan terbaru [di sini](https://learn.microsoft.com/en-us/azure/cognitive-services/form-recognizer/whats-new).