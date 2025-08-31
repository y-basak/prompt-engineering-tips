# Ayraçlar (Delimiters)

Ayraçlar, metnin yapısını tartışmasız biçimde netleştirir; böylece model bölümleri, metaveriyi, kodu ve uzun listeleri güvenilir şekilde ayırabilir. Aşağıda önerilen formatlar ve gerçek hayatta işe yarayan örnekler var.

## 1) Markdown (önerilen varsayılan)

**Ne zaman kullanmalı:** Genel yönergeler, teknik olmayan metinler, küçük/orta boy girdiler.

**Neden işe yarar:** Başlıklar, listeler ve kod blokları sınırları çok netleştirir; ek masraf azdır.

### Örnek: müşteri e-postası sınıflandırma + yanıt taslağı

```markdown
## Rol
Bir destek temsilcisisin. Her e-postayı sınıflandır ve kısa bir yanıt taslağı çıkar.

## Kategoriler
- Faturalandırma
- Teknik
- İptal
- Diğer

## E-posta
"""
Konu: #48321 siparişim için iade
Metin: Merhaba, son siparişimde iki kez ücret alınmış. Fazla çekilen tutarın iadesini rica ederim.
"""

## Çıktı Formatı
- kategori: <Kategoriler'den biri>
- yanit: <2–3 cümle>

## Kısıtlar
- Nazik ol.
- "iki kez ücret" geçiyorsa, iade adımlarını belirt.
```

### Örnek: kod üretimi

````markdown
## Görev
EU KDV numaralarını doğrulayan bir Python fonksiyonu yaz.

## Arayüz
```python
def is_valid_vat(v: str) -> bool:
    ...
```

## Testler
- "DE123456789" -> True
- "DE123" -> False
````

---

## 2) XML

**Ne zaman kullanmalı:** Açık başlangıç/bitiş etiketleri, öznitelikler (attributes), iç içe yapı veya öğe bazlı metaveri gerekiyorsa.

### Örnek: ürün açıklaması yeniden yazma

```xml
<task objective="rewrite" tone="friendly" audience="consumers">
  <products>
    <product id="SKU-8842" locale="tr-TR">
      <title>4 Dilimli Ekmek Kızartma Makinesi</title>
      <bullets>
        <bullet>Çöz ve yeniden ısıt</bullet>
        <bullet>Çıkarılabilir kırıntı tepsisi</bullet>
      </bullets>
    </product>
    <product id="SKU-9921" locale="tr-TR">
      <title>Seramik Su Isıtıcı</title>
      <bullets>
        <bullet>2 dakikada kaynatır</bullet>
        <bullet>BPA içermez</bullet>
      </bullets>
    </product>
  </products>
  <output format="xml">
    <revisions> döndür: her ürün için id ve yeni <copy> metniyle.
  </output>
</task>
```

### Örnek: Değerlendirme

```xml
<eval>
  <item id="1" type="question_answer">
    <question>Müşteri: Kargo ne zaman gelir?</question>
    <expected_answer>"Siparişiniz 2 iş günü içinde teslim edilecektir."</expected_answer>
  </item>
  <item id="2" type="question_answer">
    <question>Müşteri: İade süresi nedir?</question>
    <expected_answer>"Ürünlerinizi teslim aldıktan sonra 30 gün içinde iade edebilirsiniz."</expected_answer>
  </item>
</eval>
```

---

## 3) JSON (kod & API bağlamları)

**Ne zaman kullanmalı:** Çıktıyı programla ayrıştıracaksanız veya doğrudan kod/SDK ile çalışıyorsanız.

**Uyarı:** Uzun metinlerde kaçış karakterleri ve tırnaklar yorucu olabilir; büyük düzyazı için Markdown/XML genelde daha rahattır.

### Örnek: arka uç için katı şema

```json
{
  "task": "extract_invoice_fields",
  "input": "Fatura #A-1023 | Acme Corp | 2025-08-21 | toplam €1.240,50 ...",
  "output_schema": {
    "invoice_number": "string",
    "vendor": "string",
    "invoice_date": "YYYY-MM-DD",
    "currency": "ISO 4217",
    "total_amount": "number"
  }
}
```

### Örnek: LLM araç çağrısı yanıtı

