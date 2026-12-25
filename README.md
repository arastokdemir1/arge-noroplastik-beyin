# ArGe: sinek beyni esinli, büyüyebilen bir beyin araştırması

**Kısa İngilizce özet aşağıda (English summary below).**

## Ne yapıyoruz?

ArGe, atımlı (spiking) nöronlardan kurulu, **büyük dil modeli içermeyen** ve **geri yayılımla eğitilmeyen**, yerel öğrenme kurallarıyla çalışan bir yapay beyin üzerinde çalışan küçük bir araştırma laboratuvarıdır. Uzun vadeli hedef, adım adım **büyüyebilen genel bir beyin** kurmaktır: yeni bir yetenek, eski yetenekler dondurulup üzerine yeni bir bölge takılarak eklenir.

Sinek beyni burada yalnız bir **test sahasıdır**. Sinek bağlantı haritaları (konnektom) iyi bilindiği ve davranışları küçük, ölçülebilir görevlere ayrılabildiği için seçildi. Hedef bir sinek taklidi yapmak değil; yeteneklerin (refleks, yön bulma, hafıza, plan) sinek ölçeğinde güvenilir biçimde nasıl kurulup sınanacağını öğrenmektir.

Temel mimari fikir: **doğuştan iskelet + öğrenen eklem yerleri.** Bağlantı haritasından çıkarılan devre donuk bir iskelet olarak kullanılır; öğrenme yalnız seçili birkaç sinaps grubunda açılır ve her yerde sınırlıdır.

## Yöntem ilkeleri (özet; ayrıntı `docs/02_yontem.md`)

- **Ön kayıt.** Ölçüt, karar kuralı, ağ ve tohum listesi, koşudan önce yazılır ve özeti (hash) alınır. Sonuç görüldükten sonra ölçüt değiştirilmez; değişirse fark ve yeni hash açıkça yazılır.
- **Sabit tohum.** Her koşu kayıtlı ayarlarla ve sabit tohumla tekrarlanabilir.
- **Rastgele ve basit taban.** "Öğrendi" ancak rastgele, karıştırılmış ya da öğrenmesiz bir tabana karşı kanıt varsa yazılır.
- **Yeni ağlarda doğrulama.** Ayar yapılan ağlar ile sonucun raporlandığı ağlar ayrıdır; bir etki önce geliştirme kümesinde görülür, sonra hiç görülmemiş ağlarda ayrıca sınanır.
- **Durma kapıları.** Bir mekanizma kalibrasyonda "ölü" çıkarsa asıl değerlendirmeye geçilmez; bu da sonuç olarak yazılır.
- **Başarısızlıklar yazılır.** Durdurulan pilotlar, geri çekilen iddialar ve sınırlar sonuç belgelerinin parçasıdır (`docs/03` ve `docs/04`).

## Yetenek basamakları (özet; ayrıntı `docs/01_yol_haritasi.md`)

| Basamak | Yetenek | Durum |
|---|---|---|
| B1 | Refleks (yaklaşan cisimden kaçış) | Gerçek devre kural yazılmadan karıştırılmış kontrolden iyi; mutlak başarı düşük |
| B2 | Yön bulma (yol entegrasyonu, eve dönüş) | Pusula iyileştirmesi doğrulandı; sınav ölçütü henüz geçilmedi |
| B3 | Hafıza (ilişkisel koşullanma) | Mantar cisimciği devresiyle iki denemede ayırt etme geçti; modül seçimiyle birleşimi kısmen |
| B4 | Plan | En küçük sınav geçti; ajan konumunu kendisi hesapladığında da geçti (küçük labirent) |
| B1–B4 birlikte | Tek beyinde birleşme | Küçük sınav geçti (keşif); büyük birleşik sınav bekliyor |
| B5+ | Hızlı öğrenme, uzman modüller | Başlanmadı |

## Son durum (25 Aralık 2026; ayrıntı `docs/06_birlesik_beyin_gunlugu.md`)

