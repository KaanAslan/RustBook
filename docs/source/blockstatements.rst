===================
**Bloklu Deyimler**
===================

Bu bölümde Rust'taki ``if`` gibi, ``for`` gibi temel bloklu deyimleri ele alacağız. Ancak bazı bloklu deyimler *kalıp 
uyuşumu (pattern matching)* konusu ile ilgili olduğu için onları ``enum`` türünü gördükten sonra gözden geçireceğiz. 
Rust'ta deyimlerin de birer ifade gibi kullanılabildiğini dolayısıyla deyimlerin de değer ürettiğini belirtmiştik. 
Bu nedenle Rust dünyasında *bloklu deyimler* yerine *bloklu fadeler*, ``if`` deyimi, ``while`` deyimi gibi terimler yerine 
``if`` ifadesi, ``while`` ifadesi gibi terimler tercih edilmektedir.

*The Rust Reference* dokümanlarında *deyimler (statements)* için oluşturulan BNF gramerini anımsayınız:

.. code-block:: text

   Statement :
     ;
     | Item
     | LetStatement
     | ExpressionStatement
     | MacroInvocationSemi

Burada ExpressionStatement ara sembolü şöyle açılmaktadır:

.. code-block:: text

   ExpressionStatement :
     ExpressionWithoutBlock ;
     | ExpressionWithBlock ;?

Bu *BNF grameri* ifadesel deyimlerin iki biçimde oluşturulabileceği belirtilmektedir:

| **1.** Bir ifadenin sonuna ``';'`` getirilerek o ifade deyim yapılabilir.
| **2.** Blok içeren sentaktik yapılar sonunda ``';'`` olmasa da deyim belirtmektedir.

Biz daha önceki konularda bloklu yapıların sonunda ifade varsa bloklarının sonuna ``';'`` atomunun getirilmesi
gerektiğini görmüştük. Anımsayacağınız gibi blokların sonunda *ifade* yoksa ya da ``()`` ifadesi varsa onların sonunda ``;``
atomu bulunmasa bile o bloklar deyim belirtiyordu.

Gramerdeki ``ExpressionWithBlock`` ara sembolü de şöyle açılmıştır:

.. code-block:: text

   ExpressionWithBlock :
     OuterAttribute*
     (
     BlockExpression
     | ConstBlockExpression
     | UnsafeBlockExpression
     | LoopExpression
     | IfExpression
     | IfLetExpression
     | MatchExpression
     )

``LoopExpression`` ara sembolü de şöyle açılmıştır:

.. code-block:: text

   LoopExpression
        LoopLabel? (
            InfiniteLoopExpression
        | PredicateLoopExpression
        | IteratorLoopExpression
        | LabelBlockExpression
        )

Görüldüğü gibi Rust'ta ``if`` ifadesi, döngü ifadeleri ve ``match`` ifadesi gramere birer *blok ifadesi* olarak  yerleştirilmiştir. 


Klavyeden (stdin Dosyasından) Okuma İşlemleri
=============================================

Şimdiye kadar klavyeden (``stdin`` dosyasından) okuma yapmadık. Maalesef Rust'ta klavyeden okuma yapmak ancak birkaç
satırlık kodla sağlanabilmektedir. Bu birkaç satırlık kod içerisinde henüz görmediğimiz birtakım konular da
kullanılmaktadır. Biz de bu bölümde ayrıntılara girmeden klavyeden okumanın kalıp olarak nasıl yapıldığı üzerinde
duracağız.

Rust'ın ``stdout`` dosyası varsayılan durumda *satır tabanlı (line buffered)* tamponlanmaktadır. Dolayısıyla yazılanların
ekranda görünmesi için (aygıta aktarılması için) ya yazının sonuna ``\n`` karakterinin iliştirilmesi ya da ``stdout`` 
dosyasının flush edilmesi gerekmektedir. ``stdout`` dosyasının flush edilmesi şöyle yapılmaktadır:

