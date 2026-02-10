# Sinyal Tespit Kuralları

Bu doküman, konuşmadan keyword sinyali çıkarma ve profil ağırlıklarını güncelleme kurallarını tanımlar.

## 1) Sinyal Güç Seviyeleri

| Seviye | Sayısal Değer | Tanım |
|--------|----------------|------|
| `strong` | `0.30` | Açık, net, örnekli ve tutarlı ifade |
| `medium` | `0.15` | Dolaylı ama anlamlı işaret |
| `weak` | `0.05` | Belirsiz, tekil veya varsayımsal ifade |

## 2) Dil Kalıpları

| Kalıp | Tipik Güç | Örnek |
|-------|-----------|-------|
| "Her zaman", "Asla", "Kesinlikle" | strong | "Her zaman planlı giderim." |
| "Genelde", "Çoğunlukla" | medium | "Genelde tartışmadan uzak dururum." |
| "Bazen", "Duruma göre", "Belki" | weak | "Bazen spontane olabiliyorum." |

Not: Tek başına dil kalıbı yeterli değildir; bağlam ve davranış içeriği de aranır.

## 3) Sinyal Üretim Kuralları

Bir ifadeden sinyal üretmek için:

1. Topic eşleşmesi bulunmalı.
2. Keyword eşleşmesi bulunmalı.
3. Bağlam cümlesi saklanmalı (`context`).
4. Sinyal kaydı `Signal` şemasına yazılmalı (`profile_schema.md`).

## 4) Tutarlılık Çarpanı

Aynı topic-keyword eşleşmesi kısa sürede tekrar ediyorsa:

```text
if repeated_consistent_signals >= 3:
  effective_signal_value *= 1.5
  confidence_bonus += 0.10
```

## 5) Çelişki Yönetimi

Aynı topic altında zıt keyword sinyalleri oluşursa:

```text
if conflict_detected:
  dominant_keyword_confidence *= 0.90
  challenger_keyword_confidence *= 0.80
  topic.conflict_flag = true
```

Çelişki çözülene kadar topic "doğrulama önceliği"ne alınır.

## 6) Ağırlık Güncelleme Algoritması

```python
def update_keyword(keyword, signal, learning_rate=0.10):
    strength_map = {"strong": 0.30, "medium": 0.15, "weak": 0.05}
    signal_value = strength_map[signal.strength]

    # Exponential moving update
    keyword.weight = keyword.weight * (1 - learning_rate) + signal_value * learning_rate

    # Confidence artışı, sinyal gücüyle orantılı
    confidence_delta = {"strong": 0.08, "medium": 0.05, "weak": 0.02}[signal.strength]
    keyword.confidence = min(1.0, keyword.confidence + confidence_delta)

    keyword.signal_count += 1
```

Ardından topic içindeki tüm keyword ağırlıkları normalize edilir:

```python
def normalize_topic(topic):
    total = sum(k.weight for k in topic.keywords.values())
    if total <= 0:
        return
    for keyword in topic.keywords.values():
        keyword.weight = keyword.weight / total
```

## 7) Güvenilirlik Eşikleri

```text
if confidence < 0.30:
  "Belirsiz - daha fazla veri gerekli"
elif 0.30 <= confidence <= 0.60:
  "Olası - matchmaking'de düşük etki"
else:
  "Güvenilir - matchmaking'de kullanılabilir"
```

## 8) Minimum Veri Kriterleri

| Kalite Seviyesi | Kriter |
|-----------------|--------|
| Düşük | Her topic'te en az 1 sinyal |
| Orta | Her topic'te en az 3 sinyal, güçlü oran >= %50 |
| Yüksek | Her topic'te en az 5 sinyal, güçlü oran >= %70, çelişki <= 2 |

## 9) Bağlam Ağırlıkları

| Bağlam | Topic Etkisi |
|--------|--------------|
| Geçmiş ilişki anlatımı | Bağlanma, çatışma, yakınlık topic'lerini güçlendir |
| İş/okul stresi | Stres/kriz ve gelecek yönelimi topic'lerini güçlendir |
| Aile örnekleri | Aile dinamikleri ve değerler topic'lerini güçlendir |
| Sosyal etkinlik anlatımı | Temel enerji, ilgi alanları, sosyal faktörleri güçlendir |

## 10) Veri Temizleme Notu

Sinyal kalitesini düşüren örnekler:

1. Alıntı/copy içerikler
2. Şaka/sarkazm olup bağlamı doğrulanmamış ifadeler
3. Konu dışı yanıtlar

Bu durumda sinyal `weak` seviyesine düşürülür veya atılır.
