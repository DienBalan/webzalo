# Website UBND xã Thái Mỹ

Website tĩnh responsive, sử dụng HTML, CSS và JavaScript thuần; có thể triển khai trực tiếp bằng GitHub Pages.

## Chạy thử trên máy tính
Mở `index.html` bằng trình duyệt. Không cần cài đặt.

## Triển khai GitHub Pages
1. Tạo repository mới trên GitHub, ví dụ `ubnd-thai-my`.
2. Giải nén ZIP và tải toàn bộ **nội dung bên trong** thư mục dự án lên repository (index.html phải nằm ở thư mục gốc).
3. Vào **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/ (root)`, nhấn **Save**.
6. Chờ GitHub hoàn tất triển khai. Địa chỉ website có dạng `https://TEN-TAI-KHOAN.github.io/ubnd-thai-my/`.

## Những nội dung cần cập nhật trước khi công bố chính thức
- Logo/biểu trưng chính thức của xã.
- Địa chỉ, số điện thoại, email và giờ tiếp nhận hồ sơ.
- Tin tức, thông báo đã được duyệt.
- Đường dẫn phản ánh kiến nghị và các cổng dịch vụ đúng theo cấu hình của địa phương.

## Lưu ý
Đây là bản giao diện mẫu theo đề xuất đã thống nhất trong cuộc trò chuyện, không phải bản sao đã xác minh của Mini App Zalo. Các liên kết đến Cổng Dịch vụ công, VNeID, bản đồ là liên kết ngoài. Trang hiện chưa có CMS, cơ sở dữ liệu, đăng nhập hoặc chức năng gửi phản ánh trực tiếp.


## Cập nhật theo thông tin UBND xã cung cấp
- Biểu trưng xã Thái Mỹ được thêm vào đầu trang và chân trang.
- Liên kết vị trí Google Maps: https://maps.app.goo.gl/XATid3wXoZrLieAW9
- Khu vực phản ánh, kiến nghị hiển thị mã QR Zalo trong ảnh người dùng cung cấp. QR hiển thị tên Ngọc Diễm; cần xác nhận đây là đầu mối được UBND xã cho phép công bố trước khi đưa website vào sử dụng chính thức.


## Cấu trúc tải lên GitHub (không dùng thư mục con)
Tất cả 6 tệp nằm trực tiếp ở thư mục gốc repository: `index.html`, `style.css`, `script.js`, `logo-ubnd-thai-my.webp`, `zalo-qr-ngoc-diem.webp`, `README.md`. Khi dùng Add file → Upload files, kéo thả đồng thời cả 6 tệp này.
