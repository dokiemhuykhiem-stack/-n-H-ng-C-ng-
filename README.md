# Sale-admin — Sổ Bán Hàng & Công Nợ (Android Native)

Dự án Android Native hoàn chỉnh được thống nhất cấu trúc để biên dịch trực tiếp thành tệp cài đặt **`.apk`** thông qua **GitHub Actions** hoặc **Android Studio**, tương thích Android 7.0 đến Android 15 (Samsung Galaxy S25).

## Cấu trúc dự án chuẩn
- `.github/workflows/build-apk.yml`: Quy trình GitHub Actions tự động thiết lập JDK 17, Android SDK, Gradle 8.7 và xuất tệp `app-debug.apk`.
- `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`: Cấu hình Gradle gốc.
- `app/build.gradle.kts`, `app/proguard-rules.pro`: Cấu hình module ứng dụng (`compileSdk = 35`, `targetSdk = 35`, `minSdk = 24`).
- `app/src/main/AndroidManifest.xml`: Khai báo quyền và Activity chính.
- `app/src/main/java/vn/sobanhang/congno/MainActivity.kt`: Mã nguồn Kotlin gốc nhúng `WebView`, hỗ trợ `LocalStorage`, gọi điện (`tel:`), nhắn tin (`sms:`), khôi phục `.json` và chia sẻ xuất tệp `.csv` / `.json`.
- `app/src/main/assets/www/index.html`: Toàn bộ giao diện và logic quản lý đơn hàng bán, thanh toán và công nợ khách hàng.
- `app/src/main/res/`: Tên ứng dụng, giao diện và biểu tượng khởi chạy.

## Hướng dẫn thay thế vào kho GitHub `Sale-admin` và xuất `.apk`
1. Xóa các tệp PWA/Capacitor cũ ở thư mục gốc của kho `Sale-admin` (`capacitor.config.json`, `index.html`, `manifest.json`, `package.json`, `sw.js` và workflow Jekyll cũ trong `.github/workflows/`).
2. Giải nén tệp ZIP này và tải toàn bộ các tệp/thư mục bên trong (bao gồm cả thư mục ẩn `.github`) lên thư mục gốc của kho `Sale-admin` rồi bấm **Commit changes**.
3. Mở tab **Actions** → chọn **Build Android APK** → bấm **Run workflow** (hoặc chờ lượt chạy tự động sau khi commit).
4. Khi lượt chạy báo dấu tích xanh, kéo xuống mục **Artifacts** và tải **`SoBanHangCongNo-APK`** (chứa tệp `app-debug.apk`) về cài đặt lên điện thoại Android.
