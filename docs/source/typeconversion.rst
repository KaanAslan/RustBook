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

Biz bu bölümde temel türler arasındaki dönüştürmeleri göreceğiz. Ancak bu dönüştürmelerin dışında ``enum`` dönüştürmelerini ve
adres dönüştürmelerini bu konuların anlatıldığı bölümlerde ele alacağız. 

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

| **1.** Küçük işaretli tamsayı türünden büyük işaretli tamsayı türüne, küçük işaretsiz tamsayı türünden büyük işaretsiz
  tamsayı türüne yapılan dönüştürmelerde bilgi kaybı oluşmaz. Kaynak değer aynı biçimde hedef türle ifade edilir.

| **2.** Aynı tamsayı türünün işaretli ve işaretsiz biçimler arasında yapılan dönüştürmelerde sayının bitleri değişmez,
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

| **3.** Büyük tamsayı türünden (işaretli ya da işaretsiz) küçük tamsayı türüne (işaretli ya da işaretsiz) dönüştürmelerde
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

| **4.** Küçük işaretli tamsayı türünden büyük işaretli ya da büyük işaretsiz türe dönüştürme yapılırken önce küçük işaretli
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

Gerçek Sayı Türleri ile Tamsayı Türleri Arasındaki Dönüştürmeler
================================================================

Rust'ta gerçek sayı türleriyle tamsayı türleri arasında ``as`` operatörü ile dönüştürme uygulanırken aşağıdaki kurallar 
uygulanmaktadır:

| **1.**  ``f32`` ya da ``f64`` türünden bir değer tamsayı türlerine dönüştürüldüğünde noktadan sonraki kısım atılır, tam kısım 
  elde edilir. (Noktalı pozitif ya da negatif bir sayının noktadan sonraki kısmının atılmasına İngilizce *truncation 
  toward zero* denilmektedir.) Peki sayının noktadan sonraki kısmı atıldıktan sonra tam kısmı hedef türün sınırları 
  içerisinde kalmıyorsa ne olacaktır? İşte Rust'ta bu durumda eğer gerçek sayı pozitifse hedef türle ifade edilebilen 
  en büyük pozitif tamsayı, gerçek sayı negatif ise hedef türle ifade edilebilen en küçük negatif sayı elde edilmektedir.
  Örneğin:

.. code-block:: rust

   let f: f64 = 1000.12;
   let b: u8;

   b = f as u8;
   println!("{}", b);      // 255

Burada ``1000.12`` sayısının noktadan sonraki kısmı atıldıktan sonra ``1000`` değeri elde edilir. Ancak bu ``1000``
değeri hedef tür olan ``u8``'in sınırları dışında kalmaktadır. ``u8`` ile ifade edilecek en büyük pozitif sayı 
``255``'tir. Örneğin:

.. code-block:: rust

   let f: f64 = -1000.12;
   let b: i8;

   b = f as i8;
   println!("{}", b);      // -128

C'de gerçek sayı türlerine ilişkin bir değerin noktadan sonraki kısmı atılıp tam kısmı elde edildiğine bu değer hala
hedef türün sınırları içerisinde kalmıyorsa *tanımsız davranış (undefined behavior)* oluşmaktadır. (Ancak C
derleyicilerinin hemen hepsi bu tür durumlarda noktadan sonraki kısmı atılmış olan sayının yüksek anlamlı byte'larını
atarak dönüştürmeyi yapmaktadır.)

| **2.**  Tamsayı türlerinden ``f32`` ve ``f64`` türlerine dönüştürme yapılırken bir bilgi kaybı oluşmayabilir ya da bilgi kaybı
  oluşabilir. Bu tür durumlarda basamaksal kayıp değil mantis kaybı oluşuyorsa (yani sayının mertebesi aynı ama sayı tam
  olarak ifade edilemiyorsa) dönüştürülmek istenen tamsayıya en yakın hedef türe ilişkin gerçek sayı elde edilir. Burada
  en yakın demekle dönüştürülmek istenen tamsayıdan büyük ya da küçük olan (yani mutlak değerce) sayı kastedilmektedir.
  Örneğin ``i64`` türünden bir değer tam olarak ``f32`` türü ile ifade edilemeyebilir. Bu durumda ``i64`` değerine en 
  yakın ``f32`` değeri elde edilmektedir. (Bazen dönüştürülecek tamsayı değere en yakın ondan büyük ve ondan küçük iki 
  gerçek sayı birlikte bulunuyor olabilir. Bu durumda çift olan sayı tercih edilmektedir.) Örneğin:

.. code-block:: rust

   let a: i32 = 1234567890;
   let b: f32;

   b = a as f32;
   println!("{}", b);      // 1234568000

Burada ``1234567890`` sayısı ``f32`` türü ile tam olarak ifade edilememiştir. Ancak mantis kaybıyla ona en yakın bir sayı
elde edilmiştir.

