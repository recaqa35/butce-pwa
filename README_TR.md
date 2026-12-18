# BTN – Web, Android ve iPhone kurulumu

Bu paket, mevcut BTN web uygulamasını ve mevcut modüllerini koruyarak Capacitor ile Android/iOS kabuğu oluşturmak için hazırlanmıştır.

## Mevcut özelliklerin korunması

- Mevcut HTML, CSS ve JavaScript dosyaları `www/` içindedir.
- Bütçe, kart, taksit, maaş, yatırım, borç, not ve rapor modüllerinin kaynakları korunmuştur.
- Google Drive entegrasyonu ve `ButceArsiv/hesap_kalemleri.json` veri dosyası adı korunmuştur.
- PWA servis çalışanı önbellek sürümü yeni dağıtım için artırılmıştır.

## 1. Web yayını (GitHub Pages)

1. Bu projenin içeriğini mevcut GitHub deposunun kök dizinine yükleyin.
2. GitHub deposunda **Settings → Pages → Build and deployment → Source** bölümünden **GitHub Actions** seçin.
3. `main` dalına gönderilen her güncelleme `www/` klasörünü otomatik yayınlar.
4. Google Cloud Console içindeki OAuth 2.0 Web istemcisinin **Authorized JavaScript origins** listesine web uygulamanızın tam kök adresini ekleyin (ör. `https://KULLANICI.github.io`).

> Depo/proje alt yolu kullanılıyorsa uygulamanın mevcut göreli dosya yolları korunmalıdır. GitHub Pages adresi ve OAuth izinli kaynakları gerçek depo adresine göre kontrol edilmelidir.

## 2. Android APK oluşturma

Gerekenler: Node.js LTS, Android Studio, Android SDK ve JDK 17.

```bash
npm install
npm run android:add
npm run cap:sync
npm run android:open
```

Android Studio açıldıktan sonra:

- Gradle senkronizasyonunu tamamlayın.
- **Build → Build Bundle(s) / APK(s) → Build APK(s)** seçin.
- Test APK'sı genellikle `android/app/build/outputs/apk/debug/app-debug.apk` konumunda oluşur.
- Dağıtım için Android Studio'da **Generate Signed Bundle / APK** ile imzalı release APK üretin.

Web kodu değiştiğinde `www/` güncellendikten sonra `npm run cap:sync` çalıştırıp yeni APK'yı derleyin. APK, web sitesi güncellendi diye kendiliğinden değişmez; yeni APK'nın cihaza kurulması gerekir. İmzalı sürümlerde aynı uygulama imzası ve artan `versionCode` kullanılmalıdır.

## 3. iPhone

macOS ve Xcode gereklidir:

```bash
npm install
npm run ios:add
npm run cap:sync
npm run ios:open
```

Xcode'da Apple Developer imzalama ayarları yapılır. Geliştirme/test için cihazınıza yüklenebilir; App Store/TestFlight dağıtımı ayrı Apple süreçlerine tabidir.

## 4. Google Drive OAuth ayarı – önemli

Uygulamadaki mevcut Google OAuth istemci kimliği korunmuştur. Google Cloud Console'da aynı Web OAuth istemcisine şunları ekleyin:

- GitHub Pages sitenizin tam origin'i (ör. `https://KULLANICI.github.io`).
- Capacitor Android/iOS WebView origin'i: `https://localhost`.

Google OAuth istemci kimliğinin JavaScript uygulamasında bulunması normaldir; istemci sırrı eklemeyin. Uygulama `drive.file` kapsamını kullanır. Drive'daki mevcut dosya/klasörlerin bu OAuth uygulamasının erişebildiği dosyalar olması gerekir. İlk bağlantıda Google izin ekranını onaylayın.

**Native WebView OAuth doğrulaması:** Google Identity Services token popup akışı masaüstü/tarayıcıda çalışacak şekilde tasarlanmıştır. Capacitor Android/iOS WebView üzerinde Google oturum açma penceresinin cihaz/Google OAuth politikalarına göre ayrıca test edilmesi gerekir. WebView popup'ı engellerse native Google Sign-In / system-browser OAuth akışına geçiş gerekir; bu paket bu kimlik doğrulama değişikliğini henüz uygulamış sayılmaz.

## Sürümleme ve otomatik kontrol

- Uygulama sürümü `package.json` içindeki `version` alanından yönetilir.
- Değişiklikler önce ayrı geliştirme dalında hazırlanır; `main` dalına açılan pull request'te JavaScript sözdizimi kontrolleri çalışır.
- Web yayını, GitHub Pages kaynağı **GitHub Actions** olarak ayarlandıktan sonra `main` dalına gönderilen değişikliklerle `www/` klasöründen yapılır.
- Android deneme APK'sı, sürüm etiketi (`v1.1.0` gibi) gönderildiğinde GitHub Actions tarafından üretilir ve workflow artifact olarak 30 gün saklanır.
- Bu APK imzalı mağaza sürümü değildir. Telefona yeni sürüm yükleyerek güncelleme için aynı kalıcı Android imzalama anahtarı gerekir; Play Store dağıtımı ve otomatik uygulama güncellemesi ayrıca yapılandırılmalıdır.
- Web/PWA güncellemesi Android'in kurulu APK'sını otomatik değiştirmez. Android için yeni APK üretilip kurulmalıdır.

## 5. Senkronizasyon ve veri güvenliği
**Uygulama kilit şifresi ile veri şifrelemesini karıştırmayın:** mevcut kilit ekranı SHA-256 özetiyle şifreyi doğrular; bütçe/not kayıtlarını AES ile şifrelemez. Tarayıcıdaki yerel kayıtlar bu nedenle şifreli kabul edilmemelidir. Gerçek şifreleme; bütün depolama kullanan modülleri birlikte değiştiren, yedekleme/doğrulama ve geri dönüş adımları olan ayrı bir veri geçişi gerektirir. Bu sürüm mevcut kayıtları dönüştürmez veya silmez.


- Uygulama yerel önbelleği kullanır; ortak veri kaynağı Google Drive'daki JSON dosyasıdır.
- Otomatik kaydetme, Drive'a yazma ve yaklaşık 15 saniyede bir uzaktaki değişikliği kontrol etme mantığı korunmuştur.
- Eşzamanlı düzenleme algılanırsa mevcut mantık çakışan cihazın üzerine yazmak yerine yüklemeyi durdurur. Kullanıcıya uyarı verir. Bu, veri kaybını azaltır ancak otomatik alan-bazlı birleştirme değildir.
- Drive dosyası hesabınızın erişim izinleriyle korunur. Bu tercih uçtan uca şifreleme anlamına gelmez.
- İlk dağıtımdan önce Drive'daki `ButceArsiv` klasörünü ve `hesap_kalemleri.json` dosyasını ayrıca yedekleyin.

## 6. Yayına almadan önce kontrol listesi

- [ ] Gerçek GitHub Pages adresini OAuth izinli kaynaklara ekle.
- [ ] Android/iOS için `https://localhost` OAuth kaynağını test et.
- [ ] İki farklı cihazda aynı Google hesabıyla oturum aç.
- [ ] Bir cihazda test kaydı oluştur; diğer cihazda geldiğini doğrula.
- [ ] İki cihazda eşzamanlı değişiklik yaparak çakışma uyarısını test et.
- [ ] Var olan Drive JSON dosyasını yedeklemeden ilk eşitlemeyi yapma.
- [ ] Android release APK'yı imzala ve gerçek telefonda test et.
- [ ] iPhone'da Xcode ile gerçek cihaz testi yap.
