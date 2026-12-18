=====================
**Temel Operatörler**
=====================

Bir programlama dilinde ilk öğrenilmesi gereken konulardan biri dildeki temel operatörlerdir. Bu bölümde Rust'taki
temel operatörleri ele alacağız. Özel amaçlı operatörleri ise  özel kıonulartın anlatıldığı bölümlerde ele alacağız.

Programlama dillerinde bir işleme yol açan ve işlem sonucunda bir değer üretilmesini sağlayan atomlara *operatör
(operator)* denilmektedir. Örneğin ``+``, ``-``, ``*``, ``/``, ``>``, ``<`` birer operatör atomdur. Tabii dillerdeki
operatörlerin sayısı fazla olduğunda artık klavyedeki özel semboller de yetmediği için anahtar sözcüklerden de
operatörler oluşturulmaktadır. Örneğin C'deki ``sizeof`` bir sembol olmadığı halde bir operatör belirtmektedir.

Operatörlere İlişkin Temel Bilgiler
===================================

Önce operatör konusunu daha iyi anlayabilmek için operatör kavramına ilişkin temel bilgiler vereceğiz. 

Operatörlerin Sınıflandırılması
-------------------------------

Operatörler konusunun iyi anlaşılması için öncelikle operatörlerin sınıflandırılması üzerinde duracağız. 
Operatörler üç biçimde sınıflandırılmaktadır:

| **1.** İşlevlerine Göre
| **2.** Operand Sayılarına Göre
| **3.** Operatörün Konumuna Göre

İşlevlerine göre operatörler çeşitli biçimlerde sınıflandırılabilmektedir. Örneğin:

* **Aritmetik Operatörler (Arithmetic Operators):** ``+``, ``-``, ``*``, ``/`` gibi aritmetik işlemler yapan
  operatörlere *aritmetik operatörler* denilmektedir.

* **Karşılaştırma Operatörleri (Comparison Operators/Relational Operators):** ``>``, ``<``, ``>=``, ``<=`` gibi iki
  değeri karşılaştıran operatörlere karşılaştırma operatörleri denilmektedir.

* **Mantıksal Operatörler (Logical Operators):** Programlama dillerinde AND, OR, NOT gibi mantıksal işlemler yapan
  operatörlere mantıksal operatörler denilmektedir.

* **Bit Operatörleri (Bitwise Operators):** Değeri bir bütün olarak değil de bit bit ele alıp bitsel düzeyde işlemleri
  yapan operatörlerdir.

* **Adres Operatörleri (Pointer Operators):** Adres bilgileri üzerinde işlem yapan operatörlerdir.

* **Özel Amaçlı Operatörler (Special Purpose Operators):** Yukarıdaki amaçların dışında kullanılan operatörlerdir.

Bir operatörün işleme soktuğu ifadelere *operand* denilmektedir. Örneğin:

.. code-block:: text

   a + b

ifadesinde ``+`` operatör, ``a`` ve ``b`` de bu operatörün operand'larıdır. Örneğin:

.. code-block:: text

   a + b * c

Bu ifadede önce ``*`` operatörü yapılacaktır. ``*`` operatörünün operand'ları ``b`` ve ``c``'dir. ``+`` operatörünün
operand'ları ise ``a`` ve ``b * c``'dir.

Operand sayılarına göre operatörler üç gruba ayrılmaktadır:

| **1.** İki Operand'lı operatörler (Binary Operators)
| **2.** Tek Operand'lı Operatörler (Unary Operators)
| **3.** Üç operand'lı Operatörler (Ternary Operators)

Operatörlerin büyük bölümü iki operand'lıdır. Örneğin biz ``*`` operatörünü kullanırken onun soluna ve sağına iki
operand yerleştiririz. ``!`` operatörü gibi, işaret ``-`` operatörü gibi operatörlerin ise tek operand'ı vardır. Örneğin
biz iki değeri mantıksal NOT işlemine sokmayız, tek bir değeri mantıksal NOT işlemine sokarız. Nihayet çok seyrek olarak
programlama dillerinde üç operand'lı operatörler de bulunabilmektedir. Örneğin C, Java ve C# gibi dillerdeki ``?:``
operatörü üç operand'lı bir operatördür. 

Operatörler konumlarına göre de üçe ayrılmaktadır:

| **1.** Araek Operatörler (Infix Operators)
| **2.** Önek Operatörler (Prefix Operators)
| **3.** Sonek Operatörler (Postfix Operators)

Araek operatörler operand'larının arasına getirilerek kullanılır. Örneğin ``/`` operatörü araek bir operatördür. Biz bu
operatörü ``a / b`` biçiminde kullanırız. Operand'ının önüne getirilerek kullanılan operatörlere önek operatörler denir.
Örneğin ``!`` operatörü işaret ``-`` operatörü önek operatörlerdir. Bazı operatörler ise operand'larının sonuna
getirilerek kullanılmaktadır. Bunlara da sonek operatörler denilmektedir. Örneğin fonksiyon çağırma operatörü ve ``[]``
operatörü sonek operatörlerdir.

Programlama dillerinde operatörler açıklanırken önce operatörün yukarıda belirttiğimiz üç sınıflandırmada da nereye
düştüğü belirtilir. Sonra operatörün ne yaptığı ve diğer özellikleri açıklanır. Örneğin *"/ operatörü iki operand'lı
araek (binary infix) bir operatördür, soldaki operand'ın sağdaki operand'a bölüm değerini üretir"* gibi. Örneğin *"işaret
- operatörü tek operand'lı önek (unary prefix) bir operatördür, operand'ının negatif değerini üretir"* gibi.

Operatörler Arasındaki Öncelik İlişkisi
---------------------------------------

Aynı ifade içerisinde birden fazla operatör kullanıldığında bunlar birbirlerine göre belli sırada işleme sokulurlar.
Buna *operatörler arasındaki öncelik ilişkisi (operator precedency)* denilmektedir. Örneğin:

.. code-block:: text

   a = b + c * d

ifadesinde önce ``*`` işlemi, sonra ``+`` işlemi, sonra atama işlemi yapılır:

.. code-block:: text

   İ1: c * d
   İ2: b + İ1
   İ3: a = İ2

Aynı öncelikli operatörler kendi aralarında soldan sağa ya da sağdan sola öncelikli yapılmaktadır. Örneğin ``+`` ve
``-`` operatörleri soldan sağa önceliklidir:

