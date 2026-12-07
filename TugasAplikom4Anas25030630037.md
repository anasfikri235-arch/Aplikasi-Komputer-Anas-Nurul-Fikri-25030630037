# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan grafik 2D dengan
software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).


 ** Grafik Dasar (Basic Plots)


Terdapat fungsi-fungsi grafik yang sangat mendasar. Ada koordinat layar, yang selalu
berkisar dari 0 hingga 1024 pada setiap sumbunya, tidak peduli apakah layarnya berbentuk
persegi atau tidak. Selain itu, ada koordinat plot, yang dapat diatur dengan setplot().
Pemetaan di antara kedua koordinat tersebut bergantung pada jendela plot saat ini.
Misalnya, fungsi bawaan shrinkwindow() menyisakan ruang untuk label sumbu dan judul plot.


Pada contoh berikut, kita hanya menggambar beberapa garis acak dengan berbagai warna.
Untuk rincian mengenai fungsi-fungsi ini, pelajari fungsi inti (core functions) EMT.


\>clg; // bersihkan layar

\>window(0,0,1024,1024); // gunakan seluruh area jendela

\>setplot(0,1,0,1); // atur koordinat plot

\>hold on; // mulai mode timpa (overwrite)

\>n=100; X=random(n,2); Y=random(n,2);  // ambil titik-titik acak

\>colors=rgb(random(n),random(n),random(n)); // ambil warna-warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // gambar plot

\>hold off; // akhiri mode timpa

\>insimg; // sisipkan ke notebook


![images/TugasAplikom4Anas25030630037-001.png](images/TugasAplikom4Anas25030630037-001.png)

\>reset;


Grafik perlu ditahan (hold), karena perintah plot() akan membersihkan jendela plot.


Untuk menghapus semua yang telah kita buat, gunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan (inset) di dalam plot
lainnya. Hal ini dilakukan dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan
bahwa jendela ini tidak menyediakan ruang untuk label sumbu di luar area plot. Kita harus
menambahkan sedikit margin sesuai kebutuhan. Perhatikan juga bahwa kita menyimpan dan
memulihkan jendela penuh, serta menahan (hold) plot saat ini selama kita menggambar
plot sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasAplikom4Anas25030630037-002.png](images/TugasAplikom4Anas25030630037-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar (multiple figures) dapat dibuat dengan cara yang sama.
Tersedia fungsi utilitas figure() untuk keperluan ini.


## Rasio Aspek Plot (Plot Aspect)

Plot bawaan menggunakan jendela plot berbentuk persegi. Anda dapat mengubahnya dengan
fungsi aspect(). Jangan lupa untuk mengatur ulang (reset) aspeknya setelah selesai. Anda
juga dapat mengubah pengaturan bawaan ini melalui menu "Set Aspect" ke rasio aspek
tertentu atau ke ukuran jendela grafik saat ini.


Namun, Anda juga dapat mengubahnya hanya untuk satu plot saja. Untuk itu, ukuran area
plot saat ini diubah, dan jendela diatur sedemikian rupa sehingga label memiliki ruang
yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasAplikom4Anas25030630037-003.png](images/TugasAplikom4Anas25030630037-003.png)

\>aspect();

\>reset;


Fungsi reset() mengembalikan pengaturan bawaan plot termasuk rasio aspeknya.


 * Grafik 2D di Euler


Euler Math Toolbox (EMT) memiliki fitur grafik 2D, baik untuk data maupun fungsi. EMT
menggunakan fungsi plot2d. Fungsi ini dapat memplot fungsi dan data.


Pembuatan grafik juga dapat dilakukan di Maxima menggunakan Gnuplot atau di Python
menggunakan Matplotlib.


Euler dapat menggambar grafik 2D berupa:


* 
ekspresi,
*  - fungsi, variabel, atau kurva berparameter,
*  - vektor nilai x dan y,
*  - sebaran titik-titik pada bidang,
*  - kurva implisit dengan garis ketinggian (level) atau daerah level,
*  - fungsi kompleks.


Gaya plot mencakup berbagai gaya garis dan titik, diagram batang (bar plots), serta
grafik berarsir (shaded plots).


 * Plot Ekspresi atau Variabel


Sebuah ekspresi tunggal dalam "x" (misalnya "4*x^2") atau nama sebuah fungsi (misalnya
"f") akan menghasilkan grafik fungsi tersebut.


Berikut adalah contoh paling dasar yang menggunakan rentang bawaan dan mengatur
rentang sumbu-y secara otomatis agar sesuai dengan grafik fungsinya.


Catatan: Jika Anda mengakhiri baris perintah dengan tanda titik dua ":", hasil plot akan
langsung disisipkan ke jendela teks. Jika tidak, tekan tombol TAB untuk melihat grafik
apabila jendela plot tertutup.


\>plot2d("x^2"):


![images/TugasAplikom4Anas25030630037-004.png](images/TugasAplikom4Anas25030630037-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasAplikom4Anas25030630037-005.png](images/TugasAplikom4Anas25030630037-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 30 baris


![images/TugasAplikom4Anas25030630037-006.png](images/TugasAplikom4Anas25030630037-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


Rentang plot diatur menggunakan parameter-parameter berikut:


* 
a,b: rentang sumbu-x (bawaan -2,2)
*  - c,d: rentang sumbu-y (bawaan: menyesuaikan skala nilai fungsi)
*  - r: alternatif berupa jari-jari di sekitar pusat plot
*  - cx,cy: koordinat titik pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/TugasAplikom4Anas25030630037-007.png](images/TugasAplikom4Anas25030630037-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasAplikom4Anas25030630037-008.png](images/TugasAplikom4Anas25030630037-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasAplikom4Anas25030630037-009.png](images/TugasAplikom4Anas25030630037-009.png)

Alternatif selain tanda titik dua adalah perintah insimg(lines), yang menyisipkan plot
dengan tinggi sebanyak jumlah baris teks yang ditentukan.


Pada menu pengaturan (options), plot dapat diatur agar tampil:


* 
di jendela terpisah yang ukurannya dapat diubah,
*  - di dalam jendela notebook.


Gaya tampilan lainnya dapat diperoleh dengan perintah plot tertentu.


Bagaimanapun juga, tekan tombol Tab untuk melihat plot jika jendelanya tersembunyi.


Untuk membagi jendela menjadi beberapa subplot, gunakan perintah figure(). Pada contoh
berikut, kita memplot x^1 hingga x^4 ke dalam 4 bagian jendela. Perintah figure(0)
mengembalikan ke jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasAplikom4Anas25030630037-010.png](images/TugasAplikom4Anas25030630037-010.png)

Pada plot2d(), tersedia berbagai gaya alternatif melalui parameter grid=x. Sebagai
gambaran umum, kita tampilkan bermacam-macam gaya kisi (grid) dalam satu gambar
(lihat penjelasan perintah figure() di bawah). Gaya grid=0 tidak disertakan karena tidak
menampilkan kisi maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasAplikom4Anas25030630037-011.png](images/TugasAplikom4Anas25030630037-011.png)

Jika argumen pada plot2d() berupa ekspresi yang diikuti oleh empat bilangan, maka
keempat bilangan tersebut merupakan rentang sumbu-x dan sumbu-y untuk plot tersebut.


Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter bernama seperti a=...
dan seterusnya.


Pada contoh berikut, kita mengubah gaya kisi, menambahkan label sumbu, dan
menggunakan label vertikal untuk sumbu-y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasAplikom4Anas25030630037-012.png](images/TugasAplikom4Anas25030630037-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasAplikom4Anas25030630037-013.png](images/TugasAplikom4Anas25030630037-013.png)

Gambar yang dihasilkan dari penyisipan plot ke jendela teks disimpan di direktori yang
sama dengan file notebook, secara bawaan di dalam subdirektori bernama "images".
Gambar-gambar tersebut juga digunakan saat melakukan ekspor ke HTML.


Anda cukup menandai gambar mana pun lalu menyalinnya ke clipboard dengan Ctrl-C.
Tentu saja, Anda juga dapat mengekspor grafik yang sedang aktif menggunakan fungsi
pada menu File.


Fungsi atau ekspresi di dalam plot2d dievaluasi secara adaptif. Untuk kecepatan lebih
tinggi, matikan plot adaptif dengan &lt;adaptive dan tentukan jumlah subinterval dengan
n=... Hal ini hanya diperlukan pada kasus-kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasAplikom4Anas25030630037-014.png](images/TugasAplikom4Anas25030630037-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasAplikom4Anas25030630037-015.png](images/TugasAplikom4Anas25030630037-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d menangkap galat ini, dan
mulai menggambar begitu fungsinya terdefinisi. Hal ini berlaku untuk semua fungsi yang
mengembalikan nilai NAN di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/TugasAplikom4Anas25030630037-016.png](images/TugasAplikom4Anas25030630037-016.png)

Parameter square=true (atau &gt;square) memilih rentang sumbu-y secara otomatis sehingga
menghasilkan jendela plot berbentuk persegi. Perhatikan bahwa secara bawaan, Euler
menggunakan ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/TugasAplikom4Anas25030630037-017.png](images/TugasAplikom4Anas25030630037-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasAplikom4Anas25030630037-018.png](images/TugasAplikom4Anas25030630037-018.png)

