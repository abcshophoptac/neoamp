# Nhật ký cập nhật NeoAmp (Changelog)

## [v0.4.1] - 2026-12-25
Bản nâng cấp lớn chuẩn **Mobile Standard** cho Android (`MobileShell` độc lập, Picture-in-Picture, WakeLock, tự nối lại khi đổi mạng, quét thư viện `MediaStore` có bộ lọc) và khắc phục triệt để thanh điều khiển **Status Bar / Lock Screen** & phát nền.

### Sửa lỗi gốc rễ (Chạy nền & Status Bar / Lock Screen)
- **Thay thế `audio_service` bằng `NeoAmpMediaService` thuần AndroidX (`MediaSessionCompat` + `NotificationCompat.MediaStyle`):** Khắc phục triệt để tình trạng mất thông báo điều khiển trên thanh trạng thái / màn hình khóa và ngắt nhạc sau 1–2 phút khi tắt màn hình.
- **Giữ kết nối & CPU khi chạy nền:** Bật `FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK`, `PowerManager.PARTIAL_WAKE_LOCK` và `WifiManager.WifiLock` xuyên suốt lúc phát/nạp/buffer, kèm hỗ trợ nút điều khiển tai nghe Bluetooth (`prev / play-pause / next / seek / stop`).
- **Tự động chuyển bài nền an toàn:** Đánh dấu trạng thái nền khi tắt màn hình để tự chọn luồng audio khi chuyển sang bài tiếp theo (YouTube/TikTok) mà không chạm SurfaceTexture đã giải phóng.

### Kiến trúc & Tính năng Mobile mới (`M1 + M2 + M3`)
- **Tách riêng `MobileShell` độc lập:** Giao diện di động có **Bottom Navigation (`Hàng đợi`, `Thư viện`, `Playlist`)**, **Floating Mini Player** (vuốt lên mở Now Playing, thanh tiến trình mảnh), **vuốt xuống** đóng Now Playing — giữ nguyên 100% `HomeShell` Desktop.
- **Điều hướng chuẩn Android (`PopScope`):** Nút Back hệ thống lần lượt thoát Theater → đóng Now Playing → đóng tìm kiếm → về tab `Hàng đợi` → nhấn 2 lần trong 2 giây để thoát.
- **Picture-in-Picture (PiP) & WakeLock:** Tự giữ sáng màn hình khi đang phát Video (`FLAG_KEEP_SCREEN_ON`); bấm Home hoặc nút PiP thu nhỏ thành cửa sổ nổi `16:9`.
- **Auto-Landscape Theater:** Xoay ngang tự phóng to Video fullscreen (`immersiveSticky`), tự ẩn điều khiển sau 3,5 giây (chạm bật/tắt), xoay dọc tự thu nhỏ.
- **Tự nối lại khi đổi mạng (`ConnectivityManager.NetworkCallback`):** Chuyển Wi-Fi ↔ 4G/5G hoặc đổi sóng sẽ tự làm mới stream và phát tiếp đúng mốc thời gian.
- **Quét bộ nhớ máy `MediaStore` kèm Pop-up bộ lọc:** Tùy chọn loại file (`Nhạc`, `Video`), **Chỉ thư mục chuẩn** (`Music, Download, Movies, DCIM`), **Bỏ qua âm hệ thống / nhạc chuông / ghi âm cuộc gọi** (mặc định BẬT), thời lượng tối thiểu (`Tất cả / 15s / 30s / 60s`), và từ khóa thư mục tùy chỉnh.

### Nâng cấp quản lý danh sách
- **Nhấn & giữ (Long-press) mọi bài hát:** Mở menu thao tác nhanh (`Phát ngay`, `Chọn nhiều`, `Chọn tất cả`, `Thêm vào Hàng đợi`, `Lưu vào Playlist`, `Yêu thích`, `Xóa`).
- **Chế độ chọn nhiều (Multi-Select) & Xóa tất cả Thư viện:** Xóa các mục đã chọn hoặc xóa toàn bộ Thư viện (có hộp thoại xác nhận, không xóa file gốc trên máy).
- **Đồng nhất sắp xếp (`Mới nhất / Cũ nhất / Tên A → Z / Tên Z → A / Ca sĩ A → Z`):** Nút sắp xếp chung trên cả **Hàng đợi** lẫn **Thư viện**, lưu mặc định cá nhân trong **Cài đặt** (giữ nguyên bài đang phát khi đổi thứ tự).

### Kiểm thử
- `flutter analyze --no-fatal-infos --no-pub`: 0 lỗi, 0 cảnh báo.
- `flutter test --no-pub`: 53/53 unit tests passed.
- Xác thực APK: `apksigner verify` (`v2/v3`, `CN=NeoAmp`) và `zipalign -c -P 16 4` pass.
- Bản Desktop Windows (`windows/` & `HomeShell`): Không bị ảnh hưởng.