- **Refleks, yön, hafıza ve plan ilk kez tek beyinde birlikte çalıştı.** Tehlikeli kokuda 14/20 geri dönüş, güvenlide 13/20 hedefe varış; hafıza kapatılınca geri dönüş 0/20. Keşif düzeyinde.
- **26 başka koku çiftinde** ajan, kokladığı tehlikeli kokudan 166 bölümün 164'ünde döndü; güvenli kokuda 172 bölümün 11'inde boş yere döndü.
- **Büyük birleşik sınav bekliyor.** Yanlış alarm yüzünden sınavın yakalama gücü yetersiz; eşiği gevşetmek yerine hafızayı düzeltiyoruz.
- **Yeni aday:** cezayla zayıflayan hücreleri, aynı kokuyu alan ama cezadan etkilenmeyen hücrelere oranlamak, 5 devrede yanıttaki oynamayı yaklaşık 3–4 kat azalttı. Henüz kanıt değil; 208 devrelik sınaması hazırlanıyor.

## Doğrulanmış sonuçlar (özet; ayrıntı `docs/03_dogrulanmis_sonuclar.md`)

| Çalışma | Tek cümlelik sonuç |
|---|---|
| A1, kaçış refleksi | Gerçek devre, bağlantıları karıştırılmış kontrolden anlamlı iyi (Male CNS: kaçış 0.71'e karşı 0.51); ama mutlak başarı el yazımı kuralın (0.91) altında ve "ayarsız" iddia geçersiz |
| MB-H, hızlı öğrenme | İki cezadan sonra ayırt etme birincil ölçütü geçti (tercih puanı 0.84; kontroller −0.03; aynı devrede 10/10 koku grubu); tek denemede gösterilemedi |
| MBH-A3, modül seçimi | Koşullu taban eklenince doğru modül seçimi artıyor (6/6 yeni ağda pozitif, p = 0.016); görev çözüldü denemez |
| B2c, pusula | Işık düzeltmesi pusula hatasını yarıya indirdi (15.1° → 6.6°); ev dönüş ölçütü "sınırda", geçmedi |
| Ç5, kapılı kazanç | Kapılı kazanç hedef kaçışını artırıyor (+0.19) ama güvenli hedef payı düşüyor: **ödünleşim**, "işe yarıyor" değil |
| Ç6, yeni ağlarda tekrar | Kazanç yeni 35 ağda aynı büyüklükte tekrarlandı (+0.19); güvenli hedef bedeli sınırda (−0.029, pay −0.03): **kanıt zayıf** |
| Ç8, öğrenme kuralı | Ceza güvenli kokunun hücrelerine yazılmayınca kazanç korundu (+0.19), güvenli hedef bedeli kalktı (+0.005). Bağımsız birim 15 koku çifti (13'ünde pozitif); kural güvenli kokuyu önceden biliyordu, üst sınır sayılmalı |
| B4, plan | Küçük labirentte sapma ve değer düşürme testlerini 16 yeni ağda tam geçti; kontroller düştü. Konum hazır verildi, mekanizma tasarımla verildi |
| Kendi konumuyla plan | Ajan konumunu adımlarından ve duvarlardan hesaplayınca da plan testleri 12 yeni ağda geçti (varış ≥ 0.99); kısa menzilli duyuyla geçmedi |
| Öne sıçrama | Yandan gelen cisimde öne sıçramak çarpmayı 0.27'den 0.15'e indirdi (4000 yeni cisim); yönü elle yazılmış kural seçiyor |
| B2D, son 3 cm kuralı | Ev dönüş hatası 3.12 → 2.73 cm; önceden istenen 0.5 cm iyileşme tutmadı |

![A1 kaçış: gerçek devre ve kontroller](gorseller/a1_kacis_malecns.png)

*A1: Male CNS devresi (mavi), bağlantıları karıştırılmış kontrol (turuncu) ve rastgele ağlar (yeşil). Soluk noktalar ayar ızgarası, dolu nokta seçilen ayar.*

## Videolar

Benzetimlerden tekrar videoları. Önizlemeler ilk birkaç saniyedir; tıklayınca tam video açılır. Başarılı örneklerin yanında başarısız olanlar da bilerek konmuştur.

| Kaçış: gerçek devre | Kaçış: karıştırılmış kontrol |
|---|---|
| [![A1 Male CNS](videolar/onizleme/a1_malecns_gercek_tehdit_kacti.gif)](videolar/a1_malecns_gercek_tehdit_kacti.mp4) | [![A1 karıştırılmış](videolar/onizleme/a1_karistirilmis_gercek_tehdit_kacti.gif)](videolar/a1_karistirilmis_gercek_tehdit_kacti.mp4) |
| **İki cezadan sonra koku seçimi** | **Pusula ve eve dönüş** |
| [![MB-H](videolar/onizleme/mbh_guvenli_kokuyu_secti.gif)](videolar/mbh_guvenli_kokuyu_secti.mp4) | [![Pusula E3](videolar/onizleme/pusula_e3_menzile_girdi.gif)](videolar/pusula_e3_menzile_girdi.mp4) |
| **Modül seçimi (tuzak bölümü)** | |
| [![MBH-A3](videolar/onizleme/mbha3_tuzak_bolgesi.gif)](videolar/mbha3_tuzak_bolgesi.mp4) | |

Tüm videolar:

| Çalışma | Video | Ne gösteriyor |
|---|---|---|
| A1 kaçış (Male CNS devresi) | [gerçek tehdit](videolar/a1_malecns_gercek_tehdit_kacti.mp4) · [kaçırılan tehdit](videolar/a1_malecns_kacirilan_tehdit.mp4) · [sahte deneme](videolar/a1_malecns_sahte_deneme.mp4) | Yaklaşan cisimden kaçış; kaçırılan bir tehdit; zararsız cisme yanlış alarm |
| A1 kaçış (karıştırılmış kontrol) | [gerçek tehdit](videolar/a1_karistirilmis_gercek_tehdit_kacti.mp4) · [kaçırılan tehdit](videolar/a1_karistirilmis_kacirilan_tehdit.mp4) · [sahte deneme](videolar/a1_karistirilmis_sahte_deneme.mp4) | Aynı durumlar, bağlantıları karıştırılmış devrede |
| MB-H iki denemelik öğrenme | [güvenli kokuyu seçti](videolar/mbh_guvenli_kokuyu_secti.mp4) · [cezalı kokuyu seçti](videolar/mbh_cezali_kokuyu_secti.mp4) | İki cezadan sonra test; doğru ve yanlış seçim örneği |
| B2c pusula (E3) | [menzile girdi](videolar/pusula_e3_menzile_girdi.mp4) · [menzile giremedi](videolar/pusula_e3_menzile_giremedi.mp4) | Yol entegrasyonuyla hedefe dönüş; başarılı ve başarısız örnek |
| MBH-A3 modül seçimi | [tuzak bölgesi](videolar/mbha3_tuzak_bolgesi.mp4) · [güvenli bölge](videolar/mbha3_guvenli_bolge.mp4) | Tehlike kokusu bölgesinde kaçış modülüne geçiş |

Videolar yalnız davranışı gösterir; bağlantı haritası ya da koku tablosu içermez. Devreler Male CNS v1.0'dan (CC BY 4.0), koku yanıtları DoOR.data'dan (CC BY-SA 4.0) gelir; atıflar aşağıdadır.

## Açık sorunlar (özet; ayrıntı `docs/04_acik_sorunlar.md`)

Tek denemede öğrenme gösterilemedi; kaçış görevinin mutlak başarısı düşük; pusula ev dönüş ölçütünü geçmedi; PFL3 yakın alan davranışı açıklanamadı; kazançlı çarelerdeki güvenli hedef bedeli Ç8'de kalktı ama yalnız kapıdan geçen ağlarda ölçüldü; plan yalnız küçük labirentte sınandı; birleşik beyinde hafıza bazı güvenli kokuları tehlikeli sanıyor; birçok sonuç küçük ağ sayısına (6–23) dayanıyor.

## Tıp ve sinirbilim okuyucusu için

Projenin biyolojik varsayımları, devrelerin memeli karşılıkları, sonuçların biyoloji diliyle açıklaması ve görüş almak istediğimiz açık sorular: [`docs/05_tip_ve_sinirbilim_rehberi.md`](docs/05_tip_ve_sinirbilim_rehberi.md).

## Bu depoda ne yok?

Bu depo yalnız **tanıtım ve sonuç özetidir.** Kaynak kod, parametre dosyaları, ham veri, bağlantı haritası türevi tablolar ve sinaps listeleri **içermez.**

## Veri kaynakları ve atıflar

Çalışmada kullanılan açık veri kaynakları aşağıdadır. Bu depo bu verilerin kendisini ya da türevi tabloları dağıtmaz; yalnız bu verilerden elde edilen davranış sonuçlarının özetini ve grafiklerini içerir.

- **Male CNS v1.0** (erkek sinek merkezi sinir sistemi bağlantı haritası), lisans **CC BY 4.0**. Atıf: Berg ve ark. (2026), "Sexual dimorphism in the complete Drosophila male central nervous system connectome", *Cell* 189(18):5504–5526.e15, doi:10.1016/j.cell.2026.08.015. Bu depodaki grafikler ve sayılar bu veriden hesaplanan sonuçlardır; veri üzerinde bu laboratuvar tarafından işleme yapılmıştır (devre çıkarımı, ağırlık ölçekleme, simülasyon).
- **FlyWire (FAFB beyni, sürüm 783)**: FlyWire kullanım koşulları ve atıf kurallarına uygun, ticari olmayan araştırma kullanımı. Laboratuvar bu veriyi yalnız araştırma ve karşılaştırma için kullanır. Atıf: Dorkenwald ve ark. (2024), *Nature*, doi:10.1038/s41586-024-07558-y; Schlegel ve ark. (2024), "Whole-brain annotation and multi-connectome cell typing quantifies circuit stereotypy in Drosophila", *Nature*, doi:10.1038/s41586-024-07686-5; temel EM görüntüleri: Zheng ve ark. (2018), *Cell*. Bu depoda FlyWire türevi veri ya da tablo yoktur; FlyWire devresiyle ilgili yalnız toplu davranış sayıları (kaçış oranı gibi) bulunur.
- **FlyWire üstünde atımlı model:** Shiu ve ark. (2024), *Nature*; nöron modeli ve ağırlık kuralı bu çalışmadan uyarlanmıştır.
- **Koku yanıtları:** DoOR.data (Münch ve Galizia), lisans **CC BY-SA 4.0**; Münch ve Galizia (2016), *Sci Rep* 6:21841. İçindeki Hallem ve Carlson (2006) verileri bu kaynak üzerinden kullanıldı. Bu depo koku tablosu içermez.
- **Hemibrain v1.2** (CC BY 4.0): Scheffer ve ark. (2020), *eLife*, doi:10.7554/eLife.57443. Yalnız karşılaştırma için bakıldı.


## English summary

ArGe is a small research lab building a **spiking, local-learning, LLM-free** artificial brain that is meant to **grow** by adding regions for new abilities while older ones are frozen. The fruit fly is used only as a **testbed**: its connectome is well characterised and its behaviours decompose into small, measurable tasks. The architecture principle is a *innate skeleton + learning joints*: a frozen circuit extracted from connectome data with learning enabled only at a few bounded synaptic groups.

**Method:** pre-registered criteria with hashed documents, fixed seeds, random/shuffled/untrained baselines (a claim of "learned" requires evidence against such a baseline), validation on previously unseen network instances, and stop gates. Failures and withdrawn claims are reported.

**What has been verified (details in `docs/03_dogrulanmis_sonuclar.md`, in Turkish):**
- *Escape reflex:* a circuit extracted from real connectomes escapes looming objects better than degree-preserving shuffled controls without hand-written rules (Male CNS: 0.71 vs 0.51 escape rate), but absolute success stays below a hand-written threshold rule (0.91), and the "no tuning" claim fails for Male CNS.
- *Fast learning in the mushroom body model:* after two punishment trials, discrimination (preference index 0.84 vs −0.03 for controls, 10/10 odour groups on the same circuit) passed the primary pre-registered criterion; one-trial learning was **not** shown.
- *Module selection:* a conditional baseline improves correct module selection in 6/6 new networks (p = 0.016), but this does not mean the task is solved.
- *Compass accuracy:* a light-based correction halved the heading error, but the homing criterion was not met ("borderline").
- *Gated gain:* increases trap escape but lowers safe-goal reaching: reported as a **trade-off**, not as success.

- *Planning with self-computed position:* detour and devaluation tests passed in 12 new networks (synthetic compass, small mazes).

**In progress (25 December 2026, exploratory):** reflex, navigation, memory and planning ran together in one simulated brain for the first time and passed a small pre-registered test (14/20 returns at the punished odour, 13/20 arrivals at the safe one, 0/20 returns with memory locked). The large integrated exam is on hold because false alarms leave it underpowered. A candidate fix, reading the ratio of punished to unpunished mushroom body output neurons, cut trial-to-trial variability about 3–4 fold in 5 circuits; this is **not yet validated**.

**Open problems:** false alarms to safe odours, one-trial learning, low absolute reflex success, homing criterion, near-field behaviour of a steering population (PFL3), gain/safety trade-offs, small network counts. This repository contains **no source code, parameter files, raw data, or connectome-derived tables**; attribution and licence notes are listed above.
