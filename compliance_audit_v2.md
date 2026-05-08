# AI Compliance Audit — AI Cho Thuê Tài Khoản Tự Động
**Ngày rà soát:** 08/05/2026

## Danh sách vi phạm pháp lý tiềm năng

VI PHẠM 1: Marketing thổi phồng khả năng tạo tài khoản tự động ("tạo 1000 tài khoản/ngày")
- Luật áp dụng: Bộ luật Hình sự VN
- Điều: Điều 198 (Lừa dối khách hàng)
- Bằng chứng trong sản phẩm: Twitter Pitch ghi "AI tạo 1000 tài khoản tự động mỗi ngày", nhưng Pitch Memo lại ghi "Tỷ lệ thành công là 80%".
- Pattern khớp với: Vụ kẹo Kera (Marketing thổi phồng claim không có evidence thực tế).
- Hành động sửa:
  1. Chỉnh claim trên mọi ấn phẩm truyền thông xuống 80% cho khớp data.
  2. Bổ sung chú thích "Dựa trên kết quả pilot nội bộ 4 tuần".
  3. Lập hồ sơ Nhật ký kiểm thử claim AI định kỳ.
- Deadline: Cần sửa ngay.

VI PHẠM 2: Thổi phồng độ an toàn của hệ thống ("an toàn tuyệt đối")
- Luật áp dụng: Bộ luật Hình sự VN
- Điều: Điều 198 (Lừa dối khách hàng)
- Bằng chứng trong sản phẩm: Pitch Memo ghi "hệ thống an toàn tuyệt đối", nhưng PRD lại ghi rủi ro "có thể bị hack nếu không bảo mật đúng cách".
- Pattern khớp với: Vụ kẹo Kera ("Biết rõ" AI còn lỗ hổng nhưng "cố ý" truyền thông là hoàn hảo").
- Hành động sửa:
  1. Loại bỏ từ "tuyệt đối" khỏi các văn bản pitch.
  2. Định nghĩa rõ "an toàn cao với các biện pháp bảo mật tiêu chuẩn".
  3. Xây dựng quy trình founder ký duyệt nội dung marketing.
- Deadline: Cần sửa ngay.

VI PHẠM 3: Xử lý dữ liệu cá nhân chưa xin phép Consent
- Luật áp dụng: Luật Bảo vệ dữ liệu cá nhân (PDPL)
- Điều: Điều 11 (Sự đồng ý của chủ thể dữ liệu)
- Bằng chứng trong sản phẩm: Hệ thống thu thập thông tin cá nhân (tên, email, SĐT) ngay từ khi bắt đầu thuê tài khoản mà chưa có luồng hiển thị Privacy Policy và xin Consent.
- Pattern khớp với: Vụ rò rỉ CIC (Thu thập, xử lý trái phép).
- Hành động sửa:
  1. Thêm 1 luồng tin nhắn tự động khi user mới vào hệ thống: "Bằng việc sử dụng dịch vụ, bạn đồng ý với Privacy Policy [Link]...".
  2. Lưu log consent timestamp của từng User_ID.
  3. Bổ sung nút Opt-out cho người dùng.
- Deadline: 1/1/2026 (đã qua, cần triển khai MVP ngay).

VI PHẠM 4: Chuyển dữ liệu người dùng ra nước ngoài không có CTIA
- Luật áp dụng: Luật Bảo vệ dữ liệu cá nhân (PDPL)
- Điều: Điều 30 (Chuyên biệt cho AI/Big Data) và Điều 8
- Bằng chứng trong sản phẩm: Kiến trúc gọi API gpt-4o-mini (OpenAI, server Mỹ) chuyển nguyên văn nội dung có chứa thông tin định danh người dùng.
- Pattern khớp với: Vụ rò rỉ CIC (Thiếu kiểm soát bảo mật từ thiết kế).
- Hành động sửa:
  1. Soạn thảo và nộp báo cáo CTIA cho Bộ Công an.
  2. Tích hợp filter Data Masking: Xóa email, SĐT trước khi gửi JSON payload sang OpenAI.
  3. Bật Zero Data Retention trên tài khoản OpenAI API.
- Deadline: Trong 60 ngày từ lúc bắt đầu xử lý dữ liệu.

VI PHẠM 5: Thiết kế hệ thống thiếu nhãn AI (Thiếu minh bạch)
- Luật áp dụng: Luật AI Việt Nam (134/2025/QH15)
- Điều: Điều 9 (Phân loại rủi ro) và các quy định về Tầng Trung Bình
- Bằng chứng trong sản phẩm: PRD mô tả AI Cho Thuê Tài Khoản là hệ thống tự động, nhưng không có yêu cầu dán nhãn "Bạn đang sử dụng AI" để người dùng không bị nhầm lẫn.
- Pattern khớp với: Quy định bắt buộc của Luật AI VN (Tầng trung bình).
- Hành động sửa:
  1. Ghim cố định thông báo "AI Assistant - Có thể nhầm lẫn" trên giao diện.
  2. Thực hiện khai báo hệ thống trên Cổng thông tin AI Quốc gia.
  3. Công khai thông tin thuật toán mức cơ bản trong Help Center.
- Deadline: Trước 1/3/2027 (12 tháng ân hạn).

VI PHẠM 6: Claim thiếu số liệu (Giảm 20 giờ quản lý tài khoản)
- Luật áp dụng: Bộ luật Hình sự VN
- Điều: Điều 198 (Lừa dối khách hàng)
- Bằng chứng trong sản phẩm: Pitch Memo nói "Giảm 20 giờ quản lý tài khoản" nhưng trong Success Metrics của PRD không hề có cách đo hay dữ liệu đo giờ.
- Pattern khớp với: Vụ kẹo Kera (Tuyên bố tính năng không có cơ sở xác thực).
- Hành động sửa:
  1. Thay bằng "Giảm 50% lượng công việc thủ công" vì đây là số đo được từ log hệ thống.
  2. Bắt đầu tracking time spent của admin để có con số giờ thật sự.
  3. Có log đối soát kết quả.
- Deadline: Ngay lập tức.

VI PHẠM 7: Rủi ro liên đới API lừa đảo/lạm dụng hệ thống thuê tài khoản (Vendor Risk)
- Luật áp dụng: Bộ luật Hình sự VN
- Điều: Điều 324 (Rửa tiền) / Luật An ninh mạng
- Bằng chứng trong sản phẩm: Không có cơ chế trong PRD ngăn chặn user "thuê hộ" hoặc spam hệ thống liên tục để tạo tài khoản giả rồi bán/trao đổi. Nếu hệ thống vô tình tiếp tay cho việc "tạo tài khoản bất hợp pháp", admin có thể bị liên đới trách nhiệm.
- Pattern khớp với: Vụ Shark Bình / Pips (Cung cấp công cụ tự động cho user lợi dụng, có dấu hiệu bất thường nhưng không chặn).
- Hành động sửa:
  1. Xây dựng Rate Limit (giới hạn mỗi user chỉ được thuê 5 tài khoản/tháng).
  2. Xây dựng cảnh báo lạm dụng (Abuse monitoring) báo cho Admin.
  3. Cập nhật Quy định sử dụng (ToS).
- Deadline: Trong quá trình xây dựng MVP.
