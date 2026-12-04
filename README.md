# TA Music

Ứng dụng Flutter phát nhạc trên thiết bị, có giao diện TA Cloud và hỗ trợ phát nhạc nền.

## Xuất APK bằng GitHub Actions

1. Tạo một repository GitHub mới và tải toàn bộ nội dung thư mục dự án này lên repository (giữ nguyên thư mục `.github`).
2. Mở tab **Actions** của repository.
3. Chọn workflow **Build TA Music APK**.
4. Chọn **Run workflow** và xác nhận chạy.
5. Khi workflow hoàn tất thành công, mở lần chạy đó và tải artifact **TA-Music-APK** ở cuối trang. Giải nén artifact để lấy `app-release.apk`.

Workflow tự tạo các tệp Android/Gradle tiêu chuẩn còn thiếu, sau đó biên dịch APK release.

## Lưu ý về TA Cloud

Dự án ZIP ban đầu không có `google-services.json` hoặc cấu hình Firebase tương ứng. Vì vậy bản APK có thể dùng phần phát nhạc cục bộ, nhưng đăng nhập, đồng bộ Firestore và tải nhạc lên Firebase sẽ chưa hoạt động cho đến khi chủ dự án thêm cấu hình Firebase Android và thiết lập Firebase Authentication, Cloud Firestore, và Firebase Storage.

Không đưa khóa bí mật hoặc tệp cấu hình thuộc người khác vào repository công khai.
