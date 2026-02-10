# Profiling Stages

Bu doküman, sohbetten profile giden sürecin operasyonel aşamalarını tanımlar. Amaç, profilleme çıktısını öngörülebilir, ölçülebilir ve matchmaking'e hazır hale getirmektir.

## Aşama Özeti

| Aşama | `stage_id` | Amaç | Çıkış Kriteri |
|------|------------|------|---------------|
| 0. Başlatma | `init` | Yeni kullanıcı için boş profil oluşturma | `user_profile` ve 16 topic kaydı hazır |
| 1. Keşif | `discovery` | Geniş kapsama ile ilk sinyalleri toplama | En az 10 topic'te sinyal |
| 2. Derinleştirme | `deepening` | Düşük coverage topic'lerde sinyal yoğunlaştırma | Ortalama coverage >= 0.45 |
| 3. Doğrulama | `verification` | Çelişkili sinyalleri netleştirme | Kritik topic'lerde confidence >= 0.60 |
| 4. Stabilizasyon | `stabilization` | Profili aşırı dalgalanmadan koruma | Son 3 oturumda score değişimi < 0.10 |
| 5. Matchmaking Handoff | `handoff` | Eşleşme sistemine güvenli aktarım | `profile_ready = true` |

## Aşama 0: Başlatma

### Girdi
- `user_id`
- Oturum başlangıç zamanı

### İşlemler
1. `profile_schema.md` ile uyumlu boş profil yaratılır.
2. 16 topic için başlangıç `coverage = 0.0` atanır.
3. `profile_score = 0.0` olarak başlatılır.

### Çıktı
- Persist edilmiş başlangıç profil nesnesi

## Aşama 1: Keşif

### Hedef
Kullanıcıyı sorgu hissi vermeden geniş topic setinde haritalamak.

### Kurallar
1. Üst üste 2'den fazla doğrudan profil sorusu sorulmaz.
2. Her 5 mesajda en az 1 yeni topic'e doğal geçiş hedeflenir.
3. Hassas topic'ler (14, 15, 16) bu aşamada sadece yüzeysel sinyal toplar.

### Çıkış Kriteri
- En az 10 topic için `signal_count >= 1`
- Genel `profile_score >= 0.25`

## Aşama 2: Derinleştirme

### Hedef
Düşük coverage alanlarında anlamlı sinyal yoğunluğu elde etmek.

### Önceliklendirme
1. `coverage < 0.35` topic'ler
2. `confidence < 0.45` baskın keyword'ler
3. Matchmaking için kritik topic'ler: 04, 05, 08, 09, 14, 16

### Çıkış Kriteri
- Ortalama coverage >= 0.45
- Kritik 6 topic'in en az 4'ünde `confidence >= 0.50`

## Aşama 3: Doğrulama

### Hedef
Çelişkili sinyalleri netleştirip profil güvenilirliğini artırmak.

### Kurallar
1. Aynı topic içinde zıt keyword'ler için teyit sorusu üretilir.
2. Son 30 gün dışındaki zayıf sinyaller düşük etkide tutulur.
3. Yeni güçlü sinyal, eski zayıf sinyali baskılar.

### Çıkış Kriteri
- Çelişki işaretli topic sayısı <= 3
- Kritik topic'lerde `confidence >= 0.60`

## Aşama 4: Stabilizasyon

### Hedef
Profili tekil mesaj dalgalanmalarına karşı dayanıklı hale getirmek.

### Kurallar
1. Ağırlık güncellemede düşük öğrenme oranı (`learning_rate <= 0.10`) kullanılır.
2. Tek mesajdan gelen zayıf sinyal ile baskın keyword değişmez.
3. Anomali sinyalleri (aşırı uç beyanlar) ikinci teyit olmadan kalıcı yazılmaz.

### Çıkış Kriteri
- Son 3 oturumda:
  - `abs(profile_score_delta) < 0.10`
  - Kritik topic baskın keyword değişimi <= 1

## Aşama 5: Matchmaking Handoff

### Hedef
Profili eşleşme motorunun güvenle tüketebileceği duruma getirmek.

### Gerekli Alanlar
- `profile_score`
- topic bazlı `coverage`
- keyword bazlı `weight` ve `confidence`
- `last_updated`
- `quality_flags`

### Ready Kriteri

```text
profile_ready = (
  profile_score >= 0.60
  AND covered_topics >= 14
  AND critical_topic_confidence_avg >= 0.60
  AND unresolved_conflicts <= 2
)
```

## Süreç İçi İzleme Metrikleri

| Metrik | Açıklama | Hedef |
|-------|----------|-------|
| Topic Coverage Rate | Sinyal gelen topic oranı | >= %85 |
| Strong Signal Ratio | Güçlü sinyal oranı | >= %40 |
| Contradiction Count | Çelişkili topic sayısı | <= 2 |
| Confidence Mean | Keyword confidence ortalaması | >= 0.58 |
| Update Latency | Sinyalden profile yazma süresi | < 1 sn (pipeline hedefi) |

## Hata ve Geri Düşüş Yönetimi

1. Profil verisi bozuksa `profile_schema.md` validasyonundan tekrar geçirilir.
2. Ağırlık toplamı 1.0 değilse topic normalize edilmeden handoff yapılmaz.
3. Hassas topic'lerde kullanıcı direnci görülürse aşama geriye değil, topic önceliği değişimine gider.
