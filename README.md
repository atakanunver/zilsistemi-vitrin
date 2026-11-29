# Okul Zil ve Anons Sistemi

Şehit Murat Ustaoğlu Anadolu Lisesi (Kurşunlu / Çankırı) için geliştirilen, düşük maliyetli ve yerel çalışan zil ve anons sistemi.

> Bu depo yalnızca tanıtım amaçlıdır. Kaynak kod okulun iç ağına ait yapılandırma içerdiği için özel bir depoda tutulur.

## Ne yapar?

- **Otomatik zil:** Ders saatleri çizelgesine göre zil çalar.
- **Uzaktan kontrol:** Yetkili kullanıcılar Telegram botu üzerinden zili ve anonsları yönetir.
- **Web paneli:** Parola korumalı bir panelden durum izlenir ve ayarlar yapılır.
- **Sesli anons:** Yazılan metin, yerel TTS (metinden sese) ile okunarak anons olarak çalınır.

## Tasarım ilkeleri

- Eski, düşük donanımlı bir sunucuda kararlı çalışır.
- Önce yerel çalışma: bulut bağımlılığı yoktur, internet kesilince zil aksamaz.
- Python ile yazılmıştır, systemd servisi olarak çalışır.

## Okul teknolojisi projeleri

Bu sistem, okulda geliştirilen daha geniş bir eğitim teknolojisi çalışmasının parçasıdır:

- [farabi-tahta](https://github.com/atakanunver/farabi-tahta): Akıllı tahtalar için Türkçe yapay zekâ öğretmen yardımcısı
- [farabi-atlas](https://github.com/atakanunver/farabi-atlas): Çevrimdışı harita laboratuvarı ve coğrafya oyunları
- [smual-tanitim](https://github.com/atakanunver/smual-tanitim): Dijital Okul tanıtım sayfası

## İletişim

Proje ile ilgili soru ve destek için issue açabilirsiniz.
