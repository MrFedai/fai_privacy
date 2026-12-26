---
title: TRIARC Gizlilik Politikası (sürüm 1.0.0, Aralık 2026)
---

# TRIARC Gizlilik Politikası (sürüm 1.0.0, Aralık 2026)

TRIARC, Winter Arc kişisel takip uygulamasıdır. Kayıtların TRIARC'ın kendi sunucusunda, giriş hesabın FAI Hesap'ta (FAI
uygulamalarının ortak hesabı) tutulur. Verilerin satılmaz, reklam ya da analiz için kullanılmaz. Dışarıya yalnız "Hangi
hizmete ne gider" bölümündekiler gider.

*[English summary](#english)*

## Ne toplanır
- **Hesap:** Google ile giriş yaparsın; Google hesabının adı ve e-postası FAI Hesap'ta tutulur. TRIARC adını ve hesap
  numaranı kullanır.
- **Senin girdiğin kayıtlar:** namaz ve manevi pratik, öğünler, kilo ve vücut ölçüleri, antrenmanlar, adımlar, okuma,
  görevler ve plan, geri bildirim mesajların.
- **Tercihlerin:** hedefler, bildirim ayarları, motivasyon sözleri açık mı, hangi modüller açık. Bir modülü kapatmak eski
  kayıtlarını silmez. Bildirimdeki sözler herkese aynı listeden gelir; senin verinden üretilmez.
- **Konum (isteğe bağlı):** "Konumumu kullan"a bastığında telefonun yaklaşık konumu bir kez okunur. İzni verdiysen
  uygulama her açılışta da bir kez okur; kayıtlı yerinden 50 km'den uzaktaysan konumu güncellemeyi önerir, sen onaylamadan
  bir şey kaydetmez. Sunucu konumu ~1 km'ye yuvarlar; yalnız şehir adını, yuvarlanmış koordinatı ve saat dilimini saklar
  (namaz vakitleri ve hava için). Arka planda konum alınmaz; tam konum saklanmaz ve günlüğe yazılmaz.
- **Adımlar (isteğe bağlı, Health Connect):** yalnız adım kayıtları okunur, yalnız uygulama açıkken, yalnız bugün ve dün
  için. Kayıtlar telefonda cihaz cihaz (telefon, saat) toplanır ki aynı yürüyüş iki kez sayılmasın; kayıtlar telefondan
  çıkmaz. Sunucuya yalnız günün toplamı gider. Başka sağlık verisi okunmaz, Health Connect'e hiçbir şey yazılmaz.
- **Bildirim adresi:** telefona bildirim gönderebilmek için Firebase Cloud Messaging kaydı. Bildirim metinlerinde
  sağlık ve ibadet ayrıntısı yer almaz.
- **Oturumlar:** açık oturumlarının cihaz adı, uygulama sürümü ve tarihleri.

## Hangi hizmete ne gider
- **Google:** giriş ve bildirim gönderimi (Firebase Cloud Messaging: bildirim adresi ve kısa bildirim metni).
- **Telegram:** yalnız geri bildirim. Yazdığın mesaj, adın ve hesap numaranla yöneticiye Telegram mesajı olarak gider.
- **Open-Meteo ve Aladhan:** hava ve namaz vakitleri için kayıtlı yerinin koordinatı, yer ararken yazdığın arama metni;
  namaz vakitleri için ayrıca o yerin saat dilimi ve günün tarihi.
  Adın, hesap numaran ya da başka bir kaydın gitmez.

## Health Connect verisinin kullanımı
Health Connect'ten alınan veri (adımlar; sunucuya yalnız günlük toplam) yalnız uygulamanın gösterdiği işlev için kullanılır:
günlük adım hedefi, Spor skoru, beslenme hesabı ve haftalık rapor. Reklam, profil çıkarma, satış ya da başka bir amaçla
kullanılmaz ve paylaşılmaz. Kullanım Health Connect izinleri politikasına uyar.

## Nasıl kapatılır
- Adımlar: Ayarlar › Bu cihaz › Adım kaynağı › Elle, ya da Health Connect › Uygulama izinleri › TRIARC.
- Konum: Android ayarlarından TRIARC'ın konum izni kaldırılır; yerini arama kutusuyla da seçebilirsin.
- Verilerini almak: Ayarlar › Hesap ve veri › Verilerini dışa aktar (JSON ya da CSV).

## Veri ve hesap silme {#hesap-silme}
**Uygulamada:** Ayarlar › Hesap ve veri › Veri ve hesap silme. İki seçenek var; ikisi de geri alınamaz:
- **Verilerimi sil:** Winter Arc kayıtların ve geri bildirim mesajların uygulamadan hemen silinir. Hesabın kalır.
- **Hesabımı sil:** kayıtların hemen, ardından FAI Hesap girişin silinir. FAI Hesap ortaktır: aynı girişi kullandığın
  öbür FAI uygulamalarının (ör. FAI Trade) girişi de silinir.

**Uygulama telefonunda değilse:** hesabının e-posta adresinden faisoftware.support@gmail.com adresine "TRIARC hesabımı sil"
yaz. İstek en geç 30 gün içinde yerine getirilir ve sana yanıtla bildirilir. Eskiden Telegram ile girdiysen aynı adrese
Telegram kullanıcı adınla yaz.

**Hesabın TRIARC dışından silinirse** (başka bir FAI uygulamasından ya da FAI Hesap'ta) TRIARC'taki kayıtların 7 gün sonra,
gece çalışan işle silinir. Aynı gece olağandan çok hesap sıradaysa iş durur, yönetici denetledikten sonra silinir.

**Ne silinir:** profil, namaz ve manevi kayıtlar, öğünler, kilo ve ölçüler, antrenmanlar, adımlar, okuma, görevler, plan,
konum, tercihler, geri bildirim mesajların, oturumlar ve bildirim kaydı.

**Ne kalır:**
- Sunucu yedeklerindeki kopyalar; en geç 30 gün içinde kendiliğinden silinir.
- Geri bildirimin yöneticiye gönderilmiş Telegram mesajı; silme düğmesi onu silmez. Silinmesini istersen e-posta yaz.
- Hesap silinince TRIARC'ta adın ve kayıtların olmadan yalnız hesap numarası, durumu ve tarihi (silinen hesapla
  girilemesin diye).
- FAI Hesap'ın yönetici işlem kaydı: hesaplara erişim veren ya da kaldıran yönetici işlemleri. Hesap silinince bu kayıt
  silinmez; yalnız yöneticiler görür.

## Güvenlik
Uygulama ile sunucu arasındaki her bağlantı şifrelidir (HTTPS). Oturum anahtarı telefonda güvenli depoda tutulur. Çıkış
yapınca ya da verini silince telefondaki kopyalar da silinir.

## Tıbbi tavsiye
TRIARC tıbbi tavsiye vermez; program ve beslenme hesapları kural tabanlıdır.

## English {#english}
TRIARC is the Winter Arc personal tracker. Your records are kept on TRIARC's own server, your sign-in in FAI Hesap (the
shared account of FAI apps). Your data is not sold and not used for ads or analytics.

