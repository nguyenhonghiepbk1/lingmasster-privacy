# Chính Sách Quyền Riêng Tư / Privacy Policy — LinguaMaster

**Ngày cập nhật / Effective Date:** 2026-12-29  
**Ứng dụng / Application:** LinguaMaster (`com.hiepnguyen.linguamaster`)

## Tiếng Việt

### 1. Cam kết về quyền riêng tư
LinguaMaster được thiết kế theo nguyên tắc **hoạt động ngoại tuyến (Offline-First)** và tôn trọng quyền riêng tư của người học. Ứng dụng **không yêu cầu tạo tài khoản**, **không chứa quảng cáo**, và **không thu thập, lưu trữ hoặc chia sẻ dữ liệu cá nhân của bạn** lên máy chủ bên ngoài.

### 2. Dữ liệu lưu trữ cục bộ trên thiết bị
Toàn bộ dữ liệu học tập chỉ được lưu trực tiếp trên thiết bị bằng Android Room SQLite và SharedPreferences, bao gồm:
- Tiến độ ôn tập Spaced Repetition (SM-2), lịch sử Quiz, kết quả đánh giá CEFR, chuỗi ngày học và mục tiêu hàng ngày.
- Kết quả luyện tập 4 kỹ năng, phát âm, bản nháp bài viết, điểm tự đánh giá rubric và kết quả bài thi cuối cấp CEFR (A1–C2).
- Các thẻ từ vựng hoặc ngữ pháp do người dùng tự tạo.
- Cài đặt Text-to-Speech (UK/US), tốc độ đọc, lịch nhắc nhở học tập và khung giờ yên tĩnh.

Bạn có thể xóa toàn bộ dữ liệu bằng cách chọn **Xóa dữ liệu ứng dụng** trong Cài đặt Android hoặc gỡ cài đặt ứng dụng.

### 3. Quyền truy cập hệ thống
Ứng dụng chỉ yêu cầu các quyền tối thiểu phục vụ tính năng học tập:
- **Thông báo (`POST_NOTIFICATIONS`) và rung (`VIBRATE`)**: Gửi nhắc nhở học tập theo lịch do bạn tự bật và tùy chỉnh.
- **Khởi động cùng thiết bị (`RECEIVE_BOOT_COMPLETED`)**: Khôi phục lịch nhắc nhở sau khi thiết bị khởi động lại.

Ứng dụng không yêu cầu quyền truy cập Internet, vị trí, danh bạ, micro, máy ảnh hoặc bộ nhớ ngoài rộng.

### 4. Sao lưu và khôi phục
- **Sao lưu thủ công bằng tệp JSON**: Khi bạn chọn *Xuất bản sao lưu* hoặc *Khôi phục từ tệp*, ứng dụng sử dụng trình chọn tệp chuẩn của Android để đọc hoặc ghi đúng tệp `.json` do bạn chọn. Tệp thuộc toàn quyền kiểm soát của bạn và không được gửi đến nhà phát triển.
- **Android Auto Backup**: Nếu tính năng sao lưu của Android được bật, hệ thống có thể sao lưu cơ sở dữ liệu học tập và tùy chọn nhắc nhở theo cơ chế mã hóa của Google để khôi phục tiến độ khi đổi thiết bị. Nhà phát triển không thể truy cập bản sao lưu này.

### 5. Dịch vụ bên thứ ba và quảng cáo
LinguaMaster không tích hợp SDK quảng cáo, công cụ phân tích hành vi hoặc thư viện theo dõi. Tính năng phát âm sử dụng công cụ Text-to-Speech có sẵn trên thiết bị Android.

### 6. Quyền riêng tư trẻ em
LinguaMaster cung cấp nội dung giáo dục tiếng Anh lành mạnh và không chủ ý thu thập thông tin cá nhân của người dùng ở mọi độ tuổi.

### 7. Liên hệ
Nếu bạn có câu hỏi về chính sách này, vui lòng liên hệ qua địa chỉ email hỗ trợ nhà phát triển được hiển thị trên trang Google Play của LinguaMaster.

---

## English

### 1. Privacy Commitment
LinguaMaster is built with an **Offline-First** architecture designed to protect your privacy. The app **does not require account registration**, **contains no advertisements**, and **does not collect, transmit, or share personal data** with external servers or third parties.

### 2. Local On-Device Storage
All learning data is stored exclusively on your device using Android Room SQLite storage and SharedPreferences, including:
- Spaced Repetition (SM-2) review schedules, quiz history, CEFR placement results, daily study streaks, and study goals.
- Four-skill and pronunciation practice progress, writing drafts, rubric self-assessment scores, and CEFR End-of-Level Test badges.
- Custom vocabulary and grammar flashcards created by you.
- Text-to-Speech accent (UK/US), playback speed, study reminders, and quiet hours.

You can erase all locally stored data at any time by clearing the app's storage in Android Settings or uninstalling the app.

### 3. System Permissions Used
The app requests only the minimum permissions necessary for its core study reminder features:
- **Notifications (`POST_NOTIFICATIONS`) and Vibration (`VIBRATE`)**: Used to deliver study reminders on the schedule you configure.
- **Run at Startup (`RECEIVE_BOOT_COMPLETED`)**: Used to reschedule enabled local study reminders after your device restarts.

The app does not request Internet access, location, contacts, microphone, camera, or broad external storage permissions.

### 4. Backup and Restore
- **Manual Offline JSON Backup**: When you choose *Export Backup* or *Restore from File* in Settings, the app uses Android's built-in Storage Access Framework to read or write only the `.json` file you explicitly select. The backup remains under your control and is never transmitted to the developer.
- **Android Auto Backup**: If Android Auto Backup is enabled, Android may back up your local study database and reminder preferences through Google's standard encrypted backup system to restore progress when switching devices. The developer cannot access this backup.

### 5. Third-Party Services and Advertising
LinguaMaster does not include advertising SDKs, third-party analytics, or user-tracking libraries. Pronunciation playback relies on the local Text-to-Speech engine provided by your Android device.

### 6. Children's Privacy
LinguaMaster provides educational English content and does not knowingly collect personal information from users of any age.

### 7. Contact
If you have questions about this Privacy Policy, please contact the developer using the support email address listed on the LinguaMaster Google Play Store page.
