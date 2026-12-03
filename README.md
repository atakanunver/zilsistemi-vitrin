# Okul Zil ve Anons Sistemi

Telegram Kontrollü ve Yerel Metinden Sese (TTS) Destekli Akıllı Okul Zil Sistemi

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot">
  <img src="https://img.shields.io/badge/Linux-ALSA%20Audio-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux ALSA">
  <img src="https://img.shields.io/badge/TTS-Offline%20Speech-FF6F00?style=flat-square&logo=soundcharts&logoColor=white" alt="Offline TTS">
  <img src="https://img.shields.io/badge/Systemd-Service-CC0000?style=flat-square&logo=redhat&logoColor=white" alt="Systemd">
  <img src="https://img.shields.io/badge/License-AGPL%20v3-blue?style=flat-square" alt="License: AGPL v3">
</p>

Şehit Murat Ustaoğlu Anadolu Lisesi (Kurşunlu / Çankırı) için geliştirilen; eski ve düşük donanımlı yerel sunucularda kararlı çalışan, Telegram botu üzerinden uzaktan kontrol edilebilen, yerel metinden sese (TTS) anons yeteneğine sahip akıllı okul zil ve anons sistemidir.

<p align="center">
  <img src="docs/ekranlar/mimari-akis.svg" width="900" alt="Architecture: Telegram bot and web panel to Bell PC (scheduler, TTS, ALSA) to amplifier and speakers" />
</p>

*Architecture overview: Telegram bot and web panel control the Bell PC, which schedules bells and speaks offline TTS announcements through the school amplifier (illustrative diagram, no real data).*

> **School Bell & Public Announcement System:** Lightweight, offline-first school bell and PA automation system designed for low-resource hardware. Features remote Telegram bot administration, scheduled daily ring cycles, and local offline text-to-speech (TTS) announcements.

---

## Öne Çıkan Özellikler

- 🔔 **Otomatik ve Hassas Ders Zili:** Günlük 8 derslik okul programına göre öğrenci giriş, öğretmen hazırlık ve ders çıkış zillerini milisaniyelik doğrulukla otomatik çalar.
- 📱 **Telegram Botu ile Uzaktan Kumanda:** Nöbetçi öğretmen ve okul idaresi Telegram botu üzerinden tek komutla zili susturabilir, anlık test zili çalabilir, sınav moduna alabilir veya zil saatlerini erteleyebilir.
- 📢 **Yerel Metinden Sese (TTS) Anons:** Yetkili kullanıcıların Telegram'dan veya web panelinden yazdığı duyuru metinleri yerel TTS motoruyla Türkçe seslendirilir ve doğrudan okul amfisine anons olarak iletilir.
- 📴 **İnternetsiz ve Sıfır Bulut Bağımlılığı:** Sistem tamamen yerel çalışır; internet kesintilerinde, hat arızalarında veya MEB filtre güncellemelerinde zil aksamadan çalmaya devam eder.
- 🛡️ **Düşük Donanım Tüketimi:** Eski model bilgisayarlarda veya mini PC'lerde CPU/RAM yükü oluşturmadan arka plan systemd servisi olarak kararlı çalışır.

---

## Sistem Mimarisi ve Donanım Hattı

```mermaid
flowchart TD
  subgraph KULLANICILAR["Yetkili İdare ve Nöbetçi"]
    TelegramKullanici["Okul İdaresi (Telegram Botu)"]
    WebPanelKullanici["Nöbetçi Öğretmen (Web Paneli)"]
  end

  subgraph ZIL_MERKEZI["Zil Sunucusu (Zil PC · Linux)"]
    TelegramBot["Telegram Bot Servisi<br/>(ccgram / bot.py)"]
    Zamanlayici["Ders Zamanlayıcı Motoru<br/>(scheduler.py)"]
    ZilConfig[("Ders Saati Çizelgesi<br/>(zil.json)")]
    TTSMotoru["Yerel TTS Ses Motoru<br/>(Offline Metinden Sese)"]
    SesMikseri["ALSA / PulseAudio Ses Denetimi<br/>(amixer / aplay)"]

    ZilConfig --> Zamanlayici
    Zamanlayici -->|Melodi Tetikleme| SesMikseri
    TelegramBot -->|Uzaktan Komut & Anons| SesMikseri
    TelegramBot -->|Metin Girdisi| TTSMotoru
    TTSMotoru -->|WAV Çıktısı| SesMikseri
    WebPanelKullanici -->|HTTP Ayar| Zamanlayici
    TelegramKullanici <-->|Güvenli Bot Arayüzü| TelegramBot
  end

  subgraph DONANIM["Okul Ses ve Anons Donanımı"]
    SesKarti["3.5mm Analog / USB DAC Ses Çıkışı"]
    Amfi["Okul Merkezi Ses Amfisi"]
    Hoparlorler["Kat ve Bahçe Hoparlör Hatları"]

    SesMikseri --> SesKarti
    SesKarti --> Amfi
    Amfi --> Hoparlorler
  end
```

---

## Uzaktan Telegram Komutları

| Komut | Açıklama |
|---|---|
| `/zil` | Anlık test veya acil durum zili çalar |
| `/dur` | Çalmakta olan zili veya anonsu derhal susturur |
| `/anons <metin>` | Girilen metni yerel TTS ile seslendirip okul hoparlörlerinden anons eder |
| `/sinav` | Zilleri sınav moduna alır (yalnızca hafif uyarı tonu çalar) |
| `/normal` | Standart günlük zil çizelgesine geri döner |
| `/durum` | Sonraki zilin çalmasına kaç dakika kaldığını ve sistem durumunu bildirir |

---

## Tasarım İlkeleri

1. **Önce Yerel (Offline-First):** Bulut API'lerine bağımlılık yoktur; zil takvimi ve TTS motoru doğrudan makine içinde koşar.
2. **Kişisel Veri İçermez:** Sistemde öğrenci, veli veya kişisel veri tutulmaz; yalnızca zamanlama kuralları ve ses dosyaları işlenir.
3. **Güvenli Bot Erişimi:** Telegram botu yalnızca beyaz listede (`whitelist`) kayıtlı idareci kullanıcı kimliklerinden (User ID) gelen komutları kabul eder.

---

## İlgili Eğitim Teknolojisi Projeleri

Bu sistem, okulumuzda geliştirilen açık kaynaklı Farabi ekosisteminin bir parçasıdır:
- [**yenifarabi**](https://github.com/atakanunver/yenifarabi): Akıllı tahta sesli asistanı ve okul operasyon monoreposu
- [**farabi-tahta**](https://github.com/atakanunver/farabi-tahta): Sınıf tahtaları için yapay zekâ öğretmen yardımcısı
- [**farabi-atlas**](https://github.com/atakanunver/farabi-atlas): Çevrimdışı harita laboratuvarı ve coğrafya oyunları
- [**smual-tanitim**](https://github.com/atakanunver/smual-tanitim): smual.app Dijital Okul portalı vitrini
- [**tahtayoklama**](https://github.com/atakanunver/tahtayoklama): Tahta dokunmatik yoklama ve zil senkronizasyonu

---

## Lisans

Bu proje **GNU Affero General Public License v3.0 (AGPL-3.0)** ile lisanslanmıştır. Detaylar için [`LICENSE`](LICENSE) dosyasını inceleyebilirsiniz.

---

## Geliştirici ve Okul

**Şehit Murat Ustaoğlu Anadolu Lisesi** — Kurşunlu / Çankırı  
Bilişim Teknolojileri Öğretmenliği · Geliştirici: **Atakan Ünver**