Jika Anda memerlukan ruang lebih lebar untuk label sumbu-y, panggil shrinkwindow()
dengan parameter smaller, atau tetapkan nilai positif untuk "smaller" di dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasAplikom4Anas25030630037-019.png](images/TugasAplikom4Anas25030630037-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai ekspresi string
sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasAplikom4Anas25030630037-020.png](images/TugasAplikom4Anas25030630037-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // mendefinisikan ekspresi

\>plot2d(expr,-2,2): // plot dari -2 hingga 2


![images/TugasAplikom4Anas25030630037-021.png](images/TugasAplikom4Anas25030630037-021.png)

\>plot2d(expr,r=1,thickness=2): // plot dalam persegi di sekitar (0,0)


![images/TugasAplikom4Anas25030630037-022.png](images/TugasAplikom4Anas25030630037-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // menambahkan plot lain


![images/TugasAplikom4Anas25030630037-023.png](images/TugasAplikom4Anas25030630037-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot dalam persegi panjang


![images/TugasAplikom4Anas25030630037-024.png](images/TugasAplikom4Anas25030630037-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // menjaga plot tetap persegi


![images/TugasAplikom4Anas25030630037-025.png](images/TugasAplikom4Anas25030630037-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasAplikom4Anas25030630037-026.png](images/TugasAplikom4Anas25030630037-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasAplikom4Anas25030630037-027.png](images/TugasAplikom4Anas25030630037-027.png)

# Fungsi Satu Parameter

Fungsi utama untuk membuat grafik bidang datar adalah plot2d(). Fungsi ini
diimplementasikan dalam bahasa Euler pada file "plot.e", yang dimuat saat program
dijalankan.


Berikut adalah beberapa contoh menggunakan sebuah fungsi. Seperti biasa di EMT, pada
fungsi yang bekerja untuk fungsi atau ekspresi lain, Anda dapat meneruskan parameter
tambahan (selain x) yang bukan merupakan variabel global ke fungsi tersebut dengan
parameter titik koma atau dengan koleksi panggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // mendefinisikan fungsi

\>a=0.3; plot2d("f",0,1;a): // plot dengan a=0.3


![images/TugasAplikom4Anas25030630037-028.png](images/TugasAplikom4Anas25030630037-028.png)

\>plot2d("f",0,1;0.4): // plot dengan a=0.4


![images/TugasAplikom4Anas25030630037-029.png](images/TugasAplikom4Anas25030630037-029.png)

\>plot2d({{"f",0.2}},0,1): // plot dengan a=0.2


![images/TugasAplikom4Anas25030630037-030.png](images/TugasAplikom4Anas25030630037-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot dengan b=0.1


![images/TugasAplikom4Anas25030630037-031.png](images/TugasAplikom4Anas25030630037-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasAplikom4Anas25030630037-032.png](images/TugasAplikom4Anas25030630037-032.png)

Berikut adalah ringkasan bentuk fungsi yang diterima:


* 
ekspresi atau ekspresi simbolik dalam variabel x,
*  - fungsi atau fungsi simbolik berdasarkan namanya seperti "f",
*  - fungsi simbolik cukup dengan menuliskan namanya saja f.


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, cukup menuliskan
namanya saja.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasAplikom4Anas25030630037-033.png](images/TugasAplikom4Anas25030630037-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya saja sudah cukup
untuk menggambar grafiknya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasAplikom4Anas25030630037-034.png](images/TugasAplikom4Anas25030630037-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasAplikom4Anas25030630037-035.png](images/TugasAplikom4Anas25030630037-035.png)

Untuk gaya garis (line style) tersedia berbagai pilihan:


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".
*  - color: Lihat pilihan warna di bawah ini.
*  - thickness: Nilai bawaannya adalah 1.


Warna dapat dipilih dari salah satu warna bawaan, atau sebagai warna RGB:


* 
0..15: indeks warna bawaan.
*  - konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow.
*  - rgb(red,green,blue): parameternya berupa bilangan riil dalam [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasAplikom4Anas25030630037-036.png](images/TugasAplikom4Anas25030630037-036.png)

Berikut adalah tampilan warna-warna yang telah didefinisikan di EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasAplikom4Anas25030630037-037.png](images/TugasAplikom4Anas25030630037-037.png)

Namun, Anda dapat menggunakan warna apa pun.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasAplikom4Anas25030630037-038.png](images/TugasAplikom4Anas25030630037-038.png)

# Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama

Menggambar lebih dari satu fungsi (multifungsi) ke dalam satu jendela dapat dilakukan
dengan berbagai cara. Salah satu metodenya adalah menggunakan &gt;add pada setiap
pemanggilan plot2d berikutnya setelah pemanggilan pertama. Kita sudah menggunakan
fitur ini pada contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasAplikom4Anas25030630037-039.png](images/TugasAplikom4Anas25030630037-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasAplikom4Anas25030630037-040.png](images/TugasAplikom4Anas25030630037-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasAplikom4Anas25030630037-041.png](images/TugasAplikom4Anas25030630037-041.png)

Kita menambahkan titik potong beserta labelnya (pada posisi "cl" untuk center left /
tengah kiri), lalu menyisipkan hasilnya ke dalam notebook. Kita juga menambahkan judul
pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Demo Titik Potong");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasAplikom4Anas25030630037-042.png](images/TugasAplikom4Anas25030630037-042.png)

Pada demo berikut, kita memplot fungsi sinc(x)=sin(x)/x beserta deret Taylor ke-8 dan
ke-16-nya. Kita menghitung ekspansi ini menggunakan Maxima melalui ekspresi simbolik.


 Plot ini dibuat dalam perintah multibaris berikut dengan tiga kali pemanggilan plot2d().
Pemanggilan kedua dan ketiga menggunakan flag &gt;add agar plot menggunakan rentang
yang sama dengan plot pertama.


Kita juga menambahkan kotak label (label box) untuk menjelaskan masing-masing fungsi.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasAplikom4Anas25030630037-044.png](images/TugasAplikom4Anas25030630037-044.png)

Pada contoh berikut, kita membangkitkan Polinomial Bernstein:


\>plot2d("(1-x)^10",0,1); // plot fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasAplikom4Anas25030630037-045.png](images/TugasAplikom4Anas25030630037-045.png)

Metode kedua adalah menggunakan pasangan matriks nilai-x dan matriks nilai-y dengan
ukuran yang sama.


Kita membangkitkan matriks nilai dengan satu Polinomial Bernstein pada setiap barisnya.
Untuk itu, kita cukup menggunakan vektor kolom untuk i. Silakan lihat pengantar bahasa
matriks untuk mempelajari rincian lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n adalah vektor baris, k adalah vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // sehingga y adalah sebuah matriks

\>plot2d(x,y):


![images/TugasAplikom4Anas25030630037-046.png](images/TugasAplikom4Anas25030630037-046.png)

Perhatikan bahwa parameter color dapat berupa vektor. Dengan begitu, setiap warna
akan digunakan untuk setiap baris pada matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasAplikom4Anas25030630037-047.png](images/TugasAplikom4Anas25030630037-047.png)

Metode lainnya adalah menggunakan vektor ekspresi (string). Anda kemudian dapat
menggunakan array warna, array gaya garis, dan array ketebalan garis dengan panjang
yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasAplikom4Anas25030630037-048.png](images/TugasAplikom4Anas25030630037-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vektor ekspresi


![images/TugasAplikom4Anas25030630037-049.png](images/TugasAplikom4Anas25030630037-049.png)

Kita dapat memperoleh vektor seperti itu dari Maxima menggunakan makelist() dan
mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // membuat daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // mendapatkan vektor string dari vektor simbolik


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot fungsi-fungsi tersebut


![images/TugasAplikom4Anas25030630037-050.png](images/TugasAplikom4Anas25030630037-050.png)

Alternatif lainnya adalah menggunakan bahasa matriks Euler.


Jika suatu ekspresi menghasilkan matriks fungsi dengan satu fungsi pada setiap barisnya,
maka semua fungsi tersebut akan digambar dalam satu plot.


Untuk keperluan ini, gunakan vektor parameter dalam bentuk vektor kolom. Jika array
warna ditambahkan, warna tersebut akan digunakan untuk setiap baris pada plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasAplikom4Anas25030630037-051.png](images/TugasAplikom4Anas25030630037-051.png)

Ekspresi dan fungsi satu baris dapat mengakses variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu menggunakan fungsi
dengan parameter tambahan, lalu meneruskan parameter ini sebagai parameter titik koma.


Pastikan untuk meletakkan semua parameter bernama di bagian akhir perintah plot2d.
Pada contoh berikut kita meneruskan a=5 ke fungsi f, yang kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasAplikom4Anas25030630037-052.png](images/TugasAplikom4Anas25030630037-052.png)

Sebagai alternatif, gunakan koleksi (collection) yang berisi nama fungsi beserta semua
parameter tambahannya. Daftar khusus ini disebut koleksi panggilan (call collections),
dan merupakan cara yang disarankan untuk meneruskan argumen ke fungsi yang dijadikan
argumen bagi fungsi lain.


Pada contoh berikut, kita menggunakan perulangan (loop) untuk menggambar beberapa
fungsi (lihat tutorial pemrograman untuk penjelasan mengenai loop).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasAplikom4Anas25030630037-053.png](images/TugasAplikom4Anas25030630037-053.png)

Kita dapat memperoleh hasil yang sama dengan cara berikut menggunakan bahasa matriks
EMT. Setiap baris matriks f(x,a) merupakan satu fungsi. Selain itu, kita dapat mengatur
warna untuk setiap baris matriks. Klik ganda pada fungsi getspectral() untuk melihat
penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasAplikom4Anas25030630037-054.png](images/TugasAplikom4Anas25030630037-054.png)

## Label Teks (Text Labels)

Dekorasi sederhana dapat berupa:


* 
judul dengan title="..."
*  - label sumbu-x dan sumbu-y dengan xl="...", yl="..."
*  - label teks lainnya dengan label("...",x,y)


Perintah label akan mencetak teks ke dalam plot saat ini pada koordinat plot (x,y).
Perintah ini dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasAplikom4Anas25030630037-055.png](images/TugasAplikom4Anas25030630037-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasAplikom4Anas25030630037-056.png](images/TugasAplikom4Anas25030630037-056.png)

Tersedia juga fungsi labelbox(), yang dapat menampilkan daftar fungsi beserta keterangannya.
Fungsi ini menerima vektor string dan vektor warna, masing-masing satu item untuk setiap
fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["fungsi","turunan"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasAplikom4Anas25030630037-057.png](images/TugasAplikom4Anas25030630037-057.png)

Secara bawaan, kotak label ditempatkan di pojok kanan atas, tetapi &gt;left akan
menempatkannya di pojok kiri atas. Anda dapat memindahkannya ke posisi mana pun yang
diinginkan. Posisi jangkarnya adalah sudut kanan atas kotak, dan angkanya merupakan
pecahan dari ukuran jendela grafik. Lebar kotak diatur secara otomatis.


Untuk plot titik, kotak label juga dapat digunakan. Tambahkan parameter &gt;points, atau
vektor flag, masing-masing satu untuk setiap label.


Pada contoh berikut, hanya terdapat satu fungsi sehingga kita dapat menggunakan string
biasa alih-alih vektor string. Kita mengatur warna teks menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomial",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasAplikom4Anas25030630037-058.png](images/TugasAplikom4Anas25030630037-058.png)

Gaya plot seperti ini juga tersedia di statplot(). Seperti pada plot2d(), warna dapat
diatur untuk setiap baris plot. Tersedia lebih banyak plot khusus untuk keperluan
statistika (lihat tutorial tentang statistika).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasAplikom4Anas25030630037-059.png](images/TugasAplikom4Anas25030630037-059.png)

Fitur serupa adalah fungsi textbox().


Secara bawaan, lebarnya menyesuaikan lebar maksimum baris teks, namun dapat juga
diatur sendiri oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Contoh osilasi teredam}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasAplikom4Anas25030630037-060.png](images/TugasAplikom4Anas25030630037-060.png)

Label teks, judul, kotak label, dan teks lainnya dapat memuat string Unicode (lihat
sintaks EMT untuk informasi lebih lanjut mengenai string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasAplikom4Anas25030630037-061.png](images/TugasAplikom4Anas25030630037-061.png)

Label pada sumbu-x dan sumbu-y dapat dibuat vertikal, demikian pula sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasAplikom4Anas25030630037-062.png](images/TugasAplikom4Anas25030630037-062.png)

## LaTeX

Anda juga dapat menampilkan rumus LaTeX jika sistem LaTeX telah terpasang di komputer
Anda. Saya menyarankan MiKTeX. Path menuju file biner "latex" dan "dvipng" harus ada
di dalam system path, atau Anda harus mengatur LaTeX melalui menu options.


Perhatikan bahwa pemrosesan (parsing) LaTeX berjalan lambat. Jika Anda ingin
menggunakan LaTeX dalam plot animasi, sebaiknya panggil fungsi latex() satu kali
sebelum perulangan dan gunakan hasilnya (berupa gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu-x dan sumbu-y, sebuah
label titik, kotak label, dan judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Fungsi $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasAplikom4Anas25030630037-063.png](images/TugasAplikom4Anas25030630037-063.png)

