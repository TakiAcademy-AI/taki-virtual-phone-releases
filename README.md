# TAKI Virtual Phone

**Quản lý và điều khiển nhiều điện thoại Android ảo trên một màn hình** — dành cho đội kiểm thử phần mềm: mỗi máy có dữ liệu, proxy và quyền điều khiển riêng; bấm một lần là thao tác đồng loạt trên mọi máy.

[![Phiên bản](https://img.shields.io/github/v/release/TakiAcademy-AI/taki-virtual-phone-releases?label=phi%C3%AAn%20b%E1%BA%A3n)](https://github.com/TakiAcademy-AI/taki-virtual-phone-releases/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/TakiAcademy-AI/taki-virtual-phone-releases/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i)](https://github.com/TakiAcademy-AI/taki-virtual-phone-releases/releases)
![Nền tảng](https://img.shields.io/badge/n%E1%BB%81n%20t%E1%BA%A3ng-Windows%20%7C%20Linux%20%7C%20macOS%20(s%E1%BA%AFp%20c%C3%B3)-0b57d0)

![4 máy Android 14 thật chạy song song, mỗi máy một proxy riêng, điều khiển đồng loạt trong một màn hình](images/01-dieu-khien-nhieu-may.png)

<sub>Ảnh chụp thật: 4 máy Android 14 chạy cùng lúc trên một máy Windows. TAKI-01 và TAKI-03 đi qua proxy QA-A, TAKI-02 và TAKI-04 đi qua proxy QA-B; Chrome và Google Maps (vị trí GPS giả lập tại Hà Nội) tải dữ liệu thật qua proxy của từng máy.</sub>

## Tải về

| Hệ điều hành | Tệp cài đặt | Ghi chú |
|---|---|---|
| **Windows 10/11** (64-bit) | [TAKI-Virtual-Phone-1.0.1-win-x64.exe](https://github.com/TakiAcademy-AI/taki-virtual-phone-releases/releases/download/v1.0.1/TAKI-Virtual-Phone-1.0.1-win-x64.exe) | Bộ cài đầy đủ, đã chạy thử với máy Android 14 thật |
| **Linux** (x64) | [TAKI-Virtual-Phone-1.0.1-linux-x64.tar.gz](https://github.com/TakiAcademy-AI/taki-virtual-phone-releases/releases/download/v1.0.1/TAKI-Virtual-Phone-1.0.1-linux-x64.tar.gz) | Bản nén, giải nén là chạy (thử nghiệm) |
| **macOS** (Apple Silicon / Intel) | Sắp có | Bản `.dmg` sẽ được bổ sung vào trang [Releases](https://github.com/TakiAcademy-AI/taki-virtual-phone-releases/releases) |

Mã SHA-256 của từng tệp nằm trong `SHA256SUMS.txt` ở trang phát hành, dùng để kiểm tra tệp tải về còn nguyên vẹn.

## Tính năng chính

### Điều khiển nhiều máy cùng lúc
Xem màn hình trực tiếp của nhiều máy Android trong một lưới (2, 3, 4 hoặc 6 máy mỗi hàng). Chạm, vuốt, gõ chữ tiếng Việt, Quay lại, Home, Đa nhiệm được gửi song song tới mọi máy đang chọn. Có thể giả lập môi trường kiểm thử cho cả nhóm máy: vị trí GPS, chất lượng mạng, mức pin, xoay màn hình.

### Tổng quan và thao tác nhanh
Một trang cho biết bao nhiêu máy đang sẵn sàng, máy nào lỗi, proxy nào có cảnh báo, RAM máy chủ còn bao nhiêu. Bật/tắt tất cả hoặc đo mạng tất cả chỉ với một nút.

![Tổng quan: số máy sẵn sàng, lỗi, cảnh báo proxy và danh sách máy](images/02-tong-quan.png)

### Điều khiển chi tiết từng máy
Màn hình thật của máy được nhúng ngay trong ứng dụng (không mở cửa sổ giả lập riêng). Giữ quyền điều khiển để tránh hai người thao tác cùng lúc trên một máy, gửi văn bản tiếng Việt, cài APK, tạo bản lưu.

![Điều khiển 1 máy: màn hình Google Maps thật và các nhóm nút điều khiển](images/03-dieu-khien-1-may.png)

### Proxy riêng cho từng máy và kiểm chứng đường truyền
Mỗi máy gắn một hồ sơ proxy riêng (HTTP/HTTPS, SOCKS5 khi có GOST). Nút **Đo mạng** kiểm chứng hai chiều rằng lưu lượng của từng máy thật sự đi qua đúng proxy, kèm IP quan sát được. Tài khoản và mật khẩu proxy được cất trong kho bí mật mã hóa, không ghi vào cơ sở dữ liệu.

![Mạng & Proxy: tạo hồ sơ proxy và kết quả kiểm chứng đường truyền từng máy](images/04-mang-proxy.png)

### Cài ứng dụng và truyền tệp hàng loạt
Kéo thả tệp `.apk` để cài song song lên mọi máy đang chọn; mở hoặc gỡ ứng dụng theo tên gói; đẩy tệp từ máy tính vào điện thoại ảo và ngược lại; đồng bộ clipboard.

![Ứng dụng & Tệp: kéo thả APK để cài đồng loạt, truyền tệp và clipboard](images/05-ung-dung-tep.png)

### Kịch bản kiểm thử tự động
Soạn kịch bản từng bước (mở ứng dụng, chạm, kiểm tra chữ trên màn hình…) rồi chạy trên máy đã chọn; theo dõi trạng thái từng tác vụ. Hỗ trợ Appium/UiAutomator2 khi đã cài.

![Kịch bản: soạn các bước kiểm thử và danh sách tác vụ đã chạy](images/06-kich-ban.png)

### Trợ lý AI tiếng Việt
Mô tả việc cần kiểm thử bằng tiếng Việt, trợ lý lập kế hoạch có cấu trúc để bạn duyệt trước khi chạy. AI từ xa **mặc định tắt**: kế hoạch được lập ngay trên máy, không gửi dữ liệu ra ngoài.

![Trợ lý AI: lập kế hoạch kiểm thử từ câu mô tả tiếng Việt](images/07-tro-ly-ai.png)

### Nhật ký kiểm toán
Mọi thao tác (bật/tắt máy, giữ quyền, đổi proxy…) được ghi lại kèm người thực hiện, thời điểm và mã yêu cầu; xuất CSV đã che thông tin bí mật.

![Báo cáo: nhật ký kiểm toán các thao tác](images/08-bao-cao.png)

### Tạo máy mới và kiểm tra môi trường
Tạo điện thoại ảo mới với tên, RAM, proxy tùy chọn; mỗi máy có thư mục dữ liệu độc lập. Màn hình **01 Thiết lập SDK** kiểm tra Android SDK và các công cụ cần thiết, chỉ rõ thứ còn thiếu.

| Tạo máy mới | Kiểm tra Android SDK |
|---|---|
| ![Tạo máy mới](images/09-tao-may-moi.png) | ![Thiết lập SDK](images/10-thiet-lap-sdk.png) |

## Yêu cầu hệ thống

- **Windows 10/11 64-bit** hoặc **Linux x64** (có KVM). macOS sẽ hỗ trợ ở bản sau.
- **RAM:** tối thiểu 8 GB; mỗi máy Android ảo dùng khoảng 2–4 GB.
- **CPU hỗ trợ ảo hóa:** Windows cần bật *Windows Hypervisor Platform* (Bật hoặc tắt tính năng Windows → Windows Hypervisor Platform), Linux cần KVM (`/dev/kvm`).
- **Android SDK** (miễn phí từ Google) để chạy máy ảo thật — xem bước 2 bên dưới. Ứng dụng không kèm sẵn ảnh hệ thống Android.

## Cài đặt

### 1. Cài ứng dụng

**Windows**
1. Tải `TAKI-Virtual-Phone-1.0.1-win-x64.exe` và chạy.
2. Bộ cài chưa được ký số nên Windows SmartScreen có thể cảnh báo: chọn **More info → Run anyway** (Thông tin thêm → Vẫn chạy).
3. Chọn thư mục cài đặt, mở **TAKI Virtual Phone** từ màn hình Desktop hoặc menu Start.

**Linux**
```bash
tar -xzf TAKI-Virtual-Phone-1.0.1-linux-x64.tar.gz
cd TAKI-Virtual-Phone-1.0.1-linux-x64
./taki-virtual-phone
```
Nếu ứng dụng báo lỗi *SUID sandbox* (thường gặp trên Ubuntu 24.04 trở lên), chạy `./taki-virtual-phone --no-sandbox`, hoặc cấp quyền cho tệp sandbox một lần: `sudo chown root:root chrome-sandbox && sudo chmod 4755 chrome-sandbox`.

### 2. Cài Android SDK

Cách đơn giản nhất là cài [Android Studio](https://developer.android.com/studio), sau đó trong **SDK Manager** cài:
- Android SDK Platform-Tools, Android Emulator, Android SDK Command-line Tools
- System image **Android 14 (API 34) – Google APIs – x86_64**

Nếu không dùng Android Studio, có thể tải riêng *Command line tools* rồi chạy:
```bash
sdkmanager "platform-tools" "emulator" "platforms;android-34" "system-images;android-34;google_apis;x86_64"
```
Sau đó đặt biến môi trường `ANDROID_HOME` trỏ tới thư mục SDK (mặc định Windows: `%LOCALAPPDATA%\Android\Sdk`, Linux: `~/Android/Sdk`). Cần **JDK 17** cho `avdmanager`.

Mở ứng dụng → **01 Thiết lập SDK** → **Quét lại môi trường** để kiểm tra. `scrcpy`, `appium` và `gost` là tùy chọn.

### 3. Tạo máy đầu tiên
Vào **04 Tạo máy mới** (hoặc bấm **Tạo nhanh TAKI-01 & TAKI-02** ở trang Tổng quan), rồi bấm **Bật**. Lần khởi động đầu tiên mất 2–3 phút; những lần sau nhanh hơn nhiều. Nên bật lần lượt từng máy.

## Câu hỏi thường gặp

**Dữ liệu và nhật ký nằm ở đâu?**
Windows: `%APPDATA%\TAKI Virtual Phone` • Linux: `~/.config/TAKI Virtual Phone`. Nhật ký dịch vụ ở thư mục `logs/` bên trong (`control.log`, `worker.log`) — gửi kèm hai tệp này khi báo lỗi.

**Ứng dụng có mở cổng ra mạng ngoài không?**
Không. Dịch vụ điều phối và worker chỉ nghe trên `127.0.0.1` (cổng 4010 và 4020). Hai cổng này cần còn trống khi mở ứng dụng.

**Máy ảo bật mãi không lên?**
Kiểm tra màn hình **01 Thiết lập SDK**, bảo đảm đã bật Windows Hypervisor Platform/KVM và máy còn đủ RAM. Nếu máy kẹt ở trạng thái *Đang bật*, bấm **Tắt** rồi **Bật** lại.

**Vì sao Windows/macOS cảnh báo khi mở?**
Bản phát hành hiện chưa được ký số bằng chứng chỉ thương mại. Tệp tải từ trang này có thể đối chiếu mã SHA-256 trong `SHA256SUMS.txt`.

## Mục đích sử dụng

TAKI Virtual Phone được làm cho **kiểm thử phần mềm hợp pháp**: kiểm thử ứng dụng của chính bạn hoặc ứng dụng bạn được phép kiểm thử. Không dùng để vượt qua điều khoản dịch vụ của bên thứ ba.

## Bản quyền

© TAKI Academy. Bộ cài được phân phối miễn phí dưới dạng tệp nhị phân. Danh sách thành phần mã nguồn mở được dùng: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
