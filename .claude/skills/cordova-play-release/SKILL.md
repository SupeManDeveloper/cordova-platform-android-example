---
name: cordova-play-release
description: Build và release 1 app Cordova (game hoặc app thường trong hệ sinh thái này, vd chibi-wallet, flappy-sontinh-thuytinh, memory-quest) thành bản AAB để nộp Google Play Console. Dùng ngay khi user nói "build cordova", "build bản android", "build release", "lên Play Console", "làm 1 bản cho app/game X", hoặc khi Play Console báo lỗi dạng "Mã phiên bản X đã được sử dụng/bị reject. Hãy thử mã phiên bản khác" / "App stability" / bị từ chối sau khi nộp. Luôn dùng skill này thay vì tự đoán lệnh cordova, vì có quy tắc version RẤT dễ làm sai nếu không biết.
---

# Cordova → Google Play release

## Bối cảnh repo

Repo này (`cordova-platform-android-example`) là 1 cái vỏ Cordova DÙNG CHUNG cho nhiều app khác nhau. Mỗi app = 1 branch riêng (`feature/chibi-wallet`, `feature/flappy-sontinhthuytinh-app`, `feature/memory-quest`...). Mỗi branch tự có `config.xml` (id/name/version/versionCode riêng), `package.json` riêng, `www/` riêng. Trước khi làm gì, `git branch --show-current` để chắc đang ở đúng branch của app cần build; nếu chưa có branch cho app đó thì hỏi user trước khi tạo mới.

Phần lớn các app game lấy nguồn từ Nx monorepo `games/` (xem skill `game-multi-channel-build`). App không phải game (vd chibi-wallet) build trực tiếp từ repo riêng của nó.

## Quy tắc version — ĐỌC KỸ TRƯỚC KHI ĐỘNG VÀO config.xml

`config.xml` có `version="x.y.z"` và `android-versionCode="NNNNN"`. **KHÔNG được tự ý bump 2 giá trị này** khi chỉ được yêu cầu "build 1 bản" / "build lại". Lý do: versionCode phải tăng dần mãi mãi trên Play Console, bump bừa sẽ làm lệch số so với thực tế đã nộp.

Chỉ bump khi:
- User yêu cầu rõ ràng ("bump version", "lên bản mới").
- Play Console trả lỗi kiểu *"Mã phiên bản 10104 đã được sử dụng. Hãy thử một mã phiên bản khác."* hoặc báo app bị reject/crash sau khi nộp — đây là tín hiệu ĐƯỢC PHÉP tự bump ngay, không cần hỏi lại (user đã xác nhận bản cũ từng nộp thật).

Khi bump: tăng `android-versionCode` lên ít nhất 1 (thường +1), và tăng patch của `version` (vd `1.1.4` → `1.1.5`). Đồng bộ luôn `version` trong `package.json` của repo cordova cho khỏi lệch (2 file này hay bị trôi nhau nếu chỉ sửa 1 chỗ — kiểm tra cả hai).

## Quy trình build (app game từ monorepo `games/`)

1. Build web app ở mode `cordova` (base path rỗng, khác mode web/pwa/itch):
   ```bash
   cd /home/dragolhuntor/Projects/Personals/games
   npx nx run <app-name>:build:cordova
   ```
   Output nằm ở `apps/<app-name>/dist-cordova/`.

2. Thay **sạch** `www/` của repo cordova bằng output vừa build — KHÔNG merge đè lên www cũ, vì asset/font cũ đã xoá bên nguồn sẽ còn sót lại trong www và lẫn vào bản build (đã từng xảy ra: đổi font nhưng font cũ vẫn còn trong www vì chỉ copy đè, không xoá trước):
   ```bash
   cd /home/dragolhuntor/Projects/Personals/cordova-platform-android-example
   rm -rf www
   cp -r /home/dragolhuntor/Projects/Personals/games/apps/<app-name>/dist-cordova www
   ```

