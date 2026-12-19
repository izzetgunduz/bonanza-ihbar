# Bonanza · İhbar sınıflandırma modeli

Bonanza’nın ihbar modülü için Türkçe metinleri konularına göre sınıflandıran modeli eğittim ve Java sunucusuna bağladım. Modelin görevi, vatandaşın kendi cümleleriyle anlattığı soruna uygun bir kategori önermek.

![Temsili ihbar örneği. “Sokağımızdaki iki lamba dün geceden beri yanmıyor.” ifadesi için önerilen kategori Aydınlatma.](ihbar-ornegi.svg)

## Modeli nasıl eğittim?

“Sokak lambası yanmıyor” ve “Akşam olunca burası zifiri karanlık” aynı sorunu farklı sözcüklerle anlatabilir. İki tür ipucunu birlikte kullandım.

- **Yazım ve sözcükler** — Karakter ve kelime dizilerini TF-IDF ile sayısal özelliklere dönüştürdüm. Böylece “yanmıyor” ile “yanmıyo” gibi yazımların ortak parçaları da hesaba katılıyor.
- **Cümlenin anlamı** — Çok dilli E5 modeliyle her ihbarı bir cümle vektörüne dönüştürdüm. Bu vektörler, ortak sözcük sayısı az olan ifadelerin anlam benzerliğini yakalamaya yardımcı oluyor.

Her iki özellik grubu için Python ve scikit-learn ile ayrı birer lojistik regresyon sınıflandırıcısı eğittim. İki sınıflandırıcının kategori tahminlerini birleştirdim.

## Sunucu bağlantısı

Java ve Spring tabanlı sunucuyu, modeli çalıştıran FastAPI servisine bağladım. Sunucu bir ihbar aldığında metni servise gönderiyor. Servis, kategori önerisini ve güven skorunu sunucuya iletiyor. Böylece uygulama, ihbarı değerlendirirken modelin önerisini kullanabiliyor.

---

*İzzet Gündüz · Bu tanıtımdaki ihbar örnekleri kurgusaldır. Projenin kaynak kodu, eğitim verileri ve model dosyaları paylaşılmamıştır.*
