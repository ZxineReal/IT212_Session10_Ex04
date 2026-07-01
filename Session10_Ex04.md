1. Prompt yêu cầu Antigravity
Bạn là Senior Software Architect, Solution Architect và Performance Engineer có hơn 15 năm kinh nghiệm xây dựng các hệ thống E-commerce quy mô lớn.

Nhiệm vụ của bạn là viết phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống Guai-api (RESTful API sử dụng Spring Boot, MySQL, JWT Authentication và RBAC).

Mục tiêu:
Sinh ra tài liệu NFR theo chuẩn SRS (IEEE 29148), có thể đưa trực tiếp vào tài liệu đặc tả hệ thống.

Bối cảnh hệ thống:
- Backend: Spring Boot
- Database: MySQL
- Authentication: JWT
- Authorization: RBAC
- Hệ thống phục vụ website bán hàng Shop AI.
- Dự kiến có các đợt Flash Sale với lượng truy cập lớn.
- API phải đảm bảo hiệu năng, khả năng mở rộng và bảo mật.

Yêu cầu bắt buộc:

1. Chỉ sinh phần NFR.
Không mô tả Functional Requirement.

2. Trình bày dưới dạng bảng Markdown.

3. Mỗi yêu cầu phải có:
- ID
- Nhóm NFR
- Thành phần áp dụng
- Nội dung yêu cầu
- Chỉ tiêu kỹ thuật (Metric)
- Điều kiện kiểm thử/Acceptance Criteria
- Mức ưu tiên (High/Medium/Low)

4. AI phải tự phân tích và đề xuất các chỉ tiêu kỹ thuật hợp lý, không được ghi chung chung.

5. Bắt buộc có đầy đủ ba nhóm sau:

A. Response Time
Phân tích và đề xuất:
- Response Time tối đa cho các endpoint tra cứu sản phẩm.
- GET /products
- GET /products/{id}
- GET /categories
- Phân biệt mục tiêu trung bình và tối đa (Average/P95).
- Đề xuất số lượng request đồng thời hệ thống cần đáp ứng.

B. Database Performance
Phân tích hiệu năng MySQL và đề xuất chiến lược Indexing:
- Các bảng cần đánh Index.
- Cột nên tạo Index.
- Composite Index nếu cần.
- Tránh Full Table Scan.
- Giảm thời gian truy vấn.
- Hỗ trợ tìm kiếm sản phẩm, lọc theo category, price, name.
- Chỉ tiêu thời gian truy vấn tối đa.

C. JWT Security & Latency
Phân tích luồng:
Login → JWT Generation → JWT Validation → Authorization.

Đề xuất:
- Thời gian tối đa sinh JWT.
- Thời gian tối đa xác thực JWT.
- Thuật toán ký.
- Thời gian hết hạn Access Token.
- Refresh Token.
- Clock Skew.
- HTTPS bắt buộc.
- Không lưu JWT trong LocalStorage nếu có phương án tốt hơn.
- Chống Replay Attack.
- Chống Token Tampering.
- Quy định về Secret Key.
- Logging và Audit.

6. Mỗi yêu cầu đều phải có chỉ số định lượng cụ thể (ms, TPS, %, giây, phút...).

