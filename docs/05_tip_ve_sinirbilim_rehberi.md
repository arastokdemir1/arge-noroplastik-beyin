# Tıp ve sinirbilim okuyucusu için rehber

Bu belge, projeyi **biyoloji ve tıp diliyle** anlatır. Hedef okuyucu tıp, sinirbilim ya da biyoloji eğitimi almış, ama hesaplamalı modellemeye yabancı olabilecek kişidir. Mühendislik ayrıntıları bilerek dışarıda bırakıldı; amaç, modelin hangi biyolojik varsayımlara dayandığını ve nerede takıldığımızı anlaşılır kılmaktır.

**Bu belgeden ne bekliyoruz?** Takıldığımız sorunların çoğu aslında biyolojik sorular: "Gerçek beyin bunu nasıl çözüyor?" Bölüm 7'deki sorulara biyolojik bir bakış, bir literatür ipucu ya da "bu varsayım yanlış" uyarısı bizim için çok değerli.

**Önemli sınır:** Bütün sonuçlar bilgisayar benzetimidir. Gerçek bir sinekle ya da hastayla karşılaştırılmadı, klinik bir iddia taşımaz. Kişisel veri kullanılmaz; yalnız açık bilimsel veri setleri kullanılır.

---

## 1. Model organizma: neden meyve sineği?

- *Drosophila melanogaster* beyninde yaklaşık 130–140 bin nöron vardır. Bütün merkezi sinir sistemi **elektron mikroskobuyla** seri kesitlerle görüntülenip her nöron ve sinaps tek tek izlendi. Bu haritaya **konnektom** denir.
- Kullandığımız haritalar: erkek sineğin beyin ve ventral sinir kordonunu kapsayan **Male CNS v1.0** ile dişi beyni kapsayan **FlyWire**. Atıflar README'dedir.
- Sinek davranışı (kaçış, kokuyla koşullanma, yön bulma) küçük ve ölçülebilir görevlere bölünebilir. Bu, "bu devre bu işi yapabiliyor mu?" sorusunu nicel sormayı sağlar.
- **Amaç bir sinek taklidi değildir.** Sinek, yetenekleri (refleks, yön bulma, hafıza, plan) güvenilir biçimde kurup sınamayı öğrendiğimiz bir test sahasıdır.

### Konnektomdan ne alıyoruz, ne alamıyoruz?

| Konnektomda var | Konnektomda yok ya da belirsiz |
|---|---|
| Hangi nöron hangisine bağlı | **Elektriksel sinapslar (gap junction).** EM'de görünmez, ama bazı yollarda (ör. dev lif) belirleyicidir |
| İki nöron arası sinaps **sayısı** | Sinaptik **etkinlik** (ağırlık). Sayıdan ağırlığa geçiş bir varsayımdır ve veri setine göre değişir |
| Nörotransmiter **tahmini** (EM görüntüsünden makine öğrenmesiyle: asetilkolin, GABA, glutamat vb.) | Postsinaptik reseptör tipi. Sinekte glutamat çoğu merkezi sinapsta klorür kanalı (GluCl) üzerinden **inhibitördür**; bu bir genelleme, istisnaları var |
| Nöron tipi ve bölge etiketleri | Nöromodülatörlerin hacim iletimi (ör. sinaps dışı dopamin, oktopamin), nöropeptitler |
| | Gelişim ve deneyimle değişen sinaptik güçler (harita tek bir bireyin tek bir anıdır) |

---

## 2. Nöron modeli: "sızdıran topla-ve-ateşle" (LIF)

Her nöron basitleştirilmiş bir elektriksel birimdir:

- **Membran potansiyeli** dinlenme değerine doğru sürekli "sızar" (membran direnci ve kapasitansına karşılık gelen tek bir zaman sabitiyle).
- Gelen sinaptik akımlar potansiyeli yükseltir ya da (inhibitör sinapslarda) düşürür.
- Potansiyel **eşiği** geçince nöron bir **aksiyon potansiyeli** (atım) üretir, potansiyel sıfırlanır ve kısa bir **refrakter dönem** başlar.

