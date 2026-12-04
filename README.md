# Morph IPTV (Flutter)

مشغّل IPTV يدعم **Xtream Codes** و **M3U** و **Stalker Portal** بنفس الواجهة الكحلية:
الرئيسية (بانر + صفوف)، القنوات كباقات (مجلدات) بأيقونة لكل باقة، الأفلام، المسلسلات (مع الحلقات)، المفضلة، البحث، وإدارة الحسابات.

## التشغيل
1. ثبّت Flutter 3.22+ ثم من داخل هذا المجلد:
   ```
   flutter create . --org com.morph --project-name morph_iptv
   flutter pub get
   ```
   (الأمر لا يستبدل lib/ ولا pubspec.yaml)
2. **Android** — في `android/app/src/main/AndroidManifest.xml`:
   - قبل `<application` أضف: `<uses-permission android:name="android.permission.INTERNET"/>`
   - داخل وسم `<application` أضف: `android:usesCleartextTraffic="true"` (أغلب سيرفرات IPTV تعمل على http)
3. **iOS** — في `ios/Runner/Info.plist` أضف:
   ```
   <key>NSAppTransportSecurity</key><dict><key>NSAllowsArbitraryLoads</key><true/></dict>
   ```
4. `flutter run`  ثم لبناء APK: `flutter build apk --release`

## الملفات
- `lib/services/xtream.dart` — player_api.php: الدخول، الباقات، القنوات، الأفلام، المسلسلات، الحلقات، بيانات الاشتراك
- `lib/services/stalker.dart` — handshake + get_profile (محاكاة MAG250) + get_all_channels + create_link (قنوات مباشرة فقط)
- `lib/services/m3u.dart` — قراءة M3U من رابط أو نص، والباقات من `group-title`
- `lib/state.dart` — الحسابات (محفوظة محلياً)، التحديث، المفضلة
- `lib/ui/*` — الشاشات والمشغّل (video_player + chewie، يدعم HLS)

## ملاحظات
- لم يُجرَّب الكود على جهاز أو سيرفر حقيقي؛ قد تحتاج بوابات Stalker معيّنة إلى معرّفات إضافية (serial / device_id) في `get_profile`.
- مشاهدة المحتوى تتطلب اشتراكاً صالحاً من مزوّد قانوني.