7. Kết quả cuối cùng chỉ bao gồm bảng Markdown, không giải thích thêm.
2. Bảng tài liệu NFR (Markdown Table)
| ID      | Nhóm NFR               | Thành phần áp dụng | Nội dung yêu cầu                                                                              | Chỉ tiêu kỹ thuật (Metric)                                                                  | Acceptance Criteria                                                            | Ưu tiên |
| ------- | ---------------------- | ------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------- |
| NFR-001 | Response Time          | GET /products      | API tra cứu danh sách sản phẩm phải phản hồi nhanh trong điều kiện tải thông thường.          | Average ≤ 200 ms, P95 ≤ 500 ms                                                              | Kiểm thử với 1.000 người dùng đồng thời, 95% request hoàn thành trong ≤ 500 ms | High    |
| NFR-002 | Response Time          | GET /products/{id} | API xem chi tiết sản phẩm phải phản hồi ổn định.                                              | Average ≤ 150 ms, P95 ≤ 300 ms                                                              | 95% request hoàn thành trong ≤ 300 ms                                          | High    |
| NFR-003 | Response Time          | GET /categories    | API lấy danh mục sản phẩm phải có độ trễ thấp.                                                | Average ≤ 100 ms, P95 ≤ 250 ms                                                              | Không vượt quá 250 ms ở P95                                                    | High    |
| NFR-004 | Response Time          | Product APIs       | Hệ thống phải hỗ trợ tải lớn trong các đợt Flash Sale.                                        | ≥ 2.000 request/giây, ≥ 1.000 người dùng đồng thời                                          | Không vượt quá ngưỡng Response Time đã quy định và tỷ lệ lỗi < 1%              | High    |
| NFR-005 | Database Performance   | MySQL              | Bảng Product phải tạo Index trên ProductID.                                                   | Primary Index                                                                               | Truy vấn theo ID sử dụng Index Scan                                            | High    |
| NFR-006 | Database Performance   | MySQL              | Tạo Index trên CategoryID để tăng tốc lọc sản phẩm theo danh mục.                             | Single Index(CategoryID)                                                                    | Không xảy ra Full Table Scan khi lọc theo Category                             | High    |
| NFR-007 | Database Performance   | MySQL              | Tạo Composite Index cho CategoryID và Price để tối ưu tìm kiếm kết hợp.                       | Composite Index(CategoryID, Price)                                                          | EXPLAIN sử dụng Composite Index                                                | High    |
| NFR-008 | Database Performance   | MySQL              | Tạo Full-text Index hoặc Index phù hợp cho Name để hỗ trợ tìm kiếm sản phẩm.                  | Full-text Index(Name) hoặc Index phù hợp                                                    | Thời gian tìm kiếm ≤ 300 ms                                                    | Medium  |
| NFR-009 | Database Performance   | MySQL              | Tránh Full Table Scan với các truy vấn phổ biến.                                              | ≥ 95% truy vấn sử dụng Index                                                                | Kiểm tra bằng EXPLAIN và thống kê truy vấn                                     | High    |
| NFR-010 | Database Performance   | MySQL              | Thời gian thực thi truy vấn tra cứu sản phẩm phải ổn định.                                    | ≤ 100 ms/truy vấn phổ biến                                                                  | Đạt yêu cầu trong bài kiểm thử tải                                             | High    |
| NFR-011 | JWT Security & Latency | Authentication     | Thời gian sinh JWT sau khi đăng nhập thành công phải thấp.                                    | ≤ 100 ms                                                                                    | Token được sinh trong ≤ 100 ms                                                 | High    |
| NFR-012 | JWT Security & Latency | JWT Filter         | Thời gian xác thực JWT trên mỗi request phải tối ưu.                                          | ≤ 20 ms                                                                                     | 95% request xác thực trong ≤ 20 ms                                             | High    |
| NFR-013 | JWT Security & Latency | JWT                | Thuật toán ký JWT phải đảm bảo an toàn.                                                       | HS256 với Secret Key ≥ 256 bit hoặc RS256                                                   | Token xác thực hợp lệ và không bị giả mạo                                      | High    |
| NFR-014 | JWT Security & Latency | Authentication     | Access Token phải có thời gian sống giới hạn.                                                 | 15 phút                                                                                     | Token hết hiệu lực đúng thời gian cấu hình                                     | High    |
| NFR-015 | JWT Security & Latency | Authentication     | Refresh Token phải được sử dụng để cấp lại Access Token.                                      | Hiệu lực 7 ngày, có thể thu hồi                                                             | Refresh Token hoạt động đúng và bị từ chối khi thu hồi                         | High    |
| NFR-016 | JWT Security & Latency | Security           | Cho phép Clock Skew nhỏ để xử lý chênh lệch thời gian giữa các máy chủ.                       | ≤ 60 giây                                                                                   | Token vẫn hợp lệ trong giới hạn Clock Skew                                     | Medium  |
| NFR-017 | JWT Security & Latency | Transport Security | Mọi API sử dụng JWT phải truyền qua HTTPS.                                                    | TLS 1.2 trở lên                                                                             | Từ chối kết nối HTTP                                                           | High    |
| NFR-018 | JWT Security & Latency | Client Security    | Không lưu JWT trong LocalStorage; ưu tiên HttpOnly Secure Cookie.                             | HttpOnly + Secure + SameSite                                                                | Token không truy cập được qua JavaScript                                       | High    |
| NFR-019 | JWT Security & Latency | Security           | Hệ thống phải chống Replay Attack bằng JWT ID (JTI), thời hạn ngắn và Refresh Token Rotation. | Replay Attack bị từ chối                                                                    | Token cũ không thể sử dụng lại sau khi bị thay thế                             | High    |
| NFR-020 | JWT Security & Latency | Security & Audit   | Mọi sự kiện đăng nhập, cấp phát và xác thực JWT phải được ghi log phục vụ kiểm toán.          | Ghi nhận thời gian, User ID, IP, trạng thái xác thực; không ghi lộ Secret hoặc Token đầy đủ | Nhật ký đầy đủ và đáp ứng yêu cầu kiểm toán                                    | High    |
