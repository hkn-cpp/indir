<p align="center"><img src="docs/icon.png" width="96" alt="İndir uygulama simgesi"></p>
<h1 align="center">İndir</h1>
<p align="center">YouTube, Instagram ve X bağlantılarını telefona indiren Android uygulaması.</p>
<p align="center"><a href="apk/Indir-1.0.0.apk"><b>APK'yı indir</b></a> (67 MB)</p>

<p align="center"><a href="docs/tanitim.mp4"><img src="docs/tanitim.gif" width="280" alt="Uygulama turu: bağlantı yapıştırma, indirilenler listesi, ayarlar ve koyu tema"></a></p>
<p align="center"><a href="docs/tanitim.mp4">Videoyu izle (MP4)</a></p>

## Özellikler

- **Paylaş menüsünden indirme:** YouTube, Instagram ya da X'te Paylaş'a dokunup İndir'i seç.
- **Yapıştır ve indir:** kopyaladığın bağlantı tek dokunuşla iner.
- **Kalite seçimi:** en iyi, 1080p, 720p, 480p ya da yalnızca ses (MP3).
- **Çoklu gönderi:** birden çok fotoğraf ya da video içeren gönderide istediklerini seç.
- **İndirilenler:** geçmiş listesi; dosyalar telefonun Filmler, Resimler ve Müzik klasörlerinde `Indir` altında durur.
- **Bildirim:** indirme arka planda sürer, bitince haber verir.
- **Güncellenen motor:** bir site çalışmayı bırakırsa yt-dlp uygulama içinden güncellenir.
- Açık ve koyu tema.

## Bilinen sorun

Uygulama içinden Instagram'a giriş yapıldığında bazı indirmeler hata veriyor. Düzeltme sonraki sürümde.

## Ekran görüntüleri

| Ana ekran | İndirilenler | Ayarlar | Koyu tema |
|---|---|---|---|
| ![Bağlantı yapıştırma ekranı](docs/ana-ekran.png) | ![İndirilenler listesi](docs/indirilenler.png) | ![Ayarlar ekranı](docs/ayarlar.png) | ![Koyu temada indirilenler](docs/indirilenler-koyu.png) |

Ekran görüntülerindeki ve videodaki kayıtlar örnektir.

## Kurulum

1. Telefonda [Indir-1.0.0.apk](apk/Indir-1.0.0.apk) dosyasını indir. Android 10 ya da üstü ve 64 bit ARM telefon gerekir.
2. Dosyayı aç. Android sorarsa bu kaynaktan yüklemeye izin ver.

Yeni sürümü eskisinin üzerine kur; kayıtların korunur.

İmza sertifikasını `apksigner verify --print-certs` ile karşılaştırabilirsin:

```
SHA-256: 450a4df0a7e9e7a5d84c54b4411776575ca6892a20c172a8321aba941dbd632d
```

## Kullanım

Yalnızca kendi içeriğini ya da indirme hakkın olan içerikleri indir. Sitelerin kullanım koşulları indirmeyi kısıtlayabilir.

## Üçüncü taraf yazılımlar

İndirme işini [youtubedl-android](https://github.com/JunkFood02/youtubedl-android) (GPL-3.0), [yt-dlp](https://github.com/yt-dlp/yt-dlp) ve [FFmpeg](https://ffmpeg.org) yapar.

---

<p align="center">
  Yapan<br>
  <a href="https://lagari.tr">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/lagari-light.png">
      <img src="docs/lagari-dark.png" width="220" alt="Lagari Design Studio">
    </picture>
  </a>
</p>
