# Combat Mekanikleri

Bir vuruşun neden 12, bir diğerinin neden 26 hasar verdiğini hiç merak ettiniz mi?

Combat sistemi, Nimloth’ta en çok üzerinde durulan ve tüm ayrıntıları hesaplanarak tasarlanmış bir yapıdır. Rastgelelik minimumda tutulmuş, matematiksel doğruluk ve oyuncu becerisi ön plana çıkarılmıştır.

Bu sayfada isabet şansından kritik vuruşlara, armor hesabından zehir kullanımına kadar bir vuruşun nasıl hesaplandığını adım adım bulabilirsiniz.

Hesaplamayı takip edebilmeniz için, sayfa boyunca aynı örneği kullanacağız: <mark style="color:red;">**100 Swordsmanship ve 100 Tactics yeteneğine sahip, +15 Katana kullanan bir oyuncu.**</mark>

## İsabet Şansı <a href="#user-content-isabet-sansi" id="user-content-isabet-sansi"></a>

Bir vuruşun hasar verebilmesi için önce hedefe isabet etmesi gerekir. İsabet şansınızı, kullandığınız silahın yeteneği ve Tactics yeteneğiniz birlikte belirler:

<mark style="color:red;">**İsabet Şansı = %25 + (Silah Yeteneği / 2) + (Tactics / 4)**</mark>

Silah yeteneği, elinizdeki silaha göre değişir. Örneğin Katana için Swordsmanship, yaylar için Archery kullanılır. Elinizde silah yoksa Wrestling yeteneğiniz dikkate alınır.

| Silah Yeteneği | Tactics | İsabet Şansı |
| -------------- | ------- | ------------ |
| 0              | 0       | %25          |
| 0              | 100     | %50          |
| 50             | 100     | %75          |
| 100            | 0       | %75          |
| 100            | 100     | **%100**     |

Tablodan da görebileceğiniz gibi, silah yeteneğini ve Tactics’i 100’e ulaştıran bir oyuncu hiçbir vuruşunu ıskalamaz.

Rakibinizin yetenekleri isabet şansınızı değiştirmez.

## Silah Hasarı Hesaplaması <a href="#user-content-silah-hasari-hesaplamasi" id="user-content-silah-hasari-hesaplamasi"></a>

Vuruş isabet ettiğinde ilk olarak silahın baz hasarı belirlenir. Her silahın kendine ait bir hasar aralığı vardır ve her vuruşta bu aralıktan rastgele bir değer seçilir. Tüm silahların hasar aralıklarını <a href="https://nimloth-uo.gitbook.io/wiki/esyalar/silahlar" target="_blank"><mark style="color:red;">**Silahlar**</mark></a> sayfasında bulabilirsiniz.

Katana için bu aralık <mark style="color:red;">**9 - 13**</mark>’tür. Örneğimizde baz hasarın <mark style="color:red;">**10**</mark> geldiğini varsayalım.

Baz hasar, silah yeteneğinizin ve Tactics yeteneğinizin ortalaması ile çarpılır. Yeteneğiniz 100 ise katsayı 1, 90 ise 0,9 olarak alınır.

<mark style="color:red;">**Temel Hasar = Baz Hasar × (Silah Yeteneği Katsayısı + Tactics Katsayısı) / 2**</mark>

Örneğimizde iki yetenek de 100 olduğu için:

10 × (1 + 1) / 2 = <mark style="color:red;">**10 temel hasar**</mark>

### Critical Vuruş <a href="#user-content-critical-vurus" id="user-content-critical-vurus"></a>

Temel hasar belirlendikten sonra, vuruşun Critical olup olmadığına bakılır. Burada rakibinizin armor değeri büyük önem taşır.

Rakip oyuncunun armor değeri <mark style="color:red;">**25’in altındaysa**</mark>, vuruşlarınızın tamamı Critical olur ve hasarınız doğrudan <mark style="color:red;">**2 katına**</mark> çıkar.

