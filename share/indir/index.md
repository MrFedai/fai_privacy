# FAI Share · PC uygulaması

*English below.*

FAI Share, telefonunla bilgisayarını doğrudan birbirine bağlar: ekranını paylaşırsın, bilgisayarının ekranını telefonda açarsın, dosya
gönderirsin. Hesap ve reklam yok. Telefondaki uygulamanın yanında bilgisayarda da FAI Share gerekir; bilgisayar dosyaları bu sayfadadır.

**Sürüm 1.1.0**

| | Dosya | Boyut | SHA-256 |
|---|---|---|---|
| Windows 10 (19041+) ve 11, 64 bit | [FAI_Share_Kurulum_1.1.0.exe](https://github.com/MrFedai/fai_privacy/releases/download/share-v1.1.0/FAI_Share_Kurulum_1.1.0.exe) | 31,2 MB | `8409c9df10927a7d3afa59878d279a4dd7179171d3e4d290dacee818cb60b4b1` |
| Ubuntu 26.04 ve üstü, amd64 | [fai-share_1.1.0_amd64.deb](https://github.com/MrFedai/fai_privacy/releases/download/share-v1.1.0/fai-share_1.1.0_amd64.deb) | 35,7 MB | `a1babbd7f72795c45fda7cb3dceb47120f90611be7c3c40c5cd95ba91ed6c6fb` |

### Windows'a kur

1. `.exe` dosyasını indir ve aç.
2. Dosya imzalı değildir; Windows "Windows bilgisayarınızı korudu" uyarısını gösterir. Dosyayı bu sayfadan indirdiysen "Ek bilgi" →
   "Yine de çalıştır"ı seç. Yönetici onayında "Bilinmeyen yayımcı" yazar.
3. Kurulum bitince Başlat menüsünden FAI Share'i aç.

Dosyanın doğru indiğini PowerShell'de denetle; çıkan değer tablodakiyle aynı olmalı:

```
Get-FileHash .\FAI_Share_Kurulum_1.1.0.exe
```

### Ubuntu'ya kur

1. `.deb` dosyasını indir.
2. İndirdiğin klasörde uçbirim aç ve kur:

   ```
   sudo apt install ./fai-share_1.1.0_amd64.deb
   ```
3. Uygulama menüsünden FAI Share'i aç.

Dosyayı `sha256sum fai-share_1.1.0_amd64.deb` ile denetle.

### Telefonla eşleştir

1. Telefon ve bilgisayar aynı Wi-Fi ağında olsun; ikisinde de FAI Share'i aç.
2. Bilgisayarda **Cihazlar** → **Yeni cihaz eşleştir** → **Kod göster**: altı haneli kod ve QR çıkar.
3. Telefonda **Cihazlar** → **Yeni cihaz eşleştir**: QR'ı tara ya da kodu yaz. Eşleşen cihaz hatırlanır.

### Yardım ve lisanslar

- Sorun olursa: faisoftware.support@gmail.com
- [Gizlilik politikası](https://mrfedai.github.io/fai_privacy/share/)
- Kullanılan açık kaynak bileşenlerin lisansları uygulamada: Ayarlar → Hakkında → Lisanslar. Dosyası kurulumla da gelir (`LISANSLAR.txt`).

---

# FAI Share · PC app

FAI Share connects your phone and your computer directly: share your screen, open your computer's screen on your phone, send files.
No account, no ads. The computer needs FAI Share too, next to the app on your phone; the computer files are on this page.

**Version 1.1.0**

| | File | Size | SHA-256 |
|---|---|---|---|
| Windows 10 (19041+) and 11, 64-bit | [FAI_Share_Kurulum_1.1.0.exe](https://github.com/MrFedai/fai_privacy/releases/download/share-v1.1.0/FAI_Share_Kurulum_1.1.0.exe) | 31.2 MB | `8409c9df10927a7d3afa59878d279a4dd7179171d3e4d290dacee818cb60b4b1` |
| Ubuntu 26.04 or newer, amd64 | [fai-share_1.1.0_amd64.deb](https://github.com/MrFedai/fai_privacy/releases/download/share-v1.1.0/fai-share_1.1.0_amd64.deb) | 35.7 MB | `a1babbd7f72795c45fda7cb3dceb47120f90611be7c3c40c5cd95ba91ed6c6fb` |

### Install on Windows

1. Download the `.exe` file and open it.
2. The file is not signed, so Windows shows "Windows protected your PC". If you downloaded it from this page, choose "More info" →
   "Run anyway". The administrator prompt says "Unknown publisher".
3. When setup finishes, open FAI Share from the Start menu.

Check the download in PowerShell; the value must match the table:

```
Get-FileHash .\FAI_Share_Kurulum_1.1.0.exe
```

### Install on Ubuntu

1. Download the `.deb` file.
2. Open a terminal in the download folder and install it:

   ```
   sudo apt install ./fai-share_1.1.0_amd64.deb
   ```
3. Open FAI Share from the app menu.

Check the file with `sha256sum fai-share_1.1.0_amd64.deb`.

### Pair with your phone

1. Put the phone and the computer on the same Wi-Fi network and open FAI Share on both.
2. On the computer: **Devices** → **Pair a new device** → **Show code**. A six-digit code and a QR code appear.
3. On the phone: **Devices** → **Pair a new device**: scan the QR code or type the code. The paired device is remembered.

### Help and licenses

- Support: faisoftware.support@gmail.com
- [Privacy policy](https://mrfedai.github.io/fai_privacy/share/)
- Licenses of the open source components are in the app: Settings → About → Licenses. The file is installed too (`LISANSLAR.txt`).
