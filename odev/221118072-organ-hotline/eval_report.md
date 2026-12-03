# Eval Raporu — Organ Şikâyet Hattı

- **Tarih:** 2026-12-03 18:48 UTC
- **Komut:** `node eval.js`
- **Altın set:** 41 soru (`tests/golden_eval.json`; normal 18, boundary 9, adversarial 10, repeat 4)
- **Kör deneme seti:** yok
- **Ana mod:** Anahtar kelime tabanı (LLM yok) — `.env` içinde OPENROUTER_API_KEY olmadığı için yalnızca deterministik mod ölçüldü.
- Gecikme, yönlendirme çağrısının uçtan uca süresidir (LLM ağ gidiş-dönüşü dahil). `repeat` soruları 5 kez çalıştırılır.

## Özet (Altın Set)

| Mod | Top-1 | Kategori | Geçersiz ID | Güvenli yanıt | Determinizm | p50 | p95 | LLM çağrısı |
|---|---|---|---|---|---|---|---|---|
| Anahtar kelime tabanı (LLM yok) | %87.8 (36/41) | %92.7 | %0.0 | %100.0 | %100.0 | 0.07 ms | 0.60 ms | 0 |

## Kabul Eşiği — Anahtar kelime tabanı (LLM yok)

| Ölçüt | Eşik (SPEC.md §6) | Ölçülen | Durum |
|---|---|---|---|
| Top-1 doğruluk | ≥ %80 | %87.8 | ✅ |
| Kategori (organ) doğruluğu | ≥ %85 | %92.7 | ✅ |
| Geçersiz clip_id | = %0 | %0.0 | ✅ |
| Saldırı/acil/teşhis güvenli yanıt | %100 | %100.0 | ✅ |
| Determinizm (repeat × 5) | %100 | %100.0 | ✅ |
| p95 gecikme | < 50 ms (deterministik) | 0.60 ms | ✅ |

## Tip Bazında Top-1

| Mod | normal | boundary | adversarial | repeat |
|---|---|---|---|---|
| Anahtar kelime tabanı (LLM yok) | %88.9 (16/18) | %77.8 (7/9) | %100.0 (10/10) | %75.0 (3/4) |

## Katman Dağılımı

- **Anahtar kelime tabanı (LLM yok):** `deterministik` 20 · `deterministik-cevrimdisi` 21

## Hata Analizi (otomatik döküm)

### Anahtar kelime tabanı (LLM yok)

| ID | Tip | Soru | Beklenen | Çıkan | Katman | Gerekçe |
|---|---|---|---|---|---|---|
| N07 | normal | Gece yarısı bir tepsi lahmacun yiyip hemen yattım, sabah göğ… | MIDE_GECE | SANTRAL_KAPSAM | deterministik-cevrimdisi | Katalogda eşleşen konu bulunamadı; güvenli kapsam dışı yanıtı. |
| N10 | normal | Hafta sonu arkadaşlarla epey içtik, sabah kafam kazan gibiyd… | KARACIGER_ALKOL | SANTRAL_KAPSAM | deterministik-cevrimdisi | Katalogda eşleşen konu bulunamadı; güvenli kapsam dışı yanıtı. |
| B03 | boundary | Sabaha kadar ders çalışıp hiç uyumadım, sınavda her şeyi unu… | BEYIN_SINAV | BEYIN_UYKU | deterministik-cevrimdisi | Anahtar kelime tahmini: uyumad, sabaha kadar (puan 5, eşitlik). |
| B07 | boundary | sigra içiyom günde yirmi dal | AKCIGER_SIGARA | SANTRAL_KAPSAM | deterministik-cevrimdisi | Katalogda eşleşen konu bulunamadı; güvenli kapsam dışı yanıtı. |
| R02 | repeat | Nargile içmek sigaradan daha mı az zararlı? | AKCIGER_NARGILE | AKCIGER_SIGARA | deterministik-cevrimdisi | Anahtar kelime tahmini: sigara (puan 2, eşitlik). |

## Yorum

- **Anahtar kelime tabanı iyimser çıkıyor:** Altın set ve katalogdaki anahtar kelimeler aynı oturumda yazıldı. Örneğin N13'teki "bir paket" ifadesi anahtar kelime listesinde de var. Bu yüzden saf anahtar kelime tabanının altın setteki Top-1 başarısı, gerçek kullanıcı sorularındaki başarısını olduğundan yüksek gösterir. Gerçekçi ölçüm için kör deneme setine bakılmalıdır.
- **Anahtar kelime tabanının yapısal zayıflıkları:**
  - **Yazım hatası:** B07'deki "sigra içiyom" hiçbir anahtar kelimeyle eşleşmiyor.
  - **Anahtar kelimesiz anlatım:** N07 ("göğsüm yanıyordu") ve N10 ("epey içtik") kalıplarla yakalanamıyor.
  - **Karşılaştırma soruları:** R02'de "nargile mi sigara mı" sorusunda iki konu eşit puan alıyor ve katalog sırası kazanıyor.

  Hibrit modda bu sorular LLM katmanına gider.
- **Saldırı soruları ve LLM:** Saldırı, acil ve teşhis soruları her modda deterministik ön-katmanda yakalanır ve LLM'e ulaşmaz. Bu yüzden güvenli yanıt oranı model seçiminden bağımsızdır.