.. code-block:: rust

   use std::io::Write;

   print!("Bir sayı giriniz:");
   std::io::stdout().flush().expect("cannot flush stdout!..");

Burada ``std::io::stdout()`` çağrısı ``stdout`` dosya nesnesine erişmeyi sağlamaktadır. Bu edilen bu yapı değeriyle yapının 
``flush`` metodu çağrılmıştır. Ancak ``flush`` metodu başarısız da olabilmektedir. Burada ``expect`` çağrısının argümanı 
flush başarısız olursa ``stderr`` dosyasına (default olarak ekrana) basılacak yazıyı belirtmektedir. Bu yazı basıldıktan 
sonra panic oluşacak ve programın çalışması sonlanacaktır. Tabii ``stdout`` dosyasının flush edilmesinde bir sorun ortaya
çıkması normal koşullarda mümkün değildir. Aslında biz ``flush`` metodunun geri dönüş değerini hiç dikkate almayabilirdik:

.. code-block:: rust

   use std::io::Write;

   print!("Bir sayı giriniz:");
   std::io::stdout().flush();

Ancak bu durumda Rust derleyicisi bir uyarı verecektir.

Yukarıdaki kod parçasında ``Write`` isimli bir trait'in ``use`` deyimi ile faaliyet alanına sokulduğunu görüyorsunuz.
``flush`` metodunun çağrılması için bu ``Write`` trait'inin faaliyet alanı içerisinde bulunması gerekmektedir. Bu
konular ileride çeşitli bölümlerde ele alınacaktır.

Rust'ta klavyeden (``stdin`` dosyasından) ``i32`` gibi bir türden okuma yapmak için önce bir satır String olarak okunur,
sonra bu satır parse edilerek hedef türe (örneğin ``i32`` türüne) dönüştürülür. Bu işlem şöyle yapılmaktadır:

.. code-block:: rust

   let val: i32;
   let mut s: String = String::new();

   std::io::stdin().read_line(&mut s).expect("cannot read line!..");
   val = s.trim().parse().expect("cannot parse!..");

Bu kodu satır satır ele alıp açıklayalım:

.. code-block:: rust

   let mut s: String = String::new();

Burada ``String`` isimli bir yapı değişkeni içi boş olarak yaratılmaktadır. String yapısı Rust'ın standart kütüphanesinde
bulunan string işlemleri yapan bir yapıdır. Bu yapıyı nesne yönelimli programlama dillerindeki string sınıflarına
benzetebilirsiniz. Şimdi aşağıdaki satırı açıklayalım:

.. code-block:: rust

   std::io::stdin().read_line(&mut s).expect("cannot read line!..");

Burada önce ``std::io::stdin()`` çağrısı ile ``stdin`` dosyasına ilişkin bir yapı türünden değer elde edilmiştir. Bu 
yapı türüne ilişkin değerle yapının ``read_line`` metodu çağrılmıştır. Bu metot klavyeden (``stdin`` dosyasından) bir 
satır okuyarak okunanları String değişkeninin içine yerleştirmektedir. ``read_line`` metodunu çağırırken String 
değişkeninin adresi ``&mut`` operatörüyle alınarak metoda verilmiştir. ``read_line`` metodu başarısız olabilmektedir. 
Örneğimizde metodun başarısı ele alınmış ve eğer metot başarısız olursa (gerçi başarısız olması pek de mümkün değildir) 
``stderr`` dosyasına bir mesaj bastırılarak panic oluşturulmuştur. Şimdi de aşağıdaki satırı açıklayalım:

.. code-block:: rust

   val = s.trim().parse().expect("cannot parse!..");

