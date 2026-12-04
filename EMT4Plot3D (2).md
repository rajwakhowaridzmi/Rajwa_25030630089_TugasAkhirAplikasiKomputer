# EMT4Plot3D (2)
## Rajwa Khowaridzmi (25030630089)

# Menggambar Plot 3D dengan EMT

Ini adalah pengantar plot 3D di Euler. Kita membutuhkan plot 3D untuk
memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi tersebut menggunakan algoritma pengurutan
untuk menyembunyikan bagian-bagian di latar belakang. Secara umum,
Euler menggunakan proyeksi pusat. Secara default, proyeksi berasal
dari kuadran x-y positif menuju titik asal x=y=z=0, tetapi sudut=0°
melihat ke arah sumbu y. Sudut pandang dan tinggi dapat diubah.


Euler dapat memplot:


* 
permukaan dengan bayangan dan garis level atau rentang level,

* 
awan titik,

* 
kurva parametrik,

* 
permukaan implisit.


Plot 3D dari suatu fungsi menggunakan plot3d. Cara termudah adalah
dengan memplot ekspresi dalam x dan y. Parameter r mengatur rentang
plot di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/EMT4Plot3D%20(2)-001.png](images/EMT4Plot3D%20(2)-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/EMT4Plot3D%20(2)-002.png](images/EMT4Plot3D%20(2)-002.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut
tidak lurus melainkan melengkung/melingkar, baik melingkar secara
mendatar maupun melingkar turun/naik (seperti papan peluncur pada
kolam renang. Temukan rumusnya.


\>plot3d("(x^2+y^2) + sqrt(x^2+y^2)\*sin(sqrt(x^2+y^2))", -5, 5, -5, 5):


![images/EMT4Plot3D%20(2)-003.png](images/EMT4Plot3D%20(2)-003.png)

# Fungsi Dua Variabel

Untuk membuat grafik suatu fungsi, gunakan:


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua variabel,

* 
atau matriks data.


Tampilan standar yang dihasilkan adalah kisi-kisi (grid) berbentuk
jaring yang terisi (filled wire grid) dengan warna berbeda pada kedua
sisinya. Perlu dicatat bahwa jumlah interval kisi standar adalah 10,
namun plot tersebut menggunakan 40x40 persegi sebagai standar untuk
membentuk permukaannya. Pengaturan ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis kisi pada masing-masing arah.

* 
grid=10, grid=[10,10]: jumlah garis kisi pada masing-masing arah.


Kita menggunakan pengaturan standar n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/EMT4Plot3D%20(2)-004.png](images/EMT4Plot3D%20(2)-004.png)

Interaksi pengguna dimungkinkan melalui parameter &gt;user. Pengguna
dapat menekan tombol-tombol berikut:


* 
kiri, kanan, atas, bawah: mengubah sudut pandang

* 
+, -: memperbesar atau memperkecil tampilan (zoom)

* 
a: menghasilkan anaglif (lihat di bawah)

* 
l: mengaktifkan/menonaktifkan perputaran sumber cahaya (lihat di
* bawah)

* 
spasi: mengatur ulang ke kondisi awal (default)

* 
enter: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/EMT4Plot3D%20(2)-005.png](images/EMT4Plot3D%20(2)-005.png)

Rentang plot untuk fungsi dapat ditentukan dengan:


* 
a,b: rentang untuk sumbu x.

* 
c,d: rentang untuk sumbu y.

* 
r: area persegi simetris di sekeliling titik (0,0).

* 
n: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk menyesuaikan skala fungsi atau
mengubah tampilan grafik:


fscale: melakukan penskalaan terhadap nilai fungsi (nilai default
adalah &lt;fscale).


scale: berupa angka atau vektor 1x2 untuk melakukan penskalaan pada
arah sumbu x dan y.


frame: jenis bingkai (nilai default adalah 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/EMT4Plot3D%20(2)-006.png](images/EMT4Plot3D%20(2)-006.png)

Tampilan dapat diubah dengan berbagai cara:


* 
jarak (distance): jarak pandang ke plot.

* 
perbesaran (zoom): nilai perbesaran.

* 
sudut (angle): sudut terhadap sumbu y negatif dalam satuan radian.

* 
ketinggian (height): ketinggian tampilan dalam satuan radian.


Nilai-nilai bawaan dapat diperiksa atau diubah menggunakan fungsi
view(). Fungsi ini mengembalikan parameter-parameter tersebut sesuai
urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat memerlukan lebih sedikit zoom. Efek yang
dihasilkan lebih menyerupai lensa sudut lebar (wide angle).


Pada contoh berikut, angle=0 dan height=0 menampilkan sudut pandang
dari sumbu y negatif. Dalam kasus ini, label sumbu y disembunyikan.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/EMT4Plot3D%20(2)-007.png](images/EMT4Plot3D%20(2)-007.png)