Rakibinizin armor değeri <mark style="color:red;">**25 ve üzerindeyse**</mark>, Critical şansınızı <mark style="color:red;">**Anatomy ve Armslore**</mark> yetenekleriniz belirler. İki yetenek de 100 olduğunda, ortalama <mark style="color:red;">**6 ile 10 vuruşta bir**</mark> Critical vurursunuz. Bu yetenekleriniz hiç yoksa bu oran 16 ile 20 vuruşta bire kadar düşer.

#### Critical Hasarı <a href="#user-content-critical-hasari" id="user-content-critical-hasari"></a>

Critical vuruşun hasarını <mark style="color:red;">**Tactics ve Lumberjacking**</mark> yetenekleriniz artırır:

| Yetenekler                       | Hasar Katsayısı |
| -------------------------------- | --------------- |
| 100 Tactics                      | 1,2 – 1,3       |
| 100 Tactics ve 100 Lumberjacking | 1,4 – 1,6       |

Örneğimizdeki oyuncunun Lumberjacking yeteneği olmadığını varsayarsak, 10 olan temel hasar Critical vuruşta <mark style="color:red;">**12 - 13**</mark> olur.

### Magical Silah Katsayısı <a href="#user-content-magical-silah-katsayisi" id="user-content-magical-silah-katsayisi"></a>

Bir sonraki aşamada, silahınızın magical seviyesi hasara eklenir:

| Silah Seviyesi | Hasar Katsayısı |
| -------------- | --------------- |
| +3             | 1,2             |
| +6             | 1,4             |
| +9             | 1,6             |
| +12            | 1,8             |
| +15            | 2,0             |

Örneğimizdeki Katana +15 olduğu için:

• Normal vuruş: 10 × 2,0 = <mark style="color:red;">**20 hasar**</mark>

• Critical vuruş: 12 – 13 × 2,0 = <mark style="color:red;">**24 - 26 hasar**</mark>

### Armor’a Göre Hasar Azaltımı <a href="#user-content-armora-gore-hasar-azaltimi" id="user-content-armora-gore-hasar-azaltimi"></a>

Son aşamada, rakibinizin armor değeri bu hasarın bir kısmını engeller. Armor değeri ne kadar yüksekse alınan hasar o kadar azalır.

Engellenen hasar, armor değerinin <mark style="color:red;">**onda biri**</mark> kadardır. Armor değeri 24 veya altındaysa hiçbir hasar engellenmez.

Örneğin 85 armor değerine sahip bir oyuncu, her vuruşta 8 hasar engeller:

• Normal vuruş: 20 - 8 = <mark style="color:red;">**12 hasar**</mark>

• Critical vuruş: 24 - 26 yerine <mark style="color:red;">**16 – 18 hasar**</mark>

Armor değeri gelen hasarın tamamını engelleyecek kadar yüksek olsa bile, vuruş en az <mark style="color:red;">**1 - 2 hasar**</mark> verir.

### Savaşçıların Armor Avantajı <a href="#user-content-savascilarin-armor-avantaji" id="user-content-savascilarin-armor-avantaji"></a>

Magery yeteneği <mark style="color:red;">**30.0’ın altında**</mark> olan ve en az <mark style="color:red;">**70 armor**</mark> değerine ulaşan oyuncularda, engellenen hasar <mark style="color:red;">**1,8 katına**</mark> çıkar.

Yani 85 armor değerine sahip bir savaşçı, 8 yerine <mark style="color:red;">**14 hasar**</mark> engeller.

### Parrying ve Kalkan Kullanımı <a href="#user-content-parrying-ve-kalkan-kullanimi" id="user-content-parrying-ve-kalkan-kullanimi"></a>

Kalkan kullanıyorsanız ve Parrying yeteneğiniz <mark style="color:red;">**90.0’ın üzerindeyse**</mark>, armor’unuz çok daha etkili çalışır.

