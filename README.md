🇹🇷 Türkçe | 🌍 [English below](#english)

# CBKS: ücretsiz uzak masaüstü

Kendi bilgisayarından başka bir bilgisayarın ekranını görür, faresini ve klavyesini kullanırsın. Kurulum yok, üyelik yok, ücret yok, süre sınırı yok. Bağlıyken karşı tarafla sesli konuşabilirsin. Windows 10 ve 11'de çalışır.

## [⬇️ Son sürümü indir](../../releases/latest)

> **Önce bunu oku:** ID'ni ve şifreni birlikte bilen kişi bilgisayarına girer ve onu kullanabilir. İkisini de yalnız tanıdığın ve güvendiğin kişiye ver. Bankadan ya da destek ekibinden aradığını söyleyen kimseye verme.

## 1.9 sürümündeki yenilikler

- **Daha güvenli:** Eskiden ID'yi bilen herkes girebiliyordu. Artık ID ve şifre birlikte gerekir. Şifre doğrulanana kadar ekran, fare, klavye, pano ve dosyalar kapalı kalır. Şifre internetten açık halde gönderilmez, yanlış denemeler sınırlıdır.
- **Şifre eklendi:** Artık yalnız ID yetmiyor. Program ID'nin yanında kendiliğinden 6 rakamlı bir şifre üretir, şifre girilmeden kimse bağlanamaz.
- **Sesli konuşma eklendi:** Bağlandıktan sonra karşı tarafla mikrofonla konuşabilirsin. Mikrofonunu yalnız sen açarsın.
- **Windows Defender:** Yayınlanmamış bir deneme sürümünü Defender engellemişti. O sürümü bıraktım, 1.9'u temiz çıkan 1.8 kodundan yeniden yaptım. Ayrıntısı aşağıda.

**Önemli:** 1.9, eski sürümlerle bağlanmaz. İki bilgisayarda da 1.9 olmalı.

## Ekran görüntüsü

Üstte kendi ID'n ve şifren, altta bağlanacağın bilgisayarın ID'sini ve şifresini yazdığın kutular var. Resimdeki ID ve şifre örnektir.

<img src="resim/cbks-pencere.png" alt="CBKS penceresi: geçici ID, şifre ve bağlanma kutuları" width="640">

## Kullanım

1. Zip'i iki bilgisayara da indir. Sağ tıkla, **Tümünü ayıkla** de, `CBKS-1.9.exe` dosyasını aç.
2. Ekranına bağlanılacak kişi **ID'yi kopyala** düğmesine basar, ID'yi ve yanındaki 6 rakamlı şifreyi sana verir.
3. ID'yi ve şifreyi alttaki kutulara yaz, **Bağlan**'a bas.
4. Konuşmak istersen ikiniz de ekranın üstündeki **Mikrofonu aç** düğmesine basın.

Bütün adımlar zip'in içindeki `KURULUM.html` sayfasında da yazılı.

## Şifre nasıl çalışır?

- Geçici ID ve şifre en fazla 12 saat geçerlidir, bir kez kullanılınca ikisi de yenilenir.
- Şifre 5 kez yanlış girilirse geçici ID ve şifre değişir.
- Sabit ID kullanırsan onun ayrı bir şifresi olur. 5 yanlış denemede 1 dakika kilitlenir, yanlışlar sürerse bekleme uzar.
- Bağlantı kısa süre koparsa şifre yeniden sorulmaz.

## Mikrofon ve ses

- Mikrofon başta kapalıdır. Herkes kendi mikrofonunu kendisi açar, karşı taraf seninkini açamaz.
- Mikrofonun açıkken düğmede **Mikrofonu kapat** yazar. Karşı tarafın mikrofonu açıksa bunu da ekranda görürsün.
- Ses, görüntüyle aynı şifreli bağlantıdan gider. Program sesi kaydetmez.
- Kulaklık kullanırsanız ses daha temiz olur.
- Sesin gitmiyorsa Windows ayarlarında Gizlilik ve güvenlik → Mikrofon bölümünden masaüstü uygulamalarına izin ver.

## Windows Defender uyarı verirse

- 1.9'u 25 Aralık 2026'da Windows Defender ile taradım, bir şey bulmadı. Bu, ileride hiç uyarı çıkmayacağı anlamına gelmez: uzak masaüstü programları ekranı, klavyeyi ve mikrofonu kullandığı için güvenlik programlarının dikkatini çekebilir.
- Defender engellerse korumanı kapatma. Dosyayı bu sayfadan indirdiğinden emin ol ve bana yaz.
- Dosyanın aynı olduğunu kontrol etmek için SHA-256 değeri [sürüm sayfasında](../../releases/latest) yazılı.
- "Windows kişisel bilgisayarınızı korudu" uyarısı farklıdır. Programın ücretli imza sertifikası olmadığı için çıkar: Ek bilgi → Yine de çalıştır.

## Güvenlik

- Kodunu yapay zeka Claude yazdı, saldırgan gözüyle inceledi ve bulduğu açıkları kapattı. 30 güvenlik sınamasının hepsinden geçti. Bu, bağımsız bir uzman incelemesi değildir ve hiçbir program yüzde yüz güvenli değildir.
- Bağlantı uçtan uca şifrelidir (AES-256).
- 6 rakamlı şifre kısadır, asıl koruma ID ile birlikte işler. İkisini de herkese açık bir yere yazma.
- Program imzasızdır, çünkü imza sertifikası ücretli. Akıllı Uygulama Denetimi açıksa program açılmayabilir.

## Takılırsan yardım ederim

Kurulumda sorun çıkarsa ücretsiz yardımcı olurum.

- WhatsApp kullanıcı adı: `lakasanopapel` (Yeni sohbet → aramaya adı tam olarak yaz)
- E-posta: lakasanopapel@gmail.com
- YouTube: [@LaKaSaNoPapeL](https://www.youtube.com/@LaKaSaNoPapeL)

AnyDesk ve TeamViewer kendi sahiplerinin markalarıdır, bu programla ilgileri yoktur.

---

# English

CBKS is a free remote desktop program for Windows. No installation, no account, no payment, no time limit. You can also talk to the other person while connected. Works on Windows 10 and 11. The interface is in Turkish; button names are translated below.

<img src="resim/cbks-pencere.png" alt="CBKS window: your temporary ID and password at the top, the boxes for the other computer at the bottom" width="640">

*The ID and password in the picture are placeholders.*

**[⬇️ Download the latest version](../../releases/latest)**

1. Download the zip on both computers, right-click it, choose Extract All, open CBKS-1.9.exe. If Windows warns you: More info → Run anyway.
2. The person whose screen will be viewed presses "ID'yi kopyala" (Copy ID) and gives you the ID and the 6-digit password ("Şifre") next to it.
3. Enter the ID and the password in the boxes at the bottom and press "Bağlan" (Connect).
4. To talk, both of you press "Mikrofonu aç" (Turn on microphone) at the top of the screen.

> **Warning:** Anyone who has both your ID and your password can connect and use your computer. Share them only with people you know and trust, never with someone who calls claiming to be your bank or tech support.

**New in 1.9**

- **More secure:** Before, anyone with the ID could connect. Now both the ID and the password are required. The screen, mouse, keyboard, clipboard and files stay closed until the password is verified. The password is never sent in plain form and wrong attempts are limited.
- **Password added:** The ID alone is no longer enough. CBKS creates a 6-digit password automatically. After 5 wrong attempts, the temporary ID and password change; a fixed ID is locked for a while.
- **Voice chat added:** The microphone is off by default. Each person turns on their own; the other side cannot turn on yours. Audio uses the same encrypted connection and the program does not record it.
- **Windows Defender:** Defender blocked an earlier, unreleased test build. I dropped that build and made 1.9 from the clean 1.8 code. Defender found no threats in 1.9 on 25 December 2026, but a future warning is still possible. If Defender blocks it, don't turn your protection off: make sure you downloaded it from this page and contact me.
- **Not compatible with older versions:** both computers need 1.9.

**Security:** The code was written and security-reviewed by the AI Claude, and it passed all 30 security tests. This is not an independent expert audit. The connection is end-to-end encrypted (AES-256). The program is unsigned, so Smart App Control may block it.

**Need help?** I help for free. WhatsApp username: `lakasanopapel`, e-mail: lakasanopapel@gmail.com