- **Collected:** your Google account's name and email (kept in FAI Hesap); the records you enter (prayer and spiritual
  practice, meals, weight and measurements, workouts, steps, reading, tasks and plan, feedback); your preferences
  (goals, notifications, quotes, modules); your sessions and notification address.
- **Location (optional):** approximate only, when you tap "Use my location" and, once you gave the permission, once each
  time the app starts. Rounded to about 1 km; never in the background.
- **Steps (optional, Health Connect):** step records only, today and yesterday, only while the app is open. Only the
  day's total leaves the phone. Used for the step goal, the fitness score, nutrition and the weekly report; never for ads,
  never sold or shared.
- **Services:** Google (sign-in, Firebase Cloud Messaging), Telegram (your feedback goes to the administrator as a Telegram
  message with your name and account number), Open-Meteo and Aladhan (your saved place's coordinates and place searches; for
  prayer times also the place's time zone and the date; without your identity).
- **Delete:** Settings › Account and data. "Delete my data" removes your records and feedback at once and keeps the account.
  "Delete my account" also removes your FAI Hesap sign-in, in every FAI app. Without the app: email
  faisoftware.support@gmail.com from your account's address with "Delete my TRIARC account"; done within 30 days.
- **If the account is deleted outside TRIARC,** your records go 7 days later, by a nightly job (on a night with unusually
  many deletions, after the administrator's check).
- **What stays:** backup copies for at most 30 days; the Telegram copy of your feedback; the bare account number with its
  state and date; FAI Hesap's log of administrator actions.
- TRIARC gives no medical advice.

İletişim / Contact: faisoftware.support@gmail.com