Sering kali kita menginginkan jarak skala yang tidak seragam dan label teks khusus pada
sumbu-x. Kita dapat menggunakan xaxis() dan yaxis() seperti yang akan ditunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan grid=4, lalu
menambahkan garis kisi menggunakan ygrid() dan xgrid(). Pada contoh berikut, kita
menggunakan tiga string LaTeX untuk label pada sumbu-x menggunakan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasAplikom4Anas25030630037-064.png](images/TugasAplikom4Anas25030630037-064.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu agar fungsi dapat digunakan untuk vektor. Untuk pembuatan


 plot ini, hal tersebut sebenarnya tidak wajib. Namun untuk menunjukkan bahwa


 vektorisasi sangat bermanfaat, kita menambahkan beberapa titik penting pada plot di


 x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita menggunakannya untuk


 dua label dan sebuah kotak teks. Tentu saja, Anda hanya dapat menggunakan LaTeX jika


 LaTeX telah terpasang dengan benar di komputer Anda.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/TugasAplikom4Anas25030630037-065.png](images/TugasAplikom4Anas25030630037-065.png)

## Interaksi Pengguna (User Interaction)

Saat memplot fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna untuk
memperbesar/memperkecil (zoom) dan menggeser plot menggunakan tombol panah atau
tetikus (mouse). Pengguna dapat:


* 
memperbesar/memperkecil dengan tombol + atau -
*  - menggeser plot dengan tombol panah (kursor)
*  - memilih jendela plot menggunakan tetikus
*  - mengatur ulang tampilan dengan tombol spasi (space)
*  - keluar dengan tombol Enter (return)


Tombol spasi akan mengembalikan plot ke jendela plot semula.


Saat memplot data, flag &gt;user hanya akan menunggu penekanan tombol apa saja.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Tekan tombol apa saja!"):


![images/TugasAplikom4Anas25030630037-066.png](images/TugasAplikom4Anas25030630037-066.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- atau tombol panah (Enter untuk keluar)"):


![images/TugasAplikom4Anas25030630037-067.png](images/TugasAplikom4Anas25030630037-067.png)

Contoh berikut menunjukkan cara interaksi pengguna tingkat lanjut (lihat tutorial
tentang pemrograman untuk rinciannya).


Fungsi bawaan mousedrag() menunggu kejadian dari tetikus atau papan ketik. Fungsi ini
melaporkan saat tombol tetikus ditekan, digeser, atau dilepas, serta penekanan tombol
keyboard. Fungsi dragpoints() memanfaatkan hal ini, sehingga memungkinkan pengguna
menyeret (drag) titik mana pun di dalam plot.


Kita memerlukan fungsi plot terlebih dahulu. Sebagai contoh, kita menginterpolasi 5 titik
dengan sebuah polinomial. Fungsi tersebut harus digambar ke dalam area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Seret satu titik, atau tekan spasi atau Enter!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang diteruskan ke evaluasi
fungsi interp(). Tanpa cara ini, kita harus menulis fungsi plotinterp() terlebih dahulu
untuk mengakses nilai-nilai tersebut secara global.


Sekarang kita bangkitkan beberapa nilai acak, lalu biarkan pengguna menyeret titik-titiknya.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasAplikom4Anas25030630037-068.png](images/TugasAplikom4Anas25030630037-068.png)

Tersedia juga fungsi yang memplot fungsi lain yang bergantung pada vektor parameter,
dan memungkinkan pengguna menyesuaikan parameter-parameter tersebut.


Pertama kita memerlukan fungsi plotnya.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita memerlukan nama untuk masing-masing parameter, nilai awal, dan matriks
rentang berukuran nx2, serta baris judul (heading) opsional.


 Tersedia penggeser (slider) interaktif yang nilainya dapat diatur oleh pengguna. Fungsi
dragvalues() menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Geser nilai-nilai ini:",hcolor=black):


![images/TugasAplikom4Anas25030630037-069.png](images/TugasAplikom4Anas25030630037-069.png)

Nilai yang digeser juga dapat dibatasi hanya berupa bilangan bulat. Sebagai contoh, kita
menulis fungsi plot yang menggambar polinomial Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Polinomial Taylor derajat "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita membiarkan derajat n bervariasi dari 0 hingga 20 dalam 20 langkah. Hasil
dari dragvalues() digunakan untuk memplot kurva dengan nilai n tersebut, lalu menyisipkan
plotnya ke dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Geser nilainya:"); ...  
\>   plotf(nd):


![images/TugasAplikom4Anas25030630037-070.png](images/TugasAplikom4Anas25030630037-070.png)

Berikut adalah demonstrasi sederhana dari fungsi ini. Pengguna dapat menggambar di
atas jendela plot dengan meninggalkan jejak titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Seret dengan tetikus, atau tekan tombol apa saja!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Grafik 2D (Styles of 2D Plots)

Secara bawaan, EMT menghitung tanda skala sumbu (ticks) secara otomatis dan
menambahkan label pada setiap tanda skala. Hal ini dapat diubah dengan parameter grid.
Gaya bawaan sumbu dan label dapat dimodifikasi. Selain itu, label dan judul dapat
ditambahkan secara manual. Untuk mengembalikan ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // tanpa kisi, bingkai, maupun sumbu

\> figure(2); plot2d("x^3-x",grid=1); ... // sumbu x dan y saja

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda skala bawaan

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda skala, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // bawaan, tetapi tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // sumbu saja

\> figure(8); plot2d("x^3-x",grid=7); ... // sumbu saja, tanda skala pada sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // sumbu saja, tanda skala lebih rapat pada sumbu

\> figure(10); plot2d("x^3-x",grid=9); ... // bawaan, tanda skala kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda skala, sumbu saja

\> figure(0):


![images/TugasAplikom4Anas25030630037-071.png](images/TugasAplikom4Anas25030630037-071.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur bingkai menjadi
berwarna biru.


Jika Anda ingin membuat tanda skala sendiri, Anda dapat menggunakan style=0, lalu
menambahkan semuanya secara manual.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // gambar plot

\>frame; xgrid([-1,0,1]); ygrid(0): // tambahkan bingkai dan garis kisi


![images/TugasAplikom4Anas25030630037-072.png](images/TugasAplikom4Anas25030630037-072.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // atur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // "x" untuk sumbu-x

\>ylabel(latex("y"),\>vertical); // "y" vertikal untuk sumbu-y

\>label(latex("(0,1)"),0,1,color=blue): // beri label pada sebuah titik


![images/TugasAplikom4Anas25030630037-073.png](images/TugasAplikom4Anas25030630037-073.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasAplikom4Anas25030630037-074.png](images/TugasAplikom4Anas25030630037-074.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc" berarti lower
center (tengah bawah). Parameter ini mengatur posisi label relatif terhadap koordinat
plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // hitung titik minimum

\>label("Min. Rel.",x0,f(x0),pos="lc"): // tambahkan label di titik tersebut


![images/TugasAplikom4Anas25030630037-075.png](images/TugasAplikom4Anas25030630037-075.png)

Tersedia juga kotak teks (label box).


\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label


![images/TugasAplikom4Anas25030630037-076.png](images/TugasAplikom4Anas25030630037-076.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasAplikom4Anas25030630037-077.png](images/TugasAplikom4Anas25030630037-077.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasAplikom4Anas25030630037-078.png](images/TugasAplikom4Anas25030630037-078.png)

Untuk kendali yang lebih leluasa, sumbu-x dan sumbu-y dapat dibuat secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi memerlukan ruang
untuk label di luar jendela plot. Gunakan shrinkwindow() atau reset() untuk
mengembalikannya ke pengaturan bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasAplikom4Anas25030630037-079.png](images/TugasAplikom4Anas25030630037-079.png)

Berikut adalah contoh lain yang menggunakan string Unicode dan sumbu di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasAplikom4Anas25030630037-080.png](images/TugasAplikom4Anas25030630037-080.png)

# Menggambar Grafik Data 2D (Plotting 2D Data)

Jika x dan y adalah vektor data, data tersebut akan digunakan sebagai koordinat-x dan
koordinat-y dari sebuah kurva. Dalam hal ini, a, b, c, dan d, atau jari-jari r dapat
ditentukan, atau jendela plot akan menyesuaikan secara otomatis dengan data. Sebagai
alternatif, &gt;square dapat diatur untuk mempertahankan rasio aspek persegi.


Memplot suatu ekspresi sebenarnya hanyalah bentuk singkat dari plot data. Untuk plot data,
Anda memerlukan satu atau lebih baris nilai-x, serta satu atau lebih baris nilai-y. Dari
rentang dan nilai-x yang diberikan, fungsi plot2d akan menghitung data yang akan diplot,
secara bawaan menggunakan evaluasi adaptif terhadap fungsinya. Untuk plot titik gunakan
"&gt;points", sedangkan untuk gabungan garis dan titik gunakan "&gt;addpoints".


Namun, Anda juga dapat memasukkan data secara langsung:


* 
Gunakan vektor baris untuk x dan y bagi satu fungsi.
*  - Matriks untuk x dan y akan diplot baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasAplikom4Anas25030630037-081.png](images/TugasAplikom4Anas25030630037-081.png)

Data juga dapat diplot sebagai titik-titik. Gunakan points=true untuk keperluan ini.
Cara kerjanya mirip seperti poligon, tetapi hanya menggambar titik-titik sudutnya saja.


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#",
* "..#", "#", "|".


Untuk memplot himpunan titik gunakan &gt;points. Jika parameter color berupa vektor warna,
setiap titik akan memperoleh warna yang berbeda. Untuk matriks koordinat dan vektor


 kolom warna, warna tersebut berlaku untuk setiap baris matriks.


 Parameter &gt;addpoints menambahkan titik-titik ke segmen garis pada plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambahkan titik


![images/TugasAplikom4Anas25030630037-082.png](images/TugasAplikom4Anas25030630037-082.png)

\>p=polyfit(xdata,ydata,1); // hitung garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambahkan plot garis regresi


![images/TugasAplikom4Anas25030630037-083.png](images/TugasAplikom4Anas25030630037-083.png)

# Menggambar Daerah yang Dibatasi Kurva

Plot data pada dasarnya adalah poligon. Kita juga dapat memplot kurva atau kurva berisi
(diarsir/diwarnai).


* 
filled=true mengisi area di dalam plot.
*  - style="...": Pilih dari "#", "/", "\", "\/".
*  - fillcolor: Lihat pilihan warna yang tersedia di atas.


Warna isian ditentukan oleh argumen "fillcolor", dan parameter opsional &lt;outline
mencegah penggambaran garis batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter untuk kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // gambar kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // isi area kurva

\>figure(0):


![images/TugasAplikom4Anas25030630037-084.png](images/TugasAplikom4Anas25030630037-084.png)

Pada contoh berikut kita memplot sebuah elips berisi dan dua segi enam (heksagon) berisi
menggunakan kurva tertutup dengan 6 titik dan gaya arsiran yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasAplikom4Anas25030630037-085.png](images/TugasAplikom4Anas25030630037-085.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasAplikom4Anas25030630037-086.png](images/TugasAplikom4Anas25030630037-086.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasAplikom4Anas25030630037-087.png](images/TugasAplikom4Anas25030630037-087.png)

