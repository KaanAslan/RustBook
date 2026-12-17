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

Tamsayı Türleri Arasındaki Dönüştürmeler
========================================

Rust'ta tamasayı türleri arasında ``as`` operatörü ile dönüştürme uygulanırken aşağıdaki kurallar uygulanmaktadır:

* Küçük işaretli tamsayı türünden büyük işaretli tamsayı türüne, küçük işaretsiz tamsayı türünden büyük işaretsiz
  tamsayı türüne yapılan dönüştürmelerde bilgi kaybı oluşmaz. Kaynak değer aynı biçimde hedef türle ifade edilir.

* Aynı tamsayı türünün işaretli ve işaretsiz biçimler arasında yapılan dönüştürmelerde sayının bitleri değişmez,
  yalnızca işaret bitinin anlamı değişir. Örneğin:

.. code-block:: rust

   let a: i32 = -1;             // 0xFFFFFFFF
   let b: u32;

   b = a as u32;
   println!("{}", b);           // 4294967295

``i32`` içerisindeki ``-1`` değeri tüm bitler ``1`` olan bir değerdir. Tüm bitleri ``1`` olan bir sayı ``u32`` türünden 
bir değişkenin içerisine yerleştirilirse bu değer en büyük pozitif sayı haline gelir. Örneğin:

.. code-block:: rust

   let a: u32 = 4294967294;            // 0xFFFFFFFE
   let b: i32;

   b = a as i32;
   println!("{}", b);                  // -2

* Büyük tamsayı türünden (işaretli ya da işaretsiz) küçük tamsayı türüne (işaretli ya da işaretsiz) dönüştürmelerde
  sayının yüksek anlamlı bitleri atılır, düşük anlamlı bitleri atanır. Tabii eğer kaynak türe ilişkin değer hedef türün
  sınırları içerisinde kalıyorsa bir bilgi kaybı söz konusu olmaz.

Örneğin:

.. code-block:: rust

   let a: i32 = -2;            // 0xFFFFFFFE
   let b: i16;

   b = a as i16;
   println!("{}", b);          // -2

Burada ``i32`` içerisindeki ``-2`` değeri ``0xFFFFFFFE`` bitlerine sahip olacaktır. Biz yüksek anlamlı ``2`` byte'ı atıp 
düşük anlamlı ``2`` byte'ı elde edersek ``0xFFFE`` bitleri oluşur. Bu da zaten ``i16`` türü için ``-2``'dir. Görüldüğü gibi 
``i32`` içerisindeki ``-2`` değeri ``i16`` ile temsil edilebildiğinden dolayı bilgi kaybı söz konusu olmamıştır. 
Örneğin:

.. code-block:: rust

   let a: i32 = -2;            // 0xFFFFFFFE
   let b: u8;

   b = a as u8;
   println!("{}", b);          // 254

Burada yine ``i32`` içerisindeki değerin yüksek anlamlı byte'ları atılıp düşük anlamlı byte'ları elde edilmiştir. Bu da
``0xFE`` bitleridir. Tabii bu bitler işaretsiz ``1`` byte'lık bir değişkenin içerisine yerleştirildiği için ``254`` olarak
ele alınacaktır.

* Küçük işaretli tamsayı türünden büyük işaretli ya da büyük işaretsiz türe dönüştürme yapılırken önce küçük işaretli
  türdeki bitlerin hepsi büyük tamsayı türünün düşük anlamlı bitlerine yerleştirilir. Sonra geri kalan bitler kaynak
  türe ilişkin değer negatif ise ``1``'lerle pozitif ise ``0``'larla doldurulur. Örneğin:

.. code-block:: rust

   let a: i8 = -1;             // 0xFF
   let b: u32;

   b = a as u32;
   println!("{}", b);          // 4294967295 = 0xFFFFFFFF

Burada kaynak türdeki değer işaretli ve negatiftir. ``1`` byte içerisinde ``-1`` değeri ``0xFF`` bitlerinden oluşmaktadır.
Buradaki sayı negatif olduğu için ``u32``'ye dönüştürme yapılırken geri kalan ``3`` byte ``1``'lerle doldurulacaktır.
Dolayısıyla sayı çok büyük pozitif bir sayı haline gelmektedir. Burada ``i8`` içerisindeki ``-1`` değerinin ``u32`` 
türüne ``+1`` olarak dönüştürülmediğine dikkat ediniz. Tabii yukarıdaki örnekte küçük türle belirtilen değer pozitif 
olsaydı doldurma ``0`` bitleriyle yapılacak ve aslında yine aynı pozitif sayı elde edilecektir. Örneğin:

.. code-block:: rust

   let a: i8 = 1;              // 0x01
   let b: u32;

   b = a as u32;
   println!("{}", b);          // 0x00000001 = 1

Yalnızca C standartlarında değişik bir anlatım kullanılmıştır.  C standartlarında küçük işaretli tamsayı türünden büyük 
işaretsiz tamsayı türüne dönüştürmenin iki aşamada yapılacağı söylenmiştir: Önce kaynak değer hedef türün işaretli 
biçimine sonra hedef türün işaretli biçiminden işaretsiz biçimine dönüştürülmektedir.