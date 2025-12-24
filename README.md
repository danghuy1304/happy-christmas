# 🎄 Cây Thông Giáng Sinh 3D - Happy Christmas

Dự án trải nghiệm 3D cây thông Noel tương tác với thiệp chúc mừng tiếng Việt, pháo hoa rực rỡ và nhạc nền Giáng sinh ấm áp.

## ✨ Tính năng chính

### 🌲 Cây thông 3D tự động xoay

- Cây thông được tạo từ 5000+ hạt particle với các quả châu vàng, đỏ và đèn LED
- Ngôi sao vàng rực rỡ trên đỉnh cây
- Tự động xoay 360 độ để bạn ngắm nhìn toàn cảnh
- Hiệu ứng tuyết rơi lơ lửng với 1500 bông tuyết

### 💌 20 Thiệp chúc mừng Giáng sinh

- Thiệp chúc mừng bằng tiếng Việt với thông điệp ý nghĩa
- Thiết kế đẹp mắt với họa tiết ngôi sao, cây thông, chuông vàng, bông tuyết, lá nhựa
- **Click vào thiệp** để phóng to và đọc lời chúc đầy đủ
- **Click lần nữa** để đóng và quay về cây thông
- Thiệp ẩn nội dung khi ở trên cây, chỉ hiển thị khi được click

### 🎆 Pháo hoa rực rỡ

- Pháo hoa tự động phóng lên mỗi vài giây
- **Click vào bất kỳ đâu** trên màn hình để bắn pháo hoa thủ công
- Hiệu ứng nổ 200 hạt với nhiều màu sắc: đỏ, vàng, xanh lá, xanh dương, tím, hồng

### 🎵 Nhạc nền Giáng sinh

- Popup chào mừng khi mở trang
- Nhạc nền Giáng sinh tự động phát khi đóng popup
- Tạo không khí ấm áp, vui tươi

### 🖱️ Điều khiển camera 3D

- **Kéo chuột** để xoay góc nhìn xung quanh cây thông
- **Cuộn chuột** để zoom in/out
- **Chuột phải + kéo** để di chuyển camera (pan)
- Camera tự động tắt khi đang xem thiệp phóng to

## 🚀 Cách sử dụng

### Khởi chạy

1. Mở file `index.html` bằng trình duyệt hiện đại (Chrome, Firefox, Edge...)
2. Click nút **OK** trên popup chào mừng
3. Nhạc nền sẽ tự động phát

### Tương tác

- **Xem thiệp chúc mừng**: Click vào bất kỳ thiệp nào trên cây
- **Đóng thiệp**: Click lại vào thiệp đang phóng to hoặc click vào khoảng trống
- **Bắn pháo hoa**: Click vào màn hình (ngoài thiệp)
- **Xoay góc nhìn**: Kéo chuột trái
- **Zoom**: Cuộn chuột
- **Di chuyển**: Kéo chuột phải

### Chế độ hiển thị

- **Chế độ cây thông**: Thiệp gắn trên cây, ẩn nội dung, chỉ hiện họa tiết
- **Chế độ phóng to**: Click thiệp để xem lời chúc đầy đủ, thiệp luôn hiển thị thẳng hướng về camera
- **Chế độ scatter**: Các thiệp khác bay ra xung quanh khi có 1 thiệp được phóng to

## 🛠️ Công nghệ sử dụng

- **Three.js r160**: Thư viện 3D WebGL mạnh mẽ
- **OrbitControls**: Điều khiển camera 3D
- **EffectComposer + UnrealBloomPass**: Hiệu ứng ánh sáng bloom chuyên nghiệp
- **Canvas API**: Tạo texture thiệp chúc mừng động
- **Google Fonts**: Merriweather, Quicksand, Playfair Display, Cinzel
- **HTML5 Audio**: Phát nhạc nền Giáng sinh

## 📁 Cấu trúc dự án

```
happy-christmas/
├── index.html          # File chính chứa toàn bộ code
├── README.md          # Tài liệu hướng dẫn
├── images/            # (Thư mục dự phòng cho hình ảnh)
└── music/
    └── christmas.mp3  # Nhạc nền Giáng sinh
```

## 🎨 Tùy chỉnh

Bạn có thể tùy chỉnh trong file `index.html`:

- **Số lượng thiệp**: Sửa mảng `VIETNAMESE_GREETINGS` (hiện tại 20 thiệp)
- **Lời chúc**: Thay đổi nội dung trong mảng `VIETNAMESE_GREETINGS`
- **Màu pháo hoa**: Sửa mảng `fwColors` trong hàm `launchFirework()`
- **Tốc độ xoay cây**: Sửa `controls.autoRotateSpeed` (mặc định 1.0)
- **Nhạc nền**: Thay file `./music/christmas.mp3`

## 💡 Lưu ý

- Dự án hoạt động hoàn toàn offline (trừ CDN Three.js và Google Fonts)
- Không yêu cầu camera hay thiết bị đặc biệt
- Tối ưu cho màn hình desktop, cũng hỗ trợ mobile
- Nhạc nền cần file `christmas.mp3` trong thư mục `music/`

## 🎁 Credits

Dự án được phát triển với sự hỗ trợ của AI, kết hợp sáng tạo để tạo nên trải nghiệm Giáng sinh độc đáo với văn hóa Việt Nam.

**Merry Christmas! Chúc bạn và gia đình một mùa Giáng sinh an lành, hạnh phúc! 🎄✨**
