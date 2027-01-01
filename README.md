# Orbit RPC cho Windows và Linux

**[Tải Orbit RPC mới nhất](https://github.com/haikamap/CustomRP-Releases/releases/latest)** · Windows x64 và Linux x86-64 · Tiếng Việt và English

Orbit RPC là tên mới của CustomRP Studio. Ứng dụng giúp bạn soạn trạng thái Discord Rich Presence, lưu mẫu, quản lý hai thẻ RPC và tìm game trong thư viện.

## Windows x64

1. Trong **Assets**, chọn tệp ZIP có tên bắt đầu bằng `OrbitRPC-` và kết thúc bằng `-Windows.zip`. Hai mục **Source code** do GitHub tạo chỉ chứa tài liệu của trang tải.
2. Thoát bản cũ ở khay hệ thống rồi giải nén ZIP vào một thư mục riêng.
3. Mở Discord Desktop và chạy **OrbitRPC.exe**. Xem **README.md** trong gói tải để biết cách dùng.

## Linux PC x86-64

Trong **Assets**, chọn một gói phù hợp với hệ điều hành. Bản Linux dùng glibc 2.28 trở lên.

- **Debian hoặc Ubuntu** tải tệp `.deb`, mở terminal trong thư mục tải và chạy `sudo apt install ./customrp-studio_1.3.1_amd64.deb`. Mở **Orbit RPC** từ menu ứng dụng.
- **Bản giải nén chạy ngay** giải nén tệp `-Linux-x86_64.tar.gz`, mở thư mục `OrbitRPC` và chạy `./customrp-studio`. Hướng dẫn chi tiết có trong `README-linux.md`.

Ứng dụng giữ dữ liệu cũ trong `~/.local/share/CustomRP-Studio` hoặc thư mục tương ứng của XDG. Linux hỗ trợ RPC kép, Treo game, Auto Quest cục bộ và Auto Badge. Đăng nhập bằng token, danh sách nhiệm vụ Discord, Auto Video và quét Hoạt động chỉ có trên Windows.

## Console

Vào **Cài đặt → Chẩn đoán → Ghi nhật ký sự kiện** để xem tên game, thao tác chuyển lượt và chi tiết lỗi. Console giữ 500 dòng gần nhất trong RAM. Chọn **Copy** để chép nhật ký trước khi thoát.

## Cập nhật từ CustomRP

- Bản Rust tiếp tục đọc cài đặt và mẫu ở `%LOCALAPPDATA%\CustomRP-Studio`. Nếu từng bật tự khởi động cho EXE cũ, hãy tắt và bật lại tùy chọn này trong **Cài đặt**.
- Khi chưa có cấu hình Rust, ứng dụng tìm mẫu và cài đặt cũ của CustomRP C#. Bạn cũng có thể bấm **Mở** để nhập tệp `.crp` hoặc `.xml`.
- Để tìm bản mới, vào **Cài đặt → Kiểm tra cập nhật**. [CustomRP v1.2.0](https://github.com/haikamap/CustomRP-Releases/releases/tag/v1.2.0) vẫn có sẵn nếu cần quay lại bản C#.

## Lưu ý

Bộ lọc **Quét Hoạt động** đối chiếu tên game trong 30 ngày gần đây với danh mục cục bộ. Discord quyết định tiến độ huy hiệu và nhiệm vụ. Hãy kiểm tra trực tiếp trong Discord nếu thiếu thẻ hoặc danh sách video trống.

## English

Download the **Windows x64 ZIP**, **Linux amd64 DEB** or **Linux x86-64 tar.gz** from [Releases](https://github.com/haikamap/CustomRP-Releases/releases/latest). Quit the previous version before updating. Run **OrbitRPC.exe** on Windows or **customrp-studio** on Linux. Token sign-in, Discord quest listing, Auto Video and Activity scanning are Windows-only. Enable live logs in **Settings → Diagnostics**.
