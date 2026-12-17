================
**Fonksiyonlar**
================

Bu bölümde prosedürel programlamanın yapı taşları olan fonksiyonlaron Rust'taki kullanımları üzerinde duracağız 

Fonksiyonların Tanımlanması
===========================

Rust'ta bir fonksiyon tanımlamanın temel genel biçimi şöyledir:

.. code-block:: text

    fn <fonksiyon_ismi>([parametre_bildirimleri]) [ -> <geri_dönüş_değerinin_türü>] {
        //...
    }

Bu temel bir genel biçimdir. Fonksiyon tanımlamanın genel biçiminde henüz üzerinde durmayacağımız bazı ayrıntılar da
vardır. Şimdi bu temel genel biçim üzerinde duralım. Bir fonksiyon tanımlarken tanımlamanın başında ``fn`` anahtar
sözcüğü bulundurulmaktadır. Bu ``fn`` anahtar sözcüğünü fonksiyon ismi izler. Fonksiyon isminden sonra parantezler içerisinde 
parametrelerin bildirimi yapılmaktadır.  Ancak bir fonksiyon parametreye sahip olmak zorunda değildir.  Fonksiyon parametreye sahip 
değilse parametre parantezinin içi boş bırakılmaktadır. Bir fonksiyonun onu çağıran fonksiyona ilettiği değere 
*geri dönüş değeri (return value)* denildiğini biliyorsunuz. Fonksiyonların geri dönüş değerlerinin türleri Rust'ta 
fonksiyonun parametre parantezinden sonra ``->`` atomu ve tür ile belirtilmektedir. 

.. admonition:: Terminolojiye İlişkin Not
   :class: note

   Burada terminoloji konusunda bir noktaya dikkat çekmek istiyoruz. Programlama dillerinde genel olarak fonksiyonun
   dış dünyadan aldığı değerlerin aktarıldığı değişkenlere *parametre (parameter)* denilmektedir. Yani tek başına
   *parametre* terimi zaten değişken belirtmektedir. Ancak biz kitabımızda *parametre* terimi yerine çoğu kez
   *parametre değişkeni* terimini kullanmayı tercih edeceğiz.

Örneğin:

.. code-block:: rust

    fn foo() -> i32 {
        //...
    }

Burada ``foo`` fonksiyonu parametreye sahip değildir ve geri dönüş değeri ``i32`` türündendir. Tabii fonksiyonlar
değer geri döndürmek zorunda değildir. Bu durumda parametre parantezinden sonra geri dönüş değeri belirtilmez.
Örneğin:

.. code-block:: rust

    fn bar() {
        //...
    }

Burada fonksiyonun geri dönüş değeri yoktur. C'de fonksiyonun geri dönüş değerinin olmadığını belirtmek için void
anahtar sözcüğünün kullanıldığını anımsayınız. Örneğin:

.. code-block:: c

   void bar(void)
   {
       //...
   }

Rust'ta böyle bir void anahtar sözcüğü yoktur. Ancak onun yerine ``()`` ile temsil edilen ve ismine *birim (unit)* ya da
*birim türü (unit type)* denilen boş demet sentaksı kullanılmaktadır. Örneğin:

.. code-block:: rust

   fn bar() -> () {
       //...
   }

Fonksiyonun geri dönüş değerinin türünün belirtilmemesiyle ``-> ()`` biçiminde belirtilmesi tamamen aynı anlama
gelmektedir. Aslında Rust'ta bu birim türü boş bir *demet (tuple)* belirtmektedir. Örneğin:

.. code-block:: rust

   let s: (i32, i32) = (10, 20);

Burada s iki elemanlı bir demettir. s'in türü de (i32, i32) biçiminde ifade edilmektedir. Örneğin:

.. code-block:: rust

   let s: () = ();