.. code-block:: text

   a = b - c + d - e

Burada işlemler şu sırada yapılır:

.. code-block:: text

   İ1: b - c
   İ2: İ1 + d
   İ3: İ2 - e
   İ4: a = İ3

Ancak örneğin işaret ``-`` operatörü sağdan sola önceliklidir:

.. code-block:: text

   a = ---b;

.. code-block:: text

   İ1: -b
   İ2: -İ1
   İ3: -İ2
   İ4: a = İ3

Operatörler arasındaki öncelik ilişkisi anlatımlarda *operatörlerin öncelik tablosu* denilen bir tabloyla betimlenmektedir. Bu tablo
satırlardan oluşur. Üst satırdaki operatörler alt satırdaki operatörlerden daha yüksek önceliklidir. Aynı satırdaki
operatörler eşit önceliklidir. Bu satırların sağında *Soldan Sağa (Left to Right)* ya da *Sağdan Sola (Right to Left)*
ibaresi bulunur. Buna İngilizce *Associativity* denilmektedir. *Associativity* eşit ölçekli operatörlerin hangisinin önce
yapılacağını belirtir. *Soldan Sağa* öncelik "o satırdaki operatör aynı ifadede birlikte bulunuyorsa ifade içerisinde
hangisi daha soldaysa önce o yapılır" anlamına gelmektedir. *Sağdan Sola* öncelik de "ifade içerisinde sağda olan
operatör daha önce yapılır" anlamına gelir.

Bir operatörü diğer operatörden daha önce işleme sokmak istiyorsanız parantezlerle ona öncelik kazandırmalısınız.
Örneğin:

.. code-block:: text

   a = (b + c) * d;

.. code-block:: text

   İ1: b + c
   İ2: İ1 * d
   İ3: a = İ2

Operatörlerin öncelik tablosunun en yalın hali şöyle oluşturulabilir:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``* /``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``=``
     - Sağdan Sola

Burada en tepedeki ``()`` hem fonksiyon çağırma operatörünü hem de öncelik parantezini temsil etmektedir. Biz bu yalın
tabloyu temel alacağız. Operatörleri gördükçe bu tabloya ekleyeceğiz.

Operatörlerin öncelik tablosu pek çok programlama dilinin standart dokümanlarında ya da referans kitaplarında
verilmemektedir. Çünkü zaten öncelik çoğu durumda BNF gramerinden doğal olarak elde edilmektedir. Yani BNF grameri zaten
öncelik tablosunu da oluşturmaktadır. Ancak *The Rust Reference* dokümanlarında operatörler arasındaki öncelik ilişkisi
ayrı bir başlık altında bir tabloyla açıklanmıştır.

İki Operand'lı Operatörlerde Operand'ların Ele Alınma Sırası
------------------------------------------------------------

C'de ve C++17'ye kadar C++'ta aritmetik operatörlerin operand'larının ele alınış sırası *belirsiz (unspecified)*
bırakılmıştır. C ve C++ programcılarının önemli bir bölümü operatörlerin öncelik tablosunun etkisi altında kalarak bu
kuralı yanlış bilmektedir. Çünkü operatörlerin öncelik tablosu pratik bir anlatım sağlamak için oluşturulmuştur; durumu
kesin betimlemek için yetersiz kalmaktadır. Örneğin:

.. code-block:: rust

   result = foo() + bar();

Pek çok C programcısı burada önce ``foo`` fonksiyonun çağrılacağını sanmaktadır. Derleyicilerin hemen hepsi böyle yapsa
da aslında C standartlarına göre önce ``bar`` fonksiyonu da çağrılabilir. Çünkü ``+``, ``-``, ``*``, ``/`` gibi
operatörlerin soldaki operand'ının mı önce ele alınacağı yoksa sağdaki operand'ının mı önce ele alınacağı konusunda bir
belirleme yapılmamıştır (*unspecified*). Tabii öncelik tablosuna bakanlar ``()`` operatörünün yanında *Soldan Sağa*
ibaresini görünce önce ``foo`` fonksiyonun çağrılacağını sanmaktadır. Zaten bu nedenden dolayı C'de aşağıdaki gibi bir
ifade tanımsız davranış oluşturmaktadır:

.. code-block:: c

   result = a + ++a;

Çünkü burada ``+`` operatörünün sol tarafı önce yapılırsa farklı bir sonuç sağ tarafı önce yapılırsa farklı bir sonuç
elde edilir. Tabii kural "önce soldaki operand ele alınır, sonra sağdaki operand ele alınır" biçiminde olsaydı hiçbir
karışıklık oluşmazdı. Bu durumda kesinlikle ilk örnekte önce ``foo`` fonksiyonu, sonra ``bar`` fonksiyonu çağrılırdı.
İşte temel sentaksı ve semantiği büyük ölçüde C'den alınmış olan Java ve C# gibi dillerde kesinlikle soldaki operand
önce ele alınmaktadır. Bu nedenle bu dillerde ``a + ++a`` gibi bir ifadeden ne elde edileceği bellidir. Örneğin ``a``'nın
içerisinde ``3`` değeri varsa bu dillerde bu ifade ``3 + 4`` değerini üretir. (İfade ``++a + a`` biçiminde olsaydı ``4 +
4`` değerini üretilecekti.) C++17'de radikal bir değişiklik yapılarak operand'ların ele alınma sırası "önce soldaki sonra
sağdaki" biçiminde değiştirilmiştir. Dolayısıyla artık C++'ta da ``a + ++a`` ve ``++a + a`` gibi ifadeler tanımsız
davranış olmaktan çıkmıştır. İşte Rust'ta da aritmetik operatörlerin kesinlikle önce soldaki operand'ı sonra sağdaki
operand'ı ele alınmaktadır.

Rust'ın Temel Operatörleri 
==========================

Operatörler konusunda temel kavramsal bilgileri gözden geçirdikten sonra artık Rust'ın temel operatörlerini ele alabiliriz. 

Aritmetik Operatörler
----------------------

``*``, ``/``, ``+`` ve ``-`` operatörleri iki operand'lı araek aritmetik operatörlerdir. Klasik dört işlemi yaparlar.
Öncelik tablosunda ``*`` ve ``/`` operatörleri, ``+`` ve ``-`` operatörlerinden daha yüksek öncelikli grupta
bulunmaktadır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``* /``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``=``
     - Sağdan Sola

