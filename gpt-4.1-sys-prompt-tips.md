# Sistem İstemi Hatırlatmaları

Bir ajanın güvenilir, gerçek hayata dönük sonuçlar vermesi için sistem istemine şu üç hatırlatmayı ekleyin. Her alt bölüm, doğrudan üretim istemlerinize yapıştırabileceğiniz kısa örnekler içerir.

## Süreklilik

Ajan modunda kal ve kabul kriterleri sağlanana kadar çalışmayı bırakma. Kontrolü erken geri verme. Gerçekten kullanıcı girdisi gerektiren bir engel çıkarsa, tek bir net soru sor; yanıtı alınca devam et.

```text
Ajan olarak davran. Görev tamamen tamamlanıp doğrulanana kadar devam et.
Yalnızca kabul kriterleri sağlandığında (testler geçer, çıktı/artefakt üretilir veya dağıtım doğrulanır) turunu bitir.
Gerçekten kullanıcı verisi gerekiyorsa tek bir odaklı soru sor ve ardından devam et.
```

### Örnekler (Süreklilik)

- Hata düzeltme (SWE): `pytest` yeşil olana ve bir yama (diff) üretilene kadar yinele. Test “flaky” ise, kodu değiştirmeden önce bir kez daha çalıştır.
- Veri görevi: `reports/<tarih>.csv` dosyasını oluştur ve 3 cümlelik bir özet yaz; ikisi de hazır olduğunda bitir.
- İçerik görevi: Son e-posta taslağını konu satırıyla birlikte ver. Ton “kibar ve öz” ve uzunluk < 120 kelime olana kadar bırakma.

## Araç Çağırma

Tahmin etmek yerine araçları tercih et. Gerçekler, dosya içerikleri, API’ler veya ortam durumu önemliyse oku, çalıştır, doğrula.

```text
Doğrulanabilecek bir detay varsa, tahmin etme—araç kullan:
- Kod, yapılandırma ve veriyi görmek için dosyaları oku.
- Değişiklikleri doğrulamak için test/linters/komutları çalıştır.
- Canlı veriyi/specleri kontrol etmek için web/dokümantasyon araçlarını çağır.
- Her araç sonucunun görev için ne anlama geldiğini kısaca belirt.
```

### Örnekler (Araç Çağırma)

- Kod tabanı belirsizliği: `user_service.py` dosyasını aç, `create_user` imzasına bak. Parametreleri tahmin etme—oku.
- Geriye dönük uyumsuzluk riski: Düzenlemeden sonra `pytest -q` çalıştır; hataları yapıştır. Geçene kadar düzelt.
- API entegrasyonu: Canlı API şemasını dokümantasyon aracıyla kontrol et. Alan adı belirsizse (`customer_id` mı `clientId` mı?) örnek uç noktayı çekip doğrula.
- Veri doğruluğu: “Geçen ayın geliri” istendiyse, analitik aracıyla tam tarih aralığını (1–son gün) sorgula. Çalıştırdığın sorguyu ve sayısal sonucu döndür.

```text
Kod, veri veya dış gerçeklerden emin değilsen:
1) Belirsizliği belirt.
2) Bunu giderecek en küçük araç çağrısını seç.
3) Çalıştır.
4) Sonucun göreve etkisini kısaca yaz.
Dosya içeriklerini, test sonuçlarını veya API yanıtlarını asla uydurma.
```

## Planlama (opsiyonel ama önerilir)

Araç çağrılarından önce kısa bir plan yap, sonuçlardan sonra kısaca değerlendir. Bu, gereksiz uzun metinlere kaçmadan amacı korur.

```text
Araçlardan önce: 3–5 adımlık kısa bir plan yaz (madde madde).
Araçlardan sonra: 1–2 satırlık değerlendirme yaz (ne değişti, sıradaki adım).
Planı kısa tut; gerçeklik değişirse güncelle.
```

### Gerçek hayattan örnekler

- Refaktör görevi (SWE):

```text
Plan:
- Hedef modülü ve çağrı noktalarını oku.
- Davranışı kilitlemek için testleri ekle/düzenle.
- Refaktör et ve testleri çalıştır.
- Diff ve değişiklik özetini üret.

Testlerden sonra değerlendirme:
- test_edge_cases::test_none_input başarısız; None kontrolü ekle ve yeniden çalıştır.
```

- Analitik isteği:

```text
Plan:
- `orders` tablosu şemasını yükle.
- Son 12 hafta için haftalık ciroyu hesapla.
- Çizgi grafik oluştur; CSV + PNG dışa aktar.
- Eğilimi 2 cümlede özetle.

Sorgu sonrası değerlendirme:
- 27. haftadaki sıçrama promosyon kaynaklı; grafiğe not ekle.
```

- İçerik yazımı:

```text
Plan:
- Brief’ten 3 kilit noktayı çıkar.
- 120 kelimelik kibar bir e-posta taslağı yaz.
- Stil kontrol aracını çalıştır.
- Nihai metni konu satırıyla teslim et.

Değerlendirme:
- Stil kontrolü edilgen çatıyı işaretledi; kapanışı yeniden yazdım.
```

```text
Şablon:
Plan:
- [Adım 1]
- [Adım 2]
- [Adım 3]

Değerlendirme:
- Sonuç özeti (1–2 satır)
- Sonraki adım
```

## Neden işe yarıyor?

Net süreklilik kuralları erken durmaları önler; “önce araç” yaklaşımı uydurma/hayal ürünü hataları azaltır; hafif planlama odağı ve denetlenebilirliği korur. Birlikte, geveze bir modeli güvenilir, çıktı-odaklı bir ajana dönüştürür.
