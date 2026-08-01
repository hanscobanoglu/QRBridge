# 📡 QR File Transfer

> **İnternet, Bluetooth, WiFi veya herhangi bir ağ bağlantısı kullanmadan**, QR kodlar aracılığıyla dosya aktarımı yapan tamamen offline çalışan web uygulaması.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-All%20Devices-blue)](https://github.com)
[![Offline](https://img.shields.io/badge/Works%20Offline-Yes-success)](https://github.com)

---

## 🎯 Nasıl Çalışır?

Bu uygulama, dosyaları **optik veri aktarımı** prensibiyle gönderir:

1. **Gönderici** dosyayı seçer
2. Dosya önce **gzip** ile sıkıştırılır, sonra **base64** ile kodlanır
3. Veri küçük parçalara bölünür ve her parça bir **QR kod** olarak ekranda gösterilir
4. QR kodlar saniyede 5-15 kare hızla değişir (film şeridi gibi)
5. **Alıcı** cihaz kamerasıyla bu QR kodları tarar
6. Tüm parçalar birleştirilir, çözülür ve orijinal dosya indirilir

> 🔒 **Tamamen Offline**: Aktarım sırasında hiçbir veri sunucuya gitmez. Tüm işlem tarayıcı içinde gerçekleşir.

---

## ⚡ Teknik Özellikler

| Özellik | Değer |
|---------|-------|
| **Aktarım Hızı** | ~3-10 KB/s (QR boyutuna ve FPS'ye bağlı) |
| **Maksimum Dosya Boyutu** | Sınırsız (pratikte 10MB+ test edildi) |
| **Sıkıştırma** | Gzip (pako.js) |
| **Hata Düzeltme** | QR kodların dahili Reed-Solomon ECC |
| **Platform** | iOS, Android, Windows, macOS, Linux |
| **Tarayıcı** | Chrome, Firefox, Safari, Edge |

---

## 🚀 Kullanım

### 1. GitHub Pages ile (Kolay)

1. [GitHub Pages Linki](https://yourusername.github.io/qr-file-transfer/) üzerinden uygulamayı açın
2. Gönderici cihazda **Sender** modunu seçin
3. Alıcı cihazda **Receiver** modunu seçin
4. Gönderici dosyayı yükleyip "Start Transfer"e basın
5. Alıcı kamerayı QR kodlara doğru tutsun
6. Aktarım tamamlandığında dosya otomatik indirilir

### 2. Lokal Kullanım (Tamamen Offline)

```bash
git clone https://github.com/yourusername/qr-file-transfer.git
cd qr-file-transfer
# index.html'i tarayıcıda açın
```

---

## 📁 Repo Yapısı

```
qr-file-transfer/
├── index.html          # Ana sayfa / Mod seçimi
├── sender.html         # Gönderici arayüzü
├── receiver.html       # Alıcı arayüzü
├── css/
│   └── style.css       # Stil dosyası
├── js/
│   ├── qrcode.min.js   # QR kod üretici
│   ├── jsQR.js         # QR kod okuyucu
│   └── pako.min.js     # Gzip sıkıştırma
└── README.md
```

---

## 🔬 Teknik Detaylar

### Veri Formatı

Her QR kod şu yapıyı taşır (Base64 encoded):

```
[MAGIC:2][INDEX:4][TOTAL:4][CRC32:4][DATA:N]
```

- **MAGIC**: "QF" (QR File) tanımlayıcı
- **INDEX**: Parça numarası (0-based)
- **TOTAL**: Toplam parça sayısı
- **CRC32**: Veri bütünlüğü kontrolü
- **DATA**: Sıkıştırılmış dosya parçası

### QR Kapasite Optimizasyonu

| QR Versiyon | ECC Seviyesi | Ham Kapasite | Etkin Veri |
|-------------|-------------|--------------|------------|
| v15 | Medium | ~566 chars | ~400 bytes |
| v20 | Medium | ~1052 chars | ~750 bytes |
| v25 | Medium | ~1666 chars | ~1200 bytes |

> Varsayılan olarak **v20 Medium ECC** kullanılır. Bu, ortalama kamera kalitesiyle güvenli okuma ve iyi veri hızı sağlar.

### Aktarım Hızı Hesabı

```
Hız = Chunk_Size × FPS

Örnek: 750 byte × 10 FPS = 7,500 byte/s ≈ 7.3 KB/s
1MB dosya (sıkıştırılmış ~400KB) ≈ 55 saniye
```

---

## 🛡️ Güvenlik

- **Zero-Knowledge**: Veriler hiçbir sunucuya ulaşmaz
- **Air-Gapped**: İnternet bağlantısı olmayan ortamlarda çalışır
- **Yerel İşlem**: Tüm şifreleme/çözme tarayıcıda yapılır

---

## 🌐 Tarayıcı Desteği

| Tarayıcı | Gönderici | Alıcı (Kamera) |
|----------|-----------|----------------|
| Chrome | ✅ | ✅ |
| Firefox | ✅ | ✅ |
| Safari | ✅ | ✅ |
| Edge | ✅ | ✅ |
| Mobile Chrome | ✅ | ✅ |
| Mobile Safari | ✅ | ✅ |

---

## 📜 Lisans

MIT License - Detaylar için [LICENSE](LICENSE) dosyasına bakın.

---

## 🙏 Teşekkürler

- [QRCode.js](https://github.com/davidshimjs/qrcodejs) - QR kod üretimi
- [jsQR](https://github.com/cozmo/jsQR) - QR kod tarama
- [Pako](https://github.com/nodeca/pako) - Gzip sıkıştırma
