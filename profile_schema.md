# Profil Şeması

Bu doküman, AI matchmaking için kullanılan kullanıcı profilinin kanonik veri modelidir.

## 1) Veri Modeli

```text
UserProfile {
  schema_version: string
  user_id: string
  created_at: timestamp
  last_updated: timestamp

  profile_score: float (0.0 - 1.0)
  profile_stage: string
  profile_ready: boolean

  covered_topics: integer
  total_topics: integer (sabit: 16)
  quality_flags: string[]

  topics: {
    [topic_id]: TopicProfile
  }
}

TopicProfile {
  topic_id: string
  topic_name: string
  coverage: float (0.0 - 1.0)
  signal_count: integer
  conflict_flag: boolean
  last_updated: timestamp

  keywords: {
    [keyword_id]: KeywordWeight
  }
}

KeywordWeight {
  keyword_id: string
  keyword_name: string
  weight: float (0.0 - 1.0)
  confidence: float (0.0 - 1.0)
  signal_count: integer
  last_updated: timestamp
  signals: Signal[]
}

Signal {
  signal_id: string
  source: "conversation" | "behavior" | "scenario"
  strength: "strong" | "medium" | "weak"
  timestamp: timestamp
  context: string
  topic_id: string
  keyword_id: string
}
```

## 2) Zorunlu Kurallar

### 2.1 Topic Kimlikleri (Sabit)

`01_temel_enerji`, `02_ilgi_alanlari`, `03_duygusal_yapi`, `04_baglanma`, `05_degerler`, `06_stres_kriz`, `07_gelecek_yonelimi`, `08_iletisim_tarzi`, `09_catisma_yonetimi`, `10_flort_dinamigi`, `11_sosyal_faktorler`, `12_bilissel_faktorler`, `13_kulturel_faktorler`, `14_cinsellik_yakinlik`, `15_finansal_tutum`, `16_aile_dinamikleri`

### 2.2 Ağırlık Normalizasyonu

Her topic için:

```text
SUM(keywords[*].weight) = 1.0
```

- Topic'te hiç keyword yoksa toplam `0.0` olabilir.
- Matchmaking'e aktarım öncesi aktif topic'lerde toplam mutlaka `1.0` olmalıdır.

### 2.3 Confidence Sınırları

```text
0.0 <= confidence <= 1.0
```

Confidence güncellemesinde sinyal gücü, tekrar ve tutarlılık dikkate alınır (`signal_detection.md`).

### 2.4 Profile Score

```text
profile_score = (covered_topics / total_topics) * 0.8 + average_coverage * 0.2
```

- `covered_topics`: en az bir geçerli sinyal taşıyan topic sayısı
- `average_coverage`: 16 topic için coverage ortalaması

### 2.5 Profil Aşaması (`profile_stage`)

İzinli değerler:

- `init`
- `discovery`
- `deepening`
- `verification`
- `stabilization`
- `handoff`

## 3) Kalite Bayrakları (`quality_flags`)

Önerilen bayraklar:

- `LOW_COVERAGE`: `profile_score < 0.35`
- `HIGH_CONTRADICTION`: `conflict_flag = true` olan topic sayısı > 3
- `STALE_PROFILE`: `last_updated` 30 günden eski
- `SENSITIVE_GAP`: topic 14/15/16 coverage < 0.20

## 4) Matchmaking İçin Minimum Çıkış Şartı

```text
profile_ready = (
  profile_score >= 0.60
  AND covered_topics >= 14
  AND critical_topic_confidence_avg >= 0.60
  AND unresolved_conflicts <= 2
)
```

Kritik topic seti: `04_baglanma`, `05_degerler`, `08_iletisim_tarzi`, `09_catisma_yonetimi`, `14_cinsellik_yakinlik`, `16_aile_dinamikleri`

## 5) Örnek Profil (Kısaltılmış)

```json
{
  "schema_version": "1.0.0",
  "user_id": "user_12345",
  "created_at": "2026-02-06T09:00:00Z",
  "last_updated": "2026-02-06T10:32:00Z",
  "profile_score": 0.67,
  "profile_stage": "verification",
  "profile_ready": false,
  "covered_topics": 12,
  "total_topics": 16,
  "quality_flags": [],
  "topics": {
    "06_stres_kriz": {
      "topic_id": "06_stres_kriz",
      "topic_name": "Stres, Kriz & Savunma",
      "coverage": 0.74,
      "signal_count": 6,
      "conflict_flag": false,
      "last_updated": "2026-02-06T10:30:00Z",
      "keywords": {
        "kontrolcu": {
          "keyword_id": "kontrolcu",
          "keyword_name": "Kontrolcü",
          "weight": 0.40,
          "confidence": 0.79,
          "signal_count": 3,
          "last_updated": "2026-02-06T10:30:00Z",
          "signals": [
            {
              "signal_id": "sig_001",
              "source": "conversation",
              "strength": "strong",
              "timestamp": "2026-02-06T10:28:00Z",
              "context": "Stresli olduğumda her detayı kontrol etmek isterim.",
              "topic_id": "06_stres_kriz",
              "keyword_id": "kontrolcu"
            }
          ]
        },
        "dayanikli": {
          "keyword_id": "dayanikli",
          "keyword_name": "Dayanıklı",
          "weight": 0.35,
          "confidence": 0.66,
          "signal_count": 2,
          "last_updated": "2026-02-06T10:29:00Z",
          "signals": []
        },
        "problem_cozucu": {
          "keyword_id": "problem_cozucu",
          "keyword_name": "Problem Çözücü",
          "weight": 0.25,
          "confidence": 0.61,
          "signal_count": 1,
          "last_updated": "2026-02-06T10:31:00Z",
          "signals": []
        }
      }
    }
  }
}
```

## 6) Uygulama Notu

- Şema değişikliklerinde `schema_version` artırılmalı.
- Yeni alanlar eklendiğinde geriye dönük uyumluluk için varsayılan değer belirtilmeli.
