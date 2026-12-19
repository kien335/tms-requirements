# TMS — Hệ thống Quản lý Đào tạo (ICTU)

Repository quản lý yêu cầu (Requirements Management) cho dự án **Hệ thống Quản lý Đào tạo (TMS) — ICTU**, xây dựng theo hướng dẫn **Chương 5 — Công cụ hỗ trợ quản lý yêu cầu**.

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Sinh viên thực hiện (MSSV):** `DTC245200134`
- **Thời gian:** 12 tháng (chia 3 giai đoạn Milestone)
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu & Milestone
- **NEED** → Issue Epic với tiền tố `[NEED]`, nhãn `feature` + `NEED-xx` (đại diện mục tiêu nghiệp vụ)
- **FEAT** → Issue Epic dùng template *Feature Request*, nhãn `feature` + `NEED-xx` (chứa Task List liên kết các UC con)
- **UC** → Issue dùng template *User Story*, nhãn `use-case` + `NEED-xx` (chỉ rõ `FEAT ID` cha)
- **SUPL** → Issue với nhãn `non-functional` + `FURPS-*` + `NEED-xx` (liên kết FEAT và UC liên quan)
- **CR** → Issue dùng template *Change Request*, nhãn `change-request` (kiểm soát thay đổi sau baseline)
- **Milestone** → 3 giai đoạn phát hành: `Phase 1 — MVP`, `Phase 2 — Enhanced`, `Phase 3 — Advanced`

### Trạng thái yêu cầu (GitHub Projects Kanban Board)
| Cột Projects | Ý nghĩa |
| :--- | :--- |
| **Backlog** | Chưa được ưu tiên cho sprint hiện tại |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ và viết Acceptance Criteria |
| **Specified** | Đã đặc tả đầy đủ, sẵn sàng cho developer (`ready-for-dev`) |
| **In Development** | Developer đang triển khai code (`in-progress`, có branch/PR liên kết) |
| **In Review** | QA đang kiểm thử / PR đang được review |
| **Done** | Đã hoàn thành, đã merge và đóng issue |

### Traceability & Tự động hóa (CI/CD)
- Mỗi **NEED** chứa Task List liên kết đến các **FEAT** con; mỗi **FEAT** chứa Task List liên kết đến các **UC** con.
- Mỗi **UC** ghi rõ `FEAT ID: FEAT-xx` liên quan; mỗi **SUPL** liên kết đến cả `FEAT` và `UC` chịu tác động.
- Mỗi **Pull Request (PR)** phải đề cập ít nhất 1 issue (ví dụ: `Closes #14`).
- Các workflow GitHub Actions tự động (`.github/workflows/`):
  - `label-issue.yml`: Tự động gán nhãn loại yêu cầu, `needs-analysis` (trừ `bug`), `NEED-xx` và `FURPS-*` khi mở issue mới.
  - `auto-close-issue.yml`: Tự động đóng issue liên kết và ghi nhận xét khi PR có từ khóa `Closes #...` được merge.
  - `check-traceability.yml`: Quét định kỳ 09:00 thứ Hai hàng tuần (giờ VN, `0 2 * * 1` UTC) để phát hiện GAP (`FEAT` thiếu `NEED`, `UC` thiếu `FEAT`, `SUPL` thiếu `FEAT`/`UC`).

## Liên kết nhanh
- [Kanban Board (GitHub Projects)](https://github.com/users/kien335/projects/1)
- [Issue Templates](https://github.com/kien335/tms-requirements/issues/new/choose)
- [Traceability Matrix](https://github.com/kien335/tms-requirements/blob/main/docs/Traceability-Matrix.md)
- [GitHub Discussions](https://github.com/kien335/tms-requirements/discussions)
- [GitHub Actions](https://github.com/kien335/tms-requirements/actions)
