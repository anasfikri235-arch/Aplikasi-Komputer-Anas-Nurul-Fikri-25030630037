# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi),
*  - Limit Fungsi,
*  - Turunan Fungsi,
*  - Integral Tak Tentu,
*  - Integral Tentu dan Aplikasinya,
*  - Barisan dan Deret (kekonvergenan barisan dan deret),
*  - Contoh Penyelesaian Masalah dari Buku-Buku Kalkulus (20 Soal Berbobot).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik
(eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),
*  - Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),
*  - Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),
*  - Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).


Berikut adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Catatan: Perintah f(a) pada fungsi numerik (:=) akan menghasilkan error "Variable or function a not found" jika variabel a belum diberi nilai numerik.
Plot kurva fungsi f(x):


\>aspect(1.5); plot2d("f(x)",-3,3):


![images/TugasAplikom6Anas25030630037-001.png](images/TugasAplikom6Anas25030630037-001.png)

Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

Catatan: g(1) menghasilkan "Floating point error! Error in sqrt" karena 1^2 - 3(1) = -2 &lt; 0 (domain riil terdefinisi untuk x &lt;= 0 atau x &gt;= 3, dengan x != -1).
Plot kurva fungsi g(x):


\>plot2d("g(x)",-5,8,c=-3,d=3):


![images/TugasAplikom6Anas25030630037-002.png](images/TugasAplikom6Anas25030630037-002.png)

\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

\>function u(x) := g(f(x))


Plot kurva komposisi fungsi h(x)=f(g(x)) dan u(x)=g(f(x)) bersama-sama kurva fungsi f dan g dalam satu bidang koordinat:


\>plot2d(["f(x)","g(x)","h(x)","u(x)"],-4,6,c=-2,d=12,color=[blue,red,green,orange]):


![images/TugasAplikom6Anas25030630037-003.png](images/TugasAplikom6Anas25030630037-003.png)

\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map", fungsinya
hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasAplikom6Anas25030630037-004.png](images/TugasAplikom6Anas25030630037-004.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$30.30852448295852$$![images/TugasAplikom6Anas25030630037-007.png](images/TugasAplikom6Anas25030630037-007.png)

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/TugasAplikom6Anas25030630037-008.png](images/TugasAplikom6Anas25030630037-008.png)

# Latihan (Mendefinisikan Fungsi &amp; Fungsi Dua Variabel)

Dipilih 5 fungsi berbeda jenis dari buku Kalkulus:
1. Fungsi Polinomial: f1(x) = x^3 - 3x + 2
2. Fungsi Rasional: f2(x) = (2x - 1)/(x^2 + 1)
3. Fungsi Trigonometri: f3(x) = 2*sin(x) + cos(2x)
4. Fungsi Eksponensial: f4(x) = exp(-0.5*x)
5. Fungsi Logaritma: f5(x) = ln(x^2 + 1)


\>function f1(x) &= x^3 - 3\*x + 2;

\>function f2(x) &= (2\*x - 1)/(x^2 + 1);

\>function f3(x) &= 2\*sin(x) + cos(2\*x);

\>function f4(x) &= exp(-0.5\*x);

\>function f5(x) &= log(x^2 + 1);


Evaluasi nilai tunggal dan vektor untuk masing-masing fungsi:


\>f1(2), f1(-2:2)


    4
    [0,  4,  2,  0,  4]

\>f2(1), f2(-2:2)


    0.5
    [-1,  -1.5,  -1,  0.5,  0.6]

\>f3(pi/2), f3([0, pi/4, pi/2, pi])


    1
    [1,  1.41421,  1,  1]

\>f4(0), f4(0:4)


    1
    [1,  0.606531,  0.367879,  0.22313,  0.135335]

\>f5(0), f5(-2:2)


    0
    [1.60944,  0.693147,  0,  0.693147,  1.60944]

Definisi komposisi 2 fungsi:


\>function k12(x) &= f1(f2(x)); $'k12(x)=k12(x)


$${\it k_{12}}\left(x\right)=-\frac{3\,\left(2\,x-1\right)}{x^2+1}+  \frac{\left(2\,x-1\right)^3}{\left(x^2+1\right)^3}+2$$\>function k35(x) &= f3(f5(x)); $'k35(x)=k35(x)


$${\it k_{35}}\left(x\right)=\cos \left(2\,\log \left(x^2+1\right)  \right)+2\,\sin \log \left(x^2+1\right)$$\>function k43(x) &= f4(f3(x)); $'k43(x)=k43(x)


$${\it k_{43}}\left(x\right)=e^ {- 0.5\,\left(\cos \left(2\,x\right)+  2\,\sin x\right) }$$Grafik fungsi asli dan komposisi fungsi:


\>plot2d(["f1(x)","f2(x)","k12(x)"],-2.5,2.5,c=-5,d=6,color=[blue,red,green]):


![images/TugasAplikom6Anas25030630037-012.png](images/TugasAplikom6Anas25030630037-012.png)

\>plot2d(["f3(x)","f5(x)","k35(x)","k43(x)"],-3,3,c=-3,d=4,color=[blue,red,cyan,orange]):


![images/TugasAplikom6Anas25030630037-013.png](images/TugasAplikom6Anas25030630037-013.png)

Fungsi dua variabel:


\>function F2(x,y) := x^2\*exp(-(x^2+y^2)) + sin(x)\*cos(y)


Evaluasi nilai tunggal dan vektor pada fungsi dua variabel:


\>F2(0,0), F2(1,pi/2)


    0
    0.0311980058812

\>vx = -2:1:2; vy = -2:1:2; F2(vx, vy)


    [0.379743,  -0.319313,  0,  0.589984,  -0.377059]

Plot permukaan 3D dan kontur fungsi dua variabel:


\>plot3d("F2(x,y)",xmin=-3,xmax=3,ymin=-3,ymax=3,grid=40,\>spectral):


![images/TugasAplikom6Anas25030630037-014.png](images/TugasAplikom6Anas25030630037-014.png)

\>plot2d("F2(x,y)",xmin=-3,xmax=3,c=-1,d=1,\>contour,level=-1:0.2:1):


![images/TugasAplikom6Anas25030630037-015.png](images/TugasAplikom6Anas25030630037-015.png)

# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi
yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak
hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi
opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak terdefinisi), "ind" (tak tentu
namun terbatas), atau "infinity" (kompleks tak hingga).


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-018.png](images/TugasAplikom6Anas25030630037-018.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-020.png](images/TugasAplikom6Anas25030630037-020.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-022.png](images/TugasAplikom6Anas25030630037-022.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=  \frac{1}{24}$$Grafik limit di x=8:


\>plot2d("((x/8)^(1/3)-1)/(x-8)",0,16); plot2d(8,1/24,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-024.png](images/TugasAplikom6Anas25030630037-024.png)

\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$Grafik limit di x=0:


\>plot2d("1/(2\*x-1)",-2,2,c=-5,d=5); plot2d(0,-1,\>points,style="o#",\>add):


![images/TugasAplikom6Anas25030630037-026.png](images/TugasAplikom6Anas25030630037-026.png)

\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$Grafik limit di x=5:


\>plot2d("(x^2-3\*x-10)/(x-5)",0,10); plot2d(5,7,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-028.png](images/TugasAplikom6Anas25030630037-028.png)

\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$Grafik limit menuju tak hingga (asimtot horizontal y = 1/2):


\>plot2d(["sqrt(x^2+x)-x","0.5"],0,50,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-030.png](images/TugasAplikom6Anas25030630037-030.png)

\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$Limit untuk x menuju 1 dari kanan (plus) dan grafiknya:


\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$\>plot2d("abs(x-1)/(x-1)",-1,3,c=-2,d=2); plot2d([1,1],[-1,1],\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-033.png](images/TugasAplikom6Anas25030630037-033.png)

\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-035.png](images/TugasAplikom6Anas25030630037-035.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$Grafik limit di x=0:


\>plot2d("sin(x^3)/x",-2,2); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-037.png](images/TugasAplikom6Anas25030630037-037.png)

\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus))


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/TugasAplikom6Anas25030630037-043.png](images/TugasAplikom6Anas25030630037-043.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$Grafik limit di x=3:


\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,6); plot2d(3,6/7,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-045.png](images/TugasAplikom6Anas25030630037-045.png)

\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$Grafik limit di x=0:


\>plot2d("(1-cos(x))/x",-pi,pi); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-047.png](images/TugasAplikom6Anas25030630037-047.png)

\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x  \right| }}=-1$$Grafik limit di x=0:


\>plot2d("(x^2+abs(x))/(x^2-abs(x))",-0.5,0.5,c=-3,d=1); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-049.png](images/TugasAplikom6Anas25030630037-049.png)

\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/TugasAplikom6Anas25030630037-051.png](images/TugasAplikom6Anas25030630037-051.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$Grafik limit (1+x)^(1/x) di x=0:


\>plot2d("(1+x)^(1/x)",-0.8,3); plot2d(0,E,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-054.png](images/TugasAplikom6Anas25030630037-054.png)

\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k   }$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Grafik limit di x=2:


