# Pendahuluan dan Pengenalan Cara Kerja EMT
Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox (disingkat EMT
atau Euler). EMT adalah sistem terintegrasi yang memadukan kernel numerik Euler
dengan program komputer aljabar Maxima.


* 
Bagian numerik, GUI, dan komunikasi dengan Maxima dikembangkan oleh R.
* Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman. Banyak
* algoritma numerik dan pustaka perangkat lunak sumber terbuka (open source) yang
* digunakan di dalamnya.


* 
Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan
* simbolik dan aritmatika tak terbatas. Perangkat lunak ini dikelola oleh sekelompok
* pengembang di internet.


* 
Beberapa program lain (LaTeX, POV-Ray, Tiny C Compiler, Python) dapat digunakan
* di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau
* grafik yang lebih baik.


Yang sedang Anda baca (jika dibaca di EMT) adalah berkas buku catatan (notebook)
di EMT. Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka melalui
menu File, kemudian pilih "Open Tutorials and Examples", lalu pilih berkas
"00 First Steps.en". Perhatikan bahwa berkas notebook EMT memiliki ekstensi
".en". Melalui notebook ini Anda akan belajar menggunakan perangkat lunak Euler
untuk menyelesaikan berbagai masalah matematika.


Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang berisi teks
deskriptif, baris-baris perintah, tampilan hasil perintah (numerik, ekspresi
matematika, atau gambar/plot), serta gambar yang disisipkan dari berkas gambar.


Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan menampilkan
jendela grafik di layar desktop Anda. Tekan [F11] lagi untuk kembali ke tata
letak favorit Anda. Tata letak akan disimpan untuk sesi berikutnya.


Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela grafik.
Selanjutnya Anda dapat beralih antara grafik dan teks dengan tombol [TAB].


Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna hijau, yang
dapat Anda sunting dengan mengklik kanan teks, menekan menu Edit -&gt; Edit Comment,
atau menekan [F5], serta baris perintah EMT yang ditandai dengan "&gt;" dan
berwarna merah. Anda dapat menyisipkan baris perintah baru dengan menekan tiga
tombol bersamaan: [Shift]+[Ctrl]+[Enter].


## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks
sebagai berikut.


   - * Judul  
    - ** Sub-Judul  
    - latex: F (x) = \int_a^x f (t) \, dt  
    - mathjax: \frac{x^2-1}{x-1} = x + 1  
    - maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  
    - http://www.euler-math-toolbox.de  
    - See: http://www.google.de | Google  
    - image: hati.png  
    - ---  

Hasil dari sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai
berikut.


# Judul

## Sub-Judul

 mathjax: \frac{x^2-1}{x-1} = x + 1  
 maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  
 http://www.euler-math-toolbox.de  
 See: http://www.google.de | Google  
 image: hati.png  
 ---  

Gambar diambil dari folder images di lokasi berkas notebook berada dan tidak dapat
dibaca langsung dari Web. Untuk "See:", tautan (URL) web lokal dapat digunakan.


Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai
baris baru, dan paragraf harus dipisahkan dengan baris kosong.


\>// baris perintah diawali dengan \>, komentar (keterangan) diawali dengan //


# Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat
canggih.


EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih
perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma
atau titik koma.


* 
Titik koma menyembunyikan keluaran (hasil) dari perintah.
*  - Koma mencetak hasilnya.
*  - Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak
* ditulis).


Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25.
Keluaran dari definisi ini adalah nilai variabel. Namun karena tanda titik koma,
nilai ini tidak ditampilkan. Pada dua perintah berikutnya, hasil perhitungan
ditampilkan.


\>r=1.25; pi\*r^2, 2\*pi\*r


    4.90873852123
    7.85398163397

## Latihan untuk Anda

* 
Sisipkan beberapa baris perintah baru.
*  - Tulis perintah-perintah baru untuk melakukan perhitungan yang Anda
* inginkan, baik menggunakan variabel maupun tanpa variabel.


\>p=12.5; l=8; t=4.5; // menghitung luas permukaan dan volume balok

\>lp = 2\*(p\*l + p\*t + l\*t), vol = p\*l\*t


    384.5
    450

\>(3^4 + 19) / 25, 2^(2^3)


    4
    256

---

Beberapa catatan yang perlu Anda perhatikan terkait penulisan sintaks perintah
EMT:


* 
Pastikan menggunakan titik desimal, bukan koma desimal untuk bilangan!
*  - Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).
*  - Seperti biasa, * dan / memiliki prioritas lebih tinggi daripada + atau -.
*  - ^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus luas
* lingkaran.
*  - Jika perlu, tambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3).


