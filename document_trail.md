# Document Trail — AI Cho Thuê Tài Khoản Tự Động
**Date:** 08/05/2026

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại | Status | Link/Path | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI | ✗ | None | 15/05/2026 |
| 2 | Hồ sơ rà soát điều khoản vendor | ✗ | None | 20/05/2026 |
| 3 | Nhật ký giám sát giao dịch bất thường | ✓ | Nằm trong log hệ thống khi confidence < 0.8 | Đã có |
| 4 | DPIA / CTIA đã nộp | ✗ | None | 15/06/2026 |
| 5 | Phê duyệt nội dung marketing | ✗ | None | 10/05/2026 |

## TOP 1 ưu tiên
**Loại:** #4 - DPIA / CTIA đã nộp
**Lý do:** AI Cho Thuê Tài Khoản Tự Động sử dụng mô hình OpenAI API (Mỹ) để xử lý dữ liệu yêu cầu của người dùng. Việc này là "chuyển dữ liệu ra nước ngoài". Nếu rò rỉ mà không có Đánh giá tác động (CTIA), có thể bị phạt 10x doanh thu theo Điều 8 PDPL (Pattern vụ CIC).

## Template build trong 1 tuần
### Người chịu trách nhiệm: Founder (Nguyễn Hoàng Việt Hùng) + CTO
### Tần suất cập nhật: 1 lần ngay bây giờ + Cập nhật khi thêm luồng dữ liệu mới.
### Sample 3-5 dòng:
**Báo cáo Đánh giá tác động chuyển dữ liệu ra nước ngoài (CTIA)**
1. Bên chuyển đổi: AI Cho Thuê Tài Khoản Tự Động (Công ty chủ quản tại VN).
2. Bên tiếp nhận: OpenAI LLC (Hoa Kỳ), sử dụng gpt-4o-mini API.
3. Loại dữ liệu cá nhân: Tên, Email, SĐT, Nội dung yêu cầu thuê tài khoản.
4. Biện pháp bảo vệ: Data masking (ẩn email, SĐT trước khi truyền qua API), thiết lập Zero Data Retention policy với OpenAI.
5. Đánh giá rủi ro: Mức độ thấp do đã mask các thông tin định danh nhạy cảm.
