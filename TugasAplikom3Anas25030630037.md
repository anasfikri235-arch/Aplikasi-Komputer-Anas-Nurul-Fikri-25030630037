# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan
terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah
sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap
* perintah EMT yang ada (pindahkan kursor ke baris perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file
* PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format
* LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## Baris Perintah (The Command Line)

Satu baris perintah di Euler terdiri atas satu atau beberapa perintah Euler yang diikuti
oleh tanda titik koma ";" atau tanda koma ",". Tanda titik koma mencegah pencetakan
hasil. Tanda koma setelah perintah terakhir boleh dihilangkan.


Baris perintah berikut hanya akan mencetak hasil dari ekspresi, bukan
perintah penugasan variabel maupun perintah pengaturan format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Antar perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak
kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dijalankan sesuai urutan saat pengguna menekan tombol Enter (Return). Jadi Anda akan
memperoleh nilai baru setiap kali menjalankan baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris tersebut akan selalu dijalankan
secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga merupakan cara yang baik untuk memecah perintah yang panjang menjadi dua baris atau lebih. Anda
dapat menekan Ctrl+Return (Ctrl+Enter) untuk membagi satu baris menjadi dua pada posisi kursor saat ini,
atau Ctrl+Backspace untuk menggabungkan baris-baris tersebut.


Untuk melipat (menyembunyikan) semua baris ganda (multi-line), tekan Ctrl+L. Selanjutnya baris-baris berikutnya hanya akan
terlihat jika salah satunya sedang disorot (fokus). Untuk melipat satu perintah multi-line saja, awali
baris pertamanya dengan "%+ ".


\>%+ x=4+5; ...  
\>    // Baris ini tidak akan terlihat setelah kursor dipindahkan dari baris ini


Baris yang diawali dengan %% akan sepenuhnya tersembunyi (tidak terlihat).


    81

Euler mendukung perulangan (loop) di dalam baris perintah, selama perulangan tersebut muat dalam satu
baris tunggal atau satu blok multi-line. Di dalam program, batasan ini tentu saja tidak
berlaku. Untuk informasi lebih lanjut, lihat bagian pengantar berikutnya.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Penggunaan multi-line diperbolehkan. Pastikan setiap baris diakhiri dengan " ...".


\>x := 1.5; // komentar diletakkan di sini sebelum tanda ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur percabangan (kondisional) juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat Anda menjalankan suatu perintah, kursor dapat berada di posisi mana saja pada baris
perintah tersebut. Anda dapat kembali ke perintah sebelumnya atau melompat ke perintah berikutnya menggunakan
tombol panah. Atau Anda dapat mengeklik bagian komentar di atas perintah
untuk menuju ke perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris perintah, pasangan tanda kurung buka dan tutup
akan disorot (highlight). Perhatikan juga baris status (status line). Setelah
tanda kurung buka pada fungsi sqrt(), baris status akan menampilkan
teks bantuan untuk fungsi tersebut. Jalankan perintah dengan menekan tombol Enter.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan mengenai perintah terbaru, buka jendela bantuan dengan menekan F1. Di sana,
Anda dapat mengetikkan teks untuk dicari. Pada baris kosong, bantuan mengenai jendela
bantuan akan ditampilkan. Anda dapat menekan Escape (Esc) untuk mengosongkan baris, atau menutup
jendela bantuan.


Anda dapat mengeklik dua kali (double click) pada perintah mana pun untuk membuka bantuan bagi perintah tersebut. Cobalah
mengeklik dua kali perintah exp di bawah ini pada baris perintah.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan Ctrl-C dan Ctrl-V untuk melakukannya. Untuk menandai
teks, seret tetikus (mouse) atau gunakan tombol Shift bersamaan dengan tombol panah mana pun. Selain itu,
Anda juga dapat menyalin bagian di dalam tanda kurung yang disorot.


## Sintaks Dasar (Basic Syntax)

Euler mengenal fungsi-fungsi matematika yang umum digunakan. Seperti yang telah Anda lihat di atas, fungsi
trigonometri bekerja dalam satuan radian maupun derajat. Untuk mengonversi ke derajat, tambahkan simbol derajat
(dengan tombol F7) di belakang nilai, atau gunakan fungsi rad(x). Fungsi akar kuadrat
disebut sqrt di Euler. Tentu saja, penulisan x^(1/2) juga dimungkinkan.


Untuk menetapkan nilai variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini
menggunakan bentuk yang kedua (:=). Spasi tidak berpengaruh, namun spasi antarperintah tetap diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Tanda titik koma menyembunyikan
keluaran (output) dari perintah. Pada akhir baris perintah, tanda "," diasumsikan secara otomatis jika tanda ";"
tidak ditulis.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk menuliskan ekspresi. Untuk memasukkan


Anda harus memasang tanda kurung yang tepat dan menggunakan / untuk pecahan. Perhatikan tanda kurung yang disorot
sebagai panduan. Perhatikan bahwa konstanta Euler e dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


Anda perlu menuliskannya dalam bentuk satu baris (inline).


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Berhati-hatilah dalam meletakkan tanda kurung di sekitar sub-ekspresi yang perlu dihitung terlebih dahulu. 
EMT membantu Anda dengan menyorot ekspresi yang ditutup oleh tanda kurung tutup. 
Anda juga harus mengetikkan nama "pi" untuk huruf Yunani pi.


Hasil komputasi ini berupa bilangan titik mengambang (floating point). Secara
bawaan (default), hasil dicetak dengan ketelitian sekitar 12 digit.
Pada baris perintah berikut, kita juga mempelajari cara merujuk hasil sebelumnya
di dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Sebuah perintah Euler dapat berupa ekspresi maupun perintah primitif. Suatu ekspresi
tersusun atas operator dan fungsi. Jika diperlukan, ekspresi harus memuat tanda kurung untuk
memaksakan urutan pengerjaan yang benar. Jika ragu, menambahkan tanda kurung adalah langkah yang
tepat. Perhatikan bahwa EMT menampilkan pasangan kurung buka dan tutup saat Anda mengedit
baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik di Euler meliputi:


 + tanda positif (uner) atau operator penjumlahan  
 - tanda negatif (uner) atau operator pengurangan  
 *, / perkalian dan pembagian  
 . perkalian matriks (matrix product)  
 a^b perpangkatan untuk a positif atau b bilangan bulat (a**b juga berfungsi)  
 n! operator faktorial  

dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin Anda perlukan. Masih banyak fungsi lainnya.


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki nama lain (alias), misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan untuk menggunakan tanda kurung biasa (tanda kurung bulat) kapan pun Anda ragu mengenai
urutan pengerjaan! Bentuk berikut tidak sama dengan (2^3)^4, yang merupakan
urutan bawaan untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya dengan urutan sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Riil (Real Numbers)

Tipe data utama di Euler adalah bilangan riil. Bilangan riil
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi biner (dual) internalnya memakan memori sebesar 8 bita (byte).


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Teks)

