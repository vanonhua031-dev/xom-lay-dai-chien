# 🏘️ Xóm Lầy Đại Chiến

Game trình duyệt 2D vui nhộn lấy cảm hứng từ một con hẻm Việt Nam. Chạy trên Android và máy tính, không cần framework hay bước build.

## Chơi game
- Mở `index.html` bằng trình duyệt.
- Máy tính: dùng WASD hoặc phím mũi tên.
- Điện thoại: dùng cụm nút điều khiển trên màn hình.
- Thu thập đủ 8 món ăn vặt trong 60 giây, né xe máy và chậu cây.

## Đưa lên GitHub Pages
1. Tạo repository tên `xom-lay-dai-chien` trên GitHub.
2. Tải toàn bộ file trong thư mục này lên repository.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.
5. Chờ GitHub Pages triển khai và mở đường dẫn được cung cấp.

## Cấu trúc
- `index.html`: giao diện và khung game.
- `style.css`: thiết kế responsive cho điện thoại và máy tính.
- `game.js`: điều khiển, nhiệm vụ, va chạm, điểm số và lưu kỷ lục.
- `manifest.json`: thông tin ứng dụng web.

Không cần thư viện JavaScript bên ngoài. Font Be Vietnam Pro có thể tải từ Google Fonts; nếu offline game vẫn dùng font hệ thống.