\>plot2d("(exp(x)-exp(2))/(x-2)",0,4); plot2d(2,E^2,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-057.png](images/TugasAplikom6Anas25030630037-057.png)

\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/TugasAplikom6Anas25030630037-060.png](images/TugasAplikom6Anas25030630037-060.png)

# Latihan (Menghitung Limit)

Dipilih 5 fungsi berbeda jenis:
1. Rasional: g1(x) = (2*x^2 - 8)/(x - 2)
2. Irasional (Bentuk Akar): g2(x) = (sqrt(x + 4) - 2)/x
3. Trigonometri: g3(x) = tan(3*x)/sin(5*x)
4. Eksponensial-Rasional: g4(x) = (3*x^2 + 5*x)/(2*x^2 - 1)
5. Hiperbolik/Eksponensial: g5(x) = (exp(2*x) - 1)/x


\>function g1(x) &= (2\*x^2 - 8)/(x - 2);

\>function g2(x) &= (sqrt(x + 4) - 2)/x;

\>function g3(x) &= tan(3\*x)/sin(5\*x);

\>function g4(x) &= (3\*x^2 + 5\*x)/(2\*x^2 - 1);

\>function g5(x) &= (exp(2\*x) - 1)/x;


Menghitung limit di titik tertentu dan di tak hingga:


\>$showev('limit(g1(x),x,2)), $showev('limit(g1(x),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{2\,x^2-8}{x-2}}=\infty $$![images/TugasAplikom6Anas25030630037-062.png](images/TugasAplikom6Anas25030630037-062.png)

\>$showev('limit(g2(x),x,0)), $showev('limit(g2(x),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x+4}-2}{x}}=0$$![images/TugasAplikom6Anas25030630037-064.png](images/TugasAplikom6Anas25030630037-064.png)

\>$showev('limit(g3(x),x,0)), $showev('limit(g3(x),x,pi/10))


$$\lim_{x\rightarrow \frac{\pi}{10}}{\frac{\tan \left(3\,x\right)}{  \sin \left(5\,x\right)}}=\tan \left(\frac{3\,\pi}{10}\right)$$![images/TugasAplikom6Anas25030630037-066.png](images/TugasAplikom6Anas25030630037-066.png)

\>$showev('limit(g4(x),x,1)), $showev('limit(g4(x),x,inf)), $showev('limit(g4(x),x,minf))


$$\lim_{x\rightarrow  -\infty }{\frac{3\,x^2+5\,x}{2\,x^2-1}}=\frac{3  }{2}$$![images/TugasAplikom6Anas25030630037-068.png](images/TugasAplikom6Anas25030630037-068.png)

![images/TugasAplikom6Anas25030630037-069.png](images/TugasAplikom6Anas25030630037-069.png)

\>$showev('limit(g5(x),x,0)), $showev('limit(g5(x),x,minf))


$$\lim_{x\rightarrow  -\infty }{\frac{e^{2\,x}-1}{x}}=0$$![images/TugasAplikom6Anas25030630037-071.png](images/TugasAplikom6Anas25030630037-071.png)

Grafik konfirmasi limit:


\>plot2d("g1(x)",0,4); plot2d(2,8,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-072.png](images/TugasAplikom6Anas25030630037-072.png)

\>plot2d("g2(x)",-3,10); plot2d(0,1/4,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-073.png](images/TugasAplikom6Anas25030630037-073.png)

\>plot2d("g3(x)",-0.25,0.25); plot2d(0,3/5,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-074.png](images/TugasAplikom6Anas25030630037-074.png)

\>plot2d(["g4(x)","3/2"],2,50,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-075.png](images/TugasAplikom6Anas25030630037-075.png)

\>plot2d("g5(x)",-3,2); plot2d(0,2,\>points,style="ow",\>add):


![images/TugasAplikom6Anas25030630037-076.png](images/TugasAplikom6Anas25030630037-076.png)

# Turunan Fungsi

Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q


$$2\,x+h$$\>$limit(q,h,0)


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n  -1}$$Penjelasan hasil limit turunan x^n:
Berdasarkan Teorema Binomial, untuk n bilangan bulat positif berlaku:
(x+h)^n = x^n + n*x^(n-1)*h + C(n,2)*x^(n-2)*h^2 + ... + h^n.
Jika dikurangi x^n lalu dibagi h, diperoleh:
((x+h)^n - x^n)/h = n*x^(n-1) + C(n,2)*x^(n-2)*h + ... + h^(n-1).
Saat h -&gt; 0, seluruh suku yang masih memuat faktor h bernilai 0, sehingga tersisa n*x^(n-1).


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos   x$$Penjelasan hasil limit turunan sin(x):
Dengan menggunakan identitas jumlah dua sudut sin(x+h) = sin(x)*cos(h) + cos(x)*sin(h), diperoleh:
(sin(x+h) - sin(x))/h = sin(x)*((cos(h) - 1)/h) + cos(x)*(sin(h)/h).
Karena lim_{h-&gt;0} (cos(h) - 1)/h = 0 dan lim_{h-&gt;0} sin(h)/h = 1, maka:
lim_{h-&gt;0} (sin(x+h) - sin(x))/h = sin(x)*(0) + cos(x)*(1) = cos(x).


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=  \frac{1}{x}$$Penjelasan hasil limit turunan log(x):
Menggunakan sifat logaritma log(x+h) - log(x) = log((x+h)/x) = log(1 + h/x):
(1/h)*log(1 + h/x) = log((1 + h/x)^(1/h)).
Misalkan u = h/x (sehingga 1/h = 1/(u*x) dan u -&gt; 0 saat h -&gt; 0), maka diperoleh:
lim_{u-&gt;0} (1/x)*log((1 + u)^(1/u)) = (1/x)*log(e) = 1/x.


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1  }{x^2}$$Limit turunan f(x) = e^x:


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Gambar kurva y = x^x untuk x &gt; 0:


\>plot2d("x^x",0.001,2.5):


![images/TugasAplikom6Anas25030630037-089.png](images/TugasAplikom6Anas25030630037-089.png)

\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}  \,\left(\log x+1\right)$$Penjelasan hasil limit turunan x^x:
Tulis f(x) = x^x = exp(x*ln(x)). Dengan menggunakan aturan rantai dan aturan perkalian:
f'(x) = exp(x*ln(x)) * d/dx(x*ln(x)) = x^x * (1*ln(x) + x*(1/x)) = x^x * (ln(x) + 1).


\>&forget(x\>0);

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=  \frac{1}{\sqrt{1-x^2}}$$Penjelasan hasil limit turunan arcsin(x):
Misalkan y = arcsin(x) dan y + k = arcsin(x + h), sehingga x = sin(y) dan x + h = sin(y + k).
Saat h -&gt; 0, k -&gt; 0. Limit menjadi:
lim_{k-&gt;0} k / (sin(y + k) - sin(y)) = 1 / (d/dy sin(y)) = 1 / cos(y).
Karena cos(y) = sqrt(1 - sin^2(y)) = sqrt(1 - x^2) untuk -pi/2 &lt; y &lt; pi/2, hasilnya adalah 1/sqrt(1 - x^2).


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=  \frac{1}{\cos ^2x}$$Penjelasan hasil limit turunan tan(x):
Menggunakan identitas tan(x+h) - tan(x) = sin(h)/(cos(x+h)*cos(x)):
lim_{h-&gt;0} (tan(x+h) - tan(x))/h = lim_{h-&gt;0} (sin(h)/h) * (1/(cos(x+h)*cos(x)))
= 1 * (1/(cos(x)*cos(x))) = 1/cos^2(x) = sec^2(x).


\>function f(x) &= sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-094.png](images/TugasAplikom6Anas25030630037-094.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Perbedaan diff dan diffc pada EMT:
- diff(f, x) menggunakan metode beda hingga (finite difference) standar dengan langkah h default yang relatif besar (sekitar 1e-5), sehingga pada fungsi berosilasi cepat galat pemotongannya lebih besar.
- diffc(f, x) menggunakan metode turunan numerik orde tinggi (ekstrapolasi/beda pusat presisi tinggi) sehingga menghasilkan nilai hampiran turunan numerik yang jauh lebih akurat mendekati nilai eksaknya (1198.72863721).


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3  \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3  \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+  7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/TugasAplikom6Anas25030630037-098.png](images/TugasAplikom6Anas25030630037-098.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x)


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2))


$$-0.2410081230863468$$![images/TugasAplikom6Anas25030630037-100.png](images/TugasAplikom6Anas25030630037-100.png)

![images/TugasAplikom6Anas25030630037-101.png](images/TugasAplikom6Anas25030630037-101.png)

![images/TugasAplikom6Anas25030630037-102.png](images/TugasAplikom6Anas25030630037-102.png)