**Modelde olmayanlar:** Hodgkin–Huxley tipi iyon kanalları, dendritik hesaplama, patlama (burst) ateşlemesi, kalsiyum dinamiği, aksonal ileti gecikmesindeki farklar.

**Biyolojik uyarı (açık soru):** Sinekte merkezi nöronların önemli bir kısmı aksiyon potansiyeli üretmeyen, **dereceli (graded) potansiyelle** iletişim kuran nöronlardır. Hepsini atımlı modellemek bir basitleştirmedir (bkz. Bölüm 7, S5).

---

## 3. Öğrenme: dopaminle kapılanan "üç faktörlü" plastisite

Modelde öğrenme yalnız seçilmiş birkaç sinaps grubunda açıktır. Kural biyolojideki **üç faktörlü plastisiteye** dayanır:

1. **Presinaptik etkinlik:** ör. o anda kokuya yanıt veren Kenyon hücresi.
2. **İz (eligibility trace):** etkin sinaps kısa bir süre "işaretli" kalır.
3. **Dopamin sinyali:** ceza ya da ödül geldiğinde işaretli sinapslar değişir.

Sinekteki karşılığı mantar cisimciğinde Kenyon hücresi → çıkış nöronu sinapsıdır. Burada cezayı ileten dopaminerjik nöronlar sinapsı **uzun süreli baskılar (LTD benzeri)**. Moleküler düzeyde bu, Kenyon hücresindeki adenilat siklazın (*rutabaga*) hem kalsiyum hem dopamin sinyali gelince cAMP üretmesiyle ilişkilendirilir: bir **eşzamanlılık dedektörü**.

**Memelide yaklaşık karşılık:** striatumdaki dopaminle düzenlenen kortikostriatal plastisite ve ventral tegmental alan / substantia nigra kaynaklı ödül tahmin hatası sinyali.

### Güvenlik sınırları

Öğrenme hiçbir yerde sınırsız değildir:

- Her bölümde bir sinapsın ağırlığı ancak başlangıç değerinin belli bir kesri kadar değişebilir.
- Toplam ağırlığın bir tavanı vardır.
- Sınır tetiklenirse olay olarak kaydedilir.

Bu, biyolojideki **homeostatik plastisite** ve **sinaptik ölçekleme** fikrine benzer. Bilinçli bir sonucu da var: bazı "tek denemede öğrenme" davranışlarını engelliyor (bkz. Bölüm 7, S1).

---

## 4. Devreler ve sonuçlar, biyolojik dille

### 4.1 Kaçış refleksi (B1)

**Biyoloji.**

- Yaklaşan bir cisim (avcı), retinada hızla büyüyen bir gölge oluşturur. Buna **looming** uyaranı denir.
- Sinekte bunu optik lobun lobula bölgesindeki **LC4** ve **LPLC2** nöronları algılar.
- Bu nöronlar **dev lif (Giant Fiber, GF)** inen nöronunu uyarır. GF de ventral sinir kordonunda sıçrama kasını (TTM) süren motor nöronu çok hızlı uyarır; bu son bağlantı büyük ölçüde **elektriksel sinapstır** (*shaking-B* innexini).
- Ayrıca GF'den bağımsız, daha yavaş ve daha "planlı" bir kaçış yolu vardır.

**Memelide yaklaşık karşılık:** superior kollikulusun looming algısı, beyin sapının **startle (irkilme) refleksi** devresi; balıkta Mauthner hücresi.

**Modelde ne yaptık?**

- Konnektomdan bu devreyi çıkardık: görsel nöronlar → GF ve öteki inen nöronlar.
- Hiçbir "eşik" ya da "yön" kuralı yazmadık; kaçış zamanına ve yönüne devrenin kendisi karar veriyor.

