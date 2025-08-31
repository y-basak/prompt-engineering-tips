# GPT-4.1 — Uzun Bağlam Rehberi

## 2. Uzun bağlam (Long context)

GPT-4.1 yaklaşık **1 milyon token**lık bir giriş bağlamını destekler ve uzun belgeleri işlemek, sıralamaları yeniden düzenlemek, karmaşık içerikten doğru bilgiyi ayıklamak ve çok adımlı akıl yürütme yapmak için idealdir.

---

## En İdeal Bağlam Boyutu

**Gerçekçi bakış:** Model, çok uzun girdilerde bile “tek bir küçük ve belirli bilgiyi getirme” testlerinde güçlüdür. Ancak aynı anda birçok parçayı bulması veya tüm bağlamı kapsayan mantık kurması gereken görevlerde (ör. yüzlerce düğümlü bir graf üzerinde arama yapmak) performans düşebilir.

### Günlük hayatta işe yarar örnekler

* **Sözleşme analizi (200 sayfa PDF):**
  “Tek bir PDF alacaksın. (a) Fesih maddeleri, (b) otomatik yenileme şartları ve (c) kontrol değişikliği yükümlülüklerini çıkar. Her biri için: alıntı, sayfa numarası ve bir cümlelik özet içeren 3 satırlık bir tablo hazırla. Eksikse ‘Bulunamadı’ yaz.”
* **Kod tabanı incelemesi (büyük depo):**
  “Depo ağacı + seçilmiş dosyaları kullanarak, log ayarlarını yöneten tek yetkili dosyayı bul. Dosyanın tam yolunu ve log seviyesi, hedefi ve rotasyonunu ayarlayan 3 ayarı listele. Mecbur kalmadıkça başka dosya listeleme.”
* **Araştırma taraması (20 makale):**
  “Aşağıdaki özetlerden RAG değerlendirmesiyle ilgili en iyi 5 makaleyi seç. Gerekçelerini birer cümleyle belirt. İlgisiz olanları yok say.”

💡 **İpucu:** Uzun metinden birkaç kesin bilgi çekmek çoklu mantık kurmaktan daha verimli.

---

## Bağlama Dayanımı Ayarlama

**Rehberin özü:** Bazı durumlarda modelin **sadece sağlanan metne** dayanmasını istersiniz; bazense aradaki boşlukları kapatmak için hafif genel bilgi kullanmasına izin verilir.

### Revize edilmiş, pratik talimat şablonları

* **Sadece bağlamdan cevap (kesin mod):**

  ```md
  # Mod: Sadece-Bağlam
  - Cevapları YALNIZCA <ExternalContext>…</ExternalContext> içindeki metinden çıkar.
  - Cevap desteklenmiyorsa: “Bu bilgi sağlanan metinde yok.” yaz.
  - Her bilgi için sayfa/bölüm referansı ekle.
  - Tahmin, dış bilgi veya eski yanıt kullanma.
  ```

* **Bağlam öncelikli, az genel bilgi (dengeli mod):**

  ```md
  # Mod: Bağlam-Öncelikli
  - Önceliği <ExternalContext>…</ExternalContext> içeriğine ver.
  - Basit, yaygın bilgileri (örn. ISO 8601 tarih formatı) [arka plan] olarak ekleyebilirsin.
  - Yanıtta [bağlamdan] ve [arka plan] olarak etiketle.
  - Gerekli bilgi yoksa belirt ve kaynak iste.
  ```

### Nerede işe yarar?

* **Güvenlik denetimi:** Şirket içi politika belgeleri özetlenirken *Sadece-Bağlam* kullanın; yanlış kural uydurma riskini azaltır.
* **Ürün karşılaştırması:** Teknik özellikler belgede, ama ek açıklamalar için genel bilgi gerekiyorsa *Bağlam-Öncelikli* kullanın ve ek bilgiyi \[arka plan] olarak işaretleyin.

---

## İstem (Prompt) Düzeni

**Bulgu:** Uzun bağlamda talimatları **hem başa hem sona** eklemek, yalnızca üstte veya altta olmaktan daha iyi. Tek ekleyecekseniz **üstte** olması daha etkili.

### Kullanıma hazır şablon

```md
# Talimatlar (üst)
- Rol, başarı kriterleri, yapılacaklar/yasaklar.
- Çıktı formatı + küçük bir örnek.

# Görev Özeti
- 1–3 madde ile net görev açıklaması.

# ExternalContext
<ExternalContext>
  ...uzun dokümanlar, kodlar vb...
</ExternalContext>

# Hatırlatmalar (alt)
- 2–3 kritik kuralı tekrar et (örn. sayfa referansları zorunlu).
- Çıktı şemasını tekrar belirt.

# Çıktı Şeması
{
  "answer": "...",
  "citations": [{"page": "...", "snippet": "..."}],
  "open-questions": []
}
```

### Uygulamalı örnekler

* **Toplantı notu özeti (3 saatlik kayıt):**
  Üst talimat: “Sadece aksiyon maddelerini, sahiplerini ve tarihlerle çıkar; kararları tartışmalardan ayrı yaz; zaman damgası ekle.”
  Alt hatırlatma: “En fazla 8 aksiyon; toplam 12 madde; sahip yoksa `open-questions`’a ekle.”
* **Politika karşılaştırması (3 ülke için İK rehberi):**
  Üst: “ABD/AB/İngiltere için doğum izni: hak kazanma, ücretli hafta ve ek hakları 3 sütunlu tabloya yaz.”
  Alt: “Eksik bilgiye ‘Belirtilmemiş’ yaz; parantez içinde sayfa belirt.”

---

## Tek ekranda “Uzun Bağlam” istemi (kısa ve öz)

```md
# Rol
Geniş dokümanlardan net bilgi çıkaran bir analistsin.

# Başarı Kriterleri
- Gerçekleri yalnızca <ExternalContext>’ten al; her cümleye sayfa/bölüm ekle.
- Gerekirse minimum [arka plan] bilgisi ekle, etiketle.
- Belirtilen JSON şeması dışında bir şey yazma.

# Görev
(a) Temel yükümlülükler, (b) süreler, (c) cezaları özetle.

# ExternalContext
<ExternalContext>
{{BURAYA UZUN METİNLERİ YAPIŞTIR}}
</ExternalContext>

# Çıktı Şeması
{
  "obligations": [{"text": "", "citation": ""}],
  "deadlines": [{"text": "", "citation": ""}],
  "penalties": [{"text": "", "citation": ""}],
  "open-questions": []
}

# Hatırlatmalar
- Talimatları başta ve sonda tekrar et.
- Emin olmadığın bilgiyi belirt ve `open-questions`’a ekle.
```