Burada ``s`` elemanı olmayan (yani sıfır elemanlı) bir demet türündendir. ``s``'nin değeri de ``()`` biçiminde ifade
edilmektedir. Rust'ta ``()`` atomları tür bağlamında kullanıldığında bir tür belirtmekte, ifade bağlamında
kullanılırken birim türünden değer belirtmektedir.


.. admonition:: Rust Yazım Geleneğine İlişkin Not
   :class: note

    C ve C++ programcılarının büyük çoğunluğu (fakat hepsi değil) fonksiyonların ana bloklarındaki küme parantezlerini
    genellikle aşağı satırın başında açarlar. Örneğin:

    .. code-block:: c

        void foo(void)
        {
            //...
        }

    Fakat Rust'ta ana blok küme parantezinin aynı satırda açılması bir gelenek biçiminde yerleşmiştir. Örneğin:

    .. code-block:: rust

        fn foo() {
            //...
        }

    Biz Derneğimizde hangi programlama dilinde çalışıyorsa o dilin geleneklerine uygun bir kod yerleşimi kullanıyoruz. Dolayısıyla
    Rust kodlarında fonksiyonun ana bloğunun kğme parantezini aynı satırda açacağız. 

Fonksiyonların Çağrılması
=========================

Rust'ta fonksiyonlar diğer pek çok dildeki gibi ``()`` operatörü kullanılarak çağrılmaktadır.

.. code-block:: text

   fonksiyon_ismi([argüman_listesi])

Örneğin:

.. code-block:: rust

   foo();

Fonksiyon parametreye sahipse parametre sayısı kadar argüman geçilmelidir. Argümanlar ifadelerden (expression)
oluşturulmaktadır. Örneğin:

.. code-block:: rust

    bar(10, 20, 30);

Burada fonksiyon üç parametreye sahip olduğu için çağrım sırasında üç argüman kullanılmıştır. Argümanların diğer pek
çok dilde olduğu gibi ``,`` atomu ile birbirinden ayrıldığına dikkat ediniz.

Rust nesne yönelimli bir programlama dili olmasa da Rust'ta metot kavramı da vardır. Bir türe ilişkin fonksiyonlara
metot denilmektedir. Rust'ta Fonksiyon kavramı türle ilişkili olmayan yordamlar için metot ise türle ilişkili olan
yordamlar için kullanılmaktadır. Bir fonksiyon doğrudan modül ve fonksiyon ismi belirtilerek çağrılmaktadır:

.. code-block:: text

   fonksiyon_ismi([argüman_listesi]);

Örneğin:

.. code-block:: rust

   foo(10, 20, 30);

Ancak metotlar ilişkili oldukları tür türünden bir değişken ya da değerle nokta operatörü kullanılarak çağrılmaktadır:

.. code-block:: text

   <değişken_ya_da_değer>.metot_ismi([argüman listesi]);

Örneğin:

.. code-block:: rust

   a.foo(10, 20, 30);

Burada ``a`` değişkeni ``foo`` metodunun içinde bulunduğu tür türündendir. Görüldüğü gibi metotlar doğrudan değil metodun
ilişkin olduğu tür türünden değişken ya da değerle çağrılmaktadır.

Metotlar konusunu *yapılar (structures)* konusu içerisinde ayrıntılı bir biçimde ele alacağız.

Fonksiyonların Geri Dönüş Değerlerinin Oluşturulması
====================================================

Rust'ta fonksiyonların geri dönüş değerleri diğer pek çok dilde olduğu gibi ``return`` deyimiyle oluşturulmaktadır 
return deyiminin genel biçimi şöyledir:

.. code-block:: text

   return [ifade];

``return`` deyimi hem fonksiyonu sonlandırır hem de geri dönüş değerini oluşturur. Eğer fonksiyonun geri dönüş değeri yoksa
(yani geri dönüş değeri *birim (unit)* türündense) ``return`` anahtar sözcüğünün yanına bir ifade yazılmayabilir. Bu durumda
örneğin:

.. code-block:: rust

   return;

kullanımı ile aşağıdaki kullanım tamamen eşdeğerdir:

