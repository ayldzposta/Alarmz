# Alarmz Offline

**Alarmz Offline**, herhangi bir internet bağlantısına veya harici kütüphaneye ihtiyaç duymadan tamamen tarayıcı üzerinde çalışan, tek dosyalık (`code-guncel_2.html`) bir alarm ve zamanlayıcı uygulamasıdır. Ses üretimi **Web Audio API** ile doğrudan tarayıcıda gerçekleştirilir.

## Özellikler

* **%100 Çevrimdışı (Offline) Çalışma:** Tek bir HTML dosyası içerisindedir; harici CSS, JS veya ses dosyası gerektirmez.
* **Canlı Saat ve Tarih:** Anlık saat (12s / 24s formatı desteği) ve Türkçe tarih gösterimi.
* **Hızlı Otomatik Alarmlar:** Tek tıkla `+2 dk`'dan `+75 dk`'ya kadar 16 farklı sürede hızlı alarm ekleme.
* **Seri Alarm Kurulumu:** Tek butonla **2, 5, 8, 12, 15 ve 20 dakika** sonrasına ardışık 6 alarmı aynı anda kurma.
* **Manuel Alarm Ayarlayıcı:** Saat ve dakika seçici ile istenilen saate özel alarm oluşturma (seçilen saat geçtiyse otomatik olarak ertesi güne ayarlanır).
* **Yerleşik Ses Motoru (Web Audio API):**
  * Klasik Bip (`beep`)
  * Horoz (`rooster`)
  * Yumuşak Zil (`chime`)
  * Elektronik Alarm (`electronic`)
  * Siren / Klaxon (`klaxon`)
  * Ses seviyesi ayarı ve **Test Et** butonu.
* **Çalan Alarm Kontrolleri:**
  * Belirlenen süre sonunda otomatik susma (`5 sn`, `10 sn` veya `1 dk`).
  * **2.5 dk Ertele** (Snooze) ve **Durdur** seçenekleri.
  * Tarayıcı sekme başlığında (title) canlı geri sayım ve çalma uyarısı.
* **Görünüm ve Kullanım:**
  * Açık / Koyu tema desteği.
  * Tam ekran (Fullscreen) modu.
  * Aktif alarmları listeleme, kalan süreyi takip etme ve tekil silme/iptal etme.

## Kurulum ve Kullanım

1. `code-guncel_2.html` dosyasını bilgisayarınıza kaydedin.
2. Dosyaya çift tıklayarak modern bir web tarayıcısında (Chrome, Edge, Firefox, Safari) açın.
3. Kurulum veya sunucu gerektirmez; doğrudan kullanmaya başlayabilirsiniz.

## Ayarlar ve Veri Saklama

Uygulama iki farklı tarayıcı depolama alanı kullanır:

| Depolama Türü | Anahtar (Key) | Saklanan Veriler |
| --- | --- | --- |
| `localStorage` | `Alarmz_offline_v3` | Kurulan aktif alarmlar ve manuel saat/dakika seçici değerleri (tarayıcı kapatılsa da korunur). |
| `sessionStorage` | `Alarmz_session_settings_v2` | Otomatik susma süresi, seçili alarm sesi, ses seviyesi, 12/24 saat formatı ve tema (yalnızca açık sekme/oturum süresince geçerlidir). |

> **Oturum Varsayılanı:** *Ayarlar* penceresindeki **Oturum Varsayılanı** butonu ile ses, süre, format ve tema ayarlarını tek tıkla başlangıç değerlerine (`5 sn`, `beep`, `%25`, `24s`, `Açık Tema`) döndürebilirsiniz.

## Bilinen Kısıtlamalar

* **Tarayıcı Sekmesi ve Otomatik Oynatma:** Alarmların zamanında çalabilmesi için sekmenin açık kalması gerekir. Tarayıcı güvenlik politikaları gereği ilk etkileşimden (tıklama) önce `AudioContext` askıda kalabilir.
* **Geçmiş Alarmlar:** Sayfa kapalıyken vadesi geçen alarmlar, uygulama tekrar açıldığında otomatik olarak listeden temizlenir (`targetMs > now - 1000`).
* **Aynı Anda Çalma:** Birden fazla alarm aynı saniyeye denk gelirse mevcut çalan alarm durdurulana kadar yeni bir alarm çalmayı başlatmaz.

## Dosya Yapısı

```text
.
├── code-guncel_2.html   # Tüm arayüz (HTML/CSS) ve mantık (JS/Web Audio API)
└── README.md            # Proje dokümantasyonu
```