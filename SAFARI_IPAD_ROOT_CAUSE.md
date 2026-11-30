# Phân tích Root Cause lỗi "chỉ còn nền" trên Safari iPad khi chuyển app rồi quay lại

## Triệu chứng ghi nhận
- Người dùng mở ứng dụng web trên trình duyệt **Safari (iPadOS)** ban đầu khởi chạy và sử dụng bình thường.
- Sau khi treo tab trên Safari và thoát ra ngoài làm tác vụ khác, khi quay lại Safari thì giao diện biến mất, **chỉ còn trơ lớp nền** (màu nền kem/tối) và không thể thao tác tiếp.

---

## Nguyên nhân gốc rễ (Root Cause Analysis)

Hiện tượng này xuất phát từ cách **iPadOS WebKit (Safari)** quản lý vòng đời tiến trình và bộ nhớ GPU của tab nền, va chạm trực tiếp với 3 điểm yếu trong mã nguồn (bao gồm bản đang chạy trên `origin/release` tại commit `ed7b041` và cấu trúc render hiện tại):

### 1. Khả năng cao nhất (nếu Reload vẫn chỉ còn nền): iPadOS Safari tự kill & reload tab nền (JetSam) kích hoạt lỗi crash boot `advanced: true`

- **Bối cảnh bản đang live (`ed7b041`)**: Nhánh `origin/release` trước khi cập nhật bản vá vẫn tồn tại 4 ID thực thể bị trùng giữa lõi Lipid và gói mở rộng nâng cao (`dag`, `insulin`, `glucagon`, `pka`), đồng thời `MG.app.start()` chưa bọc `try/catch` khi nạp `MG.packs.apply(...)`.
- **Cơ chế kích hoạt sau khi chuyển app**:
  1. Trong `settingRow()` ([js/ui/app.js](js/ui/app.js#L1714-L1728)), khi bật **Chế độ nâng cao** trong phần Cài đặt, app ghi ngay `advanced: true` vào `localStorage['mg.v1']`, nhưng ở `openSettings()` ([js/ui/app.js](js/ui/app.js#L1781-L1786)) app chỉ gọi `location.reload()` khi đóng modal (và bỏ qua reload nếu đang mở từ bên trong quiz). Do đó lúc mới bật hoặc khi đã bật trước đó trên tab đang sống, người dùng vẫn sử dụng bình thường.
  2. Trên iPadOS, WebKit rất khắt khe về RAM tab nền (đặc biệt khi bản cũ `ed7b041` nạp file HTML đơn ~2 MB). Khi người dùng chuyển sang app khác, hệ điều hành thu hồi tiến trình WebContent nền (**JetSam**) và tự động **reload lại tab** khi người dùng quay lại Safari.
  3. Lúc reload, `localStorage['mg.v1']` vẫn giữ `advanced: true`. `MG.packs.apply(true)` ném lỗi trùng ID ngay trong `MG.app.start()` **trước khi `host.appendChild(app)` được thực thi**. CSS nền `var(--mg-bg)` ([css/main.css](css/main.css#L176-L190)) vẫn tô màu toàn trang, trong khi `<div id="app"></div>` ([index.html](index.html#L46)) rỗng hoàn toàn → **chỉ còn nền và không thể hồi phục kể cả khi bấm Reload hoặc Back**.

---

### 2. Lỗi đặc thù iPadOS Safari/WebKit khi suspend → resume tab (ngay cả khi KHÔNG bật Chế độ nâng cao)

Ngay cả khi không dùng Chế độ nâng cao, tầng UI và SVG hiện tại có hai điểm dễ kẹt hiển thị khi WebKit đóng băng rồi đánh thức tab trên iPad:

1. **`.mg-backdrop` dùng `position: fixed` + SVG full-viewport có `filter: blur(7px)` và vẽ lại bằng `innerHTML` trên mỗi `resize`**:
   - [css/main.css](css/main.css#L250-L270): `.mg-backdrop` đặt `position: fixed; inset: 0; z-index: 0;` chứa một `<svg>` toàn màn hình áp `filter: blur(7px)` (16–20 `<circle>` + `<radialGradient>` tạo bởi `backdropSVG()` tại [js/ui/app.js](js/ui/app.js#L1008-L1029)).
   - [js/ui/app.js](js/ui/app.js#L1182-L1188): mỗi sự kiện `resize` gọi `scheduleBackdrop()`, ghi đè toàn bộ `backdrop.innerHTML`. Trên iPad Safari, việc ẩn/hiện thanh địa chỉ, xoay màn hình, Split View/Slide Over hoặc resume từ nền đều phát sinh `resize`.
   - Khi rời Safari, iPadOS giải phóng GPU backing store để tiết kiệm RAM. Lúc quay lại, hiệu ứng blur toàn màn hình + mutation DOM trên lớp `fixed` kết hợp việc `.mg-stage` ([css/main.css](css/main.css#L265-L270)) chưa cô lập stacking context (`isolation: isolate`) dễ gây lỗi WebKit compositor mất tile nội dung của `.mg-stage`, chỉ còn thấy nền.

2. **Thiếu listener vòng đời `pageshow` (`event.persisted`) / `visibilitychange` ở tầng `MG.app`**:
   - Toàn bộ codebase chưa đăng ký `pageshow` hay `pagehide`. Listener `visibilitychange` duy nhất nằm trong [js/ui/modes-ui.js](js/ui/modes-ui.js#L1122-L1125) chỉ dùng để dừng/chạy đồng hồ quiz (`syncClock()`).
   - Khi Safari khôi phục trang từ **bfcache** hoặc resume tab bị suspend:
     - Nếu tab bị treo đúng lúc có `html.mg-lock` ([css/main.css](css/main.css#L181-L183)) hoặc animation `.mg-screen.is-entering` ([css/main.css](css/main.css#L212-L215), [L280-L282](css/main.css#L280-L282) bắt đầu từ `opacity: 0`), trình duyệt có thể kẹt trạng thái không repaint.
     - Trong Quiz, nếu WebKit resume qua khung hình tạm kích thước `0×0` hoặc đổi kích thước viewport, `fitTo()` ([js/engine/chart.js](js/engine/chart.js#L1824-L1832)) trả `false` khi `!v.w || !v.h`, còn `onResize()` ([js/engine/chart.js](js/engine/chart.js#L1946)) bỏ qua căn chỉnh nếu người dùng đã từng pan/zoom (`userMoved === true`), có thể làm sơ đồ trôi khỏi vùng nhìn thấy.

---

### 3. Khả năng phụ: Mạng chập chờn / tải dở script khi Safari tự reload tab nền & thiếu fallback UI

- Cả [index.html](index.html#L15-L47) (15 `<script defer>`) và bản monolith cũ đều áp dụng màu nền `var(--mg-bg)` ngay từ `<head>`, trong khi `<div id="app"></div>` rỗng hoàn toàn cho đến khi script cuối cùng (`MG.app.start()` tại [js/ui/app.js](js/ui/app.js#L2214-L2217)) chạy xong.
- Hiện chưa có boot watchdog / UI dự phòng nếu một script tải lỗi hoặc bị ngắt giữa chừng lúc Wi-Fi iPad vừa kết nối lại sau khi wake, khiến người dùng chỉ thấy một màn hình nền trơn không có nút tải lại.
- *(Ghi chú vận hành)*: Khi nâng cấp từ bản redirect cũ sang cấu trúc `index.html` đa file và gỡ bỏ `pathway_quiz_vi_final.html`, các tab Safari cũ từng mở trực tiếp URL `.../pathway_quiz_vi_final.html` có thể gặp HTTP 404 nếu không làm mới từ root URL.

---

## Cách phân biệt nhanh từ phía người dùng

| Thao tác kiểm tra trên iPad | Ý nghĩa |
|---|---|
| Bấm **Reload (↻)** vẫn chỉ thấy nền (hoặc mở tab mới vẫn trắng/nền trơn) | Khớp **Nguyên nhân #1** (`localStorage` kẹt `advanced: true` trên bản deploy cũ chưa có bản vá). |
| Bấm **Reload (↻)** thì hiển thị và chơi lại bình thường | Khớp **Nguyên nhân #2 hoặc #3** (lỗi GPU compositor / `resize` / rớt tải script khi Safari wake tab nền). |

---

## Hướng khắc phục

1. **Đã xử lý trong bản vá deploy kế tiếp (`v1.2.0`)**: Gộp 4 ID trùng giữa `js/data/pathways.js` và `js/packs/advanced-entities.js`, bổ sung `try/catch` trong `MG.app.start()` ([js/ui/app.js](js/ui/app.js#L1193-L1201)) để tự quay về chế độ cơ bản nếu pack lỗi, triệt tiêu Nguyên nhân #1.
2. **Đề xuất cho vòng tối ưu Safari iPad tiếp theo**:
   - Loại bỏ `filter: blur(7px)` nặng GPU trên `.mg-backdrop svg` (dùng gradient mềm sẵn) và thêm `isolation: isolate` cho `.mg-app` / `.mg-stage`.
   - Thêm listener `pageshow` / `visibilitychange` ở `MG.app` để kiểm tra `stage` và chỉ vẽ lại backdrop khi kích thước thật sự đổi.
   - Bổ sung boot watchdog nhỏ trong `index.html` hiện thông báo kèm nút **"Tải lại trang"** nếu quá thời gian chờ mà `.mg-app` chưa mount.
