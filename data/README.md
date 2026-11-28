# Data NHIS 2024 Sample Adult

Paket [adult24_NHIS2024_Proses.zip](adult24_NHIS2024_Proses.zip) berisi dua berkas yang digunakan oleh notebook.

| Berkas | Isi |
|---|---|
| `adult24.csv` | Data publik Sample Adult, 32.629 baris dan 630 kolom. |
| `nhis2024_codebook.json` | Metadata hasil pembacaan codebook untuk menafsirkan kode respons dan rentang nilai. |

Unggah ZIP secara utuh pada dialog input di Colab. Notebook memeriksa SHA-256 CSV terhadap metadata sebelum analisis. Untuk mengambil data langsung dari CDC, pilih `INPUT_MODE='cdc'`.

[Sumber resmi CDC, bagian Sample adult interview](https://www.cdc.gov/nchs/nhis/documentation/2024-nhis.html)