Contoh lainnya adalah segi tujuh (septagon), yang kita buat menggunakan 7 titik pada
lingkaran satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasAplikom4Anas25030630037-088.png](images/TugasAplikom4Anas25030630037-088.png)

Berikut adalah himpunan nilai maksimum dari empat pertidaksamaan linear yang kurang
dari atau sama dengan 3, yaitu A[k].v&lt;=3 untuk semua baris matriks A. Agar sudut-sudutnya
terlihat rapi, kita gunakan nilai n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasAplikom4Anas25030630037-089.png](images/TugasAplikom4Anas25030630037-089.png)

Keunggulan utama bahasa matriks adalah kemudahannya dalam membangkitkan tabel
nilai fungsi.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


 Sekarang kita memiliki vektor nilai x dan y. Fungsi plot2d() dapat memplot nilai-nilai  
 ini sebagai kurva yang menghubungkan titik-titik tersebut. Plot ini juga dapat diberi  
 warna isian. Pada kasus ini hasilnya tampak menarik berkat aturan lilitan (winding rule)  
 yang digunakan untuk mengisi warna.  

\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasAplikom4Anas25030630037-090.png](images/TugasAplikom4Anas25030630037-090.png)

Sebuah vektor interval dapat diplot terhadap nilai x sebagai daerah berisi di antara


 batas bawah dan batas atas interval tersebut.


Fitur ini bermanfaat untuk memplot galat (error) perhitungan, tetapi juga dapat


 digunakan untuk memplot galat statistika.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasAplikom4Anas25030630037-091.png](images/TugasAplikom4Anas25030630037-091.png)

Jika x adalah vektor terurut dan y adalah vektor interval, maka plot2d akan memplot
rentang terisi dari interval-interval tersebut pada bidang. Gaya isiannya sama dengan
gaya pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasAplikom4Anas25030630037-092.png](images/TugasAplikom4Anas25030630037-092.png)

Kita juga dapat mengisi daerah nilai untuk fungsi tertentu. Untuk keperluan ini, level


 harus berupa matriks berukuran 2xn. Baris pertama berisi batas bawah dan baris kedua


 berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // mendefinisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Anas25030630037-093.png](images/TugasAplikom4Anas25030630037-093.png)

 Kita juga dapat mengisi rentang nilai seperti:  

\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasAplikom4Anas25030630037-094.png](images/TugasAplikom4Anas25030630037-094.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasAplikom4Anas25030630037-095.png](images/TugasAplikom4Anas25030630037-095.png)

# Grafik Fungsi Parametrik

Nilai-x tidak harus terurut. Pasangan (x,y) cukup mendeskripsikan sebuah kurva. Jika x
terurut, kurva tersebut merupakan grafik suatu fungsi.


Pada contoh berikut, kita memplot kurva spiral:


Kita perlu menggunakan titik dalam jumlah yang sangat banyak agar tampilannya mulus,
atau menggunakan fungsi adaptive() untuk mengevaluasi ekspresinya (lihat fungsi
adaptive() untuk rincian lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasAplikom4Anas25030630037-096.png](images/TugasAplikom4Anas25030630037-096.png)

Sebagai alternatif, dua buah ekspresi dapat digunakan untuk menggambar kurva. Perintah
berikut menggambar kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasAplikom4Anas25030630037-097.png](images/TugasAplikom4Anas25030630037-097.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasAplikom4Anas25030630037-098.png](images/TugasAplikom4Anas25030630037-098.png)

Pada contoh berikutnya, kita memplot kurva:


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom4Anas25030630037-099.png](images/TugasAplikom4Anas25030630037-099.png)

# Menggambar Grafik Bilangan Kompleks

Array bilangan kompleks juga dapat diplot, di mana titik-titik kisinya akan saling
dihubungkan. Jika jumlah garis kisi ditentukan (atau berupa vektor garis kisi berukuran
1x2) pada argumen cgrid, hanya garis-garis kisi tersebut yang akan ditampilkan.


Matriks bilangan kompleks akan otomatis diplot sebagai kisi (grid) pada bidang kompleks.


Pada contoh berikut, kita memplot bayangan lingkaran satuan di bawah fungsi eksponensial.
Parameter cgrid menyembunyikan sebagian kurva kisi.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasAplikom4Anas25030630037-100.png](images/TugasAplikom4Anas25030630037-100.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasAplikom4Anas25030630037-101.png](images/TugasAplikom4Anas25030630037-101.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasAplikom4Anas25030630037-102.png](images/TugasAplikom4Anas25030630037-102.png)

Vektor bilangan kompleks secara otomatis diplot sebagai kurva pada bidang kompleks
dengan sumbu bagian riil dan bagian imajiner.


Pada contoh ini, kita memplot lingkaran satuan dengan:


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasAplikom4Anas25030630037-103.png](images/TugasAplikom4Anas25030630037-103.png)

# Grafik Statistika (Statistical Plots)

Terdapat banyak fungsi yang dikhususkan untuk grafik statistika. Salah satu grafik yang
sering digunakan adalah diagram kolom (column plot).


Jumlah kumulatif dari nilai-nilai berdistribusi normal 0-1 menghasilkan gerak acak
(random walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasAplikom4Anas25030630037-104.png](images/TugasAplikom4Anas25030630037-104.png)

Menggunakan dua baris data akan menampilkan gerak acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasAplikom4Anas25030630037-105.png](images/TugasAplikom4Anas25030630037-105.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasAplikom4Anas25030630037-106.png](images/TugasAplikom4Anas25030630037-106.png)

Grafik ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","Mei","Jun", ...  
\>     "Jul","Agu","Sep","Okt","Nov","Des"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Suhu"):


![images/TugasAplikom4Anas25030630037-107.png](images/TugasAplikom4Anas25030630037-107.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasAplikom4Anas25030630037-108.png](images/TugasAplikom4Anas25030630037-108.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasAplikom4Anas25030630037-109.png](images/TugasAplikom4Anas25030630037-109.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasAplikom4Anas25030630037-110.png](images/TugasAplikom4Anas25030630037-110.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasAplikom4Anas25030630037-111.png](images/TugasAplikom4Anas25030630037-111.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasAplikom4Anas25030630037-112.png](images/TugasAplikom4Anas25030630037-112.png)

Untuk memplot distribusi statistika eksperimental, Anda dapat menggunakan distribution=n
pada plot2d.


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau distribution=n dengan n interval


![images/TugasAplikom4Anas25030630037-113.png](images/TugasAplikom4Anas25030630037-113.png)

Atau Anda dapat menghitung distribusinya dari data lalu memplot hasilnya dengan &gt;bar
di plot3d, atau menggunakan diagram kolom (column plot).


\>w=normal(1000); // distribusi normal 0-1

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas-batas interval v

\>plot2d(x,y,\>bar):


![images/TugasAplikom4Anas25030630037-114.png](images/TugasAplikom4Anas25030630037-114.png)

Fungsi statplot() mengatur gaya plot menggunakan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasAplikom4Anas25030630037-115.png](images/TugasAplikom4Anas25030630037-115.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasAplikom4Anas25030630037-116.png](images/TugasAplikom4Anas25030630037-116.png)

Selain itu, data dapat diplot sebagai batang (bar). Dalam hal ini, x harus terurut dan
panjangnya satu elemen lebih banyak daripada y. Batang akan membentang dari x[i]
hingga x[i+1] dengan tinggi y[i]. Jika x memiliki ukuran yang sama dengan y, maka x
akan diperpanjang satu elemen dengan jarak interval terakhir.


Gaya isian dapat digunakan persis seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasAplikom4Anas25030630037-117.png](images/TugasAplikom4Anas25030630037-117.png)

Data untuk diagram batang (bar=1) dan histogram (histogram=1) dapat diberikan secara
eksplisit melalui xv dan yv, atau dihitung dari distribusi empiris pada xv dengan
&gt;distribution (atau distribution=n). Histogram dari nilai xv akan dihitung secara
otomatis dengan &gt;histogram. Jika &gt;even ditentukan, nilai xv akan dicacah dalam
interval-interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/TugasAplikom4Anas25030630037-118.png](images/TugasAplikom4Anas25030630037-118.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasAplikom4Anas25030630037-119.png](images/TugasAplikom4Anas25030630037-119.png)

\>columnsplot(m,k):


![images/TugasAplikom4Anas25030630037-120.png](images/TugasAplikom4Anas25030630037-120.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasAplikom4Anas25030630037-121.png](images/TugasAplikom4Anas25030630037-121.png)

Untuk distribusi, tersedia parameter distribution=n, yang mencacah nilai secara otomatis
dan menampilkan distribusi relatifnya dengan n subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasAplikom4Anas25030630037-122.png](images/TugasAplikom4Anas25030630037-122.png)

Dengan parameter even=true, perhitungan akan menggunakan interval bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasAplikom4Anas25030630037-123.png](images/TugasAplikom4Anas25030630037-123.png)

Perhatikan bahwa ada banyak grafik statistika lain yang mungkin berguna. Silakan lihat
tutorial mengenai statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasAplikom4Anas25030630037-124.png](images/TugasAplikom4Anas25030630037-124.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasAplikom4Anas25030630037-125.png](images/TugasAplikom4Anas25030630037-125.png)

Tersedia pula berbagai grafik khusus untuk statistika. Diagram kotak garis (boxplot)
menampilkan kuartil dari suatu distribusi beserta pencilan (outlier). Berdasarkan definisi,
pencilan dalam boxplot adalah data yang nilainya melampaui 1,5 kali jangkauan antar-
kuartil (50% data bagian tengah).


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasAplikom4Anas25030630037-126.png](images/TugasAplikom4Anas25030630037-126.png)

# Fungsi Implisit

Plot implisit menampilkan garis ketinggian (level lines) yang memenuhi f(x,y)=level, di
mana "level" dapat berupa nilai tunggal atau vektor nilai. Jika level="auto", akan dibuat
sebanyak nc garis ketinggian yang tersebar merata antara nilai minimum dan maksimum
fungsi. Warna yang lebih gelap atau lebih terang dapat ditambahkan dengan &gt;hue untuk
menunjukkan nilai fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi dari
parameter x dan y, atau sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis-garis ketinggian:


dari sembarang fungsi.


