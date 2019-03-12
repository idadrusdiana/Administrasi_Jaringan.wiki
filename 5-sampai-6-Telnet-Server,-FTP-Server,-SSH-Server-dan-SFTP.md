# **1. Konsep Remote Connection <br>**
   Server  Remote  adalah  sebuah  server  yang  didedikasikan  untuk  menangani pengguna  yang  tidak  pada  LAN  tapi membutuhkan  akses  jarak  jauh  untuk  itu.<br>
   Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi terpencil. Sebagai contoh, pengguna yang memanggil  ke  jaringan  dari  rumah  menggunakan  modem  analog  atau  koneksi 
   ISDN  akan  mendial ke server  akses remote.  Setelah  pengguna  dikonfirmasi  ia dapat  mengakses  drive  dan  printer  bersama  seolah-olah  ia  secara  fisik terhubung ke LAN kantor.
   SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang 
   bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap 
   hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang 
   memulainya ,remote server lebih terbatas dalam hal fungsionalitas dan sedikit lebih memakan waktu untuk membangunnya daripada linked server.<br> 
Dibawah ini adalah beberapa langkah untuk membangun remote server:<br/>
   1. Tentukan local ataupun remote server di kedua server.
   2. Konfigurasi setiap server untuk akses remote.
   3. Pada remote server, tentukan metode untuk pemetaan login dan user ke login dan user milik server.
   4. Tentukan pilihan remote untuk pengecekan password. 
# **2. Contoh-contoh Remote Connection**
# **3. Instalasi dan Konfigurasi FTP Server**
# **4. Testing Telnet**
# **5. Konsep SSH dan SFTP <br>**
   a. konsep SSH <br>
      SSH adalah aplikasi pengganti remote login seperti telnet, rsh, dan rlogin, yang jauh lebih aman. Dikembangkan pertamakali oleh OpenBSD project dan kemudian versi rilis p (port) di-manage oleh team porting ke sistem operasi lainnya, termasuk sistem operasi Linux. Fungsi utama aplikasi ini adalah untuk mengakses mesin secara remote. Bentuk akses remote yang bisa diperoleh adalah akses pada mode teks maupun mode grafis/X apabila konfigurasinya mengijinkan. scp yang merupakan anggota keluarga ssh adalah aplikasi pengganti rcp yang aman, keluarga lainnya adalah sftp yang dapat digunakan sebagai pengganti ftp.
Dengan SSH, semua percakapan antara server dan klien di-enkripsi. Artinya, apabila percakapan tersebut disadap, penyadap tidak mungkin memahami isinya. Bayangkan seandainya Anda sedang melakukan maintenance server dari jauh, tentunya dengan account yang punya hak khusus, tanpa setahu Anda, account dan password tersebut disadap orang lain, kemudian server Anda diobrak-abrik setelahnya.
   * SSH(Secure Shell) merupakan salah satu cara untuk log-in(masuk) ke komputer multi-user.
   * SSH : digunakan untuk menghubungkan Windows->Unix atau Unix->Unix tidak digunakan untuk Windows->Windows.
   * SSH dirancang dengan protokol yang aman.
   * SSH bisa dilakukan dengan memanggil aplikasi misal: PuTTY.
   * SSH SERVER menggunakan Port 22.

   b. Konsep SFTP <br/>
      SFTP (Secure File Transfer Protocol) SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.
Jadi dengan adanya kombinasi antara FTP dan SCP ini kita dapat melakukan transfer file dengan terjamin keamanannya, dan juga kita dapat memungkinkan melakukan remote file atau dapat dikatakan transfer file jarak jauh. Jadi SFTP ini merupakan sebagai penyedia layanan yang menyediakan akses file, transfer file, dan fungsi manajemen diatas data yang terpercaya dan bahkan manipulasi file. Sedangkan SCP ini digunakan untuk memberikan transfer data yang kedap dari gangguan, karena SCP mempunyai program yang dapat melakukan penyalinan aman.
Ciri-ciri SFTP <br/>
a. Sebuah interactive file transfer program bisa dibilang semacam ftp <br/>
b. Semua operasi melalui enkripsi <br/>
c. Menggunakan beberapa fitur dari ssh seperti public key authentication dan kompresi <br/>
d. Konek dan me-log ke spesifik host diteruskan interactive command mode <br/>

Beberapa fitur atau kelebihan dari SFTP <br/>
a. Pertukaran Data <br/>
b. Data yang lewat dikemas khusus, dirubah formatnya melalui saluran khusus <br/>
c. Keamanan <br/>
d. SFTP meng-enkripsi setiap data yang lewat. Agar data tidak mudah terbaca oleh hacker atau orang lain yang kepo kenapa kita mengakses FTP Server. <br/>
e. Salah satu kelebihan dari SFTP adalah sebagian besar aplikasi SFTP mampu memberikan info data yang lebih rinci seperti tanggal file, perizinan file, waktu, tanggal, ukuran, dan informasi lainnya yang jarang tersedia di FTP. <br/>

Tujuan SFTP <br/>
Mengamankan proses transfer dan copy file dengan menggunakan fitur yang ada pada ssh,baik secara enkripsi,kompersi dan public key. Jadi keamanan sharing file jadi terjamin dikarenakan fitur ssh tersebut. Contoh Aplikasi :<br/> 
* Windows-> yang paling populer adlah WinSCP. FileZilla dan CoreFTP <br/>
* Linux > FTPCube

# **6. Instalasi dan Konfigurasi SSH dan SFTP**
# **7. Testing SSH dan SFTP**
