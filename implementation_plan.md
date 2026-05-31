# Kiến trúc & Kế hoạch Thực thi: Tổng hợp giờ làm việc

Mục tiêu của kế hoạch này là xây dựng tính năng "Báo cáo chấm công" giúp tổng hợp số giờ làm việc thực tế của từng nhân viên trong 1 tháng dựa trên dữ liệu Check-in/Check-out.

## User Review Required
> [!IMPORTANT]
> Vui lòng xem xét các câu hỏi mở (Open Questions) bên dưới và trả lời để mình có đầy đủ thông tin trước khi bắt đầu code.

## Open Questions
1. **Xử lý ca làm bị lỗi (Quên Check-out):** Nếu một nhân viên có bấm "Bắt đầu ca" nhưng quên bấm "Kết thúc ca", hệ thống nên tính số giờ như thế nào?
   - *Option A:* Không tính giờ cho ca đó (0 giờ) và báo lỗi để quản lý sửa tay.
   - *Option B:* Tự động lấy giờ kết thúc dự kiến của ca đó để tính.
2. **Quy tắc làm tròn thời gian:** Bạn muốn tính tổng thời gian chính xác tới từng phút (VD: 4.15 giờ), hay làm tròn theo block (VD: làm tròn lên/xuống mỗi 15 phút, 30 phút)?
3. **Mức lương (Tùy chọn):** Bạn có muốn bảng báo cáo nhân luôn ra "Tổng lương" không? Nếu có, lương theo giờ của mọi nhân viên có bằng nhau không, hay cần thêm chức năng cài đặt mức lương riêng cho từng người?

## Proposed Changes (Kiến trúc thực thi)

Dữ liệu thực tế hiện đang được lưu ở biến `state.actuals` dưới dạng: 
`{ 'YYYY-MM-DD': { 'ShiftID': { 'EmpID': { start: '08:00', end: '12:00' } } } }`

Chúng ta sẽ xây dựng tính năng báo cáo theo kiến trúc sau:

### 1. Cập nhật Giao diện (UI)
- **Navigation:** Bổ sung thêm 1 tab mới trên Header có tên `Báo cáo` (Report).
- **Report Panel (`panel-report`):** Tạo một section mới chứa:
  - Thanh công cụ (Toolbar): Có ô chọn Tháng (`<input type="month">`) và nút "Xuất báo cáo Excel/CSV".
  - Bảng dữ liệu (Data Table): Hiển thị danh sách nhân viên.
  - Cấu trúc cột của Bảng: `Nhân viên` | `Tổng số ca` | `Tổng giờ làm thực tế` | `Cảnh báo (ca lỗi)` | `(Tổng lương - Nếu có)`

### 2. Xây dựng Logic tính toán (JavaScript)
- **Hàm `calculateActualTime(start, end)`:** Nhận 2 chuỗi giờ dạng `HH:MM`, tính khoảng cách ra số phút và quy đổi thành số giờ (kiểu thập phân).
- **Hàm `generateMonthlyReport(monthStr)`:**
  - Lặp qua danh sách `state.employees`.
  - Với mỗi nhân viên, lặp qua tất cả các ngày trong tháng được chọn.
  - Đối chiếu với `state.actuals` để lấy giờ check-in / check-out.
  - Cộng dồn số giờ. Lưu ý gom nhóm các ca bị thiếu giờ ra (quên check-out) vào danh sách cảnh báo.
- **Hàm `renderReportTab()`:** Đổ dữ liệu từ `generateMonthlyReport` ra bảng HTML. Báo đỏ những nhân viên có ca chưa check-out hoàn tất.

### 3. Cập nhật luồng dữ liệu (Data Flow)
- Không làm thay đổi cấu trúc dữ liệu hiện tại (để đảm bảo tính tương thích ngược với các hàm xuất CSV và Google Sheets). Việc tổng hợp sẽ chỉ đọc (read-only) từ `state.actuals`.

## Checklist Tiến độ thực hiện
- `[ ]` Xác nhận các câu hỏi nghiệp vụ (Open Questions) với người dùng.
- `[ ]` Thêm HTML/CSS cho Tab "Báo cáo" và Bảng thống kê.
- `[ ]` Viết logic JS tính toán tổng giờ (`generateMonthlyReport`).
- `[ ]` Gắn sự kiện (Event Listener) để tự động tính lại báo cáo khi đổi Tháng.
- `[ ]` Cập nhật báo cáo mỗi khi có nhân viên Check-in/Check-out ở tab Dashboard.

## Verification Plan
1. **Mock Data:** Dùng Dashboard để giả lập check-in/check-out cho 2 nhân viên khác nhau vào một vài ngày trong tháng.
2. **Kiểm tra ca hoàn hảo:** Một ca có check-in `08:00`, check-out `12:30` -> Báo cáo phải hiển thị chính xác `4.5 giờ`.
3. **Kiểm tra ca lỗi:** Một ca có check-in nhưng không check-out -> Bảng báo cáo phải hiện đúng logic (0 giờ hoặc giờ dự kiến tùy Option đã chọn) kèm biểu tượng cảnh báo ⚠.
