---
title: FAI Trade Gizlilik Politikası / Privacy Policy (taslak, Aralık 2026)
---

# FAI Trade Gizlilik Politikası (sürüm 0.5.7, Aralık 2026)

FAI Trade (`com.faisoftware.faitrade`) kişisel piyasa takip ve işlem günlüğü uygulamasıdır. Verilerin yalnız FAI'nin
kendi sunucusunda tutulur; satılmaz, reklam ya da profil çıkarmak için kullanılmaz, üçüncü kişilerle paylaşılmaz.
Uygulamada reklam, reklam kimliği ve analiz / izleme aracı yoktur.

[English below](#english)

## Önemli uyarı {#uyari}
- FAI Trade **yatırım tavsiyesi vermez.** Gösterilen seviyeler, planlar, puanlar, haber ve makro özetleri bilgi amaçlıdır;
  alım-satım kararı ve sorumluluğu tamamen kullanıcıya aittir.
- Uygulama **emir göndermez**, aracı kuruma ya da borsaya bağlanmaz, para tutmaz, **pozisyon büyüklüğü önermez.**
- Piyasa verileri ve haberler üçüncü kaynaklardan gelir; gecikmeli, eksik ya da hatalı olabilir. Geçmiş sonuçlar
  gelecekteki sonuçların göstergesi değildir. Kaldıraçlı ürünlerde (vadeli, opsiyon, CFD) yatırdığından fazlasını kaybedebilirsin.
- Bu sürüm **kapalı test** sürümüdür: yalnız davet edilen kişilere açıktır, hata içerebilir ve haber vermeden değişebilir.
- 18 yaşından küçüklere yönelik değildir.

## Ne toplanır
- **Hesap:** Telegram ile girişte Telegram kimliğin, adın ve kullanıcı adın; Google ile girişte Google hesabının e-postası ve adı.
  Giriş FAI Hesap üzerinden yapılır (FAI uygulamalarının ortak hesabı, aynı sunucu ailesi).
- **Senin girdiğin kayıtlar:** işlem günlüğü (işlemler, girişler / çıkışlar, notlar, mental kayıt, ön kontrol işaretleri),
  içe aktardığın işlem dosyaları (aracı kurum dökümü), portföy varlıkların ve ayarları, planlar ve kurulumlar, grafik çizimleri,
  takip listeleri, haber takip listesi ve bildirim tercihleri, uygulama ayarların, geri bildirim mesajların.
- **Cihaz ve oturum:** giriş yaptığın cihazların oturum kayıtları (cihaz türü, uygulama sürümü, son görülme), telefona bildirim
  gönderebilmek için Firebase Cloud Messaging kaydı.
- **Telefonda kalanlar (sunucuya gitmez):** dil, tema, yüzen fiyat kutusunun boyutu ve yazı büyüklüğü, son hata kaydı.
  Son hata kaydı yalnız geri bildirim gönderirken eklemeyi seçersen sunucuya gider.

Toplanmayanlar: konum, rehber, fotoğraf / dosya arşivi (yalnız seçtiğin işlem dosyası okunur), kamera, mikrofon, sağlık verisi,
aracı kurum şifresi ya da API anahtarı, ödeme bilgisi, reklam kimliği.

## Ne için kullanılır
Yalnız uygulamanın gösterdiği işlevler için: girişin ve oturumun, günlük ve portföy hesapları (K/Z, R, istatistik), plan ve haber
bildirimleri (Telegram ve / veya telefon bildirimi), senin tercihlerinin saklanması, geri bildirimine yanıt.
Yapay zekâ özellikleri (haber çevirisi, piyasa özetleri) FAI'nin kendi sunucusundaki modelle ve piyasa verisiyle çalışır;
kişisel kayıtların dış bir yapay zekâ hizmetine gönderilmez.

## Kimlerle paylaşılır
Kimseyle satılmaz ya da paylaşılmaz. Yalnız işlevin gerektirdiği hizmetler aracı olur:
- **Google:** Google ile giriş ve Firebase Cloud Messaging (bildirim iletimi; bildirim metni kısa uyarıdır, günlük ayrıntısı içermez).
- **Telegram:** Telegram ile giriş ve bot üzerinden gönderilen bildirimler (yalnız sana).
Piyasa verisi kaynaklarına (borsalar, haber ve takvim siteleri) kişisel veri gönderilmez.

## İzinler (Android)
- **Bildirim:** plan, haber ve makro bildirimleri (kapatılabilir: Ayarlar › Bildirimler ya da Android ayarları).
- **Diğer uygulamaların üzerinde gösterme + ön plan hizmeti:** yalnız "Yüzen fiyat" özelliğini açarsan; seçtiğin varlığın fiyatı
  ekranda küçük bir kutuda görünür. Ekran içeriği okunmaz. Ayarlar'dan ya da kutuyu kapatarak durdurulur.
- **İnternet:** sunucuyla iletişim.

## Güvenlik ve saklama
Uygulama ile sunucu arasındaki her bağlantı şifrelidir (HTTPS). Oturum anahtarı telefonda güvenli depoda tutulur.
Veriler hesabın açık kaldıkça saklanır; hesabını silince silinir (aşağıda). Sunucu yedeklerindeki kopyalar en geç 30 gün içinde
kendiliğinden silinir.

## Hesap silme {#hesap-silme}
FAI Trade hesabını ve bütün verilerini iki yoldan silebilirsin:
1. **Uygulamada ya da web panelinde:** Ayarlar › Hesap › Hesabımı sil. Onaylayınca hesap ve veriler hemen silinir (geri alınamaz).
2. **Uygulama telefonunda değilse:** hesabının e-posta adresinden (ya da Telegram ile girdiysen Telegram kullanıcı adınla)
   **faisoftware.support@gmail.com** adresine "FAI Trade hesabımı sil" yaz. İstek en geç 30 gün içinde yerine getirilir
   ve sana yanıtla bildirilir.

**Silinenler:** FAI Trade üyeliğin ve giriş bağlantıların (Telegram, Google), oturumlar ve cihaz kayıtları, bildirim kaydı,
işlem günlüğü (işlemler, notlar, mental kayıt, ön kontrol), içe aktarılan dosyalar, portföy, planlar ve kurulumlar, çizimler,
takip listeleri, haber takip listesi, Pratik turları ve Forward Testler, bildirim ve alarm kayıtları, ayarlar, geri bildirim mesajları.
**Kalanlar:** hiçbir kişisel kayıt kalmaz. Aynı FAI Hesap'la başka bir FAI uygulaması (ör. TRIARC) kullanıyorsan o uygulamanın
verisi ve ortak hesap girişin o uygulamadan ayrıca silinir. Sunucu yedeklerindeki kopyalar en geç 30 gün içinde silinir.

## Değişiklikler ve iletişim
Politika değişirse bu sayfa güncellenir ve başlıktaki tarih değişir.
İletişim: faisoftware.support@gmail.com

---

# English {#english}

## FAI Trade Privacy Policy (version 0.5.7, December 2026)

FAI Trade (`com.faisoftware.faitrade`) is a personal market-watch and trading-journal app. Your data is kept only on FAI's own
server; it is not sold, not used for ads or profiling, and not shared with third parties. The app has no ads, no advertising ID
and no analytics or tracking SDK.

**Important notice.** FAI Trade does **not** give investment advice. Levels, plans, scores, news and macro summaries are for
information only; every trading decision and its responsibility is yours. The app does **not** place orders, does not connect to
any broker or exchange, holds no money and does **not** suggest position sizes. Market data and news come from third parties and
may be delayed, incomplete or wrong. Past results do not indicate future results; with leveraged products you can lose more than
you deposit. This build is a **closed test**: invite only, may contain bugs and may change without notice. Not intended for
anyone under 18.

**What is collected.** Account: Telegram ID, name and username, or your Google account's email and name (sign-in goes through FAI
Hesap, the shared account of FAI apps). What you enter: trading journal (trades, notes, mental log, checklist), imported trade
files, portfolio, plans and setups, chart drawings, watchlists, news follow list and notification choices, settings, feedback
messages. Device and session: signed-in devices (device type, app version, last seen) and a Firebase Cloud Messaging token.
Kept on the phone only: language, theme, floating price box size, last error (sent only if you attach it to feedback).
Not collected: location, contacts, photos/files (only the trade file you pick is read), camera, microphone, health data, broker
passwords or API keys, payment data, advertising ID.

