1. Konsep Remote Connection <br>
   Server  Remote  adalah  sebuah  server  yang  didedikasikan  untuk  menangani pengguna  yang  tidak  pada  LAN  tapi  
   membutuhkan  akses  jarak  jauh  untuk  itu.<br>
   Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi terpencil. Sebagai contoh, pengguna yang memanggil  ke  jaringan  dari  rumah  menggunakan  modem  analog  atau  koneksi 
   ISDN  akan  mendial ke server  akses remote.  Setelah  pengguna  dikonfirmasi  ia dapat  mengakses  drive  dan  printer  bersama  seolah-olah  ia  secara  fisik terhubung ke LAN kantor.
   SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang 
   bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap 
   hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang 
   memulainya ,remote server lebih terbatas dalam hal fungsionalitas dan sedikit lebih memakan waktu untuk membangunnya daripada linked server. Dibawah ini adalah beberapa langkah untuk membangun remote server:
   1. Tentukan local ataupun remote server di kedua server.
   2. Konfigurasi setiap server untuk akses remote.
   3. Pada remote server, tentukan metode untuk pemetaan login dan user ke login dan user milik server.
   4. Tentukan pilihan remote untuk pengecekan password. 
2. Contoh-contoh Remote Connection
3. Instalasi dan Konfigurasi FTP Server
4. Testing Telnet
5. Konsep SSH dan SFTP <br>
   a. konsep SSH <br>
      SSH adalah aplikasi pengganti remote login seperti telnet, rsh, dan rlogin, yang jauh lebih aman. Dikembangkan pertamakali oleh OpenBSD project dan kemudian versi rilis p (port) di-manage oleh team porting ke sistem operasi lainnya, termasuk sistem operasi Linux. Fungsi utama aplikasi ini adalah untuk mengakses mesin secara remote. Bentuk akses remote yang bisa diperoleh adalah akses pada mode teks maupun mode grafis/X apabila konfigurasinya mengijinkan. scp yang merupakan anggota keluarga ssh adalah aplikasi pengganti rcp yang aman, keluarga lainnya adalah sftp yang dapat digunakan sebagai pengganti ftp.
Dengan SSH, semua percakapan antara server dan klien di-enkripsi. Artinya, apabila percakapan tersebut disadap, penyadap tidak mungkin memahami isinya. Bayangkan seandainya Anda sedang melakukan maintenance server dari jauh, tentunya dengan account yang punya hak khusus, tanpa setahu Anda, account dan password tersebut disadap orang lain, kemudian server Anda diobrak-abrik setelahnya.
   * SSH(Secure Shell) merupakan salah satu cara untuk log-in(masuk) ke komputer multi-user.
   * SSH : digunakan untuk menghubungkan Windows->Unix atau Unix->Unix tidak digunakan untuk Windows->Windows.
   * SSH dirancang dengan protokol yang aman.
   * SSH bisa dilakukan dengan memanggil aplikasi misal: PuTTY.
   * SSH SERVER menggunakan Port 22.

   b. Konsep SFTP

6. Instalasi dan Konfigurasi SSH dan SFTP
7. Testing SSH dan SFTP