Untuk menggambar himpunan f(x,y)=c bagi satu atau beberapa konstanta c, Anda dapat
menggunakan plot2d() dengan fitur plot implisit pada bidang. Parameter untuk c adalah
level=c, dengan c dapat berupa vektor garis ketinggian. Selain itu, skema warna dapat
digambar di latar belakang untuk menunjukkan nilai fungsi pada setiap titik plot.
Parameter "n" menentukan kehalusan (resolusi) plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasAplikom4Anas25030630037-127.png](images/TugasAplikom4Anas25030630037-127.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // mendefinisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // Penyelesaian dari f(x,y)=0


![images/TugasAplikom4Anas25030630037-128.png](images/TugasAplikom4Anas25030630037-128.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus


![images/TugasAplikom4Anas25030630037-129.png](images/TugasAplikom4Anas25030630037-129.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


![images/TugasAplikom4Anas25030630037-130.png](images/TugasAplikom4Anas25030630037-130.png)

Cara ini juga berlaku untuk plot data. Namun, Anda harus menentukan rentang untuk


 label sumbunya.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasAplikom4Anas25030630037-131.png](images/TugasAplikom4Anas25030630037-131.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasAplikom4Anas25030630037-132.png](images/TugasAplikom4Anas25030630037-132.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasAplikom4Anas25030630037-133.png](images/TugasAplikom4Anas25030630037-133.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasAplikom4Anas25030630037-134.png](images/TugasAplikom4Anas25030630037-134.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasAplikom4Anas25030630037-135.png](images/TugasAplikom4Anas25030630037-135.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasAplikom4Anas25030630037-136.png](images/TugasAplikom4Anas25030630037-136.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasAplikom4Anas25030630037-137.png](images/TugasAplikom4Anas25030630037-137.png)

Kita juga dapat mengisi daerah himpunan:


menggunakan rentang level.


Daerah nilai untuk fungsi tertentu dapat diisi dengan menjadikan level sebagai matriks
berukuran 2xn. Baris pertama merupakan batas bawah dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Anas25030630037-138.png](images/TugasAplikom4Anas25030630037-138.png)

Plot implisit juga dapat menampilkan beberapa rentang level sekaligus. Untuk itu, level
harus berupa matriks interval berukuran 2xn, dengan baris pertama berisi awal dan baris
kedua berisi akhir dari setiap interval. Sebagai alternatif, vektor baris sederhana dapat
digunakan untuk level, dan parameter dl akan memperluas nilai level menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasAplikom4Anas25030630037-139.png](images/TugasAplikom4Anas25030630037-139.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasAplikom4Anas25030630037-140.png](images/TugasAplikom4Anas25030630037-140.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasAplikom4Anas25030630037-141.png](images/TugasAplikom4Anas25030630037-141.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasAplikom4Anas25030630037-142.png](images/TugasAplikom4Anas25030630037-142.png)

Kita juga dapat menandai daerah:


Hal ini dilakukan dengan menambahkan level yang memiliki dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasAplikom4Anas25030630037-143.png](images/TugasAplikom4Anas25030630037-143.png)

Kita dapat menentukan suatu nilai level tertentu. Misalnya, kita dapat memplot himpunan
penyelesaian dari persamaan seperti:


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasAplikom4Anas25030630037-144.png](images/TugasAplikom4Anas25030630037-144.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Di sini tidak terdapat kisi maupun tanda skala sumbu. Selain itu, kita menggunakan
seluruh area jendela untuk plot.


Kita memanggil reset sebelum menguji plot ini untuk mengembalikan pengaturan bawaan
grafik. Langkah ini tidak wajib jika Anda yakin plot Anda sudah berjalan dengan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasAplikom4Anas25030630037-145.png](images/TugasAplikom4Anas25030630037-145.png)

Terkadang, Anda mungkin ingin menggambar sesuatu yang belum dapat dilakukan secara
langsung oleh plot2d, namun hampir bisa.


Pada fungsi berikut, kita membuat plot impuls logaritmik. Fungsi plot2d dapat membuat
plot logaritmik, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji fungsi tersebut dengan nilai-nilai yang berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasAplikom4Anas25030630037-146.png](images/TugasAplikom4Anas25030630037-146.png)

Mari kita animasikan sebuah kurva 2D menggunakan plot langsung. Perintah plot(x,y)
cukup menggambar kurva ke dalam jendela plot, sedangkan setplot(a,b,c,d) mengatur
jendela tersebut.


Fungsi wait(0) memaksa plot segera tampil pada jendela grafik. Tanpa perintah ini,
penggambaran ulang hanya terjadi pada selang waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa saja untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Grafik Logaritmik (Logarithmic Plots)

EMT menggunakan parameter "logplot" untuk skala logaritmik.


 Grafik logaritmik dapat dibuat menggunakan skala logaritmik pada sumbu-y dengan
logplot=1, pada sumbu-x dan sumbu-y dengan logplot=2, atau pada sumbu-x dengan
logplot=3.


 - logplot=1: y-logaritmik  
  - logplot=2: x-y-logaritmik  
  - logplot=3: x-logaritmik  

\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasAplikom4Anas25030630037-147.png](images/TugasAplikom4Anas25030630037-147.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasAplikom4Anas25030630037-148.png](images/TugasAplikom4Anas25030630037-148.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasAplikom4Anas25030630037-149.png](images/TugasAplikom4Anas25030630037-149.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasAplikom4Anas25030630037-150.png](images/TugasAplikom4Anas25030630037-150.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasAplikom4Anas25030630037-151.png](images/TugasAplikom4Anas25030630037-151.png)

Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasAplikom4Anas25030630037-152.png](images/TugasAplikom4Anas25030630037-152.png)

# Rujukan Lengkap Fungsi plot2d()

   function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
   logplot, grid, frame, framecolor, square, color, thickness, style, ..  
   auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
   distribution, even, steps, own, adaptive, hue, level, contour,  ..  
   nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
   contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
   cgrid, vertical, smaller, dl, niveau, levels)  

Fungsi plot serbaguna untuk grafik pada bidang datar (plot 2D). Fungsi ini dapat
membuat plot fungsi satu variabel, plot data, kurva pada bidang, diagram batang, kisi
bilangan kompleks, dan plot implisit dari fungsi dua variabel.


Parameter:


 x,y       : persamaan, fungsi, atau vektor data  
 a,b,c,d   : Area plot (bawaan a=-2, b=2)  
 r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r  
             r dapat berupa vektor [rx,ry] atau vektor [rx1,rx2,ry1,ry2].  
 xmin,xmax : rentang parameter untuk kurva  
 auto      : Menentukan rentang sumbu-y secara otomatis (bawaan)  
 square    : jika bernilai true, berusaha mempertahankan rentang sumbu x-y yang persegi  
 n         : jumlah interval (bawaannya adaptif)  
 grid      : 0 = tanpa kisi dan label,  
             1 = sumbu saja,  
             2 = kisi normal (lihat penjelasan jumlah garis kisi di bawah)  
             3 = sumbu di dalam  
             4 = tanpa kisi  
             5 = kisi penuh termasuk margin  
             6 = tanda skala pada bingkai  
             7 = sumbu saja  
             8 = sumbu saja, sub-tanda skala  
 frame     : 0 = tanpa bingkai  
 framecolor: warna bingkai dan kisi  
 margin    : bilangan antara 0 dan 0,4 untuk margin di sekeliling plot  
 color     : Warna kurva. Jika berupa vektor warna, warna tersebut akan digunakan  
             untuk setiap baris pada matriks plot. Untuk plot titik, parameter ini harus  
             berupa vektor kolom. Jika vektor baris atau matriks penuh warna digunakan  
             untuk plot titik, warna tersebut akan diterapkan untuk setiap titik data.  
 thickness : ketebalan garis kurva  
             Nilai ini dapat kurang dari 1 untuk garis yang sangat tipis.  
 style     : Gaya plot untuk garis, penanda titik, dan arsiran isian.  
             Untuk titik gunakan:  
             "[]", "&lt;&gt;", ".", "..", "...",  
             "*", "+", "|", "-", "o"  
             "[]#", "&lt;&gt;#", "o#" (bentuk terisi)  
             "[]w", "&lt;&gt;w", "ow" (tidak transparan)  
             Untuk garis gunakan:  
             "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"  
             Untuk poligon terisi atau diagram batang gunakan:  
             "#", "#O", "O", "/", "\", "\/",  
             "+", "|", "-", "t"  
 points    : memplot titik-titik tunggal alih-alih segmen garis  
 addpoints : jika bernilai true, memplot segmen garis beserta titik-titiknya  
 add       : menambahkan plot ke plot yang sudah ada  
 user      : mengaktifkan interaksi pengguna untuk fungsi  
 delta     : ukuran langkah untuk interaksi pengguna  
 bar       : diagram batang (x adalah batas interval, y adalah nilai interval)  
 histogram : memplot frekuensi x dalam n subinterval  
 distribution=n : memplot distribusi x dengan n subinterval  
 even      : menggunakan nilai bilangan bulat untuk histogram otomatis  
 steps     : memplot fungsi sebagai fungsi tangga (steps=1,2)  
 adaptive  : menggunakan plot adaptif (n adalah jumlah langkah minimum)  
 level     : memplot garis ketinggian dari fungsi implisit dua variabel  
 outline   : menggambar garis batas dari rentang level  

 Jika nilai level berupa matriks 2xn, rentang level akan digambar dengan warna  
 menggunakan gaya isian yang diberikan. Jika outline bernilai true, garis batasnya  
 akan digambar menggunakan warna kontur. Dengan fitur ini, daerah nilai f(x,y)  
 di antara batas tertentu dapat ditandai.  

 hue       : menambahkan gradasi warna pada plot level untuk menunjukkan nilai fungsi  
 contour   : Menggunakan plot level dengan garis ketinggian otomatis  
 nc        : jumlah garis ketinggian otomatis  
 title     : judul plot (bawaan "")  
 xl, yl    : label untuk sumbu-x dan sumbu-y  
 smaller   : jika &gt;0, akan ada lebih banyak ruang di sebelah kiri untuk label  
 vertical  :  
   Mengaktifkan atau menonaktifkan label vertikal. Parameter ini mengubah variabel  
   global verticallabels secara lokal untuk satu plot. Nilai 1 hanya mengatur teks  
   vertikal, sedangkan nilai 2 menggunakan label angka vertikal pada sumbu-y.  
 filled    : mengisi area plot suatu kurva  
 fillcolor : warna isian untuk diagram batang dan kurva berisi  
 outline   : garis batas untuk poligon berisi  
 logplot   : mengatur plot logaritmik  
             1 = logplot pada sumbu-y,  
             2 = logplot pada sumbu-xy,  
             3 = logplot pada sumbu-x  
 own       :  
   Sebuah string yang menunjuk ke rutin plot buatan sendiri. Dengan &gt;user, Anda akan  
   mendapatkan interaksi pengguna yang sama seperti pada plot2d. Rentang akan diatur  
   sebelum setiap pemanggilan fungsi Anda.  
 maps      : memetakan ekspresi (0 lebih cepat), fungsi selalu dipetakan secara otomatis  
 contourcolor : warna garis kontur  
 contourwidth : ketebalan garis kontur  
 clipping  : mengaktifkan/menonaktifkan pemotongan (clipping) tepi plot (bawaan true)  
 title     :  
   Digunakan untuk mendeskripsikan plot. Judul akan muncul di atas plot. Selain itu,  
   label untuk sumbu-x dan sumbu-y dapat ditambahkan dengan xl="string" atau  
   yl="string". Label lain dapat ditambahkan menggunakan fungsi label() atau labelbox().  
   Judul dapat berupa string Unicode atau gambar dari rumus LaTeX.  
 cgrid     :  
   Menentukan jumlah garis kisi untuk plot kisi kompleks. Nilainya sebaiknya merupakan  
   faktor pembagi dari ukuran matriks dikurangi 1 (jumlah subinterval). cgrid dapat  
   berupa vektor [cx,cy].  

