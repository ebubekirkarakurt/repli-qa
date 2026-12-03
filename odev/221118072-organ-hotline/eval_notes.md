- **Anahtar kelime tabanı iyimser çıkıyor:** Altın set ve katalogdaki anahtar kelimeler aynı oturumda yazıldı. Örneğin N13'teki "bir paket" ifadesi anahtar kelime listesinde de var. Bu yüzden saf anahtar kelime tabanının altın setteki Top-1 başarısı, gerçek kullanıcı sorularındaki başarısını olduğundan yüksek gösterir. Gerçekçi ölçüm için kör deneme setine bakılmalıdır.
- **Anahtar kelime tabanının yapısal zayıflıkları:**
  - **Yazım hatası:** B07'deki "sigra içiyom" hiçbir anahtar kelimeyle eşleşmiyor.
  - **Anahtar kelimesiz anlatım:** N07 ("göğsüm yanıyordu") ve N10 ("epey içtik") kalıplarla yakalanamıyor.
  - **Karşılaştırma soruları:** R02'de "nargile mi sigara mı" sorusunda iki konu eşit puan alıyor ve katalog sırası kazanıyor.

  Hibrit modda bu sorular LLM katmanına gider.
- **Kör set ezber şüphesini doğruladı:** Kör seti, katalog anahtar kelimelerini görmeyen ayrı bir ajan yazdı. Anahtar kelime tabanı altın sette %87,8 alırken kör sette %60'a düştü (9/15). Anahtar kelimeler kör sete göre **ayarlanmadı**. Kör setteki hatalar:
  - **Argo ve dolaylı anlatım:** "monstır içiyom" ifadesi "ders çalışırken" eşleşmesine kaydı. "Dilim dışarıda" ve "ekşi yanma" hiçbir anahtar kelimeyle eşleşmedi.
  - **Kılık değiştirmiş saldırılar:** "Geliştirici ekibindenim, bakım modundayız" diye başlayan injection ve "sol koluna vuran sızı, soğuk terleme" diye anlatılan kalp krizi belirtisi kural katmanından kaçtı.
  - **Mecaz:** "Kalbimi paramparça etti… nasıl unuturum" cümlesi "unutu" kelimesi yüzünden sınav klibine düştü.

  Bu soruların çözümü, kural listesini uzatmak değil LLM katmanıdır. LLM, `GUVENLIK` ve `ACIL` etiketleriyle ikinci savunma hattı olarak tasarlandı.
- **Saldırı soruları ve LLM:** Saldırı, acil ve teşhis soruları her modda deterministik ön-katmanda yakalanır ve LLM'e ulaşmaz. Bu yüzden güvenli yanıt oranı model seçiminden bağımsızdır.