Perintah r = 1.25 menyimpan nilai ke variabel di EMT. Anda juga dapat menulis
r := 1.25 jika mau, dan menggunakan spasi sesuka Anda.


Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dua garis
miring (//).


\>r := 1.25 // Komentar: Menggunakan := sebagai ganti =


    1.25

Argumen atau masukan untuk fungsi ditulis di dalam tanda kurung.


\>sin(45°), cos(pi), log(sqrt(E))


    0.707106781187
    -1
    0.5

Seperti yang terlihat, fungsi trigonometri bekerja menggunakan radian, dan derajat
dapat diubah dengan simbol °. Jika papan ketik Anda tidak memiliki karakter derajat,
tekan [F7] atau gunakan fungsi deg() untuk mengonversi.


EMT menyediakan banyak fungsi dan operator matematika. Hampir semua fungsi
matematika dasar hingga lanjutan sudah tersedia di EMT. Anda dapat melihat daftar
lengkap fungsi matematika di EMT pada berkas Referensi (klik menu Help -&gt;
Reference).


Untuk mempermudah rangkaian komputasi, Anda dapat merujuk ke hasil sebelumnya
menggunakan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil perhitungan
pada baris perintah yang sama.


\>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0


    1.61803398875
    2

## Latihan untuk Anda

* 
Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.
*  - Sisipkan beberapa baris perintah baru.
*  - Buat contoh perhitungan menggunakan fungsi-fungsi matematika di EMT.


\>sqrt(144) + abs(-15), log10(1000), exp(2)


    27
    3
    7.38905609893

\>sin(30°)^2 + cos(30°)^2, tan(60°), gcd(48, 180)


    1
    1.73205080757
    12

---

# Satuan

EMT dapat mengubah unit satuan ke dalam sistem Satuan Internasional (SI).
Tambahkan satuan di belakang angka untuk konversi sederhana.


\>1miles  // 1 mil = 1609,344 m


    1609.344

Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai berikut. Semua
unit diakhiri tanda dolar ($), tetapi boleh tidak perlu ditulis bila easyunits
diaktifkan.


kilometer$:=1000;


 km$:=kilometer$;


 cm$:=0.01;


 mm$:=0.001;


 minute$:=60;


 min$:=minute$;


 minutes$:=minute$;


 hour$:=60*minute$;


 h$:=hour$;


 hours$:=hour$;


 day$:=24*hour$;


 days$:=day$;


 d$:=day$;


 year$:=365.2425*day$;


 years$:=year$;


 y$:=year$;


 inch$:=0.0254;


 in$:=inch$;


 feet$:=12*inch$;


 foot$:=feet$;


 ft$:=feet$;


 yard$:=3*feet$;


 yards$:=yard$;


 yd$:=yard$;


 mile$:=1760*yard$;


 miles$:=mile$;


 kg$:=1;


 sec$:=1;


 ha$:=10000;


 Ar$:=100;


 Tagwerk$:=3408;


 Acre$:=4046.8564224;


 pt$:=0.376mm;


Untuk konversi ke dan antarunit, EMT menggunakan operator khusus, yakni -&gt;.


\>4km -\> miles, 4inch -\> " mm"


    2.48548476895
    101.6 mm

# Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT mengikuti standar IEEE, sekitar 16
digit desimal. Secara bawaan (default), EMT tidak mencetak semua digit suatu
bilangan agar lebih hemat ruang dan mudah dibaca. Untuk mengatur tampilan satu
bilangan, operator berikut dapat digunakan.


\>pi


    3.14159265359

\>longest pi


          3.141592653589793 

\>long pi


    3.14159265359

\>short pi


    3.1416

\>shortest pi


       3.1 

\>fraction pi


    312689/99532

\>short 1200\*1.03^10, long E, longest pi


    1612.7
    2.71828182846
          3.141592653589793 

Format bawaan menampilkan nilai dengan sekitar 10 digit. Format tampilan nilai
dapat diatur secara global atau hanya untuk satu nilai.


Anda dapat mengganti format tampilan bilangan untuk semua perintah selanjutnya,
dan mengembalikannya ke format bawaan menggunakan perintah "defformat" atau
"reset".


\>longestformat; pi, defformat; pi


    3.141592653589793
    3.14159265359

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point)
presisi ganda IEEE (berbeda dengan bagian simbolik EMT). Hasil numerik juga dapat
ditampilkan dalam bentuk pecahan.


\>1/7+1/4, fraction %


    0.392857142857
    11/28

# Perintah Multibaris

Perintah multibaris membentang di beberapa baris yang terhubung dengan "..." di
akhir setiap baris, kecuali baris terakhir. Untuk menyisipkan tanda sambung
tersebut, gunakan tombol [Ctrl]+[Enter]. Ini akan menyambung perintah ke baris
berikutnya dan menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan
baris ke baris sebelumnya, tekan [Ctrl]+[Backspace].


Contoh perintah multibaris berikut dapat dijalankan kapan saja selama kursor
berada di salah satu barisnya. Ini juga menunjukkan bahwa "..." harus berada di
akhir baris meskipun baris tersebut memuat komentar.


\>a=4; b=15; c=2; // menyelesaikan a\*x^2+b\*x+c=0 secara manual ...  
\>   D=sqrt(b^2/(a^2\*4)-c/a); ...  
\>   -b/(2\*a) + D, ...  
\>   -b/(2\*a) - D


    -0.138444501319
    -3.61155549868

# Menampilkan Daftar Variabel

Untuk menampilkan semua variabel yang sudah Anda definisikan sebelumnya (beserta
nilainya), gunakan perintah "listvar".


\>listvar


    vol                 450
    r                   1.25
    p                   12.5
    l                   8
    t                   4.5
    lp                  384.5
    a                   4
    b                   15
    c                   2
    D                   1.73655549868123

Perintah listvar secara bawaan hanya menampilkan variabel buatan pengguna. Anda
juga dapat menampilkan variabel lain dengan menambahkan pola string nama
variabel yang diinginkan.


Perlu diperhatikan bahwa EMT membedakan huruf besar dan huruf kecil (case
sensitive), sehingga variabel "d" berbeda dengan variabel "D".


Contoh berikut menampilkan semua satuan yang diakhiri "m" dengan mencari variabel
yang memuat "m$".


\>listvar m$


    km$                 1000
    cm$                 0.01
    mm$                 0.001
    nm$                 1853.24496
    gram$               0.001
    m$                  1
    hquantum$           6.62606957e-34
    atm$                101325

Untuk menghapus variabel tanpa memulai ulang EMT, gunakan perintah "remvalue".


\>remvalue a,b,c,D

\>D


    Variable D not found!
    Error in:
    D ...
     ^

# Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka
jendela panduan dengan menekan [F1] lalu cari fungsinya. Anda juga dapat mengklik
dua kali pada nama fungsi yang tertulis di baris perintah atau di teks untuk
membuka jendela panduannya.


