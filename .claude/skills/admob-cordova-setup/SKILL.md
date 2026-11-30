---
name: admob-cordova-setup
description: Setup AdMob (plugin admob-plus-cordova) cho 1 app Cordova mới trong hệ sinh thái này, hoặc debug quảng cáo không hiện/lỗi liên quan AdMob trên app Cordova đã có (vd flappy-sontinh-thuytinh, chibi-wallet). Dùng khi user nói "gắn quảng cáo", "setup admob", "ads không hiện", "quảng cáo bị lỗi", "rewarded ad", "interstitial", hoặc khi màn hình quảng cáo bị hở/lộ nội dung app phía sau (lỗi native AdActivity, không phải CSS).
---

# AdMob trên Cordova (admob-plus-cordova)

## Setup từ đầu cho app mới

1. Plugin: `admob-plus-cordova` (xem `cordova.plugins` trong `package.json` của branch app đó):
   ```json
   "cordova": {
     "plugins": {
       "admob-plus-cordova": {
         "APP_ID_ANDROID": "ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"
       },
       "cordova-plugin-local-notification": { "ANDROIDX_CORE_VERSION": "1.12.0" }
     }
   }
   ```
   `APP_ID_ANDROID` lấy từ app riêng tạo trên AdMob console — MỖI app Cordova phải có App ID riêng, không dùng chung giữa các app.

2. `config.xml` cần các preference sau trong `<platform name="android">` (thiếu là build lỗi/ads không load):
   ```xml
   <preference name="PLAY_SERVICES_VERSION" default="23.2.0" />
   <preference name="AndroidXEnabled" value="true" />
   <preference name="GradlePluginKotlinEnabled" value="true" />
   ```

3. Ad unit id (banner/interstitial/rewarded) cũng tạo RIÊNG từng app trên AdMob console, hard-code hoặc qua config trong code game — không tái dùng id của app khác kể cả lúc test nhanh.

4. **Bắt buộc gọi `admob.start()` trước khi dùng bất kỳ loại ad nào** (đặc biệt Rewarded) — plugin không tự start ngầm. Đây là lỗi đã từng gặp thật (thiếu `admob.start()` trước khi gọi Rewarded ad trong flappy-sontinh-thuytinh) nhưng chưa gây lỗi rõ ràng ngay lúc đó nên dễ bị bỏ sót khi review — nếu đang debug "ads không hiện"/"rewarded không load", đây là nghi phạm đầu tiên cần check trước khi đào sâu chỗ khác.

## Pattern flow ad thường dùng trong game ở đây

Quan sát từ flappy-sontinh-thuytinh (không có banner, chỉ 2 flow):
- **Rewarded ad**: gắn vào hành động "revive"/chơi tiếp sau khi thua, user xem xong mới được thưởng (tiếp tục chơi/vật phẩm).
- **Interstitial ad**: trigger qua click vào local notification (không phải trigger giữa các màn chơi) — dùng chung với `cordova-plugin-local-notification`.

Khi thêm app mới, ưu tiên theo đúng 2 pattern này trừ khi user yêu cầu khác (vd thêm banner).

## Ẩn UI liên quan ads ở các bản build KHÔNG phải Cordova

AdMob CHỈ chạy được trong app Cordova thật (có `window.admob` do plugin `admob-plus-cordova` inject vào WebView Android) — các bản build KHÁC của cùng game (web thường, PWA, itch.io, gamecotich.com — xem skill `game-multi-channel-build`) KHÔNG BAO GIỜ có ads hoạt động, vì chạy trong browser bình thường, không có plugin.

Code đã có sẵn flag build-time đúng việc này: `import.meta.env.VITE_ENABLE_CORDOVA === "true"`, set theo build target ngay trong `vite.config.ts` của app (`isCordova = mode === 'cordova'`) — chỉ `true` khi build `cordova`, còn `web`/`pwa`/`itch` luôn `false`. Component `CordovaInit.tsx` (nơi gọi `admob.start()`, đăng ký rewarded/interstitial) đã mount có điều kiện theo đúng flag này ở `main.tsx`/`AppRouter.tsx`:
```tsx
{import.meta.env.VITE_ENABLE_CORDOVA === "true" && <CordovaInit />}
```

QUY TẮC: MỌI UI liên quan tới ads (nút "xem quảng cáo để hồi sinh/nhận thêm", banner, placeholder quảng cáo...) phải tự kiểm tra đúng flag này và ẨN HẲN (không render / không thêm vào UI) khi KHÔNG phải build Cordova — không chỉ dựa vào để hàm gọi ad (`showRewardedAd()`, event `ad:showReward`,...) tự fail-silent. Lý do: nếu không có listener (vì `CordovaInit` không mount ở build web/pwa/itch), nút vẫn hiện, user bấm vào, nút tự disable/đổi alpha chờ phản hồi nhưng KHÔNG CÓ AI trả lời lại — nút bị "treo" vĩnh viễn, trông như app bị lỗi, dù code không throw exception gì.

Ví dụ thực tế đã phát hiện: `apps/flappy-sontinh-thuytinh/src/game/scenes/GameScene.ts` (nút revive trong `showGameOver`) emit `gameEvents.emit("ad:showReward", callback)` nhưng KHÔNG check `import.meta.env.VITE_ENABLE_CORDOVA` trước khi tạo nút — ở bản web/pwa/itch/gamecotich, nút này luôn hiện và luôn bị treo khi bấm vì không có `CordovaInit` lắng nghe event. Khi rà app nào có pattern tương tự (nút tạo trong Phaser `Scene`, không phải component React), đọc trực tiếp `import.meta.env.VITE_ENABLE_CORDOVA` ngay trong file `.ts` đó (Vite inline hằng số này lúc build, không cần qua React) để quyết định có tạo/add nút vào container hay không — không tạo nút ads trong `Scene` nếu flag là `"false"`.

## Lỗi native AdActivity hở viewport (không phải CSS)

AdActivity của AdMob là 1 **Activity Android riêng, native**, không phải WebView/CSS của app — nên "quảng cáo bị hở mép/lộ app phía sau" không sửa được bằng CSS. Nguyên nhân thường gặp: Activity không enforce immersive mode (ẩn status/nav bar) đủ bền — chỉ set 1 lần ở lifecycle callback (`onCreate`/`onResume`) không đủ, hệ thống có thể tự thò thanh bar ra lại khi layout đổi (xoay màn hình, bàn phím, notch...).

Cách đã fix (xem `android-src/FullscreenAdsApplication.java` trong repo này):
- Dùng `ViewTreeObserver.OnGlobalLayoutListener` gắn vào `decorView` của AdActivity, re-enforce immersive mode MỖI LẦN layout thay đổi, không chỉ 1 lần — track qua `WeakHashMap<Activity, OnGlobalLayoutListener>` để gắn lúc `onActivityCreated` và gỡ lúc `onActivityDestroyed` (tránh leak).
- Set `WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS` (từ API 28/Android P) để xử lý vùng notch/cutout, không chỉ status/nav bar thường.

Nếu app mới gặp lại đúng triệu chứng này (hở viền khi hiện ad, lộ nội dung app phía sau), copy nguyên cơ chế `FullscreenAdsApplication.java` này sang thay vì tự nghĩ cách khác — đã verify hoạt động đúng trên chibi-wallet.
