# Hoa Hậu Hoàn Vũ Việt Nam - Trang Bình Chọn

Website bình chọn thí sinh Hoa hậu Hoàn vũ Việt Nam 2025 - Phạm Thùy Dương

## Cấu trúc thư mục

\`\`\`
project/
│
├── index.html          # Trang chính
├── styles.css          # File CSS
├── script.js           # File JavaScript
├── README.md           # Hướng dẫn
│
└── images/             # Thư mục chứa hình ảnh (tạo thủ công)
    ├── logo.png
    ├── main-photo.jpg
    ├── thumb1.jpg
    ├── thumb2.jpg
    ├── thumb3.jpg
    ├── news1.jpg
    ├── news2.jpg
    ├── news3.jpg
    ├── visa.png
    ├── mastercard.png
    └── bct.png
\`\`\`

## Tính năng

- **Responsive Design**: Tương thích với mọi thiết bị
- **Đồng hồ đếm ngược**: Hiển thị thời gian còn lại để bình chọn
- **Gallery ảnh**: Xem nhiều ảnh của thí sinh
- **Bình chọn**: Chức năng bình chọn với hiệu ứng
- **Sao chép link**: Chia sẻ link bình chọn dễ dàng
- **Phân trang**: Xem lịch sử bình chọn
- **Slider tin tức**: Xem các tin tức mới nhất
- **Menu mobile**: Menu responsive cho điện thoại

## Cách sử dụng

1. Tải toàn bộ files về máy
2. Tạo thư mục `images` và thêm các hình ảnh vào
3. Mở file `index.html` bằng trình duyệt

## Tùy chỉnh

### Thay đổi thông tin thí sinh
Chỉnh sửa trong file `index.html`:
- Tên, tuổi, chiều cao, cân nặng
- Số đo 3 vòng
- Số báo danh
- Địa chỉ

### Thay đổi màu sắc
Chỉnh sửa trong file `styles.css`:
- Màu chủ đạo: `#ff1493` và `#ff69b4`
- Background: `#ffeef8` và `#ffe0f0`

### Thay đổi thời gian đếm ngược
Chỉnh sửa trong file `script.js`:
\`\`\`javascript
const endDate = new Date('2025-06-27T19:30:00').getTime();
\`\`\`

## Trình duyệt hỗ trợ

- Chrome (khuyến nghị)
- Firefox
- Safari
- Edge
- Opera

## Ghi chú

- Website sử dụng Font Awesome cho icons
- Hình ảnh placeholder sẽ tự động hiển thị nếu không có ảnh thật
- Tất cả chức năng đều hoạt động offline

## Liên hệ

Công ty Cổ phần Công nghệ Lasoong
- Địa chỉ: Số 8 Trần Quốc Toản, Phường Trần Hưng Đạo, Quận Hoàn Kiếm, Hà Nội
- Điện thoại: 0967722855
