# YouTube Xoay Video Dọc

Extension Chrome giúp xem **video dọc (quay bằng điện thoại) bị hiển thị nằm ngang trên YouTube**. Bấm một lần, extension tự xoay 90°, căn giữa và phóng video vừa khung.

![Manifest V3](https://img.shields.io/badge/Manifest-V3-blue) ![Version](https://img.shields.io/badge/version-1.0-green)

<!-- Thêm ảnh/GIF demo ở đây: ![Demo](docs/demo.gif) -->

## Tính năng

- **Xoay tự động bằng một lần bấm**: xoay video 90° và phóng vừa khung player.
- **Tự dò vùng ảnh nét**: phát hiện và cắt bỏ viền mờ hoặc viền đen quanh video (thường gặp ở video dọc bị nhét vào khung 16:9).
- **Đảo chiều xoay** khi video bị ngược đầu (xoay phải ↔ xoay trái).
- **Thanh trượt phóng to** từ 80% đến 150%.
- **Tự động bật cho mọi video**: khi chuyển video mới, extension tự áp dụng lại.
- Phím tắt, hoạt động cả trên `www.youtube.com` và `m.youtube.com`.

## Cài đặt

1. Tải file `.zip` ở mục **Releases** (hoặc **Code → Download ZIP**) rồi giải nén.
2. Mở `chrome://extensions` trên Chrome / Edge / Brave.
3. Bật **Developer mode**.
4. Bấm **Load unpacked** và chọn thư mục `yt-rotate`.
5. Mở lại (F5) các tab YouTube đang mở để extension hoạt động.

## Cách sử dụng

**Bằng popup:** mở một video YouTube, bấm biểu tượng extension, rồi:

| Điều khiển | Tác dụng |
|---|---|
| Bật xoay tự động | Bật / tắt xoay cho video hiện tại |
| Đảo chiều xoay | Chuyển giữa xoay phải và xoay trái |
| Phóng to thêm | Tinh chỉnh độ phóng (80% – 150%) |
| Tự động bật cho mọi video | Nhớ lựa chọn cho các video sau |

**Bằng phím tắt:**

| Phím | Tác dụng |
|---|---|
| `Alt + R` | Bật / tắt xoay |
| `Alt + Shift + R` | Đảo chiều xoay |

Có thể đổi phím tắt tại `chrome://extensions/shortcuts`.

## Cách hoạt động

1. Extension vẽ một khung hình của video lên canvas thu nhỏ và phân tích độ chênh lệch sáng giữa các pixel để tìm vùng có nhiều chi tiết (vùng ảnh nét).
2. Từ vùng đó, nó tính góc xoay, độ dịch chuyển và tỉ lệ phóng rồi áp dụng bằng CSS `transform` lên thẻ `<video>`.
3. Biến đổi được tính lại khi đổi kích thước cửa sổ, vào / thoát toàn màn hình và khi chuyển video (sự kiện `yt-navigate-finish`).

## Quyền truy cập

| Quyền | Lý do |
|---|---|
| `storage` | Lưu mức phóng to và tuỳ chọn "tự động bật" trên máy bạn. |
| Content script trên `youtube.com` | Chỉ chạy trên YouTube để xoay video. |

Extension không thu thập hay gửi dữ liệu ra ngoài.

## Cấu trúc thư mục

```
yt-rotate/
├── manifest.json   # Khai báo extension, phím tắt, quyền
├── background.js   # Nhận phím tắt và chuyển lệnh tới tab đang mở
├── content.js      # Dò vùng ảnh nét, xoay và căn video
├── popup.html      # Giao diện popup
└── popup.js        # Xử lý các nút trong popup
```

## Khắc phục sự cố

- **Popup báo "Hãy mở trang video YouTube và tải lại trang":** bạn đang ở trang không phải YouTube, hoặc tab YouTube chưa được tải lại sau khi cài. Bấm F5.
- **Video bị ngược đầu:** bấm "Đảo chiều xoay" hoặc `Alt + Shift + R`.
- **Không cắt được viền:** nếu trình duyệt chặn đọc canvas, extension sẽ xoay mà không cắt viền.

## Giấy phép

MIT. Xem file `LICENSE`.
