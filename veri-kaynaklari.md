# Kullanılan Veri Kaynakları

**Son güncelleme:** 16 Kasım 2026

Kolay Finans'ta gösterilen fiyatlar aşağıdaki herkese açık kaynaklardan alınır. Fiyatlar bilgilendirme amaçlıdır; banka, döviz bürosu veya kuyumcu fiyatlarından farklı olabilir ve **yatırım tavsiyesi değildir.**

## Güncel fiyatlar

- **Hesaplı Altın API** (hesaplialtin.com): Türkiye piyasası döviz, altın ve gümüş alış/satış fiyatları. Ana kaynaktır.
- **currency-api-tr** (jsDelivr / GitHub üzerinden): Ana kaynağa ulaşılamadığında kullanılan yedek döviz ve altın verisi.

## Grafik (fiyat geçmişi) verileri

- **Hesaplı Altın API**: Ürünlerin kaydedilmiş satış fiyatı geçmişi.
- **Frankfurter** (frankfurter.dev): Avrupa Merkez Bankası kaynaklı günlük referans döviz kurları.
- **XAUS** (xaus.com): Uluslararası altın ve gümüş spot fiyat geçmişi; Türk lirası karşılığı kur ile hesaplanır.
- **Cihazda kaydedilen fiyatlar**: Diğer kaynaklar yanıt vermezse, uygulama açıkken telefonunuzda kaydedilen fiyatlar kullanılır.

## Grafik veri sıklığı

- **1 Gün:** Son 24 saat, her saatte 4 veri (15 dakikada bir)
- **1 Hafta:** Son 7 gün, 2 saatte bir veri
- **1 Ay:** Son 30 gün, 6 saatte bir veri
- **1 Yıl:** Son 12 ay, her Pazartesi ve Cuma gününün verisi

Her zaman diliminde kaynaktaki gerçek değer gösterilir; uygulama ara değer uydurmaz. Kaynak daha seyrek veri veriyorsa (örneğin günde bir kez yayınlanan referans kurlar) grafikte o kadar nokta görünür.

## Hesaplanan değerler

- **Kilogram altın**, gram altın fiyatının 1.000 katı olarak hesaplanan teorik bir değerdir.
- **Çeyrek, yarım, tam ve Ata/Cumhuriyet altını** gibi sarrafiye ürünlerinde, kaynak doğrudan fiyat vermiyorsa Darphane standart ağırlıkları üzerinden tahmini değer hesaplanır ve uygulamada "Tahmini" olarak işaretlenir.
- **Cüzdan değeri**, kaynağın alış (bozdurma) fiyatı üzerinden hesaplanır.

## Güncelleme sıklığı

Uygulama açıkken fiyatlar düzenli aralıklarla otomatik yenilenir. Ekranı aşağı çekerek veya yenile düğmesine basarak istediğiniz an güncelleyebilirsiniz. Kaynaklarda yaşanan gecikme veya kesintilerde son bilinen fiyat gösterilir ve bu durum ekranda belirtilir.
