# KOP41 v0.7.0

Atık fotoğraf tanıma modülünün iyileştirilmiş deneysel sürümü. Var olan uygulama özellikleri korunmuştur. Sürüm görünümü ve dışa aktarılan veri sürümü 0.7.0 olarak güncellendi; tanıma ekranındaki açıklamalar modelin genel nesne sınıflandırması ve kategori eşleştirmesi kullandığını daha açık belirtir.

## Önemli
Bu sürüm gerçek atık-özel model değildir; genel MobileNet/ImageNet tahminlerini atık kategorileriyle eşleştirir. TrashNet/RealWaste tabanlı gerçek bir sınıflandırıcı sonraki aşamada ayrı model dosyası ve testleriyle entegre edilecektir.

## GitHub + Vercel
Dosyaları GitHub repository root dizinine yükleyin. Vercel: Framework Preset `Other`, Build Command boş, Output Directory `.`. HTTPS kamera erişimi gerekir.
