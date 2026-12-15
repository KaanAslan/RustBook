########################
**İfadeler ve Deyimler**
########################

Bu bölümde önce *ifade (expression)* kavramını açıklayacağız, sonra *deyimler (statements)* konusuna bir giriş yapacağız.
Rust'ın kontrol deyimlerini ise operatörler konusundan sonra ayrı bir bölümde ele alacağız.

İfade Nedir?
============

Programlama dillerinde "değişkenlerin, sabitlerin ve operatörlerin her bir bileşimine" *ifade (expression)* denilmektedir.
Örneğin:

.. code-block:: text

   a
   10
   a + 10
   a[i] + b + 10
   10 + 20

birer ifadedir. Tek başına bir sabitin ifade belirttiğine, tek başına bir değişkenin ifade belirttiğine ancak tek başına
bir operatörün ifade belirtmediğine dikkat ediniz. Bir ifade alt ifadelerden oluşabilir. Yani bir ifade başka ifadelerin
operatörlerle bir araya getirilmesinden oluşabilir. Örneğin ``a * b + c * d`` ifadesi ``a * b`` ifadesi ile ``c * d``
ifadesinin ``+`` operatörü ile birleştirilmesiyle oluşturulmuştur.

Yer Belirten ve Değer Belirten İfadeler
---------------------------------------

Rust'ta ifadeler iki sınıfa ayrılmaktadır:

| **1.** Yer belirten ifadeler (*place expression*)
| **2.** Değer belirten ifadeler (*value expression*)

Yer belirten ifadeler C'deki *sol taraf değeri (lvalue)*, yer belirtmeyen ifadeler ise C'deki *sağ taraf değeri
(rvalue)* ile aynı anlamdadır. *The Rust Reference* dokümanları bu konuda şöyle demektedir:

*Note: Historically, place expressions were called lvalues and value expressions were called rvalues.*

Yer belirten ifadeler (place expressions) ismi üzerinde bellekte bir yer belirtmektedir. Dolayısıyla bu ifadelere atama
yapılabilir ve bu ifadelerin adresleri alınabilir. Değer ifadeleri ise bellekte bir yer belirtmeyen ifadelerdir. Bir
operatörün operand'ı kullanıldığı bağlamda ya yer ifadesi ya da değer ifadesi durumundadır. Örneğin:

.. code-block:: rust

   a = b + 10;

Burada a ifadesi bir yer ifadesi, b ve ``10`` birer değer ifadesi belirtmektedir. *The Rust Reference* dokümanlarında
hangi operatörlerin hangi operand'larının yer belirten ifade olarak ele alınacağı belirtilmiştir. Geri kalan durumlarda
operatörlerin operand'ları değer belirten ifade olarak ele alınmaktadır.

Deyim Nedir?
============

Programlama dillerindeki çalıştırma birimlerine *deyim (statement)* denilmektedir. Bir program deyimlerin
çalıştırılmasıyla çalışmaktadır. Örneğin aşağıda C'de yazılmış olan kod parçasına bakınız:

.. code-block:: c

   ...
   max = a[0];
   for (int i = 1; i < size; ++i)
       if (a[i] > max)
           max = a[i];
   printf("%d\n", max);
   ...

Bu kod parçasında üç deyim vardır. Bunları birer satır boşluk vererek belirtmek istiyoruz:

.. code-block:: c

   max = a[0];

   for (int i = 1; i < size; ++i)
       if (a[i] > max)
           max = a[i];

   printf("%d\n", max);

Burada ``for`` döngüsünün tamamının tek bir deyim olduğuna dikkat ediniz. Genel olarak programlama dillerinde ``for`` gibi, ``if``
gibi programın akışı üzerinde etkili olan deyimlere *kontrol deyimleri (control statements)*, Rust Programlama Dilinde
ise böyle deyimlere *bloklu deyimler (expression with block)* denilmektedir.

Basit Deyimler
--------------

C, C++, Java ve C# gibi imperative dillerin büyük çoğunluğunda bir ifade bir sonlandırıcı (tipik olarak ``;``) ile
sonlandırıldığında bu ifade deyim haline gelmektedir. Bu tür deyimlere pek çok programlama dilinde *basit deyim (simple
statement)* ya da *ifadesel deyim (expression statement)* denilmektedir. Örneğin:

.. code-block:: c

   max = a[0]

biçimindeki atom yığını C'de bir ifade belirtmektedir, deyim belirtmemektedir. Ancak örneğin:

.. code-block:: c

   max = a[0];

artık burada ifadenin sonuna ``;`` yerleştirildiği için bu atom yığını bir deyim belirtmektedir. Benzer biçimde
örneğin:

.. code-block:: c

   printf("%d\n", max)

biçimindeki atom yığını bir ifade belirtirken bunun sonuna ``;`` yerleştirirsek artık bu bir deyim belirtir hale
gelmektedir:

.. code-block:: c

   printf("%d\n", max);

Deyimlerin Deyimleri İçermesi Durumu
------------------------------------

Bir öğenin kendisi gibi başka öğeleri içermesi durumuna *özyineleme (recursion)* denilmektedir. Doğada ve bilgisayar
bilimlerinde özyinelemeyle sıkça karşılaşılmaktadır. Örneğin bir dizin (directory) kendisi gibi dizinleri
içerebilmektedir. İşte bir deyim de başka deyimleri içerebilir. Örneğin:

.. code-block:: rust

   if koşul {
       ifade1;
       ifade2;
       loop {
           //...
       }
   }
   else {
       ifade3;
       ifade4;
   }

Burada bloklar da bir deyimdir. Ancak bu bloklar bağımsız birer deyim değil ``if`` deyiminin içerisindeki deyimlerdir. Blok
deyimlerinin içerisinde de başka deyimler vardır. Bu durumu bir kutunun içerisinde başka kutuların olduğu duruma
benzetebiliriz. Örneğin bir kutunun içerisinde birtakım nesneler ve başka kutular olsun. O kutuların içerisinde de başka
kutular olsun. Böyle bir kutuya dışarıdan baktığımızda yalnızca bir tane kutu görürüz. Çünkü diğer kutular bu kutunun
içerisindedir. İşte benzer biçimde yukarıdaki kod parçasına dışarıdan bakıldığında tek bir deyim görülecektir. Diğer
deyimler buradaki ``if`` deyiminin içerisindedir.

Rust Gramerinde Deyimler ve İfadeler
====================================

Rust'ın bir *ifadesel dil (expression language)* olduğunu belirtmiştik. *The Rust Reference* dokümanlarında *deyim (statement)* 
için BNF grameri şöyle verilmiştir:

.. code-block:: text

   Statement :
         ;
       | Item
       | LetStatement
       | ExpressionStatement
       | MacroInvocationSemi