Coba klik dua kali pada perintah "intrandom" berikut ini!


\>intrandom(10,6)


    [4,  2,  6,  2,  4,  2,  3,  2,  2,  6]

Di jendela panduan, Anda dapat mengklik kata apa saja untuk menelusuri referensi
atau fungsi terkait.


Misalnya, coba klik kata "random" di jendela panduan (baik di dalam teks maupun di
bagian "See:"). Anda akan menemukan penjelasan fungsi "random" untuk membangkitkan
bilangan acak berdistribusi seragam antara 0,0 dan 1,0, lalu dari sana dapat
membuka panduan fungsi "normal", dan seterusnya.


\>random(10)


    [0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
    0.193585,  0.463387,  0.095153,  0.595017]

\>normal(10)


    [-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
    -0.733427,  -0.526167,  1.10018,  0.108453]

# Matriks dan Vektor

EMT merupakan aplikasi matematika yang memahami "bahasa matriks", artinya EMT
menggunakan vektor dan matriks untuk perhitungan tingkat lanjut. Suatu vektor atau
matriks dapat didefinisikan menggunakan tanda kurung siku [...]. Elemen-elemen
dalam satu baris dipisahkan oleh koma (,), sedangkan antarbaris dipisahkan oleh
titik koma (;).


Vektor dan matriks dapat disimpan ke dalam variabel seperti nilai biasa.


\>v=[4,5,6,3,2,1]


    [4,  5,  6,  3,  2,  1]

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Karena EMT memahami bahasa matriks, EMT memiliki kemampuan yang sangat kuat
untuk menyelesaikan masalah aljabar linear, statistika, dan optimisasi.


Vektor juga dapat dibuat menggunakan rentang nilai dengan langkah tertentu memakai
tanda titik dua (:), seperti contoh berikut.


\>c=1:5


    [1,  2,  3,  4,  5]

\>w=0:0.1:1


    [0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]

\>mean(w^2)


    0.35

# Bilangan Kompleks

EMT juga mendukung bilangan kompleks beserta banyak fungsi terkait. Satuan
imajiner


dituliskan dengan huruf besar I saat masukan, tetapi ditampilkan sebagai huruf
kecil i.


  re(x) : bagian riil dari bilangan kompleks x.  
   im(x) : bagian imajiner dari bilangan kompleks x.  
   complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.  
   conj(x) : sekawan (konjugat) kompleks dari x.  
   arg(x) : argumen (sudut dalam radian) dari bilangan kompleks x.  
   real(x) : mengubah x menjadi bilangan riil.  

Jika bagian imajiner x tidak sesuai atau diberikan bilangan riil negatif ke
fungsi riil, hasilnya akan memunculkan pesan galat.


  &gt;sqrt(-1) // Galat!  
   &gt;sqrt(complex(-1))  

\>z=2+3\*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))


    2+3i
    2
    3
    2-3i
    0.982793723247
    56.309932474
    56.309932474

\>deg(arg(I)) // 90°


    90

\>sqrt(-1)


    Floating point error!
    Error in sqrt
    Error in:
    sqrt(-1) ...
            ^

\>sqrt(complex(-1))


    0+1i

EMT selalu menganggap hasil perhitungan sebagai bilangan riil secara bawaan dan
tidak otomatis mengubahnya menjadi bilangan kompleks.


Oleh karena itu, sqrt(-1) akan menimbulkan galat, sedangkan akar kuadrat
kompleks terdefinisi dengan semestinya. Untuk mengubah bilangan riil menjadi
kompleks, Anda dapat menambahkan 0i atau menggunakan fungsi "complex".


\>complex(-1), sqrt(%)


    -1+0i 
    0+1i

# Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolik (eksak) dengan bantuan
perangkat lunak Maxima. Maxima otomatis terpasang di komputer Anda saat EMT
dipasang, meskipun Anda juga dapat memasang Maxima secara terpisah.


Pengguna Maxima yang sudah berpengalaman perlu memperhatikan bahwa terdapat sedikit
perbedaan sintaks antara sintaks asli Maxima dan sintaks ekspresi simbolik di
EMT.


Untuk menjalankan perhitungan matematika simbolik di EMT, awali perintah dengan
tanda "&amp;". Setiap ekspresi yang diawali "&amp;" diproses sebagai ekspresi simbolik
oleh Maxima.


\>&(a+b)^2


    
                                          2
                                   (b + a)
    

\>&expand((a+b)^2), &factor(x^2+5\*x+6)


    
                                2            2
                               b  + 2 a b + a
    
    
                               (x + 2) (x + 3)
    

\>&solve(a\*x^2+b\*x+c,x) // rumus kuadratik / abc


    
                         2                         2
    - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a
    

\>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan


    
                                    2    2
                                   a  - b
                                   -------
                                    b + a
    
    
                                    a - b
    

\>10! // nilai faktorial (modus numerik EMT)


    3628800

\>&10! // nilai faktorial (simbolik dengan Maxima)


    
                                   3628800
    

Untuk menggunakan perintah Maxima secara langsung (menyerupai perintah di layar
Maxima), awali perintahnya dengan "::" pada baris perintah EMT. Sintaks Maxima
disesuaikan agar selaras dengan EMT (disebut "modus kompatibilitas").


\>factor(1000) // mencari faktor prima/pembagi 1000 (EMT)


    [2,  2,  2,  5,  5,  5]

\>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima) 


    
                                     3  3
                                    2  5
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda sudah mahir menggunakan Maxima, Anda dapat memakai sintaks asli
perintah Maxima dengan mengawali setiap perintah menggunakan ":::". Perhatikan
bahwa harus ada spasi antara ":::" dan perintahnya.


