---
title: FAI PolyDEV Gizlilik Politikası / Privacy Policy (sürüm 1.0.0, Aralık 2026)
---

# FAI PolyDEV Gizlilik Politikası (sürüm 1.0.0, Aralık 2026)

FAI PolyDEV 13 dilde yazılım öğrenme platformudur (web ve Android). Hesap **isteğe bağlıdır**: giriş yapmadan bütün uygulama çalışır ve
ilerlemen yalnız tarayıcında durur. **Giriş yaparsan ilerlemen, profil bilgilerin ve kaydedilen kodun FAI'nin kendi sunucusunda
saklanır.** Verilerin satılmaz, reklam ya da profil çıkarmak için kullanılmaz. Uygulamada reklam ve analiz / izleme aracı yoktur.

[English below](#english)

## Giriş yapmadan
- İlerlemen, profil bilgilerin, yazdığın kod ve ayarların yalnız tarayıcında tutulur; FAI'ye gönderilmez.
- Tek istisna: **Çalıştır**'a bastığında bazı dillerin (Python, SQL, Bash, C, Assembly) kodu ve programa yazdığın girdi
  çalıştırılmak için sunucuya gider. Kod ve girdi kimliğinle eşleştirilmez, saklanmaz, günlüğe yazılmaz. Girdi tarayıcında da
  saklanmaz. JavaScript, TypeScript, HTML ve CSS tarayıcında çalışır.

## Giriş yaparsan sunucuda ne saklanır
- **Hesap:** adın ve FAI Hesap kimlik numaran. Giriş Google ile, FAI Hesap üzerinden yapılır (FAI uygulamalarının ortak hesabı);
  Google hesabının e-postası ve adı FAI Hesap'ta tutulur, PolyDEV e-postanı ve parolanı saklamaz.
- **İlerleme:** biten dersler, denemeler, projeler, günlük etkinlik, kullanılan ipuçları, son açılan dersler.
- **Profil bilgileri:** yazdığın ad, günlük hedef, ana dil.
- **Kaydedilen kod:** derslerde ve Kod Lab'de yazdığın kod. Koda şifre, anahtar ya da kişisel bilgi yazma.
- **Oturum:** açık oturumun özeti, tarihleri ve çıkışta FAI Hesap oturumunu kapatmaya yarayan anahtar. 90 gün kullanılmayan
  oturum silinir.

Tarayıcında daha önce biriken ilerleme de girişte hesabına eklenir. Tema ve hareket ayarın cihazda kalır.

Bu veriler yalnız ilerlemeni saklamak ve cihazların arasında eşitlemek için kullanılır.

## Çerezler ve IP adresi
- Yalnız iki çerez: dil seçimin (`polydev-locale`) ve giriş yaptıysan oturumun (`polydev_s`). İzleme çerezi yoktur.
- IP adresin kötüye kullanımı önleyen hız sınırı için geçici olarak bellekte tutulur; PolyDEV onu diske ya da günlüğe yazmaz.

## Kimlerle paylaşılır
Kimseye satılmaz. Yalnız işlevin gerektirdiği hizmetler aracı olur:
- **Google:** Google ile giriş. Giriş açıksa ve girişli değilsen Ayarlar sayfası Google'ın giriş düğmesini yükler; Google bu sırada
  IP adresini ve tarayıcı bilgini görebilir. Ders ilerlemen ve kodun Google'a gönderilmez.
- **Tailscale:** bağlantıyı sunucuya iletir. İçerik şifreli geçer.

## Güvenlik ve saklama
Bağlantı şifrelidir (HTTPS). Veriler sen silene ya da FAI hesabın silinene kadar saklanır. Sunucu yedeklerindeki kopyalar en geç
30 gün içinde silinir.

## Verini silme {#hesap-silme}
1. **Sunucudaki veri:** Ayarlar › Hesap › **Sunucudaki verimi sil**. İlerlemen, profil bilgilerin, kaydedilen kodun ve adın hemen
   silinir, bütün PolyDEV oturumların kapanır (geri alınamaz). Yalnız kimlik numaran ve içeriksiz bir sürüm sayacı kalır.
2. **Tarayıcıdaki veri:** Ayarlar › Veriler › Sıfırla (girişliysen sunucudaki ilerlemen de sıfırlanır), ya da çıkışta "Bu cihazdaki veriyi de sil".
3. **Kimlik numarası ve FAI hesabı dahil her şey:** hesabının e-posta adresinden **faisoftware.support@gmail.com** adresine
   "FAI PolyDEV hesabımı sil" yaz. İstek en geç 30 gün içinde yerine getirilir ve sana yanıtla bildirilir. Ortak FAI hesabı
   silinirse o hesapla kullandığın öbür FAI uygulamaları da etkilenir.

## Değişiklikler ve iletişim
Politika değişirse bu sayfa güncellenir ve başlıktaki tarih değişir.
İletişim: faisoftware.support@gmail.com

---

# English {#english}

## FAI PolyDEV Privacy Policy (version 1.0.0, December 2026)

FAI PolyDEV is a platform for learning to code in 13 languages (web and Android). An account is **optional**: the whole app works without
signing in, and your progress then stays in your browser only. **If you sign in, your progress, profile details and saved code are
stored on FAI's own server.** Your data is not sold and not used for ads or profiling. The app has no ads and no analytics or tracking.

**Without signing in.** Progress, profile details, code and settings are kept only in your browser and are not sent to FAI. One
exception: when you press **Run**, code in some languages (Python, SQL, Bash, C, Assembly) and the input you typed for the
program go to the server to be run. They are not linked to your identity, not stored and not logged. The input is not stored in your
browser either. JavaScript, TypeScript, HTML and CSS run in your browser.

**Stored on the server if you sign in.**
- Account: your name and FAI Hesap ID number. Sign-in uses Google through FAI Hesap, the shared account of FAI apps; your Google
  account's email and name are kept in FAI Hesap. PolyDEV does not store your email or password.
- Progress: finished lessons, attempts, projects, daily activity, hints used, recently opened lessons.
- Profile details: the name you enter, daily goal, main language.
- Saved code: code you write in lessons and Code Lab. Do not put passwords, keys or personal data in it.
- Session: a hash of your open session, its dates and the key used to close your FAI Hesap session when you sign out. Sessions
  unused for 90 days are deleted.

Progress already in your browser is added to your account when you sign in. Theme and motion settings stay on the device. This data
is used only to keep your progress and sync it between your devices.

**Cookies and IP address.** Only two cookies: your language (`polydev-locale`) and, if you sign in, your session (`polydev_s`). No
tracking cookies. Your IP address is held briefly in memory for rate limits; PolyDEV does not write it to disk or logs.

**Sharing.** Only the services the features need. Google: Google sign-in; if sign-in is available and you are signed out, the Settings
page loads Google's sign-in button, and Google can then see your IP address and browser details. Your progress and code are not sent
to Google. Tailscale: carries the connection to the server; the content passes encrypted.

**Security and retention.** The connection is encrypted (HTTPS). Data is kept until you delete it or your FAI account is deleted.
Backup copies are deleted within 30 days.

## Deleting your data {#account-deletion}
1. **On the server:** Settings › Account › **Delete my data on the server**. Your progress, profile details, saved code and name are
   deleted at once and all your PolyDEV sessions are closed (cannot be undone). Only your ID number and an empty version counter remain.
2. **In the browser:** Settings › Data › Reset (if you are signed in, your progress on the server is reset too), or "Also delete the data on
   this device" when signing out.
3. **Everything, including the ID number and the FAI account:** email **faisoftware.support@gmail.com** from your account's email
   address with "Delete my FAI PolyDEV account". Done within 30 days; you get a reply. Deleting the shared FAI account also affects
   other FAI apps you use with it.

Contact: faisoftware.support@gmail.com
