# KOP41 v0.4.0

KOP41 atık farkındalık uygulaması – HTML/CSS/JS PWA.

## v0.4.0
- Fotoğraf çekildiğinde veya galeriden görsel seçildiğinde MobileNet (TensorFlow.js) tarayıcıda görüntü sınıflandırması yapar.
- Nesne etiketi atık kategorisine eşlenir ve resmi Sıfır Atık kaynakları temelindeki rehber önerisi gösterilir.
- Kullanıcı öneriyi kontrol edip kategori seçimini değiştirebilir.
- Model ilk kullanımda CDN üzerinden yüklenir; internet gerekir. Model nesnenin malzemesini kesin olarak belirleyemediğinden sonuçlar öneridir, doğrulama gerektirir.
- Kamera kullanımı HTTPS veya localhost gerektirir.
- Önceki puan, harita, rapor, görev, JSON dışa aktarma ve PWA özellikleri korunmuştur.

## GitHub / Vercel
Dosyaları repo köküne yükleyin ve önceki sürümün üzerine yazın. Vercel: Framework Preset Other, Build Command boş, Output Directory `.`.

## Sınırlamalar
Görsel sınıflandırma genel nesne tanıma modelidir, özel atık modeli değildir; hatalı eşleme olabilir. Belediye sistemine bildirim göndermez.
