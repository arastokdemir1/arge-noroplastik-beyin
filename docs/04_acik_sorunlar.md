# Açık sorunlar ve başarısızlıklar

Bu belge, laboratuvarın **çözemediği** ya da **yanlış çıkan** şeyleri listeler. Bunlar gizlenecek kusurlar değil, sonraki deneylerin girdisidir.

## 1. Tek denemede öğrenme gösterilemedi
- Hedef: mantar cisimciği devresinde tek bir cezadan sonra cezalı kokunun ayırt edilmesi.
- Dört ayrı pilot (kayıt hızı doyması, çıkış nöronu başına ve çıkış nöronu × bölme başına normalizasyon, gevşetilmiş güvenlik sınırı) tek ceza sonrası yanıt düşüşünü %5'ten %13'e çıkardı; hedef %20'ydi. Ölçütler kapıda durdurdu.
- Neden: değişimin güvenlik sınırı (sinaps başına izin verilen göreli değişim) tek denemede etkin sinapsların hepsinin neredeyse sınır kadar baskılanmasını gerektiriyor; yani ölçüt, sınırın kendisiyle çakışıyor.
- Yapılan: iki denemeyle yeniden tanımlanmış deney geçti (`03`, bölüm 2). "Tek deneme" sorusu **cevapsız**.

## 2. Refleks deneyinin mutlak başarısı düşük
- Gerçek devre karıştırılmış kontrolden iyi (`03`, bölüm 1) ama kaçış oranı 0.45–0.71; el yazımı kuralı 0.91.
- Kayıp iki yerden: büyük ve yavaş cisimlerde geç tetikleme, sahte denemelerde ateşleme.
- İki bağlantı haritasının neden bu kadar farklı sonuç verdiği bilinmiyor (ör. görsel nöron → dev lif sinapslarının payı, ketleyici oranı, nörotransmiter atama yöntemi). Ayırmak için ayrı bir deney gerekir.
- Bağlantı haritalarında elektriksel sinapslar görünmüyor; dev lif yolunun önemli kısmı bunlara dayanıyor.
- Çok küçük bir devrenin (görsel girdi + dev lif/inen nöron katmanı) aynı işi görüp görmediği **hipotez olarak duruyor**; sınanmadı.

## 3. Pusula: ev dönüş ölçütü geçilmedi
- En iyi kol (E4×3) 3.12 cm; ölçüt ≤ 2.74 cm, ≥ 10/12 ağ (8/12 geçti). Kusursuz pusula bile 2.26 cm verdiği için hatanın büyük kısmı pusula dışında: yol tümleci ve gidiş yolu.
- Düzeltme haritası, devrenin "düz yüksek etkinlik" durumuna kaçtığı nadir dizilerde kırılgan (kaçak, işaretli koşullarda dizilerin yaklaşık %7'sinde). Kaçağın kökü kapatılmadı; "bilinen sınır" olarak kayıtlı.
- **PFL3 yakın alan:** yuvaya yakın alanda dönüş komutunun işaretinin yuvayı göstermesi, ölçek değiştirilince bozuldu (beklenen dönüş işaretinin yuvayla uyumu yaklaşık 0.86'dan 0.48'e, yani yazı-turaya düştü), uzak alanda sorun yok. Bir aday açıklama komut katmanında doyma, ama bu koşu doymayı desen kaybından ayırt etmiyor. **Açık sorun; bu dal şimdilik kapatıldı.**
- **Son 3 cm kuralı (B2D):** hata 3.12 → 2.73 cm'ye indi, ama önceden istenen 0.5 cm iyileşme tutmadı. Pusuladan kaynaklanan kalan pay tahmin edilenden büyük (0.86 yerine 1.28 cm); kaynağı sınanmadı.

## 4. Kazançlı çareler güvenli hedefi bedel ödüyor
- Koku çiftine özgü kazanç (Ç4, Ç5): tuzaktan kaçış tutarlı artıyor, güvenli hedefe varış izin verilen payın altında düşüyor. İki ağda kayıp büyük.
- Kapı bunu gidermedi; kapının dışında kalan ağlarda ne olduğu ölçülmedi.
- Yeni koku türlerine genelleme sınanamadı: "zayıf kodlayan" ve "uygun" ağ katmanları pratikte belirli koku sınıflarına denk geliyor.
- Ç6 (yeni ağlarda tekrar): bedel yaklaşık yarıya indi ama izin verilen payın tam sınırında kaldı; kanıt zayıf.
- Ç7 (koku kodlamasını ayırma): davranışsız ön ölçümde kazanç, iki kokunun sinir kodlarını birbirine yaklaştırıyor. Ama denenen iki çare (bastırıcı geri bildirimi artırmak, kazanç dozunu düşürmek) bunu düzeltmedi; çalışma büyük deneye geçmeden kapandı.
- Ç8 (öğrenme kuralı): ceza öğrenmesini güvenli kokunun da kullandığı hücrelere yazmamak, 15 koku çiftinin 13'ünde kazanç verdi ve güvenli hedef bedelini kaldırdı (ayrıntı ve düzeltme `docs/03` §7). Açık kalan: kural güvenli kokuyu önceden biliyordu; hafıza görev sırasında öğrenmiyordu; kapı dışı birimler ölçülmedi; tek doz ve tek görev.

## 5. Modül seçimi ve görev başarısı
- Doğru modül seçimi artıyor ama tuzaktan çıkış oranı ağlar arasında çok değişken ve çarpışmalar çok; "görev çözüldü" denemez.
- Önceki arena sürümlerinde yavaş eşleme öğrenilemedi (iki pilot durdu); çare ilk ağda "çalıştı", yeni ağlarda çalışmadı ve geri çekildi.
- Öğrenen ajan tehlikede donmaya meyilli; donma modülünü kaldırmak çareydi ama bu bir tasarım değişikliği, genel bir ilke değil.

## 6. İstatistik gücü ve bağımsızlık
- Birçok sonuç 6–23 ağa dayanıyor. 6 ağda ulaşılabilir en küçük p 0.016.
- Ağlar bağımsız hayvan değil; çoğu deneyde aynı bağlantı haritası ve aynı devre, farklı koku çifti ve tohumla. Bağımsız ikinci hayvan tekrarı yalnız refleks deneyinde var.
- Birkaç sonuç tek bir koku çiftine duyarlı (bir çift çıkarılınca n yetersiz kalıyor).
- Sonuçlar simülasyondadır; gerçek bir sinekle ya da fiziksel bir bedenle karşılaştırılmadı.

## 7. Henüz yapılmayanlar
- Plan basamağının (B4) büyük labirentlerde ve ajanın kendi pusulasıyla sınanması; hızlı öğrenme (B5).
- Hafıza, pusula ve planın tek ajanda birlikte çalıştığının gösterilmesi (birleşik ajan; planlanıyor).
- Uzun karanlıkta (≥ 20 s) ipuçsuz eve dönüş.
- Çekirdek ile uzman modül arasındaki arayüzün gerçek bir modülle sınanması.
- Daha büyük ağ ölçekleri.