Plot selalu mengarah ke pusat kubus plot. Anda dapat menggeser pusat
tersebut menggunakan parameter *center*.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/EMT4Plot3D%20(2)-008.png](images/EMT4Plot3D%20(2)-008.png)

Plot disesuaikan skalanya agar muat di dalam kubus satuan untuk
keperluan tampilan. Dengan demikian, tidak perlu mengubah jarak
pandang atau perbesaran (zoom) berdasarkan ukuran plot tersebut. Akan
tetapi, label-label yang ada tetap merujuk pada ukuran yang
sebenarnya.


Jika Anda menonaktifkan fitur ini dengan menetapkan `scale=false`,
Anda harus memastikan bahwa plot tetap muat di dalam jendela
tampilan—caranya dengan menyesuaikan jarak pandang atau perbesaran,
serta menggeser titik pusatnya.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/EMT4Plot3D%20(2)-009.png](images/EMT4Plot3D%20(2)-009.png)

Tersedia pula plot polar. Parameter `polar=true` akan menghasilkan
plot polar. Fungsi yang digunakan tetap harus merupakan fungsi dari x
dan y. Parameter "fscale" berfungsi untuk mengatur skala fungsi
tersebut secara khusus; jika tidak digunakan, skala fungsi akan
disesuaikan agar pas di dalam sebuah kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/EMT4Plot3D%20(2)-010.png](images/EMT4Plot3D%20(2)-010.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/EMT4Plot3D%20(2)-011.png](images/EMT4Plot3D%20(2)-011.png)

Parameter rotate memutar suatu fungsi dalam x di sekeliling sumbu-x.


* 
rotate=1: Menggunakan sumbu-x

* 
rotate=2: Menggunakan sumbu-z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/EMT4Plot3D%20(2)-012.png](images/EMT4Plot3D%20(2)-012.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/EMT4Plot3D%20(2)-013.png](images/EMT4Plot3D%20(2)-013.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/EMT4Plot3D%20(2)-014.png](images/EMT4Plot3D%20(2)-014.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/EMT4Plot3D%20(2)-015.png](images/EMT4Plot3D%20(2)-015.png)

Berikut adalah grafik dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/EMT4Plot3D%20(2)-016.png](images/EMT4Plot3D%20(2)-016.png)

# Plot Kontur

Untuk plot ini, Euler menambahkan garis kisi (grid). Sebagai
alternatif, Anda dapat menggunakan garis level (garis kontur) dengan
pewarnaan satu rona (hue) atau pewarnaan spektral. Euler dapat
menampilkan ketinggian fungsi pada plot dengan teknik bayangan
(shading). Untuk semua plot 3D, Euler juga dapat menghasilkan anaglif
berwarna merah/sian.


* 
&gt;hue: Mengaktifkan bayangan (shading) alih-alih tampilan garis kisi.

* 
&gt;contour: Menampilkan garis kontur secara otomatis pada plot.

* 
level=... (atau levels): Vektor nilai yang menentukan garis-garis
* kontur.


Pengaturan default-nya adalah level="auto", yang akan menghitung
garis-garis level secara otomatis. Seperti yang terlihat pada plot,
nilai-nilai level tersebut sebenarnya mencakup rentang tertentu.


Gaya tampilan default dapat diubah. Untuk plot kontur berikut, kita
akan menggunakan kisi yang lebih rapat dengan 100x100 titik,
menyesuaikan skala fungsi dan plot, serta menggunakan sudut pandang
yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/EMT4Plot3D%20(2)-017.png](images/EMT4Plot3D%20(2)-017.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/EMT4Plot3D%20(2)-018.png](images/EMT4Plot3D%20(2)-018.png)

Pewarnaan bawaan menggunakan warna abu-abu. Namun, tersedia pula
rentang warna spektral.


* 
&gt;spectral: Menggunakan skema spektral bawaan

* 
color=...: Menggunakan warna khusus atau skema spektral tertentu


Untuk plot berikut, kita menggunakan skema spektral bawaan dan
menambah jumlah titik untuk mendapatkan tampilan yang sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/EMT4Plot3D%20(2)-019.png](images/EMT4Plot3D%20(2)-019.png)

Alih-alih menggunakan garis level otomatis, kita juga dapat menetapkan
nilai untuk garis-garis level tersebut. Hal ini akan menghasilkan
garis level yang tipis, bukan rentang level.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/EMT4Plot3D%20(2)-020.png](images/EMT4Plot3D%20(2)-020.png)

Pada plot berikut, kami menggunakan dua rentang level yang sangat
luas, yaitu dari -0,1 hingga 1 dan dari 0,9 hingga 1. Rentang ini
dimasukkan dalam bentuk matriks dengan batas-batas level sebagai
kolom-kolomnya.


Selain itu, kami menambahkan kisi-kisi (grid) dengan 10 interval di
setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/EMT4Plot3D%20(2)-021.png](images/EMT4Plot3D%20(2)-021.png)

