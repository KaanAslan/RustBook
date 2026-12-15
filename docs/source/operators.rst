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

| **1.** İşlevlrine Göre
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
| **2.** 2) Tek Operand'lı Operatörler (Unary Operators)
| **3.** Üç operand'lı Operatörler (Ternary Operators)

Operatörlerin büyük bölümü iki operand'lıdır. Örneğin biz ``*`` operatörünü kullanırken onun soluna ve sağına iki
operand yerleştiririz. ``!`` operatörü gibi, işaret ``-`` operatörü gibi operatörlerin ise tek operand'ı vardır. Örneğin
biz iki değeri mantıksal NOT işlemine sokmayız, tek bir değeri mantıksal NOT işlemine sokarız. Nihayet çok seyrek olarak
programlama dillerinde üç operand'lı operatörler de bulunabilmektedir. Örneğin C, Java ve C# gibi dillerdeki ``?:``
operatörü üç operand'lı bir operatördür. 