\>xp=solve("df(x)",1,2,0)


    1.35822987384

\>df(xp), f(xp)


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-103.png](images/TugasAplikom6Anas25030630037-103.png)

# Latihan (Turunan Fungsi)

Dipilih 5 fungsi berbeda jenis:
1. Polinomial: t1(x) = x^3 - 4*x + 1
2. Rasional: t2(x) = x/(x^2 + 1)
3. Akar Kuadrat: t3(x) = sqrt(2*x + 3)
4. Trigonometri: t4(x) = cos(2*x)
5. Eksponensial-Polinomial: t5(x) = x*exp(-x)


\>function t1(x) &= x^3 - 4\*x + 1;

\>function t2(x) &= x/(x^2 + 1);

\>function t3(x) &= sqrt(2\*x + 3);

\>function t4(x) &= cos(2\*x);

\>function t5(x) &= x\*exp(-x);


1. Turunan t1(x) = x^3 - 4x + 1 (definisi limit, diff, langkah manual Maxima, grafik):


\>$showev('limit((t1(x+h)-t1(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-4\,\left(x+h  \right)+4\,x}{h}}=3\,x^2-4$$\>function dt1(x) &= diff(t1(x),x); $'dt1(x)=dt1(x)


$${\it dt_1}\left(x\right)=3\,x^2-4$$\>p1 &= expand(t1(x+h)-t1(x)); q1 &= ratsimp(p1/h); $q1, $limit(q1,h,0)


$$3\,x^2-4$$![images/TugasAplikom6Anas25030630037-107.png](images/TugasAplikom6Anas25030630037-107.png)

\>plot2d(["t1(x)","dt1(x)"],-3,3,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-108.png](images/TugasAplikom6Anas25030630037-108.png)

2. Turunan t2(x) = x/(x^2 + 1):


\>$showev('limit((t2(x+h)-t2(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{x+h}{\left(x+h\right)^2+1}-\frac{  x}{x^2+1}}{h}}=\frac{1-x^2}{x^4+2\,x^2+1}$$\>function dt2(x) &= diff(t2(x),x); $'dt2(x)=dt2(x)


$${\it dt_2}\left(x\right)=\frac{1}{x^2+1}-\frac{2\,x^2}{\left(x^2+1  \right)^2}$$\>q2 &= ratsimp((t2(x+h)-t2(x))/h); $q2, $limit(q2,h,0)


$$\frac{1-x^2}{x^4+2\,x^2+1}$$![images/TugasAplikom6Anas25030630037-112.png](images/TugasAplikom6Anas25030630037-112.png)

\>plot2d(["t2(x)","dt2(x)"],-4,4,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-113.png](images/TugasAplikom6Anas25030630037-113.png)

3. Turunan t3(x) = sqrt(2x + 3):


\>&assume(2\*x+3\>0); $showev('limit((t3(x+h)-t3(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sqrt{2\,\left(x+h\right)+3}-\sqrt{2\,x  +3}}{h}}=\frac{1}{\sqrt{2\,x+3}}$$\>function dt3(x) &= diff(t3(x),x); $'dt3(x)=dt3(x)


$${\it dt_3}\left(x\right)=\frac{1}{\sqrt{2\,x+3}}$$Langkah manual dengan merasionalkan pembilang:


\>q3 &= ratsimp(((t3(x+h)-t3(x))\*(t3(x+h)+t3(x)))/(h\*(t3(x+h)+t3(x)))); $q3, $limit(q3,h,0)


$$\frac{1}{\sqrt{2\,x+3}}$$![images/TugasAplikom6Anas25030630037-117.png](images/TugasAplikom6Anas25030630037-117.png)

\>&forget(2\*x+3\>0);

\>plot2d(["t3(x)","dt3(x)"],-1.4,6,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-118.png](images/TugasAplikom6Anas25030630037-118.png)

4. Turunan t4(x) = cos(2x):


\>$showev('limit((t4(x+h)-t4(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\cos \left(2\,\left(x+h\right)\right)-  \cos \left(2\,x\right)}{h}}=-4\,\cos x\,\sin x$$\>function dt4(x) &= diff(t4(x),x); $'dt4(x)=dt4(x)


$${\it dt_4}\left(x\right)=-2\,\sin \left(2\,x\right)$$\>q4 &= trigexpand(t4(x+h)-t4(x))/h; $q4, $limit(q4,h,0)


$$-4\,\cos x\,\sin x$$![images/TugasAplikom6Anas25030630037-122.png](images/TugasAplikom6Anas25030630037-122.png)

\>plot2d(["t4(x)","dt4(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-123.png](images/TugasAplikom6Anas25030630037-123.png)

5. Turunan t5(x) = x*exp(-x):


\>$showev('limit((t5(x+h)-t5(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)\,e^{-x-h}-x\,e^ {- x }  }{h}}=\left(1-x\right)\,e^ {- x }$$\>function dt5(x) &= diff(t5(x),x); $'dt5(x)=dt5(x)


$${\it dt_5}\left(x\right)=e^ {- x }-x\,e^ {- x }$$\>q5 &= expand((t5(x+h)-t5(x))/h); $q5, $limit(q5,h,0)


$$\left(1-x\right)\,e^ {- x }$$![images/TugasAplikom6Anas25030630037-127.png](images/TugasAplikom6Anas25030630037-127.png)

\>plot2d(["t5(x)","dt5(x)"],-1,5,color=[blue,red]):


![images/TugasAplikom6Anas25030630037-128.png](images/TugasAplikom6Anas25030630037-128.png)

# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu.


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/TugasAplikom6Anas25030630037-134.png](images/TugasAplikom6Anas25030630037-134.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7  }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(  2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-  \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{  105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{  \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1  \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{  \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x  \right)}{2}$$\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasAplikom6Anas25030630037-143.png](images/TugasAplikom6Anas25030630037-143.png)

\>t &= makelist(a,a,0,pi-0.1,0.1);

\>fx &= makelist(f(t[i]+0.1),i,1,length(t));

\>0.1\*sum(f(x+0.1))


    0.836219610253

\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Pembuktian integral Gaussian int_0^inf e^(-x^2) dx = sqrt(pi)/2:
Misalkan I = int_0^inf e^(-x^2) dx. Maka:
I^2 = (int_0^inf e^(-x^2) dx)(int_0^inf e^(-y^2) dy) = int_0^inf int_0^inf e^(-(x^2+y^2)) dx dy.
Ubah ke koordinat kutub x = r*cos(theta), y = r*sin(theta), dx dy = r dr d(theta) untuk 0 &lt;= r &lt; inf dan 0 &lt;= theta &lt;= pi/2:
I^2 = int_0^(pi/2) int_0^inf r*e^(-r^2) dr d(theta) = (pi/2) * [-1/2 * e^(-r^2)]_0^inf = (pi/2)*(1/2) = pi/4.
Karena e^(-x^2) &gt; 0, maka I = sqrt(pi/4) = sqrt(pi)/2.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/TugasAplikom6Anas25030630037-146.png](images/TugasAplikom6Anas25030630037-146.png)

\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate("sin(3\*x^5+7)^2",0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1))


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); xv=linspace(0,b,200); xi=flipx(xv); ...  
\>   plot2d(xv|xi,xv^3-xv|-xi^2,\>filled,style="|",fillcolor=1,\>add):


![images/TugasAplikom6Anas25030630037-148.png](images/TugasAplikom6Anas25030630037-148.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1)


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b)


    0.0758191713542

\>&kill(a)


    
                                     done
    

\>a &= solve((-x^2)-(x^3-x),x); $a


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0   \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2))


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3  }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=  0.07581917135421037$$## Panjang Kurva

\>&kill(x,t,a,r,ds,df,S)


    
                                     done
    

\>tv=linspace(0,2pi,1000); rv=1+sin(3\*tv)/2; plot2d(rv\*cos(tv),rv\*sin(tv),\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom6Anas25030630037-152.png](images/TugasAplikom6Anas25030630037-152.png)

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(t\right)=\frac{\sin \left(3\,t\right)}{2}+1$$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=\cos t\,\left(\frac{\sin \left(3\,t\right)}{  2}+1\right)$$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=\sin t\,\left(\frac{\sin \left(3\,t\right)}{  2}+1\right)$$\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\frac{\sqrt{4\,\cos \left(6\,t\right)+4\,  \sin \left(3\,t\right)+9}}{2}$$\>$integrate(ds(u),u,0,2\*%pi)


$$\frac{\int_{0}^{2\,\pi}{\sqrt{4\,\cos \left(6\,u\right)+4\,\sin   \left(3\,u\right)+9}\;du}}{2}$$\>function dsnum(t) := sqrt((1+sin(3\*t)/2)^2 + (3\*cos(3\*t)/2)^2)

\>integrate("dsnum(x)",0,2\*pi)


    9.0749467823

Spiral Logaritmik


\>&kill(a,t,fx,fy,df,S)


    
                                     done
    