**Sonuç.**

- Gerçek devre, aynı nöronları ve aynı sinaps sayılarını kullanan ama bağlantıları karıştırılmış kontrolden anlamlı olarak daha iyi kaçıyor (kaçış oranı 0.71'e karşı 0.51).
- Kaçış yönünü %97 doğru seçiyor.

**Klinik benzetmeyle zayıf yanı:** Duyarlılık (gerçek tehdide yanıt, %71) makul, ama **özgüllük düşük**: zararsız, yanından geçen cisme de %46 oranında "kaçıyor". Basit bir elle yazılmış eşik kuralı %91 duyarlılık ve %12 yanlış alarm veriyor. Yani devre çalışıyor, ama henüz iyi değil.

**Olası biyolojik nedenler:**

- Elektriksel sinapsların modelde olmaması.
- Uyum (habituasyon) mekanizmalarının olmaması.
- Sinaps sayısını ağırlığa çevirme varsayımı.

### 4.2 Koku hafızası: mantar cisimciği (B3)

**Biyolojik devre (sırasıyla):**

```mermaid
flowchart LR
  ORN["Koku reseptör nöronları<br/>(antende)"] --> GL["Anten lobu glomerülleri<br/>(~50; memelide olfaktör bulbus)"]
  GL --> PN["Projeksiyon nöronları (PN)<br/>(memelide mitral hücreler)"]
  PN --> KC["Kenyon hücreleri (KC)<br/>~2000 / yarıküre<br/>seyrek kod"]
  APL["APL<br/>(GABAerjik geri bildirim)"] -.-|inhibisyon| KC
  KC -.->|uyarır| APL
  KC --> MBON["Çıkış nöronları (MBON)<br/>yaklaşma / kaçınma"]
  DAN["Dopaminerjik nöronlar<br/>PPL1: ceza · PAM: ödül"] -.->|plastisite| KC
  MBON --> DAV["Davranış"]
```

- Her Kenyon hücresi birkaç (tipik olarak ~6–7) rastgele görünen projeksiyon nöronundan girdi alır. Bir koku, Kenyon hücrelerinin yalnız küçük bir kısmını (yaklaşık %5–10) etkinleştirir. Buna **seyrek kodlama** denir.
- Seyrekliği büyük ölçüde **APL** adlı tek bir büyük GABAerjik ara nöronun geri bildirim inhibisyonu sağlar.
- Seyrek kod, benzer kokuları birbirinden ayırmaya yarar (**örüntü ayrıştırma**). Memelide en yakın karşılığı hipokampusun **dentat girus granül hücreleri** ve piriform korteks olarak düşünülebilir.
- Mantar cisimciği lobları yaklaşık 15 **kompartmana** ayrılır. Her kompartmanda belirli bir dopaminerjik nöron tipi ile belirli bir çıkış nöronu tipi eşleşir; bu nedenle "nerede öğrenildiği" anatomik olarak düzenlidir.

**Deney paradigması:** Klasik (Pavlov tipi) koşullanma. Koşullu uyaran bir koku (CS+), koşulsuz uyaran ceza (US; sinek deneylerinde genelde elektrik şoku). İkinci koku (CS−) cezayla eşleşmez. Sinek deneylerindeki T-labirent ayırt etme testinin benzetimidir.

**Sonuç (MB-H).**

- İki ceza denemesinden sonra benzetilmiş sinek cezalı kokudan kaçınıp güvenli kokuyu seçiyor (tercih puanı 0.84; kontrollerde −0.03; aynı devrede 10 koku grubunun 10'unda).
- **Eşleşmemiş kontrol** (aynı koku ve ceza, ama farklı zamanlarda) öğrenmiyor. Yani öğrenme ilişkisel; yalnız cezaya maruz kalmaktan gelmiyor.
- **Tek denemede öğrenme gösterilemedi.** Gerçek sinekler tek bir koku–şok eşleşmesinden sonra da belirgin ayırt etme gösterebilir.

**Genelleme:** İkinci denemeden sonra güvenli kokuya yanıt da %7 düşüyor. Nedeni, iki kokunun ortak Kenyon hücrelerinin cezalı kokuyla birlikte baskılanması. Bu, biyolojideki **uyaran genellemesine** karşılık gelir.

### 4.3 Hafızadan davranış seçimine (MBH-A3)

**Soru:** Öğrenilmiş "bu koku tehlikeli" bilgisi, sineğin iki davranış modülü (hedefe git / tuzaktan uzaklaş) arasındaki seçimi doğru yönde değiştirebiliyor mu? Bu, memelide **bazal gangliyonun eylem seçimi** işlevine benzer bir sorudur.

**Sonuç:** Doğru seçim 6 yeni ağın 6'sında arttı. Ama görevin kendisi (tuzaktan gerçekten kurtulmak) çoğu zaman başarılamadı.

**İlginç bir yan bulgu:** Öğrenen ajan tehlikeli bölgede **donmaya (freezing)** meyilliydi. Bu, memelilerdeki korku yanıtında amigdala ve periakuaduktal gri madde (PAG) aracılı donma davranışını çağrıştırıyor. Modelde donma modülünü kaldırmak çare oldu, ama bu bir tasarım kararıdır, biyolojik bir açıklama değildir.

### 4.4 Yön bulma: merkezi kompleks ve iç pusula (B2)

**Biyoloji.**

- Sineğin **merkezi kompleksinde** (central complex) **E-PG nöronları**, elipsoid cisim etrafında bir halka oluşturur. Etkinlik bu halkada tek bir "tepe" (bump) halinde durur. Tepenin konumu sineğin **baş yönünü** temsil eder. Bu bir **halka çekici (ring attractor)** ağıdır (Seelig ve Jayaraman, 2015).
- Sinek dönünce, dönüş hızını taşıyan nöronlar tepeyi kaydırır. Görsel işaretler (ör. güneş, ışık) tepeyi "sabitler".
- **Yol entegrasyonu:** Yelpaze cisim (fan-shaped body) bölgesinde yön ve hız bilgisi birleştirilerek "eve olan vektör" bellekte tutulur (Stone ve ark., 2017; Lyu ve ark., 2022).
- **PFL3 nöronları**, mevcut yön ile hedef yönü karşılaştırıp **sağa mı sola mı dönülecek** komutunu inen nöronlara gönderir.

**Memelide yaklaşık karşılık:**

- **Baş yönü hücreleri:** anterodorsal talamus, postsubikulum.
- **Yer ve ızgara hücreleri:** hipokampus, entorinal korteks.
- **Yol entegrasyonu:** entorinal korteks.

**Sonuç.**

- Işıkla öğrenilen bir düzeltme, pusulanın yön hatasını yarıya indirdi (15.1° → 6.6°).
- Ama eve dönüş hatası (3.12 cm) önceden konan ölçütü (≤ 2.74 cm) geçmedi.

**Yeni bulgu (ayrıntılı hata çözümlemesi):** Hatanın en büyük kalemi ne pusula ne de vektör belleği. Sorun, **yuvaya çok yaklaşınca** PFL3 dönüş komutunun yönünü şaşırması. Yuvaya yakın bölgede dönüş yönünün doğru olma oranı yazı-turaya (yaklaşık %50) düşüyor. Uzakta sorun yok.

**Biyolojik çağrışım:**

- Karınca ve arılar gibi yuvaya dönen böcekler, yuvaya yakın bölgede **strateji değiştirir**: yol entegrasyonundan görsel işaretlere dayalı yerel aramaya geçerler.
- Bizim seçtiğimiz çare de buna benziyor: uzakta devre yönlendiriyor, son birkaç santimetrede basit bir kural devreye giriyor. Raporlarda bu "el kuralı" açıkça belirtilecek.

### 4.5 Ç serisi: "korku genellemesi" sorunu

Projenin son aylarındaki asıl sorun bu. Tıp okuyucusu için en ilginç kısım burası olabilir.

**Problem.**

- Bazı koku çiftleri Kenyon hücrelerinde birbirine çok benzer kodlanıyor; benzetilmiş sinek bunları zor ayırıyor.
- O çifte özgü bir girdi kazancı eklediğimizde görev başarısı (tuzaktan kaçış ve güvenli hedefe varışın ortalaması) belirgin arttı (+0.19).
- Ama **güvenli hedefe varış oranı düştü.** Sinek tehlikeli kokuyu öğrenirken, ona benzeyen güvenli kokudan da kaçınmaya başladı.

**Tıbbi benzetme:** Bu, **travma sonrası stres bozukluğundaki korku aşırı genellemesine** çok benzer. Tehlikeyle eşleşen uyaranın korkusu, ona benzeyen ama güvenli uyaranlara da yayılır. Bizde mekanizma belli: iki kokunun **ortak kullandığı Kenyon hücreleri** cezayla birlikte baskılanıyor, böylece güvenli kokunun "hafızası" da zarar görüyor.

**Denediklerimiz.**

| Çalışma | Çare | Sonuç |
|---|---|---|
| Ç5 | Kazancı yalnız zayıf kodlayan ağlara uygulamak | Kazanç gerçek, ama güvenli kokuya kaçınma bedeli izin verilen sınırın altında: ödünleşim |
| Ç6 | Aynısını yeni ağlarda tekrar | Bedel yarıya indi, ama tam sınırda; kanıt zayıf |
| Ç7 | (a) APL inhibisyonunu artırıp kodu seyrekleştirmek, (b) kazanç dozunu düşürmek | İkisi de ortak hücre sorununu çözmedi |
| **Ç8** (bitti) | Ceza sırasında, güvenli kokunun da kullandığı Kenyon hücrelerinde LTD'yi **engellemek** | Kazanç korundu (+0.19), güvenli koku bedeli kalktı. Ama kural güvenli kokuyu önceden biliyordu: üst sınır sayılmalı (`03`, bölüm 7) |

**Ç8'in biyolojik karşılığı var mı?** Bunu bilmiyoruz. Akla gelen adaylar:

- Ayırt edici koşullanmada CS− kokusunun da ayrıca öğrenilmesi. Sinekte güvenli kokuya ödül dopaminerjik nöronlarının (PAM) katkısı ve "güvenlik / rahatlama öğrenmesi" tarif edilmiştir.
- Kompartmanlar arası etkileşim.
- Sinaps düzeyinde etiketleme mekanizmaları.

Bu, dışarıdan görüş almak istediğimiz ana sorudur (Bölüm 7, S2).

### 4.6 Plan yapma (B4, en küçük sınav geçti)

**Davranış testleri:**

- **Tolman dolambacı:** Hayvan bir labirentte hedefe giden en kısa yolu öğrenir, sonra bu yol kapatılır. Yeniden eğitim almadan doğru alternatif yolu seçerse, labirentin bir "bilişsel haritasını" kullanıyor sayılır.
- **Sonuç değersizleştirme (outcome devaluation):** Ödül değerini yitirince (ör. tokluk), amaca yönelik davranış hemen değişir, **alışkanlık** davranışı ise değişmez.

Klinikte amaca yönelik davranış ile alışkanlık arasındaki bu ayrım, obsesif-kompulsif bozukluk ve bağımlılık araştırmalarında kullanılır.

**Biyoloji:**

- Memelide hipokampusta hedefe doğru **ileri yönlü atım dizileri (preplay / replay)** gözlenmiştir (ör. Pfeiffer ve Foster, 2013).
- Sinekte "plan" çok sınırlıdır: merkezi kompleks bir hedef yönünü tutar, ama rota benzetimi yaptığına dair kanıt zayıftır.

**Model:**

- Benzetilmiş sinek önce labirentin haritasını öğreniyor.
- Karar anında hedeften geriye doğru yayılan bir atım dalgası (Ponulak ve Hopfield, 2013 modeli) en kısa yolu gösteriyor. Kapalı bir yol dalgayı geçirmediği için dolambaç kendiliğinden bulunuyor.
- Bu fikir sinekten değil, memeli hipokampus modellerinden alındı.

Küçük labirentte iki test de geçti (`03`, bölüm 8 ve 10). Büyük labirent sınanmadı.

---

## 5. Kanıt standardımız (klinik araştırma diliyle)

Klinik araştırmadaki iyi uygulamalara bilerek benzetildi:

| Klinik araştırmada | Bizde |
|---|---|
| Çalışma protokolünün ön kaydı (ör. ClinicalTrials.gov) | Her deneyden önce soru, birincil ölçü ve karar kuralı yazılıp sabitleniyor. Belgenin kriptografik özeti alınıyor; sonradan değiştirilemez, değişiklik ancak ek olarak yazılır |
| Plasebo / sahte tedavi kontrolü | Bağlantıları karıştırılmış devre, öğrenmeyen kontrol, eşleşmemiş (CS ve US ayrı zamanlarda) kontrol |
| Birincil ve ikincil sonlanım noktası | Önceden seçilmiş tek birincil ölçü; ötekiler "ikincil" ya da "betimsel" |
| Eşdeğer olmama (non-inferiority) testi ve marjı | "Güvenli kokuya gitme oranı önceden belirlenen paydan fazla düşmemeli" testi |
| Güç analizi | Her büyük deneyden önce, benzetilmiş "sahte" ajanlarla testin gerçek etkiyi yakalama şansı ölçülüyor |
| Geliştirme / doğrulama kohortu | Ayar yapılan ağlar ile sonucun raporlandığı ağlar farklı; sonuç hiç görülmemiş ağlarda ölçülüyor |
| Erken durdurma kuralı | "Durma kapısı": mekanizma ön denemede çalışmazsa asıl deneye geçilmiyor |
| Olumsuz sonuçların yayımı | Başarısız ve geri çekilen sonuçlar `04_acik_sorunlar.md` dosyasında |

**Önemli sınır:** Bizim "ağlar", çoğu deneyde bağımsız bireyler değil; aynı haritanın farklı koku çiftleri ve rastgele tohumlarla kurulmuş gerçekleşmeleri. İstatistiksel olarak bağımsız hasta gibi değil, **aynı hastanın tekrarlanan ölçümleri** gibi düşünülmeli.

---

## 6. Sözlük

| Terim | Sinekte | Memelide yaklaşık karşılık | Bu projede |
|---|---|---|---|
| Konnektom | EM ile çıkarılmış nöron ve sinaps haritası | (insan beyninde tam ölçekte yok) | Devrelerin iskeleti |
| LC4 / LPLC2 | Lobulada looming algılayan sütun nöronları | Superior kollikulus | Kaçış girdisi |
| Dev lif (GF) | Hızlı kaçış komutunu taşıyan inen nöron | Mauthner hücresi (balık), retikülospinal yol | Kaçış karar katmanı |
| İnen nöron (DN) | Beyinden sinir kordonuna komut taşıyan nöron | Kortikospinal / retikülospinal nöronlar | Motor komut çıkışı |
| Anten lobu, glomerül | Koku reseptör tiplerinin toplandığı birimler | Olfaktör bulbus glomerülleri | Koku girdisi |
| Projeksiyon nöronu (PN) | Glomerülden üst merkezlere koku iletir | Mitral / tafted hücreler | Kenyon hücresine girdi |
| Kenyon hücresi (KC) | Mantar cisimciğinin seyrek kodlayan ana hücresi | Dentat girus granül hücreleri, piriform korteks | Koku kodu; öğrenme burada |
| APL | Kenyon hücrelerini geri bildirimle baskılayan GABAerjik nöron | İnhibitör ara nöronlar | Seyrekliği ayarlar |
| MBON | Mantar cisimciği çıkış nöronu; yaklaşma / kaçınma eğilimi | Striatal çıkış, amigdala çıkış yolları | Öğrenmenin okunduğu yer |
| DAN (PPL1, PAM) | Ceza (PPL1) ve ödül (PAM) taşıyan dopaminerjik nöronlar | VTA / substantia nigra | Öğrenme sinyali |
| E-PG halkası | Baş yönünü tutan halka çekici | Baş yönü hücreleri (anterodorsal talamus) | Pusula |
| Yelpaze cisim (FB) | Yön ve hızı birleştirip vektör tutan bölge | Entorinal korteks (ızgara hücreleri) | Yol entegrasyonu |
| PFL3 | Hedef yön ile mevcut yönü karşılaştırıp dönüş komutu üretir | Prefrontal / parietal hedef yönelimi (kaba benzetme) | Eve dönüş dönüşleri |
| Üç faktörlü plastisite | KC aktivitesi + iz + dopamin → sinaps değişir | Dopaminerjik kortikostriatal plastisite | Tek öğrenme kuralı tipi |
| Seyrek kodlama | Az sayıda hücrenin etkin olduğu kod | Dentat girus örüntü ayrıştırması | Ç serisinin merkezi |
| Uyaran genellemesi | Öğrenilen yanıtın benzer uyaranlara yayılması | Korku aşırı genellemesi (TSSB) | Ç serisindeki "bedel" |

---

## 7. Görüş almak istediğimiz açık sorular

Her soruda önce ne gözlediğimizi, sonra neyi sorduğumuzu yazdık. Kısa bir yanıt, bir makale adı ya da "bu varsayım yanlış" demeniz bile yeterli.

**S1. Tek denemede öğrenme.**
- *Gözlem:* Modelimiz kokuyu ancak iki cezadan sonra ayırt ediyor. Tek cezada yanıt düşüşü %5–13'te kalıyor (hedef %20).
- *Soru:* Gerçek sinek tek koku–şok eşleşmesinden nasıl yeterince güçlü bir iz bırakıyor? Hangi kompartmanlar, hangi dopaminerjik nöron tipleri ya da sinaps dışı mekanizmalar bu hızı sağlıyor?

**S2. Korku genellemesini sınırlamak.**
- *Gözlem:* Benzer iki kokunun ortak Kenyon hücreleri, tehlikeli kokuyla birlikte baskılanıyor; güvenli koku da zarar görüyor.
- *Soru:* Biyolojide bu taşmayı ne sınırlıyor? Adaylar:
  - Ayırt edici eğitimde CS− kokusunun ödül dopaminiyle ayrıca öğrenilmesi.
  - APL inhibisyonunun deneyimle değişmesi.
  - Kompartmanlar arası etkileşim.
  - Ya da başka bir mekanizma.

  Hangisi en iyi destekleniyor? TSSB literatüründeki genellemeyi azaltan mekanizmalardan sinek devresine aktarılabilecek bir fikir var mı?

**S3. Elektriksel sinapslar.**
- *Gözlem:* Kaçış devremiz kimyasal sinapslarla çalışıyor; elektriksel sinapslar EM verisinde görünmediği için modelde yok.
- *Soru:* Dev lif yolunda elektriksel bağlantıların yanlış alarmı azaltmada (özgüllükte) bir rolü olabilir mi? Habituasyon bu devrede nerede gerçekleşiyor?

**S4. Yuvaya yakın yön bulma.**
- *Gözlem:* PFL3 tarzı dönüş komutu, yuvaya çok yakınken yönünü şaşırıyor.
- *Soru:* Böceklerde ya da memelilerde, hedefe yakın bölgede kontrolün başka bir sisteme devredildiğine dair devre düzeyinde bilgi var mı? Bu geçiş neyle tetikleniyor (uzaklık, görsel işaret, zaman)?

**S5. Atımlı mı, dereceli mi?**
- *Gözlem:* Bütün nöronları atım üreten birimler olarak modelliyoruz.
- *Soru:* Mantar cisimciği ve merkezi kompleksteki hangi nöron tiplerinin dereceli potansiyelle çalıştığı biliniyor? Bu basitleştirme hangi sonuçlarımızı geçersiz kılabilir?

**S6. Donma davranışı.**
- *Gözlem:* Öğrenen ajan tehlike bölgesinde donmaya meyilli.
- *Soru:* Sinekte donma ile kaçış arasındaki seçim hangi devrelerde yapılıyor? Memelideki amigdala–PAG modeliyle karşılaştırılabilir mi?

**S7. Plan yapma için en basit biyolojik model.**
- *Gözlem:* Dalga yayılımı modelini seçtik.
- *Soru:* Hipokampal preplay / replay literatüründe daha sade ya da daha iyi desteklenen bir mekanizma var mı? Sinekte ileriye dönük bir "rota benzetimi" kanıtı var mı?

**S8. Tehlikeyi hangi hücrelerin oranı söylüyor?**
- *Gözlem:* Cezayla zayıflayan çıkış nöronlarının yanıtı koklamadan koklamaya oynuyor ve yanlış alarma yol açıyor. Aynı Kenyon hücrelerini dinleyen ama ceza dopamini almayan çıkış nöronlarına oranlayınca oynama 5 devrede yaklaşık 3–4 kat azaldı (`06`, bölüm 4).
- *Soru:* Sinekte yaklaşma ve kaçınma yönlü çıkış nöronlarının **dengesi** gerçekten böyle mi okunuyor? Bu karşılaştırmayı hangi aşağı akış nöronları yapıyor? Memeli amigdalasında korku ve güvenlik hücreleri arasında benzer bir karşılaştırma biliniyor mu?

---

## 8. Kaynaklar (seçme)

- Aso ve ark. (2014). The neuronal architecture of the mushroom body provides a logic for associative learning. *eLife*.
- Tully ve Quinn (1985). Classical conditioning and retention in normal and mutant *Drosophila melanogaster*. *J Comp Physiol A*.
- Lin ve ark. (2014). Sparse, decorrelated odor coding in the mushroom body enhances learned odor discrimination. *Nat Neurosci*.
- Hige ve ark. (2015). Heterosynaptic plasticity underlies aversive olfactory learning in *Drosophila*. *Neuron*.
- von Reyn ve ark. (2014). A spike-timing mechanism for action selection. *Nat Neurosci*.
- Seelig ve Jayaraman (2015). Neural dynamics for landmark orientation and angular path integration. *Nature*.
- Stone ve ark. (2017). An anatomically constrained model for path integration in the bee brain. *Curr Biol*.
- Lyu, Abbott ve Maimon (2022). Building an allocentric travelling direction signal via vector computation. *Nature*.
- Tolman ve Honzik (1930). "Insight" in rats. *Univ Calif Publ Psychol*.
- Pfeiffer ve Foster (2013). Hippocampal place-cell sequences depict future paths to remembered goals. *Nature*.
- Ponulak ve Hopfield (2013). Rapid, parallel path planning by propagating wavefronts of spiking neural activity. *Front Comput Neurosci*.
- Veri kaynaklarının atıfları ve lisansları README'dedir.

---

*Bu belge yalnız açıklama amaçlıdır. Kaynak kod, parametreler, ham veri ve bağlantı haritası türevi tablolar bu depoda yer almaz.*
