# Marmo Focus — App Store yayın kontrol listesi (1.8.1)

Bu dosya, uygulamayı App Store'a göndermeden önce yapılması gerekenleri, App Store Connect'te verilecek cevapları ve hukuki/güvenlik değerlendirmesini içerir.

## 1. Göndermeden önce mutlaka yap

| # | Ne | Nerede |
|---|---|---|
| 1 | ~~Destek e-postası~~ ✔ `ardavelioglu.apps@gmail.com` olarak ayarlandı. Değiştirmek istersen: | `src/legal/content.js` → `CONTACT_EMAIL`, sonra `npm run legal` |
| 2 | Geliştirici adını (`DEVELOPER`) ve geçerli hukuku (`GOVERNING_LAW`, şu an Türkiye) kontrol et. | `src/legal/content.js` |
| 3 | Yasal sayfaları yeniden üret: `npm run legal` | `public/legal/*.html`, `legal/*.md` |
| 4 | Paket kimliğini (Bundle ID) onayla: `com.ardavelioglu.marmofocus`. Apple Developer hesabında aynısını oluştur. | `capacitor.config.json`, Xcode → Signing |
| 5 | App Store'da ve TÜRKPATENT/EUIPO/USPTO'da "Marmo Focus" adının boş olduğunu kontrol et. | — |

## 2. iOS derlemesi (Mac + Xcode 26 veya üstü, Node 22 veya üstü gerekir)

```bash
cd marmo-focus-src
npm ci
npm run ios:sync      # web uygulamasını derler ve iOS projesine kopyalar
npm run ios:open      # Xcode'u açar
```

Xcode'da **üç hedefin her birinde** (App, MarmoMonitor, MarmoShield) → *Signing & Capabilities* → **Automatically manage signing** açık → Team'i seç. Sonra gerçek iPhone'da dene → *Product → Archive* → *Distribute App → App Store Connect*.

### Uygulama engelleme (Screen Time) — 1.8.0'da var

| Parça | Dosya | Görevi |
|---|---|---|
| Eklenti (Swift) | `ios/App/App/AppBlockPlugin.swift` | İzin ister, Apple'ın uygulama seçicisini açar, seans boyunca kilitler |
| Kayıt | `ios/App/App/MainViewController.swift` | Eklentiyi Capacitor'a tanıtır (`SceneDelegate.swift` bu sınıfı açar) |
| Monitor uzantısı | `ios/App/MarmoMonitor/` (`com.ardavelioglu.marmofocus.monitor`) | Seans bitince kilidi açar; uygulama kapalı olsa da çalışır |
| Shield uzantısı | `ios/App/MarmoShield/` (`com.ardavelioglu.marmofocus.shield`) | Engelli uygulamada "{pet} uyuyor 💤" ekranı |
| İzinler | `*.entitlements` | `com.apple.developer.family-controls` + App Group `group.com.ardavelioglu.marmofocus` |
| JS köprüsü | `src/lib/appBlock.js`, Ayarlar → *App Blocking* | Web'de gizli; iOS 16+ |

- Apple Developer'da: Family Controls (Distribution) izni ✔ onaylandı; üç App ID'de *Family Controls (Distribution)* + *App Groups* açık olmalı.
- **Simülatörde çalışmaz**, gerçek iPhone'da test et: Ayarlar → Block Distracting Apps → izin ver → uygulama seç → 15 dk seans başlat → seçili uygulamayı açmayı dene → seansı bitir/vazgeç → kilit kalkmalı.
- Uygulamanın en düşük iOS sürümü artık **16.0**.

Projede hazır olanlar: yalnızca iPhone, yalnızca dikey ekran, uygulama ikonu, açılış ekranı, `ITSAppUsesNonExemptEncryption = NO` (şifreleme beyanı), sürüm 1.8.0. Eklentiler Swift Package Manager ile gelir (CocoaPods gerekmez): bildirimler, kalıcı kayıt, titreşim.

## 3. App Store Connect cevapları

