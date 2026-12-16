B KISMI DONANIM TEMELLERİ:
B1. ORTAK KAVRAMLAR 
Tork ve Açısal Hız:Tork,bir cismin bir eksen etrafında dönmesini sağlayan döndürme kuvvetidir 
kuvvet veya dönme momenti olarak da bilinir.Örnek: Dikey eksen motorunun, ağır namlu ve sensör grubunu yerçekimine karşı yukarı 
kaldırıp hedef üzerinde sabit tutabilmesi için uyguladığı kuvvettir.
Açısal Hız,dönen cismin birim zamanda ki açısal yer değiştirmesini ifade eden vektörel büyüklüktür.
Örnek: Hızlı hareket eden bir hedefi takip ederken taret gövdesinin yatay eksende saniyede 90° dönerek hedefe kilitlenme hızıdır.

Dişli Oranı(redüksiyon) ve boşluk(backlash):birbirine bağlı iki dişli arasında hareket aktarılırken çıkış dişlisinin diş sayısının 
giriş dişlisinin diş sayısına bölünmesiyle bulunan ve devir ile tork değişimini belirleyen temel orandır.Örnek :2 eksenli hava 
savunma taretinin dikey ekseninde kullanılan 20:1 dişli oranı sayesinde, motorun ürettiği tork 20 kat artırılarak ağır kamera ve
atış modülü yerçekimine karşı sarsıntısız ve yüksek hassasiyetle yukarı-aşağı hareket ettirilir.Boşluk ise iki dişli 
arasındaki boşluğu ifade eder.Örnek:Yatay eksende hızla manevra yapan bir İHA takip edilirken taret aniden ters yöne döndüğünde, 
dişlilerdeki boşluk yüzünden namlu ucunda hedefi ıskalamaya yol açacak milimetrik bir gecikme ve açı kaybı yaşanır.

Step motor ve servo motor farkı: Step motorlar geri beslemesiz çalışıp darbe sinyallerini belirli açısal adımlara dönüştürerek
dönen motordur adım adım ilerlemektedir, Örnek:kamera ve lazer modülünün bağlı olduğu dikey ekseni kontrol etmek için tercih
edebiliriz. servo motorlar geri beslemeli çalışır yani içinde potansiyometre gibi geri besleme elemanları vardır stepe göre daha
performanslı motordur.Örnek: Hava savunma görevinde gökyüzünde hızla manevra yapan hedefleri kaçırmamak için taretin hem yatay
hem dikey ana eksenlerinde tercih ederiz; ani dur-kalklarda bile namluyu hedefin üstünde sabit tutar.

Motor Sürücü ve PWM Sinyali:Motor Sürücü mikrodenetliyicen gelen düşük sinyali alıp motorla arasında bağlantıyı kuran motorun 
ihtiyacı olan akım ve gerilimi sağlayan elektronik devredir.Örnek:kamera hedefi sağa doğru tespit ettiğinde, mikrodenetleyici 
yatay eksen motoruna dönme komutu gönderir. Motor sürücü bu zayıf sinyali alır, bataryadan çektiği yüksek akımla motoru besler 
ve tareti hedefe doğru hassas bir şekilde döndürür.PWM Sinyali ise Darbe Genişlik modülasyonu olarak isimlendirilir, kare dalga 
sürekli açılıp kapatılır.Sinyalin duty cycle incelenerek cihaza gelen ortalama güç kontrol edilir.Örnek:PWM sinyalinin görev 
döngüsün üartırarak hedefin uzakta olduğu durumlarda taretin hızlı dönmesini sağlarız; hedefe yaklaştığımızda ise bu oranı
düşürerek motorları yavaşlatır ve hassas nişan alırız.

Limit anahtarı ve acil durdurma (E-Stop):Hareketli bir parçanın varlığını algılayıp elektriksel sinyal üreten elektromekanik 
anahtardır.Örnek:Limit anahtarı motorların mekanik sınırları aşıp kablolara veya dişlilere zarar vermesini önlemek için
kullanılır.Acil durdurma tehlikeli bir durumda makineyi tek tuşla durdurma komutudur.Örnek : eksenler kontrolsüz döndüğünde
veya fiziksel sınır ihlali/çarpışma riski doğduğunda sürücü ve aktüatörleri anında durdurulur. 

Güç bütçesi(V-A-W):Bir sistemin ne kadar güç harcadığını hesaplayıp bu uygun güç kaynağı belirlenmesidir.Örnek:yatay-dikey
eksen motorlarının (12V, 2'şer A) ve kontrol kartı ile kameranın (5V, 1A) toplam 53W'lık anlık güç tüketimini hesaplar, 
güvenlik payı da ekleyerek sistemi besleyebilecek en az 65-70W gücünde bir batarya seçilir.

Kablo Kesiti ve Sigorta Seçimi:Kablo kesiti, kablo dikine kesildiğinde içindeki bakır veya alüminyum iletkenin ortaya
çıkan yüzey alanıdır.Örnek: yüksek akım çeken pan-tilt motorlarının güç hattında ısınmayı önlemek için kalın kesitli 
kablo kullanılırken, düşük akımlı sensör ve PWM sinyal hatlarında ince kesitli kablolar tercih edilir.Kısa devre 
ya da aşırı akım durumlarında devreyi güvenli bir şekilde açarak kabloları ve cihazları koruyacak sigortanın seçilmesidir.
Örnek:bir hava savunma taretinde motorların ani hedef takibi sırasındaki kalkış akımlarına dayanıp kısa devre veya aşırı 
yük anında devreyi keserek sürücü ve kontrol elektroniğini koruyacak gecikmeli tip bir sigorta seçilir.

Ağırlık Merkezi ve Atalet Momenti:Ağırlık merkezi bir cismin ağırlığının her yöne eşit dağıldığı noktadır.Örnek:ağırlık 
merkezinin dikey dönme ekseniyle çakışacak şekilde konumlandırılması, motorların yükünü en aza indirerek sistemin dengede 
kalmasını ve hedefleri sarsıntısız takip etmesini sağlar.Atalet momenti,eylemsizlik momenti olarak da bilinir.Cismin 
dönme hareketine karşı gösterdiği dirençtir.Örnek:• Motor, sürücü ve batarya gibi ağır bileşenlerin taretin dönme 
merkezine yakın konumlandırılması atalet momentini düşürerek motorlara binen yükü azaltır, salınımı önler ve sistemin 
hedefe çok daha çevik tepki vermesini sağlar.