Pada contoh berikut, kita memplot himpunan di mana


$$f(x,y) = x^y-y^x = 0$$Kita menggunakan satu garis tipis untuk garis ketinggian tersebut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/EMT4Plot3D%20(2)-023.png](images/EMT4Plot3D%20(2)-023.png)

Dimungkinkan untuk menampilkan bidang kontur di bawah plot. Warna
serta jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/EMT4Plot3D%20(2)-024.png](images/EMT4Plot3D%20(2)-024.png)

Berikut adalah beberapa gaya lainnya. Kami selalu menonaktifkan
bingkai, serta menggunakan berbagai skema warna untuk plot dan
kisi-kisinya.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/EMT4Plot3D%20(2)-025.png](images/EMT4Plot3D%20(2)-025.png)

Terdapat beberapa skema spektral lainnya, yang diberi nomor dari 1
hingga 9. Anda juga dapat menggunakan parameter `color=value`, dengan
`value` berupa:


* 
`spectral`: untuk rentang dari biru hingga merah

* 
`white`: untuk rentang yang lebih redup

* 
`yellowblue`, `purplegreen`, `blueyellow`, `greenred`

* 
`blueyellow`, `greenpurple`, `yellowblue`, `redgreen`


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/EMT4Plot3D%20(2)-026.png](images/EMT4Plot3D%20(2)-026.png)

Sumber cahaya dapat diubah menggunakan tombol 'l' serta tombol-tombol
kursor selama interaksi pengguna. Pengaturan ini juga dapat ditentukan
melalui parameter:


* 
light: arah cahaya

* 
amb: cahaya sekitar (ambient light) dengan nilai antara 0 dan 1


Perlu dicatat bahwa program ini tidak membedakan sisi-sisi pada plot.
Tidak ada bayangan yang ditampilkan; untuk kebutuhan tersebut, Anda
memerlukan perangkat lunak seperti Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/EMT4Plot3D%20(2)-027.png](images/EMT4Plot3D%20(2)-027.png)

Parameter warna mengubah warna permukaan. Warna garis-garis ketinggian
juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/EMT4Plot3D%20(2)-028.png](images/EMT4Plot3D%20(2)-028.png)

Warna 0 memberikan efek pelangi yang istimewa.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/EMT4Plot3D%20(2)-029.png](images/EMT4Plot3D%20(2)-029.png)

Permukaannya juga bisa transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/EMT4Plot3D%20(2)-030.png](images/EMT4Plot3D%20(2)-030.png)

# Plot Implisit

Terdapat pula plot implisit dalam tiga dimensi. Euler menghasilkan
potongan-potongan yang menembus objek-objek tersebut. Fitur-fitur
dalam `plot3d` mencakup pembuatan plot implisit. Plot ini menampilkan
himpunan titik nol dari suatu fungsi dengan tiga variabel.


Penyelesaian dari


$$f(x,y,z) = 0$$dapat divisualisasikan melalui potongan-potongan yang sejajar dengan
bidang x-y, x-z, dan y-z.


* 
implicit=1: potongan sejajar dengan bidang y-z

* 
implicit=2: potongan sejajar dengan bidang x-z

* 
implicit=4: potongan sejajar dengan bidang x-y


Anda dapat menjumlahkan nilai-nilai tersebut jika diinginkan. Sebagai
contoh, kita akan memplot


$$M = \{ (x,y,z) : x^2+y^3+zy=1 \}$$\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/EMT4Plot3D%20(2)-033.png](images/EMT4Plot3D%20(2)-033.png)

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/EMT4Plot3D%20(2)-034.png](images/EMT4Plot3D%20(2)-034.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/EMT4Plot3D%20(2)-035.png](images/EMT4Plot3D%20(2)-035.png)

# Memplot Data 3D

Sama seperti `plot2d`, `plot3d` juga menerima data. Untuk objek 3D,
Anda perlu menyediakan matriks nilai x, y, dan z, atau tiga fungsi
maupun ekspresi: $f_x(x,y)$, $f_y(x,y)$, dan $f_z(x,y)$.


$$\gamma(t,s) = (x(t,s),y(t,s),z(t,s))$$Karena x, y, dan z berupa matriks, kita mengasumsikan bahwa $(t,s)$
mencakup suatu kisi persegi. Dengan demikian, Anda dapat memplot citra
dari bentuk-bentuk persegi panjang di dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan
koordinat-koordinat tersebut secara efektif.


Pada contoh berikut, kita menggunakan vektor nilai $t$ dan vektor
kolom nilai $s$ untuk memparametrisasi permukaan sebuah bola. Dalam
gambar tersebut, kita dapat menandai wilayah tertentu—dalam kasus ini,
wilayah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/EMT4Plot3D%20(2)-037.png](images/EMT4Plot3D%20(2)-037.png)