Her vuruşta yaklaşık <mark style="color:red;">**%30 – 35 ihtimalle**</mark> Parry gerçekleşir ve engellediğiniz hasar <mark style="color:red;">**2 katına**</mark> çıkar. Parry gerçekleşmeyen vuruşlarda da kalkanınız sizi korumaya devam eder, engellenen hasar <mark style="color:red;">**1,6 katı**</mark> olarak hesaplanır.

85 armor değerine sahip bir oyuncunun engellediği hasarı aşağıdaki tabloda karşılaştırabilirsiniz:

| Durum                                      | Engellenen Hasar | +15 Katana’dan Alınan Hasar |
| ------------------------------------------ | ---------------- | --------------------------- |
| Kalkansız                                  | 8                | 12                          |
| Kalkanlı, Parry gerçekleşmedi              | 13               | 7                           |
| Kalkansız savaşçı (Magery 30.0’ın altında) | 14               | 6                           |
| Kalkanlı, Parry gerçekleşti                | 16               | 4                           |

<mark style="color:red;">**Not: Bu bölümdeki değerler oyuncular arasındaki savaşlar için geçerlidir.**</mark>

### Reactive Armor Etkisi <a href="#user-content-reactive-armor-etkisi" id="user-content-reactive-armor-etkisi"></a>

Reactive Armor büyüsü aktifken sizi iki farklı şekilde korur.

#### Hasarı Yansıtma <a href="#user-content-hasari-yansitma" id="user-content-hasari-yansitma"></a>

Size saldıran oyuncu, her vuruşunda kendisi de <mark style="color:red;">**1 - 2 hasar**</mark> alır. Saldıran oyuncunun elinde silah yoksa bu hasar <mark style="color:red;">**0 - 1**</mark> olur.

Yansıtılan hasar, saldıranın armor değerinden etkilenmez.

#### Alınan Hasarı Azaltma <a href="#user-content-alinan-hasari-azaltma" id="user-content-alinan-hasari-azaltma"></a>

Reactive Armor’un ikinci ve daha güçlü etkisi, gelen hasarı armor hesabından önce <mark style="color:red;">**%30 oranında**</mark> azaltmasıdır.

Örneğin +15 Katana ile gelen 20 hasarı, Reactive Armor aktif ve armor değeri 53 olan bir oyuncu üzerinde hesaplayalım:

• Reactive Armor hasarı %30 azaltır: 20 → <mark style="color:red;">**14**</mark>

• Armor 5 hasar engeller: 14 – 5 = <mark style="color:red;">**9 hasar**</mark>

Büyünün temel süresi <mark style="color:red;">**3 dakikadır**</mark>. Büyüyü yapan oyuncunun Inscription ve Evaluating Intelligence yetenekleri bu süreyi uzatır, iki yetenek de 100 olduğunda süre yaklaşık <mark style="color:red;">**4 dakikaya**</mark> çıkar.

## Silahsız Dövüş <a href="#user-content-silahsiz-dovus" id="user-content-silahsiz-dovus"></a>

Silah kullanmadığınızda hasarınızı Wrestling ve Tactics yetenekleriniz belirler. İki yetenek de 100 olduğunda her vuruşunuz armor hesabından önce <mark style="color:red;">**4 - 5 hasar**</mark> verir.

Hasar düşük olsa da, bu dövüş tarzının asıl gücü Stun ve Disarm bonuslarından gelir. Silahlara ve silahsız dövüşe ait tüm özel etkileri <a href="https://nimloth-uo.gitbook.io/wiki/sistemler/bonuslar" target="_blank"><mark style="color:red;">**Bonuslar**</mark></a> sayfasında inceleyebilirsiniz.

## Silaha Zehir Sürme <a href="#user-content-silaha-zehir-surme" id="user-content-silaha-zehir-surme"></a>