Aritmetik operatörlerde operand'lar aynı türden olmak zorunda olduğuna göre ya sonuç bu türün sınırlarının dışına
çıkarsa ne olacaktır? Bu duruma programlama dillerinde *taşma (overflow)* denilmektedir. C ve C++'ta işaretli tamsayı
türlerinde taşma oluşursa *tanımsız davranış (undefined behavior)* oluşmaktadır. Ancak işaretsiz tamsayı türlerinde
taşma oluşursa yüksek anlamlı bitler atılmakta başka bir deyişle *sarma (wrapping)* yapılmaktadır. C#'ta *checked* ve
*unchecked* bağlam kavramı vardır. Rust'ta ise taşma olduğunda varsayılan durumda *panic* oluşmaktadır. (*panic* bir programın
umulmadık bir durumla karşılaştığında kontrollü bir biçimde çökmesi anlamına gelmektedir. Bu nesne yönelimli dillerdeki 
exception'a benzer bir kavramdır. *panic* durumu Rust'ta programcı tarafından ``panic!`` makrosuyla da oluşturulabilmektedir.) 
Ayrıca Rust derleyicisi taşmayı derleme aşamasında belirleyebiliyorsa error de oluşturabilmektedir. Ancak bu durum *The Rust
Reference* dokümanlarında derleyicileri yazanların isteğine bırakılmıştır. *The Rust Reference* dokümanları şöyle
söylemektedir:

.. container:: quote-box

    *Outside of const contexts, whether overflow is detected at compile time or not is unspecified and may change across
    compiler versions.*

Örneğin:

.. code-block:: rust

   fn foo(a: i8, b: i8) {
       let c: i8;

       c = a + b;
       println!("{}", c);
   }

Biz bu fonksiyonu aşağıdaki gibi çağırmış olalım:

.. code-block:: rust

   let a: i8 = 127;
   let b: i8 = 1;

   foo(a, b);

Bu çağrıda *panic* oluşacaktır. Örneğin:

.. code-block:: rust

   let a:u8 = 255;
   let b: u8 = 1;
   let c: u8;

   c = a + b;      // bu satırda error oluşabilir

Burada ``a + b`` işlemindeki taşmanın derleme aşamasında kontrol edilip edilmeyeceği derleyicileri yazanların isteğine
bırakılmıştır. Kursun yapıldığı zamanda kullanılan Rust derleyicisi bu satırda error oluşturmaktadır.

Rust'ta temel türler sanki bir yapıymış gibi de kullanılmaktadır. Bu nedenle ``i32``, ``f64`` gibi temel türler bazı metotlara
da sahiptir. Eğer taşma durumunda *sarma (wrapping)* yapılması isteniyorsa bu türlerin ``wrapping_ttt`` isimli metotları
kullanılabilir. Burada ``ttt`` işlemin türünü belirtmektedir. Örneğin:

.. code-block:: rust

   fn foo(a: i8, b: i8) {
       let c: i8;

       c = a.wrapping_add(b);
       println!("{}", c);
   }

Şimdi fonksiyonu şöyle çağırmış olalım:

.. code-block:: rust

   let a: i8 = 127;
   let b: i8 = 1;

   foo(a, b);

Artık sarma yapılacağı için ``+127``'den sonraki işaretli sayı ``-128`` olduğu için ``-128`` elde edilecektir. Temel
türlerin taşma için yalnızca ``wrapping_xxx`` metotları yoktur, başka metotları da vardır. Ancak biz bu bağlamda diğer
metotlar üzerinde durmayacağız.

Rust'ta gerçek sayı türlerindeki taşmalarda ``+inf`` ya da ``-inf`` değerleri üretilmektedir. Geçersiz bir değere sahip
işlemlerden de ise ``NaN`` değeri elde edilmektedir. *The Rust Reference* dokümanları bu konuda şöyle demektedir:

.. container:: quote-box

   *Overflow in floating-point operations does not cause a panic. Instead, the result is ±∞ or NaN, following IEEE 754 rules.*

``%`` operatörü iki operand'lı araek aritmetik operatördür. Tıpkı C'deki gibi soldaki operandın sağdaki operand'a
bölümünden elde edilen kalan değerini üretir. Öncelik tablosunda ``*`` ve ``/`` ile aynı öncelik grubunda bulunmaktadır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``* / %``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``=``
     - Sağdan Sola

Aslında programlama dillerinde ``a % b`` gibi bir işlemin sonucu şöyle oluşturulmaktadır:

.. code-block:: rust

   a - a / b * b

Bu durumda örneğin C, Java, C# ve Rust'ta ``-10 % 4`` işleminin sonucu ``-2``'dir:

.. code-block:: rust

   -10 - -10 / 4 * 4 = -2

Ancak ``10 % -4`` işleminin sonucu ``2``'dir:

.. code-block:: text

   10 - 10 / -4 * -4 = 2

Python'da tamsayılı bölmenin ``//`` operatörüyle yapıldığını ve bu operatöre *floordiv* dendiğini anımsayınız. *floor*
işlemi kendisinden *küçük ilk tamsayı anlamına* gelmektedir. Örneğin ``-2.5`` değerinin *floor* sonucu ``-3``'tür. Bu
durumda Python'da ``-10 % 4`` işleminin sonucu ``2`` olur:

.. code-block:: text

   -10 - -10 // 4 * 4 = 2

C ve C++ dillerinde ``%`` operatörünün iki operandının da tamsayı türlerine ilişkin olması zorunludur. Ancak Rust'ta
tıpkı C#, Java ve Python'da olduğu gibi bu operatörün operand'ları gerçek sayı türlerine ilişkin de olabilir. Örneğin:

.. code-block:: rust

   let a: f64 = 10.5;
   let result: f64;

   result = a % 2.0;
   println!("{}", result);     // 0.5

Rust'ta işaret ``-`` operatörü vardır ancak gereksiz olduğu nedeniyle işaret ``+`` operatörü dile sokulmamıştır. İşaret
``-`` operatörü tek operand'lı önek (unary prefix) bir operatördür ve operand'ının negatif değerini (ikiye tümleyen
değerini) üretir. Ancak Rust'ta işaret ``-`` operatörü işaretsiz tamsayı türlerine uygulanamamaktadır. Yani bu
operatörün operand'ı işaretli tamsayı türünden ya da gerçek sayı türünden olmak zorundadır. Halbuki C'de ve C#'ta işaret
``-`` operatörü işaretsiz tamsayı türlerine de uygulanabilmektedir.

