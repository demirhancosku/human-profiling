# Human Profiling System

AI matchmaking için kullanıcı profilleme bilgisini tek merkezde toplayan dokümantasyon deposu.

## Amaç

Bu repo, sohbetten çıkarılan sinyalleri standart bir profile dönüştürmek ve bu profili matchmaking motorunun güvenilir veri kaynağı yapmak için kullanılır.

## Tekil Kaynak Sırası

Çakışma durumunda aşağıdaki öncelik sırası geçerlidir:

1. `profile_schema.md` - veri modeli, alanlar ve zorunlu kurallar
2. `signal_detection.md` - sinyal çıkarımı ve ağırlık güncelleme mantığı
3. `conversation_strategy.md` - sohbet akışı ve soru seçim stratejisi
4. `profiling_stages.md` - uçtan uca operasyon aşamaları
5. `profiling_structure.md` - insan/LLM gözden geçirme şablonu
6. `topics/**/_overview.md` ve `topics/**/keywords/*.md` - konu/etiket içeriği
7. `profiling_lambda_process.md` - profiling lambda işlem akışı (uygulama taslağı)

## Dizin Yapısı

```text
human-profiling/
├── README.md                    # Bu dosya
├── profile_schema.md            # Kanonik profil veri yapısı
├── signal_detection.md          # Sinyal çıkarım ve güncelleme kuralları
├── conversation_strategy.md     # Sohbet akışı ve soru stratejisi
├── profiling_stages.md          # Profil üretim yaşam döngüsü
├── profiling_structure.md       # 16 boyutlu değerlendirme şablonu
├── profiling_lambda_process.md  # Profiling lambda süreç taslağı
└── topics/                      # Konu bazlı domain tanımları
    ├── 01_temel_enerji/
    ├── 02_ilgi_alanlari/
    ├── ...
    └── 16_aile_dinamikleri/
```

## Ana Kavramlar

| Kavram | Açıklama |
|--------|----------|
| `Profile Score` | 0.0-1.0 arasında genel kapsama ve kalite skoru |
| `Coverage` | Topic bazında veri doluluğu seviyesi |
| `Keyword Weight` | Topic içindeki keyword ağırlığı (toplam 1.0) |
| `Confidence` | Keyword çıkarım güveni (0.0-1.0) |

## Profile Score Formülü

Bu repo genelinde tek geçerli formül:

```text
profile_score = (covered_topics / total_topics) * 0.8 + average_coverage * 0.2
```

- `covered_topics`: en az 1 geçerli sinyali olan topic sayısı
- `total_topics`: 16
- `average_coverage`: 16 topic coverage ortalaması

## Operasyon Akışı (Özet)

1. Sohbetten sinyal topla (`conversation_strategy.md`)
2. Sinyali keyword seviyesine çevir (`signal_detection.md`)
3. Topic ağırlıklarını normalize et (`profile_schema.md`)
4. Aşama geçiş kriterlerini kontrol et (`profiling_stages.md`)
5. Nihai profil çıktısını şablonla doğrula (`profiling_structure.md`)

## 16 Profil Boyutu

1. Temel Enerji & Sosyal Yapı
2. İlgi Alanları & Yaşam Tarzı
3. Duygusal Yapı & İfade
4. Bağlanma & İlişki Tutumu
5. Değerler & İçsel Pusula
6. Stres, Kriz & Savunma
7. Gelecek Yönelimi
8. İletişim Tarzı
9. Çatışma Yönetimi
10. Flört Dinamiği
11. Sosyal Faktörler
12. Bilişsel Faktörler
13. Kültürel Faktörler
14. Cinsellik & Yakınlık
15. Finansal Tutum
16. Aile Dinamikleri

## Bakım Notu

- Yeni topic eklenirse `topics/NN_topic_slug/` formatı korunmalı.
- Root dokümanları güncellerken bu dosyadaki "Tekil Kaynak Sırası" korunmalı.
- Terminoloji standartları: `Profile Score`, `Coverage`, `Confidence`, `Anahtar Kelimeler`.