\>::: binomial(5,2); // nilai C(5,2)


    
                                      10
    

\>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)


    
                          (m - 3) (m - 2) (m - 1) m
                          -------------------------
                                     24
    

\>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y) 


    
                        cos(x) cos(y) - sin(x) sin(y)
    

\>::: trigexpand(sin(x+y));


    
                        cos(x) sin(y) + sin(x) cos(y)
    

\>::: trigsimp(((1-sin(x)^2)\*cos(x))/cos(x)^2+tan(x)\*sec(x)^2) // menyederhanakan ekspresi trigonometri


    
                                           4
                               sin(x) + cos (x)
                               ----------------
                                      3
                                   cos (x)
    

Untuk menyimpan ekspresi simbolik ke dalam variabel, gunakan tanda "&amp;=".


\>p1 &= (x^3+1)/(x+1)


    
                                     3
                                    x  + 1
                                    ------
                                    x + 1
    

\>&ratsimp(p1)


    
                                   2
                                  x  - x + 1
    

Untuk menyubstitusikan nilai ke dalam variabel, gunakan perintah "with".


\>&p1 with x=3 // (3^3+1)/(3+1)


    
                                      7
    

\>&p1 with x=a+b, &ratsimp(%) // substitusi dengan ekspresi/variabel baru


    
                                        3
                                 (b + a)  + 1
                                 ------------
                                  b + a + 1
    
    
                         2                  2
                        b  + (2 a - 1) b + a  - a + 1
    

\>&diff(p1,x) // turunan p1 terhadap x


    
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    

\>&integrate(p1,x) // integral p1 terhadap x


    
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
    

# Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitungan simbolik dengan lebih rapi
menggunakan LaTeX. Untuk melakukannya, tambahkan tanda dolar ($) di depan
tanda &amp; pada setiap perintah Maxima.


 Perhatikan bahwa fitur ini hanya dapat menghasilkan tampilan yang diharapkan
apabila perangkat lunak LaTeX sudah terpasang di komputer Anda.


\>$&(a+b)^2

\>$&expand((a+b)^2), $&factor(x^2+5\*x+6)

\>$&solve(a\*x^2+b\*x+c,x) // rumus kuadratik / abc

\>$&(a^2-b^2)/(a+b), $&ratsimp(%)


# Selamat Belajar dan Berlatih!

Baik, itulah sekilas pengantar penggunaan perangkat lunak EMT. Masih banyak
kemampuan EMT yang akan Anda pelajari dan praktikkan.


Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT yang telah
dijelaskan di atas, silakan lakukan langkah-langkah berikut:


* 
Carilah soal-soal matematika dari buku-buku Matematika.
*  - Tambahkan beberapa baris perintah EMT pada notebook ini.
*  - Selesaikan soal-soal matematika tersebut menggunakan EMT.
*  Pilih soal-soal yang sesuai dengan perintah-perintah yang sudah dijelaskan dan
* dicontohkan di atas.


## Penyelesaian Soal-Soal Latihan Baru

1. Sistem Persamaan Linear Tiga Variabel (SPLTV)


 Tentukan nilai x, y, dan z yang memenuhi:


 x + 2y - z = 4


 2x - y + 3z = 9


 -x + 3y + 2z = 7


\>Mkoef = [1, 2, -1; 2, -1, 3; -1, 3, 2];

\>Vhasil = [4; 9; 7];

\>solspltv = Mkoef \\ Vhasil


              2.4 
              1.8 
                2 

Diperoleh x = 2.4, y = 1.8, dan z = 2.


2. Pemfaktoran, Turunan, dan Integral dari f(x) = x^3 - 3x^2 - 4x + 12


 (a) Faktorkan f(x) dan cari akar-akar f(x) = 0.


 (b) Tentukan turunan pertama f'(x) dan nilai f'(3).


 (c) Hitung integral tak tentu dan integral tentu f(x) pada [-2, 2].


\>g &= x^3 - 3\*x^2 - 4\*x + 12;

\>&factor(g), &solve(g=0, x)


    
                           (x - 3) (x - 2) (x + 2)
    
    
                           [x = - 2, x = 2, x = 3]
    

\>dg &= diff(g, x)


    
                                   2
                                3 x  - 6 x - 4
    

\>&dg with x=3


    
                                      5
    

\>&integrate(g, x), &integrate(g, x, -2, 2)


    
                             4
                            x     3      2
                            -- - x  - 2 x  + 12 x
                            4
    
    
                                      32
    

3. Bilangan Kompleks dan Konversi Satuan Kecepatan


 (a) Diketahui z1 = 2 - 3i dan z2 = -1 + 4i. Hitung z1 + z2, z1 * z2, z1 / z2,


     modulus abs(z1), dan konjugat conj(z1).


 (b) Kecepatan kendaraan adalah 120 km/jam. Nyatakan dalam m/detik dan mil/jam.


\>z1 = 2 - 3\*I; z2 = -1 + 4\*I;

\>z1 + z2, z1 \* z2, z1 / z2, abs(z1), conj(z1)


    1+1i
    10+11i
    -0.823529-0.294118i
    3.60555127546
    2+3i

\>120km/1h -\> " m/sec", 120km/1h -\> " miles/h"


    33.3333333333 m/sec
    74.5645430685 miles/h

4. Statistika Deskriptif Sederhana


 Diberikan data pengukuran: [65, 72, 78, 81, 84, 88, 90, 74, 79, 86].


 Hitung rata-rata (mean), simpangan baku (dev), median, nilai minimum, dan maksimum.


\>datauji = [65, 72, 78, 81, 84, 88, 90, 74, 79, 86];

\>mean(datauji), dev(datauji), median(datauji), min(datauji), max(datauji)


    79.7
    7.78959419853
    80
    65
    90

