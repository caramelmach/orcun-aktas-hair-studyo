# Orçun Aktaş Hair Stüdyo

Körfez / Kocaeli'deki **Orçun Aktaş Hair Stüdyo** için hazırlanmış tek sayfalık tanıtım ve randevu sitesi.

> "Emek verilen her işin sonu başarıyla biter."

## Öne çıkanlar

- **Stüdyodan çekilmiş gerçek işler.** Fade kesim ve cilt bakımı videoları, kaydırınca kendiliğinden oynar.
- **Hizmetler:** Saç kesimi, sakal, saç + sakal, çocuk kesimi, damat tıraşı, özel cilt bakımı ve eve hizmet.
- **Stüdyo bölümü:** Sıcak amber ışık ve kemer aynalar. Sitenin renkleri de bu duvardan alındı.
- **Bekleme alanı ve ürünler:** PlayStation köşesi ve satıştaki saç, sakal, yüz ürünleri vitrini.
- **Google yorumları:** 4,9 puan özeti, yıldız dağılımı ve kayan yorum kartları.
- **"Bilmeniz gerekenler" bölümü:** Çalışma saatleri, randevu, ödeme (kredi kartı geçmiyor), park, eve hizmet ve adres.
- **Tek dokunuşla randevu:** WhatsApp, telefon ve Google Haritalar bağlantıları.
- **Mobil öncelikli:** Telefonda rahat okunan, hızlı açılan tek sayfa.

## Teknik

| | |
|---|---|
| Yapı | Tek dosya `index.html` (HTML + CSS + vanilla JS) |
| Bağımlılık | Yok. Sadece Google Fonts |
| Animasyon | `IntersectionObserver` ile kaydırma animasyonları, otomatik oynayan videolar |
| Medya | `media/` klasöründe optimize edilmiş MP4 ve JPG dosyaları |

```
.
├── index.html
└── media/
    ├── fade.mp4, fade-poster.jpg, fade-son.jpg
    ├── cilt.mp4, cilt-poster.jpg
    ├── studyo-1.jpg, studyo-2.jpg
    └── bekleme.jpg, playstation.jpg, urunler.jpg
```

## Yerelde çalıştırma

Derleme adımı yok. `index.html` dosyasını tarayıcıda açmanız yeterli. İsterseniz basit bir sunucuyla da açabilirsiniz:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## İşletme bilgileri

- **Adres:** Güney Mah. Eşref Bitlis Cd. No: 95D, Körfez / Kocaeli
- **Saatler:** Pazartesi–Cumartesi 09:00–21:00, pazar kapalı
- **Randevu:** 0551 149 59 94 (telefon / WhatsApp)

---

Tasarım ve geliştirme: [Kavis Studio](https://kavisstudio.tr). Fotoğraf, video ve yorumlar işletmeye aittir.