Ikhtisar (Overview)


Fungsi ini dapat menggambar:


* 
ekspresi, koleksi panggilan (call collections), atau fungsi satu variabel,
*  - kurva parametrik,
*  - data x terhadap data y,
*  - fungsi implisit,
*  - diagram batang,
*  - kisi bilangan kompleks,
*  - poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() akan menghitung nilai-nilainya


 dalam rentang yang ditentukan menggunakan fungsi atau ekspresi tersebut. Ekspresi


 tersebut harus berupa ekspresi dalam variabel x. Rentangnya harus didefinisikan pada


 parameter a dan b, kecuali jika rentang bawaan [-2,2] yang digunakan. Rentang sumbu-y


 akan dihitung secara otomatis, kecuali c dan d ditentukan, atau jari-jari r diberikan,


 yang menghasilkan rentang [-r,r] untuk sumbu x dan y. Untuk plot fungsi, plot2d secara


 bawaan akan menggunakan evaluasi adaptif. Untuk mempercepat proses plot pada fungsi


 yang rumit, matikan fitur ini dengan &lt;adaptive, dan secara opsional kurangi jumlah


 interval n. Selain itu, plot2d() secara bawaan menggunakan pemetaan (mapping), yakni


 menghitung plot elemen demi elemen. Jika ekspresi atau fungsi Anda sudah dapat


 menangani input vektor x, Anda dapat mematikannya dengan &lt;maps agar evaluasi


 berlangsung lebih cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen.


 Jika fungsi atau ekspresi ditentukan untuk xv maupun yv, plot2d() akan menggambar


 kurva dengan nilai xv sebagai koordinat-x dan nilai yv sebagai koordinat-y. Dalam


 kasus ini, rentang parameter harus didefinisikan menggunakan xmin dan xmax. Ekspresi


 yang berada di dalam tanda kutip (string) harus selalu menggunakan variabel parameter x.


## 1. Gambarkan kurva Daun Descartes (Folium of Descartes) beserta garis asimtot miringnya pada bidang koordinat:

\>plot2d("x^3+y^3-3\*x\*y",r=2.5,level=0,contourcolor=blue,contourwidth=2,grid=6,title="1. Folium of Descartes"); plot2d("-x-1",color=red,style="--",\>add):


![images/TugasAplikom4Anas25030630037-153.png](images/TugasAplikom4Anas25030630037-153.png)

Penjelasan Hasil Output:
Kurva biru membentuk simpul tertutup di kuadran pertama dengan puncak simetri di (3/2, 3/2) dan titik potong diri di (0,0), sementara kedua lengannya mendekati garis asimtot merah putus-putus y = -x - 1.


## 2. Bandingkan kurva Kardioida dan kurva Limacon bersimpul dalam pada satu bidang koordinat untuk 0 \le \theta \le 2\pi:

\>t=linspace(0,2\*pi,1000); r1=1+cos(t); r2=0.5+cos(t); plot2d(r1\*cos(t),r1\*sin(t),a=-0.8,b=2.3,c=-1.5,d=1.5,color=red,thickness=2,grid=6,title="2. Kardioida vs Limacon"); plot2d(r2\*cos(t),r2\*sin(t),color=blue,style="--",\>add):


![images/TugasAplikom4Anas25030630037-154.png](images/TugasAplikom4Anas25030630037-154.png)

Penjelasan Hasil Output:
Kurva merah membentuk bangun hati (kardioida) dengan titik lancip di (0,0), sedangkan kurva biru membentuk limacon dengan simpul dalam karena r_2 bernilai negatif pada selang 2*pi/3 &lt; theta &lt; 4*pi/3.


## 3. Gambarkan kurva Sikloid (lintasan titik pada tepi roda berjari-jari R = 1 yang menggelinding tanpa selip selama 0 \le t \le 4\pi):

\>t=linspace(0,4\*pi,1000); plot2d(t-sin(t),1-cos(t),a=0,b=4\*pi,c=-0.5,d=2.5,color=blue,thickness=2,grid=6,title="3. Kurva Sikloid"):


![images/TugasAplikom4Anas25030630037-155.png](images/TugasAplikom4Anas25030630037-155.png)

Penjelasan Hasil Output:
Grafik membentuk dua lengkungan identik yang menyentuh sumbu-x dengan sudut lancip pada kelipatan 2*pi dan mencapai ketinggian puncak 2R = 2 di t = pi dan t = 3*pi.


## 4. Gambarlah kurva Astroid berarsir di dalam lingkaran berjari-jari a = 2:

\>t=linspace(0,2\*pi,1000); a=2; plot2d(a\*cos(t)^3,a\*sin(t)^3,r=2.3,\>filled,style="/",fillcolor=lightblue,color=blue,thickness=2,grid=6,title="4. Kurva Astroid"); plot2d(a\*cos(t),a\*sin(t),color=red,style="--",\>add):


![images/TugasAplikom4Anas25030630037-156.png](images/TugasAplikom4Anas25030630037-156.png)

Penjelasan Hasil Output:
Kurva biru berarsir membentuk bintang cekung berujung empat yang menyinggung lingkaran merah putus-putus x^2 + y^2 = 4 tepat di keempat titik perpotongan sumbu koordinat.


## 5. Gambarlah kurva Lemniskat Bernoulli beserta kedua titik fokusnya F_1(-1,0) dan F_2(1,0):

\>plot2d("(x^2+y^2)^2-2\*(x^2-y^2)",a=-1.8,b=1.8,c=-1,d=1,level=0,contourcolor=blue,contourwidth=2,grid=6,title="5. Lemniskat Bernoulli"); plot2d([-1,1],[0,0],\>points,style="o#",color=red,\>add):


![images/TugasAplikom4Anas25030630037-157.png](images/TugasAplikom4Anas25030630037-157.png)

Penjelasan Hasil Output:
Kurva implisit membentuk pita tertutup menyerupai angka delapan tidur (simbol tak hingga) yang simetris terhadap kedua sumbu dengan titik fokus F1(-1,0) dan F2(1,0) di dalam kedua kelopaknya.


## 6. Gambarkan figur Lissajous untuk dua gelombang harmonik tegak lurus dengan rasio frekuensi 3:4 dan beda fase \delta = \pi/2:

\>t=linspace(0,2\*pi,1500); plot2d(sin(3\*t+pi/2),sin(4\*t),r=1.2,color=green,thickness=2,grid=6,title="6. Figur Lissajous 3:4"):


![images/TugasAplikom4Anas25030630037-158.png](images/TugasAplikom4Anas25030630037-158.png)

Penjelasan Hasil Output:
Kurva hijau membentuk anyaman simetris di dalam kotak [-1, 1] x [-1, 1] dengan 3 titik singgung pada batas horizontal dan 4 titik singgung pada batas vertikal.


## 7. Gambarlah Kurva Kupu-Kupu (Butterfly Curve) dalam koordinat polar untuk 0 \le t \le 12\pi:

\>t=linspace(0,12\*pi,6000); rbf=exp(sin(t))-2\*cos(4\*t)+sin((2\*t-pi)/24)^5; plot2d(rbf\*cos(t),rbf\*sin(t),a=-4,b=4,c=-3.5,d=4.5,color=blue,thickness=1,grid=6,title="7. Butterfly Curve"):


![images/TugasAplikom4Anas25030630037-159.png](images/TugasAplikom4Anas25030630037-159.png)

Penjelasan Hasil Output:
Grafik polar dalam 6 putaran penuh menghasilkan siluet sayap kupu-kupu simetris dengan pola garis berlapis di bagian dalam sayap akibat suku sin^5((2t - pi)/24).


## 8. Gambarkan kurva osilasi sinus topologis f(x) = x \sin(1/x) di sekitar x = 0 beserta kedua garis batas selubungnya:

\>plot2d("x\*sin(1/x)",a=-0.4,b=0.4,c=-0.45,d=0.45,<adaptive,n=8000,color=blue,grid=6,title="8. Osilasi Terjepit x\*sin(1/x)"); plot2d(["x","-x"],color=[red,red],style=["--","--"],\>add):


![images/TugasAplikom4Anas25030630037-160.png](images/TugasAplikom4Anas25030630037-160.png)

Penjelasan Hasil Output:
Frekuensi gelombang biru meningkat tak terbatas saat mendekati x = 0, namun amplitudonya terjepit di antara garis merah y = x dan y = -x sehingga limitnya menuju 0.


## 9. Bandingkan grafik kurva Katenari y = \cosh(x) dengan kurva parabola hampiran Taylor orde duanya:

\>plot2d(["cosh(x)","1+x^2/2"],a=-2.5,b=2.5,c=0.5,d=6.5,color=[blue,red],style=["-","--"],thickness=[2,2],grid=6,title="9. Kurva Katenari vs Parabola"):


![images/TugasAplikom4Anas25030630037-161.png](images/TugasAplikom4Anas25030630037-161.png)

Penjelasan Hasil Output:
Kedua kurva berimpit di sekitar titik puncak (0, 1), tetapi untuk |x| &gt; 1 kurva katenari biru naik jauh lebih curam daripada parabola merah.


## 10. Gambarlah kurva Epitrokoid (Spirograph) dengan jari-jari lingkaran tetap R = 5, roda menggelinding r = 3, dan jarak pena d = 5:

\>R=5; r=3; d=5; t=linspace(0,6\*pi,2000); plot2d((R+r)\*cos(t)-d\*cos(((R+r)/r)\*t),(R+r)\*sin(t)-d\*sin(((R+r)/r)\*t),r=14,color=blue,thickness=1.5,grid=6,title="10. Kurva Epitrokoid"):


![images/TugasAplikom4Anas25030630037-162.png](images/TugasAplikom4Anas25030630037-162.png)

Penjelasan Hasil Output:
Roda kecil mengelilingi lingkaran tetap sebanyak 3 putaran penuh (6*pi radian) dan membentuk pola bintang simetris dengan 8 simpul dalam dan 8 kelopak luar.


## 11. Gambarkan kurva distribusi normal baku \phi(z) dan arsir luas daerah di bawah kurva pada selang [-2, 2]:

\>xall=linspace(-4,4,500); yall=(1/sqrt(2\*pi))\*exp(-xall^2/2); xsub=linspace(-2,2,300); ysub=(1/sqrt(2\*pi))\*exp(-xsub^2/2); plot2d(xall,yall,a=-4,b=4,c=0,d=0.45,color=blue,thickness=2,grid=6,title="11. Distribusi Normal Baku [-2, 2]"); plot2d([-2,xsub,2],[0,ysub,0],\>filled,style="/",fillcolor=lightblue,<outline,\>add):


![images/TugasAplikom4Anas25030630037-163.png](images/TugasAplikom4Anas25030630037-163.png)

Penjelasan Hasil Output:
Kurva lonceng simetris mencapai puncak 0,3989 di z = 0, dengan wilayah arsir biru muda di antara z = -2 dan z = 2 yang merepresentasikan 95,45% total luas distribusi.


## 12. Gambarkan kurva hati aljabar berderajat enam dalam bentuk implisit beserta arsirannya:

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.4,level=[-3;0],style="#",color=red,<outline,grid=6,title="12. Kurva Hati Aljabar"):


