# NeoAmp

**NeoAmp** là trình phát **Nhạc & Video** hiện đại, tối giản, lấy cảm hứng từ tinh thần gọn nhẹ của **Winamp** — tập trung vào chất lượng âm thanh nguyên bản (Lossless / Bit-Perfect), stream mượt từ **Google Drive / YouTube / TikTok**, và bảo vệ ổ cứng SSD bằng cơ chế đệm thuần RAM.

> **Lưu ý:** Đây là kho phát hành chính thức (bản cài đặt, nhật ký cập nhật & phản hồi cộng đồng). Mã nguồn ứng dụng được quản lý riêng tư.

---

## Tải về & Cài đặt (Windows 10/11 64-bit)

👉 **Tải bản mới nhất tại đây:** [Releases / Latest](https://github.com/abcshophoptac/neoamp/releases/latest)

1. Tải file `NeoAmp-Windows-x64-v0.1.1-portable.zip`.
2. Giải nén ra thư mục bất kỳ và chạy **`neoamp.exe`** (bản portable, không cần cài đặt).
3. *(Tùy chọn cho tính năng YouTube & Video Google Drive 1080p)*: Cài sẵn `yt-dlp` trong `PATH`, hoặc chép `yt-dlp.exe` vào máy và cấu hình đường dẫn trong mục **Cài đặt**.

---

## Tính năng nổi bật

- **Chế độ `Nhạc | Video` & Tự nhận diện định dạng:**
  - **File / Thư mục trên máy:** Hỗ trợ nhạc Lossless/Hi-Res (`FLAC`, `ALAC`, `WAV`, `AIFF`, `APE`, `WV`, `OPUS`, `AAC`, `MP3`, `DSF`/`DFF`) và video (`MP4`, `MKV`, `WEBM`, `MOV`, `AVI`...).
  - **Google Drive Public:** Dán link file lẻ hoặc cả thư mục chia sẻ (*"Bất kỳ ai có đường liên kết"*). Video ưu tiên luồng fast-start CDN 1080p; file nhạc giữ nguyên 100% chất lượng gốc.
  - **YouTube & TikTok:** Hỗ trợ video lẻ và **full Playlist** (YouTube `/playlist?list=...`, `watch?v=...&list=PL...`; TikTok `/playlist/...`, `/collection/...`), tự lưu vào tab Playlist kèm **Auto-Update khi mở app** và nút làm mới **`↻`**.
  - **Theater Mode:** Phóng to video toàn cửa sổ kèm thanh điều khiển mờ (`Esc` để thoát).
- **Trải nghiệm kiểu Winamp hiện đại:**
  - Giao diện **Split Deck 2 cột** gọn gàng (Dark / Light, Minimalist / Liquid Glass).
  - Chuyển đổi **P1 Gọn** ↔ **P2 Analog L/R VU Meter + Spectrum**.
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