| Alan | Cevap |
|---|---|
| **Privacy Policy URL** | `https://github.com/ArdaVelioglu/marmo-focus/blob/main/marmo-focus-src/legal/PRIVACY.md` (ya da GitHub Pages ile `public/legal/privacy.html`) |
| **Support URL** | `https://github.com/ArdaVelioglu/marmo-focus` (ya da kendi destek sayfan) |
| **App Privacy (gizlilik etiketi)** | **"Data Not Collected"** — uygulama hiçbir veri toplamıyor, sunucusu yok, analiz/reklam/izleme SDK'sı yok. Engelleme seçimi Apple'ın anonim jetonlarıyla cihazda kalır. |
| **Age Rating** | Tüm sorulara "None" → **4+** |
| **Category** | Productivity (ikincil: Lifestyle) |
| **Price** | Free · In-App Purchase yok |
| **Content Rights** | Üçüncü taraf içerik yok (çizimler, sesler özgün; açık kaynak bileşenler lisanslı) |
| **Export Compliance** | Şifreleme yok (Info.plist'te beyan edildi) |
| **Sign-in required?** | Hayır — kullanıcı "Start as Guest" ile hemen başlar. |

**App Review Notes (1.8.1, build 5):** App Store Connect → sürüm sayfası → *App Review Information → Notes*

> Marmo Focus works fully offline and needs no account: tap "Start as Guest" to begin. "Create a Profile" only stores a display name on the device. The app has no server, no remote configuration, no analytics and makes no network requests, so nothing can be switched on or off after review. It behaves the same in every country, on every date and on every device.
>
> EVERYTHING IS ON THE FOUR TABS
> Focus, Journey, Shop and Settings. There are no hidden screens, secret gestures, codes or developer tools. The 1.8.0 Friends feature and developer tools were deleted from the code in 1.8.1.
>
> HOW TO SEE EVERY FEATURE
> - Focus: tap "5m" and "Start focusing". When the session ends, the marmoset wakes up and you earn Banana Coins (virtual, cannot be bought or sold; there are no in-app purchases).  
> - Leaving the app mid-session: after a short grace period the marmoset wakes up grumpy and the session pays no bonus. Locking the phone is fine.  
> - Shop: spend coins on decorations and outfits. Items of locked eras are shown with their picture, name, description, price and unlock time.  
> - Journey: later eras unlock after a total amount of focus time (2, 5, 10, 18, 30, 45 and 65 hours). This is the core progression, not hidden content. Tap any locked era to see a full preview of its room and every item it adds to the Shop.  
> - Settings: theme, language, sounds, notifications, app blocking, data export and erase.  
>
> APP BLOCKING (Family Controls)
> Off by default and never prompted automatically. Turn on the "Block apps" switch on the Focus screen or in Settings > App Blocking: Apple's Screen Time permission alert appears directly, then Apple's app picker. While a session runs, the chosen apps show a shield ("Mango is sleeping"); they unlock when the session ends or is given up, even if the app is closed (DeviceActivity monitor extension). Authorization is individual (device owner only); the selection stays on the device as opaque tokens.
>
> DEVICES
> Built for iPhone (iOS 16+, portrait). On iPad it runs in iPhone compatibility mode; nothing is turned off by device type.
>
> DEVICE CLOCK
> If the device clock is moved backward, coin rewards pause until real time catches up, and the app says so. The timer and every feature keep working. No feature is enabled or disabled by date.
>
> CHANGES SINCE BUILD 3
> - Fixed a crash at launch. Build 3 was built with the iOS 27 SDK and could close on a black screen before showing anything. Build 5 was tested on an iPhone with iOS 27.2.1.  
> - The Shop used to blur items of locked eras and call them "Mystery" items. They are now shown clearly with their real names and descriptions.  
> - Removed an unused server-time check from the code. It never ran in the iOS app.  
>
> If something still looks hidden, please tell us which screen or behavior and we will fix it right away.

**Ekran görüntüleri:** 6.9" (1320×2868 veya 1290×2796) iPhone boyutu yeterli; `docs/screenshots/` ve tanıtım videosu (App Preview, 886×1920) hazır.

## 4. Apple inceleme riskleri

| Kural | Risk | Durum |
|---|---|---|
| 2.1 Tamamlanmışlık | Yer tutucu e-posta | **Senin yapman gereken:** 1. bölüm, madde 1 |
| 2.3 Doğru açıklama | Sahte kullanıcılar (Arkadaşlar sekmesi) | 1.8.1'de koddan tamamen kaldırıldı ✔ |
| **5.6 Developer Code of Conduct** | **1.8.0 bu yüzden reddedildi.** Kapalı ama pakette duran Arkadaşlar/davet sistemi ve geliştirici paneli (logoya 5 kez dokunma) "incelemeden gizlenmiş özellik" sayıldı. | 1.8.1'de ikisi de koddan silindi, derleme kontrolü eklendi ✔. **Kural:** Yayın paketine kapalı/gizli özellik, gizli hareket, uzaktan açılan anahtar koyma. Bitmemiş özellik ayrı branch'te kalsın. |
| 5.6 (tekrar) | Build 2 ve 3 de aynı metinle reddedildi; Apple özelliği belirtmedi. Mağazada kilitli ürünler bulanık ve "Mystery" adıyla görünüyordu, pakette kullanılmayan bir sunucu saati kodu vardı (kesin sebep oldukları bilinmiyor) | Build 4'te ikisi de düzeltildi, build 5'te de var ✔. Yine aynı ret gelirse App Review Board'a itiraz et (ret başına tek hak). |
| 2.1 Açılışta çökme | Codemagic `xcode: latest` ile Xcode 27'ye geçti; iOS 27 SDK'sı `UIScene` istiyor, Capacitor 7 desteklemiyordu. Build 4 iPhone'da siyah ekran verip kapandı, build 3 de aynı SDK ile derlendi | Build 5 Xcode 26.6 ile derlendi ve gerçek iPhone'da açıldı ✔. **Build 3 ve 4'ü gönderme.** Sonraki derlemeler için Capacitor 8.7 ve `UIScene`'e geçildi, Xcode sabitlemesi kaldırıldı. **Yapman gereken:** Xcode 27 ile derlenen ilk build'i göndermeden önce gerçek iPhone'da dene. |
| 5.1.2 / Privacy manifest | `UserDefaults` kullanımı için `PrivacyInfo.xcprivacy` zorunlu | App ve MarmoShield hedeflerine eklendi ✔ (Xcode'da *Build Phases → Copy Bundle Resources* içinde göründüğünü kontrol et) |
| 2.1 İnceleme erişimi | Dönemler 2–65 saat odakla açılıyor; inceleyen bunları göremez ve "gizli içerik" sanabilir | Journey'de kilitli bir döneme dokununca net bir önizleme açılıyor (oda, açıklama, tüm eşyalar ve fiyatları) ✔. İnceleme notunda da anlatıldı. |
| 2.3.3 Ekran görüntüleri | Eski görüntülerde artık olmayan Friends sekmesi ve eski süre seçenekleri vardı | `docs/screenshots/` 1.8.1'den 1290×2796 (6.9") olarak yeniden üretildi ✔. **App Store Connect'tekileri de bunlarla değiştir.** |
| 4.2 Minimum işlev | "Web sitesi sarmalayıcısı" sayılma riski | Azaltıldı: çevrimdışı çalışma, yerel bildirimler, Taptic titreşim, uygulama içi kalıcı kayıt. Tamamen sıfır değil; reddedilirse widget veya Live Activity eklemek en etkili çözüm. |
| 5.1.1(iv) İzin öncesi ekran | İlk seansta açılan "Block distracting apps?" ekranında "Choose Apps" ve "Not Now" vardı; Apple izin penceresinden önceki özel ekranda tek, tarafsız buton ister | Ekran kaldırıldı ✔. Engelleme yalnızca "Block apps" anahtarıyla açılıyor ve doğrudan Apple'ın izin penceresi geliyor. **Kural:** izin penceresinden önce kendi ekranını koyma; koyarsan tek "Continue" butonu olsun. |
| 5.1.1 Gizlilik | Uygulama içinde ve mağazada gizlilik politikası | Var ✔ (Ayarlar → Hakkında, ilk açılış) |
| 5.1.1(v) Hesap silme | Hesap oluşturuluyorsa silinebilmeli | Sunucu hesabı yok; cihazdaki profil "Sign Out & Erase" ile siliniyor ✔ |
| 4.8 Apple ile Giriş | Üçüncü taraf girişi varsa zorunlu | Üçüncü taraf girişi yok, gerekmez ✔ |

## 5. Güvenlik değerlendirmesi

| Kontrol | Sonuç |
|---|---|
| Bağımlılık açıkları (`npm audit`) | 0 açık |
| Dış ağ istekleri | Yok — yazı tipi uygulamaya gömüldü, Google Fonts kaldırıldı (test edildi) |
| Content-Security-Policy | Yayın sürümünde: yalnızca uygulamanın kendi dosyaları; dış script yasak (test: 0 ihlal) |
| XSS | `innerHTML`/`eval` yok; React tüm kullanıcı metnini metin olarak basıyor (test edildi) |
| Girdi sınırları | Ad 24, maymun adı 20, görev 120, not 240 karakter; veri katmanında da sınırlı |
| Bozuk kayıt | Tür kontrolü ile varsayılana dönüyor; hata ekranında veri dışa aktarma + sıfırlama (test edildi) |
| Geliştirici araçları | 1.8.1'de koddan tamamen kaldırıldı; `npm run build` pakette kalıntı bulursa hata veriyor (`scripts/check-release.mjs`) |
| Saat hilesi | Ödüller güvenilir zamana göre; saat geri alınırsa ödüller duraklıyor |
| Veri silme / taşıma | "Export My Data" (JSON) ve "Sign Out & Erase" (test edildi) |

## 6. Hukuki değerlendirme

| Konu | Değerlendirme |
|---|---|
| Kişisel veri (KVKK / GDPR) | Uygulama kişisel veri işlemiyor ve iletmiyor; veriler yalnızca kullanıcının cihazında. Gizlilik politikası bunu açıkça söylüyor. Risk düşük. |
| Çocuklar (COPPA) | Veri toplanmıyor; "Kids" kategorisi seçilmemeli (ek kurallar getirir). |
| Telif — görseller ve ses | Maymun, sahneler, 88 eşya, ikon ve ortam sesleri özgün; uygulamada hazır görsel/ses yok. |
| Telif — yazı tipi ve kütüphaneler | Nunito (SIL OFL 1.1), React (MIT), Lucide (ISC), Capacitor (MIT). Lisans metinleri uygulamaya gömülü (Ayarlar → Hakkında → Acknowledgements) ✔ |
| Marka | "Pomodoro" (tescilli marka) kaldırıldı ✔. Apple'ın adı yalnızca tanımlayıcı olarak geçiyor. "Marmo Focus" için resmi marka taraması yapılmadı (1. bölüm, madde 5). |
| Sanal para | Banana Coins satın alınamıyor, para değeri yok; kumar/ganimet kutusu kuralları uygulanmaz. Kullanım koşullarında belirtildi. |
| Sağlık iddiası | Yok; koşullarda "profesyonel tavsiye değildir" maddesi var. |
| Tanıtım videosu müziği | Benim bestem: serbest. "Momo Island" (Free To Use): kaynak gösterme şartı var; reklamda kullanmak için lisans gerekebilir. |
| Kullanım koşulları | Apple'ın standart EULA'sına atıf yapıyor; App Store Connect'te ayrıca özel EULA yüklemen gerekmiyor. |

Bu değerlendirme bir avukat görüşü değildir; ticari büyüme planlıyorsan bir hukukçuya göstermen iyi olur.