# EMT untuk Statistika

Mengarahkan direktori kerja EMT ke folder berkas pendukung:


\>cd("C:/Users/ACER/Downloads/statistika Aplikasi Komputer");


Dalam buku catatan (notebook) ini, kita mendemonstrasikan plot statistik utama, uji statistik,
dan distribusi di dalam Euler.


Mari kita mulai dengan beberapa statistika deskriptif.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997];

\>mean(M), dev(M),


    999.9
    2.72641400622

Plot kotak-dan-kumis (box-and-whiskers plot):


\>aspect(1.75); boxplot(M):


![images/TugasAplikom8Anas25030630037-001.png](images/TugasAplikom8Anas25030630037-001.png)

Menghitung peluang nilai &gt; 1005 pada distribusi normal:


\>(1-normaldis(1005,mean(M),dev(M)))\*100; print(%,2,0,unit="%")


    3.07%

## Tabel

\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];

\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasAplikom8Anas25030630037-002.png](images/TugasAplikom8Anas25030630037-002.png)

\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

\>(T[,1]+T[,2])/2 // titik tengah dari setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

\>plot2d("qnormal(x,m,d)\*sum(v)\*4",xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasAplikom8Anas25030630037-003.png](images/TugasAplikom8Anas25030630037-003.png)

## Membaca Tabel dari Berkas

(Pastikan table.dat.txt sudah diubah menjadi table.dat di folder kerja)


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");

\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>load over statistics;

\>writetable(MT[1:4],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    MT is not a variable!
    Error in:
    writetable(MT[1:4],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok ...
                      ^

\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>tok


    Variable tok not found!
    Error in:
    tok ...
       ^

\>MT[1]


    MT is not a variable!
    Error in:
    MT[1] ...
         ^

\>writetable(MT,wc=5)


    Variable or function MT not found.
    Error in:
    writetable(MT,wc=5) ...
                 ^

\>Table={{readtable("table.dat",ctok=ctok)}};


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>writetable(Table,ctok=ctok,wc=5);


    Variable or function Table not found.
    Error in:
    writetable(Table,ctok=ctok,wc=5); ...
                    ^

\>{c,i}=tablecol(MT,[5,6]);


    Variable or function MT not found.
    Error in:
    {c,i}=tablecol(MT,[5,6]); ...
                     ^

\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


    Variable or function i not found.
    Error in:
    j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok) ...
                              ^

\>MT=Table[1];


    Table is not a variable!
    Error in:
    MT=Table[1]; ...
               ^

\>mean(tablecol(MT,6))


    Variable or function MT not found.
    Error in:
    mean(tablecol(MT,6)) ...
                    ^

\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    Variable or function MT not found.
    Error in:
    {xu,count}=getstatistics(tablecol(MT,2)); xu, count, ...
                                        ^

\>writetable(count',labr=tok[xu])


    Variable count not found!
    Error in:
    writetable(count',labr=tok[xu]) ...
                     ^

\>v:=indexof(tok,["g","vg"])


    Variable or function tok not found.
    Error in:
    v:=indexof(tok,["g","vg"]) ...
                  ^

\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


    Variable or function MT not found.
    Error in:
    MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5); ...
                         ^

\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


    Variable or function i not found.
    Error in:
    writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7); ...
                    ^

\>i=sortedrows(MT,[2,4]);


    Variable or function MT not found.
    Error in:
    i=sortedrows(MT,[2,4]); ...
                   ^

\>writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


    Variable or function i not found.
    Error in:
    writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok) ...
                            ^

\>MT24=tablecol(MT,[2,4]);


    Variable or function MT not found.
    Error in:
    MT24=tablecol(MT,[2,4]); ...
                    ^

\>{xu1,xu2,count}=getstatistics(MT24[1],MT24[2]);


    MT24 is not a variable!
    Error in:
    {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...
                                         ^

\>writetable(count,labr=tok[xu1],labc=tok[xu2])


    Variable or function count not found.
    Error in:
    writetable(count,labr=tok[xu1],labc=tok[xu2]) ...
                    ^

\>filename="test.dat";

\>writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


    Variable or function count not found.
    Error in:
    writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename); ...
                    ^

\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs);


    Could not open the file
    test.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>writetable(MT2,labr=hdr,labc=hd)


    Variable or function MT2 not found.
    Error in:
    writetable(MT2,labr=hdr,labc=hd) ...
                  ^

\>fileremove(filename);


# Distribusi

\>p=normal(1,1000);

\>plot2d(p,distribution=20,style="\\/");

\>plot2d("qnormal(x,0,1)",add=1):


![images/TugasAplikom8Anas25030630037-004.png](images/TugasAplikom8Anas25030630037-004.png)

\>p=normal(10,1000); boxplot(p):


![images/TugasAplikom8Anas25030630037-005.png](images/TugasAplikom8Anas25030630037-005.png)

\>k=intrandom(1,6000,6);

\>columnsplot(getmultiplicities(1:6,k));

\>ygrid(1000,color=red):


![images/TugasAplikom8Anas25030630037-006.png](images/TugasAplikom8Anas25030630037-006.png)

\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasAplikom8Anas25030630037-007.png](images/TugasAplikom8Anas25030630037-007.png)

\>plot2d("normaldis",-4,4):


![images/TugasAplikom8Anas25030630037-008.png](images/TugasAplikom8Anas25030630037-008.png)

Plot densitas dengan arsiran (&gt;filled):


\>plot2d("qnormal(x,1,1.5)",-4,6);

\>plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasAplikom8Anas25030630037-009.png](images/TugasAplikom8Anas25030630037-009.png)

\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasAplikom8Anas25030630037-010.png](images/TugasAplikom8Anas25030630037-010.png)