İşaret ``-`` operatörü öncelik tablosunda ``*``, ``/`` ve ``%`` operatörlerinin yukarısında sağdan sola grupta
bulunmaktadır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``-``
     - Sağdan Sola
   * - ``* / %``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``=``
     - Sağdan Sola

Örneğin:

.. code-block:: rust

   a = ---3;

Burada işlemler şu sırada yapılacaktır:

.. code-block:: text

   İ1: -3 => -3
   İ2: -İ1 => 3
   İ3: -İ2 => -3
   İ4: a = İ3 => ()

Rust'ta Artırma ve Eksiltme Operatörleri Yoktur
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

C'de, Java'da ve C#'ta ve diğer bazı dillerde bulunan ``++`` ve ``--`` operatörleri Rust'ta yoktur. Aslında fonksiyonel programlama modelini
(functional programming paradigm) destekleyen yeni programlama dillerinin bazılarına da bu operatör sokulmamıştır.
Örneğin bu operatörler Python'da da yoktur. Swift'te eskiden vardı ancak 2.0 versiyonu ile birlikte dilden çıkartıldı.
Bu operatörlerin ifade içerisinde yan etkiye yol açması fonksiyonel programlamanın prensiplerine uygun değildir.

Rust'ta İşlem Öncesi Otomatik Tür Dönüştürmesi Yoktur
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Rust'ta daha önceden de belirttiğimiz gibi iki operand'lı operatörlerin operand'ları aynı türden olmak zorundadır.
Dolayısıyla Rust'ta *işlem öncesi otomatik tür dönüştürmesi (usual arithmetic conversion)* yoktur. Benzer biçimde
Rust'ta *işlem öncesinde int türüne dönüştürme (integral promotion)* biçiminde de bir kural da yoktur. Örneğin C'de biz
``int`` ile ``long`` türlerini aritmetik işleme sokarsak ``long`` türünden bir değer elde ederiz. Ancak Rust'ta ``i64`` 
ile ``i32`` türlerini zaten işleme sokamayız. Rust'ta operand'lar aynı türden olmak zorunda olduğu için işlemin sonucu
da her zaman aynı türden olur. Örneğin Rust'ta iki ``i8`` türünden değeri toplarsak sonuç ``i8`` türünden olur. Fakat örneğin C'de
``char`` türünden değer toplanırsa *int türüne yükseltme kuralı* gereği sonuç ``int`` türünden elde edilir.

Karşılaştırma Operatörleri
--------------------------

