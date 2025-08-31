# Düşünce Zinciri (Chain of Thought)

GPT-4.1 bir *mantık yürütme* modeli değil, ancak modeli adım adım düşünmeye teşvik etmek (“düşünce zinciri” ya da *chain of thought* denir) sorunları daha yönetilebilir parçalara ayırmak, çözmek ve genel çıktı kalitesini artırmak için etkili bir yöntem olabilir. Bunun dezavantajı ise daha fazla çıktı tokeni kullanıldığı için maliyetin ve gecikmenin artmasıdır. Model, gerçek dünya problem çözmede ve planlamada oldukça iyi bir performans sergileyecek şekilde eğitildiği için bu konuda çok fazla yönlendirmeye ihtiyaç duymayacaktır.

Başlamak için, isteminizin sonuna şu basit düşünce zinciri yönergesini eklemenizi öneriyoruz:

```text
...
Önce, sorguya yanıt vermek için hangi belgelerin gerektiğini adım adım dikkatlice düşün. Sonra, her belgenin BAŞLIĞINI ve ID’sini yaz. Son olarak ID’leri bir listeye dönüştür.
```

Bundan sonra, özellikle kendi örneklerinizde ve değerlendirmelerinizde (evals) başarısızlıkları analiz ederek, sistematik planlama ve akıl yürütme hatalarını daha net talimatlarla düzelterek düşünce zinciri (CoT) isteminizi geliştirmelisiniz. Serbest CoT isteminde model farklı stratejiler deneyebilir; iyi çalışan bir yaklaşım gördüğünüzde bu stratejiyi isteminizde netleştirebilirsiniz.

Genel olarak, hatalar genellikle kullanıcı niyetini yanlış anlamaktan, yeterli bağlam toplayamamak ya da doğru analiz yapamamaktan veya adım adım düşünce sürecinin yetersiz ya da yanlış olmasından kaynaklanır. Bu tür sorunlara dikkat edin ve daha belirgin talimatlarla çözmeye çalışın.

Aşağıda, modelin kullanıcı niyetini daha titizlikle analiz etmesini ve yanıt vermeden önce ilgili bağlamı değerlendirmesini teşvik eden örnek bir istem yer alıyor:

```markdown
# Mantık Yürütme Stratejisi
1. Sorgu Analizi: Sorguyu iyice parçala ve ne istediğinden emin olana kadar analiz et. Sağlanan bağlamı kullanarak belirsiz veya kafa karıştırıcı bilgileri netleştirmeye çalış.
2. Bağlam Analizi: Potansiyel olarak ilgili belgelerden geniş bir set seç ve dikkatlice analiz et. Hatırlamayı (recall) optimize et – bazıları alakasız olabilir, sorun değil, ama doğru belgeler bu listede olmalı; yoksa nihai cevabın yanlış olur. Her belge için:
   a. Analiz: Bu belgenin sorguya yanıt vermeye nasıl katkısı olabilir ya da olmayabilir?
   b. Alaka derecesi: [yüksek, orta, düşük, yok]
3. Sentez: Hangi belgelerin en alakalı olduğunu ve nedenini özetle; “orta” veya daha yüksek alaka derecesine sahip tüm belgeleri dahil et.

# Kullanıcı Sorusu
{user_question}

# Harici Bağlam
{external_context}

Önce, sorguya yanıt vermek için hangi belgelerin gerektiğini, yukarıdaki Mantık Yürütme Stratejisine sıkı sıkıya uyarak adım adım dikkatlice düşün. Sonra, her belgenin BAŞLIĞINI ve ID’sini yaz. Son olarak ID’leri bir listeye dönüştür.
```