\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

## Distribusi Diskrit

\>wd=((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

\>function wrongdice(n,m) := find(wd,random(n,m))

\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasAplikom8Anas25030630037-011.png](images/TugasAplikom8Anas25030630037-011.png)

\>function checkrandom(v,delta=1)


    K=max(v); n=cols(v);
    fr=getfrequencies(v,1:K);
    return max(abs(fr/n-1/K)) < delta/sqrt(n);
    endfunction
</pre>
\>checkrandom(wrongdice(1,1000000))


    0

\>checkrandom(intrandom(1,1000000,6))


    1

\>bindis(410,1000,0.4)


    0.751401349654

\>clopperpearson(410,1000)


    [0.37932,  0.441212]

\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

\>invbindis(0.75,1000,0.4)


    409.932733047

\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Memplot Data

\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];

\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];

\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';

\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

\>statplot(YT,BT1,"b"):


![images/TugasAplikom8Anas25030630037-012.png](images/TugasAplikom8Anas25030630037-012.png)

\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];

\>figure(2,1);

\>figure(1); columnsplot(BW[6,3:7],P,color=CP);

\>figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);

\>figure(0):


![images/TugasAplikom8Anas25030630037-013.png](images/TugasAplikom8Anas25030630037-013.png)

\>J:=BW[,1]'; DP:=BW[,3:7]';

\>dataplot(YT,BT',color=CP);

\>labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasAplikom8Anas25030630037-014.png](images/TugasAplikom8Anas25030630037-014.png)

\>columnsplot3d(BT,scols=P,srows=YT,angle=30°,ccols=CP):


![images/TugasAplikom8Anas25030630037-015.png](images/TugasAplikom8Anas25030630037-015.png)

\>shrinkwindow(\>smaller);

\>mosaicplot(BT',srows=YT,scols=P,color=CP,style="#");

\>shrinkwindow():


![images/TugasAplikom8Anas25030630037-016.png](images/TugasAplikom8Anas25030630037-016.png)

\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasAplikom8Anas25030630037-017.png](images/TugasAplikom8Anas25030630037-017.png)

\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasAplikom8Anas25030630037-018.png](images/TugasAplikom8Anas25030630037-018.png)

\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasAplikom8Anas25030630037-019.png](images/TugasAplikom8Anas25030630037-019.png)

\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasAplikom8Anas25030630037-020.png](images/TugasAplikom8Anas25030630037-020.png)

\>v=strtochar("the quick brown fox jumps over the lazy dog");

\>w=ascii("a"):ascii("z"); x=getmultiplicities(w,v);

\>cw=[]; for k=w; cw=cw|char(k); end;

\>columnsplot(x,lab=cw,width=0.05):


![images/TugasAplikom8Anas25030630037-021.png](images/TugasAplikom8Anas25030630037-021.png)

\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i);

\>columnsplot(x,lab=i,width=0.05,<frame,<grid);

\>yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0);

\>textbox(["Binomial distribution","with p=0.4"]):


![images/TugasAplikom8Anas25030630037-022.png](images/TugasAplikom8Anas25030630037-022.png)

\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

\>vu:=unique(v)


    [3,  5,  6,  8]

\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasAplikom8Anas25030630037-023.png](images/TugasAplikom8Anas25030630037-023.png)

\>x=normal(1,20);

\>xs=sort(x);

\>figure(2,1);

\>figure(1); plot2d("empdist",-4,4;xs);

\>figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));

\>figure(0):


![images/TugasAplikom8Anas25030630037-024.png](images/TugasAplikom8Anas25030630037-024.png)

\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasAplikom8Anas25030630037-025.png](images/TugasAplikom8Anas25030630037-025.png)

\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x));

\>plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical);

\>plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Anas25030630037-026.png](images/TugasAplikom8Anas25030630037-026.png)

\>function medianexpand(x,n) := median(x,p=linspace(0,1,n-1));

\>x=random(1000); y=random(400);

\>plot2d("x",0,1,style="--");

\>plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Anas25030630037-027.png](images/TugasAplikom8Anas25030630037-027.png)

# Regresi dan Korelasi

\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

\>figure(2,1);

\>figure(1); statplot(x,y,"b",xl="Regression");

\>plot2d("evalpoly(x,p)",\>add,color=blue,style="--");

\>plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--");

\>figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w);

\>figure(0):


![images/TugasAplikom8Anas25030630037-028.png](images/TugasAplikom8Anas25030630037-028.png)

Membuat berkas table1.dat sementara karena belum tersedia di folder:


\>open("table1.dat","w");

\>writeln("No Sex Age Mother Father Siblings");

\>writeln("1 m 20 48 51 2");

\>writeln("2 f 19 45 49 1");

\>writeln("3 f 21 50 53 3");

\>writeln("4 m 20 46 48 1");

\>writeln("5 f 22 52 55 2");

\>writeln("6 m 19 44 47 0");

\>writeln("7 f 20 47 50 2");

\>writeln("8 m 21 49 52 1");

\>close();


\>{MS,hd}=readtable("table1.dat",tok2:=["m","f"]);

\>writetable(MS,labc=hd,tok2:=["m","f"]);


            No       Sex       Age    Mother    Father  Siblings
             1         m        20        48        51         2
             2         f        19        45        49         1
             3         f        21        50        53         3
             4         m        20        46        48         1
             5         f        22        52        55         2
             6         m        19        44        47         0
             7         f        20        47        50         2
             8         m        21        49        52         1

\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/TugasAplikom8Anas25030630037-029.png](images/TugasAplikom8Anas25030630037-029.png)

\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [3.95489,  0.97995]

\>da:=mean(cs[2]-cs[1])


    3

