# Chính Sách Quyền Riêng Tư — Mil-Geo Geodesy

**Cập nhật lần cuối:** 02/12/2026  
**Tên ứng dụng:** Mil-Geo Geodesy (`vn.edu.sqpb.milgeo`)  
**Đơn vị phát hành / Tác giả:** MIL-GEO Development Team  

---

## 1. Giới thiệu
Ứng dụng **Mil-Geo Geodesy** là công cụ tính toán trắc địa, chuyển đổi hệ tọa độ (WGS-84 ↔ VN-2000), định vị GNSS và quản lý điểm/tuyến thực địa hoạt động theo nguyên tắc **ưu tiên ngoại tuyến (Offline-First)**. Chúng tôi tôn trọng tuyệt đối quyền riêng tư và tính bảo mật dữ liệu của người dùng.

---

## 2. Dữ liệu ứng dụng truy cập và mục đích sử dụng

### 2.1. Dữ liệu vị trí (Location Data)
- **Quyền sử dụng:** `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `FOREGROUND_SERVICE_LOCATION`.
- **Mục đích:**
  - Hiển thị tọa độ GNSS/VN-2000 hiện tại của người dùng trên bản đồ thực địa.
  - Ghi tuyến đường hành quân/khảo sát liên tục khi màn hình tắt (thông qua dịch vụ nền `GpsTrackingService` kèm thông báo hiển thị rõ ràng).
  - Hỗ trợ tính toán các bài toán trắc địa trực tiếp trên thiết bị.
- **Lưu trữ & chia sẻ:** Tọa độ được xử lý và lưu trữ **cục bộ trên thiết bị**. Ứng dụng **không** thu thập, **không** gửi dữ liệu vị trí về máy chủ của nhà phát triển và **không** bán hay chia sẻ dữ liệu vị trí cho bên thứ ba.

### 2.2. Dữ liệu tệp tin & bộ nhớ (Files and Documents)
- **Quyền / Cơ chế sử dụng:** Sử dụng trình chọn tệp hệ thống Android (`ACTION_OPEN_DOCUMENT` / `MediaStore`) và quyền đọc/ghi bộ nhớ tương thích các phiên bản Android cũ (`API <= 32`).
- **Mục đích:** Cho phép người dùng chủ động xuất hoặc nhập các tệp bản đồ/tọa độ (`.milgeo`, `.kml`, `.gpx`, `.geojson`, `.csv`, `.json`, `.pdf`, `.milgeo-sec`) phục vụ công việc chuyên môn.

### 2.3. Thông báo (Notifications)
- **Quyền sử dụng:** `POST_NOTIFICATIONS` (Android 13+).
- **Mục đích:** Hiển thị thông báo trạng thái bắt buộc khi tính năng ghi tuyến GPS chạy nền đang hoạt động, giúp người dùng kiểm soát và dừng ghi tuyến bất cứ lúc nào.

### 2.4. Kết nối mạng (Network Access)
- **Quyền sử dụng:** `INTERNET`, `ACCESS_NETWORK_STATE`.
- **Mục đích:** Chỉ dùng để tải lớp bản đồ nền công khai (như OpenStreetMap/vệ tinh trực tuyến khi người dùng sử dụng bản đồ online ở chế độ thông thường). Không truyền dữ liệu người dùng hoặc thông tin cá nhân lên máy chủ phân tích hay quảng cáo.

---

## 3. Lưu trữ cục bộ & Bảo mật dữ liệu
- Ứng dụng không yêu cầu đăng ký tài khoản đám mây.
- Mọi dữ liệu dự án, nhật ký tính toán, điểm/tuyến tọa độ đều lưu cục bộ trên máy.
- Ứng dụng tắt cơ chế sao lưu tự động lên đám mây Android (`android:allowBackup="false"`) và chỉ cho phép kết nối mã hóa HTTPS (`usesCleartextTraffic="false"`).
- Người dùng có toàn quyền xóa dữ liệu cục bộ bằng cách xóa từng mục trong ứng dụng hoặc gỡ cài đặt / xóa dữ liệu ứng dụng trong phần Cài đặt của Android.

---

## 4. Dịch vụ bên thứ ba
Ứng dụng sử dụng **Google Play Services Location** (`com.google.android.gms:play-services-location`) để tối ưu hóa độ chính xác định vị GNSS trên thiết bị hỗ trợ. Việc xử lý định vị ở tầng hệ điều hành tuân theo chính sách bảo mật của Google. Ứng dụng **không tích hợp SDK quảng cáo** và **không tích hợp SDK theo dõi hành vi người dùng**.

---

## 5. Quyền riêng tư của trẻ em
Ứng dụng là công cụ kỹ thuật trắc địa chuyên dụng, không hướng tới trẻ em dưới 13 tuổi và không cố ý thu thập thông tin cá nhân từ trẻ em.

---

## 6. Thay đổi chính sách & Liên hệ
Khi có cập nhật về tính năng hoặc quyền truy cập, chính sách này sẽ được cập nhật kèm ngày sửa đổi mới nhất ở đầu trang.

Mọi thắc mắc về quyền riêng tư hoặc hỗ trợ kỹ thuật, vui lòng liên hệ qua email hỗ trợ nhà phát triển được niêm yết trên trang Google Play của ứng dụng.

---

# Privacy Policy — Mil-Geo Geodesy (English)

**Last Updated:** December 2, 2026  
**App Name:** Mil-Geo Geodesy (`vn.edu.sqpb.milgeo`)  

1. **Overview:** Mil-Geo Geodesy is an offline-first geodetic computation and GNSS field-surveying application. We do not operate user accounts, ads, or analytics trackers.
2. **Location Data:** Precise and approximate location permissions (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `FOREGROUND_SERVICE_LOCATION`) are used solely on-device to display real-time coordinates (WGS-84 / VN-2000), compute geodetic tasks, and record continuous GPS tracks when screen is off (with an active, visible foreground notification). Location data is stored locally on your device and is never transmitted to developer servers or third parties.
3. **Files & Storage:** System file pickers and MediaStore APIs are used only when the user explicitly imports or exports project/GIS files (`.milgeo`, `.kml`, `.gpx`, `.geojson`, `.csv`, `.json`, `.pdf`, `.milgeo-sec`).
4. **Notifications:** Used solely for the foreground GPS tracking status notification on Android 13+.
5. **Data Security:** Cloud auto-backup is disabled (`allowBackup="false"`), cleartext HTTP traffic is blocked (`usesCleartextTraffic="false"`), and user data remains under the user's local control on the device.
6. **Children's Privacy:** This technical application is not directed to children under 13.
