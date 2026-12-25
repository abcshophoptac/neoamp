# NeoAmp

**NeoAmp** là trình phát **Nhạc & Video** hiện đại, tối giản, lấy cảm hứng từ tinh thần gọn nhẹ của **Winamp** — tập trung vào chất lượng âm thanh nguyên bản (Lossless / Bit-Perfect), stream mượt từ **Google Drive / YouTube / TikTok**, và bảo vệ ổ cứng SSD bằng cơ chế đệm thuần RAM.

> **Lưu ý:** Đây là kho phát hành chính thức (bản cài đặt, nhật ký cập nhật & phản hồi cộng đồng). Mã nguồn ứng dụng được quản lý riêng tư.

---

## Tải về & Cài đặt

👉 **Tải bản mới nhất tại đây:** [Releases / Latest](https://github.com/abcshophoptac/neoamp/releases/latest)

### Android (Phone / Tablet / Android Box — `v0.4.1`)
- Chọn đúng file APK theo kiến trúc CPU của thiết bị tại [Release v0.4.1](https://github.com/abcshophoptac/neoamp/releases/tag/v0.4.1):
  - **`NeoAmp-Android-arm64-v8a-v0.4.1.apk`** — Khuyên dùng cho đa số điện thoại & tablet 64-bit hiện đại.
  - **`NeoAmp-Android-armeabi-v7a-v0.4.1.apk`** — Dành cho thiết bị 32-bit cũ / Android Box.
  - **`NeoAmp-Android-x86_64-v0.4.1.apk`** — Dành cho tablet x86_64 / giả lập.
- Khi mở app lần đầu trên Android 13+, hãy bấm **Cho phép** quyền thông báo để hiển thị thanh điều khiển nhạc (`Prev / Play-Pause / Next`) trên status bar và màn hình khóa.
- Hỗ trợ đầy đủ chuẩn Mobile: **`MobileShell` riêng** (Bottom Nav, Mini Player vuốt lên/xuống, nhấn giữ chọn nhiều), **Picture-in-Picture (PiP)**, **WakeLock giữ sáng khi xem Video**, **Xoay ngang tự phóng to fullscreen**, **Tự nối lại khi đổi Wi-Fi ↔ 4G/5G**, **Quét thư viện `MediaStore` có bộ lọc** (bỏ qua âm hệ thống/ghi âm), **Sắp xếp đồng nhất**, **Xóa hàng loạt trong Thư viện**, và tùy chọn **"Disk Cache tạm (tự dọn lúc khởi động app)"**.

### Windows 10/11 64-bit (`v0.2.1`)
1. Tải file `NeoAmp-Windows-x64-v0.2.1-portable.zip` tại [Release v0.2.1](https://github.com/abcshophoptac/neoamp/releases/tag/v0.2.1).
2. Giải nén ra thư mục bất kỳ và chạy **`neoamp.exe`** (bản portable, không cần cài đặt).
3. *(Tùy chọn cho tính năng YouTube & Video Google Drive 1080p)*: Cài sẵn `yt-dlp` trong `PATH`, hoặc chép `yt-dlp.exe` vào máy và cấu hình đường dẫn trong mục **Cài đặt**.

---

## Tính năng nổi bật

- **Chế độ `Nhạc | Video` & Tự nhận diện định dạng:**
  - **File / Thư mục trên máy:** Hỗ trợ nhạc Lossless/Hi-Res (`FLAC`, `ALAC`, `WAV`, `AIFF`, `APE`, `WV`, `OPUS`, `AAC`, `MP3`, `DSF`/`DFF`) và video (`MP4`, `MKV`, `WEBM`, `MOV`, `AVI`...).
  - **Google Drive Public:** Dán link file lẻ, cả thư mục chia sẻ (*"Bất kỳ ai có đường liên kết"*), hoặc **file `.zip` album lớn** (đọc mục lục & stream từng bài thuần RAM qua HTTP `Range` mà không cần tải cả file). Video ưu tiên luồng fast-start CDN 1080p; file nhạc giữ nguyên 100% chất lượng gốc.
  - **YouTube & TikTok:** Hỗ trợ video lẻ và **full Playlist** (YouTube `/playlist?list=...`, `watch?v=...&list=PL...`; TikTok `/playlist/...`, `/collection/...`), tự lưu vào tab Playlist kèm **Auto-Update khi mở app** và nút làm mới **`↻`**.
  - **Theater Mode:** Phóng to video toàn cửa sổ kèm thanh điều khiển mờ (`Esc` để thoát).
- **Trải nghiệm kiểu Winamp hiện đại:**
  - Giao diện **Split Deck 2 cột** gọn gàng, **kéo đổi độ rộng cột** (Dark / Light, **Liquid Glass đổi màu động theo ảnh bìa**).
  - Chuyển đổi **`P1` (ảnh bìa)** ↔ **`VU` (Analog L/R VU Meter + Spectrum)** ↔ **`Đĩa` (P3 Đĩa than xoay có cần kim)**.
  - **Lời bài hát đồng bộ** (`LRCLIB` + `.lrc` cục bộ, tự cuộn, bấm để tua) & **Hẹn giờ tắt nhạc** (15p / 30p / 1h / 3h / tùy chỉnh).
  - **Kéo-thả** file/thư mục từ Windows Explorer vào app, **Audio Fade mượt**, **♥ Yêu thích**, **Ghim Playlist**, nút **`+` thêm nhanh vào Playlist** và **Lịch sử link đã mở**.
  - **Mini Mode** (`Ctrl+M`, không viền, kéo thả, ghim Always-on-Top).
  - **System Tray:** Bấm `_` ẩn mượt xuống khay hệ thống, bấm biểu tượng để mở lại tức thì kèm menu chuột phải nhanh.
- **10-Band Equalizer & DSP:**
  - Cửa sổ nổi **kéo thả tự do** (vừa chỉnh EQ vừa điều khiển nhạc phía sau).
  - 8 preset (`Flat`, `EDM`, `Remix / House`, `Rock`, `Pop`, `Acoustic`, `Bolero`, `Lo-Fi`), Preamp, Anti-Clipping, ReplayGain và **WASAPI Exclusive (Bit-Perfect)**.
- **Tối ưu & Bảo vệ SSD:**
  - Mặc định stream thuần RAM (`cache-on-disk = no`), không ghi file tạm media xuống ổ cứng.
  - Tìm kiếm tiếng Việt không dấu tức thì trên SQLite WAL.

---

## Phím tắt nhanh (Windows)

| Phím tắt | Chức năng |
| :--- | :--- |
| `Space` | Phát / Tạm dừng |
| `← / →` | Tua lùi / tới 5 giây |
| `↑ / ↓` | Tăng / giảm âm lượng 5% |
| `Ctrl+M` | Bật / tắt Winamp Mini Mode |
| `Ctrl+O` | Mở file nhạc / video trên máy |
| `Ctrl+V` | Dán nhanh link Drive / YouTube / TikTok |
| `Esc` | Thoát Theater Mode |

---

## Nhật ký cập nhật & Đóng góp cộng đồng

- Xem chi tiết từng phiên bản tại [CHANGELOG.md](CHANGELOG.md).
- **Báo lỗi / Đề xuất tính năng / Chia sẻ preset EQ:** Mở mục [Issues](https://github.com/abcshophoptac/neoamp/issues).
- Để nhận thông báo tự động mỗi khi có bản cập nhật mới: bấm **Watch → Custom → Releases** ở góc trên trang này.
