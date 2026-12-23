# Nhật ký cập nhật NeoAmp (Changelog)

## [v0.1.1] - 2026-12-23
Bản vá ổn định chuyển bài trên Windows (`media_kit` / `libmpv`).

### Sửa lỗi & Cải thiện
- **Sửa triệt để lỗi `Can not open external file .` khi chuyển bài:** Chuyển sang dùng lệnh `change-list audio-files clr ""` và `change-list audio-files append <url>` thay vì gán `audio-files = ""` (trước đó `libmpv` xem chuỗi rỗng là 1 đường dẫn trống và đồng thời tách nhầm URL có dấu `;` trên Windows).
- **Khắc phục tình trạng đứng ở `00:00` / mất tiếng dù UI & VU Meter hiển thị đang chạy:**
  - Tuần tự hóa lệnh `playTrack()` / `stop()` trong `MediaKitAudioEngine` và thêm mã định danh yêu cầu (`_playRequestId`) trong `PlayerController` để chặn race condition khi chuyển bài liên tục hoặc đổi chế độ `Nhạc | Video`.
  - Chuyển `gapless-audio` sang `no` để tránh kẹt audio output WASAPI khi chuyển bài qua `stop` + `open`, luôn reset `aid=auto`, và chỉ bật `cache-pause-initial` cho luồng mạng (`http/https`) thay vì file trên máy.
  - Chặn phát trạng thái `playing` giả trong lúc đang mở bài hoặc khi phát sinh lỗi mở file; bổ sung kiểm tra tự unpause nếu `libmpv` kẹt ở trạng thái `pause=yes` sau `open(..., play: true)`.
  - Ghi nhớ cài đặt `WASAPI Exclusive` nếu được nạp trước khi audio engine khởi tạo xong, và tự xóa banner lỗi cũ khi bắt đầu phát bài mới.

### Kiểm thử
- `flutter analyze --no-fatal-infos`: 0 lỗi, 0 cảnh báo.
- `flutter test`: 19/19 unit tests passed (thêm 2 unit test cho `buildMpvExternalAudioCommands`).
- `flutter build windows --release`: Thành công (`build\windows\x64\runner\Release\neoamp.exe`).

## [v0.1.0] - 2026-12-22
Bản **Windows MVP** đầu tiên (Flutter + `media_kit`/`libmpv`), đóng gói Release ~`79 MB` (nhẹ hơn ~3.4x so với mốc tham chiếu NiQMelo Windows `270.6 MB`).

### Tính năng chính
- **Audio & Video Engine (`media_kit` / `libmpv` bản video):**
  - Giải mã phần cứng/phần mềm đầy đủ `H.264`, `HEVC`, `VP9`, `AV1` (`d3d11va`, `libdav1d`) và các định dạng âm thanh lossless (`FLAC`, `ALAC`, `WAV`, `AIFF`, `APE`, `WV`, `OPUS`, `AAC`, `MP3`, `DSF`/`DFF`).
  - **Bảo vệ SSD mặc định:** Stream thuần RAM (`cache-on-disk=no`, RAM buffer `16 / 32 / 64 MB`, pre-buffer `2s` với `cache-pause-initial`).
  - Hỗ trợ **WASAPI Exclusive (Bit-Perfect)** xuất thẳng ra DAC/Sound Card trên Windows.
- **Chế độ `Nhạc | Video` & Tự nhận diện nguồn phát:**
  - **Local:** Mở file lẻ hoặc quét đệ quy cả thư mục (audio & video), tự nhận diện định dạng.
  - **Google Drive Public:** Dán link file lẻ hoặc cả thư mục (không cần API Key hoặc dùng API Key v3 tùy chọn); video tự ưu tiên luồng fast-start CDN 1080p (`audio-files` nạp đồng bộ, không race condition), file nhạc giữ nguyên 100% byte gốc.
  - **YouTube:** Hỗ trợ video lẻ, playlist thuần (`/playlist?list=...`) và link `watch?v=...&list=PL...` (hỏi thêm 1 bài hoặc cả playlist, bỏ qua Mix tự sinh `RD...`). Dùng `yt-dlp --no-cache-dir` (0 byte ghi SSD).
  - **TikTok:** Hỗ trợ video lẻ (`tikwm` API lấy thẳng MP3/MP4 + fallback `yt-dlp`) và **TikTok Playlist** (`/playlist/...` & `/collection/...`, phân trang đầy đủ qua `mix/item_list` + backup `tikwm`).
  - **Theater Mode:** Phóng to xem video toàn cửa sổ kèm thanh điều khiển mờ (`Esc` thoát).
- **Giao diện hiện đại tối giản:**
  - Bố cục **Split Deck 2 cột** thích ứng (Dark/Light, Minimalist/Liquid Glass), chuyển đổi **P1 Gọn** ↔ **P2 Analog L/R VU Meter + Spectrum**.
  - **Winamp Mini Mode** (`Ctrl+M`, không viền, kéo thả, ghim Always-on-Top).
  - **System Tray native:** Nhấn `_` ẩn mượt xuống khay hệ thống (không minimize trước, không chớp giật), mở lại tức thì kèm menu chuột phải nhanh.
  - Ô dán link inline hỗ trợ `Ctrl+V`, chuột phải → Paste và nút Dán 1-click; phím tắt `Space`, `←/→`, `↑/↓`, `Ctrl+O`, `Ctrl+M`.
- **10-Band Equalizer & DSP:**
  - Cửa sổ nổi **kéo thả tự do** (non-modal), vừa chỉnh EQ vừa điều khiển nhạc phía sau.
  - 8 preset (`Flat`, `EDM`, `Remix / House`, `Rock`, `Pop`, `Acoustic`, `Bolero`, `Lo-Fi`).
  - Công thức Preamp & Anti-Clipping đúng đường cong **cubic của `libmpv`** (`10^(netDb/60)`), không bị suy giảm âm lượng mạnh; kèm chú thích tiếng Việt ngắn gọn cho *Anti-Clipping*, *WASAPI Exclusive* và *ReplayGain*.
- **Quản lý Thư viện & Playlist (SQLite WAL):**
  - Tìm kiếm tiếng Việt không dấu siêu nhanh, lọc theo nguồn (`Trên máy`, `Drive Public`, `YouTube`, `TikTok`), hỗ trợ *Preload bài kế*.
  - Tự lưu Playlist theo tên gốc cho **YouTube & TikTok Playlist**, hỗ trợ **Auto-Update khi mở app** (giới hạn 30 phút/lần, bật/tắt trong Cài đặt) và nút **Làm mới (`↻`)** thủ công.

### Kiểm thử
- `flutter analyze --no-fatal-infos`: 0 lỗi, 0 cảnh báo.
- `flutter test`: 17/17 unit tests passed.
- `flutter build windows --release`: Thành công (`build\windows\x64\runner\Release\neoamp.exe`).