## [v0.3.0] - 2026-12-24
Bản phát hành **Android APK** đầu tiên (`arm64-v8a`, `armeabi-v7a`, `x86_64`), hỗ trợ điện thoại, tablet và Android Box — ký phát hành chính thức (`v2/v3`) và đạt chuẩn `zipalign 16 KB page alignment`.

### Tính năng & Cải tiến Android
- **Đóng gói chuẩn đa thiết bị (Split-ABI):**
  - `NeoAmp-Android-arm64-v8a-v0.3.0.apk` (đa số điện thoại & tablet 64-bit hiện đại).
  - `NeoAmp-Android-armeabi-v7a-v0.3.0.apk` (thiết bị 32-bit cũ & Android Box).
  - `NeoAmp-Android-x86_64-v0.3.0.apk` (tablet x86_64 / giả lập).
- **Phát nhạc & video trực tuyến thuần Dart (không cần `yt-dlp`):**
  - **YouTube:** Tích hợp InnerTube `VISIONOS` + `visitorData` (kèm kiểm tra `Range` nhanh, tự fallback `HLS`, làm mới `visitorData` và các client dự phòng `ANDROID`/`IOS`), hạn chế tối đa HTTP 403/429. Tự tắt preload nền cho YouTube trên mobile để tránh chạm giới hạn request.
  - **TikTok & Google Drive Public:** Phát mượt trên di động, phát hiện rõ các trang HTML lỗi từ Google Drive (**Quota exceeded** / chưa bật quyền chia sẻ công khai) thay vì báo lỗi định dạng mơ hồ; bỏ qua cảnh báo TCP seek tạm thời khi tua stream từ xa.
  - **Remote `.zip` Google Drive:** Hỗ trợ stream qua proxy HTTP cục bộ `127.0.0.1` thuần RAM (`network_security_config.xml` chỉ cho phép cleartext với `127.0.0.1` / `localhost`).
- **Chạy nền & điều khiển hệ thống (`audio_service` + `audio_session`):**
  - Hỗ trợ thông báo media trên **status bar / màn hình khóa** và nút tai nghe Bluetooth; tự xin quyền `POST_NOTIFICATIONS` trên Android 13+.
  - Giữ Foreground Service & `PARTIAL_WAKE_LOCK` xuyên suốt khi đang phát, nạp hoặc buffer (`androidStopForegroundOnPause: false`).
  - Tự động tạm dừng khi rút tai nghe / ngắt Bluetooth và nhường tiếng khi có cuộc gọi; tự tắt giải mã hình (`vid=no`) khi app xuống nền/tắt màn hình để phát nhạc bền và tiết kiệm pin.
- **Chất lượng âm thanh & tùy chọn bộ nhớ đệm:**
  - Chuyển đầu ra Android sang **`ao=audiotrack,opensles`** giúp âm lượng tương đương các ứng dụng nghe nhạc/video phổ biến; mặc định âm lượng khởi tạo trên mobile là `100%`.
  - Bổ sung tùy chọn phụ **"Disk Cache tạm (tự dọn lúc khởi động app)"** (mặc định **TẮT** — thuần RAM), hữu ích khi xem video 1080p dài trên mạng 4G/5G yếu hoặc thiết bị cấu hình thấp / Android Box; tự động xóa sạch thư mục cache tạm mỗi lần mở app.
- **Giao diện di động tối ưu:**
  - Tự động mở màn **Now Playing** khi phát video trên màn hình hẹp (`< 720dp`), kèm biểu tượng mở rộng rõ ràng trên thanh đáy rút gọn.
  - **Fullscreen / Theater Video:** Ẩn cả TopBar và thanh hệ thống (`immersiveSticky`), tự ẩn tiêu đề/nút điều khiển sau **3,5 giây** khi đang phát, chạm màn hình để bật/tắt lại.
  - Thanh báo lỗi có thể **chạm vào** để mở hộp thoại **Chi tiết lỗi** (hiển thị đầy đủ `SelectableText` + nút **Sao chép**).
  - Áp dụng hiệu ứng **Liquid Glass** cho cả danh sách chính lẫn màn Now Playing; `SettingsDialog` thích ứng màn hình hẹp (không bị cắt khung ngang); EQ mở dạng bottom sheet trên mobile.

### Kiểm thử
- `flutter analyze --no-fatal-infos --no-pub`: 0 lỗi, 0 cảnh báo.
- `flutter test --no-pub`: 44/44 unit tests passed.
- Xác thực APK: `apksigner verify` (`v2/v3`, `CN=NeoAmp`) và `zipalign -c -P 16 4` pass.

## [v0.2.1] - 2026-12-24
Bản vá hỗ trợ mở file media trực tiếp từ Windows **Open with / Set as default app**.

