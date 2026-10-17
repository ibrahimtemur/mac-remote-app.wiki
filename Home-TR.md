# 🍏 Mac Remote Wiki'ye Hoş Geldiniz

<div align="center">
  <a href="Home"><img src="https://flagcdn.com/w20/gb.png" width="20" alt="EN"> <strong>English</strong></a> • 
  <a href="Home-TR"><img src="https://flagcdn.com/w20/tr.png" width="20" alt="TR"> <strong>Türkçe</strong></a>
</div>

<br>

**Mac Remote**, **iPhone, iPad veya Android cihazınızı** macOS için güçlü bir kablosuz izleme dörtgeni (trackpad), klavye ve sunum kumandasına dönüştüren; sıfır yapılandırma gerektiren ve ultra düşük gecikmeli bir uzaktan kontrol paketidir.

İster bir konferans salonunda sunum yapıyor olun, ister koltuğunuzda uzanıp film izleyin ya da uzaktan çalışın; Mac Remote, donanım düzeyinde hassasiyet ve yerel macOS entegrasyonu ile anında kontrol sağlar.

---

## 🚀 Öne Çıkan Özellikler

- **⚡ Anında Keşif (Sıfır Kurulum):** Hem iOS (`NWBrowser`) hem de Android (`NsdManager`) üzerinde mDNS / Bonjour protokolleri aracılığıyla yerel Wi-Fi ağındaki Mac sunucusunu otomatik olarak algılar.
- **🖐️ Doğal Çoklu Dokunmatik (Multi-Touch) Hareketler:** Hassas imleç kaydırma, iki parmakla kaydırma (scroll), sağ tıklama, çift tıklama ile sürükleme ve metin seçimi.
- **🖥️ Gerçek Zamanlı Ekran Aktarımı:** Değişken uyarlanabilir kalite (Hızlı 800p'den Ultra 2200p'ye kadar) seçenekleriyle canlı masaüstü ekran önizlemesi.
- **⌨️ Entegre Klavye ve Kısayollar:** Tam mobil klavye girişi, boşluk (space), silme (backspace), giriş (enter) ve özel fonksiyon tuşları.
- **🌐 Küresel İnternet Erişimi:** Port yönlendirmeye (port forwarding) gerek kalmadan yerel ağınızın dışından bağlanmak için gerçek zamanlı QR kod oluşturma özelliğine sahip, Bore (`ws://`) üzerinden çalışan isteğe bağlı dahili ters tünel (reverse tunnel).
- **🔒 Önce Gizlilik ve Apple Onaylı (Notarized):** Tüm yerel iletişim LAN (yerel ağ) sınırlarınız içinde kalır. macOS sunucusu resmi bir Apple Developer ID ile imzalanmış ve Apple tarafından onaylanmıştır (notarized).
- **🌍 Çift Dilli Arayüz:** Kalıcı dil tercihleriyle hem **Türkçe** hem de **İngilizce (English)** için tam yerel destek.

---

## 🗺️ Dokümantasyon İndeksi

| Bölüm | Açıklama |
| :--- | :--- |
| [📦 **Kurulum ve Yapılandırma**](Installation-and-Setup-TR) | macOS (DMG), iOS (App Store/TestFlight) ve Android için adım adım kurulum ve izinler. |
| [🌐 **Uzaktan Erişim ve WAN Tüneli**](Remote-Access-and-WAN-TR) | Dış internet bağlantısı, ters tüneller ve QR kod ile eşleştirme kullanımı. |
| [🖐️ **Hareketler ve Kontroller**](Gestures-and-Controls-TR) | Dokunmatik yüzey hareketleri, klavye eylemleri ve sunum kısayolları rehberi. |
| [🔧 **Sorun Giderme ve SSS**](Troubleshooting-and-FAQ-TR) | Yaygın bağlantı sorunları, güvenlik duvarı engelleri ve izinler için çözümler. |
| [🏗️ **Mimari ve Protokoller**](Architecture-and-Development-TR) | WebSocket JSON protokolleri, çoklu platform mimarisi ve teknik özelliklere derinlemesine bakış. |

---

## 📱 Desteklenen Platformlar

- **macOS Sunucusu (Host):** macOS Monterey (12.0) veya üzeri (Apple Silicon M1/M2/M3/M4 ve Intel), Apple Developer ID imzalı ve onaylı (notarized) DMG olarak dağıtılır.
- **iOS İstemcisi (Client):** iOS 16.0 veya üzeri (iPhone ve iPad için yerel SwiftUI).
- **Android İstemcisi (Client):** Tabletler ve katlanabilir cihazlar dahil olmak üzere Android 8.0 (API 26) ile Android 16 (API 36+) arası sürümler.