![images/TugasAplikom4Anas25030630037-164.png](images/TugasAplikom4Anas25030630037-164.png)

Penjelasan Hasil Output:
Daerah pertidaksamaan (x^2 + y^2 - 1)^3 - x^2*y^3 &lt;= 0 terisi warna merah dengan lekukan tajam di (0, 1) dan ujung lancip di (0, -1).


## 13. Gambarkan kurva Nefroid (Nephroid / kurva berbentuk ginjal) untuk parameter 0 \le t \le 2\pi dengan a = 1:

\>t=linspace(0,2\*pi,1000); plot2d(3\*cos(t)-cos(3\*t),3\*sin(t)-sin(3\*t),r=4.5,color=red,thickness=2,grid=6,title="13. Kurva Nefroid"):


![images/TugasAplikom4Anas25030630037-165.png](images/TugasAplikom4Anas25030630037-165.png)

Penjelasan Hasil Output:
Kurva membentuk bangun tertutup menyerupai ginjal dengan dua titik lancip (cusp) yang menghadap ke dalam pada koordinat (-2, 0) dan (2, 0).


## 14. Gambarkan kurva Deltoid (Hiposikloid Tiga Puncak) di dalam lingkaran berjari-jari 3a = 3:

\>t=linspace(0,2\*pi,1000); plot2d(2\*cos(t)+cos(2\*t),2\*sin(t)-sin(2\*t),r=3.3,\>filled,style="\\",fillcolor=lightgreen,color=green,thickness=2,grid=6,title="14. Kurva Deltoid"); plot2d(3\*cos(t),3\*sin(t),color=black,style="--",\>add):


![images/TugasAplikom4Anas25030630037-166.png](images/TugasAplikom4Anas25030630037-166.png)

Penjelasan Hasil Output:
Kurva hijau berarsir membentuk segitiga cekung bersudut lancip tiga yang menyinggung lingkaran luar berjari-jari 3 di tiga titik simetris.


## 15. Gambarkan Kurva Penyihir Agnesi (Witch of Agnesi) beserta lingkaran pembangkitnya dengan diameter a = 2:

\>t=linspace(0,2\*pi,500); plot2d("8/(x^2+4)",a=-5,b=5,c=-0.5,d=2.5,color=blue,thickness=2,grid=6,title="15. Witch of Agnesi"); plot2d(cos(t),1+sin(t),color=red,style="--",\>add):


![images/TugasAplikom4Anas25030630037-167.png](images/TugasAplikom4Anas25030630037-167.png)

Penjelasan Hasil Output:
Kurva lonceng biru memuncak di (0, 2) tepat di puncak lingkaran merah berjari-jari 1, lalu melandai simetris mendekati asimtot sumbu-x (y = 0) saat x menuju tak hingga.


## 16. Gambarkan kurva Traktriks (Tractrix / kurva seret benda dengan tali sepanjang a = 2):

\>t=linspace(0.15,pi-0.15,1000); a=2; plot2d(a\*(log(tan(t/2))+cos(t)),a\*sin(t),a=-4,b=4,c=-0.5,d=2.5,color=blue,thickness=2,grid=6,title="16. Kurva Traktriks"):


![images/TugasAplikom4Anas25030630037-168.png](images/TugasAplikom4Anas25030630037-168.png)

Penjelasan Hasil Output:
Kurva memiliki titik lancip di puncak (0, 2) dan turun simetris ke kiri maupun kanan mendekati sumbu-x secara asimtotik, dengan panjang garis singgung dari kurva ke sumbu-x selalu konstan sama dengan 2.


## 17. Gambarkan Spiral Logaritmik (Spira Mirabilis) dalam koordinat polar untuk -4\pi \le \theta \le 4\pi:

\>t=linspace(-4\*pi,4\*pi,2000); rlog=0.2\*exp(0.15\*t); plot2d(rlog\*cos(t),rlog\*sin(t),r=1.4,color=blue,thickness=2,grid=6,title="17. Spiral Logaritmik"):


![images/TugasAplikom4Anas25030630037-169.png](images/TugasAplikom4Anas25030630037-169.png)

Penjelasan Hasil Output:
Jarak antar putaran spiral membesar secara eksponensial seiring bertambahnya sudut theta, mempertahankan sudut potong yang selalu konstan terhadap setiap garis radial dari titik pusat.


## 18. Gambarkan Spiral Fermat (Parabolic Spiral) yang memiliki dua cabang simetris untuk 0 \le \theta \le 6\pi:

\>t=linspace(0,6\*pi,1500); rf=sqrt(t); plot2d(rf\*cos(t),rf\*sin(t),r=4.6,color=blue,thickness=2,grid=6,title="18. Spiral Fermat"); plot2d(-rf\*cos(t),-rf\*sin(t),color=red,thickness=2,\>add):


![images/TugasAplikom4Anas25030630037-170.png](images/TugasAplikom4Anas25030630037-170.png)

Penjelasan Hasil Output:
Cabang biru (r &gt; 0) dan cabang merah (r &lt; 0) berputar saling melilit secara simetris dari titik pusat (0,0) dengan jarak antar putaran yang semakin rapat.


## 19. Gambarkan kurva strofoid siku-siku (Right Strophoid) yang memiliki simpul dan asimtot vertikal di x = 1:

\>t=linspace(-3.5,3.5,1500); plot2d((t^2-1)/(t^2+1),t\*(t^2-1)/(t^2+1),a=-1.3,b=1.3,c=-2.5,d=2.5,color=blue,thickness=2,grid=6,title="19. Right Strophoid"); plot2d([1,1],[-2.5,2.5],color=red,style="--",\>add):


![images/TugasAplikom4Anas25030630037-171.png](images/TugasAplikom4Anas25030630037-171.png)

Penjelasan Hasil Output:
Kurva biru membentuk simpul tertutup antara x = -1 dan x = 0, berpotongan tegak lurus dengan dirinya sendiri di (0,0), lalu kedua cabangnya mendekati garis asimtot vertikal merah x = 1.


## 20. Gambarkan kurva Sisoid Diokles (Cissoid of Diocles) beserta garis asimtot vertikalnya di x = 2:

\>t=linspace(-2.2,2.2,1500); plot2d(2\*t^2/(1+t^2),2\*t^3/(1+t^2),a=-0.3,b=2.3,c=-3,d=3,color=green,thickness=2,grid=6,title="20. Cissoid of Diocles"); plot2d([2,2],[-3,3],color=red,style="--",\>add):


![images/TugasAplikom4Anas25030630037-172.png](images/TugasAplikom4Anas25030630037-172.png)

Penjelasan Hasil Output:
Kurva hijau memiliki titik lancip tajam (cusp) tepat di titik asal (0,0) dan membuka simetris ke atas dan bawah mendekati garis asimtot vertikal merah x = 2.


## 21. Gambarkan kurva Konkoid Nikomedes (Conchoid of Nicomedes) dengan jarak a = 1 dan b = 2:

\>plot2d("(x-1)^2\*(x^2+y^2)-4\*x^2",a=-1.5,b=3.5,c=-3.5,d=3.5,level=0,contourcolor=blue,contourwidth=2,grid=6,title="21. Conchoid of Nicomedes"); plot2d([1,1],[-3.5,3.5],color=red,style="--",\>add):


![images/TugasAplikom4Anas25030630037-173.png](images/TugasAplikom4Anas25030630037-173.png)

Penjelasan Hasil Output:
Karena b &gt; a (2 &gt; 1), kurva biru terbagi menjadi dua bagian di kiri dan kanan asimtot x = 1, di mana bagian kiri membentuk simpul tertutup dengan titik simpul di (0,0).


## 22. Gambarkan Oval Cassini untuk tiga kasus konstanta c (c < a, c = a, dan c > a) dengan titik fokus di (-1,0) dan (1,0):

\>plot2d("(x^2+y^2)^2-2\*(x^2-y^2)-(0.95^4-1)",a=-1.8,b=1.8,c=-1.2,d=1.2,level=0,contourcolor=red,contourwidth=2,grid=6,title="22. Oval Cassini"); plot2d("(x^2+y^2)^2-2\*(x^2-y^2)",level=0,contourcolor=black,contourwidth=2,\>add); plot2d("(x^2+y^2)^2-2\*(x^2-y^2)-(1.15^4-1)",level=0,contourcolor=blue,contourwidth=2,\>add):


![images/TugasAplikom4Anas25030630037-174.png](images/TugasAplikom4Anas25030630037-174.png)

Penjelasan Hasil Output:
Untuk c = 0,95 (merah) kurva terpisah menjadi dua oval terpisah; untuk c = 1 (hitam) kurva menjadi Lemniskat Bernoulli; dan untuk c = 1,15 (biru) kurva menyatu membentuk satu oval berpinggang ramping.


## 23. Gambarkan kurva eliptik klasik dalam kriptografi (kurva Mordell / Weierstrass):

\>plot2d("y^2-(x^3-3\*x+3)",a=-2.5,b=3.5,c=-4,d=4,level=0,contourcolor=blue,contourwidth=2,grid=6,title="23. Kurva Eliptik y^2=x^3-3x+3"):


![images/TugasAplikom4Anas25030630037-175.png](images/TugasAplikom4Anas25030630037-175.png)

Penjelasan Hasil Output:
Kurva biru simetris terhadap sumbu-x (karena suku y^2) dengan satu komponen mulus terbuka ke kanan di kuadran pertama dan keempat.


## 24. Gambarkan kurva eliptik dua komponen (memiliki oval tertutup dan cabang terbuka):

\>plot2d("y^2-(x^3-4\*x+1)",a=-2.5,b=3.5,c=-4,d=4,level=0,contourcolor=red,contourwidth=2,grid=6,title="24. Kurva Eliptik Dua Komponen"):


![images/TugasAplikom4Anas25030630037-176.png](images/TugasAplikom4Anas25030630037-176.png)

Penjelasan Hasil Output:
Karena persamaan x^3 - 4x + 1 = 0 memiliki tiga akar riil berbeda, grafik terpisah menjadi satu oval tertutup di sebelah kiri dan satu cabang terbuka di sebelah kanan.


## 25. Gambarkan kurva bikuadratik "Trott Curve" (kurva berderajat empat yang memiliki 28 garis singgung ganda riil):

\>plot2d("144\*(x^4+y^4)-225\*(x^2+y^2)+350\*x^2\*y^2+81",r=1.2,level=0,contourcolor=blue,contourwidth=2,grid=6,title="25. Trott Curve"):


![images/TugasAplikom4Anas25030630037-177.png](images/TugasAplikom4Anas25030630037-177.png)

Penjelasan Hasil Output:
Plot implisit menghasilkan empat oval simetris identik di keempat kuadran yang saling berhadapan secara diagonal di sekitar titik asal (0,0).


## 26. Gambarkan kurva "Devil's Curve" (Kurva Iblis / Kurva Cramer):

\>plot2d("y^4-x^4-0.96\*y^2+x^2",r=2,level=0,contourcolor=red,contourwidth=2,grid=6,title="26. Devil's Curve"):


![images/TugasAplikom4Anas25030630037-178.png](images/TugasAplikom4Anas25030630037-178.png)

