# GarhalluTweak

**GarhalluTweak**, Windows 10 ve Windows 11 için hazırlanmış ücretsiz bir optimizasyon, gizlilik ve temizlik aracıdır. Gereksiz hizmetleri kapatır, reklam ve izlemeyi azaltır, sistemi hızlandırır ve yaptığı her değişikliği geri alabilmeniz için kayıt altına alır.

> **Not:** Uygulama henüz kod imzalı değildir. İlk çalıştırmada Windows SmartScreen uyarısı çıkabilir. **More info → Run anyway** diyerek devam edebilirsiniz.

---

## Özellikler

### 🚀 Performans
- Gereksiz Windows hizmetlerini devre dışı bırakma
- Arka plan uygulamalarını ve telemetriyi sınırlandırma
- Oyun modu, yüksek performans güç planı ve görsel efekt ayarları
- Açılış süresini kısaltan başlangıç öğesi yönetimi

### 🔒 Gizlilik
- Windows telemetri ve izleme görevlerini kapatma
- Reklam kimliği, konum ve etkinlik geçmişi ayarları
- Cortana, Copilot ve öneri içeriklerini devre dışı bırakma
- hosts dosyası ile reklam/tracker engelleme

### 🧹 Temizlik
- Geçici dosyalar, önbellek ve log temizliği
- Disk analizi ve büyük dosya bulucu
- Bozuk kısayol ve gereksiz kayıt defteri kayıtlarını temizleme
- Geri dönüşüm kutusu ve indirilenler klasörü yönetimi

### 🛡️ Güvenlik ve geri alma
- **Çok oturumlu geri alma:** son tweak oturumlarını tek tek geri yükleme
- **Otomatik geri yükleme noktası:** tweak öncesi sistem geri yükleme noktası
- **Otomatik yedek:** ilk değişiklikten önce `.gtbackup` dosyası oluşturur
- **Tweak profilleri:** ayarlarınızı `.gtprofile` olarak kaydedin, paylaşın, yeniden yükleyin
- Değişiklik önizlemesi: profil yüklemeden önce nelerin değişeceğini gösterir

### 🌍 Diğer
- 28 dil desteği
- Açık, koyu ve sistem teması
- Proxy uyumlu güncelleme kontrolü
- Tek dosya, kurulum gerektirmez (portable)

---

## Kurulum

1. [Releases](https://github.com/garhallutweak/GarhalluTweak/releases) sayfasından en son `GarhalluTweak.exe` dosyasını indirin.
2. Çalıştırın ve yönetici izni verin.
3. Uygulama açılır, istediğiniz tweak'leri seçin.

Kurulum gerekmez. Exe'yi istediğiniz yere koyup çalıştırabilirsiniz.

---

## Kullanım

1. **Tweaks** sekmesinden uygulamak istediklerinizi seçin.
2. **Apply tweaks** butonuna basın.
3. Uygulama önce geri yükleme noktası ve `.gtbackup` yedeği oluşturur.
4. Bir sorun olursa **Options → Safety** bölümünden son oturumu geri alın.

### Profil kullanımı
- **Options → Safety → Save profile** ile mevcut seçimlerinizi `.gtprofile` dosyasına kaydedin.
- **Load profile** ile başka bir bilgisayarda aynı ayarları yükleyin.
- Yüklemeden önce kaç tweak'in değişeceğini gösteren bir önizleme çıkar.

---

## Güvenlik

- Her kayıt defteri değişikliği `C:\ProgramData\GarhalluTweak\Undo\undo.jsonl` dosyasına yazılır.
- Günde bir kez otomatik Sistem Geri Yükleme noktası oluşturulur.
- Son 5 otomatik yedek saklanır.
- Yaptığınız değişikliklerin sorumluluğu size aittir; yine de her adım geri alınabilir şekilde tasarlanmıştır.

---

## Diller

English, Türkçe, Deutsch, Français, Español, Italiano, Português, Nederlands, Polski, Русский, Українська, العربية, Български, 中文, Čeština, Ελληνικά, فارسی, Hrvatski, Magyar, Bahasa Indonesia, 日本語, 한국어, Kurdî, नेपाली, Română, 繁體中文, اردو, Tiếng Việt.

---

## SSS

Sık sorulan sorular için [FAQ.md](FAQ.md) dosyasına bakın.

---

## Destek ve iletişim

- 🐞 Hata bildirimi: [Issues](https://github.com/garhallutweak/GarhalluTweak/issues/new?template=bug_report.md)
- 💡 Özellik isteği: [Issues](https://github.com/garhallutweak/GarhalluTweak/issues/new?template=feature_request.md)
- 💬 Discord: https://discord.gg/knerapack
- ✉️ E-posta: garhallutweak@gmail.com

---

## Lisans

Bu proje **GNU General Public License v3.0** ile lisanslanmıştır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

---

<sub>GarhalluTweak © 2026 — Windows'unuzu kendi kontrolünüze alın.</sub>

<!--
**garhallutweak/GarhalluTweak** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
