1. Prinsip  Kerja DNS
   DNS resolver melakukan pencarian alamat host pada file HOSTS. Jika alamat host yang dicari sudah ditemukan dan diberikan, 
   maka proses selesai.DNS resolver melakukan pencarian pada data cache yang sudah dibuat oleh resolver untuk menyimpan 
   Hasil permintaan sebelumnya. Bila ada, kemudian disimpan dalam data cache lalu hasilnya diberikan dan selesai.DNS 
   resolver melakukan pencarian pada alamat server DNS pertama yang telah ditentukan oleh pengguna.Server DNS ditugaskan 
   untuk mencari nama domain pada cache-nya.Apabila nama domain yang dicari oleh server DNS tidak ditemukan, maka pencarian 
   dilakukan dengan melihat file database (zones) yang dimiliki oleh server.Apabila masih tidak ditemukan, pencarian 
   dilakukan dengan menghubungi server DNS lain yang masih terkait dengan server yang dimaksud. Jika sudah ditemukan 
   kemudian disimpan dalam cache lalu hasilnya diberikan ke client (melalui web browser).
2. Instalasi dan konfigurasi DNS Server
3. Testing DNS Server
4. Konsep dan prinsip kerja Proxy Server
5. Installasi dan Konfigurasi Proxy Server
6. Testing Proxy Server