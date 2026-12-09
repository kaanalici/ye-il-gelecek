
Programı başlat: https://kaanalici.github.io/ye-il-gelecek/ 


# ♻️ Yeşil Gelecek — MediaPipe Nesne Tanıma Oyunu

Telefon kamerasındaki **gerçek nesneleri MediaPipe ile tanıyıp etraflarını çizen** ve nesne **yeşil alana** getirildiğinde **her nesne için +10 puan** veren tek dosyalık kamera oyunu.

## Nasıl çalışır?

1. **Kamerayı Aç ve Başla**'ya dokun, kamera iznini ver.
2. MediaPipe **Object Detector** (EfficientDet-Lite0) modeli kameradaki nesneleri tanır.
3. Tanınan her nesnenin etrafına canlı bir çerçeve, köşe işaretleri ve Türkçe etiket çizilir (ör. `Şişe +10`).
4. Telefonu çevirerek nesneyi ekranın altındaki **yeşil atık alanına** getir.
5. Nesne yeşil alanda **0,9 saniye** kalırsa içeride ilerleme çubuğu dolar ve **+10 puan** kazanılır. Aynı nesne alanda tutulmaya devam ederse tekrar puan verilmez; nesne alandan çıkıp yeniden girdiğinde tekrar puanlanır.
6. Tur **90 saniye** sürer. Süre sonunda puan, toplanan nesne sayısı ve en iyi skor gösterilir.

> Not: `person` (insan) sınıfı, kendi yüzünüz/gövdeniz puan toplamasın diye oyun dışında bırakılmıştır. Diğer COCO nesneleri puan kazandırır.

## Çalıştırma

### Bilgisayarda
```bash
cd "C:\Users\A L I\Desktop\geliştirici araçları\tübitak"
python -m http.server 8080
```
Ardından `http://localhost:8080` adresini aç. Kamera yoksa hata ekranı görünür; oyun gerçek kamera gerektirir.

### Telefonda (kamera için önemli)
Tarayıcılar kameraya yalnızca **HTTPS** veya **localhost** üzerinden izin verir.

- **En kolay:** `index.html` dosyasını Netlify Drop, GitHub Pages veya Cloudflare Pages gibi bir servise yükle ve HTTPS adresini telefonda aç.
- **Yerel ağ:** `python -m http.server 8080` çalıştırıp bilgisayarın IP'siyle açabilirsin; ancak HTTP olduğu için kamera engellenebilir.
- **Tünel:** `npx localtunnel --port 8080` veya `ngrok http 8080` ile HTTPS adresi üret.

## Teknik detaylar

- Tek dosya: `index.html` (HTML + CSS + JS).
- **MediaPipe Tasks Vision 0.10.14** CDN'den dinamik olarak yüklenir.
- Model: `efficientdet_lite0` (float16, ~7 MB), ilk açılışta indirilir ve tarayıcı önbelleğine alınır.
- Çıkarım GPU ile yapılır; GPU başarısız olursa otomatik olarak CPU'ya geçer.
- Görüntü hiçbir sunucuya gönderilmez; tanıma tamamen cihaz üzerinde çalışır.
- Kamera görüntüsü `object-fit: cover` ile gösterildiği için tespit kutuları ekran koordinatlarına yeniden eşlenir.
- Nesneler ardışık karelerde IoU tabanlı basit bir takipçiyle eşleştirilir; böylece aynı nesne alanda tutulurken tekrar tekrar puanlanmaz.
- Süre, puan ve bekleme süresi dosyanın başındaki sabitlerden değiştirilebilir:
  ```js
  const DURATION = 90;
  const POINTS_PER_OBJECT = 10;
  const HOLD_TIME = 0.9; // saniye
  ```

## Ayarlar / özelleştirme

- Yeşil alanın boyutu ve konumu: CSS'teki `#zone` kuralı.
- Puan verilecek sınıflar: `TR` tablosu ve `EXCLUDE` kümesi.
- Tur süresi: `DURATION`.
- Yeşil alanda bekleme süresi: `HOLD_TIME`.

## Güvenlik

- Cam, kesici, batıcı veya hijyen riski olan atıklara **elle dokunma**.
- Gerçek çöp toplarken **eldiven** kullan, sonrasında ellerini yıka.
- Küçük çocuklar oyunu bir yetişkinle oynasın.

## Test edilenler

- Sayfa hatasız yükleniyor (konsol temiz).
- MediaPipe ObjectDetector WebGL/GPU arka ucuyla modeli yükleyip çıkarım yapıyor.
- Kamera izni yoksa anlaşılır hata ekranı ve "Tekrar Dene" akışı çalışıyor.
- Sahte kamera akışı (canvas) ile uçtan uca test: nesne algılama → çerçeve çizimi → yeşil alanda bekleme → +10 puan.


KAAN ALICI