### Sửa lỗi & Cải thiện
- **Hỗ trợ mở file khi khởi động (Cold Start):** `main(List<String> args)` tiếp nhận đường dẫn file từ Windows Shell, tự lọc các flag không hợp lệ, thêm vào thư viện & hàng đợi, tự chuyển sang chế độ **Video** nếu là file video, và phát ngay lập tức.
- **Chế độ Single-Instance trên Windows (`Warm Start`):** Dùng mutex `Local\NeoAmp_SingleInstance_Mutex` kết hợp `WM_COPYDATA` chuyển đường dẫn file sang cửa sổ NeoAmp đang chạy (hoặc đang ẩn dưới System Tray), tự khôi phục/focus cửa sổ và phát ngay mà không mở thêm tiến trình mới.

### Kiểm thử
- `flutter analyze --no-fatal-infos`: 0 lỗi, 0 cảnh báo.
- `flutter test`: 27/27 unit tests passed (thêm unit test cho `filterLaunchMediaArgs`).
- `flutter build windows --release`: Thành công (`build\windows\x64\runner\Release\neoamp.exe`).

## [v0.2.0] - 2026-12-23
Bản nâng cấp lớn về trải nghiệm nghe nhạc, tiện ích hàng ngày và hiển thị Now Playing — giữ nguyên **SSD-Safe (0 byte media ghi đĩa)** và **WASAPI Exclusive (Bit-Perfect)**.

### Tính năng mới
- **Đọc & stream từng bài trong file `.zip` lớn trên Google Drive (RAM-only):**
  - Đọc mục lục ZIP (hỗ trợ cả ZIP64) bằng HTTP `Range` mà không cần tải cả file `.zip`.
  - Proxy HTTP cục bộ `127.0.0.1` thuần RAM (LRU 32 mục) hỗ trợ tua đầy đủ (`206 Partial Content`) cho entry `STORE` và giải nén luồng cho `DEFLATE`; tự lưu album `.zip` thành Playlist riêng.
- **Lời bài hát đồng bộ (Synced Lyrics — LRCLIB + `.lrc` cục bộ):**
  - Ưu tiên đọc file `.lrc` nằm cạnh file nhạc trên máy, tự tìm miễn phí qua **LRCLIB** nếu chưa có.
  - Nút **`Lời`** ngay trên thanh đầu Now Playing, tự cuộn theo câu đang hát và bấm từng câu để tua nhanh.
- **Hẹn giờ tắt nhạc (Sleep Timer):**
  - Mốc nhanh `15 phút / 30 phút / 1 giờ / 3 giờ / tùy chỉnh`, tùy chọn **Tạm dừng nhạc** hoặc **Thoát app**, kèm badge đếm ngược trực tiếp.
- **Nâng cấp UX thao tác hàng ngày:**
  - **Drag & Drop native Windows (`WM_DROPFILES`):** Kéo thả file/thư mục từ Windows Explorer thẳng vào NeoAmp (không phụ thuộc package ngoài).
  - **Kéo đổi độ rộng Split Deck:** Thanh chia cột kéo thả mượt, double-click để reset, tự lưu `left_pane_width`.
  - **Smooth Audio Fade (~170ms):** Tăng/giảm âm lượng êm khi đổi bài / Pause / Resume (tự động tắt khi bật WASAPI Exclusive).
  - **Lịch sử link đã mở:** Bảng `link_history` (SQLite schema v3), lọc tiếng Việt không dấu, bấm mở lại 1-click, xóa từng mục hoặc xóa tất cả.
- **UX Playlist & Yêu thích thông minh:**
  - Thêm bộ lọc **`♥ Yêu thích`** ngay trên thanh lọc nguồn.
  - **Ghim Playlist** (`is_pinned`) lên thanh lọc nhanh, tự cập nhật số lượng bài.
  - Nút **`+` Thêm vào Playlist** trên từng dòng bài và Now Playing (hỗ trợ tạo playlist mới ngay trong popup).
- **Nâng cấp hiển thị Now Playing:**
  - **Trích xuất ảnh bìa nhúng thuần Dart** (MP3 `ID3v2 APIC/PIC`, FLAC `METADATA_BLOCK_PICTURE`, MP4/M4A/ALAC `covr`) + fallback `cover.jpg`/`folder.jpg` cùng thư mục.
  - **Liquid Glass động:** Nền chuyển sắc mượt theo màu chủ đạo của ảnh bìa từng bài hát.
  - **`P1` hiển thị ảnh bìa bo góc** và chế độ mới **`P3 Đĩa` (Vinyl Turntable)** với đĩa than xoay, nhãn bìa album, ánh sáng phản chiếu cố định và cần kim chuyển động mượt.

### Kiểm thử
- `flutter analyze --no-fatal-infos`: 0 lỗi, 0 cảnh báo.
- `flutter test`: 26/26 unit tests passed.
- `flutter build windows --release`: Thành công (`build\windows\x64\runner\Release\neoamp.exe`).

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
