# Flappy Meme

Game chạy trên trình duyệt điện thoại và máy tính: Android (bao gồm Vivo), iOS và Windows. Chạm/click màn chơi hoặc nhấn `Space`/`↑` để vỗ cánh.

## Chạy và cài đặt

Mở `index.html` để chơi ngay. Để cài game lên màn hình chính hoặc desktop và bật chế độ chơi offline, hãy đưa các file trong repo lên một máy chủ HTTPS:

- Android/Vivo: mở trang bằng Chrome hoặc trình duyệt hỗ trợ PWA, chọn **Cài đặt ứng dụng** hoặc **Thêm vào màn hình chính**.
- iPhone/iPad: mở bằng Safari, chọn **Chia sẻ → Thêm vào màn hình chính**.
- Windows: mở bằng Edge hoặc Chrome và chọn biểu tượng **Cài đặt ứng dụng** trên thanh địa chỉ.

Các GIF meme được tải từ Tenor nên cần kết nối mạng để hiển thị.

## Bản Windows

Ứng dụng desktop Windows được đóng gói bằng Electron. Mỗi GitHub Release đã xuất bản sẽ tự động build và đính kèm bộ cài `.exe` cùng bản portable `.exe`; mở **Releases** để tải xuống. Nếu cần tự build trên Windows, cài Node.js rồi chạy `npm ci` và `npm run build:win`.

## Mốc điểm

- Thua ở điểm 0–10: hiện meme Stan.
- Thua ở điểm 11–49: hiện meme chó trắng.
- Đạt 50 điểm: chiến thắng và hiện meme mèo.