.. code-block:: rust

   return ();

Rust *katı tür kontrolüne sahip (strict type checking)* bir programlama dili olduğu için ``return`` ifadesi ile fonksiyonun 
geri dönüş değerinin aynı türden olması gerekir. Benzer biçimde fonksiyonun geri dönüş değeri hangi türdense onun aynı türden 
bir seğişkene atanması gerekir. Örneğin:

.. code-block:: rust

   fn main() {
       let result: i32;

       result = foo();
       println!("{}", result);     // 100
   }

   fn foo() -> i32 {
       println!("foo");
       return 100;
   }

Tabii burada biz türü ``let`` deyiminde belirtmek zorunda değiliz. Derleyici ``foo`` fonksiyonunun geri dönüş
değerinin ``i32`` türünden olduğunu bildiği için result türünün de ``i32`` olduğu sonucunu çıkarabilmektedir:

.. code-block:: rust

    fn main() {
        let result;

        result = foo();
        println!("{}", result);     // 100
    }

Aslında bu işlemi ilkdeğer verme biçiminde de yapabilirdik:

.. code-block:: rust

    fn main() {
        let result = foo();

        println!("{}", result);     // 100
    }

.. admonition:: Eğitimsel Not
   :class: note

    Biz kitabımızda bir süre eğitimsel gerekçeyle değişkenlerin türlerini ``let`` deyiminde açıkça belirteceğiz. Sonra yavaş
    yavaş bundan vazgeçeceğiz.

Tabii diğer pek çok dilde olduğu gibi Rust'ta da fonksiyonun geri dönüş değerinin olması onu kullanmayı zorunlu hale 
getirmemektedir. Örneğin:

.. code-block:: rust

   fn main() {
       foo();          // geçerli, fonksiyonun geri dönüş değerini kullanmak zorunda değiliz
   }

   fn foo() -> i32 {
       println!("foo");
       return 100;
   }

Bazı *statik analiz araçları* bu tür durumlarda uyarı üretebilmektedir. Bundan kaçınmak için ``_`` ile temsil edilen ve
yer tutucu olarak kullanılan isme bağlama yapabilirsiniz. Örneğin:

.. code-block:: rust

   let _ = foo();

Temel türleri görürken ``!`` ile temsil edilen *never* isimli bir tür de görmüştük. Bu tür fonksiyonların geri dönüş
değerlerinde kullanıldığında fonksiyonların geri dönmeyeceği anlamına geliyordu. Örneğin:

.. code-block:: rust

   fn foo() -> ! {
       //...
   }

Burada ``foo`` fonksiyonu çağrıldığında akış bu fonksiyondan geri dönmeyecektir. Yani fonksiyonu yazan kişi derleyiciye
fonksiyonun geri dönmeyeceği sözünü vermektedir. Ancak programcı bu sözünde durmazsa derleme aşamasında error oluşur.
Örneğin:

.. code-block:: rust

   fn foo() -> ! {
       println!("foo");
   }

Burada programcı ``foo`` fonksiyonu çağrıldığında fonksiyonun geri dönmeyeceği sözünü vermiştir. Ancak bu sözü yerine
getirmemiştir. Buradaki ``foo`` fonksiyonu çağrıldığında fonksiyon geri dönecektir. Bu nedenle bu fonksiyonda derleme
sırasında error oluşacaktır. Örneğin:

.. code-block:: rust

   fn foo() -> ! {
       loop {
       }
   }

``loop`` deyimi sonsuz döngü oluşturmaktadır. (Biz bu kitabımızda deyimi kontrol deyimlerini anlattığımız bölümde ele alacağız.) 
Dolayısıyla burada ``foo`` fonksiyonu geri dönmeyecektir. Programcı verdiği sözü tutmuştur. Örneğin:

.. code-block:: rust

   fn foo() -> ! {
       println!("foo");
       std::process::exit(0);
   }

