======================
**Tür Dönüştürmeleri**
======================

Bu bölümde Rust'ta tür dönüştürmelerini göreceğiz. Anımsanacağı gibi Rust'ta bir atama işlemi söz konusu olduğunda
kaynak türle hedef türün aynı olması gerekiyordu. (Bunun referanslar ve göstericiler bağlamında bazı istisnalar vardır.)
Tabii programlama dillerinin büyük çoğunluğunda ilkdeğer verme de, fonksiyon çağırılırken argümanlardan parametre
değişkenlerine aktarım da, fonksiyonun geri dönüş değerinin oluşturulması da bir çeşit atama işlemi gibi ele
alınmaktadır. Yani bu bağlamlarda da atama işlemindeki semantik uygulanmaktadır. Dolayısıyla Rust'ta nasıl atama
operatörünün kaynak ve hedef türleri aynı olmak zorundaysa argümanın türüyle parametre değişkeninin türünün, ``return``
ifadesinin türüyle fonksiyonun geri dönüş değeri türünün de aynı olması gerekmektedir.

as Operatörü
============

Rust'ta farklı türleri birbirine atamak için ya da iki operand'lı operatörlerle işleme sokmak için ``as`` opetratörü 
ile açıkça tür dönüştürmesi yapılmalıdır. as operatörü iki operand'lı araek (binary infix) bir operatördür. Operatörün sol 
tarafındaki operand dönüştürülecek ifadeyi sağ tarafındaki operand dönüştürülecek türü belirtir. Örneğin:

.. code-block:: rust

   let a: i32 = 10;
   let b: i16;

   b = a as i16;

Burada a değişkeni *açıkça (explicitly)* i16 türüne dönüştürülmüştür. Tabii programlama dillerinde genel olarak tür
dönüştürmesi hep geçici nesne yoluyla yapılmaktadır. Yani biz bir ifadeyi bir türe dönüştürürken önce derleyici hedef
tür türünden geçici bir nesne oluşturur, kaynak değeri bu geçici nesneye atar, işlemde bu geçici nesneyi kullanır, 
işlem bitince de geçici nesneyi yok eder. Örneğin:

.. code-block:: rust

   b = a as i16;

Burada ``a``'nın türü ``i16`` olarak değiştirilmemektedir, ``i16`` türünden geçici bir değişken yaratılıp ``a``'nın içerisindeki 
değer o değişkene atanıp işlemde o değişken kullanılmaktadır. Tabii derleyiciler buradaki geçici değişkeni olanak elveriyorsa
CPU'nun yazmaçlarında yaratmaktadır. Yani bu geçici değişkenlerin yaratılması genellikle bir performans kaybına yol
açmaz.

Rust'ta iki operand'lı operatörlerin operand'larının da aynı türden olması gerektiğini anımsayınız. Aşağıdaki toplama
işlemi operand'lar farklı türlerden olduğu için error ile sonuçlanacaktır:

.. code-block:: rust

   let a: i32 = 10;
   let b: i16 = 20;
   let result: i32;

   result = a + b;       // error!

Bu tür durumlarda da bir operand'ın açıkça diğerinin türüne (tipik olarak büyük türe) ``as`` operatörüyle dönüştürülmesi gerekir. 
Örneğin:

.. code-block:: rust

   let a: i32 = 10;
   let b: i16 = 20;
   let result: i32;

   result = a + b as i32;          // geçerli
   print!("{} ", result);          // 30

``as`` operatörü öncelik tablosunda aritmetik operatörlerden daha yüksek öncelikli grupta bulunmaktadır:

.. list-table::
   :header-rows: 1

   * - Operatörler
     - Associativity
   * - ``()``
     - Soldan Sağa
   * - ``- !``
     - Sağdan Sola
   * - ``as``
     - Soldan Sağa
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

Örneğin:

.. code-block:: rust

   result = a + b as i16;

işleminde operatörler şu sırada işleme sokulacaktır:

.. code-block:: text

   İ1: b as i16
   İ2: a + İ1
   İ3: result = İ2

Eğer bir işlem sonucunu bir türe dönüştürmek istiyorsanız parantez kullanmalısınız:

.. code-block:: rust

   c = (a + b) as i32;

Bazı dönüştürmeler bilgi kaybına yol açmazlar. Örneğin ``i16`` türünden bir ifadenin ``i32`` türüne dönüştürülmesi sırasında
bir bilgi kaybı oluşmaz. Genel olarak küçük türden büyük türe yapılan dönüştürmeler bilgi kaybına neden olmamaktadır. 
C gibi bazı programlama dillerinde temel türlerin her biri diğerine *otomatik olarak (implicitly)* dönüştürülebilmektedir. 
Java ve C# gibi bazı dillerde ise yalnızca bilgi kaybına yol açmayacak dönüştürmeler otomatik yapılabilmektedir. Örneğin
Java ve C#'ta int türünden ``long`` türüne otomatik dönüştürme olduğu için ``int`` türü ``long`` türüne atanabilmektedir.
Ancak ``long`` türünden int türüne otomatik dönüştürme olmadığı için ``long`` türü ``int`` türüne atanamamaktadır. İşte
tür dönüştürmeleri ele alınırken bilgi kaybına yol açabilecek dönüştürmelerin nasıl gerçekleştiği üzerinde durulmalıdır.
Biz de izleyen paragraflarda tek tek bu durumun üzerinde duracağız.

