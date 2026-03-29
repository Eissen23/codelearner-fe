# Tài liệu Mô tả Frontend - Website Học và Luyện tập Lập trình

## 1. Mục đích

Thành phần Frontend của hệ thống được xây dựng nhằm cung cấp một **giao diện trực quan, logic và dễ sử dụng** cho người dùng. Mục đích chính bao gồm:

- **Trải nghiệm người dùng:** Cung cấp môi trường tương tác để người học tiếp cận lý thuyết (thông qua các bài viết, khóa học) và thực hành lập trình (thông qua tập bài toán).
- **Tương tác thời gian thực:** Cho phép người dùng soạn thảo mã nguồn, thực thi và nhận kết quả phản hồi ngay lập tức từ hệ thống chấm bài và AI.
- **Quản lý nội dung:** Cung cấp các phân khu chức năng riêng biệt cho từng đối tượng (Người dùng, Người quản lý, Chủ tổ chức) để quản lý tiến trình học tập, bài viết và tài nguyên của tổ chức.

## 2. Cấu trúc và Công nghệ

Frontend được phát triển theo kiến trúc **Headless Decouple Architecture**, tách biệt hoàn toàn với Backend và giao tiếp thông qua **RestAPI**.

### Công nghệ sử dụng:

- **Framework chính:** ReactJS.
- **Môi trường thực thi:** Node.js.
- **Đóng gói:** Docker.
- **Triển khai:** Nền tảng Render.com (hệ điều hành Ubuntu 22.0).

### Các thành phần giao diện chính:

- **Trang chủ:** Hiển thị tổng quan các khóa học nổi bật, bài toán mới và các tổ chức tiêu biểu.
- **Danh sách bài toán:** Hỗ trợ bộ lọc theo danh mục, độ khó và các tập bài toán (Problem Sets).
- **Giao diện lập trình (Code Editor):** Bao gồm trình soạn thảo mã nguồn phù hợp, khu vực xem mô tả bài toán, xem Test Case và bảng điều khiển (Run/Submit).
- **Khu vực quản trị (Dashboards):** Chia làm các phân khu:
  - _User's section:_ Quản lý thông tin cá nhân, bài nộp, khóa học đã tham gia.
  - _Organization's head section:_ Quản lý tổ chức, khóa học và tập bài toán của tổ chức.
  - _Moderator's section:_ Quản lý bài viết và hỗ trợ chuyên môn.

## 3. Luồng cơ bản (Usecase Giải bài toán)

Giao diện Frontend đóng vai trò điều phối chính trong luồng xử lý bài nộp của người dùng:

1.  **Tiếp nhận:** Người dùng chọn một bài toán, Frontend gọi API để lấy và hiển thị thông tin bài toán cùng trình soạn thảo mã nguồn.
2.  **Thực thi thử:** Khi người dùng chọn "Chạy mã nguồn", Frontend gửi yêu cầu đến Backend (kết nối với Judge0) và nhận về trạng thái/kết quả thực thi để hiển thị cho người dùng.
3.  **Nhận đánh giá AI:**
    - Nếu kết quả thực thi chính xác, hệ thống sẽ gửi prompt (bao gồm mã nguồn và mô tả bài toán) đến AI (Ollama).
    - Frontend tiếp nhận phản hồi từ AI và hiển thị các đánh giá chi tiết về: **Hiệu quả, Phong cách lập trình, Rủi ro mã nguồn và Gợi ý cải thiện**.
4.  **Nộp bài:** Sau khi hài lòng với kết quả, người dùng chọn "Nộp bài", Frontend gửi yêu cầu lưu trữ chính thức vào hệ thống thông qua Backend.
