# OpenLens Privacy Policy

[English](#english) · [Türkçe](#türkçe)

---

## English

**Effective date:** 14 December 2026 · **App:** OpenLens (`com.atelabs.openlens`) · **Developer:** atelabs

### About OpenLens
OpenLens is developed by **atelabs** and is:
- **Free and non-profit** — no ads, no subscriptions, no in-app purchases and no commercial purpose.
- **No data collection** — no personal data, analytics or telemetry. Video only travels between your devices on your local Wi-Fi network.
- **Open source** — released under the MIT License. The source code is public at https://github.com/atelabs/OpenLens, so anyone can read it and contribute.

### Summary
OpenLens collects **no personal data**. It has **no user accounts, no analytics, no tracking or advertising SDKs, no ads and no cloud servers**. The developer never receives, sees or stores your video or any information about you.

### What the app does with your camera
- In Camera mode, OpenLens captures live video from your device's camera and sends it **only over your local Wi-Fi network, directly to your other device** running OpenLens in Display mode.
- Video is transmitted in real time and is **never recorded, saved to storage, uploaded or sent to the internet** or to any third party.
- OpenLens does **not** record or transmit audio. Besides video, your devices only exchange technical control messages, such as flashlight on/off, lens, resolution, frame rate, tap-to-focus position, focus lock, zoom level and connection checks. These also stay on your local network.

### Connecting devices
- A device in Camera mode announces itself on your local network so Display devices can find it. The announcement contains the device model name (for example "Pixel 9"), its local IP address and how many viewers are connected.
- A Display never connects on its own. When you tap **Connect**, it sends the Camera its device model name and a random connection ID created by the app. The Camera shows the model name in an approval prompt, and nothing is streamed until you allow the request on the Camera device. Each new connection needs a new approval.
- The random connection ID only identifies the app installation to your own Camera device, so a viewer that briefly loses Wi-Fi can resume without asking again. It is not linked to you, your account or any hardware identifier, and it is never sent anywhere else.

### Data stored on your device
OpenLens keeps a few settings on your device only: theme, anti-flicker setting, display preferences (mirror, flip, rotation, fit/fill, guide line), whether you have seen the quick start guide, the last IP address you typed for a manual connection, and the random connection ID described above. Your language choice is stored by Android. This data never leaves your device and is deleted when you uninstall the app or clear its data. It is excluded from cloud backups.

### Permissions and why they are needed
| Permission | Why |
|---|---|
| `CAMERA` | To capture the live video you choose to stream in Camera mode. Requested only when you open Camera mode. |
| `INTERNET` | Required by Android to open network sockets — used **only** for the direct local Wi-Fi connection between your two devices. No internet servers are contacted. |
| `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` | To find your device's local Wi-Fi address and show it on the Camera screen for connecting. |
| `CHANGE_WIFI_MULTICAST_STATE` | To let the two devices discover each other on the local network (UDP broadcast beacon and mDNS / DNS-SD). |
| `NEARBY_WIFI_DEVICES` (Android 13+) | To discover OpenLens cameras on the same Wi-Fi network. Declared with `neverForLocation`: it is **never** used to determine your location. |

### Legal basis, KVKK and GDPR
Because OpenLens does not collect, process on its servers, or transfer any personal data, the developer is not a data controller of any data about you under **Turkish Personal Data Protection Law No. 6698 (KVKK)** or the **EU General Data Protection Regulation (GDPR)**. All processing happens locally on devices you control and at your request. No data is transferred abroad or shared with third parties. This policy also follows the **Google Play User Data policy**.

### Children
OpenLens does not knowingly collect any data from anyone, including children.

### Your rights
Since no personal data is collected, there is nothing for the developer to access, correct, export or delete. You can remove all locally stored settings at any time by uninstalling the app or clearing its data in Android Settings.

### Changes and contact
If this policy changes, the updated version will be published with the app and on its store listing, with a new effective date. For questions, contact atelabs via the contact details on OpenLens's Google Play listing or open an issue at https://github.com/atelabs/OpenLens.

---

## Türkçe

**Yürürlük tarihi:** 14 Aralık 2026 · **Uygulama:** OpenLens (`com.atelabs.openlens`) · **Geliştirici:** atelabs

### OpenLens hakkında
OpenLens, **atelabs** tarafından geliştirilmiştir ve:
- **Ücretsizdir ve kâr amacı gütmez** — reklam, abonelik, uygulama içi satın alma veya ticari bir amaç içermez.
- **Veri toplamaz** — hiçbir kişisel veri, analiz veya telemetri toplanmaz. Görüntü yalnızca yerel Wi-Fi ağınızda cihazlarınız arasında aktarılır.
- **Açık kaynaklıdır** — MIT lisansı ile yayımlanır. Kaynak kodları https://github.com/atelabs/OpenLens adresindedir; herkes inceleyebilir ve katkıda bulunabilir.

### Özet
OpenLens **hiçbir kişisel veri toplamaz**. **Kullanıcı hesabı, analiz aracı, izleme veya reklam SDK'sı, reklam ve bulut sunucusu yoktur.** Geliştirici, görüntülerinizi veya sizinle ilgili hiçbir bilgiyi almaz, görmez ve saklamaz.

### Uygulama kameranızla ne yapar
- Kamera modunda OpenLens, cihazınızın kamerasından canlı görüntü alır ve bunu **yalnızca yerel Wi-Fi ağınız üzerinden, doğrudan** Ekran modunda OpenLens çalıştıran **diğer cihazınıza** gönderir.
- Görüntü gerçek zamanlı iletilir; **asla kaydedilmez, depolanmaz, yüklenmez, internete veya üçüncü kişilere gönderilmez.**
- OpenLens ses **kaydetmez ve iletmez**. Cihazlarınız arasında görüntü dışında yalnızca teknik kontrol mesajları paylaşılır: fener açma/kapama, lens, çözünürlük, kare hızı, dokunarak odaklama noktası, odak kilidi, yakınlaştırma düzeyi ve bağlantı kontrolleri gibi. Bunlar da yerel ağınızda kalır.

### Cihazların bağlanması
- Kamera modundaki cihaz, Ekran cihazlarının onu bulabilmesi için yerel ağınızda kendini duyurur. Bu duyuruda cihazın model adı (ör. "Pixel 9"), yerel IP adresi ve bağlı izleyici sayısı bulunur.
- Ekran cihazı hiçbir zaman kendiliğinden bağlanmaz. **Bağlan**'a dokunduğunuzda Kamera cihazına kendi model adını ve uygulamanın oluşturduğu rastgele bir bağlantı kimliğini gönderir. Kamera, model adını bir onay penceresinde gösterir; siz Kamera cihazında izin verene kadar hiçbir görüntü aktarılmaz. Her yeni bağlantı yeniden onay ister.
- Rastgele bağlantı kimliği, uygulama kurulumunu yalnızca sizin Kamera cihazınıza tanıtır; böylece Wi-Fi'si kısa süre kopan bir izleyici yeniden onay istemeden devam edebilir. Bu kimlik sizinle, bir hesapla veya herhangi bir donanım kimliğiyle ilişkilendirilmez ve başka hiçbir yere gönderilmez.

### Cihazınızda saklanan veriler
OpenLens yalnızca cihazınızda birkaç ayar tutar: tema, titreme önleme ayarı, ekran tercihleri (aynalama, dikey çevirme, döndürme, sığdır/doldur, kılavuz çizgisi), hızlı başlangıç kılavuzunu görüp görmediğiniz, elle bağlantı için girdiğiniz son IP adresi ve yukarıda açıklanan rastgele bağlantı kimliği. Dil seçiminiz Android tarafından saklanır. Bu veriler cihazınızdan asla çıkmaz, uygulamayı kaldırdığınızda veya verilerini temizlediğinizde silinir ve bulut yedeklerine dahil edilmez.

### İzinler ve kullanım amaçları
| İzin | Amaç |
|---|---|
| `CAMERA` | Kamera modunda yayınlamayı seçtiğiniz canlı görüntüyü almak için. Yalnızca Kamera modunu açtığınızda istenir. |
| `INTERNET` | Android'in ağ bağlantısı açabilmesi için gereklidir; **yalnızca** iki cihazınız arasındaki doğrudan yerel Wi-Fi bağlantısı için kullanılır. Hiçbir internet sunucusuna bağlanılmaz. |
| `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` | Cihazınızın yerel Wi-Fi adresini bulup bağlantı için Kamera ekranında göstermek için. |
| `CHANGE_WIFI_MULTICAST_STATE` | İki cihazın yerel ağda birbirini bulabilmesi (UDP yayın sinyali ve mDNS / DNS-SD) için. |
| `NEARBY_WIFI_DEVICES` (Android 13+) | Aynı Wi-Fi ağındaki OpenLens kameralarını bulmak için. `neverForLocation` ile tanımlanmıştır: konumunuzu belirlemek için **asla** kullanılmaz. |

### Hukuki dayanak, KVKK ve GDPR
OpenLens hiçbir kişisel veriyi toplamadığı, sunucularında işlemediği ve aktarmadığı için geliştirici, **6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK)** ve **AB Genel Veri Koruma Tüzüğü (GDPR)** kapsamında sizinle ilgili herhangi bir verinin veri sorumlusu değildir. Tüm işlemler, sizin kontrolünüzdeki cihazlarda ve sizin talebinizle yerel olarak gerçekleşir. Hiçbir veri yurt dışına aktarılmaz veya üçüncü kişilerle paylaşılmaz. Bu politika **Google Play Kullanıcı Verileri politikasına** da uygundur.

### Çocuklar
OpenLens, çocuklar dahil hiç kimseden bilerek veri toplamaz.

### Haklarınız
Hiçbir kişisel veri toplanmadığından, geliştiricinin erişebileceği, düzeltebileceği, aktarabileceği veya silebileceği bir veri yoktur. Cihazınızda saklanan tüm ayarları, uygulamayı kaldırarak veya Android Ayarları'ndan uygulama verilerini temizleyerek dilediğiniz zaman silebilirsiniz.

### Değişiklikler ve iletişim
Bu politika değişirse güncel sürüm, yeni yürürlük tarihiyle birlikte uygulamada ve mağaza sayfasında yayımlanır. Sorularınız için OpenLens'in Google Play sayfasındaki atelabs iletişim bilgilerini kullanabilir veya https://github.com/atelabs/OpenLens adresinde bir kayıt (issue) açabilirsiniz.
