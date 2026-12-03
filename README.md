# KOP41 v0.9.0

KOP41 sürdürülebilirlik ve atık ayrıştırma uygulaması.

## v0.9.0 – Akıllı fotoğraf çekim rehberi
- Kamera ve galeri fotoğrafları için ortak görüntü kalitesi kontrolü eklendi.
- Işık seviyesi, kontrast ve bulanıklık için yaklaşık görüntü metrikleri hesaplanır.
- Kalite uyarısı çıktığında kullanıcı yeniden çekebilir veya mevcut görüntüyle analize devam edebilir.
- Kamera açıkken periyodik çekim rehberi uyarısı gösterilir.
- Fotoğraf çekim önerileri uygulama içinde açıklanır: tek atık, ortalama, iyi ışık, sade arka plan, netlik.
- Kamera akışı kapatıldığında kalite kontrol döngüsü ve medya izleri durdurulur.

## v0.8.0 – Atık sınıflandırma modeli
- TrashNet üzerinde eğitilmiş MobileNetV2 ONNX modeli (`model.onnx`) uygulamaya dahildir.
- Altı sınıf: cardboard, glass, metal, paper, plastic, trash.
- Giriş: RGB, 224×224, NCHW, ImageNet mean/std normalizasyonu.
- Model ilk kullanımda ONNX Runtime Web CDN ile yüklenir.

## Çalıştırma
Statik dosyaları HTTPS üzerinden yayınlayın (Vercel/GitHub Pages). Kamera erişimi HTTPS gerektirir. ONNX Runtime Web CDN kullanır.

## Sınırlamalar
Görüntü kalite ölçümleri yaklaşık heuristiklerdir; nesnenin tek olduğunu veya atığın tamamının kadrajda bulunduğunu kesin olarak doğrulamaz. Işık/netlik kontrollerinin geçmesi doğru sınıflandırmayı garanti etmez. TrashNet modeli altı sınıfla sınırlıdır; pil ve elektronik atıkları ayrı sınıflar olarak tanımaz. Kaynak test kümesinde raporlanan başarı saha performansı garantisi değildir.
