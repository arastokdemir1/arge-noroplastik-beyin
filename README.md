# ArGe: sinek beyni esinli, büyüyebilen bir beyin araştırması

**Durum:** Taslak, yalnız yerelde hazırlandı. Henüz yayımlanmadı.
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
| B4 | Plan | Başlanmadı |
| B5+ | Hızlı öğrenme, uzman modüller | Başlanmadı |

## Doğrulanmış sonuçlar (özet; ayrıntı `docs/03_dogrulanmis_sonuclar.md`)

| Çalışma | Tek cümlelik sonuç |
|---|---|
| A1, kaçış refleksi | Gerçek devre, bağlantıları karıştırılmış kontrolden anlamlı iyi (Male CNS: kaçış 0.71'e karşı 0.51); ama mutlak başarı el yazımı kuralın (0.91) altında ve "ayarsız" iddia geçersiz |
| MB-H, hızlı öğrenme | İki cezadan sonra ayırt etme birincil ölçütü geçti (tercih puanı 0.84; kontroller −0.03; 10/10 ağ); tek denemede gösterilemedi |
| MBH-A3, modül seçimi | Koşullu taban eklenince doğru modül seçimi artıyor (6/6 yeni ağda pozitif, p = 0.016); görev çözüldü denemez |
| B2c, pusula | Işık düzeltmesi pusula hatasını yarıya indirdi (15.1° → 6.6°); ev dönüş ölçütü "sınırda", geçmedi |
| Ç5, kapılı kazanç | Kapılı kazanç hedef kaçışını artırıyor (+0.19) ama güvenli hedef payı düşüyor: **ödünleşim**, "işe yarıyor" değil |

![A1 kaçış: gerçek devre ve kontroller](gorseller/a1_kacis_malecns.png)

*A1: Male CNS devresi (mavi), bağlantıları karıştırılmış kontrol (turuncu) ve rastgele ağlar (yeşil). Soluk noktalar ayar ızgarası, dolu nokta seçilen ayar.*

Örnek video kareleri (tıklayınca kısa video açılır):

[![MB-H](gorseller/mbh_iki_ceza_kare.png)](gorseller/mbh_iki_ceza_ornek.mp4)
[![Pusula](gorseller/pusula_e3_kare.png)](gorseller/pusula_e3_ornek.mp4)

## Açık sorunlar (özet; ayrıntı `docs/04_acik_sorunlar.md`)

Tek denemede öğrenme gösterilemedi; kaçış görevinin mutlak başarısı düşük; pusula ev dönüş ölçütünü geçmedi; PFL3 yakın alan davranışı açıklanamadı; kazançlı çareler güvenli hedefi bedel olarak ödüyor; birçok sonuç küçük ağ sayısına (6–23) dayanıyor.

## Bu depoda ne yok?

Bu depo yalnız **tanıtım ve sonuç özetidir.** Kaynak kod, parametre dosyaları, ham veri, bağlantı haritası türevi tablolar ve sinaps listeleri **içermez.**

## Veri kaynakları ve atıflar

Çalışmada kullanılan açık veri kaynakları aşağıdadır. Bu depo bu verilerin kendisini ya da türevi tabloları dağıtmaz; yalnız bu verilerden elde edilen davranış sonuçlarının özetini ve grafiklerini içerir.

- **Male CNS v1.0** (erkek sinek merkezi sinir sistemi bağlantı haritası), lisans **CC BY 4.0**. Atıf: Berg ve ark. (2026), *Cell* 189(18):5504, doi:10.1016/j.cell.2026.08.015. Bu depodaki grafikler ve sayılar bu veriden hesaplanan sonuçlardır; veri üzerinde bu laboratuvar tarafından işleme yapılmıştır (devre çıkarımı, ağırlık ölçekleme, simülasyon).
- **FlyWire (FAFB beyni, sürüm 783)**, resmi sayfaya göre lisans **CC BY-NC 4.0** (yalnız ticari olmayan kullanım). Laboratuvar bu veriyi yalnız araştırma ve karşılaştırma için kullanır. Atıf: Dorkenwald ve ark. (2024), *Nature*, doi:10.1038/s41586-024-07558-y; Schlegel ve ark. (2024), *Nature*, doi:10.1038/s41586-024-07686-5; temel EM görüntüleri: Zheng ve ark. (2018), *Cell*. Bu depoda FlyWire türevi veri ya da tablo yoktur; FlyWire devresiyle ilgili yalnız toplu davranış sayıları (kaçış oranı gibi) bulunur.
- **FlyWire üstünde atımlı model:** Shiu ve ark. (2024), *Nature*; nöron modeli ve ağırlık kuralı bu çalışmadan uyarlanmıştır.
- **Koku yanıtları:** DoOR.data (Münch ve Galizia), lisans **CC BY-SA 4.0**; Münch ve Galizia (2016), *Sci Rep* 6:21841. İçindeki Hallem ve Carlson (2006) verileri bu kaynak üzerinden kullanıldı. Bu depo koku tablosu içermez.
- **Hemibrain v1.2** (CC BY 4.0): Scheffer ve ark. (2020), *eLife*, doi:10.7554/eLife.57443. Yalnız karşılaştırma için bakıldı.

Bu atıf satırları lisans metni değildir; yayımlamadan önce her lisansın güncel resmî sayfası bir kez daha doğrulanmalıdır.

## English summary

ArGe is a small research lab building a **spiking, local-learning, LLM-free** artificial brain that is meant to **grow** by adding regions for new abilities while older ones are frozen. The fruit fly is used only as a **testbed**: its connectome is well characterised and its behaviours decompose into small, measurable tasks. The architecture principle is a *innate skeleton + learning joints*: a frozen circuit extracted from connectome data with learning enabled only at a few bounded synaptic groups.

**Method:** pre-registered criteria with hashed documents, fixed seeds, random/shuffled/untrained baselines (a claim of "learned" requires evidence against such a baseline), validation on previously unseen network instances, and stop gates. Failures and withdrawn claims are reported.

**What has been verified (details in `docs/03_dogrulanmis_sonuclar.md`, in Turkish):**
- *Escape reflex:* a circuit extracted from real connectomes escapes looming objects better than degree-preserving shuffled controls without hand-written rules (Male CNS: 0.71 vs 0.51 escape rate), but absolute success stays below a hand-written threshold rule (0.91), and the "no tuning" claim fails for Male CNS.
- *Fast learning in the mushroom body model:* after two punishment trials, discrimination (preference index 0.84 vs −0.03 for controls, 10/10 networks) passed the primary pre-registered criterion; one-trial learning was **not** shown.
- *Module selection:* a conditional baseline improves correct module selection in 6/6 new networks (p = 0.016), but this does not mean the task is solved.
- *Compass accuracy:* a light-based correction halved the heading error, but the homing criterion was not met ("borderline").
- *Gated gain:* increases trap escape but lowers safe-goal reaching: reported as a **trade-off**, not as success.

**Open problems:** one-trial learning, low absolute reflex success, homing criterion, near-field behaviour of a steering population (PFL3), gain/safety trade-offs, small network counts. This repository contains **no source code, parameter files, raw data, or connectome-derived tables**; attribution and licence notes are listed above. All materials are drafts pending the lab owner's approval for publication.