Silahınıza zehir sürerek hem PvP’de hem de PvM’de önemli bir avantaj elde edebilirsiniz. Ancak bu sistemin bazı kuralları ve gereksinimleri vardır.

### Gereken Poisoning Yeteneği <a href="#user-content-gereken-poisoning-yetenegi" id="user-content-gereken-poisoning-yetenegi"></a>

Sürebileceğiniz zehrin seviyesi, Poisoning yeteneğinize bağlıdır:

| Zehir Tipi     | Gerekli Poisoning |
| -------------- | ----------------- |
| Lesser Poison  | 30.0              |
| Poison Potion  | 50.0              |
| Greater Poison | 70.0              |
| Deadly Poison  | 80.0              |

### Magical Silahlar <a href="#user-content-magical-silahlar" id="user-content-magical-silahlar"></a>

Magical silahlara zehir sürebilmek için ek olarak Armslore yeteneğine ihtiyacınız vardır:

| Silah Seviyesi | Gerekli Armslore |
| -------------- | ---------------- |
| +6             | 20.0             |
| +9             | 40.0             |
| +12            | 50.0             |
| +15            | 60.0             |

+3 ve magical olmayan silahlar için Armslore gerekmez. Magical olmayan silahlara ise yalnızca <mark style="color:red;">**Lesser Poison**</mark> sürülebilir.

### Çift El Silahlar <a href="#user-content-cift-el-silahlar" id="user-content-cift-el-silahlar"></a>

Çift el bir silaha zehir sürebilmek için Magery yeteneğiniz <mark style="color:red;">**en fazla 25.0**</mark>, Evaluating Intelligence yeteneğiniz ise <mark style="color:red;">**0**</mark> olmalıdır.

Bu şartları sağlamayan bir karakter zehirli bir çift el silah kuşandığında, silahın üzerindeki zehir silinir. Tek el silahlarda böyle bir kısıtlama yoktur.

<mark style="color:red;">**Not: Yaylara, Axe türü silahlara ve Mace Fighting silahlarına (War Axe hariç) zehir sürülemez.**</mark>

## Oil Cloth Kullanımı <a href="#user-content-oil-cloth-kullanimi" id="user-content-oil-cloth-kullanimi"></a>

<a href="https://nimloth-uo.gitbook.io/wiki/esyalar/uretimtoplayici/oil-cloth" target="_blank"><mark style="color:red;">**Oil Cloth**</mark></a>, silahların üzerindeki zehri temizlemek için kullanılan özel bir eşyadır. Kendi silahınızdaki zehri silebileceğiniz gibi, bir başka oyuncunun elindeki silahı da temizleyebilirsiniz.

Çantanızdaki Oil Cloth’a çift tıklayıp zehirli silahı seçtiğinizde, <mark style="color:red;">**2 saniyelik**</mark> bir işlem süresi başlar. Bu sürenin sonunda silahın üzerindeki zehir tamamen temizlenir ve 1 adet Oil Cloth harcanır.

İşlem sırasında hasar alırsanız temizleme iptal olur. Yeni bir temizleme başlatmak için **5 saniye** beklemeniz gerekir.

### Başka Bir Oyuncunun Silahını Temizleme <a href="#user-content-baska-bir-oyuncunun-silahini-temizleme" id="user-content-baska-bir-oyuncunun-silahini-temizleme"></a>

Rakibinizin silahındaki zehri silmek, savaşın gidişatını değiştirebilir. Bunun için:

• Silah, oyuncunun elinde olmalıdır.

• Hem işlemi başlattığınızda hem de 2 saniyenin sonunda oyuncuya en fazla <mark style="color:red;">**2 kare**</mark> uzakta olmalı ve onu görebiliyor olmalısınız.

Temizleme başarılı olduğunda, o oyuncuya silahındaki zehrin silindiğini bildiren bir mesaj gönderilir.
