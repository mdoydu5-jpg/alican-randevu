# Alican Hair Stylist randevu sitesi: kurulum

Bilgisayardan yapmak daha rahattır. Telegram, ayrı hat ve mesaj ücreti yoktur. Cloudflare menü adları zamanla biraz değişebilir.

## 1. Cloudflare
1. https://dash.cloudflare.com adresinde ücretsiz hesap aç. Hesap Ali'nin adına olursa site de onun olur.
2. **Storage & Databases > D1** bölümünde `berber` adlı bir veritabanı oluştur. İçine bir şey yazma, tabloları site kendi kurar.
3. **Workers & Pages > Create** ile yeni bir Worker oluştur. Verdiğin ad site adresinin başı olur: `alican-randevu` yazarsan `alican-randevu.hesapadi.workers.dev`.
4. **Edit code** de, içindeki her şeyi sil, `worker.js` dosyasının tamamını yapıştır ve **Deploy** de.

## 2. Worker ayarları
Worker'ın **Settings** ve **Bindings** bölümlerinden:

| Ne | Adı (aynen yaz) | Değeri |
|---|---|---|
| D1 database binding | `DB` | `berber` veritabanı |
| Secret | `PANEL_SIFRE` | Ali'nin panel şifresi, en az 8 karakter, tahmin edilmesi zor |
| Cron trigger | | `*/5 * * * *` |

Cron eklenmezse hatırlatmalar gelmez.

## 3. Ali'nin iPhone'u
1. Safari'de site adresinin sonuna `/panel` ekleyip aç.
2. **Paylaş > Ana Ekrana Ekle** de. iPhone bildirime yalnızca bu şekilde izin verir (iOS 16.4 ve üstü).
3. Ana ekrandaki yeni simgeden aç, şifreyle gir.
4. **Bildirimleri aç**'a bas, izin ver. "Bildirimler açık" diye bir deneme bildirimi gelmeli.
5. **Dükkân bilgileri, saatler ve fiyatlar** bölümünden gerçek bilgileri gir.

## 4. Deneme
Siteden kendi numaranla randevu al. Ali'nin telefonuna bildirim düşmeli, saat sitede "Dolu" görünmeli. Sonra iptal et.

## Müşteriye hatırlatma
- **Android:** Randevudan sonra "1 saat önce bana bildirim gönder" butonuna basıp izin verir.
- **iPhone:** "Takvime ekle" butonuna basıp kaydeder, takvim 1 saat önce uyarır.
- **İkisine de basmadıysa:** Ali'ye 1 saat kala bildirim gelir, panelden WhatsApp'la hatırlatabilir.

## Alan adı (isteğe bağlı, ücretli)
Alan adını Cloudflare hesabına ekle, Worker'ın **Domains** bölümünden bağla. Bunu Ali bildirimleri açmadan önce yap; sonra yaparsan 3. adımı yeni adreste tekrarla.

## Bilinmesi gerekenler
- Aynı saate usta sayısı kadar randevu alınır. Ustalar ve hizmetler panelden eklenip çıkarılır.
- Randevu saatine 90 dakikadan az kala alınan randevular için ayrıca hatırlatma gitmez.
- Kayıtlar 90 gün sonra silinir.