\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/TugasAplikom6Anas25030630037-158.png](images/TugasAplikom6Anas25030630037-158.png)

\>&kill(a,t)


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=e^{a\,t}\,\cos t$$\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=e^{a\,t}\,\sin t$$\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


$${\it df}\left(t\right)=\sqrt{a^2+1}\,e^{a\,t}$$\>&assume(a\>0);

\>S &= integrate(df(t),t,0,2\*%pi); $S


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>&forget(a\>0);

\>$S with a=0.1, $float(%)


$$8.788174916364643$$![images/TugasAplikom6Anas25030630037-164.png](images/TugasAplikom6Anas25030630037-164.png)

Soal: Menunjukkan keliling lingkaran jari-jari r adalah K = 2*pi*r:


\>&kill(r,t)


    
                                     done
    

\>&assume(r\>0);

\>fxling &= r\*cos(t); fyling &= r\*sin(t);

\>dsling &= trigsimp(sqrt(diff(fxling,t)^2 + diff(fyling,t)^2));

\>$showev('integrate(dsling,t,0,2\*%pi))


$$2\,\pi\,r=2\,\pi\,r$$\>&forget(r\>0);


Panjang parabola:


\>plot2d("x^2",xmin=-1,xmax=1):


![images/TugasAplikom6Anas25030630037-166.png](images/TugasAplikom6Anas25030630037-166.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5  }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>xp=-1:0.2:1; yp=xp^2; plot2d(xp,yp); plot2d(xp,yp,points=1,style="o#",add=1):


![images/TugasAplikom6Anas25030630037-169.png](images/TugasAplikom6Anas25030630037-169.png)

\>i=1:cols(xp)-1; sum(sqrt((xp[i+1]-xp[i])^2+(yp[i+1]-yp[i])^2))


    2.95191957027

## Koordinat Kartesius

\>&kill(x,y,z,f,ds,fx,fy,sol)


    
                                     done
    

\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/TugasAplikom6Anas25030630037-171.png](images/TugasAplikom6Anas25030630037-171.png)

\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/TugasAplikom6Anas25030630037-172.png](images/TugasAplikom6Anas25030630037-172.png)

\>$z with y=l\*x, sol &= solve(%,x); $sol


$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$![images/TugasAplikom6Anas25030630037-174.png](images/TugasAplikom6Anas25030630037-174.png)

\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/TugasAplikom6Anas25030630037-176.png](images/TugasAplikom6Anas25030630037-176.png)

\>function dskart(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'dskart(l)=dskart(l)


$${\it dskart}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l  ^3+36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(dskart(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}  }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$\>2\*integrate("dskart(x)",0,1)


    4.91748872168

\>2\*romberg(&dskart(x),0,1)


    4.91748872168

\>function panjangkurva(fx,fy,a,b) ...


    dsu=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(dsu,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1)


    2.95788571509

\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1)


    4.91748872168

\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/TugasAplikom6Anas25030630037-179.png](images/TugasAplikom6Anas25030630037-179.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

\>&kill(x,fx,fy)


    
                                     done
    

\>function dspar(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= dspar(x\*cos(x),x\*sin(x)); $sol


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)  ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{  2}$$![images/TugasAplikom6Anas25030630037-182.png](images/TugasAplikom6Anas25030630037-182.png)

    21.2562941482

\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/TugasAplikom6Anas25030630037-183.png](images/TugasAplikom6Anas25030630037-183.png)

\>sol &= radcan(dspar(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%)


$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=  2.337835372767141$$![images/TugasAplikom6Anas25030630037-186.png](images/TugasAplikom6Anas25030630037-186.png)

## Sikloid

\>&kill(x,y,r,t,u,ds)


    
                                     done
    

\>x &= r\*(t-sin(t))


    
                                r (t - sin(t))
    

\>y &= r\*(1-cos(t))


    
                                r (1 - cos(t))
    

\>function xsik(u) &= r\*(u-sin(u));

\>function ysik(u) &= r\*(1-cos(u));

\>aspect(1);

\>plot2d("xsik(x)","ysik(x)",xmin=0,xmax=4\*pi,square=1):


    Wrong argument.
    Cannot use a string here.
    
    xsik:
        useglobal; return r*(u-sin(u)) 
    Error in expression: xsik(x)
    adaptiveeval:
        sx=f$(t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

\>ds &= radcan(sqrt(diff(xsik(u),u)^2+diff(ysik(u),u)^2)); $ds=trigsimp(ds)


$$r\,\sqrt{\sin ^2u+\cos ^2u-2\,\cos u+1}=r\,\sqrt{2-2\,\cos u}$$\>ds &= trigsimp(ds); $ds


$$r\,\sqrt{2-2\,\cos u}$$\>$showev('integrate(ds,u,0,2\*pi))


$$r\,\int_{0}^{2\,\pi}{\sqrt{2-2\,\cos u}\;du}=8\,r$$\>integrate(mxm("ds"),0,2\*pi)


    Function u needs at least one argument!
    Use: u (x) 
    Error in expression: r*sqrt(2-2*cos(u))
     %mapexpression1:
        return expr(x,args());
    Error in map.
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>romberg(mxm("ds"),0,2\*pi)


    Function u needs at least one argument!
    Use: u (x) 
    Error in expression: r*sqrt(2-2*cos(u))
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    Try "trace errors" to inspect local variables after errors.
    romberg:
        y=%evalexpression(f$,linspace(a,b,m),maps;args());

## Kurvatur (Kelengkungan) Kurva

\>&kill(x,y,r,t,s,a,b,c,f,k,F)


    
                                     done
    

\>fx &= r\*cos(t); fy &= r\*sin(t);

\>&assume(t\>0,r\>0);

\>s &= integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s


    
                                     r t
    

\>fx2 &= r\*cos(s/r); fy2 &= r\*sin(s/r);

\>k &= trigsimp(sqrt(diff(fx2,s,2)^2+diff(fy2,s,2)^2)); $k


    Maxima said:
    diff: second argument must be a variable; found r*t
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... = trigsimp(sqrt(diff(fx2,s,2)^2+diff(fy2,s,2)^2)); $k ...
                                                         ^

\>&forget(t\>0,r\>0);


Penurunan rumus kurvatur dalam koordinat kutub:
Diketahui x = r(theta)*cos(theta) dan y = r(theta)*sin(theta).
Maka:
x' = r'*cos(theta) - r*sin(theta)
y' = r'*sin(theta) + r*cos(theta)
x'' = (r'' - r)*cos(theta) - 2*r'*sin(theta)
y'' = (r'' - r)*sin(theta) + 2*r'*cos(theta)
Sehingga diperoleh:
x'^2 + y'^2 = r^2 + r'^2
x'*y'' - x''*y' = r^2 + 2*(r')^2 - r*r''
Substitusi ke kappa = (x'*y'' - x''*y')/(x'^2 + y'^2)^(3/2) menghasilkan:
kappa(theta) = (r^2 + 2*(r')^2 - r*r'') / (r^2 + (r')^2)^(3/2).


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$y=a\,x^2+b\,x+c$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)  ^{\frac{3}{2}}}$$\>function f(x) &= x^2+x+1; $y=f(x)


$$y=x^2+x+1$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x)


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{  \frac{3}{2}}}$$\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasAplikom6Anas25030630037-194.png](images/TugasAplikom6Anas25030630037-194.png)

Penurunan rumus kurvatur fungsi implisit F(x,y) = 0:
Turunkan F(x,y)=0 terhadap x: F_x + F_y * y' = 0  =&gt;  y' = -F_x / F_y.
Turunkan sekali lagi terhadap x:
F_xx + 2*F_xy*y' + F_yy*(y')^2 + F_y*y'' = 0.
Substitusi y' = -F_x/F_y menghasilkan:
y'' = -(F_y^2 * F_xx - 2*F_x*F_y*F_xy + F_x^2 * F_yy) / F_y^3.
Substitusikan y' dan y'' ke kappa = |y''| / (1 + (y')^2)^(3/2):
kappa = |F_y^2 * F_xx - 2*F_x*F_y*F_xy + F_x^2 * F_yy| / (F_x^2 + F_y^2)^(3/2).


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+a\,x^2+b\,x+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)


    
                                  2 a x + b
    
    
                                     2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x)


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)  ^{\frac{3}{2}}}$$# Latihan (Integral, Aplikasi Integral Tentu, dan Kurvatur)

1. Lima fungsi berbeda jenis beserta antiturunan, integral tentu, dan grafik daerah integrasinya:
   - Polinomial: h1(x) = 3*x^2 - 2*x + 1 pada [0, 2]
   - Trigonometri: h2(x) = cos(x) + sin(2*x) pada [0, pi/2]
   - Eksponensial: h3(x) = x*exp(x) pada [0, 1]
   - Rasional: h4(x) = 1/(x^2 + 4) pada [0, 2]
   - Akar: h5(x) = x*sqrt(x^2 + 1) pada [0, sqrt(3)]