Penjelasan Hasil Output:
Grafik menampilkan figur angka delapan di bagian tengah yang diapit oleh dua cabang hiperbolik terbuka di sisi kiri dan kanan.


## 27. Gambarkan kurva "Bicorne" (Topi Sudut Dua / Cocked Hat Curve):

\>plot2d("y^2\*(1-x^2)-(x^2+2\*y-1)^2",r=1.3,level=0,contourcolor=blue,contourwidth=2,grid=6,title="27. Kurva Bicorne"):


![images/TugasAplikom4Anas25030630037-179.png](images/TugasAplikom4Anas25030630037-179.png)

Penjelasan Hasil Output:
Kurva biru membentuk bangun tertutup simetris terhadap sumbu-y dengan dua sudut lancip tajam di (-1, 0) dan (1, 0) yang menyerupai topi bicorn.


## 28. Gambarkan kurva "Teardrop" (Tetes Air Mata) dalam bentuk parametrik untuk 0 \le t \le 2\pi:

\>t=linspace(0,2\*pi,1000); plot2d(cos(t),sin(t)\*sin(t/2)^2,a=-1.2,b=1.2,c=-0.8,d=0.8,\>filled,style="/",fillcolor=lightblue,color=blue,thickness=2,grid=6,title="28. Kurva Teardrop"):


![images/TugasAplikom4Anas25030630037-180.png](images/TugasAplikom4Anas25030630037-180.png)

Penjelasan Hasil Output:
Kurva biru berarsir membentuk tetesan air mata horizontal yang membulat di sisi kiri x = -1 dan meruncing tajam di ujung kanan (1, 0).


## 29. Gambarkan kurva "Bifolium" dalam koordinat polar untuk 0 \le \theta \le \pi:

\>t=linspace(0,pi,1000); rbi=4\*sin(t)\*cos(t)^2; plot2d(rbi\*cos(t),rbi\*sin(t),a=-1.8,b=1.8,c=-0.2,d=1.8,\>filled,style="\\",fillcolor=lightorange,color=red,thickness=2,grid=6,title="29. Kurva Bifolium"):


![images/TugasAplikom4Anas25030630037-181.png](images/TugasAplikom4Anas25030630037-181.png)

Penjelasan Hasil Output:
Kurva menghasilkan dua kelopak daun simetris di atas sumbu-x (kuadran I dan II) yang bertemu pada satu titik pangkal di (0,0).


## 30. Gambarkan kurva mawar tujuh kelopak (Seven-Leaved Rose) dalam koordinat polar untuk 0 \le \theta \le \pi:

\>t=linspace(0,pi,1500); r7=sin(7\*t); plot2d(r7\*cos(t),r7\*sin(t),r=1.15,color=red,thickness=2,grid=6,title="30. Mawar Tujuh Kelopak"):


![images/TugasAplikom4Anas25030630037-182.png](images/TugasAplikom4Anas25030630037-182.png)

Penjelasan Hasil Output:
Karena n = 7 adalah bilangan ganjil, seluruh 7 kelopak mawar terbentuk lengkap hanya dalam setengah putaran sudut [0, pi].


## 31. Gambarkan kurva "Superellipse" (Kurva Lame) dengan pangkat n = 4 (Squircle / Persegi Membulat) dan n = 0.5 (Astroid):

\>plot2d("abs(x)^4+abs(y)^4-1",r=1.2,level=0,contourcolor=blue,contourwidth=2,grid=6,title="31. Superellipse (n=4 dan n=0.5)"); plot2d("abs(x)^0.5+abs(y)^0.5-1",level=0,contourcolor=red,contourwidth=2,\>add):


![images/TugasAplikom4Anas25030630037-183.png](images/TugasAplikom4Anas25030630037-183.png)

Penjelasan Hasil Output:
Kurva biru (n = 4) membentuk persegi dengan sudut membulat mulus (squircle), sedangkan kurva merah (n = 0,5) melengkung cekung ke dalam membentuk bintang berujung empat.


## 32. Gambarkan osilator teredam eksponensial beserta kedua kurva selubung amplitudonya pada selang [0, 4\pi]:

\>plot2d("exp(-0.25\*x)\*cos(3\*x)",a=0,b=4\*pi,c=-1.1,d=1.1,color=blue,thickness=2,grid=6,title="32. Osilasi Teredam"); plot2d(["exp(-0.25\*x)","-exp(-0.25\*x)"],color=[red,red],style=["--","--"],\>add):


![images/TugasAplikom4Anas25030630037-184.png](images/TugasAplikom4Anas25030630037-184.png)

Penjelasan Hasil Output:
Gelombang kosinus biru berosilasi dengan amplitudo yang terus mengecil secara eksponensial dan selalu menyinggung batas atas dan bawah selubung merah putus-putus.


## 33. Gambarkan fenomena layangan gelombang (Beat Phenomenon) hasil superposisi dua frekuensi berdekatan:

\>plot2d("cos(20\*x)+cos(22\*x)",a=0,b=2\*pi,c=-2.2,d=2.2,<adaptive,n=4000,color=blue,grid=6,title="33. Fenomena Layangan Gelombang"); plot2d(["2\*cos(x)","-2\*cos(x)"],color=[red,red],style=["--","--"],\>add):


![images/TugasAplikom4Anas25030630037-185.png](images/TugasAplikom4Anas25030630037-185.png)

Penjelasan Hasil Output:
Gelombang pembawa frekuensi tinggi (21 rad/s) termodulasi amplitudonya oleh selubung frekuensi rendah 2*cos(t) (merah), menghasilkan simpul pelayangan di t = pi/2 dan t = 3*pi/2.


## 34. Gambarkan potret fase (trajectory spiral menuju titik setimbang) dari sistem osilator harmonik teredam:

\>t=linspace(0,15,1500); plot2d(exp(-0.2\*t)\*cos(2\*t),-exp(-0.2\*t)\*(0.2\*cos(2\*t)+2\*sin(2\*t)),a=-1.2,b=1.2,c=-2.2,d=2.2,color=green,thickness=2,grid=6,title="34. Potret Fase Spiral Stabil"):


![images/TugasAplikom4Anas25030630037-186.png](images/TugasAplikom4Anas25030630037-186.png)

Penjelasan Hasil Output:
Lintasan kurva berputar searah jarum jam membentuk spiral menyusut dari kondisi awal (1, -0.2) menuju titik setimbang stabil (fokus stabil) di titik asal (0,0).


## 35. Gambarkan fungsi tangga lantai (Floor Function) dan fungsi bagian pecahan (Sawtooth Wave) pada selang [-3, 3]:

\>plot2d("floor(x)",a=-3,b=3,c=-3.5,d=3.5,<adaptive,n=3000,color=blue,thickness=2,grid=6,title="35. Fungsi Floor dan Sawtooth"); plot2d("x-floor(x)",<adaptive,n=3000,color=red,\>add):


![images/TugasAplikom4Anas25030630037-187.png](images/TugasAplikom4Anas25030630037-187.png)

Penjelasan Hasil Output:
Kurva biru menampilkan anak tangga mendatar yang melompat naik setiap kelipatan bilangan bulat, sementara kurva merah membentuk gelombang gigi gergaji periodik pada rentang [0, 1).


## 36. Gambarkan kurva sigmoid logistik beserta turunan pertamanya (kurva laju pertumbuhan):

\>plot2d(["1/(1+exp(-x))","exp(-x)/(1+exp(-x))^2"],a=-6,b=6,c=-0.1,d=1.1,color=[blue,red],style=["-","--"],thickness=[2,2],grid=6,title="36. Fungsi Sigmoid Logistik"):


![images/TugasAplikom4Anas25030630037-188.png](images/TugasAplikom4Anas25030630037-188.png)

Penjelasan Hasil Output:
Kurva S biru meningkat mulus dari asimtot bawah y = 0 menuju asimtot atas y = 1 dengan titik belok di (0, 0.5), tepat saat kurva turunannya (merah) mencapai nilai puncak maksimum 0,25.


## 37. Gambarkan kurva "Kardioida Kompleks" (peta konformal f(z) = z^2 + z dari lingkaran satuan |z| = 1 dan lingkaran |z| = 0.7):

\>t=linspace(0,2\*pi,1000); z1=exp(I\*t); z2=0.7\*exp(I\*t); plot2d(z1^2+z1,r=2.2,color=blue,thickness=2,grid=6,title="37. Peta Konformal w = z^2 + z"); plot2d(z2^2+z2,color=red,style="--",thickness=2,\>add):


![images/TugasAplikom4Anas25030630037-189.png](images/TugasAplikom4Anas25030630037-189.png)

Penjelasan Hasil Output:
Transformasi bilangan kompleks w = z^2 + z memetakan lingkaran satuan |z| = 1 menjadi kurva kardioida biru berujung lancip di (-0.25, 0), sedangkan lingkaran dalam |z| = 0,7 dipetakan menjadi kurva oval mulus berwarna merah.


## 38. Gambarkan kurva pangkat x^x pada selang (0, 1.5] dan tandai titik minimum globalnya di x = 1/e:

\>plot2d("x^x",a=0.001,b=1.5,c=0.5,d=1.9,color=blue,thickness=2,grid=6,title="38. Grafik y = x^x"); plot2d([1/E],[(1/E)^(1/E)],\>points,style="o#",color=red,\>add):


![images/TugasAplikom4Anas25030630037-190.png](images/TugasAplikom4Anas25030630037-190.png)

Penjelasan Hasil Output:
Kurva biru turun dari nilai limit 1 saat x -&gt; 0^+ hingga mencapai titik minimum global berwarna merah di (0.3679, 0.6922), kemudian naik tajam melewati (1, 1).


## 39. Gambarkan daerah himpunan penyelesaian sistem pertidaksamaan kuadrat-linear (irisan cakram dan setengah bidang):

\>plot2d("max(x^2+y^2-4,x-1-y)",r=2.5,level=[-5;0],style="/",color=green,grid=6,title="39. Daerah Irisan Pertidaksamaan"); plot2d("x^2+y^2-4",level=0,contourcolor=blue,contourwidth=2,\>add); plot2d("x-1",color=red,thickness=2,\>add):


![images/TugasAplikom4Anas25030630037-191.png](images/TugasAplikom4Anas25030630037-191.png)

Penjelasan Hasil Output:
Wilayah terarsir hijau menunjukkan daerah di dalam lingkaran biru x^2 + y^2 = 4 yang sekaligus berada di atas garis lurus merah y = x - 1.


## 40. Gambarkan jaringan kurva tingkat (kontur ketinggian) fungsi pelana (hyperbolic paraboloid / fungsi harmonik):

\>plot2d("x^2-y^2",r=2,level=-2:0.5:2,\>hue,\>spectral,n=150,grid=6,title="40. Kurva Kontur Titik Pelana"):


![images/TugasAplikom4Anas25030630037-192.png](images/TugasAplikom4Anas25030630037-192.png)

Penjelasan Hasil Output:
Garis-garis kontur membentuk keluarga hiperbola ortogonal di keempat sektor bidang dengan dua garis asimtot diagonal y = x dan y = -x yang berpotongan tegak lurus di titik pelana (0,0).