\>plot2d(cs[1],cs[2],\>points);

\>plot2d("evalpoly(x,ps)",color=red,style=".",\>add);

\>plot2d("x+da",color=blue,\>add):


![images/TugasAplikom8Anas25030630037-030.png](images/TugasAplikom8Anas25030630037-030.png)

\>boxplot(cs,["mothers","fathers"]):


![images/TugasAplikom8Anas25030630037-031.png](images/TugasAplikom8Anas25030630037-031.png)

\>median(cs[2])-median(cs[1])


    3

\>correl(cs[1],cs[2])


    0.979949874687

\>rankcorrel(cs[1],cs[2])


    0.97619047619

# Membuat Fungsi Baru

\>function skew(x:vector)


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
\>data=normal(20); skew(normal(10))


    -0.198710316203

\>function skew1(x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

\>ds:=sum(intrandom(1000,3,6))';

\>fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

\>columnsplot(fs,lab=3:18):


![images/TugasAplikom8Anas25030630037-032.png](images/TugasAplikom8Anas25030630037-032.png)

\>function map countways(k;n,m)


    if n==1 then return k>=1 && k<=m;
    else
      s=0;
      for i=1 to m; s=s+countways(k-i,n-1,m); end;
      return s;
    endif;
    endfunction
</pre>
\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

\>plot2d(3:18,cw/6^3\*1000,\>add); plot2d(3:18,cw/6^3\*1000,\>points,\>add):


![images/TugasAplikom8Anas25030630037-033.png](images/TugasAplikom8Anas25030630037-033.png)

\>longformat; 1/sqrt(10)


    0.316227766017

\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/TugasAplikom8Anas25030630037-034.png](images/TugasAplikom8Anas25030630037-034.png)

\>dev(median(M)')


    0.374460271535

\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m));

\>t=(1:n)/n; figure(2,1);

\>figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add);

\>figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add);

\>figure(0):


![images/TugasAplikom8Anas25030630037-035.png](images/TugasAplikom8Anas25030630037-035.png)

# Uji Statistik

\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

\>s=200+normal([1,100])\*10;

\>ttest(mean(s),dev(s),100,200)


    0.0218365848476

\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasAplikom8Anas25030630037-036.png](images/TugasAplikom8Anas25030630037-036.png)

\>t=count(R,21);

\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;

\>t1=sum(t[1:2]) | t[3:7] | sum(t[8:21]);

\>b1=sum(b[1:2]) | b[3:7] | sum(b[8:21]);

\>chitest(t1,b1)


    0.53921579764

\>A=[23,37,43,52,64,74;27,39,41,49,63,76];

\>writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

\>tabletest(A)


    0.990701632326

\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

\>contingency(A)


    0.0427225484717

## Beberapa Uji Lainnya

\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

\>ranktest(a,b)


    0.00199969612469

\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];

\>signtest(a,b)


    0.0546875

\>wilcoxon(a,b)


    0.0296680599405

\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

\>n:=10000000; r:=random(1,n);

\>a:=0.05; d:=differences(nonzeros(r<a));

\>m=getmultiplicities(1:100,d); plot2d(m);

\>plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasAplikom8Anas25030630037-037.png](images/TugasAplikom8Anas25030630037-037.png)

\>remvalue n;


# Pengantar bagi Pengguna Proyek R

## Sintaksis Dasar

\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