\>function h1(x) &= 3\*x^2 - 2\*x + 1;

\>function h2(x) &= cos(x) + sin(2\*x);

\>function h3(x) &= x\*exp(x);

\>function h4(x) &= 1/(x^2 + 4);

\>function h5(x) &= x\*sqrt(x^2 + 1);

\>$showev('integrate(h1(x),x)), $showev('integrate(h1(x),x,0,2))


$$\int_{0}^{2}{3\,x^2-2\,x+1\;dx}=6$$![images/TugasAplikom6Anas25030630037-198.png](images/TugasAplikom6Anas25030630037-198.png)

\>$showev('integrate(h2(x),x)), $showev('integrate(h2(x),x,0,pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\sin \left(2\,x\right)+\cos x\;dx}=2$$![images/TugasAplikom6Anas25030630037-200.png](images/TugasAplikom6Anas25030630037-200.png)

\>$showev('integrate(h3(x),x)), $showev('integrate(h3(x),x,0,1))


$$\int_{0}^{1}{x\,e^{x}\;dx}=1$$![images/TugasAplikom6Anas25030630037-202.png](images/TugasAplikom6Anas25030630037-202.png)

\>$showev('integrate(h4(x),x)), $showev('integrate(h4(x),x,0,2))


$$\int_{0}^{2}{\frac{1}{x^2+4}\;dx}=\frac{\pi}{8}$$![images/TugasAplikom6Anas25030630037-204.png](images/TugasAplikom6Anas25030630037-204.png)

\>$showev('integrate(h5(x),x)), $showev('integrate(h5(x),x,0,sqrt(3)))


$$\int_{0}^{\sqrt{3}}{x\,\sqrt{x^2+1}\;dx}=\frac{7}{3}$$![images/TugasAplikom6Anas25030630037-206.png](images/TugasAplikom6Anas25030630037-206.png)

Grafik daerah integrasi untuk h1(x) pada [0, 2] dan h2(x) pada [0, pi/2]:


\>plot2d("h1(x)",-0.5,2.5); plot2d("h1(x)",0,2,\>filled,style="/",fillcolor=cyan,\>add):


![images/TugasAplikom6Anas25030630037-207.png](images/TugasAplikom6Anas25030630037-207.png)

\>plot2d("h2(x)",-0.5,2.5); plot2d("h2(x)",0,pi/2,\>filled,style="/",fillcolor=green,\>add):


![images/TugasAplikom6Anas25030630037-208.png](images/TugasAplikom6Anas25030630037-208.png)

2. Tiga fungsi yang tidak memiliki antiturunan elementer (dihitung secara numerik):
   - u1(x) = sin(x)/x pada [0, pi]
   - u2(x) = exp(x^2) pada [0, 1]
   - u3(x) = sqrt(1 + x^3) pada [0, 2]


\>function u1(x) &= sin(x)/x;

\>function u2(x) &= exp(x^2);

\>function u3(x) &= sqrt(1 + x^3);

\>$showev('integrate(u1(x),x,0,pi)), integrate("sin(x)/x",0,pi)


$$\int_{0}^{\pi}{\frac{\sin x}{x}\;dx}=\int_{0}^{\pi}{\frac{\sin x}{x  }\;dx}$$    1.85193705198

\>$showev('integrate(u2(x),x,0,1)), integrate("exp(x^2)",0,1)


$$\int_{0}^{1}{e^{x^2}\;dx}=-\frac{\sqrt{\pi}\,i\,\mathrm{erf}\left(i  \right)}{2}$$    1.46265174591

\>$showev('integrate(u3(x),x,0,2)), integrate("sqrt(1+x^3)",0,2)


$$\int_{0}^{2}{\sqrt{x^3+1}\;dx}=\int_{0}^{2}{\sqrt{x^3+1}\;dx}$$    3.2413092632

\>plot2d("u3(x)",-0.5,2.5); plot2d("u3(x)",0,2,\>filled,style="|",fillcolor=yellow,\>add):


![images/TugasAplikom6Anas25030630037-212.png](images/TugasAplikom6Anas25030630037-212.png)

3. Luas daerah yang dibatasi oleh dua kurva: y = 4 - x^2 dan y = x^2 - 2x
Titik potong: 4 - x^2 = x^2 - 2x  &lt;=&gt;  2x^2 - 2x - 4 = 0  &lt;=&gt;  x = -1 dan x = 2.


\>$solve(4 - x^2 = x^2 - 2\*x, x)


$$\left[ x=2 , x=-1 \right] $$\>$showev('integrate((4 - x^2) - (x^2 - 2\*x), x, -1, 2))


$$\int_{-1}^{2}{-2\,x^2+2\,x+4\;dx}=9$$\>xlu = linspace(-1,2,200); xilu = flipx(xlu);

\>plot2d("4-x^2",-2,3,color=blue); plot2d("x^2-2\*x",\>add,color=red); ...  
\>   plot2d(xlu|xilu, (4-xlu^2)|(xilu^2-2\*xilu), \>filled, style="/", fillcolor=cyan, \>add):


![images/TugasAplikom6Anas25030630037-215.png](images/TugasAplikom6Anas25030630037-215.png)

4. Volume benda putar kurva y = sqrt(x) pada [0, 4] diputar mengelilingi sumbu x:


\>$showev('integrate(%pi\*(sqrt(x))^2, x, 0, 4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$Plot kurva y = sqrt(x) dan permukaan 3D benda putarnya:


\>plot2d("sqrt(x)",0,4,c=-2.5,d=2.5); plot2d("-sqrt(x)",0,4,\>add,color=blue):


![images/TugasAplikom6Anas25030630037-217.png](images/TugasAplikom6Anas25030630037-217.png)

\>plot3d("x","y\*cos(z)","y\*sin(z)",xmin=0,xmax=4,ymin=0,ymax=2,zmin=0,zmax=2\*pi,\>parametric,grid=[20,30]):


    Argument parametric not in parameter list of function plot3d.
    
    Parameters:
    x, y, z, xmin, xmax, ymin, ymax, n, a, b, c, d, r, scale,  ..
    fscale, frame, angle, height, zoom, distance, view, center,  ..
    cx, cy, cz, xlabel, ylabel, zlabel, sframe, grid, polar,  ..
    sliced, disconnect, hue, light, amb, max, spectral, xhue,  ..
    yhue, zhue, hues, color, framecolor, transparent, anaglyph,  ..
    user, duser, wire, wirecolor, points, style, lines, contour,  ..
    rotate, title, bar, own, level, dl, nc, values, contourcolor,  ..
    contourwidth, implicit, zmin, zmax, maps, insimg, limits,  ..
    add, cp, cpcolor, cplevel, cpdelta, levels, niveau, linewidth,  ..
    fillcolor, fullwindow, zscale, zlim
    
    Error in:
    ... ymax=2,zmin=0,zmax=2*pi,&gt;parametric,grid=[20,30]): ...
                                                         ^

5. Panjang kurva Kartesius dan Koordinat Kutub:
a) Kurva Kartesius: y = (2/3)*(x^2 + 1)^(3/2) pada [0, 3]


\>function yp(x) &= (2/3)\*(x^2 + 1)^(3/2);

\>dsp &= radcan(sqrt(1 + diff(yp(x),x)^2)); $dsp


$$2\,x^2+1$$\>$showev('integrate(dsp, x, 0, 3))


$$\int_{0}^{3}{2\,x^2+1\;dx}=21$$\>plot2d("yp(x)",0,3):


![images/TugasAplikom6Anas25030630037-220.png](images/TugasAplikom6Anas25030630037-220.png)

b) Kurva Koordinat Kutub (Kardioida): r(t) = 1 + cos(t) untuk 0 &lt;= t &lt;= 2*pi


\>function rk(t) &= 1 + cos(t);

\>xk(t) &= rk(t)\*cos(t); yk(t) &= rk(t)\*sin(t);


    Function xk not found.
    Try list ... to find functions!
    Error in:
    xk(t) &amp;= rk(t)*cos(t); yk(t) &amp;= rk(t)*sin(t); ...
         ^

\>dsk &= trigsimp(sqrt(diff(xk(t),t)^2 + diff(yk(t),t)^2)); $dsk


$$\sqrt{\left(\frac{d}{d\,t}\,{\it yk}\left(t\right)\right)^2+\left(  \frac{d}{d\,t}\,{\it xk}\left(t\right)\right)^2}$$\>$showev('integrate(dsk, t, 0, 2\*%pi))


$$\int_{0}^{2\,\pi}{\sqrt{\left(\frac{d}{d\,t}\,{\it yk}\left(t  \right)\right)^2+\left(\frac{d}{d\,t}\,{\it xk}\left(t\right)\right)  ^2}\;dt}=\int_{0}^{2\,\pi}{\sqrt{\left(\frac{d}{d\,t}\,{\it yk}  \left(t\right)\right)^2+\left(\frac{d}{d\,t}\,{\it xk}\left(t\right)  \right)^2}\;dt}$$\>tk = linspace(0,2\*pi,400); plot2d((1+cos(tk))\*cos(tk),(1+cos(tk))\*sin(tk),square=1):


![images/TugasAplikom6Anas25030630037-223.png](images/TugasAplikom6Anas25030630037-223.png)

6. Kurvatur dalam 4 representasi untuk kurva Kubik Sederhana y = x^3 (di sekitar titik (1,1)):
a) Kartesius: y = x^3


\>function fkkart(x) &= x^3;

\>function kapkart(x) &= diff(fkkart(x),x,2)/(1 + diff(fkkart(x),x)^2)^(3/2); $'kapkart(x)=kapkart(x)


$${\it kapkart}\left(x\right)=\frac{6\,x}{\left(9\,x^4+1\right)^{  \frac{3}{2}}}$$\>float(kapkart(1))


    Function float not found.
    Try list ... to find functions!
    Error in:
    float(kapkart(1)) ...
                     ^

b) Parametrik: x(t) = t, y(t) = t^3


\>xpt &= t; ypt &= t^3;

\>function kappar(t) &= (diff(xpt,t)\*diff(ypt,t,2) - diff(xpt,t,2)\*diff(ypt,t))/(diff(xpt,t)^2 + diff(ypt,t)^2)^(3/2);

\>$'kappar(t)=kappar(t)


$${\it kappar}\left(t\right)=\frac{6\,t}{\left(9\,t^4+1\right)^{  \frac{3}{2}}}$$\>float(kappar(1))


    Function float not found.
    Try list ... to find functions!
    Error in:
    float(kappar(1)) ...
                    ^

c) Implisit: F(x,y) = x^3 - y = 0


\>function Fimp(x,y) &= x^3 - y;

\>Fxi &= diff(Fimp(x,y),x); Fxxi &= diff(Fimp(x,y),x,2);

\>Fyi &= diff(Fimp(x,y),y); Fxyi &= diff(diff(Fimp(x,y),x),y); Fyyi &= diff(Fimp(x,y),y,2);

\>function kapimp(x) &= (Fyi^2\*Fxxi - 2\*Fxi\*Fyi\*Fxyi + Fxi^2\*Fyyi)/(Fxi^2 + Fyi^2)^(3/2);

\>$'kapimp(x)=kapimp(x)


$${\it kapimp}\left(x\right)=\frac{6\,x}{\left(9\,x^4+1\right)^{  \frac{3}{2}}}$$\>float(kapimp(1))


    Function float not found.
    Try list ... to find functions!
    Error in:
    float(kapimp(1)) ...
                    ^

d) Koordinat Kutub: r*sin(theta) = (r*cos(theta))^3  =&gt;  r(theta) = sqrt(sin(theta)/cos^3(theta))
Di titik (1,1), theta = pi/4 dan r = sqrt(2):


\>&assume(cos(th)\>0, sin(th)\>0);

\>function rpol(th) &= sqrt(sin(th)/cos(th)^3);

\>function kappol(th) &= trigsimp((rpol(th)^2 + 2\*diff(rpol(th),th)^2 - rpol(th)\*diff(rpol(th),th,2))/(rpol(th)^2 + diff(rpol(th),th)^2)^(3/2));

\>float(kappol(pi/4)) // hasilnya identik: 0.18973665961


    Function float not found.
    Try list ... to find functions!
    Error in:
    float(kappol(pi/4)) // hasilnya identik: 0.18973665961 ...
                       ^

\>&forget(cos(th)\>0, sin(th)\>0);


Grafik kurva y = x^3, kurva kurvatur kap(x), jari-jari kelengkungan 1/kap(x), dan lingkaran oskulasi di titik (1,1):


\>Rosk = float(1/kapkart(1)); xcosk = -4; ycosk = 8/3;


    Function float not found.
    Try list ... to find functions!
    Error in:
    Rosk = float(1/kapkart(1)); xcosk = -4; ycosk = 8/3; ...
                              ^

\>plot2d(["x^3","kapkart(x)"],-6,3,c=-6,d=10,color=[blue,red]); ...  
\>   plot2d("1/kapkart(x)",0.3,2,color=green,\>add); ...  
\>   plot2d("xcosk + Rosk\*cos(x)","ycosk + Rosk\*sin(x)",xmin=0,xmax=2\*pi,\>add,color=blue):


    Variable Rosk not found!
    Use global variables or parameters for string evaluation.
    Error in expression: xcosk + Rosk*cos(x)
    adaptiveeval:
        sx=f$(t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

# Barisan dan Deret

\>1:10


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/TugasAplikom6Anas25030630037-227.png](images/TugasAplikom6Anas25030630037-227.png)

\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10]