Rust'ta diğer dillerin çoğunda da var olan altı karşılaştırma operatörü bulunmaktadır. Bu operatörlerin hepsi iki
operand'lı araek (*binary infix*) operatörlerdir. Rust'ta karşılaştırma operatörleri tıpkı C++'ta, Java'da, C#'ta ve Python gibi
``bool`` türünden değer üretmektedir. (C'de karşılaştırma operatörlerinin ``int`` türden değer ürettiğini anımsayınız.) Örneğin:

.. code-block:: rust

   let a:i32 = 10;
   let b:i32 = 20;
   let result: bool;

   result = a < b;
   println!("{}", result);     // true

C'de ve C++'ta karşılaştırma operatörleri de kombine edilerek kullanılabilmektedir. Örneğin:

.. code-block:: c

   result = a == b > c;

Böyle bir ifade C'de geçerlidir. Burada önce ``b > c`` işlemi yapılır. Buradan ``int`` türden ``1`` ya da ``0`` değeri elde
edilir. Bu ``int`` değer ``a`` ile karşılaştırılır. Ancak Rust'ta bu operatörler parantezsiz biçimde birbirleriyle kombine
edilerek kullanılamamaktadır. C'de ``>``, ``<``, ``>=``, ``<=`` operatörlerinin öncelik tablosunda ``==``, ``!=``
operatörlerinden daha yüksek öncelikte bulunduğunu anımsayınız. Rust'ta zaten bunlar parantezsiz biçimde kombine
edilemediği için bunların aralarında da bir öncelik ilişkisi de yoktur. Python gibi bazı dillerde karşılaştırma
operatörlerinin kombine edilmesi ise tamamen başka bir anlama gelmektedir. Örneğin:

.. code-block:: python

   result = a == b > c

Bu ifade Python'da aşağıdaki ile eşdeğerdir:

.. code-block:: python

   result = a == b and b > c

Programlama dillerinin büyük çoğunluğunda karşılaştırma operatörleri aritmetik operatörlerden düşük önceliktedir.
Rust'ta da durum böyledir. Örneğin:

.. code-block:: rust

   result = a + b > c + d;

Burada ``a + b`` ile ``c + d`` karşılaştırılmaktadır.

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``-``
     - Sağdan Sola
   * - ``* / %``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``< > >= <= == !=``
     - Parantezsiz Kombine Edilemez
   * - ``=``
     - Sağdan Sola

Tüm iki operand'lı aritmetik operatörlerde olduğu gibi karşılaştırma operatörlerinin de operand'larının aynı türden
olması gerekir. Aksi takdirde error oluşur. Örneğin:

.. code-block:: rust

   let a: i32 = 10;
   let b: i16 = 20;
   let result: bool;

   result = a > b;     // error! operand'lar farklı türlerden

Rust'ta karşılaştırma operatörlerinin operand'ları ``bool`` türden de olabilmektedir. Karşılaştırma ``true`` değerinin
``false`` değerinden büyük olduğu kabulü ile yapılmaktadır. Örneğin:

.. code-block:: rust

   let mut result: bool;

   result = true > false;
   println!("{}", result);     // true

   result = true == true;
   println!("{}", result);     // true

Karşılaştırma operatörlerinin parantezsiz kombine edilemediğini belirtmiştik. Ancak parantezler kullanılarak bir
karşılaştırma operatörünün ürettiği ``bool`` değer diğer bir karşılaştırma operatörüne operand yapılabilmektedir. Örneğin:

.. code-block:: rust

   let result: bool;

   result = (true > false) == true;
   println!("{}", result);     // true

Ancak böylesi kullanımlara çok seyrek gereksinim duyulmaktadır.

Mantıksal Operatörler
---------------------

Rust'ta da tıpkı C, Java ve C#'ta olduğu gibi üç mantıksal operatör vardır:

.. list-table::
   :header-rows: 1

   * - Operatör
     - Açıklama
   * - ``!``
     - Mantıksal NOT operatörü
   * - ``&&``
     - Mantıksal AND operatörü
   * - ``||``
     - Mantıksal OR operatörü

``&&`` ve ``||`` operatörleri iki operand'lı araek (binary infix), ``!`` operatörü ise tek operand'lı önek (unary
prefix) operatörlerdir. ``&&`` ve ``||`` operatörleri öncelik tablosunda karşılaştırma operatörlerinden daha düşük
öncelikli, ``!`` operatörü ise aritmetik operatörlerden daha yüksek önceliklidir:

.. list-table::
   :header-rows: 1


   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``- !``
     - Sağdan Sola
   * - ``* / %``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``< > >= <= == !=``
     - Parantezsiz Kombine Edilemez
   * - ``&&``
     - Soldan Sağa
   * - ``||``
     - Soldan Sağa
   * - ``=``
     - Sağdan Sola


Mantıksal operatörlerin operand'ları ``bool`` türden olmak zorundadır. Bu operatörler ``bool`` türden değer üretirler.

``&&`` ve ``||`` operatörlerinin diğer dillerde olduğu gibi *kısa devre (short circuit)* özelliği vardır. Bu
operatörlerin önce sol tarafındaki ifade yapılır. Eğer ``&&`` operatörünün sol tarafındaki ifade ``false`` ise, ``||``
operatörünün sağ tarafındaki ifade ``true`` ise bunların sağ tarafındaki ifade hiç yapılmaz, sonuç hemen belirlenir.
Tabii ``&&`` operatörünün solundaki ifade ``true`` ise ``||`` operatörünün sol tarafındaki ifade ``false`` ise gerçekten
bu operatörlerin sağ tarafındaki ifadeler de yapılır. Örneğin:

.. code-block:: rust

   result = foo() || bar();

Burada ``foo`` ve ``bar`` fonksiyonlarının geri dönüş değerlerinin ``bool`` türden olması zorunludur. Önce ``foo``
fonksiyonu çağrılır. Eğer bu fonksiyondan ``true`` değeri elde edilirse ``bar`` fonksiyonu hiç çağrılmaz.

``&&`` ve ``||`` operatörleri kombine edildiğinde soldaki operatörün sol tarafı önce yapılmaktadır. Bu durum kişilere
tuhaf gelebilmektedir. Örneğin:

.. code-block:: rust

   result = foo() || bar() && tar();

Her ne kadar ``&&`` operatörü ``||`` operatöründen daha yüksek öncelikliyse de burada önce ``foo`` fonksiyonu çağrılır.
Eğer ``foo`` fonksiyonu ``true`` değere geri dönerse diğer fonksiyonlar hiç çağrılmaz. Eğer ``foo`` fonksiyonu  ``false`` 
değerine geri dönerse bu durumda ``bar`` fonksiyonu çağrılır. ``bar`` da ``true`` değerine geri dönerse ``tar`` fonksiyonu 
çağrılır. Ancak ``bar`` ``false`` değerine geri dönerse ``tar`` fonksiyonu çağrılmaz. Bu durum size ``&&`` operatörünün ``||``
operatörüne göre öncelikli olmasıyla çelişiyormuş gibi gelebilir. Fakat aslında önce ``&&`` operatörünün yapılmasıyla
önce ``||`` operatörünün sol tarafının yapılması arasında elde edilen sonuç bakımından bir farklılık yoktur. Önce
``foo`` fonksiyonun çağrılması bu sonucun daha hızlı elde edilmesine yol açmaktadır. Biz önce ``&&`` sonra ``||``
operatörünün işletildiğini varsayalım:

.. code-block:: text

   İ1: bar() && tar()
   İ2: foo() || İ1
   İ3: result = İ2

``&&`` operatörünün ve ``||`` operatörünün önce sol tarafı yapılmak zorundadır. Bunun da tek yolu aslında önce ``foo``
fonksiyonun çağrılmasıdır. Örneğin:

.. code-block:: rust

   result = foo() && bar() || tar();

Burada da önce ``foo`` fonksiyonu çağrılır. Eğer ``foo`` fonksiyonu ``false`` değerine geri dönerse ``bar`` fonksiyonu çağrılmaz
ama ``tar`` fonksiyonu çağrılır. Eğer ``foo`` fonksiyonu ``true`` değerine geri dönerse ``bar`` fonksiyonu çağrılır. ``bar`` da
``true`` değerine geri dönerse ``tar`` fonksiyonu çağrılmaz.

Rust'ta tıpkı Java ve C#'ta olduğu gibi mantıksal işlemler kısa devre özelliği olmadan da yapılabilmektedir. Bunun için
``&`` ve ``|`` operatörleri kullanılmaktadır. Bu operatörler aslında bit düzeyinde (bitwise) işlem yapmaktadır. Ancak bu
operatörler eğer tamsayı türlerine ilişkin operand'lar yerine ``bool`` türden operand'lar alırsa mantıksal işlem yaparlar. 
Fakat bu durumda kısa devre özelliğine sahip olmazlar. Dolayısıyla Rust'ta ``&`` operatörü ``&&`` operatörünün kısa devre
özelliği olmayan biçimi gibi, ``|`` operatörü de ``||`` operatörünün kısa devre özelliği olmayan biçimi gibi
kullanılabilmektedir. Örneğin:

.. code-block:: rust

   result = foo() | bar() & tar();

Burada kısa devre özelliği olmadığı için ``foo``, ``bar`` ve ``tar`` fonksiyonları önce çağrılır. Sonra ``&`` işlemi ve
``|`` işlemi yapılır. Dolayısıyla mantıksal işlemler kısa devre özelliksiz yapılmış olur.

Rust'ta ``!`` operatörü mantıksal NOT işlemi değil aynı zamanda bitsel NOT işlemi de yapmaktadır. Eğer ``!`` operatörünün
operand'ı ``bool`` türdense operatör ``true`` için ``false``, ``false`` için ``true`` değerini üretir. ``!`` operatörünün
sağdan sola öncelik grubunda olduğuna dikkat ediniz. Örneğin:

.. code-block:: rust

   result = !!!true

.. code-block:: text

   İ1: !true => false
   İ2: !İ1 => true
   İ3: !İ2 => false
   İ4: result = İ3

Aşağıdaki örneği temel alarak yukarıda anlattıklarımız üzerinde denemeler yapabilirsiniz.

.. code-block:: rust

   fn main() {
       let result: bool;

       result = foo() || bar() && tar();
       println!("{}", result);
   }

   fn foo() -> bool {
       println!("foo");
       false
   }

   fn bar() -> bool {
       println!("bar");
       false
   }

   fn tar() -> bool {
       println!("tar");
       false
   }

Bit Operatörleri
----------------

Rust'ta bit düzeyinde işlem yapan (bitwise) altı operatör vardır:

.. list-table::
   :header-rows: 1

   * - Operatör
     - Açıklama
   * - ``!``
     - Bit NOT operatörü
   * - ``<< >>``
     - Sola öteleme ve sağa öteleme operatörleri
   * - ``&``
     - Bit AND operatörü
   * - ``^``
     - Bit EXOR operatörü
   * - ``|``
     - Bit OR operatörü

Bu operatörlerin C'de, Java ve C#'ta da bulunduğuna dikkat ediniz. Ancak yukarıda da belirttiğimiz gibi Rust'ta bit düzeyinde
NOT işlemi için C'deki ``~`` operatörü yerine yine ``!`` operatörü kullanılmıştır. Bit operatörleri sayıları bir bütün
olarak değil bit bit ele alarak işlem yapmaktadır. ``!`` operatörü yukarıda da belirttiğimiz gibi tek operand'lı önek
(unary prefix) bir operatördür. Ancak diğer bit operatörlerinin hepsi iki operand'lı araek (binary infix)
operatörlerdir.

C'de (ve tabii C++'ta da) ``&``, ``^`` ve ``|`` operatörleri karşılaştırma operatörlerinden daha düşük önceliklidir. Bu
durum C'de uzun süredir eleştirilmektedir. Aşağıdaki C koduna dikkat ediniz:

