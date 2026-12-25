# Yol haritası: yeteneğe göre büyüyen bir beyin

Bu belge laboratuvarın planını özetler. Sayısal ölçütler **öneridir**; kesin değerler her basamağın ön kaydında sabitlenir. Basamaklar hayvana değil **yeteneğe** göre sıralanır: refleks → yön bulma → hafıza → plan → hızlı öğrenme → uzman modüller.

## 1. Tasarım ilkeleri

| Gözlem (kendi deneylerimizden) | Çıkan kural |
|---|---|
| Bağlantı haritasından çıkarılan gerçek devre, kural yazılmadan karıştırılmış kontrolden iyi çalışıyor (refleks deneyi). | **Doğuştan iskelet:** donuk çekirdek mümkün olduğunca gerçek bağlantı haritasından alınır. |
| Her şeyi sıfırdan yerel kuralla öğrenmeye çalışmak yönü öğretti, zamanlamayı öğretemedi. | **Öğrenen eklem yerleri:** öğrenme yalnız birkaç seçili sinaps grubunda açılır. |
| Denetimsiz plastisite davranışı bozdu (yanlış alarm yaklaşık iki katına çıktı). | Plastisite yalnız sınırlarla çalışır: bölüm başına ağırlık değişimine üst sınır, hedef ateşleme hızı. |
| Sinaps sayısını sinaptik ağırlığa çeviren ölçek veri setine özgü ve bilinmiyor. | Ölçek elle ayarlanmaz; davranıştan önce hedef ateşleme hızına çeken bir **gelişim kalibrasyonu** yapılır. |
| Eğitimsiz rastgele atımlı ağ şaşırtıcı derecede güçlü bir taban olabiliyor. | Her sınavda **eğitimsiz, kazancı ayarlı taban zorunlu.** |

## 2. Büyüyebilen mimari (kavramsal)

```
         ┌────────── kapısız refleks yolu (donuk iskelet) ──────────┐
Duyu ────┤                                                          ├─▶ komut katmanı ─▶ [motor kapısı] ─▶ beden
         └─▶ talamus kapıları ◀─ seçim (bazal gangliyon) ◀─ dopamin/eleştirmen
                  │ ▲
                  ▼ │ (atım portu)
            bölge / modül 1 … N   (her basamakta yeni bir bölge takılır)
```

- **Sabit omurga:** duyu ön ucu, komut katmanı, motor kapısı. Basamaklar boyunca değişmez.
- **Büyüme kuralı:** yeni bölge bir atım portuyla takılır; yalnız onun seçim ve birleştirme sinapsları öğrenir. Eski bölgeler donar ya da çok yavaş öğrenir (unutmayı önlemek için).
- **Güvenlik ve kontrol baştan tasarımda:** kapatma, modül kilidi, tam kayıt, öğrenme sınırı. Ödül beynin dışında hesaplanır.
- **Taşınabilirlik:** ağ tanımı simülatörden bağımsız tutulur (bağlantı listesi + parametre dosyası).

## 3. Basamaklar ve sınav kuralı

**Bir basamak ancak şunlar sağlanınca tamamlanmış sayılır:**
1. Hedef ölçüt karşılanır.
2. Bütün tabanlar en az 10 tohumda, ağ düzeyinde permütasyon testiyle anlamlı ölçüde geçilir.
3. Önceki basamakların sınavlarında gerileme küçük kalır.
4. Güvenlik sınavı geçilir.

| Basamak | Sınav (özet) | Esin | Yeni bölge |
|---|---|---|---|
| **B1 Refleks** | Yaklaşan cisimden kaçış; sahte denemelerde (yanından geçen cisim) yanlış alarm düşük. Üst referans: el yazımı eşik kuralı. | Sinek LC4/LPLC2 → dev lif ve inen nöronlar | Eşik ve yön sinapsları, zamanlama düzelticisi |
| **B2 Yön bulma** | 2B arenada gidiş aydınlıkta, dönüş kısa karanlıkta ve dış yön ipucuyla; yol entegrasyonuyla eve dönüş hatası (cm), basit tabanlardan en az yarı kadar küçük olmalı. | Sinek merkezi kompleksi (yön halkası, hız girdisi) | Merkezi kompleks |
| **B3 Hafıza** | İlişkisel koşullanma: kısa sürede edinim, tersine öğrenme, gecikmeli hatırlama, eski eşleşmelerin korunması. | Sinek mantar cisimciği (seyrek Kenyon kodu, dopamin → çıkış nöronu) | Mantar cisimciği, yer hafızası |
| **B4 Plan** | Labirentte gecikmeli ödül; asıl test, yeniden eğitim almadan yeni engel çevresinde yol bulmak ve ödül değersizleşince davranışın hemen değişmesi. | (sinekte sınırlı) hipokampal tekrar, prefrontal döngüler | Çalışma belleği, dizi üretimi |
| **B5+ Hızlı öğrenme, uzman modüller** | Birkaç denemeyle yeni görev; çekirdek ile uzman modül arasında tanımlı arayüz. | | Uzman modüller |

## 4. Bugüne kadar

- **B1:** gerçek devre kuruldu ve kontrolden daha iyi (`03_dogrulanmis_sonuclar.md`, A1). Mutlak başarı düşük; basamak tamamlanmış sayılmıyor.
- **B2:** sınav tanımı sonradan sıkılaştırıldı (kısa karanlık, dış ipucu, tabanlara göre eşik). Pusula bileşeni doğrulandı ama ev dönüş ölçütü geçilmedi (B2c).
- **B3:** mantar cisimciğinde iki denemeyle ayırt etme geçti (MB-H); tek denemede öğrenme gösterilemedi. Modül seçimiyle birleşim ilerliyor (MBH-A3) ama görevin tamamı çözülmedi.
- **B4:** en küçük sınav geçti; ajan konumunu kendisi hesapladığında da geçti (`03`, bölüm 8 ve 10). Büyük labirent sınanmadı.
- **Birleştirme:** ilk dört yetenek tek beyinde küçük bir sınavı geçti (`06`, keşif). Büyük birleşik sınav bekliyor.
- **B5 ve sonrası:** başlanmadı.

Bu tabloda "tamamlandı" diyebileceğimiz bir basamak henüz yok.