$$\left[ A=2500.0 \right] $$![images/TugasAplikom6Anas25030630037-229.png](images/TugasAplikom6Anas25030630037-229.png)

\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasAplikom6Anas25030630037-231.png](images/TugasAplikom6Anas25030630037-231.png)

\>xv=ones(500); for k=3 to 500; xv[k]=xv[k-1]+xv[k-2]; end;

\>sequence("sum(xv)",1,10)


    [1,  3.65014740724e+104,  3.65014740724e+104,  3.65014740724e+104,
    3.65014740724e+104,  3.65014740724e+104,  3.65014740724e+104,
    3.65014740724e+104,  3.65014740724e+104,  3.65014740724e+104]

\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

\>function g(n) := 1+I/sqrt(n)

\>zspiral=sequence("g(n-1)\*x[n-1]",1,17); plot2d(zspiral,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/TugasAplikom6Anas25030630037-232.png](images/TugasAplikom6Anas25030630037-232.png)

\>for i=1:cols(zspiral); plot2d([0,zspiral[i]],\>add); end:


![images/TugasAplikom6Anas25030630037-233.png](images/TugasAplikom6Anas25030630037-233.png)

\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
\>vspiral=iterate("gstep",[1;0],16); plot2d(vspiral[1],vspiral[2],r=3.5,\>points):


![images/TugasAplikom6Anas25030630037-234.png](images/TugasAplikom6Anas25030630037-234.png)

# Kekonvergenan

\>iterate("cos(x)",1)


    0.739085133216

\>hasil := iterate("cos(x)",~1,2~)


    ~0.739085133211,0.7390851332133~

\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

\>function f(x) := (x+2/x)/2

\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

\>function s(x) := ieval("(x+2/x)/2",x,10)

\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]

\>iterate("g",[1;5])


          2.60401 
          2.60401 

\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang Ditulis Langsung

\>x0=2; repeat x0=(x0+2/x0)/2; until x0^2~=2; end; x0,


    1.41421356237

\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/TugasAplikom6Anas25030630037-235.png](images/TugasAplikom6Anas25030630037-235.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   xvec=[1;1]; repeat xnew=A.xvec-b; until all(xnew~=xvec); xvec=xnew; end; ...  
\>   xvec,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
\>hiter("(x+2/x)/2",2)


    5

\>xgrid=1.5:0.1:10; hasil=hiter("(x+2/x)/2",xgrid); ...  
\>     plot2d(xgrid,hasil):


![images/TugasAplikom6Anas25030630037-236.png](images/TugasAplikom6Anas25030630037-236.png)

\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>xgrid[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
\>r=1.5; xgrid=linspace(-r,r,501); Z=xgrid+I\*xgrid'; W=iterasi(newton,Z);

\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


![images/TugasAplikom6Anas25030630037-238.png](images/TugasAplikom6Anas25030630037-238.png)

# Iterasi Simbolik

\>&kill(x,y,r,t,a,b,c,k,n)


    
                                     done
    

\>&powerdisp:true


    
                                     true
    

\>t1 &= taylor(exp(x),x,0,1);

\>t2 &= taylor(exp(x),x,0,2);

\>t3 &= taylor(exp(x),x,0,3);

\>plot2d(["exp(x)",&t1,&t2,&t3],0,3,color=[1,2,3,4]):


![images/TugasAplikom6Anas25030630037-239.png](images/TugasAplikom6Anas25030630037-239.png)

\>$sum(sin(k\*x)/k,k,1,5)


$$\sin x+\frac{\sin \left(2\,x\right)}{2}+\frac{\sin \left(3\,x  \right)}{3}+\frac{\sin \left(4\,x\right)}{4}+\frac{\sin \left(5\,x  \right)}{5}$$\>plot2d(mxm("sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20)"),0,2\*pi):


![images/TugasAplikom6Anas25030630037-241.png](images/TugasAplikom6Anas25030630037-241.png)

\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasAplikom6Anas25030630037-242.png](images/TugasAplikom6Anas25030630037-242.png)

# Tabel Fungsi dan Jumlah Deret Tak Hingga

\>&kill(x,y,r,t,a,b,c,k,n)


    
                                     done
    

\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/TugasAplikom6Anas25030630037-243.png](images/TugasAplikom6Anas25030630037-243.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true))


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>&load(simplify\_sum);

