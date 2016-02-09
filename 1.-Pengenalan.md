# 1. Mobile aplikasi dan API (Application Programming Interface)
Bagi membolehkan aplikasi berhubung dengan pangkalan data MySQL, REST API perlu dibangunkan. REST API menjalankan fungsi untuk mendapatkan '_REQUEST_' daripada pengguna (_client_) ke pangkalan data dan akhirnya memulangkan hasil '_RESPONSE_' kembali kepada pengguna (_client_). Rajah dibawah menunjukkan secara ringkas '_REQUEST_' dan '_RESPONSE_' yang dihubungkan oleh REST API

Kita perlu menghasilkan aturcata PHP dan pangkalan data yang ringkas menggunakan MySQL. API yang dibangunkan menggunakan PHP menjalankan fungsi-fungsi seperti : 

* Menerima '_REQUEST_' dalam bentuk atau kaedah _GET/POST_
* Berinteraksi dengan pangkalan data dengan memasukkan / mengambil data.
* Akhirnya akan memulangkan semula hasil dalam format JSON
