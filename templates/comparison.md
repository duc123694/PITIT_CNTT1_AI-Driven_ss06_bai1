# So sánh lượt A và lượt B

| # | Quyết định (chép từ AGENTS.md) | Cách kiểm trên web | Lượt A | Lượt B | Bằng chứng |
|---|---|---|---|---|---|
| 1 | Màu thương hiệu `#b3121b` cho tên ứng dụng, mục đang chọn và nút chính | Mở web, xem màu tiêu đề, tab đang chọn, nút đặt phòng và nút hủy lịch | Không đạt | Đạt | Lượt A dùng màu xanh `#2563eb` cho tab đang chọn và nút đặt phòng, tiêu đề màu đen. Lượt B dùng đúng đỏ `#b3121b` cho "Đặt phòng họp", tab đang chọn (chữ + gạch chân), nút "Đặt phòng này" và viền/chữ nút "Hủy lịch". |
| 2 | Thanh điều hướng 3 mục: **Đặt phòng**, **Phòng họp**, **Lịch của tôi** | Quan sát thanh đầu trang và bấm chuyển qua lại giữa các mục | Không đạt | Đạt | Lượt A chỉ có 2 tab ("Phòng họp", "Lịch của tôi"), form đặt phòng gộp dưới màn Phòng họp. Lượt B có đủ 3 mục "Đặt phòng", "Phòng họp", "Lịch của tôi" và chuyển màn bình thường. |
| 3 | Trình bày danh sách bằng thẻ (card), không dùng bảng | Xem màn "Phòng họp" và "Lịch của tôi", thu nhỏ cửa sổ trình duyệt, kiểm tra không có `<table>` | Đạt | Đạt | Cả Lượt A và Lượt B đều dùng lưới thẻ (`room-card`/`booking-card` ở A, `card-grid`/`card` ở B), không dùng thẻ `<table>`. |
| 4 | Định dạng ngày `DD/MM/YYYY` trên giao diện, giữ `YYYY-MM-DD` trong dữ liệu | Mở "Phòng họp" và "Lịch của tôi" xem cách hiển thị ngày; kiểm dữ liệu API/SQLite | Không đạt | Đạt | Lượt A hiển thị `2026-12-14`, `2026-12-15` trên "Lịch của tôi". Lượt B hiển thị `14/12/2026`, `15/12/2026` (kể cả bộ chọn `Ngày: 14/12/2026`), dữ liệu API/DB vẫn là `2026-12-14`. |
| 5 | Màn "Phòng họp" hiển thị tình trạng theo ngày và nút **Đặt phòng này** điền sẵn phòng/ngày | Mở "Phòng họp" ngày `14/12/2026`, đổi ngày, rồi bấm "Đặt phòng này" | Không đạt | Đạt | Lượt A chỉ hiện tên phòng và sức chứa, không có bộ chọn ngày hay khung giờ đã đặt. Lượt B hiện `09:00–10:00 đã đặt` (Phòng Sen), `13:30–14:30 đã đặt` (Phòng Trúc), `Còn trống cả ngày` (Phòng Mai); bấm "Đặt phòng này" chuyển sang "Đặt phòng" với phòng và ngày chọn sẵn. |
| 6 | Màn "Lịch của tôi" cố định người dùng `Nam`, không làm đăng nhập; thẻ có nội dung, phòng, ngày giờ và nhãn trạng thái | Mở "Lịch của tôi", kiểm tra không có nút đăng nhập, không hiện lịch của `Hà`, kiểm đủ thông tin trên thẻ | Đạt một phần | Đạt | Lượt A cố định `Nam`, không có đăng nhập và lọc đúng lịch của `Nam`, nhưng thiếu nhãn trạng thái (`Đã đặt`/`Đã hủy`). Lượt B có đủ tiêu đề, tên phòng, `DD/MM/YYYY · HH:MM–HH:MM` và nhãn trạng thái. |
| 7 | Hủy lịch bằng cách đổi trạng thái (`Đã hủy`), không xóa dòng; ẩn nút Hủy và không chặn đặt trùng giờ | Bấm "Hủy lịch", tải lại trang (F5), rồi thử đặt lại đúng phòng và khung giờ vừa hủy | Không đạt | Đạt | Lượt A gọi `DELETE /api/bookings/:id` xóa hẳn bản ghi, tải lại trang lịch biến mất. Lượt B gọi `PATCH /api/bookings/:id/cancel` đổi `status = 'cancelled'`; tải lại trang thẻ vẫn còn với nhãn `Đã hủy`, ẩn nút "Hủy lịch", và đặt mới cùng khung giờ vẫn thành công. |
| 8 | Hỏi xác nhận trước khi hủy lịch | Bấm "Hủy lịch" rồi chọn hủy bỏ/Giữ lại; bấm lại và xác nhận hủy | Đạt | Đạt | Lượt A hiện `window.confirm` trước khi hủy. Lượt B hiện hộp thoại xác nhận "Xác nhận hủy lịch" với nút "Giữ lại" và "Xác nhận hủy"; chọn "Giữ lại" thì lịch vẫn là `Đã đặt`. |
| 9 | Không thêm, sửa, xóa phòng họp | Kiểm tra màn "Phòng họp" không có nút tạo, sửa hoặc xóa phòng | Đạt | Đạt | Cả Lượt A và Lượt B chỉ hiển thị 3 phòng có sẵn từ SQLite, không có giao diện hay API thêm/sửa/xóa phòng. |
| 10 | Tiếng Việt toàn bộ và không chép dữ liệu mẫu từ mockup | Đọc mọi nhãn, thông báo trên các màn; kiểm danh sách lịch không có dữ liệu giả `Ôn tập sprint` | Đạt | Đạt | Cả hai lượt dùng hoàn toàn tiếng Việt và chỉ đọc dữ liệu thật từ SQLite (`Họp nhóm tuần`, `Demo cho khách`), không chép lịch giả `Ôn tập sprint` trong mockup. |