Berikut adalah sebuah contoh, yaitu grafik suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/EMT4Plot3D%20(2)-038.png](images/EMT4Plot3D%20(2)-038.png)

Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah
permukaan yang sama dalam bentuk fungsi:


$$x = y \, z$$\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/EMT4Plot3D%20(2)-040.png](images/EMT4Plot3D%20(2)-040.png)

Dengan usaha lebih, kita dapat menghasilkan berbagai macam permukaan.


Pada contoh berikut, kita membuat tampilan berbayang dari sebuah bola
yang terdistorsi. Koordinat standar untuk bola tersebut adalah


$$\gamma(t,s) = (\cos(t)\cos(s),\sin(t)\sin(s),\cos(s))$$dengan


$$0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.$$Kita mendistorsi bola ini dengan faktor


$$d(t,s) = \frac{\cos(4t)+\cos(8s)}{4}.$$\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/EMT4Plot3D%20(2)-044.png](images/EMT4Plot3D%20(2)-044.png)

Tentu saja, *point cloud* (kumpulan titik) juga dimungkinkan. Untuk
memplot data titik di dalam ruang, kita memerlukan tiga vektor untuk
koordinat titik-titik tersebut.


Gaya tampilannya sama seperti pada `plot2d` dengan pengaturan
`points=true`.


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/EMT4Plot3D%20(2)-045.png](images/EMT4Plot3D%20(2)-045.png)

Kita juga dapat memplot kurva dalam ruang 3D. Dalam hal ini, lebih
mudah untuk menghitung terlebih dahulu titik-titik pada kurva
tersebut. Untuk kurva pada bidang datar, kita menggunakan urutan
koordinat serta parameter `wire=true`.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/EMT4Plot3D%20(2)-046.png](images/EMT4Plot3D%20(2)-046.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/EMT4Plot3D%20(2)-047.png](images/EMT4Plot3D%20(2)-047.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/EMT4Plot3D%20(2)-048.png](images/EMT4Plot3D%20(2)-048.png)

EMT juga dapat membuat plot dalam mode anaglif. Untuk melihat plot
semacam itu, Anda memerlukan kacamata merah/sian.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/EMT4Plot3D%20(2)-049.png](images/EMT4Plot3D%20(2)-049.png)

Sering kali, skema warna spektral digunakan untuk plot. Hal ini
menonjolkan ketinggian fungsi tersebut.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/EMT4Plot3D%20(2)-050.png](images/EMT4Plot3D%20(2)-050.png)

Euler juga dapat memplot permukaan terparameterisasi, di mana
parameter-parameternya merupakan nilai x, y, dan z dari citra suatu
kisi persegi di dalam ruang.


Untuk demonstrasi berikut, kita menetapkan parameter u dan v, lalu
menghasilkan koordinat ruang berdasarkan parameter-parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/EMT4Plot3D%20(2)-051.png](images/EMT4Plot3D%20(2)-051.png)

Berikut adalah contoh yang lebih rumit, yang tampak memukau saat
dilihat dengan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/EMT4Plot3D%20(2)-052.png](images/EMT4Plot3D%20(2)-052.png)

# Plot Statistik

Plot batang (bar plot) juga dapat dibuat. Untuk keperluan ini, kita
perlu menyediakan:


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nilai berukuran n×n.


Ukuran z bisa lebih besar, namun hanya nilai-nilai dalam matriks n×n
yang akan digunakan.


Dalam contoh ini, pertama-tama kita menghitung nilai-nilainya.
Kemudian, kita menyesuaikan x dan y agar vektor-vektor tersebut
berpusat pada nilai-nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/EMT4Plot3D%20(2)-053.png](images/EMT4Plot3D%20(2)-053.png)

Plot suatu permukaan dapat dibagi menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/EMT4Plot3D%20(2)-054.png](images/EMT4Plot3D%20(2)-054.png)

Jika Anda memuat atau membuat matriks data M dari sebuah file dan
perlu memplotnya dalam bentuk 3D, Anda dapat menskalakan matriks
tersebut ke rentang [-1,1] menggunakan `scale(M)`, atau menskalakannya
dengan `&gt;zscale`. Hal ini dapat dikombinasikan dengan faktor skala
individual yang diterapkan sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/EMT4Plot3D%20(2)-055.png](images/EMT4Plot3D%20(2)-055.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/EMT4Plot3D%20(2)-056.png](images/EMT4Plot3D%20(2)-056.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/EMT4Plot3D%20(2)-057.png](images/EMT4Plot3D%20(2)-057.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva berbentuk hati mengelilingi sumbu-y. Berikut
adalah persamaan yang mendefinisikan bentuk hati tersebut:


$$f(x,y)=(x^2+y^2-1)^3-x^2.y^3.$$Selanjutnya, kita tetapkan


$$x=r.cos(a),\quad y=r.sin(a).$$\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Hal ini memungkinkan kita untuk mendefinisikan suatu fungsi numerik
yang menentukan nilai r jika nilai a diketahui. Dengan fungsi
tersebut, kita dapat memplot bentuk hati yang telah diputar sebagai
suatu permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/EMT4Plot3D%20(2)-062.png](images/EMT4Plot3D%20(2)-062.png)

