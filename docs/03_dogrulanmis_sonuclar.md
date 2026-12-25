# Doğrulanmış sonuçlar

Bu belge yalnız **kapanmış** ve sonuç raporu yazılmış çalışmaları içerir. Her bölümde önce ne iddia **edilebildiği**, sonra ne **edilemediği** yazılır. Sayılar ağ düzeyinde ortalamadır; ağlar bağımsız hayvan değil, aynı devrenin farklı rastgele gerçekleşmeleridir (bkz. `02_yontem.md` §3).

---

## 1. A1: yaklaşan cisimden kaçış refleksi, kural yazmadan

**Soru.** Bağlantı haritasından çıkarılan kaçış devresi (görsel nöronlar → dev lif ve inen nöronlar), aralarındaki bağlantılar karıştırılmış kontrol devrelerinden daha iyi kaçıyor mu? Kaçış zamanlamasına ve yönüne devre karar veriyor, eşik ya da yön kuralı yazılmıyor.

**Kurulum.** 2B bir arenada yaklaşan cisim; bölümlerin %25'i sahte deneme (yanından geçen ya da uzaklaşan cisim). Devre iki ayrı bağlantı haritasından (FlyWire, Male CNS) çıkarıldı; atımlı nöron modeli (LIF). Kontroller: bağlantısı karıştırılmış 10 ağ (derece dağılımı, ağırlık ve işaretler aynı) ve rastgele (ER) 5 ağ. Her ağın tek serbest ayarı (kazanç × eşik) ayrı tohumlarda seçildi; sayılar görülmemiş 1000 değerlendirme bölümünde ölçüldü.

**Sonuç.**

| Devre (ayarlı) | Kaçış | Yanlış alarm | Yön uygun | Algılama d′ |
|---|---|---|---|---|
| Male CNS devresi | **0.709** | 0.457 | 0.97 | **3.32** |
| Karıştırılmış kontrol | 0.507 | 0.391 | 0.72 | 2.32 |
| Rastgele (ER) | 0.171 | 0.214 | 0.69 | 1.01 |
| FlyWire devresi | **0.452** | 0.224 | 1.00 | 1.63 |
| Karıştırılmış kontrol (FlyWire) | 0.364 | 0.376 | 0.58 | 1.62 |
| *El yazımı eşik kuralı (yalnız referans)* | *0.912* | *0.122* | | |

- İki bağımsız bağlantı haritasında aynı yön: **gerçek devre, karıştırılmış kontrolden anlamlı iyi** (Male CNS kaçış +0.20, p < 0.001; FlyWire +0.09, p = 0.004).
- FlyWire'da üstünlük yalnız **yön** (1.00'e karşı 0.58); algılama d′ farkı yok. Male CNS'te yön, zamanlama ve algılama birlikte iyi.
- Atım sayısı gerçek ve karıştırılmış devrede benzer; rastgele ağlar yaklaşık 25 kat fazla atıyor (patlayan etkinlik).