```json
{
  "action": "create_ticket",
  "payload": {
    "title": "Sipariş #48321 için çift çekim",
    "priority": "high",
    "customer_email": "jane@example.com",
    "category": "Billing"
  }
}
```

---

## Bağlama çok sayıda belge/dosyayı eklerken (uzun bağlam için)

Belge sınırlarını net, aranabilir ve düşük gürültülü tutan formatları tercih edin.

### A) XML korpusu (testlerde başarılı)

#### Örnek: Hukuki madde bulma

```xml
<corpus>
  <doc id="L-001" title="Gizlilik Sözleşmesi (NDA)" type="legal" jurisdiction="TR">
    <content>Alıcı, Gizli Bilgileri 3 yıl boyunca ifşa etmeyecektir...</content>
  </doc>
  <doc id="L-002" title="MSA v3.2" type="legal" jurisdiction="EU">
    <content>Sorumluluk sınırı, önceki 12 ayda ödenen ücretleri aşamaz...</content>
  </doc>
</corpus>
```

#### Sorgu talimatı örneği

```xml
<request>
  <goal>Yazılım kusurları için sorumluluk üst sınırlarını bul.</goal>
  <return>doc id, başlık ve maddenin tam metni.</return>
</request>
```

### B) “ID | TITLE | CONTENT” satır formatı (hafif & etkili)

#### Örnek: toplantı notlarında arama

```text
ID: 2025-07-14-ENG | TITLE: Backend Planlama | CONTENT: Postgres 16'ya geçiş; kademeli yayılım Q4; sahip: Priya
ID: 2025-07-21-ENG | TITLE: P1 Olay Sonrası | CONTENT: cache stampede; çözüm: anahtar-bazlı mutex; SLO güncellemesi
ID: 2025-08-05-PM  | TITLE: Q3 Yol Haritası | CONTENT: kullanıma göre fiyatlama; beta 20 Ağu; GA 30 Eyl
```

#### Getirme talimatı örneği

```text
"usage-based billing" geçen satırları bul. Tüm satırı döndür ve riskleri 2 maddeyle özetle.
```

### C) Büyük korpuslar için JSON (testlerde zayıf)

JSON kullanmak zorundaysanız (ör. bir ayrıştırıcıya boru hattı yapıyorsanız), agresif parçalara bölün ve dev dizilerden kaçının.

#### Gerçekçi (ama önerilmeyen) örnek

```json
[
  {
    "id": "RFP-101",
    "title": "Belediye Wi-Fi İhale Şartnamesi",
    "content": "120 saha; %99,9 erişilebilirlik; AES-256; SLA kredileri..."
  },
  {
    "id": "RFP-102",
    "title": "İlçe Fiber Ring",
    "content": "Ring topoloji; çift giriş; 72 lif; MTTR < 4s; çok kiracılı..."
  }
]
```

**Daha iyi alternatif:** Yukarıdaki **satır formatı** veya **XML korpusu**nu kullanın; JSON’un boyut/kaçış yükünden kaçınmış olursunuz.

---

## Doğru ayraç nasıl seçilir? (hızlı kurallar)

* **Markdown ile başlayın** (yönergeler/spesifikasyonlar); kod parçaları için çitli blok ekleyin.
* **XML kullanın** öğe düzeyinde metaveri, iç içe yapı veya kesin bölüm sınırları gerekiyorsa.
* **JSON’u** yalnızca bir program çıktılarını ayrıştıracaksa tercih edin.
* **Uzun korpuslar** için **XML korpusu** veya **ID | TITLE | CONTENT** satır formatını seçin.

---

## Kopyala-yapıştır hazır şablonlar

### Markdown şablonu (genel işler)

```markdown
## Rol
## Görev
## Girdi
"""
<metni buraya yapıştır>
"""
## Kısıtlar
- …
## Çıktı Formatı
- alan1: …
- alan2: …
```

### XML şablonu (toplu öğeler)

```xml
<task>
  <items>
    <item id="..."><text>...</text></item>
  </items>
  <requirements>
    <length max_tokens="120"/>
    <style tone="neutral"/>
  </requirements>
</task>
```

### JSON şablonu (katı şema)

```json
{
  "task": "…",
  "input": "…",
  "output": {
    "field1": "",
    "field2": ""
  }
}
```
