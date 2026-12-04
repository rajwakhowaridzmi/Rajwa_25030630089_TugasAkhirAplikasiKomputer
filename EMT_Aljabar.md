# EMT_untuk_Perhitungan_Aljabar
    # EMT untuk Perhitungan Aljabar
    
    Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah sebagai berikut:
    
    - Membaca secara cermat dan teliti notebook ini;
    - Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;
    - Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris perintah);
    - Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan keterangan/penjelasan tambahan terkait hasilnya;
    - Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file PDF yang diberikan;
    - Memberi catatan hasilnya;
    - Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX);
    - Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format LaTeX (seperti contoh-contoh pada notebook ini).
    
    ## Contoh pertama
    
    Menyederhanakan bentuk aljabar:
    

## Rajwa Khowaridzmi 25030630089

<pre class="udf">    $6x^{-3}y^5 \times -7x^2y^{-9}$$
</pre>
## SOAL LATIHAN ADA DIPALING BAWAH

\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$\>  


    $(6x^{-3}+y^5)(-7x^2-y^{-9})$$
</pre>
\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+  \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3  \,y^9}-\frac{42}{x}$$\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

\>x := 1.5; x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2,


    1.41666666667
    1.41421568627
    1.41421356237

\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

\>if E^pi\>pi^E; then "Sudah kuduga!", endif;


    Sudah kuduga!

\>sqrt(sin(10Â°)/cos(20Â°))


    Variable Â not found!
    Error in degree
    Error in:
    sqrt(sin(10Â°)/cos(20Â°)) ...
                 ^

\>exp(log(2.5))


    2.5

\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

\>    


<pre class="udf">    $e^2 \cdot \left(\frac{1}{3+4\log(0.6)}+\frac{1}{7}\right)$$
</pre>
\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

<pre class="udf">    $\left(\frac{\frac{1}{7}+\frac{1}{8}+2}{\frac{1}{3}+\frac{1}{2}}\right)^2 \pi$$
</pre>
\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

\>1/3+1/7, fraction %


    0.47619047619
    10/21

\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30Â°)


    Variable Â not found!
    Error in degree
    Error in:
    sin(30Â°) ...
            ^

\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

\>longest 1/3


         0.3333333333333333 

\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

\>"String dapat berisi apa saja."


    String dapat berisi apa saja.

\>"Luas lingkaran dengan jari-jari " + 2 + " cm adalah " + pi\*4 + " cm^2."


    Luas lingkaran dengan jari-jari 2 cm adalah 12.5663706144 cm^2.

\>"Rasio Emas : " + print((1+sqrt(5))/2,5,0)


    Rasio Emas : 1.61803

\>none

\>"1234.5"()


    1234.5

\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

\>u"&#196;hnliches"


    Ã„hnliches

\>2<1, "apel"<"banana"


    0
    1

\>2<E && E<3


    1

\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

\>defformat; pi


    3.14159265359

\>longest pi


          3.141592653589793 

\>printhex(pi)


    3.243F6A8885A30*16^0

\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

\>format(12); 1/3


         0.333333333333 

\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

\>setscalarformat(5); pi


    3.1416

\>longestformat; pi


    3.141592653589793

\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

\>defformat; // default

\>longest pi^2/2


          4.934802200544679 

\>fraction 1+1/2+1/3+1/4


    25/12

\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

\>at:=4;

\>function f(expr,x,at) := expr(x);

\>f("at\*x^2",3,5) // menghitung 4\*3^2, bukan 5\*3^2


    36

\>at:=4;

\>function f(expr,x,a) := expr(x,at=a);

\>f("at\*x^2",3,5)


    45

\>at:=4;

\>function f(expr,x) := expr(x);

\>f({{"at\*x^2",at=5}},3)


    45

\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

\>fx &= x^3-a\*x; a=1.2; fx(0.5)


    -0.475

\>fx(0.5,a=1.1)


    -0.425

\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$<pre class="udf">    $C(44,10) = \frac{44!}{34! \cdot 10!}$$
</pre>
\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$\>  


    $C(x,3) = \frac{x!}{(x-3)!3!} = \frac{(x-2)(x-1)x}{6}$$
</pre>
\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$\>&"v := 5; v^2"


    
                                      25
    

\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$4\,\left(x+1\right)^3$$![images/EMT_untuk_Perhitungan_Aljabar-011.png](images/EMT_untuk_Perhitungan_Aljabar-011.png)

\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$\>tex(fx)


    x^3\,e^{x}

\>fx(0.5)


    0.206090158838

\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$\>solve("x^2+x",1,y=4)


    1.56155281281

\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\frac{\sqrt{5}-1}{2}$$![images/EMT_untuk_Perhitungan_Aljabar-023.png](images/EMT_untuk_Perhitungan_Aljabar-023.png)

\> sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$2$$![images/EMT_untuk_Perhitungan_Aljabar-025.png](images/EMT_untuk_Perhitungan_Aljabar-025.png)

\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$\>function f(x) := x\*sqrt(x^2+1)


    
    Sebagai gambaran, kita tunjukkan semua definisi yang mungkin untuk fungsi satu baris. Sebuah fungsi dapat dievaluasi seperti fungsi bawaan Euler.
    

\>f(2)


    
    Fungsi ini juga akan bekerja untuk vektor, mengikuti bahasa matriks Euler, karena ekspresi yang digunakan dalam fungsi tersebut sudah tervektorisasi.
    

\>f(0:0.1:1)


    
    Fungsi dapat digambar grafiknya. Alih-alih ekspresi, kita hanya perlu memberikan nama fungsi.
    
    Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus diberikan dalam string.
    

\>solve("f",1,y=1)


    
    Secara default, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat menyebabkan masalah pada fungsi lain yang bergantung padanya.
    
    Anda masih dapat memanggil fungsi bawaan sebagai "_...", jika fungsi itu merupakan bagian dari inti Euler.
    

\>function overwrite sin (x) := \_sin(xÂ°) // definisi ulang sinus dalam derajat


    

\>sin(45)


    
    Sebaiknya kita hapus definisi ulang sin ini.
    

\>forget sin; sin(pi/4)


    
    ### Parameter Default
    
    Fungsi numerik dapat memiliki parameter default.
    

\>function f(x,a=1) := a\*x^2


    
    Menghilangkan parameter ini akan menggunakan nilai default.
    

\>f(4)


    
    Menetapkannya akan menimpa nilai default.
    

\>f(4,5)


    
    Parameter yang ditetapkan (assigned parameter) juga menimpanya. Ini digunakan oleh banyak fungsi Euler seperti plot2d, plot3d.
    