\>$'sum(1/(3^k+k), k, 0, inf) = simplify\_sum(sum(1/(3^k+k), k, 0, inf))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{  1}{k+3^{k}}}$$\>sum(1./(3.^(0:50) + (0:50)))


    1.3920841325

\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true)


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = simplify\_sum(sum((-1)^(k-1)/k, k, 1, inf))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=\log 2$$\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = simplify\_sum(sum((-1)^k/(2\*k-1), k, 1, inf))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\frac{-  \frac{\pi}{2}+3\,\log 2}{4}-\frac{\frac{\pi}{2}+3\,\log 2}{4}$$\>$'sum(1/n!, n, 0, inf) = simplify\_sum(sum(1/n!, n, 0, inf))


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}=e$$\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$\>$'sum(x^k/k!,k,0,inf) = simplify\_sum(sum(x^k/k!,k,0,inf))


$$\sum_{k=0}^{\infty }{\frac{x^{k}}{k!}}=e^{x}$$\>$limit(simplify\_sum(sum(x^k/k!,k,0,n)),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$\>$'limit(d(n),n,inf) = limit(ev(d(n),simpsum=true),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=2}^{n}{\frac{1}{-k+k^2}}}=  \lim_{n\rightarrow \infty }{\sum_{k=2}^{n}{\frac{1}{-k+k^2}}}$$# Deret Taylor

\>&kill(x,y,r,t,a,b,c,k,n)


    
                                     done
    

\>$'e^x =taylor(exp(x),x,0,10)


$$e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120  }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{  362880}+\frac{x^{10}}{3628800}$$\>$'log(x)=taylor(log(x),x,1,10)


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{  3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-  \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{  \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1  +x\right)^{10}}{10}+x$$\>$'sin(x)=taylor(sin(x),x,0,11)


$$\sin x=x-\frac{x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040}+\frac{x^9}{  362880}-\frac{x^{11}}{39916800}$$\>$'cos(x)=taylor(cos(x),x,0,10)


$$\cos x=1-\frac{x^2}{2}+\frac{x^4}{24}-\frac{x^6}{720}+\frac{x^8}{  40320}-\frac{x^{10}}{3628800}$$# Contoh Penyelesaian Masalah dari Buku-Buku Kalkulus 

## 1. Limit trigonometri tak tentu: latex: \lim_{x \to 0}

\frac{\tan(x) - \sin(x)}{x^3}


\>&kill(x,y,r,t,a,b,c,k,n)


    
                                     done
    