.. code-block:: c

   if (val & 1 == 0) {
       //...
   }
   else {
       //...
   }

Burada programcı muhtemelen ``val`` değişkeninin en düşük anlamlı bitinin ``0`` olup olmadığını kontrol etmek istemiştir.
Ancak C'de ``==`` operatörü ``&`` operatöründen daha yüksek öncelikli olduğu için burada önce ``1 == 0`` karşılaştırması
yapılıp buradan ``0`` değeri elde edilir. ``val & 0`` işleminden de ``0`` elde edileceği için niyet edilen işlemler
gerçekleşmez. C'de bu karşılaştırmanın paranteze alınarak yapılması gerekmektedir:

.. code-block:: c

   if ((val & 1) == 0) {
       //...
   }
   else {
       //...
   }

Halbuki Rust'ta bu üç operatör karşılaştırma operatörlerinden daha yüksek önceliğe sahiptir. Dolayısıyla Rust'ta bu
biçimde paranteze almaya gerek kalmamaktadır.

Rust'ta yine tıpkı C'de olduğu gibi bit operatörlerinin de operand'ları tamsayı türlerine ilişkin olmak zorundadır. 

``&`` operatörü iki tamsayının karşılıklı bitlerini AND işlemine, ``|`` operatörü ise tamsayının karşılıklı bitlerini OR
işlemine sokmaktadır. Bu operatörlerin operand'larının yine aynı türden olması gerekir. Örneğin:

.. code-block:: rust

   let a: u8 = 0xC5;       // 1100 0101
   let b: u8 = 0x3C;       // 0011 1100
   let mut result: u8;

   result = a & b;
   println!("{:x}", result);     // 4

   result = a | b;
   println!("{:X}", result);     // FD

Genellikle programcılar bit düzeyinde AND ve OR işlemlerini işaretsiz tamsayılar türler üzerinde yaparlar. Ancak işaretli
tamsayılar üzerinde de bu işlemler uygulanabilmektedir. Burada işaretli tamsayı türünden değişkene hex sistemde değer atarken bir
noktaya dikkatinizi çekmek istiyoruz. Aşağıdaki bağlamaya dikkat ediniz:

.. code-block:: rust

   let a: i8 = 0xC3;       // error

Bu bağlama error ile sonuçlanacaktır. Çünkü sayının kaçlık sistemde yazıldığının sayının türü üzerinde bir etkisi
yoktur. Burada ``0xC3`` yazmakla ``195`` yazmak arasında hiçbir farklılık yoktur. ``195`` de hedef türün sınırları
içerisinde kalmadığı için error oluşmaktadır.

Bilindiği gibi EXOR işlemi bitler aynıyken ``0`` değerini, bitler farklıyken ``1`` değerini veren bir işlemdir. EXOR
geri dönüşümlü bir işlem olduğu için özellikle kriptoloji alanında yaygın biçimde kullanılmaktadır. ``a ^ b = c`` ise,
``c ^ a = b`` ve ``c ^ b = a``'dır.

Rust'ta ``^`` operatörünün iki operand'ı da ``bool`` türdense EXOR işlemi bool düzeyde yapılmaktadır. Örneğin ``true ^
true`` işlemi geçerlidir ve burada ``false`` değeri elde edilir. ``true ^ false`` işlemi geçerlidir buradan ``true``
değeri elde edilir.