Berikut ini adalah plot 3D dari gambar di atas yang dirotasikan
mengelilingi sumbu z. Kita mendefinisikan fungsi yang menggambarkan
objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/EMT4Plot3D%20(2)-063.png](images/EMT4Plot3D%20(2)-063.png)

# Plot 3D Khusus

Fungsi `plot3d` memang berguna, namun tidak dapat memenuhi semua
kebutuhan. Selain rutin-rutin dasar, Anda juga bisa membuat plot
berbingkai untuk objek apa pun yang Anda inginkan.


Meskipun Euler bukanlah program 3D, perangkat lunak ini mampu
menggabungkan beberapa objek dasar. Kita akan mencoba
memvisualisasikan sebuah paraboloid beserta garis singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Kini, framedplot() menyediakan bingkai serta mengatur
tampilan-tampilannya.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/EMT4Plot3D%20(2)-064.png](images/EMT4Plot3D%20(2)-064.png)

Dengan cara yang sama, Anda dapat memplot bidang kontur secara manual.
Perlu dicatat bahwa plot3d() secara default mengatur jendela tampilan
ke fullwindow(), dan plotcontourplane() mengasumsikan pengaturan
tersebut.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/EMT4Plot3D%20(2)-065.png](images/EMT4Plot3D%20(2)-065.png)

# Animasi

Euler dapat menggunakan bingkai (frame) untuk melakukan pra-komputasi
animasi.


Salah satu fungsi yang memanfaatkan teknik ini adalah `rotate`. Fungsi
ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi
tersebut memanggil `addpage()` untuk setiap plot baru, lalu
menganimasikan plot-plot tersebut.


Silakan pelajari kode sumber `rotate` untuk melihat detail lebih
lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/EMT4Plot3D%20(2)-066.png](images/EMT4Plot3D%20(2)-066.png)

# Menggambar dengan Povray

Dengan bantuan berkas Euler `povray.e`, Euler dapat menghasilkan
berkas Povray. Hasil tampilannya sangat menarik.


Anda perlu menginstal Povray (versi 32-bit atau 64-bit) dari
  <a href="http://www.povray.org/, lalu menambahkan subdirektori "bin" dari instalasi Povray ke dalam *environment path* sistem Anda, atau mengatur variabel "defaultpovray" dengan jalur lengkap (*full path*) yang mengarah ke "pvengine.exe".">http://www.povray.org/, lalu menambahkan subdirektori "bin" dari instalasi Povray ke dalam *environment path* sistem Anda, atau mengatur variabel "defaultpovray" dengan jalur lengkap (*full path*) yang mengarah ke "pvengine.exe".</a>


Antarmuka Povray pada Euler akan membuat berkas Povray di direktori
utama (*home directory*) pengguna, kemudian memanggil Povray untuk
memproses berkas tersebut. Nama berkas *default*-nya adalah
`current.pov`, dan direktori *default*-nya adalah
`eulerhome()`—biasanya berlokasi di `c:\Users\NamaPengguna\Euler`.
Povray akan menghasilkan berkas PNG yang kemudian dapat dimuat oleh
Euler ke dalam *notebook*. Untuk membersihkan berkas-berkas tersebut,
gunakan perintah `povclear()`.


Fungsi `pov3d` memiliki konsep yang serupa dengan `plot3d`. Fungsi ini
dapat menghasilkan grafik dari suatu fungsi $f(x,y)$ atau permukaan
berdasarkan koordinat $X, Y, Z$ dalam bentuk matriks, termasuk opsi
untuk menampilkan garis kontur (*level lines*). Fungsi ini akan
menjalankan *raytracer* secara otomatis dan memuat adegan (*scene*)
tersebut ke dalam *notebook* Euler.


Selain `pov3d()`, terdapat banyak fungsi lain untuk membuat
objek-objek Povray. Fungsi-fungsi ini mengembalikan *string* yang
berisi kode Povray untuk objek tersebut. Untuk menggunakannya, awali
berkas Povray dengan `povstart()`, lalu gunakan `writeln(...)` untuk
menulis objek ke dalam berkas adegan, dan akhiri dengan `povend()`.
Secara *default*, *raytracer* akan dijalankan dan berkas PNG yang
dihasilkan akan dimasukkan ke dalam *notebook* Euler.


Fungsi-fungsi objek tersebut memiliki parameter bernama "look", yang
memerlukan *string* berisi kode Povray untuk menentukan tekstur dan
tampilan akhir (*finish*) objek. Anda dapat menggunakan fungsi
`povlook()` untuk menghasilkan *string* tersebut; fungsi ini
menyediakan parameter untuk warna, transparansi, *Phong Shading*, dan
sebagainya.


