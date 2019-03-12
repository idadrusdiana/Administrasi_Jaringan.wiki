1. Konsep Remote Connection <br>
   Server  Remote  adalah  sebuah  server  yang  didedikasikan  untuk  menangani pengguna  yang  tidak  pada  LAN  tapi  
   membutuhkan  akses  jarak  jauh  untuk  itu.
   Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi 
   terpencil. Sebagai contoh, pengguna yang memanggil  ke  jaringan  dari  rumah  menggunakan  modem  analog  atau  koneksi 
   ISDN  akan  mendial ke server  akses remote.  Setelah  pengguna  dikonfirmasi  ia dapat  mengakses  drive  dan  printer  
   bersama  seolah-olah  ia  secara  fisik terhubung ke LAN kantor.
   SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang 
   bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap 
   hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang 
   memulainya , 
   remote server lebih terbatas dalam hal fungsionalitas dan sedikit lebih memakan waktu untuk membangunnya daripada linked 
   server. Dibawah ini adalah beberapa langkah untuk membangun remote server:
   1. Tentukan local ataupun remote server di kedua server.
   2. Konfigurasi setiap server untuk akses remote.
   3. Pada remote server, tentukan metode untuk pemetaan login dan user ke login dan user milik server.
   4. Tentukan pilihan remote untuk pengecekan password. 
2. Contoh-contoh Remote Connection
3. Instalasi dan Konfigurasi FTP Server
4. Testing Telnet
5. Konsep SSH dan SFTP
6. Instalasi dan Konfigurasi SSH dan SFTP
7. Testing SSH dan SFTP
