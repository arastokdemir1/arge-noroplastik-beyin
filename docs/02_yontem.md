# Yöntem: nasıl "kanıt" üretiyoruz

Amaç, "çalıştı gibi görünüyor" ile "kanıtlandı" arasındaki farkı korumaktır. Aşağıdaki kurallar deneyler ilerledikçe, çoğu bir hatadan ders çıkarılarak eklendi.

## 1. Ön kayıt ve hash
- Her deney (ya da pilot) için koşudan **önce** bir ön kayıt yazılır: soru, kollar, birincil ölçü, karar kuralı, ağ ve tohum listesi, ne olursa ne yapılacağı.
- Ön kayıt dondurulurken metnin **sha256 özeti** alınır; kodun özeti de koşu sonunda yeniden doğrulanır.
- Sonradan düzeltme gerekirse düzeltme tek dosyada **fark (diff) + yeni hash** ile yazılır; ilk metin silinmez.
- Değerlendirme havuzu ve tohumları ön kayıttan önce hiç kullanılmaz.
- Yedek (ikinci) kollar için de yorum satırı önceden yazılır; sonuç geldikten sonra "bu aslında şunu gösteriyor" diye yeniden yorumlamak yasaktır.

## 2. Karşılaştırma tabanları
- **Rastgele politika / rastgele atımlı ağ.**
- **Karıştırılmış kontrol:** aynı nöron kümesi, aynı derece dağılımı, aynı ağırlıklar ve işaretler; yalnız "kim kime bağlı" rastgele. Bu, "sayılar yetmiyor, bağlantı yapısı önemli" iddiasının sınanmasıdır.
- **Rastgele (ER) ağ:** aynı kenar sayısı, düzgün rastgele bağlantı.
- **Öğrenmesiz ve eşleşmemiş kontrol:** aynı okuma, aynı uyaran, ama ceza ile koku birlikte sunulmaz.
- **El yazımı kural:** yalnız üst referans olarak; "kural yazmadan" sonucu bununla karıştırılmaz.
- Bir ağın tek serbest ayarı (ör. kazanç) ayrı ayar tohumlarında seçilir; raporlanan sayılar hiç görülmemiş değerlendirme bölümlerinde ölçülür. Ayrıca ayar yapılmamış ("ayarsız") sonuç da yazılır.

## 3. İstatistik
- **Birim = ağ** (tek bölüm değil). Ağ düzeyinde kesin permütasyon / işaret çevirme testi kullanılır.
- Ağ sayısı küçük olduğunda en küçük ulaşılabilir p değeri bellidir (örn. 10 ağda tek yönlü 1/1024). Bu "büyük etki" değil, "yeterince ağ yok" demektir ve öyle yazılır.
- Çok testli ailelerde Holm düzeltmesi.
- **Önemli sınır:** "ağ" çoğu deneyde bağımsız bir hayvan değil, aynı devrenin farklı rastgele gerçekleşmesidir (farklı koku çifti, farklı tohum, ya da aynı bağlantı haritasının farklı retinotopi atamaları). P değerleri bu anlamda okunmalıdır. Bağımsız ikinci hayvan tekrarı yalnız belirli deneylerde yapıldı (refleks deneyinde ikinci bir bağlantı haritasıyla).

## 4. Önceden sınama
- **Sentetik ajan denetimi:** bir ölçü ya da mekanizma iddiası, simüle edilmiş kusursuz ve rastgele ajanlarla **önceden** sınanır. Eşik, bu ajanların yapısal değerlerinden uzak seçilir; böylece ölçünün kendisi bozuksa bu koşudan önce anlaşılır.
- **Kuru deneme:** uzun koşudan önce aynı sürücüyle gerçek ağırlıklı, tek birimlik uçtan uca deneme. Bu denemeler birkaç kez kayıtlı bir hatayı yakaladı (ör. kontrol kolunda farklı havuz tohumu).
- **Gerileme testleri:** önceki basamakların sonuçları değişmedi mi? Çekirdek değişikliğinde eski sonuçlar bayt düzeyinde yeniden üretilir.
- **Dondurulmuş çekirdek:** deneyler, belirli bir sürümün donmuş kopyasıyla koşar.

## 5. Durma kapısı
Önceden yazılmış kapı: kalibrasyonda bir mekanizma "ölü" çıkarsa (ör. değişim yeterince yayılmıyor, sinyal gürültüye karşı yetersiz), asıl değerlendirme **koşulmaz** ve bu bir sonuç olarak yazılır. Bu kural birkaç pilotun durmasına yol açtı (`04_acik_sorunlar.md`); bunlar başarısızlık değil, kapının çalıştığının kanıtıdır.

## 6. Güvenlik sınırları (öğrenmeye karşı)
- Bölüm başına sinaps ağırlık değişimi için sınır (ör. başlangıç ağırlığının belli bir kesri) ve toplam ağırlık tavanı.
- **Sınırlayıcı olay sayacı:** bir sınır tetiklenirse kayıt altına alınır; tetiklenme "güvenlik ihlali" sayılır ve ayar o ölçüde küçültülür. Sınırı gevşetmek ayrı ve açık bir karar gerektirir.
- Kontrollerde ağırlık değişimi tam sıfır olmalıdır; graf (bağlantı) testi ve nörotransmiter kaydı her koşuda doğrulanır.

## 7. Hata ve geri çekme kültürü
- Bulunan hatalar sonuç belgesinde yazılır (ör. refleks deneyinde okuyucunun atım sayacını okumadan önce sıfırlaması; düzeltildi ve sonuçlar baştan alındı).
- Bir deneyin iki ortam kurulumunda (farklı yazılım sürümü) çalıştığı fark edildi: fark yalnız son bit düzeyinde çıktı ve davranış sonuçları aynıydı; yine de bağlayıcı ortam belirlendi ve sürücüler yalnız o ortamla koşar hale getirildi.
- Daha önce yazılmış bir iddia sonraki veriyle çürürse **geri çekilir** ve çekildiği belgede yazılır (örn. bir "çare" ilk ağda işe yaradı, yeni ağlarda yaramadı; ilk iddia geri çekildi).

## 8. Dil kuralı
"Öğrendi", "kanıtladı", "çözdü" sözcükleri yalnız şu üç koşulda kullanılır: (1) ön kayıtlı birincil ölçüt geçti, (2) rastgele ya da öğrenmesiz tabana karşı anlamlı fark var, (3) yeni ağlarda tekrarlandı. Aksi hâlde "betimsel", "sınırda", "ödünleşim", "gösterilemedi" denir.
