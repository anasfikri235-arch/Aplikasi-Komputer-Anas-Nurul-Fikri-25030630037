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


$$\left(b+a\right)^2$$\>$&expand((a+b)^2), $&factor(x^2+5\*x+6)


$$\left(x+2\right)\,\left(x+3\right)$$![images/TugasAplikom2Anas25030630037-003.png](images/TugasAplikom2Anas25030630037-003.png)

\>$&solve(a\*x^2+b\*x+c,x) // rumus kuadratik / abc


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,  a\,c}-b}{2\,a} \right] $$\>$&(a^2-b^2)/(a+b), $&ratsimp(%)


$$a-b$$![images/TugasAplikom2Anas25030630037-006.png](images/TugasAplikom2Anas25030630037-006.png)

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

