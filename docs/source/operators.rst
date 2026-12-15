================
**Operatörler**
================

Bir programlama dilinde ilk öğrenilmesi gereken konulardan biri dildeki temel operatörlerdir. Bu bölümde Rust'taki
temel operatörleri ele alacağız. Özel amaçlı operatörleri ise  özel kıonulartın anlatıldığı bölümlerde ele alacağız.

Programlama dillerinde bir işleme yol açan ve işlem sonucunda bir değer üretilmesini sağlayan atomlara *operatör
(operator)* denilmektedir. Örneğin ``+``, ``-``, ``*``, ``/``, ``>``, ``<`` birer operatör atomdur. Tabii dillerdeki
operatörlerin sayısı fazla olduğunda artık klavyedeki özel semboller de yetmediği için anahtar sözcüklerden de
operatörler oluşturulmaktadır. Örneğin C'deki ``sizeof`` bir sembol olmadığı halde bir operatör belirtmektedir.

Operatörlerin Sınıflandırılması
===============================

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
=======================================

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
   :width: 50%
   :widths: 40 60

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