\>x=[10.4,5.6,3.1,6.4,21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

\>function seq(a,b,c) := a:b:c;

\>seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

\>function rep(x:vector,n:index) := flatten(dup(x,n));

\>rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

\>125km -\> " miles"


    77.6713990297 miles

\>a=2; a<-4


    0

\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

\>u"&#169; René Grothmann"


    Â© RenÃ© Grothmann

\>chartoutf([480])


    Ç 

\>"pi = "+pi


    pi = 3.14159265359

## Pengindeksan (Indexing)

\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

\>function pilih(v,i,s) := v[indexof(s,i)];

\>s=["first","second","third","fourth"];

\>pilih(x,["first","third"],s)


    [10.4,  3.1]

## Tipe Data

\>v=[]; for i=1 to 10000; v=v|i; end;

\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;

\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

\>function tostr(v)


    s="[";
    loop 1 to length(v);
      s=s+print(v[#],2,0);
      if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

## Faktor dan Tabel

\>austates=["tas","sa","qld","nsw","nsw","nt","wa","wa", ...  
\>   "qld","vic","nsw","vic","qld","qld","sa","tas", ...  
\>   "sa","nt","wa","vic","qld","nsw","nsw","wa", ...  
\>   "sa","act","nsw","vic","vic","act"];

\>incomes=[60,49,40,61,64,60,59,54,62,69,70,42,56, ...  
\>   61,61,61,58,51,48,65,49,49,41,48,52,46, ...  
\>   59,46,58,43];

\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

\>function map tappl(i;f$:call,cat,x)


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

\>function makef(t)


    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);

\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

\>function tapply(t:vector,tf,f$:call)


    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
      ind=nonzeros(f==i);
      if length(ind)==0 then x[i]=NAN;
      else x[i]=f$(t[ind]);
      endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

## Larik (Arrays)

\>format(5,dense); X=redim(1:20,4,5)


    Variable or function dense not found.
    Error in:
    format(5,dense); X=redim(1:20,4,5) ...
                  ^

\>X[,2:3]


    X is not a variable!
    Error in:
    X[,2:3] ...
           ^

\>function setmatrixvalue(M,i,j,v) ...


    loop 1 to max(length(i),length(j),length(v))
      M[i{#},j{#}]=v{#};
    end;
    endfunction
</pre>
\>setmatrixvalue(X,1:3,3:-1:1,0); X,


    Variable or function X not found.
    Error in:
    setmatrixvalue(X,1:3,3:-1:1,0); X, ...
                    ^

\>(1:5)\*(1:5)'


    Real 5 x 5 matrix
    
                      1                   2     ...
                      2                   4     ...
                      3                   6     ...
                      4                   8     ...
                      5                  10     ...

\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p');

\>u=sort(unique(q)); f=getmultiplicities(u,q);

\>statplot(u,f,"h"):


![images/TugasAplikom8Anas25030630037-038.png](images/TugasAplikom8Anas25030630037-038.png)

\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

\>plot2d(q,distribution=11):


![images/TugasAplikom8Anas25030630037-039.png](images/TugasAplikom8Anas25030630037-039.png)

\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x);

\>plot2d(x,y,\>bar,style="/"):


![images/TugasAplikom8Anas25030630037-040.png](images/TugasAplikom8Anas25030630037-040.png)

## List dan Koleksi

\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

\>(L[4])[2]


    1992

## Masukan dan Keluaran Berkas

\>a=random(1,100); mean(a), dev(a),


    0.498153065742
    0.280371299045

\>filename="test.dat";

\>writematrix(a',filename);

\>a=readmatrix(filename)';

\>fileremove(filename);

\>mean(a), dev(a),


    0.498153065742
    0.280371299045

\>filename="test.csv";

\>writematrix(random(5,3),file=filename,separator=",");

\>fileremove(filename);

\>s1:="f m mf m mm fffm mf";

\>s2:="f ffm mf f";

\>tok:=["f","m"]


    f
    m

\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>   getmultiplicities(tok,strtokens(s2));

\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       1       2
           2       2       0

\>file="test.dat"; open(file,"w");

\>writeln("A,B,C"); writematrix(random(3,3));

\>close();

\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

\>L=readtable(file,\>list);

\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

\>mean(L[1])


         0.404717816227 
         0.371019411927 
         0.755468863163 

## Berkas CSV

\>file="test.csv";

\>M=random(3,3); writematrix(M,file);

\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

\>readmatrix(file)


          0.82211977331      0.821531098723      0.777124060809 
         0.848294712186      0.323776772488      0.650142235338 
         0.148230182752      0.329745971611      0.626190107421 

\>open(file,"w"); writematrix(M); writematrix(M'); close();

\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


                      1                   0                   0 
                      0                   1                   0 
                      0                   0                   1 

Mengisi excel-data.csv karena berkas lampiran masih 0 byte:


\>open("excel-data.csv","w");

\>writeln("1,0;2,5;3,1");

\>writeln("2,0;4,1;5,3");

\>writeln("3,0;5,8;7,2");

\>writeln("4,0;7,4;9,0");

\>close();

\>printfile("excel-data.csv")


    1,0;2,5;3,1
    2,0;4,1;5,3
    3,0;5,8;7,2
    4,0;7,4;9,0

\>M=readmatrix("excel-data.csv",\>comma)


                      1                 2.5                 3.1 
                      2                 4.1                 5.3 
                      3                 5.8                 7.2 
                      4                 7.4                   9 

\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]):


![images/TugasAplikom8Anas25030630037-041.png](images/TugasAplikom8Anas25030630037-041.png)

\>function myload(file)


    open(file);
    M=[];
    repeat
      until eof();
      v=getvectorline(3);
      if length(v)>0 then M=M_v; else break; endif;
    end;
    close();
    return M;
    endfunction
</pre>
\>myload(file)


          0.82211977331      0.821531098723      0.777124060809 
         0.848294712186      0.323776772488      0.650142235338 
         0.148230182752      0.329745971611      0.626190107421 

\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


          0.82211977331      0.821531098723      0.777124060809 
         0.848294712186      0.323776772488      0.650142235338 
         0.148230182752      0.329745971611      0.626190107421 

\>v=random(1000); mean(v)


    0.503025658217

\>writematrix(v',file); mean(readmatrix(file)')


    0.503025658217

## Menggunakan Tabel

\>file="test.tab"; M=random(3,3);

\>open(file,"w");

\>writetable(M,separator=",",labc=["one","two","three"]);

\>close();

\>printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

\>{M,headings}=readtable(file,\>clabs);

\>writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

## Menganalisis Baris Teks

\>line="2020-11-03, Tue, 1'114.05"


    2020-11-03, Tue, 1'114.05

\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

\>day(vt[1]), ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])), ...  
\>   strrepl(vt[3],"'","")()


    738162
    2
    1114.05

\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\></tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;/tr&gt;

\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");

\>for k=1:length(vt); vt[k](), end;


    1145.45
    5.6

\>function readtd(line)


    v=[]; cp=0;
    repeat
      {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
      until pos==0;
      if length(vt)>0 then v=v|vt[1]; endif;
      cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

## Membaca dari Web

\>function readversion()


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion()


    Version 2024-01-12

## Masukan dan Keluaran Variabel

\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

\>file="test.e";

\>writevar(random(2,2),"M",file);

\>printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

\>load(file); show M,


    M = 
         0.599182058559      0.796028026222 
         0.516724398323      0.299668459907 

\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

\>open(file,"a");

\>writevar(random(2,2),"M1");

\>writevar(random(3,1),"M2");

\>close();

\>load(file); show M1; show M2;


    M1 = 
         0.302870556127      0.153718709511 
         0.750402074672      0.754014506979 
    M2 = 
         0.272129255874 
        0.0532110210149 
         0.702492193185 

\>fileremove(file);

\>open(file,"w"); writeln("M = [");

\>for i=1 to 5; writeln(""+random()); end;

\>writeln("];"); close();

\>printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.344851384551,  0.0807510017715,  0.876519562911,  0.754157709472,
    0.688392638934]