3. Prepare lại platform từ đầu (tránh cache gradle/plugin cũ):
   ```bash
   rm -rf platforms plugins
   cordova prepare android
   ```

4. Verify trước khi build — 2 chỗ này PHẢI khớp `config.xml`, nếu lệch nghĩa là app id/version bị cấu hình sai từ đâu đó:
   ```bash
   grep PACKAGE_NAMESPACE platforms/android/cdv-gradle-config.json
   grep -n "versionName\|versionCode" platforms/android/app/src/main/AndroidManifest.xml
   ```

5. Build release (cần set SDK path, máy này cài ở `~/Android/Sdk`):
   ```bash
   export ANDROID_HOME=~/Android/Sdk ANDROID_SDK_ROOT=~/Android/Sdk
   cordova build android --release
   ```
   AAB ra ở `platforms/android/app/build/outputs/bundle/release/app-release.aab`.

## Ký AAB — KHÔNG được tự làm thay user

`build.gradle` của Cordova có `signingConfigs.release` nhưng password rỗng (`keyPassword = ""`, `storePassword = ""`) trừ khi có file `release-signing.properties` riêng — nghĩa là AAB build ra **chưa được ký thật**. Kiểm tra nhanh: nếu không thấy file `*signing*.properties` nào trong `platforms/android/`, coi như chưa ký.

Không bao giờ tự nhập hay đoán mật khẩu keystore. Luôn đưa user lệnh để họ tự chạy:
```bash
cd /home/dragolhuntor/Projects/Personals/cordova-platform-android-example
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 \
  -keystore release-key.keystore \
  platforms/android/app/build/outputs/bundle/release/app-release.aab \
  release
```
(alias `release`, file `release-key.keystore` ở root repo.)

**Mỗi app PHẢI có 1 file keystore RIÊNG, khác nhau — đã verify thật: `release-key.keystore` tuy trùng tên nhưng là file binary khác hẳn nhau (hash khác) và được commit riêng trên từng branch `feature/chibi-wallet`/`feature/flappy-sontinhthuytinh-app`/`feature/memory-quest`.** Lý do bắt buộc: Google Play khoá vĩnh viễn signing key với package name ngay từ lần nộp đầu tiên (Play App Signing) — dùng chung 1 key cho nhiều app cũng làm được về mặt kỹ thuật nhưng là rủi ro bảo mật (lộ key 1 app là lộ luôn mọi app khác) và đi ngược thông lệ. Nếu tạo branch cho app MỚI, KHÔNG được copy `release-key.keystore` từ branch khác sang — luôn tự generate keystore mới (lệnh trong `README.md`: `keytool -genkey -v -keystore release-key.keystore -keyalg RSA -keysize 2048 -validity 10000 -alias release`) và để user tự đặt mật khẩu (không tự nhập/đoán password, giống quy tắc ký AAB ở trên).

## Icon/splash (chỉ cần khi đổi logo hoặc app mới)

Nếu đây là branch app mới, hoặc icon/splash vừa đổi, sinh lại asset Android bằng `cordova-res` trước bước `cordova prepare android` (đọc icon nguồn từ `resources/` ở root repo):
```bash
npx cordova-res android --force
```
Không cần chạy lại mỗi lần build nếu icon/splash không đổi.

## Sau khi build

Commit những gì thay đổi (thường là `www/`, `config.xml`, `package.json` — KHÔNG commit `platforms/`/`plugins/` nếu đang bị gitignore, kiểm tra `git status` trước khi add) rồi push lên đúng branch của app. Nếu `git push` báo lỗi credential (`could not read Username for 'https://github.com'`) — đây là cache credential hết hạn, không phải lỗi thật; báo user tự chạy `git push`, không cố tự xử lý auth.

Nếu đây là app lần đầu nộp Play Console, hoặc app chưa có link Privacy Policy, nhắc user cần link đó trước khi submit — xem skill `app-privacy-policy-page` (ở repo `nodejs-bun-template`). Nếu app có dùng AdMob, xem thêm skill `admob-cordova-setup`.