\>f(4,a=1)


    
    Jika sebuah variabel bukan parameter, maka variabel itu harus global. Fungsi satu baris dapat melihat variabel global.
    

\>function f(x) := a\*x^2

\>a=6; f(2)


    
    Tetapi parameter yang ditetapkan menimpa nilai global.
    
    Jika argumen tidak ada dalam daftar parameter yang telah didefinisikan sebelumnya, argumen tersebut harus dideklarasikan dengan ":="!
    

\>f(2,a:=5)


    
    Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler dan Maxima, dan bekerja di kedua dunia tersebut. Ekspresi pendefinisian dijalankan melalui Maxima sebelum didefinisikan.
    

\>function g(x) &= x^3-x\*exp(-x); $&g(x)


    
    Fungsi simbolik dapat digunakan dalam ekspresi simbolik.
    

\>$&diff(g(x),x), $&% with x=4/3


    
    Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja, ini hanya berfungsi jika EMT dapat menginterpretasikan semua yang ada di dalam fungsi tersebut.
    

\>g(5+g(1))


    
    Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.
    

\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


    

\>solve(&g(x),0.5)


    
    Berikut ini juga berfungsi, karena Euler menggunakan ekspresi simbolik dalam fungsi g, jika tidak menemukan variabel simbolik g, dan jika ada fungsi simbolik g.
    

\>solve(&g,0.5)


    

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


    

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


    

\>$&P(x,4), $&expand(%)


    

\>P(3,4)


    

\>$&P(x,4)+ Q(x,3), $&expand(%)


    

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


    

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


    

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


    

\>function f(x) &= x^3-x; $&f(x)


    
    Dengan &amp;= fungsinya bersifat simbolik, dan dapat digunakan dalam ekspresi simbolik lainnya.
    

\>$&integrate(f(x),x)


    
    Dengan := fungsinya bersifat numerik. Contoh yang baik adalah integral tentu seperti
    

<pre class="udf">    $f(x) = \int_1^x t^t \, dt,$$
</pre>
    
    yang tidak dapat dievaluasi secara simbolik.
    
    Jika kita mendefinisikan ulang fungsi tersebut dengan kata kunci "map", fungsi itu dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil untuk semua nilai x satu per satu, dan hasilnya disimpan dalam sebuah vektor.
    

\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    
    Fungsi dapat memiliki nilai default untuk parameternya.
    

\>function mylog (x,base=10) := ln(x)/ln(base);


    
    Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".
    

\>mylog(100), mylog(2^6.7,2)


    
    Selain itu, parameter yang ditetapkan juga dapat digunakan.
    

\>mylog(E^2,base=E)


    
    Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk elemen individual di tempat lain. Hal ini dimungkinkan dengan parameter vektor.
    

\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


    
    Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik. Tetapi fungsi ini juga dapat digunakan untuk vektor numerik.
    

\>v=[3,4]; f(v)


    
    Ada pula fungsi yang murni simbolik, yang tidak dapat digunakan secara numerik.
    

\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2) //turunan parsial kedua


    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


    
    Tetapi tentu saja, fungsi ini dapat digunakan dalam ekspresi simbolik atau dalam definisi fungsi simbolik.
    

\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


    
    Sebagai ringkasan:
    
    - &amp;= mendefinisikan fungsi simbolik,
    - := mendefinisikan fungsi numerik,
    - &amp;&amp;= mendefinisikan fungsi yang murni simbolik.
    
    ## Menyelesaikan Ekspresi
    
    Ekspresi dapat diselesaikan secara numerik maupun simbolik.
    
    Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat menggunakan fungsi solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal, solve() menggunakan metode secant.
    

\>solve("x^2-2",1)


    
    Ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.
    

\>$&solve(x^2=2,x)


    

\>$&solve(x^2-2,x)


    

\>$&solve(a\*x^2+b\*x+c=0,x)


    

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


    

\>px &= 4\*x^8+x^7-x^4-x; $&px


    
    Sekarang kita mencari titik di mana polinomial bernilai 2. Pada solve(), nilai target default y=0 dapat diubah dengan variabel yang ditetapkan. Kita gunakan y=2 dan memeriksa dengan mengevaluasi polinomial pada hasil sebelumnya.
    

\>solve(px,1,y=2), px(%)


    
    Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi. Kita menggunakan solver simbolik solve() yang disediakan oleh Maxima.
    

\>sol &= solve(x^2-x-1,x); $&sol


    
    Cara termudah untuk mendapatkan nilai numeriknya adalah mengevaluasi solusi secara numerik seperti ekspresi.
    

\>longest sol()


    
    Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara termudah adalah dengan "with".
    

\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


    
    Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor persamaan dan solver simbolik solve(). Jawabannya berupa daftar dari daftar persamaan.
    

\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


    
    Fungsi f() dapat melihat variabel global. Tetapi sering kali kita ingin menggunakan parameter lokal.
    

<pre class="udf">    $a^x - x^a = 0.1$$
</pre>
    
    dengan a=3.
    

\>function f(x,a) := x^a-a^x;


    
    Salah satu cara untuk meneruskan parameter tambahan ke f() adalah dengan menggunakan daftar yang berisi nama fungsi dan parameternya (cara lainnya adalah parameter titik koma).
    

\>solve({{"f",3}},2,y=0.1)


    
    Ini juga berlaku untuk ekspresi. Tetapi dalam hal ini, elemen daftar bernama harus digunakan. (Lebih lanjut tentang daftar ada pada tutorial tentang sintaks EMT).
    

\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    
    ## Menyelesaikan Pertidaksamaan
    
    Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya, melainkan dengan bantuan Maxima, artinya secara eksak (simbolik). Perintah Maxima yang digunakan adalah fourier_elim(), yang harus dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.
    

\>&load(fourier\_elim)


    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


    

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


    

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^2-1 <\> 0


    

