# KOP41 v0.8.0

KOP41 sürdürülebilirlik ve atık ayrıştırma uygulaması.

## v0.8.0 – Atık türlerine özel görüntü sınıflandırma
- Genel MobileNet ImageNet sınıflandırması kaldırıldı.
- TrashNet üzerinde eğitilmiş MobileNetV2 ONNX modeli uygulamaya eklendi (`model.onnx`, yaklaşık 8.9 MB).
- Kamera ve galeri görüntüleri aynı ONNX analiz hattını kullanır.
- Modelin altı sınıfı: cardboard, glass, metal, paper, plastic, trash.
- Giriş ön işleme model yapılandırmasıyla aynı: RGB, 224×224, NCHW, ImageNet mean/std.
- Düşük güvenli tahminlerde kullanıcıya yeniden fotoğraf çekme önerilir.

## Çalıştırma
Statik dosyaları HTTPS üzerinden yayınlayın (GitHub Pages/Vercel vb.). Kamera erişimi için HTTPS gereklidir.
ONNX Runtime Web CDN üzerinden yüklenir; ilk kullanımda model dosyası indirilir. Sonraki açılışlarda service worker model dosyasını önbelleğe alabilir.

## Model ve sınırlamalar
Model TrashNet veri kümesinde altı sınıf için eğitilmiştir. Kaynak model README'sinde test kümesi için %92.88 doğruluk ve %91.30 macro F1 bildirilmiştir. Bu metrikler uygulamanın gerçek saha başarısı garantisi değildir. Özellikle karışık atıklar, ambalaj üzerindeki kir, farklı ışık ve veri kümesinde az temsil edilen nesneler hataya neden olabilir. Pil ve elektronik atıklar ayrı sınıflar değildir; bu model bunları güvenilir biçimde tanıdığını iddia etmez.

Model kaynak dosyaları ve yapılandırması kullanıcı tarafından sağlanmıştır. Ön işleme `config.json` ile uyumludur.
