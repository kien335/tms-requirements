# UC-DK-03: Xem lịch sử đăng ký môn học

- **FEAT liên quan:** FEAT-01 — Đăng ký môn học trực tuyến
- **NEED liên quan:** NEED-01 — Tự động hóa đăng ký môn học
- **Mức ưu tiên:** `P2-Medium`
- **Milestone:** `Phase 1 — MVP`
- **MSSV thực hiện:** `DTC245200134`

## 1. User Story
**Là một** sinh viên,  
**tôi muốn** xem lại toàn bộ lịch sử đăng ký và hủy môn học theo từng học kỳ,  
**để** đối chiếu kết quả đăng ký và tra cứu mã giao dịch xác nhận khi cần.

## 2. Acceptance Criteria
- [x] Lọc được lịch sử thao tác theo học kỳ và năm học
- [x] Hiển thị đầy đủ mã lớp, tên môn, số tín chỉ, thời gian thao tác và trạng thái (`Đăng ký` / `Hủy`)
- [x] Cho phép xem chi tiết mã giao dịch xác nhận

## 3. Luồng chính (Main Flow)
1. Sinh viên chọn mục **Lịch sử đăng ký môn** trên cổng sinh viên.
2. Hệ thống tải danh sách thao tác của học kỳ hiện tại (mặc định).
3. Sinh viên lọc theo học kỳ hoặc tìm kiếm theo mã học phần.
4. Hệ thống hiển thị bảng lịch sử gồm thời gian, hành động, mã lớp, số tín chỉ và mã giao dịch.

## 4. Luồng ngoại lệ (Exception Flows)
1. **Chưa có lịch sử:** Hiển thị trạng thái trống kèm hướng dẫn quay lại trang đăng ký môn.

## 5. Đặc tả dữ liệu trả về (mẫu)
| Trường | Kiểu | Mô tả |
| :--- | :--- | :--- |
| `transactionId` | String | Mã giao dịch xác nhận duy nhất |
| `semester` | String | Học kỳ (vd: `2026-2027-HK1`) |
| `courseCode` | String | Mã học phần |
| `classSectionCode` | String | Mã lớp học phần |
| `credits` | Integer | Số tín chỉ |
| `action` | Enum | `REGISTER` hoặc `CANCEL` |
| `createdAt` | DateTime | Thời gian thao tác (UTC+7) |

## 6. Kiểm thử chấp nhận (Smoke Test Scenarios)
1. Sinh viên có 3 lượt đăng ký và 1 lượt hủy trong HK1 → hiển thị đủ 4 bản ghi đúng thứ tự thời gian giảm dần.
2. Chuyển bộ lọc sang HK chưa từng đăng ký → hiển thị thông báo trạng thái trống.
3. Thời gian phản hồi trung bình `<= 1.5s` với lịch sử 10 học kỳ.