\>$&fourier\_elim([x # 6],[x])


    

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


    

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


    

\>$&fourier\_elim([x^3 - 1 \> 0],[x])


    

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


    

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


    

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


    

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


    

\>$&fourier\_elim(((x + y < 5) and x < 1) or (x - y \>8),[x,y])


    

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


    
    ## Bahasa Matriks
    
    Dokumentasi inti EMT memuat pembahasan rinci tentang bahasa matriks Euler.
    
    Vektor dan matriks dimasukkan dengan tanda kurung siku, elemen dipisahkan dengan koma, dan baris dipisahkan dengan titik koma.
    

\>A=[1,2;3,4]


    
    Hasil kali matriks dinyatakan dengan tanda titik.
    

\>b=[3;4]


    

\>b' // transpose b


    

\>inv(A) //invers A


    

\>A.b //perkalian matriks


    

\>A.inv(A)


    
    Inti dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja elemen demi elemen.
    

\>A.A


    

\>A^2 //perpangkatan elemen2 A


    

\>A.A.A


    

\>power(A,3) //perpangkatan matriks


    

\>A/A //pembagian elemen-elemen matriks yang seletak


    

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


    

\>A\\b // hasilkali invers A dan b, A^(-1)b


    

\>inv(A).b


    

\>A\\A //A^(-1)A


    

\>inv(A).A


    

\>A\*A //perkalian elemen-elemen matriks seletak


    
    Ini bukan hasil kali matriks, melainkan perkalian elemen demi elemen. Hal yang sama berlaku untuk vektor.
    

\>b^2 // perpangkatan elemen-elemen matriks/vektor


    
    Jika salah satu operan adalah vektor atau skalar, operan tersebut diperluas dengan cara yang wajar.
    

\>2\*A


    
    Misalnya, jika operannya adalah vektor kolom, elemen-elemennya diterapkan pada semua baris A.
    

\>[1,2]\*A


    
    Jika berupa vektor baris, maka diterapkan pada semua kolom A.
    

\>A\*[2,3]


    
    Kita dapat membayangkan perkalian ini seolah-olah vektor baris v diduplikasi untuk membentuk matriks yang berukuran sama dengan A.
    

\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


    

\>A\*dup([1,2],2)


    
    Hal ini juga berlaku untuk dua vektor di mana yang satu vektor baris dan yang lain vektor kolom. Kita menghitung i*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5 dengan transposenya. Bahasa matriks Euler secara otomatis menghasilkan tabel nilai.
    

\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


    
    Sekali lagi, ingat bahwa ini bukan hasil kali matriks!
    

\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    

\>sum((1:5)\*(1:5)) // sama hasilnya


    
    Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.
    

\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    
    Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi kondisi tertentu dengan fungsi sum().
    

\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    
    Euler memiliki operator perbandingan, seperti "==", yang memeriksa kesamaan. Kita mendapatkan vektor berisi 0 dan 1, di mana 1 berarti benar.
    

\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    
    Dari vektor seperti itu, "nonzeros" memilih elemen-elemen yang bukan nol. Dalam hal ini, kita mendapatkan indeks semua elemen yang lebih besar dari 50.
    

\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    
    Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan nilai-nilai yang bersesuaian pada t.
    

\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    
    Sebagai contoh, mari kita cari semua kuadrat dari bilangan 1 sampai 1000 yang bersisa 5 modulo 11 dan bersisa 3 modulo 13.
    

\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    
    EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. EMT menggunakan floating point presisi ganda secara internal. Namun, sering kali cukup berguna.
    
    Kita dapat memeriksa keprimaan. Mari kita cari tahu berapa banyak kuadrat ditambah 1 yang merupakan bilangan prima.
    

\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    
    Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, ada mnonzeros().
    

\>seed(2); A=random(3,4)


    
    Fungsi ini mengembalikan indeks elemen-elemen yang bukan nol.
    

\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


    
    Indeks-indeks ini dapat digunakan untuk mengatur elemen-elemen ke suatu nilai.
    

\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


    
    Fungsi mset() juga dapat mengatur elemen-elemen pada indeks tersebut dengan entri dari matriks lain.
    

\>mset(A,k,-random(size(A)))


    
    Dan elemen-elemen tersebut dapat diambil dalam bentuk vektor.
    

\>mget(A,k)


    
    Fungsi berguna lainnya adalah extrema, yang mengembalikan nilai minimal dan maksimal pada setiap baris matriks beserta posisinya.
    

\>ex=extrema(A)


    
    Kita dapat menggunakan ini untuk mengambil nilai maksimal pada setiap baris.
    

\>ex[,3]'


    
    Tentu saja ini sama dengan fungsi max().
    

\>max(A)'


    
    Tetapi dengan mget(), kita dapat mengambil indeks dan menggunakan informasi ini untuk mengambil elemen pada posisi yang sama dari matriks lain.
    

\>j=(1:rows(A))'|ex[,4], mget(-A,j)


    
    ## Fungsi Matriks Lainnya (Membangun Matriks)
    
    Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lainnya. Jika keduanya tidak memiliki jumlah kolom yang sama, matriks yang lebih pendek akan diisi dengan 0.
    

\>v=1:3; v\_v


    
    Demikian pula, kita dapat menyambungkan matriks ke sisi matriks lain secara berdampingan, jika keduanya memiliki jumlah baris yang sama.
    

\>A=random(3,4); A|v'


    
    Jika jumlah barisnya tidak sama, matriks yang lebih pendek diisi dengan 0. Ada satu pengecualian untuk aturan ini. Sebuah bilangan real yang disambungkan ke matriks akan digunakan sebagai kolom yang diisi dengan bilangan real tersebut.
    

\>A|1


    
    Kita dapat membuat matriks dari vektor baris dan vektor kolom.
    

\>[v;v]


    

\>[v',v']


    
    Tujuan utamanya adalah menginterpretasikan vektor ekspresi untuk vektor kolom.
    

\>"[x,x^2]"(v')


    
    Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi berikut.
    

\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    
    Untuk vektor, ada length().
    

\>length(2:10)


    
    Masih banyak fungsi lain yang menghasilkan matriks.
    

\>ones(2,2)


    
    Fungsi ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor dengan bilangan selain 1, gunakan cara berikut.
    

\>ones(5)\*6


    
    Matriks bilangan acak juga dapat dibangkitkan dengan random (distribusi seragam) atau normal (distribusi GauÃŸ).
    

\>random(2,2)


    
    Berikut fungsi berguna lainnya, yang menyusun ulang elemen-elemen matriks ke dalam matriks lain.
    

\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


    
    Dengan fungsi berikut, kita dapat menggunakan fungsi ini dan fungsi dup untuk menulis fungsi rep(), yang mengulang sebuah vektor sebanyak n kali.
    

\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


    
    Mari kita uji.
    

\>rep(1:3,5)


    
    Fungsi multdup() menduplikasi elemen-elemen suatu vektor.
    

\>multdup(1:3,5), multdup(1:3,[2,3,2])


    
    Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu matriks. Artinya, fungsi flipx() membalik secara horizontal.
    

\>flipx(1:5) //membalik elemen2 vektor baris


    
    Untuk rotasi, Euler memiliki rotleft() dan rotright().
    

\>rotleft(1:5) // memutar elemen2 vektor baris


    
    Fungsi khusus adalah drop(v,i), yang menghapus elemen-elemen dengan indeks i dari vektor v.
    

\>drop(10:20,3)


    
    Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen-elemen v, bukan nilai elemennya. Jika Anda ingin menghapus elemen berdasarkan nilainya, Anda perlu mencari elemen tersebut terlebih dahulu. Fungsi indexof(v,x) dapat digunakan untuk mencari elemen x dalam vektor v yang terurut.
    

\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    
    Seperti yang Anda lihat, tidak masalah menyertakan indeks di luar jangkauan (seperti 0), indeks ganda, atau indeks yang tidak terurut.
    

\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    
    Ada beberapa fungsi khusus untuk mengatur diagonal atau membangkitkan matriks diagonal. Kita mulai dengan matriks identitas.
    

\>A=id(5) // matriks identitas 5x5


    
    Kemudian kita atur diagonal bawah (-1) menjadi 1:4.
    

\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


    
    Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan matriks baru sebagai hasil setdiag().
    
    Berikut fungsi yang mengembalikan matriks tri-diagonal.
    

\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a);

\>tridiag(5,1,2,3)


    
    Diagonal suatu matriks juga dapat diambil dari matriks tersebut. Untuk mendemonstrasikannya, kita susun ulang vektor 1:9 menjadi matriks 3x3.
    

\>A=redim(1:9,3,3)


    
    Sekarang kita dapat mengambil diagonalnya.
    

\>d=getdiag(A,0)


    
    Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks memastikan vektor kolom d diterapkan pada matriks baris demi baris.
    

\>fraction A/d'


    
    ## Vektorisasi
    
    Hampir semua fungsi di Euler juga bekerja untuk masukan matriks dan vektor, selama hal itu masuk akal.
    
    Misalnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen vektor atau matriks.
    

\>sqrt(1:3)


    
    Jadi Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah satu cara menggambar grafik fungsi (alternatifnya menggunakan ekspresi).
    

\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampilkan


    
    Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat dibangkitkan dengan mudah.
    
    Pada contoh berikut, kita membangkitkan vektor nilai t[i] dengan jarak 0.1 dari -1 sampai 1. Kemudian kita membangkitkan vektor nilai fungsi
    

<pre class="udf">    $s = t^3 - t$$
</pre>
    

\>t=-1:0.1:1; s=t^3-t


    
    EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang wajar.
    
    Misalnya, vektor kolom dikali vektor baris diperluas menjadi matriks, jika operator diterapkan. Pada contoh berikut, v' adalah vektor yang ditranspose (vektor kolom).
    

\>shortest (1:5)\*(1:5)'


    
    Perhatikan bahwa ini sangat berbeda dari hasil kali matriks. Hasil kali matriks dinyatakan dengan tanda titik "." di EMT.
    

\>(1:5).(1:5)'


    
    Secara default, vektor baris dicetak dalam format ringkas.
    

\>[1,2,3,4]


    
    Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A' menyatakan transpose. Matriks 1x1 dapat digunakan seperti bilangan real.
    

\>v:=[1,2]; v.v', %^2


    
    Untuk mentranspose matriks kita gunakan tanda apostrof.
    

\>v=1:4; v'


    
    Jadi kita dapat menghitung matriks A dikali vektor b.
    

\>A=[1,2,3,4;5,6,7,8]; A.v'


    
    Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dengan v.v'.
    

\>v'.v


    
    v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya adalah vektor 1x1, yang bekerja seperti bilangan real.
    

\>v.v'


    
    Ada juga fungsi norm (bersama banyak fungsi Aljabar Linear lainnya).
    

\>norm(v)^2


    
    Operator dan fungsi mengikuti bahasa matriks Euler. Berikut ringkasan aturannya.
    
    - Fungsi yang diterapkan pada vektor atau matriks diterapkan pada setiap elemen.
    - Operator yang bekerja pada dua matriks berukuran sama diterapkan secara berpasangan pada elemen-elemen matriks tersebut.
    - Jika kedua matriks memiliki dimensi berbeda, keduanya diperluas dengan cara yang wajar sehingga memiliki ukuran yang sama.
    - Misalnya, nilai skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen vektor. Atau matriks dikali vektor (dengan *, bukan .) memperluas vektor ke ukuran matriks dengan menduplikasinya.
    
    Berikut kasus sederhana dengan operator ^.
    

\>[1,2,3]^2


    
    Berikut kasus yang lebih rumit. Vektor baris dikali vektor kolom memperluas keduanya dengan duplikasi.
    

\>v:=[1,2,3]; v\*v'


    
    Perhatikan bahwa hasil kali skalar menggunakan hasil kali matriks, bukan *!
    

\>v.v'


    
    Ada banyak fungsi untuk matriks. Berikut daftar singkatnya. Anda sebaiknya membaca dokumentasi untuk informasi lebih lanjut tentang perintah-perintah ini.
    
    - sum, prod: menghitung jumlah dan hasil kali setiap baris
    - cumsum, cumprod: sama, tetapi secara kumulatif
    - menghitung nilai ekstrem setiap baris
    - extrema: mengembalikan vektor dengan informasi nilai ekstrem
    - diag(A,i): mengembalikan diagonal ke-i
    - setdiag(A,i,v): mengatur diagonal ke-i
    - id(n): matriks identitas
    - det(A): determinan
    - charpoly(A): polinomial karakteristik
    - eigenvalues(A): nilai-nilai eigen
    

\>v\*v, sum(v\*v), cumsum(v\*v)


    
    Operator : membangkitkan vektor baris dengan jarak sama, secara opsional dengan ukuran langkah.
    

\>1:4, 1:2:10


    
    Untuk menyambungkan matriks dan vektor tersedia operator "|" dan "_".
    

\>[1,2,3]|[4,5], [1,2,3]\_1


    
    Elemen matriks dirujuk dengan "A[i,j]".
    

\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    
    Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor. Untuk matriks, ini mengembalikan seluruh baris ke-i dari matriks.
    

\>v:=[2,4,6,8]; v[3], A[3]


    
    Indeks juga dapat berupa vektor baris yang berisi indeks. Tanda : menyatakan semua indeks.
    

\>v[1:2], A[:,2]


    
    Bentuk singkat untuk : adalah menghilangkan indeks sama sekali.
    

\>A[,2:3]


    
    Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses seolah-olah merupakan vektor.
    

\>A{4}


    
    Matriks juga dapat diratakan (flatten) menggunakan fungsi redim(). Hal ini diimplementasikan pada fungsi flatten().
    

\>redim(A,1,prod(size(A))), flatten(A)


    
    Untuk menggunakan matriks sebagai tabel, mari kita atur ulang ke format default, dan menghitung tabel nilai sinus dan cosinus. Perhatikan bahwa sudut secara default dalam radian.
    

\>defformat; w=0Â°:45Â°:360Â°; w=w'; deg(w)


    
    Sekarang kita tambahkan kolom-kolom ke matriks.
    

\>M = deg(w)|w|cos(w)|sin(w)


    
    Dengan bahasa matriks, kita dapat membangkitkan beberapa tabel dari beberapa fungsi sekaligus. Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 sampai n. Kita mendapatkan matriks di mana setiap barisnya adalah tabel t^i untuk satu nilai i. Artinya, matriks tersebut memiliki elemen-elemen
    

<pre class="udf">    $A_{i,j} = t_j^i, \quad 1 \le j \le 5, \quad 1 \le i \le n.$$
</pre>
    

\>t=1:5; n=3; t^(1:n)'


    
    Fungsi yang tidak bekerja untuk masukan vektor sebaiknya "divektorisasi". Hal ini dapat dicapai dengan kata kunci "map" pada definisi fungsi. Dengan demikian fungsi akan dievaluasi untuk setiap elemen dari parameter vektor.
    
    Integrasi numerik integrate() hanya bekerja untuk batas interval skalar. Jadi kita perlu memvektorisasinya.
    

\>function map f(x) := integrate("x^x",1,x)


    
    Kata kunci "map" memvektorisasi fungsi. Sekarang fungsi akan bekerja untuk vektor bilangan.
    

\>f([1:5])


    
    ## Sub-Matriks dan Elemen Matriks
    
    Untuk mengakses elemen matriks, gunakan notasi kurung siku.
    

\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


    
    Kita dapat mengakses satu baris penuh dari matriks.
    

\>A[2]


    
    Untuk vektor baris atau kolom, ini mengembalikan elemen vektor.
    

\>v=1:3; v[2]


    
    Untuk memastikan Anda mendapatkan baris pertama baik pada matriks 1xn maupun mxn, tentukan semua kolom dengan indeks kedua yang kosong.
    

\>A[2,]


    
    Jika indeks berupa vektor indeks, Euler akan mengembalikan baris-baris matriks yang bersesuaian. Di sini kita ingin baris pertama dan kedua dari A.
    

\>A[[1,2]]


    
    Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Tepatnya, kita tidak mengubah A di sini, tetapi menghitung versi A yang diurutkan ulang.
    

\>A[[3,2,1]]


    
    Trik indeks juga berlaku untuk kolom. Contoh ini memilih semua baris A dan kolom kedua dan ketiga.
    

\>A[1:3,2:3]


    
    Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.
    

\>A[:,3]


    
    Atau, biarkan indeks pertama kosong.
    

\>A[,2:3]


    
    Kita juga dapat mengambil baris terakhir A.
    

\>A[-1]


    
    Sekarang mari kita ubah elemen-elemen A dengan menetapkan sub-matriks A ke suatu nilai. Ini benar-benar mengubah matriks A yang tersimpan.
    

\>A[1,1]=4


    
    Kita juga dapat menetapkan nilai pada sebuah baris A.
    

\>A[1]=[-1,-1,-1]


    
    Kita bahkan dapat menetapkan nilai pada sub-matriks jika ukurannya sesuai.
    

\>A[1:2,1:2]=[5,6;7,8]


    
    Selain itu, beberapa pintasan diperbolehkan.
    

\>A[1:2,1:2]=0


    
    Peringatan: Indeks di luar batas mengembalikan matriks kosong, atau pesan kesalahan, tergantung pada pengaturan sistem. Defaultnya adalah pesan kesalahan. Namun ingat bahwa indeks negatif dapat digunakan untuk mengakses elemen matriks dengan menghitung dari belakang.
    

\>A[4]


    
    ## Pengurutan dan Pengacakan
    
    Fungsi sort() mengurutkan vektor baris.
    

\>sort([5,6,4,8,1,9])


    
    Sering kali kita perlu mengetahui indeks vektor yang terurut pada vektor aslinya. Ini dapat digunakan untuk mengurutkan ulang vektor lain dengan cara yang sama. Mari kita acak sebuah vektor.
    

\>v=shuffle(1:10)


    
    Indeks tersebut memuat urutan yang tepat dari v.
    

\>{vs,ind}=sort(v); v[ind]


    
    Ini juga berlaku untuk vektor string.
    

\>s=["a","d","e","a","aa","e"]


    

\>{ss,ind}=sort(s); ss


    
    Seperti yang Anda lihat, posisi entri ganda agak acak.
    

\>ind


    
    Fungsi unique mengembalikan daftar terurut dari elemen-elemen unik suatu vektor.
    

\>intrandom(1,10,10), unique(%)


    
    Ini juga berlaku untuk vektor string.
    

\>unique(s)


    
    ## Aljabar Linear
    
    EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem sparse, atau masalah regresi.
    
    Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers, atau linear fit. Operator A\b menggunakan versi algoritma Gauss.
    

\>A=[1,2;3,4]; b=[5;6]; A\\b


    
    Sebagai contoh lain, kita membangkitkan matriks 200x200 dan jumlah baris-barisnya. Kemudian kita menyelesaikan Ax=b menggunakan matriks invers. Kita mengukur galat sebagai deviasi maksimal semua elemen dari 1, yang tentu saja merupakan solusi yang benar.
    

\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


    
    Jika sistem tidak memiliki solusi, linear fit meminimalkan norma galat Ax-b.
    

\>A=[1,2,3;4,5,6;7,8,9]


    
    Determinan matriks ini adalah 0.
    

\>det(A)


    
    ## Matriks Simbolik
    
    Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan untuk masalah aljabar linear sederhana seperti ini. Kita dapat mendefinisikan matriks untuk Euler dan Maxima dengan &amp;:=, lalu menggunakannya dalam ekspresi simbolik. Bentuk [...] yang biasa untuk mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan matriks simbolik.
    

\>A &= [a,1,1;1,a,1;1,1,a]; $A


    

\>$&det(A), $&factor(%)


    

\>$&invert(A) with a=0


    

\>A &= [1,a;b,2]; $A


    
    Seperti semua variabel simbolik, matriks ini dapat digunakan dalam ekspresi simbolik lainnya.
    

\>$&det(A-x\*ident(2)), $&solve(%,x)


    
    Nilai-nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa vektor dengan dua vektor: nilai eigen dan multiplisitasnya.
    

\>$&eigenvalues([a,1;1,a])


    
    Untuk mengambil vektor eigen tertentu diperlukan pengindeksan yang hati-hati.
    

\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


    
    Matriks simbolik dapat dievaluasi secara numerik di Euler seperti ekspresi simbolik lainnya.
    

\>A(a=4,b=5)


    
    Pada ekspresi simbolik, gunakan with.
    

\>$&A with [a=4,b=5]


    
    Akses ke baris-baris matriks simbolik bekerja seperti pada matriks numerik.
    

\>$&A[1]


    
    Ekspresi simbolik dapat memuat penugasan. Dan itu mengubah matriks A.
    

\>&A[1,1]:=t+1; $&A


    
    Ada fungsi-fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk itu, lihat dokumentasi Maxima atau tutorial tentang Maxima di EMT.
    

\>v &= makelist(1/(i+j),i,1,3); $v


    

\>B &:= [1,2;3,4]; $B, $&invert(B)


    
    Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut tentang Maxima, lihat pengantar Maxima.
    

\>$&invert(B)()


    
    Euler juga memiliki fungsi xinv() yang kuat, yang berusaha lebih keras dan mendapatkan hasil yang lebih eksak.
    
    Perhatikan bahwa dengan &amp;:= matriks B telah didefinisikan sebagai simbolik dalam ekspresi simbolik dan sebagai numerik dalam ekspresi numerik. Jadi kita dapat menggunakannya di sini.
    

\>longest B.xinv(B)


    
    Misalnya, nilai-nilai eigen A dapat dihitung secara numerik.
    

\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    
    Atau secara simbolik. Lihat tutorial tentang Maxima untuk rincian hal ini.
    

\>$&eigenvalues(@A)


    
    ## Nilai Numerik dalam Ekspresi Simbolik
    
    Ekspresi simbolik hanyalah string yang berisi ekspresi. Jika kita ingin mendefinisikan nilai baik untuk ekspresi simbolik maupun ekspresi numerik, kita harus menggunakan "&amp;:=".
    

\>A &:= [1,pi;4,5]


    
    Masih ada perbedaan antara bentuk numerik dan bentuk simbolik. Ketika matriks dipindahkan ke bentuk simbolik, pendekatan pecahan untuk bilangan real akan digunakan.
    

\>$&A


    
    Untuk menghindari hal ini, ada fungsi "mxmset(variabel)".
    

\>mxmset(A); $&A


    
    Maxima juga dapat menghitung dengan bilangan floating point, bahkan dengan bilangan floating besar (big float) dengan 32 digit. Namun, evaluasinya jauh lebih lambat.
    

\>$&bfloat(sqrt(2)), $&float(sqrt(2))


    
    Presisi bilangan floating point besar dapat diubah.
    

\>&fpprec:=100; &bfloat(pi)


    
    Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun menggunakan "@var". Perhatikan bahwa ini hanya diperlukan jika variabel tersebut didefinisikan dengan ":=" atau "=" sebagai variabel numerik.
    

\>B:=[1,pi;3,4]; $&det(@B)


    
    ## Demo - Suku Bunga
    
    Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk perhitungan suku bunga. Kita melakukannya secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat digunakan untuk menyelesaikan masalah kehidupan nyata.
    
    Anggaplah Anda memiliki modal awal sebesar 5000 (katakanlah dalam dolar).
    

\>K=5000


    
    Sekarang kita asumsikan suku bunga 3% per tahun. Mari kita tambahkan satu kali bunga dan hitung hasilnya.
    

\>K\*1.03


    
    Euler juga memahami sintaks berikut.
    

\>K+K\*3%


    
    Tetapi lebih mudah menggunakan faktor
    

\>q=1+3%, K\*q


    
    Untuk 10 tahun, kita cukup mengalikan faktor-faktornya dan mendapatkan nilai akhir dengan bunga majemuk.
    

\>K\*q^10


    
    Untuk keperluan kita, kita dapat mengatur format menjadi 2 digit setelah tanda desimal.
    

\>format(12,2); K\*q^10


    
    Mari kita cetak hasil yang dibulatkan ke 2 digit dalam sebuah kalimat lengkap.
    

\>"Mulai dari " + K + "$ Anda mendapatkan " + round(K\*q^10,2) + "$."


    
    Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 sampai tahun ke-9? Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis perulangan, cukup masukkan
    

\>K\*q^(0:10)


    
    Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 mengembalikan vektor bilangan bulat.
    

\>short 0:10


    
    Kemudian semua operator dan fungsi di Euler dapat diterapkan pada vektor elemen demi elemen. Jadi
    

\>short q^(0:10)


    
    adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan dengan K, dan kita mendapatkan vektor nilai.
    

\>VK=K\*q^(0:10);


    
    Tentu saja, cara realistis untuk menghitung suku bunga ini adalah dengan membulatkan ke sen terdekat setelah setiap tahun. Mari kita tambahkan fungsi untuk itu.
    

\>function oneyear (K) := round(K\*q,2)


    
    Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.
    

\>longest oneyear(1234.57), longest 1234.57\*q


    
    Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus melakukan perulangan sepanjang tahun. Euler menyediakan banyak solusi untuk ini. Cara termudah adalah fungsi iterate, yang mengiterasi suatu fungsi sebanyak beberapa kali.
    

\>VKr=iterate("oneyear",5000,10)


    
    Kita dapat mencetaknya dengan cara yang ramah, menggunakan format dengan tempat desimal tetap.
    

\>VKr'


    
    Untuk mengambil elemen tertentu dari vektor, kita gunakan indeks dalam kurung siku.
    

\>VKr[2], VKr[1:3]


    
    Mengejutkannya, kita juga dapat menggunakan vektor indeks. Ingat bahwa 1:3 menghasilkan vektor [1,2,3]. Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuh.
    

\>VKr[-1], VK[-1]


    
    Perbedaannya sangat kecil.
    
    ## Menyelesaikan Persamaan
    
    Sekarang kita gunakan fungsi yang lebih lanjut, yang menambahkan sejumlah uang tertentu setiap tahun.
    

\>function onepay (K) := K\*q+R


    
    Kita tidak perlu menentukan q atau R pada definisi fungsi. Hanya ketika kita menjalankan perintahnya, kita harus mendefinisikan nilai-nilai tersebut. Kita pilih R=200.
    

\>R=200; iterate("onepay",5000,10)


    
    Bagaimana jika kita mengambil jumlah yang sama setiap tahun?
    

\>R=-200; iterate("onepay",5000,10)


    
    Kita lihat bahwa uangnya berkurang. Jelas, jika kita hanya mendapat bunga 150 pada tahun pertama, tetapi mengambil 200, kita kehilangan uang setiap tahun.
    
    Bagaimana kita menentukan berapa tahun uang itu akan bertahan? Kita harus menulis perulangan untuk ini. Cara termudah adalah mengiterasi cukup lama.
    

\>VKR=iterate("onepay",5000,50)


    
    Dengan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan cara berikut.
    

\>min(nonzeros(VKR<0))


    
    Alasannya adalah nonzeros(VKR&lt;0) mengembalikan vektor indeks i di mana VKR[i]&lt;0, dan min menghitung indeks minimal.
    
    Karena vektor selalu dimulai dengan indeks 1, jawabannya adalah 47 tahun.
    
    Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima kondisi akhir sebagai argumen. Kemudian fungsi akan mengembalikan nilai dan banyaknya iterasi.
    

\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


    
    Mari kita coba menjawab pertanyaan yang lebih ambigu. Anggaplah kita tahu bahwa nilainya 0 setelah 50 tahun. Berapakah suku bunganya?
    
    Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah, kita akan menurunkan rumus yang diperlukan. Kemudian Anda akan melihat bahwa tidak ada rumus sederhana untuk suku bunga. Tetapi untuk saat ini, kita mengincar solusi numerik.
    
    Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali. Kita tambahkan semua parameter ke fungsi ini.
    

\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


    
    Iterasinya sama seperti di atas
    

<pre class="udf">    $x_{n+1} = x_n \cdot \left(1+\frac{P}{100}\right) + R$$
</pre>
    
    Tetapi kita tidak lagi menggunakan nilai global R dalam ekspresi kita. Fungsi seperti iterate() memiliki trik khusus di Euler. Anda dapat meneruskan nilai variabel dalam ekspresi sebagai parameter titik koma. Dalam hal ini P dan R.
    
    Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil indeks [-1]. Mari kita coba.
    

\>f(5000,-200,3,47)


    
    Sekarang kita dapat menyelesaikan masalah kita.
    

\>solve("f(5000,-200,x,50)",3)


    
    Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya adalah 3,15% per tahun. Kita mengambil nilai awal 3% untuk algoritma. Fungsi solve() selalu memerlukan nilai awal.
    
    Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan berikut: Berapa banyak yang dapat kita ambil per tahun sehingga modal awal habis setelah 20 tahun dengan asumsi suku bunga 3% per tahun?
    

\>solve("f(5000,x,3,20)",-200)


    
    Perhatikan bahwa Anda tidak dapat menyelesaikan untuk banyaknya tahun, karena fungsi kita mengasumsikan n adalah bilangan bulat.
    
    ### Solusi Simbolik untuk Masalah Suku Bunga
    
    Kita dapat menggunakan bagian simbolik Euler untuk mempelajari masalah ini. Pertama kita definisikan fungsi onepay() secara simbolik.
    

\>function op(K) &= K\*q+R; $&op(K)


    
    Sekarang kita dapat mengiterasikannya.
    

\>$&op(op(op(op(K)))), $&expand(%)


    
    Kita melihat sebuah pola. Setelah n periode kita memiliki
    

<pre class="udf">    $K_n = q^n K + R(1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R$$
</pre>
    
    Rumus tersebut adalah rumus jumlah deret geometri, yang dikenal oleh Maxima.
    

\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


    
    Ini agak rumit. Jumlah dievaluasi dengan flag "simpsum" untuk menyederhanakannya menjadi hasil bagi. Mari kita buat fungsi untuk ini.
    

\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


    
    Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya. Tetapi lebih efektif.
    

\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


    
    Sekarang kita dapat menggunakannya untuk menanyakan waktu n. Kapan modal kita habis? Tebakan awal kita adalah 30 tahun.
    

\>solve("fs(5000,-330,3,x)",30)


    
    Jawaban ini mengatakan bahwa nilainya akan menjadi negatif setelah 21 tahun.
    
    Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus pembayaran. Anggaplah kita mendapat pinjaman sebesar K, dan membayar n kali angsuran sebesar R (dimulai setelah tahun pertama) dengan sisa utang Kn (pada saat pembayaran terakhir). Rumus untuk ini jelas
    

\>equ &= fs(K,R,P,n)=Kn; $&equ


    
    Biasanya rumus ini diberikan dalam bentuk
    

<pre class="udf">    $i = \frac{P}{100}$$
</pre>
    

\>equ &= (equ with P=100\*i); $&equ


    
    Kita dapat menyelesaikan untuk besar angsuran R secara simbolik.
    

\>$&solve(equ,R)


    
    Seperti yang Anda lihat dari rumusnya, fungsi ini mengembalikan galat floating point untuk i=0. Euler tetap menggambarkannya.
    
    Tentu saja, kita memiliki limit berikut.
    

\>$&limit(R(5000,0,x,10),x,0)


    
    Jelas, tanpa bunga kita harus membayar kembali 10 angsuran sebesar 500.
    
    Persamaan tersebut juga dapat diselesaikan untuk n. Tampilannya lebih rapi jika kita menerapkan sedikit penyederhanaan.
    

\>fn &= solve(equ,n) | ratsimp; $&fn


# SOAL DAN LATIHAN

## Perhitungan Dasar & Variabel



Kelompok 1: Perhitungan Dasar &amp; Variabel (Basic Computation &amp;
Variables)


1. Soal:Hitunglah volume kerucut yang memiliki jari-jari r = 2 dan
tinggi h = 4$menggunakan rumus


\> r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Penjelasan Output: EMT mendefinisikan nilai variabel r=2 dan h=4
secara internal. Tanda titik koma ; menyembunyikan penampakan nilai
variabel tersebut, kemudian EMT langsung mengevaluasi dan menampilkan
hasil perkalian


2. Evaluasi fungsi trigonometri 


\> sqrt(sin(10°)/cos(20°))


    0.429875017772

Penjelasan Output: EMT mengonversi sudut




menjadi radian secara otomatis menggunakan simbol derajat °, lalu
menghitung rasio sinus terhadap kosinus dan mengekstrak akar
kuadratnya.


3. Hitunglah ekspresi pecahan bertingkat berikut:


\> ((1/7+1/8+2)/(1/3+1/2))^2\*pi


    23.2671801626

Penjelasan Output: EMT mendahulukan komputasi pembilang




dan penyebut




di dalam kurung, membaginya, menguadratkan hasilnya, dan mengalikannya
dengan konstanta


4. Ubahlah hasil penjumlahan pecahan




ke dalam bentuk pecahan biasa desimal dan bentuk pecahan rasional.


\> 1/3+1/7, fraction %


    0.47619047619
    10/21

Penjelasan Output: Baris pertama menampilkan hasil penjumlahan berupa
bilangan desimal titik mengambang. Operator fraction % merujuk pada
hasil perhitungan terakhir (%) dan mengonversinya secara tepat menjadi
bentuk pecahan murni 


5. Soal:Hitunglah perkalian bentuk aljabar berikut secara simbolik:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## Perhitungan Matriks dan Sistem Aljabar LinearSoal



2.1 (Determinan &amp; Invers):


Tujuan: Menentukan determinan dan invers dari matriks




Alasan Penggunaan Kode: determinant(A1) menghitung




Perhitungan invers membutuhkan pembagian dengan determinan, yang
dieksekusi otomatis secara eksak menggunakan invert(A1)


\>$A1 := matrix([4, 7], [2, 6])

\>det(A1)


    Variable or function A1 not found.
    Error in:
    det(A1) ...
          ^

\>$invert(A1)


Soal 2.2 (Perkalian Matriks 3x3):


Tujuan: Mengalikan dua matriks berukuran 3x3 




Alasan Penggunaan Kode: Operator perkalian matriks pada moda Maxima di
EMT adalah titik (.), bukan asterisk (*). Penggunaan . memastikan
bahwa yang dilakukan adalah perkalian matriks (baris kali kolom),
bukan perkalian element-wise.


\>$A2 := matrix([1, 2, 0], [3, -1, 4], [0, 5, 2])

\>$B2 = matrix([2, 0, 1], [-1, 3, 0], [4, 1, -2])

\>$A2 . B2


Soal 2.3 (Uji Simetri Matriks):


Tujuan: Memeriksa apakah matriks A_3 simetris 




Alasan Penggunaan Kode: transpose(A3) membalik baris menjadi kolom.
Fungsi is(A3 = transpose(A3)) mengevaluasi kesamaan struktur tersebut
dan mengembalikan nilai boolean (true/false).


\>$A3 := matrix([2, 5, -1], [5, 4, 3], [-1, 3, 0])

\>$A3 = transpose(A3)


Soal 2.4 (Sistem Persamaan Linear 3 Variabel):


Tujuan: Mencari solusi x, y, z dari sistem linear 3 variabel.


Alasan Penggunaan Kode: Perhitungan manual dengan eliminasi Gauss
rawan kesalahan tanda. Fungsi lsolve(persamaan, variabel)
menyelesaikan SPL secara aljabar eksak menggunakan analisis matriks
secara otomatis.


\>&eqs2 := [2\*x + y - z = 8, -3\*x - y + 2\*z = -11, -2\*x + y + 2\*z = -3]


    
           [- z + y + 2 x = 8, 2 z - y - 3 x = - 11, 2 z + y - 2 x = - 3]
    

\>&solve([2\*x + y - z = 8, -3\*x - y + 2\*z = -11, -2\*x + y + 2\*z = -3], [x, y, z])


    
                          [[x = 2, y = 3, z = - 1]]
    

Soal 2.5 (Nilai Eigen dan Vektor Eigen):


Tujuan: Menentukan nilai eigen 




dan vektor eigen dari matriks A_5.


Alasan Penggunaan Kode: eigenvectors(A5) menyelesaikan persamaan
karakteristik 




dan mengembalikan daftar nilai eigen beserta multiplisitas dan vektor
eigennya sekaligus.


\>&A5 := matrix([5, 2],[2, 2])


    
                                   [ 5  2 ]
                                   [      ]
                                   [ 2  2 ]
    

\>&eigenvectors(A5)


    
                                           1
                  [[[6, 1], [1, 1]], [[[1, -]], [[1, - 2]]]]
                                           2
    

## Penyelesaian Persamaan Kuadrat Secara Simbolik



Soal 3.1 (Akar Persamaan Kuadrat Standar):


Tujuan: Menyelesaikan 




Alasan Penggunaan Kode: Fungsi solve(persamaan, x) menganalisis
suku-suku persamaan kuadrat dan memberikan akar-akar aljabar eksak 


\>$&sol3\_1 := solve(x^2 - 7\*x + 12 = 0, x)


Soal 3.2 (Persamaan Kuadrat Berparameter):


Tujuan: Menyelesaikan 




dalam bentuk parameter a.


Alasan Penggunaan Kode: Maxima mendukung komputasi simbolik. solve
dapat memperlakukan a sebagai konstanta simbolik dan mengekspresikan x
menggunakan rumus kuadrat (rumus ABC) dalam variabel a.


\>$&


    

3.3 (Akar Kompleks/Imajiner):


Tujuan: Menyelesaikan 




yang memiliki diskriminan negatif.


Alasan Penggunaan Kode: solve secara otomatis menangani nilai
diskriminan D &lt; 0 dan mengembalikan jawaban dalam unit imajiner i
tanpa menghasilkan kesalahan runtime.


\>$&


    sol3_3 := solve(2*x^2 + 3*x + 5 = 0, x) 

3.4 (Penyederhanaan Persamaan Kuadrat):


Tujuan: Menyelesaikan 




Alasan Penggunaan Kode: Pengguna tidak perlu menguraikan dan
menyederhanakan bentuk kuadrat secara manual. Maxima secara otomatis
memperluas (expand) dan menyederhanakan suku-suku tersebut sebelum
mengeksekusi pencarian akar.


\>$&eq3\_4 := (x - 2)^2 + 3\*(x + 1) = 10

\>$&sol3\_4 := solve(eq3\_4, x) 

\>$&eq3\_5 := 3\*x^2 - 5\*x + 2


Soal 3.5 (Perhitungan Diskriminan):Tujuan: Menentukan nilai




dari




Alasan Penggunaan Kode: Fungsi coeff(ekspresi, variabel, pangkat)
digunakan untuk mengambil koefisien a, b, c secara dinamis dari bentuk
polinomial tanpa perlu mengekstrak angka secara manual.


\>$&disc3\_5 := coeff(eq3\_5, x, 1)^2 - 4\*coeff(eq3\_5, x, 2)\*coeff(eq3\_5, x, 0)


NAMA Sheva hendra syahputra


NIM 25030630099