Rust'ta da C'de (Java ve C#'ta da) olduğu gibi ``>>`` (sağa öteleme) ve ``<<`` (sola öteleme) operatörleri
bulunmaktadır. Bu operatörler de iki operand'lı araek operatörlerdir. İşaretsiz bir tamsayı sağa bir kez ötelendiğinde
tüm bitler bir sağa kaydırılır sayı en soldan ``0`` ile beslenir. Bu da aslında sayının 2'ye bölünmesi anlamına
gelmektedir. İşaretli negatif tamsayıların sağa ötelenmesi biraz kafa karıştırabilmektedir. Çünkü bu durumda eğer en
soldan ``0`` ile besleme yapılırsa negatif sayı pozitif haline gelir. Negatif sayının negatifliğinin korunması için en
soldan ``1`` ile beslenmesi gerekir. Negatif tamsayıların en soldan ``1`` ile beslenmesine makine dillerinde *arithmetic
right shift* denilmektedir. C Programlama Dilinde işaretli negatif tamsayıların sağa ötelenmesinde beslemenin en soldan
``0`` ile mi yoksa ``1`` ile mi yapılacağı derleyicileri yazanların isteğine bırakılmıştır (implementation dependent).
Ancak yaygın derleyicilerin hemen hepsi en soldan beslemeyi ``1`` ile yapmaktadır. En soldan besleme ``1`` ile
yapıldığında sayı negatifliği korunarak 2'ye bölünmüş olur. Örneğin bir byte içerisinde (yani i8 olarak) ``-10``
değerini yazalım. Bunu önce ``+10`` yazıp 2'ye tümleyenini alarak yapabiliriz:

.. list-table::
   :header-rows: 1

   * - Bit Düzeni
     - Değer
   * - ``0000 1010``
     - ``+10``
   * - ``1111 0110``
     - ``-10``

Şimdi bu ``-10`` değerini işaret bitini koruyarak ``1`` kez sağa öteleyelim:

.. list-table::
   :header-rows: 1

   * - Bit Düzeni
     - Değer
   * - ``1111 1011``
     - ``-5``

Bu sayı ``-5``'tir. Sayının ``-5`` olduğunu 2'ye tümleyenini alarak anlayabilirsiniz:

.. list-table::
   :header-rows: 1

   * - Bit Düzeni
     - Değer
   * - ``0000 0101``
     - ``+5``

Ancak işaretli negatif tamsayı eğer tek ise kişileri tereddüte sevk eden bir durum oluşmaktadır. ``-5`` sayısının
aritmetik biçimde sağa ötelenmesi sonucunda ``-2`` değil ``-3`` değeri elde edilmektedir. Örneğin:

.. list-table::
   :header-rows: 1

   * - Bit Düzeni
     - Değer
   * - ``1111 1011``
     - ``-5``

Bu sayıyı sağa ötelediğimizde şu bitleri elde ederiz:

.. list-table::
   :header-rows: 1

   * - Bit Düzeni
     - Değer
   * - ``1111 1101``
     - ``-3``

Bu değerin ``-3`` olduğunu sayının 2'ye tümleyenini alarak anlayabiliriz:

.. list-table::
   :header-rows: 1

   * - Bit Düzeni
     - Değer
   * - ``0000 0011``
     - ``+3``

Her ne kadar C'de işaretli negatif tamsayıların sağa ötelenmesi derleyiciye bağlı olarak değişebiliyorsa da Rust'ta
işaretli negatif tamsayılar sağa ötelendiğinde her zaman en soldan besleme işaret biti korunacak biçimde ``1`` ile
yapılmaktadır. Örneğin:

.. code-block:: rust

   let a: i8 = -10;            // 1111 0110
   let mut result: i8;

   result = a >> 1;
   println!("{}", result);     // -5

   result = a >> 2;
   println!("{}", result);     // -3

Bir tamsayı sola bir kez ötelendiğinde tüm bitler bir sola kaydırılır, sayı en sağdan ``0`` ile beslenir. Bu da sayıyı 2
ile çarpmak anlamına gelmektedir. Rust'ta sayı ister işaretli olsun isterse işaretsiz olsun sola öteleme aynı biçimde
yapılmaktadır ve taşma dikkate alınmamaktadır. Oysa C'de işaretli bir tamsayı sola ötelenirken taşma olursa bu durumun
*tanımsız davranışa (undefined behavior)* yol açtığını anımsayınız. C'de de işaretsiz tamsayılarda her zaman bitler bir
sola ötelenmektedir. Örneğin:

.. code-block:: rust

   let a: u8 = 0x78;            // 120
   let result: u8;

   result = a << 1;
   println!("{}", result);     // 240 = F0

Tabii işaretli bir tamsayı sola ötelenirken taşma nedeniyle işaretini de değiştirebilir. Örneğin:

.. code-block:: rust

   let a = 120;                // hex 78
   let result: i8;

   result = a << 1;
   println!("{}", result);     // -16 hex F0

Rust'ta genel olarak iki operand'lı operatörlerin operand'larının aynı türden olması gerektiğini belirtmiştik. Ancak
öteleme operatörleri buna bir istisna oluşturmaktadır. Öteleme operatörlerinde ötelenecek miktar (yani sağ taraftaki
operand) herhangi bir tamsayı türünden olabilir. Ancak öteleme miktarı (yani sağdaki operand'ın değeri) negatifse ya da
ötelenecek türün bit uzunluğunu aşarsa panic oluşmaktadır. Örneğin:

.. code-block:: rust

   fn main() {
       foo(-5);     // panic oluşur!
       foo(10);     // sorun yok
   }

   fn foo(n: i32) {
       let a: u8 = 1;
       let result: u8;

       result = a << n;
       println!("{}", result);
   }

*The Rust Reference* dokümanlarına göre ötelenecek değerde (yani sağ taraftaki operand'da) yukarıda bahsettiğimiz
anomali eğer derleme aşamasında tespit edilebiliyorsa derleyicileri yazanların isteğine bağlı olarak derleyici error de
oluşturabilmektedir.

Mantıksal operatörleri ele aldığımız paragrafta da belirttiğimiz gibi Rust'ta ``!`` operatörü hem mantıksal NOT hem de
bit düzeyinde NOT işlemi yapmaktadır. Yani Rust'ta C'deki bit NOT işlemi için bir ``~`` operatörü bulunmamaktadır.
Örneğin:

.. code-block:: rust

   let a: u8 = 0xC5;               // 1100 0101
   let result: u8;

   result = !a;
   println!("{:X}", result);         // 0011 1010 = 3A

Rust'ta işaretli tamsayılar üzerinde de ``!`` operatörü uygulanabilmektedir. Örneğin:

.. code-block:: rust

   let a: i8 = 0x1A;               // 0001 1010
   let result: i8;

   result = !a;
   println!("{:X}", result);         // 1110 1010 = EA
   println!("{}", result);           // -27

``&``, ``|`` ve ``^`` operatörleri kendi aralarında öncelik tablosunda pek çok programlama dilinde şu sırada
bulunmaktadır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``&``
     - Soldan Sağa
   * - ``^``
     - Soldan Sağa
   * - ``|``
     - Soldan Sağa

``!`` operatörünün tek operand'lı operatörlerin grubunda olduğunu görmüştük. ``<<`` ve ``>>`` operatörleri pek çok
programlama dilinde hemen aritmetik operatörlerden sonraki satırdadır. Rust'ta (tıpkı Java ve C#'ta olduğu gibi) ``&``,
``|`` ve ``^`` operatörleri karşılaştırma operatörlerinden daha yüksek önceliğe konumlandırılmıştır. Konuya girişte de
belirttiğimiz gibi C'de durum böyle değildir. Örneğin:

.. code-block:: rust

   if x & 1 == 0 {
       //...
   }
   else {
       //...
   }

Burada önce ``x & 1`` işlemi yapılıp daha sonra karşılaştırma yapılmaktadır. Halbuki C'de önce ``1 == 0`` işlemi yapılıp
bunun sonucu ``&`` işlemine sokulmaktadır.

Bu operatörleri de yerleştirdiğimizde Rust'ta görmüş olduğumuz operatör için öncelik tablosu şöyle olacaktır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``- !``
     - Sağdan Sola
   * - ``* / %``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``<< >>``
     - Soldan Sağa
   * - ``&``
     - Soldan Sağa
   * - ``^``
     - Soldan Sağa
   * - ``|``
     - Soldan Sağa
   * - ``< > >= <= == !=``
     - Parantezsiz Kombine Edilemez
   * - ``&&``
     - Soldan Sağa
   * - ``||``
     - Soldan Sağa
   * - ``=``
     - Sağdan Sola

Atama Operatörü
---------------

Atama operatörü iki operand'lı araek bir operatördür. Ancak Rust'ta atama işlemi *taşıma* ya da *sahipliği devretme*
işlemlerini de yapmaktadır. Bu nedenle Rust'taki atama operatörü diğer dillerdeki atama operatöründen daha farklı bir
semantiğe sahiptir. Rust'ta yapı gibi bazı türler hedefe atandığı zaman tuttukları kaynakları taşıyabilecek biçimde bir
semantik uygulanmaktadır. Ancak atamanın yapıldığı hedef değişken üzerinde -eğer hedef değişken Copy türünden değilse-
*bırakma (drop)* işlemi gerçekleşmektedir. Rust'a özgü olan bu konu Rust için oldukça önemlidir. Biz bu konuyu ayrı
başlık halinde ele alacağız. Ancak bu konu C++'taki *taşıma atama operatör fonksiyonuna (move assignment operator
function)* oldukça benzemektedir. C++11 ile eklenen bu özelliğe İngilizce *move semantic* denilmektedir. Şimdiye kadar
gördüğümüz ``i32``, ``i64``, ``f64`` gibi temel türler atama sırasında tıpkı C'de olduğu gibi kopyalanmaktadır. Temel türlerin ``Copy``
trait'ini desteklediği varsayılmaktadır. Örneğin:

.. code-block:: rust

   a = b;

Burada örneğin eğer ``a`` ve ``b`` birer yapı türünden değişken ise atama işlemi sırasında önce ``a`` bırakılır (drop edilir) sonra
b'nin sahipliği ``a``'ya devredilir. Yani ``b``'nin içerisindeki bilgiler ``a``'ya taşınır. Bu konu ileride ayrıntılarıyla zaten ele
alınacaktır.

Rust'ta atama operatörü kombine edilemez. Örneğin aşağıdaki gibi zincirli atama geçerli değildir:

.. code-block:: rust

   let a: i32;
   let b: i32;
   let c: i32 = 10;

   a = b = c;          // error!

Bu durum geçerli olsaydı ``c``'nin sahipliği ``b``'ye, ``b``'nin sahipliği de ``a``'ya aktarılırdı. Bu durumda bu işlemin 
``a = c;`` işleminden bir farkı kalmazdı. Dolayısıyla ``a = b = c;`` gibi bir işlem anlamsız olduğu gerekçesiyle yasaklanmıştır.
Aslında teknik olarak Rust'ta atama operatörü *birim (unit)* değerini (yani ``()`` değerini) üretmektedir. Biz birim
değerini de ancak birim türünden bir değişkene atayabiliriz. Aşağıdaki atama geçerli fakat anlamlı değildir:

.. code-block:: rust

   let a: ();
   let b: i32;
   let c: i32 = 20;

   a = b = c;          // b = c işleminden () elde edilir

   println!("{:?}, {}, {}", a, b, c);          // (), 20, 20

Burada ``b = c`` işleminden birim değeri elde edildiği için ``a`` da birim türünden olduğu için ``b = c`` işleminin sonucu
``a``'ya atanabilmiştir. Ancak işleme bir bütün olarak baktığımızda anlamlı gözükmemektedir.

Atama operatörünün öncelik tablosunun en sonunda (her ne kadar kombine etmek anlamsızsa da) sağdan sola grupta
bulunduğuna dikkat ediniz.

Bileşik Atama Operatörleri
--------------------------

Rust'ta da tıpkı C, Java ve C#'ta olduğu gibi *bileşik atama operatörleri de (compound assignment operators)*
bulunmaktadır. Bunların listesi şöyledir:

.. code-block:: text

   += -= *= /= %= &= |= ^= <<= >>=

``op`` bir operatör olmak üzere ``a op= b`` tamamen ``a = a op b`` ile eşdeğerdir. Bileşik atama operatörleri öncelik
tablosunda atama operatörüyle sağdan sola aynı gruptadır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``- !``
     - Sağdan Sola
   * - ``* / %``
     - Soldan Sağa
   * - ``+ -``
     - Soldan Sağa
   * - ``<< >>``
     - Soldan Sağa
   * - ``&``
     - Soldan Sağa
   * - ``^``
     - Soldan Sağa
   * - ``|``
     - Soldan Sağa
   * - ``< > >= <= == !=``
     - Parantezsiz Kombine Edilemez
   * - ``&&``
     - Soldan Sağa
   * - ``||``
     - Soldan Sağa
   * - ``= += -= *= /= %= &= |= ^= <<= >>=``
     - Sağdan Sola

Bileşik atama operatörlerinden de yine birim (unit) değeri (yani ``()`` değeri) elde edilmektedir. Yani bu operatörler
de kombine edilememektedir.

Rust'ta ``++`` ve ``--`` operatörlerinin bulunmadığını söylemiştik. O halde örneğin bir değişkenin içerisindeki
değerin ``1`` artırılması tipik olarak şöyle yapılmaktadır:

.. code-block:: rust

    a += 1