Tamsayı türlerinden gerçek sayı türlerine dönüştürme yapılırken aynı basamakta bir sayı elde edilemiyorsa (yani hedef
gerçek sayı türünün basamaksal sınırları aşılıyorsa) bu duruma *basamaksal kayıp* denilmektedir. Programlama dillerinde
genel olarak basamaksal kayıplar tolere edilmemektedir. Rust'ta eğer dönüştürülecek tamsayı türünden değer hedef türün
sınırları içerisinde kalmıyorsa (yani basamaksal bir kayıp oluşuyorsa) bu durumda kaynak tamsayı pozitifse hedef türden
``+inf``, kaynak tamsayı negatifse hedef türden ``-inf`` değeri elde edilmektedir. Fakat böylesi bir durum ancak
``u128``'den ``f32`` yapılan dönüştürmelerde söz konusu olabilir.

Gerçek Sayı Türleri Arasındaki Döçnüştürmler
============================================

Rust'ta gerçek sayı türleri arasında ``as`` operatörü ile dönüştürme uygulanırken aşağıdaki kurallar uygulanmaktadır:

| **1.**   ``f32`` türünden ``f64`` türüne dönüştürmelerde bilgi kaybı oluşmaz. Dolayısıyla sayı tam olarak hedef türle ifade 
   edilir.

| **2.** ``f64`` türünden ``f32`` türüne dönüştürme yapılırken eğer mantis kaybı oluşuyorsa ``f32`` ile temsil edilen 
   dönüştürülecek sayıya en yakın sayı elde edilir. Yine eşit uzaklıkta sayılarda çift olan tercih edilmektedir. Eğer
   basamaksal bir kayıp söz konusu olursa dönüştürülecek sayı pozitifse ``+inf``, negatifse ``-inf`` değeri elde 
   edilmektedir.

char Türüyle İlgili Dönüştürmeler
=================================

``char`` türü ``as`` operatörü ile tamsayı türlerine dönüştürülebilir, ancak ``f32`` ve ``f64`` türlerine 
dönüştürülemez. ``char`` türü tamsayı türlerine dönüştürüldüğünde ilgili karakterin Unicode UTF-32 kod numarasına
(*code point*) ilişkin sayı elde edilmektedir. Rust'ta ``char`` türü Unicode UTF-32 kod numaralarını tutabilen ``4`` byte
genişlikte olduğu için ``char`` türünün dönüştürüleceği en uygun tamsayı türü de ``u32`` türüdür. Örneğin:

.. code-block:: rust

   let c: char = 'a';
   let a: u32;

   a = c as u32;
   println!("a: {}", a);           // 97

``char`` türü ``u32`` türünden daha küçük türlere dönüştürüldüğünde yüksek anlamlı byte'lar kırpılmaktadır. Örneğin:

.. code-block:: rust

   let c: char = 'ş';
   let a: i8;

   a = c as i8;            // kırpılma olacak
   println!("a: {}", a);

Rust'ta yalnızca ``u8`` türü ``as`` operatörüyle ``char`` türüne dönüştürülebilmektedir. Diğer türlerden ``char`` 
türüne dönüştürme yoktur. Örneğin:

.. code-block:: rust

   let c: char;
   let a: u8 = 97;

   c = a as char;
   println!("a: {}", c);       // a

bool Türüyle İlgili Dönüştürmeler
=================================

``bool`` türü ``as`` operatörüyle tamsayı türlerine dönüştürülebilir. Bu durumda ``true`` için ``1``, ``false`` için 
``0`` elde edilmektedir. Ancak ``bool`` türü gerçek sayı türlerine (``f32`` ve ``f64`` türlerine) dönüştürülemez. 
Tamsayı ya da gerçek sayı türlerinden ``bool`` türüne de ``as`` operatörüyle dönüştürme yapılamamaktadır. Örneğin:

.. code-block:: rust

   let b: bool = true;
   let a: i32;

   a = b as i32 + 10;
   println!("{}", a);      // 11

Geçerli Olan Tür Dönüştürmelerinin Listesi
==========================================

Şimdi de hangi temel türlerden hangi temel türlere ``as`` operatörüyle dönüştürme yapılacağını özet bir tabloyla
belirtelim:

.. list-table::
   :header-rows: 1

   * - Kaynak Tür
     - Hedef Tür
     - Dönüştürme Durumu
   * - Tamsayı Türleri
     - Gerçek Sayı Türleri
     - VAR
   * - Gerçek Sayı Türleri
     - Tamsayı Türleri
     - VAR
   * - ``bool`` Türü
     - Tamsayı Türleri
     - VAR
   * - ``bool`` Türü
     - Gerçek Sayı Türleri
     - YOK
   * - Herhangi Bir Tür
     - ``bool`` Türü
     - YOK
   * - ``char`` Türü
     - Tamsayı Türleri
     - VAR
   * - ``char`` Türü
     - Gerçek Sayı Türleri
     - YOK
   * - ``u8`` Türü
     - ``char`` Türü
     - VAR
   * - ``u8`` Dışındaki Türler
     - ``char`` Türü
     - YOK