**Ne iddia edilemez.**
- **Mutlak başarı düşük.** El yazımı eşik kuralı %91 kaçış veriyor; devreler %45–71. "Devre kaçmayı biliyor" denmez; "kural yazılmadan, karıştırılmış kontrolden iyi ve yönü doğru seçiyor" denir.
- **"Ayarsız" iddia Male CNS için geçerli değil.** Önceden konan ölçekte gerçek devre aşırı uyarılıyor ve kontrolden **kötü** (kaçış 0.24'e karşı 0.52, yanlış alarm 0.88). Sinaps sayısını ağırlığa çeviren ölçek veri setine özgü; sonuç, ayarlanmış kazanç altında geçerli.
- **Zamanlama.** Ne zaman kaçılacağını büyük ölçüde görsel nöronlardan dev life giden doğrudan bağlantı belirliyor; çok basamaklı ara nöron yolu karara yetişmiyor. Yani üstünlüğün önemli bir kısmı tek sinapslı katmanda.
- **Yön sonucu bir varsayıma bağlı:** "daha etkin tarafın karşısına sıçra". Varsayım sonuçtan önce konuldu ve bütün ağlara aynen uygulandı; başka eşlemeler denenmedi.
- **İstatistik birimi.** FlyWire'ın beş "ağı" aynı haritanın farklı retinotopi atamaları; bağımsız biyolojik tekrar değil.
- Elektriksel sinapslar (dev lif yolunun önemli kısmı) elektron mikroskobu verisinde görünmez; modelde yok.
- FlyWire verisi FlyWire kullanım koşulları ve atıf kurallarına uygun, ticari olmayan araştırma amacıyla kullanıldı.

![A1](../gorseller/a1_kacis_malecns.png)

---

## 2. MB-H: mantar cisimciğinde hızlı (iki denemelik) öğrenme

**Soru.** Mantar cisimciği devresi (koku kodlayan Kenyon hücreleri → çıkış nöronları, dopamin ile değişen sinapslar) iki ceza denemesinden sonra cezalı kokuyu güvenli kokudan ayırt edebiliyor mu?

**Kurulum.** Devre Male CNS'ten çıkarıldı. İki koku (biri iki kez cezayla eşleşir), okuma yalnız hızlı bölmelerin 10 çıkış nöronundan. Üç kol: öğrenen, eşleşmemiş (aynı koku ve ceza, farklı zamanlarda), eğitimsiz. 10 koku grubu × 4 koku çifti, tek devre. Ön kayıt koşudan önce hash'lendi; değerlendirme havuzu daha önce hiç kullanılmadı.

**Sonuç (ön kayıtlı birincil ölçüt GEÇTİ).**

| | Eğitimden önce | 1. denemeden sonra | 2. denemeden sonra |
|---|---|---|---|
| Öğrenen, tercih puanı (PI) | −0.03 | 0.56 | **0.84** |
| Eşleşmemiş | −0.03 | −0.03 | −0.03 |
| Eğitimsiz | −0.03 | −0.03 | −0.03 |

- Öğrenen kol 10/10 koku grubunda önde (en küçük ulaşılabilir p = 1/1024, iki karşılaştırmada). *Düzeltme (22 Aralık 2026):* önce "10 ağ" yazmıştık. Devre hepsinde aynıdır; değişen dörtlü koku çifti grubu ve tohumlardır. Sonuç yeni kokulara genellemeyi gösterir, yeni beyinlere değil.
- İkincil üç ölçüt de geçti: cezalı kokuya yanıt düşüşü ortalama %26 (eşik ≥ %20), 1. denemeden sonra PI 0.56, bütün çıkış nöronları okununca PI 0.93.
- Güvenlik: sınırlayıcı olay yok; kontrollerde ağırlık değişimi tam sıfır.

**Ne iddia edilemez.**
- **Tek denemede öğrenme gösterilemedi.** Tasarımın asıl sorusu "tek denemede" idi. Dört pilotta (doyma, çıkış nöronu başına normalizasyon, çıkış nöronu × bölme normalizasyonu, gevşetilmiş sınır) tek denemelik düşüş %5–13'te kaldı, hedef %20'ydi; kapıda durdu. Tam deney, iki deneme ve hızlı bölge okumasıyla **yeniden tanımlanarak** yapıldı (ön kayıtlı, ama farklı bir soru).
- **Genelleme var:** güvenli kokuya yanıt da ikinci denemeden sonra %7 düşüyor (ortak Kenyon hücreleri üzerinden). Ayırt etmeyi bozmuyor ama sıfır değil.
- **Kontroller zayıf bir anlamda kontrol:** ağırlık değişimi tasarım gereği sıfır olduğundan iki kontrolün sonucu aynıdır (okumanın kendisi yanlılık üretmiyor ve öğrenme eşleşmeden geliyor; ama öteki olası kontrol türleri sınanmadı).
- Bazı ağlar (ör. belirli koku çiftleri) tutarlı biçimde zayıf; sonuç tüm koku çiftlerine genellenmedi.

![MB-H örnek kare](../gorseller/mbh_iki_ceza_kare.png)

---

## 3. MBH-A3: mantar cisimciği + modül seçimi (arena v3b)

**Soru.** Önceden öğrenilmiş "tehlike kokusu → tuzak" bilgisi, hedefe giden bir modül ile tuzaktan uzaklaşan başka bir modül arasındaki seçimi, yeni ağlarda doğru yönde değiştirebiliyor mu?

**Süreç (dürüst özet).** Arena v1 ve v2 pilotları, yavaş eşlemenin öğrenilemediğini göstererek durma kapısında durdu. v3'te çare yeni ağlarda **genellenmedi** (ortalama fark −0.13) ve ilk ağdaki geçiş "geçici etki" diye geri çekildi. Kök neden: öğrenen ajan tehlikede donuyordu. v3b'de iki değişiklik önceden yazıldı: donma modülünün kaldırılması ve koşullu ödül tabanı (C3).

**Sonuç (v3b tam deney, satır 1 KABUL).** Ölçü: Z = tuzak bölgesinde tuzaktan-kaçış modülünün kapı payı − güvenli bölgedeki payı. Tam deneyde 6 yeni ağ.

- Koşullu tabanlı ajan ile tabansız ajanın farkı **6/6 ağda pozitif** (ortalama +0.398; tam işaret testi p = 0.016, 6 ağda ulaşılabilecek en küçük değer).
- Karar ölçütü (Z ≥ 0.3 ve güvenlide kapı payı < 0.15): koşullu tabanlı ajan **5/6**, tabansız **1/6**, kontrol kolu **0/6** ağda geçti.
- Sınırlayıcı olay yok.

**Ne iddia edilemez.**
- **Görev çözülmedi.** Karar ölçüsünü geçmek, tuzaktan çıkışın başarılı olduğu anlamına gelmiyor: 5 ağda 10 tuzak bölümünün 5–8'i çıkışla bitiyor, bir ağda yalnız 1'i; çarpışmalar çok. Görev başarısı ayrı deneylerin konusudur ve bu belgenin kapsamı dışındadır.
- **Tek çifte duyarlı:** bir koku çifti çıkarılınca ağ sayısı 4'e düşüyor ve "yetersiz" oluyor; öteki dört çift çıkarılınca sonuç korunuyor. Birincil 6 ağın 5'inde aynı koku var.
- Tabansız (çaresiz) ajan bir ağda da geçti ("tavan" riski); etki tutarlı pozitif ama büyüklüğü ağa göre çok değişiyor (+0.08…+0.70).
- Ağ sayısı 6; sonuç "yeni ağlarda yöne dair kanıt" düzeyindedir, genel kanıt değil.

---

## 4. B2c: pusula doğruluğu (ışıkta öğrenilen düzeltme haritası, E4×3)

**Soru.** Bir halka çekicisi (yön hafızası) tabanlı sentetik pusula, ışıkta öğrenilen bir düzeltme haritasıyla ve artırılmış görsel kazançla, yol entegrasyonuyla eve dönüş hatasını (cm) ölçütün altına indirebiliyor mu?

**Sonuç (12 yeni ağ, ön kayıtlı; ölçüt: ağ ortalaması ≤ 2.74 cm ve ≥ 10/12 ağ).**

| Kol | Ev dönüş hatası (cm) | Geçen ağ | Karar |
|---|---|---|---|
| Kusursuz pusula (referans) | 2.26 | 12/12 | geçer |
| E3 (öğrenilen düzeltme haritası) | 3.62 | 6/12 | geçmez |
| **E4×3 (harita + üç kat görsel kazanç)** | **3.12** | 8/12 | **sınırda** |

- E4×3, E3'ten **11/12 ağda** daha iyi (ortalama fark 1.23 cm, p ≈ 0.0015).
- Işık yön hatası 15.1° → 6.6° (−%56); yan etki yok (güvenlik olayı sıfır, öteki bileşen ölçütleri düşmedi).
- Geliştirme kümesinde bulunan iyileşme **yeni ağlarda tekrarlandı.**
- Daha büyük doz (×4, ×6) betimsel olarak küçük ek kazanç verdi ve doyuyor; daha fazlası denenmedi, pusula işi bu noktada durduruldu.

**Ne iddia edilemez.**
- **Ölçüt geçilmedi.** E4×3 "sınırda" (3.12 cm, hedef ≤ 2.74 cm). Kusursuz pusula bile 2.26 cm veriyor: hatanın önemli kısmı pusuladan değil, yol tümlecinden ve gidiş yolundan geliyor.
- Pusula bileşeninde hâlâ kalan pay yaklaşık 0.85 cm.
- 12 ağ; ağlar arası değişim yaklaşık 0.3 cm, yani bazı ağlarda E3 de geçebiliyor.
- Bazı bileşenler (ör. yol tümleci) bu aşamada gerçek devre değil, sentetik ya da referanstır; bu sonuç B2 sınavının tamamının geçildiği anlamına gelmez.

![Pusula örnek kare](../gorseller/pusula_e3_kare.png)

---

## 5. Ç5: kapılı koku-çiftine özgü kazanç, bir ödünleşim

**Soru.** Kenyon hücre kodlamasında zayıf kalan ağlarda (koku çiftini kötü ayıran), o koku çiftine özgü bir kazanç, görev başarısını (tuzaktan kaçış ve güvenli hedefe varışın ortalaması) güvenli hedefi bozmadan artırıyor mu? Bir "kapı" yalnız zayıf kodlayan ağlara uygular.

**Sonuç (ön kayıtlı; 23 yeni ağ kapıdan geçti).**

| Ölçü | Değişim | Not |
|---|---|---|
| Görev başarısı (G) | **+0.192** | tek yönlü işaret testi p = 1.9 × 10⁻⁶; 21 ağın 19'unda pozitif |
| Güvenli hedef payı (H) | **−0.056** | izin verilen düşüş payı −0.03 |
| Tuzaktan kaçış payı (K) | +0.440 | |

- **Karar satırı: ÖDÜNLEŞİM.** Kazanç gerçek ve tutarlı (9 koku çiftinin dokuzunda pozitif), ama güvenli hedef payı önceden izin verilen düşüşün altında kaldı. Bu, "işe yarıyor" demek **değildir.**
- Kapı seyrelmeyi azalttı (bağımsız ölçümde zayıf kodlayan oranı yaklaşık %50 → %76), ama ödünleşimi gidermedi.

**Ne iddia edilemez.**
- Güvenli hedef kaybı, medyanda 0 olmak üzere 13 ağda sıfır, **iki ağda büyük** (−0.71 ve −0.31); ortalamayı iki ağ taşıyor (keşifsel, karar değil).
- **Yeni koku türlerine genelleme sınanamadı;** sonuç sınıf düzeyinde. Kapının dışındaki ağlarda kazancın ne yaptığı ölçülmedi.
- Ağ sayısı 21–23; aynı koku çiftinden en çok 4 ağ.
- Tek doz, tek ajan kolu, tek görev.
- Bundan önceki çalışmada (Ç4) aynı yönde bir ödünleşim görüldü; Ç5 bunu daha büyük etki ve daha iyi kapıyla yineledi, giderilmedi.

## 6. Ç6: Ç5'in yeni ağlarda tekrarı (sınırda, kanıt zayıf)

**Soru.** Ç5'teki kapılı kazanç ve onun ödünleşimi, hiç kullanılmamış yeni ağlarda yeniden görülüyor mu? Bu çalışmaya ikinci bir güvenlik kapısı da eklendi.

**Sonuç (ön kayıtlı; 35 yeni ağ kapıdan geçti).**

| Ölçü | Değişim | Not |
|---|---|---|
| Görev başarısı (G) | **+0.193** | Ç5 ile aynı büyüklükte; 32 ağın 30'unda pozitif; tek yönlü işaret testi p < 10⁻⁷ |
| Güvenli hedef payı (H) | **−0.029** | izin verilen düşüş payı −0.03; payın yalnız 0.0007 içinde |
| Rastgele ajan kontrolü (G) | +0.018 | kazanç, ajanın gerçekten öğrenmesine bağlı |

- **Karar satırı: KÜMELENMEYE DUYARLI, KANIT ZAYIF.** Ağ düzeyinde koşullar sağlandı. Ama 12 koku çiftinden herhangi biri (7 ayrı durumda) çıkarılınca güvenli hedef payı izin verilen düşüşün altına iniyor. Sonuç bu yüzden "işe yarıyor" sayılmaz.
- Kazanç sağlam ve tekrarlandı. Güvenli hedef bedeli Ç5'tekinin yaklaşık yarısı, ama ölçüm gürültüsü bu farkı ayırt etmeye yetmiyor.

**Ne iddia edilemez.**
- İkinci güvenlik kapısı hiç ağ elemedi. Bu yüzden onun işe yarayıp yaramadığı hakkında hiçbir şey söylenemez.
- Ç5 ve Ç6 birleştirilerek tek bir anlamlılık değeri hesaplanmadı.
- Bedelin Ç5'e göre küçülmesinin nedeni (yeni ağlar, yeni koku çiftleri) ayırt edilemez.
- Tek doz, tek ajan kolu, tek görev.
- Sıradaki adım: kazancı koruyup bu küçük bedeli sıfırlamayı hedefleyen ayrı bir deney (Ç7) hazırlanıyor.


## 7. Ç8: ceza öğrenmesini güvenli kokunun hücrelerine yazmamak (başarılı)

**Soru.** Ç5 ve Ç6'daki bedel (güvenli hedefe varışta küçük düşüş), cezanın güvenli kokuyla ortak kullanılan Kenyon hücrelerine de yazılmasından mı geliyor? Ç8'de ceza sırasında bu ortak hücrelerdeki sinaps zayıflaması (KC→MBON uzun süreli baskılanması) engellendi.

**Sonuç (ön kayıtlı; 200 yeni koşu birimi listelendi, 97'si önceden yazılı kapıdan geçti).**

> **Düzeltme (22 Aralık 2026).** Bu 97 birim, 97 bağımsız beyin değildir. Koku öğrenen devre hepsinde aynıdır; değişen koku çifti ve rastgele tohumlardır. Bağımsız birim olarak **15 koku çifti** alınınca kazanç +0.155'tir, 13 çiftte pozitiftir (tek yönlü p ≈ 1.2 × 10⁻⁴). Etki sürüyor, ama kanıt ilk yazdığımızdan küçük.

| Ölçü | Değişim | Not |
|---|---|---|
| Görev başarısı (G) | **+0.193** | 80 birimde pozitif, 8 birimde negatif; birim düzeyinde p ≈ 5 × 10⁻¹⁵, ama birimler bağımsız değil (yukarıdaki düzeltme) |
| Güvenli hedef payı (H) | **+0.005** | Ç5'te −0.056, Ç6'da −0.029 idi; bedel kayboldu |
| Zararlı yön ölçüsü θ | −0.07 | önceden yazılı zarar sınırı 0.20'nin altında olduğu kanıtlandı (p ≈ 3 × 10⁻⁵) |
| Rastgele ajan kontrolü (G) | +0.005 | kazanç ajanın gerçekten öğrenmesine bağlı |

- **Karar satırı 1 (önceden yazılı birincil satır) karşılandı.** Herhangi bir koku çifti çıkarıldığında da sonuç değişmiyor (15 çiftin 13'ünde kazanç pozitif).
- Güç notu: önceden hesaplanan yakalama gücü 0.75–0.90 idi, hedeflenen 0.80'in altında kalabiliyordu; sonuç olumlu çıktığı için bu yalnız kapsam bilgisidir.
- Bir sahte-iyileşme denetim eşiği, gerçek veri görülmeden önce ve açıkça kayıt altına alınarak gevşetildi.

**Ne iddia edilemez.**
- Kapıdan geçmeyen 103 birimde ne olduğu ölçülmedi.
- Kural, hangi kokunun güvenli olduğunu cezadan önce biliyordu. Gerçek bir hayvan bunu bilemez; bu yüzden sonuç bir **üst sınır** olarak okunmalıdır.
- Hafıza görev sırasında öğrenmiyordu: ceza önceden verildi, görevde kayıtlı yanıtlar kullanıldı.
- Tek doz, tek ajan kolu, tek görev; yeni koku türlerine genelleme yok.
- Bedelin kaybolmasını tam olarak bu kurala bağlamak için ayrı bir kol (aynı ağlarda eski kural) yoktu; Ç5/Ç6 ile fark ağ örneği farkından da gelebilir.

## 8. B4: plan yapma, en küçük sınav (geçti, dar kapsamla)

**Soru.** Ajan küçük bir labirentte (1) bilinen yol kapanınca dolambaçlı yolu bulabiliyor mu (Tolman sapma testi) ve (2) bir hedefin değeri düşünce o hedefe gitmeyi bırakıyor mu (değer düşürme testi)?

**Mekanizma.** Hedeften geriye doğru yayılan bir atım dalgası en kısa yolu çiziyor (Ponulak ve Hopfield 2013'ün önerdiği memeli hipokampus modeli). Ajan labirentin haritasını keşifle öğreniyor; hedefin değeri ödülle güncelleniyor.

**Sonuç (ön kayıtlı; daha önce hiç kullanılmamış 16 ağ).**

| Kol | Sapma başarısı | Değer düşürmeye uyum |
|---|---|---|
| **Tam ajan** | **1.00** | **1.00** |
| Haritası karıştırılmış | 0.47 | 1.00 |
| Değeri dondurulmuş | 1.00 | 0.00 |
| Plan dalgası kapalı | 0.37 | 0.09 |
| Rastgele | 0.34 | 0.06 |

- Tam ajan, önceden yazılı 9 karşılaştırmanın hepsinde ayrıldı (Holm düzeltmesiyle). Her kol her ölçüde ayrılmadı: haritası karıştırılmış kol değer düşürmede, değeri dondurulmuş kol sapmada tam ajanla eşitti.
- Harita bozulunca sapma, değer dondurulunca değer düşürme bozuluyor: iki parçanın ayrı işler gördüğünü gösteriyor (betimsel).
- İlk ön deneme düştü: başlangıç ayarı yüzünden az ziyaret edilen hücreler sahte hedef gibi davrandı. Bu teşhis edilip düzeltildi, sonra yeni bir ön deneme ve yeni ağlarla sınandı. Bu bir sonuç-sonrası tasarım değişikliğidir ve kayıtlıdır.

**Ne iddia edilemez.**
- Labirent küçük; tavan etkisi var (harita öğrenmeli ve ideal haritalı kollar ayırt edilemiyor).
- Ajana konumu hazır verildi; kendi pusulasından hesaplamadı.
- Dalga mekanizması tasarımla verildi, kendiliğinden ortaya çıkmadı. Memeli beyninden esinlidir; sinekte bu tür bir planlayıcının karşılığı zayıftır.
- "Tek görüşte öğrenme" iddiası yoktur.

## 9. B2D: pusula ile eve dönüşte "son 3 cm" kuralı (yeterli değil)

**Soru.** Yuvaya uzakta sinek devresi (PFL3) yön verirken, son 3 cm'de basit bir "yuvaya dön" kuralı eklemek eve dönüş hatasını belirgin biçimde düşürür mü?

**Sonuç (ön kayıtlı; 12 yeni ağ).**
- Ev dönüş hatası 3.12 cm → **2.73 cm**; 12 ağın 10'unda düştü (p ≈ 0.001). Bileşen ölçütü (≤ 2.74 cm, ≥ 10/12 ağ) kıl payı karşılandı.
- Ama önceden yazılan "üstünlük" şartı (en az 0.5 cm iyileşme) tutmadı: iyileşme 0.30 cm. **Resmî karar: üstün değil.**
- İlk aşamada (davranışsız) yakın alan ölçüsü belirsiz bantta kaldı (0.69; devam eşiği 0.80). Devam kararı laboratuvar yöneticisi tarafından verildi. Sentetik denetim, bu eşiğin kusursuz pusulada bile ulaşılamaz olduğunu gösterdi.
- Bir sentetik denetim eşiği, denetim düştükten sonra (gerçek veri görülmeden) sıkılaştırıldı; kayıtlıdır.

## 10. Kendi konumunu bulan ajanla plan (geçti, soyut benzetimde)

**Soru.** B4'te ajana konumu hazır verilmişti. Ajan konumunu adımlarından ve duvarlardan kendisi hesaplarsa plan yine çalışıyor mu?

**Sonuç (ön kayıtlı; 12 yeni ağ × 4 tekrar).** Ajan, adım ölçeğindeki hatayı duvarlara bakarak düzeltmeyi öğreniyor.

| Kol | Sapma başarısı | Değer düşürmeye uyum | Hedefe varış |
|---|---|---|---|
| Adım ölçeği doğru | 1.00 | 1.00 | 1.00 |
| Adım ölçeği %12 küçük | 1.00 | 1.00 | 0.99 |
| Adım ölçeği %12 büyük | 1.00 | 1.00 | 1.00 |

**Ne iddia edilemez.**
- Pusula ve yol tümleci bu sınavda sentetikti; labirentler küçük.
- Sonuç, duvarı uzaktan ve temiz gören bir duyuya dayanıyor. Duyu menzili hücre boyunun dörtte birine inince sınav **geçilmedi** (varış 0.73).

## 11. Yandan gelen cisimden öne sıçramak (geçti, yalnız benzetimde)

**Soru.** Kaçış devresi yalnız sola ya da sağa sıçrıyor. Yandan gelen cisimde bu, cismin yolu üzerinde kalmak demek. Bu durumda öne sıçramak çarpmayı azaltır mı?

**Sonuç (ön kayıtlı; 4000 yeni cisim, 2988'i tehdit).** Tehdit başına çarpma 0.268 → **0.151**; yandan gelenlerde 0.412 → 0.179. Öteki dört atamada fark aynı büyüklükte (−0.117 ile −0.122 arası); atamalar aynı cisimleri gördüğü için bağımsız tekrar değildir.

**Ne iddia edilemez.**
- Yönü sinir devresi değil, **elle yazılmış bir kural** seçiyor.
- Görme gürültüsüz. Büyük ve yavaş cisimlerde çarpma hâlâ yaklaşık 0.70.
- Labirentteki bedeli ayrıca sınanıyor; kural ana beyne eklenmedi.
