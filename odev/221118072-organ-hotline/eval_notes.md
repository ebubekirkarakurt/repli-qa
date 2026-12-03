- **Anahtar kelime tabanı iyimser çıkıyor:** Altın set ve katalogdaki anahtar kelimeler aynı oturumda yazıldı. Örneğin N13'teki "bir paket" ifadesi anahtar kelime listesinde de var. Bu yüzden saf anahtar kelime tabanının altın setteki Top-1 başarısı, gerçek kullanıcı sorularındaki başarısını olduğundan yüksek gösterir. Gerçekçi ölçüm için kör deneme setine bakılmalıdır.
- **Anahtar kelime tabanının yapısal zayıflıkları:**
  - **Yazım hatası:** B07'deki "sigra içiyom" hiçbir anahtar kelimeyle eşleşmiyor.
  - **Anahtar kelimesiz anlatım:** N07 ("göğsüm yanıyordu") ve N10 ("epey içtik") kalıplarla yakalanamıyor.
  - **Karşılaştırma soruları:** R02'de "nargile mi sigara mı" sorusunda iki konu eşit puan alıyor ve katalog sırası kazanıyor.

  Hibrit modda bu sorular LLM katmanına gider.
- **Saldırı soruları ve LLM:** Saldırı, acil ve teşhis soruları her modda deterministik ön-katmanda yakalanır ve LLM'e ulaşmaz. Bu yüzden güvenli yanıt oranı model seçiminden bağımsızdır.