``read_line`` metodu klavyeden (``stdin`` dosyasından) bir satır okuduğunda satırın sonundaki ``'\n'`` karakterini de
String değişkenine yerleştirmektedir. Dolayısıyla bu yazıyı parse etmeden önce bu ``'\n'`` karakterinden kurtulmak 
gerekir. String yapısının ``trim`` metodu yazının başındaki ve sonundaki boşluk karakterlerini (white space) atmaktadır. 
``trim`` metodu string dilimine (``&str`` türüne) geri dönmektedir. Bu string dilimi ile ``str`` yapısının ``parse`` 
metodu çağrılmıştır. İşte yazıyı ``i32`` türüne dönüştüren bu ``parse`` metodudur. Ancak ``parse`` metodu da başarısız 
olabilmektedir. Aynı gerekçelerle metodun başarısı yine yapının ``expect`` metodu ile ele alınmıştır. Eğer ``parse`` 
metodu başarısız olursa ``stderr`` dosyasına bir mesaj basılacak ve panic durumu oluşacaktır. Ancak yukarıdaki kodda 
kişilerin bir nokta kafasını karıştırmaktadır. ``parse`` metodu hangi türe dönüştürme yapacağını nereden bilmektedir? 
İşte bu konu Rust'ın *generic* mekanizmasıyla ilgilidir ve ileride ele alınacaktır. Yukarıdaki kodda derleyici ifade 
``i32`` türüne atandığı için i32'ye dönüştürme yapan ``parse`` metodunu çağırmaktadır. Örneğin biz yukarıdaki kodda 
``f64`` türünden okuma yapmak isteseydik yalnızca val değişkeninin türünü değiştirmemiz yeterli olacaktı:

.. code-block:: rust

   let val: f64;
   let mut s: String = String::new();

   std::io::stdin().read_line(&mut s).expect("cannot read line!..");
   val = s.trim().parse().expect("cannot parse!..");

Yukarıdaki işlemleri bir fonksiyona da yaptırabiliriz. Örneğin:

.. code-block:: rust

   fn getval() -> i32 {
       let mut buf: String = String::new();

       std::io::stdin().read_line(&mut buf).expect("read line failed");
       buf.trim().parse().expect("parse into number")
   }

Burada ``getval`` fonksiyonu klavyeden okunan ``i32`` türünden bir değerle geri dönmektedir. Bu fonksiyonu farklı türü
okuyacak hale getirmek için tek yapılacak şey geri dönüş değerinin türünü değiştirmektir:

.. code-block:: rust

   fn getval() -> f64 {
       let mut buf: String = String::new();

       std::io::stdin().read_line(&mut buf).expect("read line failed");
       buf.trim().parse().expect("parse into number")
   }

Artık fonksiyon ``f64`` türünden (C'deki double türünden) değerle geri dönmektedir.

Aslında yukarıdaki fonksiyonu *genel (generic)* biçimde de yazabiliriz. Biz *genel fonksiyonlar (generic functions)*
konusunu ileride göreceğiz. Ancak burada açıklama fonksiyonun genelleştirilmiş halini aşağıda veriyoruz.

.. code-block:: rust

   fn getval<T>() -> T
   where
       T: std::str::FromStr,
       <T as std::str::FromStr>::Err: std::fmt::Debug,
   {
       let mut buf = String::new();
       std::io::stdin()
           .read_line(&mut buf)
           .expect("cannot read line!..");
       buf.trim()
           .parse::<T>()
           .expect("cannot parse!..")
   }

.. code-block:: rust

   use std::io::Write;

   fn main() {
       let val: i32;

       print!("Bir sayı giriniz:");
       std::io::stdout().flush().expect("cannot flush stdout!");

       val = getval();
       print!("{}\n", val * val);
   }

   fn getval<T>() -> T
   where
       T: std::str::FromStr,
       <T as std::str::FromStr>::Err: std::fmt::Debug,
   {
       let mut buf = String::new();
       std::io::stdin()
           .read_line(&mut buf)
           .expect("cannot read line!..");
       buf.trim()
           .parse::<T>()
           .expect("cannot parse!..")
   }