Perlu dicatat bahwa sistem koordinat dalam Povray berbeda dengan
sistem koordinat lainnya. Antarmuka ini secara otomatis mengonversi
semua koordinat ke dalam sistem koordinat Povray. Jadi, Anda tetap
bisa berpikir menggunakan sistem koordinat Euler dengan sumbu z
mengarah tegak lurus ke atas, serta sumbu x, y, dan z mengikuti aturan
tangan kanan.


Anda perlu memuat berkas (file) POV-Ray tersebut.


\>load povray;


Pastikan direktori bin Povray sudah tercantum dalam *path*. Jika
belum, ubahlah variabel berikut agar memuat jalur menuju berkas
eksekusi Povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai gambaran awal, kita akan memplot sebuah fungsi sederhana.
Perintah berikut akan membuat berkas Povray di direktori pengguna
Anda, lalu menjalankan Povray untuk melakukan *ray tracing* pada
berkas tersebut.


Jika Anda menjalankan perintah berikut, antarmuka grafis (GUI) Povray
akan terbuka, memproses berkas tersebut, dan kemudian tertutup secara
otomatis. Demi alasan keamanan, Anda akan dimintai konfirmasi untuk
mengizinkan berkas .exe tersebut dijalankan. Anda dapat memilih
*cancel* (batal) jika tidak ingin melanjutkan. Anda mungkin juga perlu
menekan tombol *OK* pada jendela Povray untuk menyetujui dialog awal
saat program tersebut dimulai.


\>plot3d("x^2+y^2",zoom=2):


![images/EMT4Plot3D%20(2)-067.png](images/EMT4Plot3D%20(2)-067.png)

\>pov3d("x^2+y^2",zoom=3);


![images/EMT4Plot3D%20(2)-068.png](images/EMT4Plot3D%20(2)-068.png)

Kita dapat membuat fungsi tersebut transparan dan menambahkan sentuhan
akhir lainnya. Kita juga bisa menambahkan garis-garis tingkat (level
lines) pada plot fungsi tersebut.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/EMT4Plot3D%20(2)-069.png](images/EMT4Plot3D%20(2)-069.png)

Terkadang, kita perlu mencegah penskalaan fungsi secara otomatis dan
melakukan penskalaan fungsi tersebut secara manual.


Kita memplot sekumpulan titik pada bidang kompleks, dengan ketentuan
bahwa hasil kali jarak titik-titik tersebut ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/EMT4Plot3D%20(2)-070.png](images/EMT4Plot3D%20(2)-070.png)

# Pemetaan dengan Koordinat

Alih-alih menggunakan fungsi, kita dapat melakukan pemetaan
menggunakan koordinat. Seperti halnya pada `plot3d`, kita memerlukan
tiga matriks untuk mendefinisikan objek tersebut.


Dalam contoh ini, kita memutar suatu fungsi mengelilingi sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/EMT4Plot3D%20(2)-071.png](images/EMT4Plot3D%20(2)-071.png)

Dalam contoh berikut, kita memplot gelombang teredam. Kita membuat
gelombang tersebut menggunakan bahasa matriks Euler.


Kita juga menunjukkan cara menambahkan objek lain ke dalam adegan
pov3d. Untuk pembuatan objek, silakan lihat contoh-contoh berikutnya.
Perlu dicatat bahwa plot3d melakukan penskalaan pada plot agar pas di
dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/EMT4Plot3D%20(2)-072.png](images/EMT4Plot3D%20(2)-072.png)

Dengan metode pewarnaan (shading) canggih dari Povray, jumlah titik
yang sangat sedikit pun dapat menghasilkan permukaan yang tampak
sangat halus. Hanya pada bagian tepi dan di area bayangan, trik ini
mungkin akan terlihat jelas.


Untuk itu, kita perlu menambahkan vektor normal pada setiap titik
dalam matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaan tersebut adalah [x, y, Z]. Kita menghitung dua
turunannya terhadap x dan y, lalu mengambil hasil kali silang (cross
product) dari keduanya sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kami mendefinisikan vektor normal sebagai hasil kali silang dari
turunan-turunan ini, serta mendefinisikan fungsi-fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kami hanya menggunakan 25 poin.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/EMT4Plot3D%20(2)-073.png](images/EMT4Plot3D%20(2)-073.png)

Berikut ini adalah simpul *Trefoil* (simpul berdaun tiga) yang dibuat
oleh A. Busser menggunakan POV-Ray. Versi yang lebih baik dari simpul
ini tersedia di bagian contoh.


Lihat: Examples\Trefoil Knot | Trefoil Knot