\>$showev('limit((tan(x) - sin(x))/x^3, x, 0))


$$\lim_{x\rightarrow 0}{\frac{-\sin x+\tan x}{x^3}}=\frac{1}{2}$$\>plot2d("(tan(x) - sin(x))/x^3", -1, 1); plot2d(0, 1/2, \>points, style="ow", \>add):


![images/TugasAplikom6Anas25030630037-262.png](images/TugasAplikom6Anas25030630037-262.png)

## 2. Limit eksponensial:

\>$showev('limit((E^x - E^(-x) - 2\*x)/(x - sin(x)), x, 0))


$$\lim_{x\rightarrow 0}{\frac{-2\,x-e^ {- x }+e^{x}}{x-\sin x}}=2$$\>plot2d("(exp(x) - exp(-x) - 2\*x)/(x - sin(x))", -1, 1); plot2d(0, 2, \>points, style="ow", \>add):


![images/TugasAplikom6Anas25030630037-264.png](images/TugasAplikom6Anas25030630037-264.png)

## 3. Limit pangkat fungsi:

\>$showev('limit(cos(2\*x)^(3/x^2), x, 0, plus))


$$\lim_{x\downarrow 0}{\left(\cos \left(2\,x\right)\right)^{\frac{3}{  x^2}}}=e^ {- 6 }$$\>plot2d("cos(2\*x)^(3/x^2)", 0.001, 0.7); plot2d(0, exp(-6), \>points, style="ow", \>add):


![images/TugasAplikom6Anas25030630037-266.png](images/TugasAplikom6Anas25030630037-266.png)

## 4. Limit menuju tak hingga selisih bentuk akar:

\>$showev('limit(sqrt(4\*x^2 + 5\*x - 2) - sqrt(4\*x^2 - 3\*x + 1), x, inf))


$$\lim_{x\rightarrow \infty }{-\sqrt{1-3\,x+4\,x^2}+\sqrt{-2+5\,x+4\,  x^2}}=2$$\>plot2d(["sqrt(4\*x^2 + 5\*x - 2) - sqrt(4\*x^2 - 3\*x + 1)", "2"], 1, 50, color=[blue, red]):


![images/TugasAplikom6Anas25030630037-268.png](images/TugasAplikom6Anas25030630037-268.png)

## 5. Konstanta a dan b untuk kekontinuan fungsi potongan:

\>&kill(a, b);

\>limkiri2 &= limit((x^2 - 4)/(x - 2), x, 2, minus);

\>pers1 &= limkiri2 = (a\*2^2 - b\*2 + 3);

\>limkiri3 &= a\*3^2 - b\*3 + 3;

\>limkanan3 &= 2\*3 - a + b;

\>pers2 &= limkiri3 = limkanan3;

\>solab &= solve([pers1, pers2], [a, b]); $solab


$$\left[ \left[ a=\frac{1}{2} , b=\frac{1}{2} \right]  \right] $$## 6. Garis singgung folium Descartes x^3 + y^3 - 6xy = 0 di (3, 3):

\>function Ffol(x,y) &= x^3 + y^3 - 6\*x\*y;

\>dydxfol &= -diff(Ffol(x,y), x)/diff(Ffol(x,y), y); $'dy/dx = dydxfol


$$\frac{{\it dy}}{{\it dx}}=\frac{-3\,x^2+6\,y}{-6\,x+3\,y^2}$$\>msing &= subst([x=3, y=3], dydxfol); $'m = msing


$$m=-1$$\>persgs &= y - 3 = msing\*(x - 3); $persgs


$$-3+y=3-x$$\>plot2d("x^3 + y^3 - 6\*x\*y", r=5, level=0, n=120); plot2d("6 - x", \>add, color=red):


![images/TugasAplikom6Anas25030630037-273.png](images/TugasAplikom6Anas25030630037-273.png)

## 7. Turunan y = (sin x)^(cos x) pada 0 < x < pi:

\>&assume(sin(x)\>0);

\>function ylog(x) &= sin(x)^cos(x);

\>function dylog(x) &= factor(diff(ylog(x), x)); $'dy/dx = dylog(x)


$$\frac{{\it dy}}{{\it dx}}=-\left(\sin x\right)^{-1+\cos x}\,\left(-  \cos ^2x+\sin ^2x\,\log \sin x\right)$$\>&forget(sin(x)\>0);

\>plot2d(["sin(x)^cos(x)", "dylog(x)"], 0.05, pi-0.05, color=[blue, red]):


![images/TugasAplikom6Anas25030630037-275.png](images/TugasAplikom6Anas25030630037-275.png)

## 8. Laju kenaikan permukaan air pada kerucut terbalik:

\>&depends(h, t);

\>Vker &= (1/3)\*%pi\*(h/2)^2\*h;

\>dVdt &= diff(Vker, t); $'dV/dt = dVdt


$$\frac{{\it dV}}{{\it dt}}=\frac{\pi\,h^2\,\left(\frac{d}{d\,t}\,h  \right)}{4}$$\>soldhdt &= solve(dVdt = 2, diff(h, t)); $soldhdt


$$\left[ \frac{d}{d\,t}\,h=\frac{8}{\pi\,h^2} \right] $$\>lajuh &= subst(h=3, rhs(soldhdt[1])); $lajuh, $float(lajuh)


$$0.2829421210522584$$![images/TugasAplikom6Anas25030630037-279.png](images/TugasAplikom6Anas25030630037-279.png)

\>&remove(h, dependency);


## 9. Optimasi luas permukaan tabung tertutup V = 1000 cm^3:

\>&kill(r);

\>function Ltab(r) &= 2\*%pi\*r^2 + 2000/r;

\>function dLtab(r) &= diff(Ltab(r), r); $'dL/dr = dLtab(r)


$$\frac{{\it dL}}{{\it dr}}=-\frac{2000}{r^2}+4\,\pi\,r$$\>&assume(r\>0);

\>ropt &= solve(dLtab(r) = 0, r); $ropt


$$\left[ r=\frac{-5\,4^{\frac{1}{3}}+5\,\sqrt{3}\,4^{\frac{1}{3}}\,i  }{2\,\pi^{\frac{1}{3}}} , r=\frac{-5\,4^{\frac{1}{3}}-5\,\sqrt{3}\,4  ^{\frac{1}{3}}\,i}{2\,\pi^{\frac{1}{3}}} , r=\frac{5\,4^{\frac{1}{3}  }}{\pi^{\frac{1}{3}}} \right] $$\>hopt &= 1000/(%pi \* rhs(ropt[1])^2); $'h = ratsimp(hopt)


$$h=-\frac{80}{\pi^{\frac{1}{3}}\,\left(4^{\frac{2}{3}}+\sqrt{3}\,4^{  \frac{2}{3}}\,i\right)}$$\>&forget(r\>0);

\>plot2d("2\*pi\*x^2 + 2000/x", 1, 12, c=0, d=1500):


![images/TugasAplikom6Anas25030630037-283.png](images/TugasAplikom6Anas25030630037-283.png)

## 10. Jarak terpendek dari P(1, 0) ke parabola y^2 = 4x:

\>function fjarak2(y) &= (y^2/4 - 1)^2 + y^2;

\>function dfjarak2(y) &= factor(diff(fjarak2(y), y)); $'df/dy = dfjarak2(y)


$$\frac{{\it df}}{{\it dy}}=\frac{y\,\left(4+y^2\right)}{4}$$\>soly &= solve(dfjarak2(y) = 0, y); $soly


$$\left[ y=-2\,i , y=2\,i , y=0 \right] $$\>jarakmin &= sqrt(fjarak2(0)); $'D\_min = jarakmin


$${\it D\_\_min}=1$$\>plot2d("sqrt((x^2/4 - 1)^2 + x^2)", -4, 4):


![images/TugasAplikom6Anas25030630037-287.png](images/TugasAplikom6Anas25030630037-287.png)

## 11. Integral tak tentu pecahan parsial:

\>integrand11 &= (3\*x^2 + 5\*x + 4)/((x - 1)\*(x^2 + 2\*x + 3));

\>$'pecahan\_parsial = partfrac(integrand11, x)


$${\it pecahan\_\_parsial}=\frac{2}{-1+x}+\frac{2+x}{3+2\,x+x^2}$$\>$integrate(integrand11, x)


$$2\,\log \left(-1+x\right)+\frac{\arctan \left(\frac{2+2\,x}{2^{  \frac{3}{2}}}\right)}{\sqrt{2}}+\frac{\log \left(3+2\,x+x^2\right)}{  2}$$## 12. Integral tentu sin^4(x)*cos^3(x) pada [0, pi/2]:

\>$showev('integrate(sin(x)^4 \* cos(x)^3, x, 0, %pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\cos ^3x\,\sin ^4x\;dx}=\frac{2}{35}$$\>plot2d("sin(x)^4 \* cos(x)^3", 0, pi/2, \>filled, style="/", fillcolor=cyan):


![images/TugasAplikom6Anas25030630037-291.png](images/TugasAplikom6Anas25030630037-291.png)

## 13. Integral tak wajar ln(x)/x^2 pada [1, inf):

\>$integrate(log(x)/x^2, x, 1, inf)


$$1$$\>plot2d("log(x)/x^2", 1, 15, \>filled, style="|", fillcolor=green):


![images/TugasAplikom6Anas25030630037-293.png](images/TugasAplikom6Anas25030630037-293.png)

## 14. Luas daerah antara y = sin(x) dan y = cos(x) pada [pi/4, 5*pi/4]:

\>$showev('integrate(sin(x) - cos(x), x, %pi/4, 5\*%pi/4))


$$\int_{\frac{\pi}{4}}^{\frac{5\,\pi}{4}}{-\cos x+\sin x\;dx}=2^{  \frac{3}{2}}$$\>xsc = linspace(pi/4, 5\*pi/4, 200); xisc = flipx(xsc);

\>plot2d("sin(x)", 0, 3\*pi/2, color=blue); plot2d("cos(x)", \>add, color=red); ...  
\>   plot2d(xsc|xisc, sin(xsc)|cos(xisc), \>filled, style="/", fillcolor=yellow, \>add):


![images/TugasAplikom6Anas25030630037-295.png](images/TugasAplikom6Anas25030630037-295.png)

## 15. Volume kulit tabung y = x - x^3 pada [0, 1] diputar terhadap sumbu-y:

\>$showev('integrate(2\*%pi \* x \* (x - x^3), x, 0, 1))


$$2\,\pi\,\int_{0}^{1}{x\,\left(x-x^3\right)\;dx}=\frac{4\,\pi}{15}$$\>plot2d("x - x^3", 0, 1, \>filled, style="/", fillcolor=cyan):


![images/TugasAplikom6Anas25030630037-297.png](images/TugasAplikom6Anas25030630037-297.png)

## 16. Luas permukaan benda putar y = x^3 pada [0, 1] diputar terhadap sumbu-x:

\>$showev('integrate(2\*%pi \* x^3 \* sqrt(1 + 9\*x^4), x, 0, 1))


$$2\,\pi\,\int_{0}^{1}{x^3\,\sqrt{1+9\,x^4}\;dx}=2\,\left(-\frac{1}{  54}+\frac{5\,\sqrt{10}}{27}\right)\,\pi$$\>$float(%)


$$6.283185307179586\,\int_{0.0}^{1.0}{x^3\,\sqrt{1.0+9.0\,x^4}\;dx}=  3.563121852013749$$## 17. Panjang busur katenari y = cosh(x) pada [-ln(2), ln(2)]:

\>dskat &= trigsimp(sqrt(1 + diff(cosh(x), x)^2)); $dskat


$$\cosh x$$\>$showev('integrate(dskat, x, -log(2), log(2)))


$$\int_{-\log 2}^{\log 2}{\cosh x\;dx}=2\,\sinh \log 2$$\>plot2d("cosh(x)", -log(2), log(2)):


![images/TugasAplikom6Anas25030630037-302.png](images/TugasAplikom6Anas25030630037-302.png)

## 18. Titik kurvatur maksimum y = ln(x) untuk x > 0:

\>function kapln(x) &= abs(diff(log(x), x, 2)) / (1 + diff(log(x), x)^2)^(3/2);

\>&assume(x\>0);

\>function kaplnpos(x) &= radcan(kapln(x)); $'kappa(x) = kaplnpos(x)


$${\it kappa}\left(x\right)=\frac{x}{\left(1+x^2\right)^{\frac{3}{2}}  }$$\>function dkapln(x) &= factor(diff(kaplnpos(x), x)); $'dkappa/dx = dkapln(x)


$$\frac{{\it dkappa}}{{\it dx}}=\frac{1-2\,x^2}{\left(1+x^2\right)^{  \frac{5}{2}}}$$\>xmakskap &= solve(dkapln(x) = 0, x); $xmakskap


$$\left[ x=-\frac{1}{\sqrt{2}} , x=\frac{1}{\sqrt{2}} \right] $$\>kapmaks &= subst(x = 1/sqrt(2), kaplnpos(x)); $'kappa\_maks = kapmaks


$${\it kappa\_\_maks}=\frac{2}{3^{\frac{3}{2}}}$$\>&forget(x\>0);

\>plot2d(["log(x)", "kaplnpos(x)"], 0.1, 4, color=[blue, red]):


![images/TugasAplikom6Anas25030630037-307.png](images/TugasAplikom6Anas25030630037-307.png)

## 19. Interval dan jari-jari kekonvergenan deret pangkat sum_{n=1}^inf (x-3)^n / (n*2^n):

\>rasiol &= limit(abs((x - 3)^(n+1)/((n+1)\*2^(n+1)) / ((x - 3)^n/(n\*2^n))), n, inf); $'L = rasiol


$$L=\frac{\left| -3+x\right| }{2}$$\>&load(simplify\_sum);

\>$'deret\_di\_x1 = simplify\_sum(sum((-2)^n / (n \* 2^n), n, 1, inf))


$${\it deret\_\_di\_\_x_1}=-\log 2$$\>$'deret\_di\_x5 = sum((2)^n / (n \* 2^n), n, 1, inf)


$${\it deret\_\_di\_\_x_5}=\sum_{n=1}^{\infty }{\frac{1}{n}}$$## 20. Hampiran Taylor derajat 4 cos(0.2) dan batas galat:

\>function P4(x) &= taylor(cos(x), x, 0, 4); $'P4(x) = P4(x)


$${\it P_4}\left(x\right)=1-\frac{x^2}{2}+\frac{x^4}{24}$$\>hampirancos &= float(subst(x=0.2, P4(x))); $'hampiran =ampirancos


$${\it hampiran}={\it ampirancos}$$\>eksakcos &= float(cos(0.2)); $'eksak = eksakcos


$${\it eksak}=0.9800665778412416$$\>galataktual &= abs(eksakcos -ampirancos); $'galat\_aktual = galataktual


$${\it galat\_\_aktual}=\left| -0.9800665778412416+{\it ampirancos}  \right| $$\>batasgalat &= float(1 \* (0.2)^5 / 5!); $'batas\_galat = batasgalat


$${\it batas\_\_galat}=2.666666666666667 \times 10^{-6}$$