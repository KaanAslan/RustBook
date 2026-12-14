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

Öğeler ve Tanımlama Sırası
--------------------------

Rust'ta fonksiyonlar *Öğe (Item)* denilen bir sentaks grubuna ilişkindir. Genel olarak öğelerde tanımlama sırasının bir
önemi yoktur. Yani biz örneğin bir fonksiyonu aşağıda tanımlayıp onu yukarıda çağırabiliriz. Halbuki C ve C++'ta
derleyici derleme işlemini yukarıdan aşağıya doğru yapmaktadır. Bu dillerde bir değişken görüldüğünde onun daha önce
bildiriminin görülmüş olması gerekmektedir. Bu nedenle C ve C++'ta eğer çağrılan fonksiyon çağıran fonksiyonun daha
altında tanımlanmışsa çağırma noktasının yukarısında bir yerde *prototip bildiriminin* yapılması gerekmektedir. Ancak
modern dillerin hemen hepsinde bu kısıtlama artık kaldırılmıştır.

Örneğin aşağıdaki gibi bir tanımlama ve çağırma C'de ve C++'ta geçerli değildir:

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
edinememiştir. (C90'da bu kuralda bazı ayrıntıların olduğunu anımsayınız.) Halbuki bunun eşdeğeri Rust'ta geçerlidir:

.. code-block:: rust

   fn main() {
       foo();          // geçerli
   }

   fn foo() {
       //...
   }