Agar tampilannya bagus tanpa memerlukan terlalu banyak titik, kita
menambahkan vektor normal di sini. Kita menggunakan Maxima untuk
menghitung vektor-vektor normal tersebut. Pertama, kita definisikan
ketiga fungsi untuk koordinat sebagai ekspresi simbolis.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang, vektor normalnya adalah hasil kali silang dari kedua turunan
tersebut.


\>dn &= crossproduct(dx,dy);


Kini kita mengevaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal diperoleh dengan mengevaluasi ekspresi simbolik dn[i]
untuk i=1,2,3. Sintaks yang digunakan untuk ini adalah
&amp;"ekspresi"(parameter). Cara ini merupakan alternatif terhadap metode
pada contoh sebelumnya, di mana kita mendefinisikan ekspresi simbolik
NX, NY, dan NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/EMT4Plot3D%20(2)-074.png](images/EMT4Plot3D%20(2)-074.png)

Kita juga dapat membuat kisi dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/EMT4Plot3D%20(2)-075.png](images/EMT4Plot3D%20(2)-075.png)

Dengan povgrid(), kurva dapat dibuat.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/EMT4Plot3D%20(2)-076.png](images/EMT4Plot3D%20(2)-076.png)

# Objek Povray

Sebelumnya, kita telah menggunakan `pov3d` untuk memplot permukaan.
Antarmuka Povray di dalam Euler juga dapat menghasilkan objek-objek
Povray. Objek-objek ini disimpan sebagai string di dalam Euler dan
perlu ditulis ke dalam sebuah berkas Povray.


Kita memulai proses keluaran dengan `povstart()`.


\>povstart(zoom=4);


Pertama, kita mendefinisikan ketiga silinder tersebut dan menyimpannya
dalam string di Euler.


Fungsi-fungsi seperti povx() dan sebagainya hanya mengembalikan vektor
[1,0,0], yang bisa saja digunakan sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
The strings contain Povray code, which we need not understand at that
point.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kami menambahkan tekstur pada objek-objek
tersebut dalam tiga warna yang berbeda.


Hal ini dilakukan melalui `povlook()`, yang menghasilkan string berisi
kode Povray yang relevan. Kita dapat menggunakan warna Euler bawaan
atau menentukan warna kita sendiri. Kita juga bisa menambahkan
transparansi ataupun mengubah cahaya sekitar (ambient light).


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek irisan, lalu menulis hasilnya ke
dalam berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan dari tiga silinder sulit untuk dibayangkan jika Anda belum
pernah melihatnya sebelumnya.


\>povend;


![images/EMT4Plot3D%20(2)-077.png](images/EMT4Plot3D%20(2)-077.png)

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.


Fungsi pertama menunjukkan bagaimana Euler menangani objek-objek
Povray sederhana. Fungsi povbox() mengembalikan sebuah string yang
berisi koordinat kotak (box), tekstur, dan sentuhan akhir (finish).


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/EMT4Plot3D%20(2)-078.png](images/EMT4Plot3D%20(2)-078.png)

Perbedaan (difference) memungkinkan pemisahan satu objek dari objek
lainnya. Seperti halnya irisan (intersection), operasi ini merupakan
bagian dari objek CSG dalam Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan sebuah objek di Povray,
alih-alih menggunakan string di Euler. Definisi-definisi tersebut
langsung ditulis ke dalam berkas.


Koordinat kotak sebesar -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di dalam povobject(), yang seperti
biasa akan mengembalikan sebuah string.


\>c1=povobject("mycube",povlook(red));


Kita membuat kubus kedua, lalu merotasi dan mengubah skalanya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita mengambil selisih dari kedua objek tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/EMT4Plot3D%20(2)-079.png](images/EMT4Plot3D%20(2)-079.png)

# Fungsi Implisit

Povray dapat memplot himpunan titik di mana f(x,y,z)=0, serupa dengan
parameter implisit dalam plot3d. Akan tetapi, hasilnya tampak jauh
lebih baik.


Sintaks untuk fungsi-fungsi tersebut sedikit berbeda. Anda tidak dapat
menggunakan keluaran dari ekspresi Maxima atau Euler.


$$((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d$$\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1;  ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>   povend();


    Error : Povray error!
    
    Error generated by error() command
    
    povray:
        error("Povray error!");
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/EMT4Plot3D%20(2)-081.png](images/EMT4Plot3D%20(2)-081.png)

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan sintaks yang berbeda dalam
ekspresi tersebut.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/EMT4Plot3D%20(2)-082.png](images/EMT4Plot3D%20(2)-082.png)

# Objek Mesh

Dalam contoh ini, kami menunjukkan cara membuat objek mesh dan
menggambarnya dengan menyertakan informasi tambahan.


