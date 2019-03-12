# **1. Prinsip  Kerja DNS <br/>**
   DNS resolver melakukan pencarian alamat host pada file HOSTS. Jika alamat host yang dicari sudah ditemukan dan 
   diberikan, maka proses selesai.DNS resolver melakukan pencarian pada data cache yang sudah dibuat oleh resolver untuk 
   menyimpan hasil permintaan sebelumnya. Bila ada, kemudian disimpan dalam data cache lalu hasilnya diberikan dan 
   selesai. DNS resolver melakukan pencarian pada alamat server DNS pertama yang telah ditentukan oleh pengguna.Server DNS 
   ditugaskan untuk mencari nama domain pada cache-nya.Apabila nama domain yang dicari oleh server DNS tidak ditemukan, 
   maka pencarian dilakukan dengan melihat file database (zones) yang dimiliki oleh server.Apabila masih tidak ditemukan, 
   pencarian dilakukan dengan menghubungi server DNS lain yang masih terkait dengan server yang dimaksud. Jika sudah 
   ditemukan kemudian disimpan dalam cache lalu hasilnya diberikan ke client (melalui web browser).

# **2. Instalasi dan konfigurasi DNS Server**
       1.Install aplikasi Bind9
         Pertama masukklah sebagai root lalu install aplikasi bind9.
![image](https://user-images.githubusercontent.com/43745124/54188949-5d97b880-44e3-11e9-99b8-63c01ec10609.png) <br/>
Aplikasi bind9 dibutuhkan untuk menkonfigurasi DNS.
        
      2. Mengubah alamat IP <br/>
        Ketikkan Command berikut pada terminal : nano /etc/network/interfaces <br/>

![image](https://user-images.githubusercontent.com/43745124/54189804-22968480-44e5-11e9-9b69-fb42bd37bc2e.png)

# **3. Testing DNS Server**


# **4. Konsep dan prinsip kerja Proxy Server**
   Proxy merupakan pihak ketiga yang berdiri ditengah-tengah antara kedua pihak yang saling berhubungan dan berfungsi 
   sebagai perantara. <br/>
   * Konsep Proxy Server <br/>
     a. Konsep dasar, pengguna tidak langsung berhubungan dengan jaringan luar atau internet, tetapi harus melewati suatu 
        gateway, yang bertindak sebagai batas antara jaringan lokal dan jaringan luar. <br/>
     b. Gateway ini sangat penting, karena jaringan lokal harus dapat dilindungi dengan baik dari bahaya yang mungkin 
        berasal dari internet, dan hal tersebut akan sulit dilakukan bila tidak ada garis batas yang jelas jaringan lokal 
        dan internet.<br/>
     c. Gateway juga bertindak sebagai titik dimana sejumlah koneksi dari pengguna lokal akan terhubung kepadanya, dan 
        suatu koneksi ke jaringan luar juga terhubung kepadanya.<br/>
     d. Dengan demikian, koneksi dari jaringan lokal ke internet akan menggunakan sambungan yang dimiliki oleh gateway 
        secara bersama-sama (connection sharing). <br/>
     e. Dalam hal ini, gateway adalah juga sebagai proxy server, karena menyediakan layanan sebagai  perantara antara 
        jaringan lokal dan jaringan luar atau internet. <br/>

   * Prinsip Kerja Proxy Server ,<br/>
     a. Pengguna benar-benar tidak mengetahui tentang keberadaan proxy ini, dan apapun konfigurasi pada sisi pengguna, 
        selama proxy server ini berada pada jalur jaringan yang pasti dilalui oleh pengguna untuk menuju ke internet, maka 
        pengguna pasti dengan sendirinya akan “menggunakan”  proxy/cache ini.<br/>
     b. Cara membuat transparent proxy adalah dengan membelokkan arah (redirecting) dari paket-paket untuk suatu aplikasi 
        tertentu, dengan menggunakan satu atau lebih aturan pada firewall/router.<br/>
     c. Prinsipnya setiap aplikasi berbasis TCP akan menggunakan salah satu port yang tersedia, dan firewall membelokkan 
        paket yang menuju ke port layanan tertentu, ke arah port dari proxy yang bersesuaian.<br/>
     d. Sebagai Contoh : Pada saat klient membuka hubungan HTTP (port 80) dengan suatu web server, firewall pada router 
        yang menerima segera mengenali bahwa ada paket data yang berasal dari klien dengan nomor port 80.<br/>
     e. Misal kita juga mempunyai satu HTTP proxy server yang berjalan pada port 3130.<br/>
     f. Pada Firewall router kita buat satu aturan yang menyatakan bahwa setiap paket yang datang dari jaringan lokal 
        menuju ke port 80 harus dibelokkan ke arah alamat HTTP proxy server port 3130. Akibatnya, semua permintaan web dari 
        pengguna akan masuk dan diwakili oleh HTTP proxy server diatas.<br/>

# **5. Installasi dan Konfigurasi Proxy Server**
# **6. Testing Proxy Server**