Burada bir deyimin yalnızca bir ``;`` atomundan (C, Java ve C# gibi dillerdeki boş deyim), bir *program öğesinden
(Item)*, bir *ifadesel deyimden (ExpressionStatement)* ya da bir *makro çağrımından (MacroInvocationSemi)* oluşturulabileceği
belirtilmektedir. Biz bu gramerdeki *ExpressionStatement* ara sembolüne *ifadesel deyim* diyeceğiz. Gramerdeki
*ExpressionStatement* ara sembolü şöyle açılmaktadır:

.. code-block:: text

   ExpressionStatement :
         ExpressionWithoutBlock ;
       | ExpressionWithBlock ;?

Buradaki ``ExpressionWithoutBlock ;`` bir ifadenin sonuna ``';'`` getirilerek deyim oluşturulabileceğini belirtmektedir.
``ExpressionWithBlock`` ise küme parantezlerine sahip olan sentaktik yapıları (yani diğer dillerdeki bileşik deyimleri, ``if``
gibi, for gibi deyimleri) belirtir. Gramerdeki ``ExpressionWithBlock`` bir ifadenin parçası olmaksızın bu bloklu yapıların
tek başına kullanılması durumunu anlatmaktadır. Ayrıca bu BNF gramerine göre ``ExpressionWithBlock`` sembolünden sonra
``;`` bulunabilir ya da bulunmayabilir. Bu gramerden çıkan sonuçları birkaç örnekle açıklamak istiyoruz.
Aşağıdaki ifadesel deyime dikkat ediniz:

.. code-block:: rust

   x = if (koşul) {
       //...
   }
   else {
       //...
   };

Burada aslında bir atama işlemi söz konusudur. Dolayısıyla bu kod parçası gramerde ``ExpressionWithoutBlock ;`` biçiminde
açılmaktadır. Burada ``;`` atomunun deyim oluşturmak için ifadenin sonuna yerleştirilmesi zorunludur. Aşağıdaki kod
parçasına dikkat ediniz:

.. code-block:: rust

   if (koşul) {
       //...
   }
   else {
       //...
   }

Burada bloklu sentaks yapısı kendi başına kullanılmıştır. Dolayısıyla bu sentaks gramerde ``ExpressionWithBlock ;?`` ile
açılır. Bu durumda ``;`` atomunun kullanılıp kullanılmayacağı isteğe bağlıdır. Yani bu gramere göre yukarıdaki ``if``
deyimi şöyle de yazılabilirdi:

.. code-block:: rust

   if (koşul) {
       //...
   }
   else {
       //...
   };

Rust'ta bloklu deyimler bir değer üretmiyorsa (yani ``()`` dışında bir değer üretmiyorsa) onların sonuna ``;`` atomu
getirilmeyebilir. Ancak bunlar bir değer üretiyorsa onların sonuna ``;`` atomunun getirilmesi zorunludur. Örneğin:

.. code-block:: rust

    if koşul {
        println!("doğru");
    }
    else {
        println!("yanlış");
    }

Burada ``if`` ifadesi (`ìf`` deyimi de diyebiliriz)  bir değer üretmemektedir. (Yani ``()`` değeri üretmektedir). Bu durumda 
bu ifadeyi deyim haline getirmek için ifadenin sonuna ``;`` getirilmeyebilir. Ancak örneğin:

.. code-block:: rust

    if koşul {
        println!("doğru");
        10
    }
    else {
        println!("yanlış");
        20
    };

Burada ``if`` ifadesi bir değer üretmektedir. Artık bunun deyim haline getirilmesi için bunun sonuna ``;`` getirilmesi gerekir. 
Tabii yine de yukarıdaki kodda mantıksal bir sorun vardır. Bu kodda ``if`` ifadesi değer ürettiği halde bu değer kullanılmamıştır. 
Bu durumda ``if`` ifadesinin bir değer üretmesinin anlamı da kalmamıştır. Örneğin:

.. code-block:: rust

    x = if koşul {
        println!("doğru");
        10
    }
    else {
        println!("yanlış");
        20
    };

Burada artık gramere göre bloklu bir ifade söz konusu değildir, bu bir atama deyimidir. Atama deyimin sağındaki if ifadesi 
vardır. Dolayısıyla buradaki son ``;`` atomu atama deyiminin sonunda olması gereken ``;`` atomudur. 

Şimdi ilginç bir duruma bakalım. Aşağıdaki gibi bir kod parçası söz konusu olsun:

.. code-block:: rust

    if koşul {
        //...        
    }
    else {
        //...
    } [2];

Burada iki deyim mi vardır yoksa tek deyim mi vardır? İşte Rust derleyicisi burada ``if`` ifadesinin bir değer üretip 
üretmediğine (yani ``()`` değerini üretip üretmediğine) bakmaktadır. Eğer ``if`` ifadesi bir değer üretmiyorsa bu ``if`` ifadesinin
sonunda ``;`` bulunması zorunlu değildir, dolayısıyla burada iki ayrı deyim vardır. Ancak if ifadesi bir değer üretiyorsa burada 
tek bir deyim vardır. (Tabii bu durumda ``if`` ifadesinden üretilen değere ``[]`` operatörü uygulanamazsa derleme zamanında error
oluşacaktır.)

Rust'ta tıpkı C'de olduğu gibi etkisiz kodlar geçersiz kabul edilmemektedir. Örneğin:

.. code-block:: rust

   a + b;
   10 + 20;
   30;
   a[i];

gibi deyimler programda bir durum değişikliği yaratmadığı halde Rust'ta geçerlidir. Tabii etkisiz deyimlerin geçerli
olduğu programlama dillerinde derleyiciler bu tür durumlarda *uyarı mesajı (warning)* verebilmektedir. Java ve C# gibi 
bazı dillerde ise etkisiz ifadelerden deyim yapılamamaktadır.

Bloklu Yapılar: Deyim midir, İfade midir?
-----------------------------------------

Peki Rust gramerine göre Rust'taki ``if`` gibi ``while`` gibi bloklu yapılar bir deyim midir yoksa bir ifade midir? İşte Rust
gramerine göre bu bloklu yapılar birer ifadedir. Ancak bunlar bir değer üretmiyorsa aynı zamanda bir deyim de belirtmektedir. 
Ancak eğer bunlar bir değer üretiyorsa bu durumda bunların deyim belirtmesi için ``;`` ile sonlandırılmış olmaları gerekir. 
Örneğin:

.. code-block:: rust

   if koşul {
        println!("one");
        println!("two");
   }
   else {
        println!("three");
        println!("four");
   }

Buradaki ``ìf`` ifadesi aynı zamanda bir deyim de belirtmektedir. Fakat örneğin:

.. code-block:: rust

   if koşul {
        println!("one");
        println!("two");
        10
   }
   else {
        println!("three");
        println!("four");
        20
   }

Buradaki ``ìf`` ifadesi deyim belirtmez, bu ifadenin deyim belirtmesi için sonuna ``;`` atomunun yerleştirilmesi gerekir.