## Ghi nhanh cả hai lượt

- Màn đã có từ trước có còn dùng được không:
  - **Lượt A**: Form đặt phòng vẫn hoạt động bình thường (được đặt bên dưới danh sách phòng ở màn "Phòng họp"), đặt phòng mới và báo lỗi trùng giờ hoạt động đúng.
  - **Lượt B**: Form đặt phòng vẫn hoạt động ở tab "Đặt phòng" riêng, đặt phòng mới và báo lỗi trùng giờ đúng, đồng thời nhận sẵn phòng và ngày khi bấm "Đặt phòng này" từ màn "Phòng họp".
- Agent thêm gì không được yêu cầu:
  - **Lượt A**: Thêm nút "Tải lại" ở màn "Lịch của tôi" và ghi thêm `(Nam)` vào tiêu đề `Lịch của tôi (Nam)`.
  - **Lượt B**: Không thêm chức năng thừa ngoài yêu cầu và quy ước trong `AGENTS.md`.

## Kết luận (3–5 dòng)

- Số quyết định đạt: lượt A **4 / 10** (thêm 1 đạt một phần), lượt B **10 / 10**.
- Quyết định agent không thể tự đoán: màu thương hiệu `#b3121b`, hủy lịch bằng đổi trạng thái (`Đã hủy`) thay vì xóa dòng trong DB, hiển thị ngày `DD/MM/YYYY` trong khi lưu `YYYY-MM-DD`, bố cục 3 tab riêng và hiển thị khung giờ đã đặt/còn trống theo ngày trên từng thẻ phòng.
- Dòng đã ghi trong AGENTS.md mà agent vẫn làm khác, và đã xử lý ra sao: Không có dòng nào bị làm khác ở lượt B; toàn bộ 10 quyết định trong `AGENTS.md` và bố cục từ hai ảnh trong `docs/design/` đều được thực hiện đúng ngay từ lần chạy đầu.
