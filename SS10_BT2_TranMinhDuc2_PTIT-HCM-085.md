# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

## 1. Nội dung Prompt tối ưu

```text
[Vai trò] 
Act as a Senior System Analyst chuyên viết tài liệu phần mềm.

[Mục tiêu] 
Hãy viết Đặc tả Yêu cầu Chức năng (Functional Requirements) cực kỳ chi tiết cho module "Đăng nhập" của dự án Shop AI. 

[Ngữ cảnh] 
Hệ thống sử dụng chuẩn bảo mật JWT (JSON Web Token) cho việc xác thực và phân quyền theo mô hình Role-Based Access Control (RBAC). Hệ thống được yêu cầu có tính bảo mật cao, tuân thủ các quy tắc chặn đứng tấn công Brute-force.

[Ràng buộc] 
Tài liệu của bạn bắt buộc phải chỉ ra cụ thể cách hệ thống xử lý các bẫy dữ liệu (Edge Cases) sau:
1. Người dùng nhập sai mật khẩu quá 5 lần (Lockout mechanism).
2. Token JWT bị hết hạn (expired) trong lúc phiên làm việc của người dùng đang diễn ra.
3. Tài khoản người dùng đang ở trạng thái khóa (Inactive) nhưng cố tình thực hiện đăng nhập.

[Định dạng] 
Trình bày kết quả dưới dạng Bảng Markdown (Markdown Table) với các cột: 
| ID | Tên Yêu cầu | Mô tả chi tiết | Mức độ ưu tiên | Ngoại lệ / Cách xử lý Edge Cases |
```

## 2. Tài liệu Functional Requirements do AI sinh ra

```markdown
### Đặc tả Yêu cầu Chức năng (Functional Requirements) - Module Đăng Nhập

| ID | Tên Yêu cầu | Mô tả chi tiết | Mức độ ưu tiên | Ngoại lệ / Cách xử lý Edge Cases |
| :--- | :--- | :--- | :---: | :--- |
| **FR-AUTH-01** | Đăng nhập bằng Email/Password | Hệ thống cho phép người dùng nhập Email và Password hợp lệ để đăng nhập. Trả về token JWT và danh sách Role (RBAC) nếu thành công. | Cao | - Email không tồn tại: Thông báo "Tài khoản hoặc mật khẩu không chính xác".<br>- Thiếu trường dữ liệu: Báo lỗi Validation (400 Bad Request). |
| **FR-AUTH-02** | Chống Brute-force (Sai mật khẩu 5 lần) | Hệ thống phải theo dõi số lần nhập sai mật khẩu liên tiếp của từng tài khoản. Nếu vượt quá 5 lần, tài khoản bị tạm khóa. | Cao | **[Bẫy dữ liệu 1]**: Khi nhập sai lần thứ 6, hệ thống từ chối xác thực và trả về lỗi `423 Locked`. Tài khoản bị khóa trong 30 phút. Gửi email cảnh báo bảo mật tới người dùng. |
| **FR-AUTH-03** | Xác thực trạng thái tài khoản (Active/Inactive) | Trước khi cấp JWT, hệ thống phải kiểm tra cờ `status` của tài khoản trong database. Chỉ tài khoản `Active` mới được phép đăng nhập. | Cao | **[Bẫy dữ liệu 3]**: Nếu trạng thái là `Inactive` (do admin khóa hoặc chưa xác thực email), trả về lỗi `403 Forbidden` kèm thông báo: "Tài khoản của bạn đã bị khóa. Vui lòng liên hệ CSKH." |
| **FR-AUTH-04** | Xử lý Refresh Token / Token Expired | Hệ thống sử dụng cặp Access Token (sống ngắn) và Refresh Token (sống dài) để duy trì phiên đăng nhập bảo mật. | Trung bình | **[Bẫy dữ liệu 2]**: Khi Token JWT hết hạn trong lúc làm việc (nhận lỗi `401 Unauthorized`), FE sẽ tự động gửi Refresh Token tới API `/refresh` để lấy Token mới. Nếu Refresh Token cũng hết hạn, bắt buộc chuyển hướng người dùng về trang Đăng nhập. |
| **FR-AUTH-05** | Phân quyền RBAC qua Token Payload | Token JWT sinh ra phải chứa thông tin `roles` (ví dụ: `USER`, `ADMIN`). Hệ thống dựa vào payload này để cấp quyền truy cập các API tương ứng. | Cao | Token bị can thiệp thay đổi payload: Chữ ký không khớp, API gateway từ chối và trả về `401 Unauthorized`. |
```