Burada ``foo`` içerisinde ``exit`` fonksiyonu ile program sonlandırılmıştır. ``exit`` fonksiyonu da ``!`` geri dönüş
değerine sahiptir. Dolayısıyla derleyici ``exit`` fonksiyonu geri dönmediği için ``foo`` fonksiyonun da geri
dönmeyeceğini anlar. Kod geçerli olarak derlenir.

Bir fonksiyonun geri dönmeyeceği bilgisi derleyicinin o fonksiyon için daha kısa bir kod üretmesini sağlamaktadır. C++'a
bu özellik resmi olarak C++11 ile eklenen ``[[noreturn]]`` özniteliği ile gelmiştir. Örneğin:

.. code-block:: cpp

   [[noreturn]] void foo()
   {
       //...

       exit(0);
   }

C11 ile C'ye ``_Noreturn`` anahtar sözcüğü eklenmiştir. Ancak C23 ile birlikte C'ye de C++'taki gibi öznitelikler
(attributes) eklenince bu işlem artık C'de de C++'ta olduğu gibi ``[[noreturn]]`` ile yapılabilmektedir.

Rust'ta never türü *akış geriye gelmeyecek* anlamına geldiği için never türünden herhangi bir türe otomatik dönüştürme
vardır. Örneğin:

.. code-block:: rust

   fn main() {
       let a: i32;

       a = foo();      // geçerli
       //...
   }

   fn foo() -> ! {
       println!("foo");
       std::process::exit(0);
   }

Burada ``foo`` fonksiyonun geri dönüş değeri ``never`` türündendir. ``Never`` türü de *fonksiyon geriye dönmeyecek* anlamına
gelir. Akış zaten geriye dönmeyeceğine göre ``foo()`` çağrım ifadesinin herhangi bir türe atanmasında sakınca
görülmemiştir.

Rust'ta geri dönüş değerinin türü ``!`` olan yani geri dönmeyen fonksiyonlara *ıraksak (divergent)* fonksiyonlar da denilmektedir. 
Biz kitabımızda bu terimi de kullanacağız.

Fonksiyon Tanımlamalarında Sıra
===============================

Rust'ta fonksiyonlar *Öğe (Item)* denilen bir sentaks grubuna ilişkindir. Genel olarak öğelerde tanımlama sırasının bir
önemi yoktur. Yani biz örneğin bir fonksiyonu aşağıda tanımlayıp onu yukarıda çağırabiliriz. Halbuki C ve C++'ta
derleyici derleme işlemini yukarıdan aşağıya doğru yapmaktadır. Bu dillerde bir değişken görüldüğünde onun daha önce
bildirimininde  görülmüş olması gerekir. (Bu nedenle C ve C++'ta eğer çağrılan fonksiyon çağıran fonksiyonun daha
altında tanımlanmışsa çağırma noktasının yukarısında bir yerde *prototip bildirimi* yapılmalıdır.) Ancak modern dillerin 
hemen hepsinde bu kısıtlama artık kaldırılmıştır. Örneğin aşağıdaki gibi bir tanımlama ve çağırma C'de ve C++'ta geçerli değildir:

.. code-block:: c

   int main(void)
   {
       foo();          // geçersiz!
   }

   void foo(void)
   {
       //...
   }