**Use.** Only for the app's features: sign-in, journal and portfolio calculations, plan/news notifications (Telegram and/or push),
keeping your preferences, answering your feedback. AI features (news translation, market summaries) run on FAI's own server model
with market data; your personal records are not sent to an external AI service.

**Sharing.** Only the services the features need: Google (Google sign-in, Firebase Cloud Messaging) and Telegram (Telegram
sign-in, bot notifications to you). No personal data goes to market-data sources.

**Permissions.** Notifications; display over other apps + foreground service only if you turn on the floating price box (shows
the price of the asset you chose; screen content is not read); internet.

**Security and retention.** All traffic is encrypted (HTTPS); the session key is kept in the phone's secure storage. Data is kept
while your account is open and deleted when you delete it; backup copies expire within 30 days.

## Account deletion {#account-deletion}
1. **In the app or the web panel:** Settings › Account › Delete my account. After you confirm, the account and its data are deleted at once
   (cannot be undone).
2. **Without the app:** email **faisoftware.support@gmail.com** from your account's email address (or with your Telegram
   username if you signed in with Telegram) with "Delete my FAI Trade account". Done within 30 days; you get a reply.

Deleted: your FAI Trade membership and sign-in links (Telegram, Google), sessions and devices, notification token, trading journal,
imported files, portfolio, plans and setups, drawings, watchlists, news follow list, Practice rounds and Forward Tests, notification and alert records, settings, feedback messages. Nothing personal is
kept. If you use another FAI app (e.g. TRIARC) with the same FAI Hesap, that app's data and the shared sign-in are deleted from that
app separately. Backup copies expire within 30 days.

Contact: faisoftware.support@gmail.com