Kami ingin memaksimalkan nilai $xy$ dengan kendala $x+y=1$ serta
memperlihatkan persinggungan antara garis-garis ketinggian (level
lines).


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek tersebut dalam sebuah string seperti
sebelumnya, karena ukurannya terlalu besar. Oleh karena itu, kita
mendefinisikan objek tersebut di dalam berkas Povray menggunakan
`#declare`. Fungsi `povtriangle()` melakukan hal ini secara otomatis.
Fungsi ini dapat menerima vektor normal, sama seperti `pov3d()`.


Bagian berikut mendefinisikan objek *mesh* dan langsung menulisnya ke
dalam berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram, yang akan diiriskan dengan
permukaan tersebut.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tuliskan permukaannya dikurangi kedua cakram tersebut.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tuliskan kedua perpotongan tersebut.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tuliskan satu poin saja.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/EMT4Plot3D%20(2)-083.png](images/EMT4Plot3D%20(2)-083.png)

# Anaglyf di Povray

Untuk menghasilkan anaglyf bagi kacamata merah/sian, Povray harus
dijalankan dua kali dari posisi kamera yang berbeda. Proses ini
menghasilkan dua berkas Povray dan dua berkas PNG, yang kemudian
dimuat menggunakan fungsi loadanaglyph().


Tentu saja, Anda memerlukan kacamata merah/sian untuk dapat melihat
contoh-contoh berikut dengan benar.


Fungsi pov3d() memiliki opsi sederhana untuk menghasilkan anaglyf.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/EMT4Plot3D%20(2)-084.png](images/EMT4Plot3D%20(2)-084.png)

Jika Anda membuat sebuah adegan yang berisi objek-objek, Anda perlu
menempatkan proses pembuatan adegan tersebut ke dalam sebuah fungsi,
lalu menjalankannya dua kali dengan nilai yang berbeda untuk parameter
anaglyph.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua ini. Parameter-parameternya
serupa dengan gabungan parameter pada povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


![images/EMT4Plot3D%20(2)-085.png](images/EMT4Plot3D%20(2)-085.png)

# Mendefinisikan Objek Sendiri

Antarmuka POV-Ray pada Euler mencakup banyak objek. Namun, Anda tidak
terbatas pada objek-objek tersebut saja. Anda dapat membuat objek
sendiri, baik dengan menggabungkan objek-objek yang sudah ada maupun
dengan menciptakan objek yang benar-benar baru.


Sebagai contoh, kita akan membuat sebuah torus. Perintah POV-Ray untuk
objek ini adalah "torus". Oleh karena itu, kita mengembalikan sebuah
string yang berisi perintah tersebut beserta parameter-parameternya.
Perlu dicatat bahwa torus selalu dipusatkan pada titik asal (origin).


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Ini adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua, yang telah
digeser dan dirotasi.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini ke dalam sebuah adegan.
Untuk tampilannya, kita menggunakan Phong Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

calls the Povray program. However, in case of errors, it does not
display the error. You should therefore use


 &gt;povend(&lt;exit);  

if anything did not work. This will leave the Povray window open.


\>povend(h=320,w=480);


![images/EMT4Plot3D%20(2)-086.png](images/EMT4Plot3D%20(2)-086.png)

Berikut adalah contoh yang lebih terperinci. Kita menyelesaikan


serta menampilkan titik-titik yang layak (feasible points) dan titik
optimum dalam sebuah plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi atau
tidak.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, benar.


Selanjutnya, kita mendefinisikan dua objek. Objek pertama adalah
bidang


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian, kita mendefinisikan irisan dari semua setengah ruang dan
sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita bisa menyusun adegannya.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut ini adalah lingkaran di sekeliling titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan kesalahan ke arah titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks hanyalah sebuah objek 3D. Kita
perlu menempatkan dan memutarnya agar sesuai dengan sudut pandang
kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/EMT4Plot3D%20(2)-087.png](images/EMT4Plot3D%20(2)-087.png)

# Contoh Lainnya

Anda dapat menemukan beberapa contoh tambahan untuk Povray di Euler
dalam berkas-berkas berikut.


Lihat: Examples/Dandelin Spheres


Lihat: Examples/Donat Math


Lihat: Examples/Trefoil Knot


Lihat: Examples/Optimization by Affine Scaling


\>plot3d("6\*x+10\*y",a=0,b=11,c=0,d=9):


![images/EMT4Plot3D%20(2)-088.png](images/EMT4Plot3D%20(2)-088.png)

\>plot3d("(4-x-2\*y)/3",-2,2,-2,2):


![images/EMT4Plot3D%20(2)-089.png](images/EMT4Plot3D%20(2)-089.png)

\>plot3d("2-x+2\*y",-2,2,-2,2):


![images/EMT4Plot3D%20(2)-090.png](images/EMT4Plot3D%20(2)-090.png)

\>plot3d("(7-2\*x+6\*y)/4",-2,2,-2,2):


![images/EMT4Plot3D%20(2)-091.png](images/EMT4Plot3D%20(2)-091.png)