Çünkü derleyici yukarıdan aşağıya doğru kodu derlerken ``foo`` çağrısına geldiğinde henüz ``foo`` hakkında bir bilgi
edinememiştir. (*C90*'da bu kuralda bazı ayrıntıların olduğunu anımsayınız.) Halbuki bunun eşdeğeri Rust'ta geçerlidir:

.. code-block:: rust

   fn main() {
       foo();          // geçerli
   }

   fn foo() {
       //...
   }

Parametre Değişkenleri
======================

Rust'ta fonksiyonların parametre değişkenleri parametre parantezinin içerisinde bir argüman listesi biçiminde
bildirilmektedir:

.. code-block:: text

   <değişken_ismi>: <tür>, <değişken_ismi>: <tür>[, ...]

Örneğin:

.. code-block:: rust

   fn add(a: i32, b: i32) -> i32 {
       return a + b;
   }

Burada ``add`` fonksiyonunun iki parametre değişkeni vardır. Fonksiyon da iki parametresinin toplamını geri
döndürmektedir.

Aslında Rust'ta fonksiyonların parametre değişkenleri yalnızca bir değişken biçiminde değil genel olarak *çürütülemez
(irrefutable)* kalıplar biçiminde de oluşturulabilmektedir. Kalıplar (*patterns*) Rust'ta oldukça ayrıntılı bir konudur.
Bu konu kitabızda çeşitli bölümlerde ele elınmaktadır.

Parametre Değişkenlerinin Değiştirilebilirliği
----------------------------------------------

Rust'ta fonksiyonların parametre değişkenleri yine varsayılan durumda *değiştirilemez (immutable)* biçimdedir. Örneğin:

.. code-block:: rust

   fn foo(a: i32) {
       //...
       a = 10;         // error!
       //...
   }

Burada ``a`` parametre değişkeni değiştirilemez durumda olduğu için error oluşacaktır. Eğer parametre değişkeninin
değiştirilmesi isteniyorsa ``mut`` yapılmalıdır. Örneğin:

.. code-block:: rust

   fn foo(mut a: i32) {
       //...
       a = 10;         // geçerli
       //...
   }

Ancak Rust'ta parametre değişkeninin ``mut`` yapılması genel olarak iyi bir teknik kabul edilmemektedir. Bu durum
fonksiyonun imzasını değiştirmekte ve yeni başlayanları tereddüt içerisinde bırakabilmektedir. Rust'ta parametre
değişkenini ``mut`` yapma yerine *gölgeleme (shadowing)* ile aynı isimli yeni bir ``mut`` yerel değişken oluşturması 
yöntemi tercih edilmektedir. Örneğin:

.. code-block:: rust

   fn foo(a: i32) {
       let mut a = a;          // doğru teknik
       //...

       a = 10;
       //...
   }

*Gölgeleme (shadowing)* konusunı ileride açıklayacağız.

İfadesel Diller ve Blok İfadeleri
=================================

``if`` gibi, ``switch`` gibi deyimlerin de birer ifade gibi kullanılabildiği programlama dillerine *ifadesel diller (expression
languages)* ya da *ifade tabanlı diller (expression-based languages)* ya da *ifade yönelimli diller (expression-oriented languages)*
denilmektedir. C ve C++, Java ve C# gibi diller bu bağlamda ifadesel diller değildir. İfadesel dillerde
deyimler birer değer de üretmektedir. Dolayısıyla bu dillerde deyimlerin ürettikleri değerler başka ifadelerin içerisinde
kullanılabilmekte ve değişkenlere atanabilmektedir. Örneğin:

.. code-block:: text

   x = if (koşul) {
       //...
   }
   else {
       //..
   }

Böyle bir kullanım C'de ve C++'ta geçerli değildir ancak ifadesel dillerde geçerlidir. Yeni ve modern dillerin çoğu
ifadesel özelliklere sahip olarak tasarlanmaktadır. Örneğin Swift, Kotlin gibi yeni diller, Ruby, Haskell, Scheme gibi
eski diller bu özelliklere sahiptir. İşte bu bağlamda Rust da ifadesel bir dildir. Dolayısıyla Rust'ta biz deyimlerin
ürettiği değerleri yukarıdaki örnekte olduğu gibi kullanabiliriz.

C'de ve C++'ta olduğu gibi Rust'ta da bloklar bir deyim belirtmektedir. Rust'ta bloklara *blok deyimi (block statement)* ya da
*block ifadesi (block expression)* denilmektedir. Biz kitabımızda bağlama göre bazen *blok deyimi* bazen de *blok ifadesi*
terimini kullanacağız. Rust'ta bir blok deyimi çalıştırılırken bu blok içerisindeki deyimler sırasıyla tek tek çalıştırılır, 
blok deyimi de bloğun sonundaki ifadenin değerini üretir. İfade (expression) kavramı izleyen bölümlerde ele alınacağı 
gibi ``;`` atomunu içermemektedir. Örneğin:

.. code-block:: rust

   let x: i32;

   x = {
       println!("one");
       println!("two");
       println!("three");
       100
   };

Burada ``x``'e ``100`` değeri atanacaktır. Blok içerisindeki deyimlerin ``;`` atomu ile sonlandırıldığına ancak bloğun sonundaki
ifadenin ``;`` atomu ile sonlandırılmadığına dikkat ediniz. 

Rust'ta eğer bloğun sonunda bir ifade yoksa o blok *birim değerini* üretir. Örneğin:

.. code-block:: rust

   let x = {
       println!("one");
       println!("two");
       println!("three");
   };

Burada bloğun sonunda bir ifade yoktur, dolayısıyla ``x`` değişkeni ``()`` türündendir. Anımsanacağı gibi Rust'ta birim türü
*olmamayı, boş olmayı* temsil etmektedir.

Biz ifadeler ve deyimleri izleyen bölümlerde zaten ele alacağız. Burada ifadesel dil kavramına bir giriş yapmış olduk.

Aslında Rust'ta bir fonksiyon bir blok deyiminden oluşmaktadır. Fonksiyonun çağrılması da o blok deyiminin
çalıştırılması anlamına gelmektedir. Bu nedenle Rust'ta (ve diğer pek çok ifadesel dilde) aslında fonksiyonun ana
bloğunun sonundaki ifade aynı zamanda fonksiyonun geri dönüş değerini oluşturmaktadır. Örneğin:

.. code-block:: rust

    fn foo() -> i32 {
        println!("foo");
        100
    }

Burada fonksiyonun geri dönüş değerini oluşturmak için ``return`` deyimi yerine doğrudan blok deyiminin ürettiği
değer olan ``100`` ifadesi yerleştirilmiştir. Tabii aslında yukarıdaki ile aşağıdaki arasında işlevsel bir farklılık
yoktur:

.. code-block:: rust

    fn foo() -> i32 {
        println!("foo");
        return 100;
    }

Şimdi size sanki Rust'ta ``return`` deyimi gereksizmiş gibi gelebilir. Ancak fonksiyonun ortasında yani bir bloğun
içerisinde fonksiyonu sonlandırmak istediğimizde mecburen yine ``return`` deyimini kullanmak zorunda kalırız.

İç İçe Fonksiyonlar
===================

Rust'ta da bazı programlama dillerinde olduğu gibi *iç içe (nested)* fonksiyonlar tanımlanabilmektedir. İç içe fonksiyon
tanımlamaları C'de ve C++'ta yoktur. Eski dillerden Pascal'da iç içe fonksiyon tanımlamaları vardı. Nispeten yeni
tasarlanmış olan Swift, Kotlin gibi dillerde de bu özellik bulunmaktadır. C# gibi bazı dillere ise bu özellik
sonradan eklenmiştir. Örneğin:

.. code-block:: rust

   fn foo() {
       //...
       fn bar() {
           //...
       }
       //...
   }

Burada ``bar`` fonksiyonu ``foo`` fonksiyonun içerisinde tanımlanmıştır. Bir fonksiyon başka bir fonksiyonun içerisinde
tanımlanmışsa o fonksiyon ancak tanımlandığı fonksiyonun içerisinden çağrılabilir. Yani dışarıdan iç bir fonksiyon
çağrılamamaktadır. Örneğin:

.. code-block:: rust

   fn main() {
       foo();
       bar();      // error!
   }

   fn foo() {
       println!("foo");

       fn bar() {
           println!("bar");
       }

       bar();      // geçerli
   }

Bu örnekte ``bar`` fonksiyonunun ``main`` fonksiyonu içerisinden çağrılamadığına ``foo`` fonksiyonun içerisinden
çağrılabildiğine dikkat ediniz.

Rust'ta fonksiyonlar için prototip bildiriminin bulunmadığını ve zaten buna gerek de olmadığını belirtmiştik. Genel
olarak Rust'ta aşağıda tanımlanan bir fonksiyon daha yukarıda çağrılabilmektedir. Dolayısıyla iç bir fonksiyonu aşağıda
tanımlayıp daha yukarıda çağırabiliriz. Örneğin:

.. code-block:: rust

   fn foo() {
       println!("foo");
       bar();      // geçerli

       fn bar() {
           println!("bar");
       }
   }

Tabii iç fonksiyonun da geri dönüş değeri söz konusu olabilir. Örneğin:

.. code-block:: rust

   fn foo() {
       let val: i32;

       val = bar(10);
       println!("{}", val);     // 100

       fn bar(a: i32) -> i32 {
           a * a
       }
   }

İç içe fonksiyon tanımlamalarının yapıldığı pek çok dilde iç fonksiyonlar dış fonksiyonların yerel değişkenlerini
doğrudan kullanabilmektedir. Ancak Rust'ta bu mümkün değildir. Örneğin:

.. code-block:: rust

   fn foo() {
       let val = 123;

       fn bar() {
           println!("{}", val);        // error!
       }
       //...
   }

Burada ``bar`` içerisinden ``foo`` fonksiyonun yerel değişkenlerini kullanamayız.

Peki iç içe fonksiyon tanımlamalarına neden gereksinim duyulmaktadır? İşte bunun en önemli nedeni iç fonksiyonun
dışarıdan gizlenmek istenmesidir. Bir fonksiyon dışarıda tanımlanmışsa kodu inceleyen kişiler o fonksiyonun daha genel
bir işlem yaptığını düşünürler. Ancak bir fonksiyon başka bir fonksiyonun içerisinde tanımlanmışsa kodu inceleyen
kişiler iç fonksiyonun *genel bir işlem değil yalnızca dış fonksiyon için anlamlı bir işlem yaptığını* düşünürler. Bu
düşünce de kodu inceleyenin algısını güçlendirir ve mantıksal karmaşıklığı azaltır. O halde biz eğer bir fonksiyonu
yalnızca başka bir fonksiyonun yazımını kolaylaştırmak için tanımlayacaksak onu dışarıda değil ilgili fonksiyonun
içerisinde tanımlayabiliriz. Örneğin ``do_something`` isimli bir fonksiyon belli bir işin parçalarını ``foo``, ``bar``
ve ``tar`` fonksiyonlarına yaptırıyor olsun. Bu örnekteki ``foo``, ``bar`` ve ``tar`` fonksiyonlarının dışarıdan
kullanımları anlamlı değildir. Bunlar ``do_something`` fonksiyonun yazımını kolaylaştırmak amacıyla tanımlanmıştır. O
halde bizim bu ``foo``, ``bar`` ve ``tar`` fonksiyonlarını ``do_something`` fonksiyonun içerisinde tanımlamamız daha
uygun olur. Örneğin:

.. code-block:: rust

   fn do_something() {
       fn foo() {
           //...
       }

       fn bar() {
           //...
       }

       fn tar() {
           //...
       }

       //...
       foo();
       //...
       bar();
       //...
       tar();
       //...
   }

Peki okunabilirlik sağlamak için iç fonksiyonu dış fonksiyonun neresinde tanımlamak uygun olur? Genellikle Rust
programcıları iç fonksiyonu dış fonksiyonun hemen başında tanımlarlar. Ancak bazı programcılar bunun tam tersini de
yapmaktadır. Yani iç fonksiyonu dış fonksiyonun sonunda tanımlamaktadır. Bazı programcılar ise iç fonksiyonu
kullanıldığı yerin hemen yukarısında tanımlamayı tercih etmektedir.