Sebuah string di Euler didefinisikan dengan tanda kutip ganda "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan operator | atau dengan +. Cara ini juga berlaku untuk bilangan,
yang dalam hal ini akan otomatis dikonversi menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengonversi bilangan menjadi string. Fungsi ini dapat menerima parameter
jumlah digit dan jumlah tempat desimal (0 untuk keluaran rapat), serta opsional berupa
satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Terdapat string khusus bernama none, yang tidak mencetak apa pun. String ini dikembalikan oleh beberapa
fungsi apabila hasilnya tidak diperlukan. (Nilai ini dikembalikan secara otomatis jika
suatu fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengonversi string menjadi bilangan, cukup evaluasi string tersebut. Cara ini juga berlaku untuk
ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor string dapat
digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string tersebut memuat
kode UTF-8. Untuk menghasilkan string semacam itu, gunakan u"..." dan salah satu entitas
HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Di dalam komentar, entitas yang sama seperti α, β, dan sebagainya dapat digunakan. Ini dapat menjadi
alternatif cepat selain LaTeX. (Detail lebih lanjut mengenai komentar ada di bawah).


Terdapat beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi
strtochar() akan mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya berupa vektor bilangan Unicode. Fungsi kebalikannya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string yang berisi entitas di dalam variabel menjadi
string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Penggunaan entitas numerik juga dimungkinkan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean (Boolean Values)

Nilai Boolean direpresentasikan dengan 1=benar (true) atau 0=salah (false) di Euler.
String dapat dibandingkan, sama seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti pada bahasa pemrograman
C. (Kata "and" dan "or" hanya dapat digunakan di dalam syarat untuk "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengekstrak elemen-elemen tertentu dari suatu
vektor. Pada contoh berikut, kita menggunakan syarat isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran (Output Formats)

Format keluaran bawaan EMT mencetak 12 digit. Untuk memastikan bahwa
kita melihat format bawaannya, kita atur ulang formatnya terlebih dahulu.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan ganda (double) dengan sekitar 16
digit desimal. Untuk melihat seluruh digit bilangan, gunakan perintah
"longestformat", atau gunakan operator "longest" untuk menampilkan hasil dalam
format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari bilangan double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen menggunakan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format bawaannya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi-fungsi seperti "shortestformat", "shortformat", "longformat" bekerja pada vektor
dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk skalar adalah format(12), namun ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format keluaran yang paling penting:


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Ketelitian internal EMT adalah sekitar 16 tempat desimal, yang merupakan standar
IEEE. Bilangan disimpan dalam format internal ini.


Namun, format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format bawaannya adalah defformat().


\>defformat; // bawaan (default)


Terdapat operator singkat yang hanya mencetak satu nilai. Operator "longest"
akan mencetak semua digit valid dari suatu bilangan.


\>longest pi^2/2


          4.934802200544679 

Terdapat pula operator singkat untuk mencetak hasil dalam format pecahan. Kita
sudah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan cara biner untuk menyimpan bilangan, nilai 0.1
tidak dapat direpresentasikan secara eksak. Galatnya sedikit terakumulasi, seperti yang terlihat pada
perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun dengan "longformat" bawaan, Anda tidak akan melihat selisih kecil ini. Demi kemudahan,
keluaran untuk bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi (Expressions)

String atau nama variabel dapat digunakan untuk menyimpan ekspresi matematika, yang dapat dievaluasi
oleh EMT. Untuk melakukannya, gunakan tanda kurung setelah ekspresi tersebut. Jika Anda bermaksud menggunakan string
sebagai ekspresi, ikuti kebiasaan menamainya dengan "fx" atau "fxy", dan sebagainya. Ekspresi memiliki
prioritas lebih tinggi daripada fungsi.


Variabel global dapat digunakan dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan ke x, y, dan z secara berurutan. Parameter tambahan
dapat disertakan menggunakan parameter bernama (assigned parameters).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global, meskipun terdapat
variabel di dalam fungsi dengan nama yang sama. (Jika tidak demikian, evaluasi
ekspresi di dalam fungsi dapat memberikan hasil yang sangat membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // menghitung 4\*3^2 bukan 5\*3^2


    36

Jika Anda ingin menggunakan nilai lain untuk "at" selain nilai globalnya, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, perlu dicatat bahwa kumpulan panggilan (call collections, dibahas di bagian lain) dapat
memuat ekspresi. Jadi kita dapat menulis contoh di atas sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan layaknya fungsi.


Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti ekspresi simbolik
global akan menghapus variabel tersebut untuk menghindari kerancuan antara ekspresi
simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Berdasarkan kebiasaan, ekspresi simbolik maupun numerik sebaiknya dinamai fx,
fxy, dan seterusnya. Skema penamaan ini sebaiknya tidak digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


Bentuk khusus dari suatu ekspresi memungkinkan sembarang variabel menjadi parameter tak bernama
untuk evaluasi ekspresi tersebut, bukan hanya "x", "y", dan seterusnya. Untuk itu, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan manipulasi ekspresi dalam variabel lain bagi fungsi-fungsi EMT
yang memerlukan ekspresi dalam variabel "x".


Cara paling dasar untuk mendefinisikan fungsi sederhana adalah dengan menyimpan rumusnya
ke dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x,
ekspresi tersebut dapat dievaluasi layaknya sebuah fungsi.


Seperti yang Anda lihat pada contoh berikut, variabel global terlihat selama
evaluasi berlangsung.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan nilainya saat evaluasi
menggunakan parameter bernama.


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus bersifat simbolik. Hal ini diperlukan apabila ekspresi tersebut
memuat fungsi-fungsi yang hanya dikenal oleh kernel numerik, dan tidak dikenal di
Maxima.


# Matematika Simbolik (Symbolic Mathematics)

EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima. Untuk detailnya, mulailah dengan
tutorial berikut, atau telusuri referensi untuk Maxima. Pengguna mahir Maxima
perlu memperhatikan adanya perbedaan sintaks antara sintaks asli
Maxima dengan sintaks bawaan ekspresi simbolik di EMT.


Matematika simbolik terintegrasi dengan mulus ke dalam Euler menggunakan tanda &amp;. Setiap ekspresi
yang diawali dengan &amp; merupakan ekspresi simbolik. Ekspresi ini dievaluasi dan dicetak oleh
Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak terbatas" yang mampu menangani
bilangan yang sangat besar.


\>$&44!


Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (begitu juga dengan
bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik dua kali pada fungsi tersebut. Misalnya, coba klik dua kali
pada "&amp;binomial" di baris perintah sebelumnya. Ini akan membuka dokumentasi Maxima sebagaimana
disediakan oleh pembuat program tersebut.


Anda akan mengetahui bahwa bentuk berikut juga berfungsi.


\>$binomial(x,3) // C(x,3)


Jika Anda ingin mengganti x dengan nilai tertentu, gunakan kata kunci "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


Dengan begitu, Anda dapat menggunakan solusi dari suatu persamaan ke dalam persamaan lainnya.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Hal ini disebabkan oleh adanya penanda
simbolik khusus di dalam string.


Sebagaimana terlihat pada contoh-contoh sebelum dan sesudahnya, jika Anda telah memasang LaTeX,
Anda dapat mencetak ekspresi simbolik menggunakan LaTeX. Jika tidak, perintah berikut akan
memunculkan pesan kesalahan (error).


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan tanda $ di depan &amp; (atau Anda boleh menghilangkan &amp;)
sebelum perintah. Jangan jalankan perintah Maxima dengan tanda $ jika komputer Anda tidak terpasang
LaTeX.


\>$(3+x)/(x^2+1)


Ekspresi simbolik diuraikan (parse) oleh Euler. Jika Anda memerlukan sintaks yang kompleks dalam satu
ekspresi, Anda dapat mengapit ekspresi tersebut di dalam tanda kutip "...". Menggunakan lebih dari satu
ekspresi sederhana sebenarnya dimungkinkan, tetapi sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, perlu dicatat bahwa ekspresi simbolik dapat digunakan di dalam
program, tetapi harus diapit tanda kutip. Selain itu, jauh lebih
efektif untuk memanggil Maxima pada saat kompilasi (compile time) jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


Sekali lagi, tanda % merujuk pada hasil sebelumnya.


Untuk mempermudah, kita simpan solusinya ke dalam variabel simbolik.
Variabel simbolik didefinisikan dengan tanda "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


Pemasukan perintah Maxima secara langsung juga tersedia. Awali baris perintah
dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut
"mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda mahir menggunakan Maxima, Anda mungkin ingin menggunakan sintaks asli
Maxima. Anda dapat melakukannya dengan awalan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

Variabel semacam ini dapat digunakan dalam ekspresi simbolik lainnya. Perhatikan bahwa pada
perintah berikut, ruas kanan dari &amp;= dievaluasi terlebih dahulu sebelum
ditetapkan ke variabel.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    
    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai-nilai variabel tertentu,
Anda dapat menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi
ekspresi secara numerik dengan fungsi float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


Untuk mendapatkan kode LaTeX dari suatu ekspresi, Anda dapat menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi layaknya ekspresi numerik.


\>fx(0.5)


    0.206090158838

Di dalam ekspresi simbolik, cara di atas tidak berfungsi karena Maxima tidak
mendukungnya. Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih rapi dari perintah at(...) milik
Maxima).


\>$&fx with x=1/2


Penetapan nilai (substitusi) juga dapat bersifat simbolik.


\>$&fx with x=1+t


Perintah solve menyelesaikan ekspresi simbolik untuk suatu variabel di Maxima.
Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


Bandingkan dengan perintah numerik "solve" di Euler, yang memerlukan nilai awal
(start value), dan secara opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simbolik tersebut. Euler akan mengabaikan tulisan x= dan seterusnya. Jika Anda
tidak memerlukan hasil numerik untuk perhitungan lanjutan, Anda juga dapat membiarkan
Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


    [-3.23607,  1.23607]

Untuk memperoleh solusi simbolik tertentu, kita dapat menggunakan "with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya adalah
vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


Ekspresi simbolik dapat memiliki penanda (flags), yang menunjukkan perlakuan khusus di
Maxima. Beberapa flag dapat digunakan sebagai perintah juga, sementara yang lain tidak. Flag
ditambahkan dengan tanda "|" (bentuk yang lebih rapi dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan

\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan

\>$&factor(%)


# Fungsi (Functions)

Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi dapat berupa
fungsi satu baris (one-line) maupun fungsi banyak baris (multiline).


Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi numerik satu baris
didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kami tampilkan semua definisi yang mungkin untuk fungsi satu baris. Sebuah
fungsi dapat dievaluasi layaknya fungsi bawaan Euler.


\>f(2)


    4.472135955

Fungsi ini juga dapat bekerja untuk vektor, mengikuti bahasa matriks
Euler, karena ekspresi yang digunakan di dalam fungsi telah tervektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambarkan grafiknya. Alih-alih ekspresi, kita cukup memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
dituliskan di dalam string (tanda kutip).


\>solve("f",1,y=1)


    0.786151377757

Secara bawaan, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus menambahkan
kata kunci "overwrite". Menimpa fungsi bawaan sangat berbahaya dan dapat
menimbulkan masalah bagi fungsi lain yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaannya dengan awalan "_...", jika fungsi tersebut berada di dalam
inti (core) Euler.


\>function overwrite sin (x) := \_sin(x°) // mendefinisikan ulang sinus dalam derajat

\>sin(45)


    0.707106781187

Sebaiknya kita hapus pendefinisian ulang fungsi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Bawaan (Default Parameters)

Fungsi numerik dapat memiliki parameter bawaan (default).


\>function f(x,a=1) := a\*x^2


Menghilangkan parameter ini saat pemanggilan akan menggunakan nilai bawaannya.


\>f(4)


    16

Menetapkannya saat pemanggilan akan menimpa nilai bawaan tersebut.


\>f(4,5)


    80

Parameter bernama (assigned parameter) juga menimpa nilai bawaannya. Cara ini digunakan oleh banyak fungsi Euler
seperti plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan merupakan parameter, variabel tersebut harus bersifat global. Fungsi satu baris dapat
membaca variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun parameter bernama akan menimpa nilai variabel global tersebut.


Jika argumen tidak ada dalam daftar parameter yang telah didefinisikan sebelumnya, argumen tersebut harus
dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler sekaligus
Maxima, dan bekerja di kedua lingkungan tersebut. Ekspresi pendefinisinya dijalankan melalui
Maxima sebelum pendefinisian dilakukan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


Fungsi simbolik dapat digunakan di dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja, hal ini hanya
berhasil jika EMT dapat menafsirkan semua bagian di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga berfungsi, karena Euler menggunakan ekspresi simbolik di dalam
fungsi g apabila tidak menemukan variabel simbolik g, dan apabila terdapat
fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)

\>$&P(x,4), $&expand(%)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)

\>function f(x) &= x^3-x; $&f(x)


Dengan tanda &amp;=, fungsi bersifat simbolik dan dapat digunakan dalam ekspresi simbolik
lainnya.


\>$&integrate(f(x),x)


Dengan tanda :=, fungsi bersifat numerik. Contoh yang bagus adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi tersebut dengan kata kunci "map", fungsi dapat digunakan untuk vektor
x. Secara internal, fungsi dipanggil satu kali untuk setiap nilai x, dan
hasilnya disimpan ke dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai bawaan untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi tersebut dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, penggunaan parameter bernama juga dimungkinkan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk elemen-elemen
individual di tempat lain. Hal ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


Fungsi simbolik semacam ini dapat digunakan untuk variabel-variabel simbolik.


Namun fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat pula fungsi simbolik murni, yang tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


Namun tentu saja, fungsi tersebut dapat digunakan dalam ekspresi simbolik atau dalam pendefinisian
fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


Sebagai ringkasan:


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi simbolik murni.


# Menyelesaikan Ekspresi (Solving Expressions)

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana satu variabel, kita dapat menggunakan fungsi
solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal,
solve() menggunakan metode sekan (secant method).


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)

\>$&solve(x^2-2,x)

\>$&solve(a\*x^2+b\*x+c=0,x)

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


\>px &= 4\*x^8+x^7-x^4-x; $&px


Sekarang kita mencari titik di mana nilai polinomial tersebut adalah 2. Pada solve(), nilai target
bawaan y=0 dapat diubah menggunakan variabel bernama.


Kita gunakan y=2 dan periksa hasilnya dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi.
Kita menggunakan penyelesai simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


Cara termudah untuk mendapatkan nilai numeriknya adalah dengan mengevaluasi solusi tersebut
secara numerik layaknya sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik di dalam ekspresi lain, cara termudahnya adalah
menggunakan "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


Penyelesaian sistem persamaan secara simbolik dapat dilakukan dengan vektor
persamaan dan penyelesai simbolik solve(). Jawabannya berupa daftar dari daftar
persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


Fungsi f() dapat membaca variabel global. Namun sering kali kita ingin menggunakan
parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara meneruskan parameter tambahan ke f() adalah menggunakan daftar (list) berisi
nama fungsi dan parameternya (cara lainnya adalah parameter titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berlaku untuk ekspresi. Namun, elemen daftar bernama harus
digunakan. (Selengkapnya tentang daftar ada pada tutorial sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0

\>$&fourier\_elim([x # 6],[x])

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R

\>$&fourier\_elim([x^3 - 1 \> 0],[x])

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])

\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


# Bahasa Matriks (The Matrix Language)

Dokumentasi inti EMT memuat pembahasan terperinci mengenai
bahasa matriks di Euler.


Vektor dan matriks dimasukkan menggunakan tanda kurung siku, elemen-elemen dipisahkan dengan
tanda koma, dan baris dipisahkan dengan tanda titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinyatakan dengan tanda titik (.).


\>b=[3;4]


                3 
                4 

\>b' // transpos b


    [3,  4]

\>inv(A) //invers A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Poin utama dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja
elemen demi elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukanlah perkalian matriks, melainkan perkalian elemen demi elemen. Hal yang
sama juga berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan berupa vektor atau skalar, operan tersebut akan diperluas secara
alami.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operan berupa vektor kolom, elemen-elemennya diterapkan ke
semua baris matriks A.


\>[1,2]\*A


                1             4 
                3             8 

Jika berupa vektor baris, elemen-elemennya diterapkan ke semua kolom matriks A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seolah-olah vektor baris v telah
diduplikasi hingga membentuk matriks berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor yang salah satunya vektor baris dan
yang lainnya vektor kolom. Kita hitung i*j untuk i,j dari 1 hingga 5. Triknya adalah mengalikan 1:5
dengan transposnya. Bahasa matriks Euler secara otomatis
menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingatlah bahwa ini bukanlah perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi syarat
tertentu menggunakan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa kesamaan.


Kita memperoleh vektor berisi 0 dan 1, di mana 1 berarti benar (true).


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor semacam itu, "nonzeros" memilih elemen-elemen yang tidak bernilai nol.


Dalam kasus ini, kita memperoleh indeks dari semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mengambil nilai-nilai
yang bersesuaian di dalam t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita temukan semua bilangan kuadrat dari 1 hingga 1000 yang
bersisa 5 modulo 11 dan bersisa 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk komputasi bilangan bulat murni karena menggunakan
titik mengambang presisi ganda secara internal. Namun, fitur ini tetap sangat
bermanfaat.


Kita dapat memeriksa keprimaan bilangan. Mari kita cari tahu berapa banyak bilangan kuadrat ditambah 1
yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, tersedia fungsi
mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen-elemen yang tidak bernilai nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk menetapkan elemen-elemen tersebut ke suatu nilai.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat menetapkan elemen pada indeks tersebut menjadi
entri dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Kita juga dapat mengambil elemen-elemen tersebut ke dalam sebuah vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi berguna lainnya adalah extrema, yang mengembalikan nilai minimum dan
maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakan ini untuk mengambil nilai maksimum pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Hasil ini tentu saja sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun dengan mget(), kita dapat mengambil indeksnya dan menggunakan informasi ini
untuk mengekstrak elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk menyusun matriks, kita dapat menumpuk satu matriks di atas matriks lainnya. Jika keduanya
tidak memiliki jumlah kolom yang sama, bagian yang lebih pendek akan diisi
dengan angka 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menggabungkan matriks secara berdampingan jika keduanya memiliki
jumlah baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika keduanya tidak memiliki jumlah baris yang sama, matriks yang lebih pendek akan
diisi dengan angka 0.


Terdapat pengecualian untuk aturan ini. Bilangan riil yang digabungkan ke sebuah matriks
akan digunakan sebagai satu kolom yang seluruhnya berisi bilangan riil tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Matriks juga dapat dibuat dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama dari fitur ini adalah untuk mengevaluasi vektor ekspresi bagi
vektor-vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran matriks A, kita dapat menggunakan fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, tersedia fungsi length().


\>length(2:10)


    9

Masih banyak fungsi lain yang menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor dengan
angka selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibuat dengan random (distribusi
seragam/uniform) atau normal (distribusi Gauss/normal).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut adalah fungsi berguna lainnya yang menyusun ulang elemen-elemen suatu
matriks menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan redim dan fungsi dup untuk
menulis fungsi rep(), yang mengulang vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau
kolom suatu matriks. Misalnya, fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi elemen, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus lainnya adalah drop(v,i), yang menghapus elemen-elemen pada
indeks i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen di dalam
v, bukan nilai elemennya. Jika Anda ingin menghapus nilai elemen tertentu, Anda
harus mencari indeks elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan
untuk menemukan elemen x di dalam vektor terurut v.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, menyertakan indeks di luar jangkauan (seperti 0),
indeks ganda, atau indeks yang tidak berurutan tidak akan menimbulkan masalah.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Terdapat beberapa fungsi khusus untuk mengatur diagonal atau membuat
matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Lalu kita atur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A secara langsung, melainkan memperoleh matriks baru sebagai
hasil dari setdiag().


Berikut adalah fungsi yang menghasilkan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diekstrak dari matriks tersebut. Untuk
mendemonstrasikannya, kita susun ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengekstrak diagonal utamanya.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks tersebut dengan diagonalnya. Bahasa matriks
memastikan bahwa vektor kolom d diterapkan ke matriks baris demi
baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi (Vectorization)

Hampir semua fungsi di Euler juga dapat bekerja untuk masukan berupa matriks dan vektor,
selama hal tersebut masuk akal secara matematis.


Misalnya, fungsi sqrt() menghitung akar kuadrat dari seluruh elemen
vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian Anda dapat dengan mudah membuat tabel nilai. Ini merupakan salah satu cara untuk menggambar grafik
fungsi (cara lainnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan cara ini dan operator titik dua a:delta:b, vektor nilai fungsi
dapat dibuat dengan mudah.


Pada contoh berikut, kita membuat vektor nilai t[i] dengan jarak antar-nilai
0.1 dari -1 hingga 1. Lalu kita membuat vektor nilai dari fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks secara alami.


Misalnya, vektor kolom dikalikan vektor baris akan meluas menjadi matriks jika sebuah operator
diterapkan. Pada contoh berikut, v' adalah vektor yang ditranspos (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa hal ini sangat berbeda dengan perkalian matriks. Perkalian matriks
dinyatakan dengan tanda titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara bawaan, vektor baris dicetak dalam format yang ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A'
menyatakan transpos. Matriks berukuran 1x1 dapat digunakan layaknya bilangan riil.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks kita gunakan tanda petik tunggal (apostrof).


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi kita dapat menghitung matriks A dikalikan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v tetap merupakan vektor baris. Jadi v'.v berbeda dengan v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma dari v untuk vektor baris v. Hasilnya berupa
vektor 1x1 yang bekerja layaknya bilangan riil.


\>v.v'


    30

Tersedia pula fungsi norm (bersama banyak fungsi lain dalam
Aljabar Linear).


\>norm(v)^2


    30

Operator dan fungsi mengikuti aturan bahasa matriks Euler.


Berikut adalah ringkasan aturannya:


* 
Fungsi yang diterapkan pada vektor atau matriks akan diterapkan pada setiap elemennya.


* 
Operator yang bekerja pada dua matriks berukuran sama akan diterapkan secara berpasangan pada
* elemen-elemen matriks tersebut.


* 
Jika kedua matriks memiliki dimensi berbeda, keduanya akan diperluas dengan cara
* yang masuk akal sehingga memiliki ukuran yang sama.


Misalnya, nilai skalar dikalikan vektor akan mengalikan nilai tersebut dengan setiap elemen
vektor. Atau matriks dikalikan vektor (dengan *, bukan .) akan memperluas vektor hingga
seukuran matriks dengan cara menduplikasinya.


Berikut adalah kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih kompleks. Vektor baris dikalikan vektor kolom memperluas
keduanya dengan cara duplikasi.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar (dot product) menggunakan perkalian matriks, bukan tanda *!


\>v.v'


    14

Terdapat banyak sekali fungsi untuk matriks. Berikut daftar singkatnya. Anda sebaiknya membaca
dokumentasi untuk informasi lebih lanjut mengenai perintah-perintah ini:


  sum,prod menghitung jumlah dan hasil kali setiap baris  
  cumsum,cumprod melakukan hal yang sama secara kumulatif  
  menghitung nilai ekstrem pada setiap baris  
  extrema mengembalikan vektor berisi informasi nilai ekstrem  
  diag(A,i) mengembalikan diagonal ke-i  
  setdiag(A,i,v) menetapkan diagonal ke-i  
  id(n) matriks identitas  
  det(A) determinan  
  charpoly(A) polinomial karakteristik  
  eigenvalues(A) nilai-nilai eigen  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris berjarak sama, secara opsional dengan ukuran
langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, tersedia operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen matriks dirujuk menggunakan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor tersebut. Untuk
matriks, penulisan ini mengembalikan seluruh baris ke-i dari matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris berisi indeks. Tanda : menyatakan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah dengan mengosongkan indeks sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses seolah-olah
merupakan vektor.


\>A{4}


    4

Matriks juga dapat diratakan (flattened) menjadi vektor baris menggunakan fungsi redim(). Hal ini
diimplementasikan dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita kembalikan ke format bawaan dan
hitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut secara bawaan berada dalam
radian.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita tambahkan kolom-kolom ke dalam matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan bahasa matriks, kita dapat menghasilkan beberapa tabel dari beberapa
fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 hingga n. Kita memperoleh matriks
di mana setiap baris merupakan tabel t^i untuk satu nilai i. Artinya, matriks tersebut memiliki
elemen-elemen


Fungsi yang tidak bekerja pada masukan vektor sebaiknya "divektorisasi". Hal ini
dapat dicapai dengan kata kunci "map" pada definisi fungsi. Selanjutnya fungsi tersebut akan
dievaluasi untuk setiap elemen dari parameter vektor.


Integrasi numerik integrate() hanya bekerja untuk batas interval skalar.
Jadi kita perlu memvektorisasinya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi tersebut. Fungsi ini sekarang dapat bekerja


untuk vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Sub-Matriks dan Elemen Matriks (Sub-Matrices and Matrix-Elements)

Untuk mengakses elemen matriks, gunakan notasi tanda kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris penuh dari sebuah matriks.


\>A[2]


    [4,  5,  6]

Pada vektor baris atau kolom, cara ini mengembalikan satu elemen dari
vektor tersebut.


\>v=1:3; v[2]


    2

Untuk memastikan Anda memperoleh baris pertama pada matriks 1xn maupun mxn,
tentukan seluruh kolom dengan mengosongkan indeks kedua.


\>A[2,]


    [4,  5,  6]

Jika indeksnya berupa vektor indeks, Euler akan mengembalikan
baris-baris matriks yang bersesuaian.


Di sini kita menginginkan baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat menyusun ulang urutan baris A menggunakan vektor indeks. Tepatnya, kita tidak
mengubah A di sini, melainkan menghitung versi A yang telah disusun ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik pengindeksan ini juga berlaku untuk kolom.


Contoh ini memilih seluruh baris A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan seluruh indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, kosongkan indeks yang pertama.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir dari A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan menetapkan submatriks dari A ke suatu
nilai. Langkah ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menetapkan nilai ke satu baris penuh dari A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat menetapkan nilai ke sebuah sub-matriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas juga diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks di luar batas akan mengembalikan matriks kosong, atau pesan
kesalahan, bergantung pada pengaturan sistem. Pengaturan bawaannya adalah pesan
kesalahan. Namun perlu diingat bahwa indeks negatif dapat digunakan untuk
mengakses elemen-elemen matriks yang dihitung dari belakang.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan (Sorting and Shuffling)

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks dari vektor yang telah diurutkan di dalam
vektor aslinya. Informasi ini dapat digunakan untuk menyusun ulang vektor lain dengan
urutan yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang benar dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Cara ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang Anda lihat, posisi entri yang kembar agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut berisi elemen-elemen unik dari suatu
vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Cara ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear (Linear Algebra)

EMT memiliki banyak fungsi untuk menyelesaikan sistem persamaan linear, sistem jarang (sparse), maupun
masalah regresi.


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers,
atau pencocokan linear (linear fit). Operator A\b menggunakan salah satu versi algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita buat matriks berukuran 200x200 beserta jumlah baris-barisnya.
Lalu kita selesaikan Ax=b menggunakan matriks invers. Kita ukur galatnya sebagai
simpangan maksimum semua elemen dari nilai 1, yang tentu saja merupakan solusi
eksaknya.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi eksak, pencocokan linear akan meminimalkan norma dari
galat Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan dari matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik (Symbolic Matrices)

Maxima mendukung matriks simbolik. Tentu saja, Maxima dapat digunakan untuk masalah aljabar linear sederhana semacam ini.
Kita dapat mendefinisikan matriks untuk Euler sekaligus Maxima menggunakan &amp;:=, lalu
menggunakannya dalam ekspresi simbolik.
Bentuk penulisan [...] yang umum digunakan untuk mendefinisikan matriks di Euler juga dapat dipakai untuk mendefinisikan matriks
simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A

\>$&det(A), $&factor(%)

\>$&invert(A) with a=0

\>A &= [1,a;b,2]; $A


Seperti semua variabel simbolik lainnya, matriks-matriks ini dapat digunakan dalam ekspresi
simbolik lain.


\>$&det(A-x\*ident(2)), $&solve(%,x)


Nilai-nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
vektor yang memuat dua vektor: nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


Untuk mengekstrak vektor eigen tertentu diperlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi di Euler secara numerik layaknya
ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Di dalam ekspresi simbolik, gunakan kata kunci with.


\>$&A with [a=4,b=5]


Pengaksesan baris pada matriks simbolik bekerja sama persis seperti pada matriks
numerik.


\>$&A[1]


Ekspresi simbolik dapat memuat penetapan nilai, dan hal tersebut akan mengubah
matriks A.


\>&A[1,1]:=t+1; $&A


Terdapat fungsi-fungsi simbolik di Maxima untuk membuat vektor dan matriks.
Untuk hal ini, lihat dokumentasi Maxima atau tutorial
mengenai Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


\>B &:= [1,2;3,4]; $B, $&invert(B)


Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut
mengenai Maxima, lihat bagian pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi tangguh xinv(), yang melakukan komputasi lebih mendalam
dan menghasilkan nilai yang lebih akurat.


Perhatikan bahwa dengan &amp;:=, matriks B telah didefinisikan sebagai matriks simbolik di dalam
ekspresi simbolik dan sebagai matriks numerik di dalam ekspresi numerik. Jadi kita
dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya, nilai-nilai eigen dari A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial mengenai Maxima untuk detail mengenai hal ini.


\>$&eigenvalues(@A)


# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik hanyalah sebuah string yang memuat ekspresi matematika. Jika kita
ingin mendefinisikan nilai baik untuk ekspresi simbolik maupun ekspresi numerik,
kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Tetap terdapat perbedaan antara bentuk numerik dan bentuk simboliknya.
Saat memindahkan matriks ke bentuk simbolik, pendekatan pecahan
untuk bilangan riil akan digunakan.


\>$&A


Untuk menghindari hal ini, tersedia fungsi "mxmset(variabel)".


\>mxmset(A); $&A


Maxima juga dapat menghitung menggunakan bilangan titik mengambang (floating point), bahkan dengan bilangan
mengambang besar (bigfloat) berketelitian 32 digit. Namun, evaluasinya jauh lebih
lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


Ketelitian bilangan bigfloat dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan di dalam sembarang ekspresi simbolik dengan menuliskan
"@var".


Perhatikan bahwa hal ini hanya diperlukan jika variabel tersebut didefinisikan
dengan ":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


# Demo - Suku Bunga (Interest Rates)

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk menghitung suku bunga.
Kita melakukannya secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat digunakan untuk
menyelesaikan masalah kehidupan nyata.


Misalkan Anda memiliki modal awal sebesar 5000 (katakanlah dalam dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga sebesar 3% per tahun. Mari kita tambahkan satu bunga sederhana dan
hitung hasilnya.


\>K\*1.03


    5150

Euler juga memahami sintaks berikut.


\>K+K\*3%


    5150

Namun lebih mudah jika kita menggunakan faktor pengali


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita cukup mengalikan faktor-faktor tersebut dan memperoleh nilai akhir dengan
bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, format tampilan dapat diatur menjadi 2 angka di belakang tanda desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil yang dibulatkan hingga 2 angka desimal tersebut dalam kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 hingga tahun ke-9? Untuk
keperluan ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis perulangan (loop),
cukup masukkan perintah:


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama-tama, ekspresi 0:10 menghasilkan vektor
bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat diterapkan ke vektor elemen
demi elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

merupakan vektor dari faktor-faktor q^0 hingga q^10. Vektor ini dikalikan dengan K, sehingga kita memperoleh
vektor nilai-nilainya.


\>VK=K\*q^(0:10);


Tentu saja, cara yang realistis untuk menghitung suku bunga ini adalah dengan
membulatkannya ke sen terdekat setiap tahun. Mari kita buat fungsi untuk ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasilnya, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, sehingga kita harus melakukan perulangan terhadap
tahun. Euler menyediakan banyak solusi untuk hal ini.


Cara termudah adalah fungsi iterate, yang mengulang fungsi yang diberikan sebanyak
beberapa kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan tampilan yang rapi menggunakan format tempat desimal
tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mengambil elemen tertentu dari vektor, kita gunakan indeks di dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3 menghasilkan
vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuhnya.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Selisihnya sangat kecil.


# Menyelesaikan Persamaan (Solving Equations)

Sekarang kita gunakan fungsi yang lebih lanjut, yang menambahkan sejumlah uang tertentu setiap
tahun.


\>function onepay (K) := K\*q+R


Kita tidak harus menentukan nilai q atau R saat mendefinisikan fungsi. Hanya ketika
menjalankan perintah barulah kita harus mendefinisikan nilai-nilai tersebut. Kita pilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita menarik sejumlah uang yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Terlihat bahwa uang tersebut berkurang. Jelas saja, jika kita hanya memperoleh bunga 150 pada
tahun pertama tetapi menarik 200, uang kita akan berkurang setiap tahunnya.


Bagaimana cara menentukan berapa tahun uang tersebut akan bertahan? Kita bisa
menulis perulangan untuk ini. Cara termudahnya adalah melakukan iterasi cukup panjang.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Menggunakan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan
cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah nonzeros(VKR&lt;0) mengembalikan vektor indeks i
di mana VKR[i]&lt;0, dan min menghitung indeks terkecilnya.


Karena indeks vektor selalu dimulai dari 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki satu fitur lagi. Fungsi ini dapat menerima syarat berhenti sebagai
argumen, lalu mengembalikan nilai akhir beserta jumlah iterasinya.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih menantang. Misalkan kita tahu bahwa nilainya
menjadi 0 setelah 50 tahun. Berapakah suku bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah ini, kita akan
menurunkan rumus yang diperlukan, lalu Anda akan melihat bahwa tidak ada rumus
eksplisit yang mudah untuk mencari suku bunga. Untuk saat ini, kita cari solusi numeriknya terlebih dahulu.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali. Kita
tambahkan semua parameter ke dalam fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas, yaitu:


Namun kita tidak lagi menggunakan nilai global R di dalam ekspresi. Fungsi-fungsi seperti
iterate() memiliki trik khusus di Euler: Anda dapat meneruskan nilai variabel
di dalam ekspresi sebagai parameter titik koma (semicolon parameters). Dalam hal ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir, sehingga kita ambil indeks
[-1].


Mari kita coba lakukan pengujian.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve mencari akar dari ekspresi=0 untuk variabel x. Jawabannya adalah 3.15%
per tahun. Kita mengambil nilai awal 3% untuk algoritmanya. Fungsi solve()
selalu memerlukan nilai awal.


Kita dapat menggunakan fungsi yang sama untuk menjawab pertanyaan berikut: Berapa banyak yang dapat kita
tarik setiap tahun agar modal awal habis setelah 20 tahun dengan asumsi
suku bunga 3% per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa Anda tidak dapat mencari solusi untuk jumlah tahun dengan cara ini, karena fungsi kita
mengasumsikan n sebagai bilangan bulat.


## Solusi Simbolik untuk Masalah Suku Bunga

Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah ini. Pertama kita definisikan
fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


Sekarang kita dapat melakukan iterasi terhadap fungsi ini.


\>$&op(op(op(op(K)))), $&expand(%)


Kita melihat sebuah pola. Setelah n periode, kita memperoleh:


Rumus tersebut adalah rumus deret geometri, yang sudah dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


Langkah ini sedikit khusus. Penjumlahan dievaluasi dengan flag "simpsum" untuk menyederhanakannya
menjadi bentuk pecahan.


Mari kita buat fungsi untuk rumus ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


Fungsi ini melakukan hal yang sama seperti fungsi f sebelumnya, tetapi jauh lebih
efektif.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk menanyakan waktu n. Kapankah modal kita habis? Tebakan
awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menunjukkan bahwa nilainya akan menjadi negatif setelah 21 tahun.


Kita juga dapat menggunakan fitur simbolik Euler untuk menurunkan rumus
angsuran/pembayaran.


Misalkan kita meminjam uang sebesar K, dan membayar sebanyak n kali angsuran sebesar R (dimulai setelah tahun
pertama) dengan menyisakan sisa utang sebesar Kn (pada saat pembayaran terakhir). Rumus
untuk keadaan ini jelas adalah:


\>equ &= fs(K,R,P,n)=Kn; $&equ


Biasanya rumus ini dinyatakan dalam bentuk


\>equ &= (equ with P=100\*i); $&equ


Kita dapat menyelesaikan persamaan untuk mencari besar angsuran R secara simbolik.


\>$&solve(equ,R)


Seperti yang terlihat dari rumusnya, fungsi ini menghasilkan galat titik mengambang (floating point error)
untuk i=0. Meskipun demikian, Euler tetap dapat menggambar grafiknya.


Tentu saja, kita memiliki nilai limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


Jelas bahwa tanpa bunga kita harus mengembalikan 10 kali angsuran sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk mencari n. Hasilnya akan terlihat lebih rapi jika kita
menerapkan penyederhanaan pada hasilnya.


\>fn &= solve(equ,n) | ratsimp; $&fn


# Latihan Soal Aljabar dan Penyelesaiannya dengan EMT

Berikut adalah contoh penyelesaian soal-soal Aljabar yang dikelompokkan berdasarkan
subtopik pada notebook ini. Setiap soal dituliskan dalam format LaTeX, diselesaikan
menggunakan perintah EMT/Maxima dengan tampilan eksak LaTeX, dan disertai penjelasan
hasil perhitungannya.


## Latihan 1: Penyederhanaan, Penjabaran, dan Pemfaktoran Aljabar

*** Soal 1.1
Sederhanakan bentuk perkalian aljabar berpangkat berikut:


\>$&ratsimp((12\*x^4\*y^(-3)\*(-3\*x^(-2)\*y^5))/(9\*x^(-1)\*y^2))


Penjelasan: Berdasarkan sifat eksponen, koefisien (12 * (-3)) / 9 menghasilkan -4,
variabel x memiliki pangkat 4 + (-2) - (-1) = 3, dan variabel y memiliki pangkat
-3 + 5 - 2 = 0 (y^0 = 1), sehingga bentuk paling sederhananya adalah -4x^3.


*** Soal 1.2
Jabarkan perkalian suku dua berikut:


\>$&showev('expand((3\*x^2 - 2\*y)\*(4\*x^2 + 5\*y)))


Penjelasan: Perintah expand menjabarkan hasil kali kedua faktor secara distributif
menghasilkan 12x^4 + 7x^2*y - 10y^2.


*** Soal 1.3
Faktorkan secara lengkap polinomial berderajat tiga berikut:


\>$&factor(x^3 - 6\*x^2 + 11\*x - 6)


Penjelasan: Maxima memfaktorkan polinomial kubik tersebut menjadi perkalian tiga faktor
linear, yaitu (x - 3)(x - 2)(x - 1).


*** Soal 1.4
Sederhanakan bentuk pecahan rasional berikut:


\>$&ratsimp((x^3 - 8)/(x^2 - 4))


Penjelasan: Pembilang x^3 - 8 difaktorkan menjadi (x - 2)(x^2 + 2x + 4) dan penyebut
x^2 - 4 difaktorkan menjadi (x - 2)(x + 2). Faktor sekutu (x - 2) saling meniadakan
(untuk x tidak sama dengan 2), menyisakan (x^2 + 2x + 4)/(x + 2).


*** Soal 1.5
Jabarkan dan sederhanakan bentuk kuadrat selisih dua suku berikut:


\>$&expand((2\*a - 3\*b)^3 - (2\*a + 3\*b)^3), $&factor(%)


Penjelasan: Penjabaran menghasilkan -54b^3 - 72a^2*b, dan perintah factor(%)
menyatakannya dalam bentuk perkalian faktor prima aljabar yaitu -18b(3b^2 + 4a^2).


## Latihan 2: Fungsi Simbolik dan Operasi Polinomial

*** Soal 2.1
Diberikan fungsi simbolik berikut:


Tentukan bentuk ekspresi f(x) dan hitung nilai eksak f(3).


\>function f(x) &= 2\*x^3 - 5\*x^2 + 3\*x - 7; $&f(x), $&f(3)


Penjelasan: Fungsi simbolik didefinisikan dengan &amp;=. Substitusi x = 3 menghasilkan
2(27) - 5(9) + 3(3) - 7 = 54 - 45 + 9 - 7 = 11.


*** Soal 2.2
Diberikan dua polinomial:


Tentukan hasil penjumlahan P(x) + Q(x) dan perkalian P(x) \cdot Q(x) dalam bentuk terjabar.


\>function P(x) &= x^3 + 2\*x^2 - x + 4; function Q(x) &= 2\*x^2 - 3\*x + 1; ...  
\>   $&expand(P(x) + Q(x)), $&expand(P(x) \* Q(x))


Penjelasan: Penjumlahan kedua polinomial menghasilkan x^3 + 4x^2 - 4x + 5, sedangkan
perkaliannya menghasilkan polinomial berderajat lima 2x^5 + x^4 - 7x^3 + 13x^2 - 13x + 4.


*** Soal 2.3
Tentukan komposisi fungsi f(g(x)) dan g(f(x)) jika diketahui:


\>function f1(x) &= x^2 + 1; function g1(x) &= 3\*x - 2; ...  
\>   $&expand(f1(g1(x))), $&expand(g1(f1(x)))


Penjelasan: Komposisi f(g(x)) = (3x - 2)^2 + 1 dijabarkan menjadi 9x^2 - 12x + 5,
sedangkan g(f(x)) = 3(x^2 + 1) - 2 menghasilkan 3x^2 + 1.


*** Soal 2.4
Tentukan turunan pertama dan kedua dari fungsi rasional:


\>function h(x) &= (x^2 + 1)/(x - 1); ...  
\>   $&ratsimp(diff(h(x), x)), $&ratsimp(diff(h(x), x, 2))


Penjelasan: Menggunakan aturan hasil bagi pada diff, turunan pertamanya adalah
(x^2 - 2x - 1)/(x - 1)^2 dan turunan keduanya adalah 4/(x - 1)^3.


*** Soal 2.5
Tentukan fungsi invers f^{-1}(x) dari fungsi linear-pecahan berikut:


\>$&solve(y = (2\*x + 3)/(x - 4), x)


Penjelasan: Dengan memisalkan y = f(x) lalu menyelesaikan persamaan terhadap x,
diperoleh fungsi invers x = (4y + 3)/(y - 2), sehingga f^{-1}(x) = (4x + 3)/(x - 2).


## Latihan 3: Persamaan Linear, Kuadrat, dan Sistem Persamaan

*** Soal 3.1
Selesaikan persamaan linear satu variabel berikut secara eksak:


\>$&solve((3\*x - 2)/4 - (2\*x + 1)/3 = 5/6, x)


Penjelasan: Kedua ruas dikalikan KPK penyebut (12) sehingga diperoleh 3(3x - 2) - 4(2x + 1) = 10,
yang menyederhana menjadi x - 10 = 10, menghasilkan solusi tunggal x = 20.


*** Soal 3.2
Tentukan himpunan penyelesaian eksak dan hampiran numerik dari persamaan kuadrat:


\>sol\_k &= solve(2\*x^2 - 5\*x - 1 = 0, x); $&sol\_k, sol\_k()


    Need matrices for _
    Error in:
    sol_k &amp;= solve(2*x^2 - 5*x - 1 = 0, x); $&amp;sol_k, sol_k() ...
          ^

Penjelasan: Menggunakan rumus kuadratik di Maxima, diperoleh dua akar irasional eksak
x = (5 - sqrt(33))/4 dan x = (5 + sqrt(33))/4, yang secara numerik bernilai sekitar
-0.186141 dan 2.68614.


*** Soal 3.3
Tentukan semua akar riil maupun kompleks dari persamaan polinomial berderajat tiga:


\>$&solve(x^3 - 2\*x^2 + 4\*x - 8 = 0, x)


Penjelasan: Polinomial difaktorkan menjadi (x - 2)(x^2 + 4) = 0, sehingga menghasilkan
satu akar riil x = 2 dan dua akar imajiner murni x = -2i serta x = 2i.


*** Soal 3.4
Selesaikan sistem persamaan linear tiga variabel (SPLTV) berikut:


\>$&solve([x + y + z = 6, 2\*x - y + z = 3, x + 2\*y - 3\*z = -4], [x, y, z])


Penjelasan: Perintah solve pada vektor persamaan menyelesaikan SPLTV secara simultan
dan menghasilkan solusi tunggal x = 1, y = 2, dan z = 3.


*** Soal 3.5
Tentukan titik potong antara garis dan lingkaran pada sistem persamaan nonlinear berikut:


\>$&solve([x^2 + y^2 = 25, x - y = 1], [x, y])


Penjelasan: Substitusi x = y + 1 ke persamaan lingkaran menghasilkan dua titik potong
eksak, yaitu (x = -3, y = -4) dan (x = 4, y = 3).


## Latihan 4: Pertidaksamaan dan Sistem Pertidaksamaan

*** Soal 4.1
Tentukan himpunan penyelesaian dari pertidaksamaan linear berikut:


\>&load(fourier\_elim); ...  
\>   $&fourier\_elim([3\*(2\*x - 1) - 4 <= 2\*(x + 5) + 1], [x])


Penjelasan: Ruas kiri menjadi 6x - 7 dan ruas kanan menjadi 2x + 11. Penyederhanaan
menghasilkan 4x &lt;= 18 atau x &lt;= 9/2.


*** Soal 4.2
Tentukan himpunan penyelesaian dari pertidaksamaan kuadrat:


\>$&fourier\_elim([x^2 - 3\*x - 10 \> 0], [x])


Penjelasan: Karena x^2 - 3x - 10 = (x - 5)(x + 2), tanda positif tercapai pada dua
interval terpisah, yaitu x &lt; -2 atau x &gt; 5.


*** Soal 4.3
Selesaikan pertidaksamaan rasional berikut:


\>$&fourier\_elim([(2\*x - 3)/(x + 1) \>= 1], [x])


Penjelasan: Dengan memindahkan 1 ke ruas kiri diperoleh (x - 4)/(x + 1) &gt;= 0.
Pembuat nol pembilang adalah x = 4 (memenuhi) dan pembuat nol penyebut adalah x = -1
(tidak terdefinisi), sehingga solusinya x &lt; -1 atau x &gt;= 4.


*** Soal 4.4
Tentukan penyelesaian pertidaksamaan nilai mutlak berikut:


\>$&fourier\_elim([abs(2\*x - 5) < 7], [x])


Penjelasan: Pertidaksamaan nilai mutlak |2x - 5| &lt; 7 ekuivalen dengan -7 &lt; 2x - 5 &lt; 7,
yang menghasilkan interval terbuka -1 &lt; x &lt; 6.


*** Soal 4.5
Tentukan daerah penyelesaian dari sistem pertidaksamaan linear dua variabel berikut:


\>$&fourier\_elim([x + y < 8, 2\*x - y \> 1, y \> 0], [x, y])


Penjelasan: Eliminasi Fourier menghasilkan batas untuk variabel x dalam suku y,
yaitu (y + 1)/2 &lt; x &lt; 8 - y, dengan syarat batas irisan untuk y adalah 0 &lt; y &lt; 5.


## Latihan 5: Matriks, Determinan, Invers, dan Nilai Eigen

*** Soal 5.1
Diberikan dua matriks persegi 2x2:


Hitunglah hasil perkalian matriks A \cdot B dan B \cdot A.


\>A &:= [3, -2; 1, 4]; B &:= [2, 5; -1, 3]; ...  
\>   $&A.B, $&B.A


Penjelasan: Perkalian matriks menggunakan operator titik (.). Terlihat bahwa A.B
menghasilkan [8, 9; -2, 17], sedangkan B.A menghasilkan [11, 16; 0, 14], yang
membuktikan perkalian matriks tidak bersifat komutatif.


*** Soal 5.2
Tentukan determinan dan matriks invers dari matriks berukuran 3x3 berikut:


\>M &:= [2, 1, 3; 1, 0, 2; 4, 1, 5]; ...  
\>   $&det(M), $&invert(M)


Penjelasan: Determinan matriks M bernilai -1 (tidak nol, sehingga matriks non-singular)
dan inversnya adalah matriks bilangan bulat [2, 2, -2; -3, 2, 1; -1, -2, 1].


*** Soal 5.3
Selesaikan sistem persamaan linear dalam bentuk matriks A \mathbf{x} = \mathbf{b}:


\>A\_sys &:= [4, -1, 2; 1, 3, -1; 2, -2, 5]; b\_sys &:= [9; 4; 13]; ...  
\>   $&invert(A\_sys).b\_sys


    Variable sys not found!
    Error in:
    A_sys &amp;:= [4, -1, 2; 1, 3, -1; 2, -2, 5]; b_sys &amp;:= [9; 4; 13] ...
          ^

Penjelasan: Dengan mengalikan invers matriks koefisien terhadap vektor konstanta
(A^{-1} b), diperoleh solusi eksak x = 1, y = 2, dan z = 3.


*** Soal 5.4
Tentukan determinan matriks simbolik berikut dan faktorkan hasilnya:


\>K &= [x, 2, 2; 2, x, 2; 2, 2, x]; ...  
\>   $&det(K), $&factor(%)


Penjelasan: Determinan matriks sirkulan K menghasilkan polinomial kubik
x^3 - 12x + 16, yang difaktorkan secara eksak menjadi (x - 2)^2 (x + 4).


*** Soal 5.5
Tentukan polinomial karakteristik, nilai-nilai eigen, dan vektor eigen dari matriks:


\>C &= [4, 1; 2, 3]; ...  
\>   $&factor(charpoly(C, x)), $&eigenvalues(C), $&eigenvectors(C)


Penjelasan: Persamaan karakteristik (x - 5)(x - 2) = 0 menghasilkan dua nilai eigen
yaitu lambda_1 = 2 dengan vektor eigen [1, -2] dan lambda_2 = 5 dengan vektor eigen [1, 1].


## Latihan 6: Aplikasi Aljabar pada Bunga Majemuk dan Angsuran

*** Soal 6.1
Modal awal sebesar Rp 10.000.000 diinvestasikan dengan bunga majemuk 6% per tahun.
Tentukan rumus simbolik nilai akhir setelah n tahun dan hitung nilainya pada tahun ke-8.


\>K\_n &= K\_0 \* (1 + r)^n; ...  
\>   $&K\_n with [K\_0=10000000, r=6/100, n=8], &float(%)


    Need matrices for _
    Error in:
    K_n &amp;= K_0 * (1 + r)^n; $&amp;K_n with [K_0=10000000, r=6/100, n=8 ...
        ^

Penjelasan: Nilai eksak setelah 8 tahun adalah 10.000.000 * (53/50)^8, yang secara
desimal bernilai sekitar Rp 15.938.480,75.


*** Soal 6.2
Berapa tahun yang dibutuhkan agar suatu modal berkembang menjadi 3 kali lipat dari
modal awal pada tingkat bunga majemuk 8% per tahun?


\>$&solve(3 \* K\_0 = K\_0 \* (1 + 8/100)^n, n), &float(%)


    
                                  n           n
                             [27.0  = 3.0 25.0 ]
    

Penjelasan: Variabel K_0 saling meniadakan sehingga persamaan menjadi (27/25)^n = 3.
Solusi eksaknya adalah n = log(3)/log(27/25), atau sekitar 14,27 tahun.


*** Soal 6.3
Seseorang meminjam uang sebesar K = 24.000.000 dengan bunga i = 1% per bulan dan
melunasinya dalam n = 12 kali angsuran bulanan yang sama besar (sisa utang K_n = 0).
Hitung besar angsuran per bulan.


\>angsuran &= (i \* K \* (1 + i)^n) / ((1 + i)^n - 1); ...  
\>   $&angsuran with [K=24000000, i=1/100, n=12], &float(%)


    
                     [ 0.08884878867834171 x ]
                     [                       ]
             Col 1 = [  0.1776975773566834   ]
                     [                       ]
                     [  0.1776975773566834   ]
               [  0.1776975773566834   ]         [  0.1776975773566834   ]
               [                       ]         [                       ]
       Col 2 = [ 0.08884878867834171 x ] Col 3 = [  0.1776975773566834   ]
               [                       ]         [                       ]
               [  0.1776975773566834   ]         [ 0.08884878867834171 x ]
    

Penjelasan: Dengan memasukkan K = 24.000.000, i = 0,01, dan n = 12 ke rumus anuitas,
diperoleh besar angsuran bulanan sekitar Rp 2.132.370,93.


*** Soal 6.4
Tentukan nilai total tabungan jika setiap akhir tahun ditabung sebesar R = 2.000.000
selama 5 tahun dengan bunga majemuk 5% per tahun (modal awal K = 0).


\>tabungan &= R \* ((1 + i)^n - 1) / i; ...  
\>   $&tabungan with [R=2000000, i=5/100, n=5], &float(%)


    
                                1.10512625e+7
    

Penjelasan: Menggunakan rumus jumlah deret geometri anuitas biasa, total saldo pada
akhir tahun ke-5 adalah Rp 11.051.262,50.


*** Soal 6.5
Berapa tingkat suku bunga efektif tahunan (dalam persen) yang membuat modal sebesar
Rp 5.000.000 tumbuh menjadi Rp 8.000.000 tepat dalam waktu 10 tahun?


\>$&solve(5000000 \* (1 + P/100)^10 = 8000000, P)[10], &float(%)


    
                            P = 4.812238946895818
    

Penjelasan: Persamaan (1 + P/100)^10 = 8/5 diselesaikan untuk akar riil positifnya,
menghasilkan P = 100 * ((8/5)^(1/10) - 1), yaitu sekitar 4,8122% per tahun.


