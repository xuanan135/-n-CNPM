DMART — Website Quản Lý Cửa Hàng Bán Đồ Điện Tử
Ứng dụng web Spring Boot quản lý hoạt động kinh doanh cửa hàng bán máy tính, laptop và điện thoại DMART, bao gồm quản lý danh mục sản phẩm, tài khoản và phân quyền, giỏ hàng và đơn hàng, trợ lý Chatbot tư vấn, thống kê doanh thu trực quan và đánh giá sản phẩm. 
Công nghệ
•	Java 25
•	Spring Boot 4.2.0, Spring Web (MVC & REST API), Spring Security, Spring Data JPA (Hibernate)
•	Thymeleaf, Bootstrap 5.3, Vanilla JavaScript và Chart.js
•	Microsoft SQL Server (Dmart)
•	Maven Wrapper (mvnw, mvnw.cmd)
•	JUnit 5 (kiểm thử đơn vị và tích hợp cơ bản) 
Vai trò & Phân quyền
Hệ thống ánh xạ vai trò từ bảng Roles và Authorities thông qua SecurityConfig với 3 nhóm người dùng:
•	Admin (ROLE_ADMIN): Toàn quyền quản trị hệ thống, bao gồm quản lý tài khoản (/admin-accounts.html), sản phẩm, danh mục, thương hiệu, đơn hàng, Dashboard thống kê, quản lý bình luận và kiểm tra kết nối cơ sở dữ liệu (/test-db).
•	Staff (STAF / ROLE_STAFF): Nhân viên cửa hàng — quản lý sản phẩm, đơn hàng, bình luận và theo dõi Dashboard doanh thu (/admin-*.html, trừ trang quản lý tài khoản).
•	Customer (CUST / ROLE_CUSTOMER): Khách hàng — xem và tìm kiếm sản phẩm, tương tác với Chatbot DMART, quản lý giỏ hàng, đặt hàng, xem lịch sử đơn hàng, cập nhật thông tin cá nhân và gửi bình luận/đánh giá sao cho sản phẩm. 
Phân hệ chức năng chính
•	Phân hệ 1 — Cơ sở dữ liệu & Chatbot DMART: Thiết kế schema SQL Server (Dmart.sql), dữ liệu mẫu và Chatbot hỗ trợ hỏi đáp, tư vấn laptop/PC/điện thoại, tìm kiếm sản phẩm và tra cứu đơn hàng khi đã đăng nhập.
•	Phân hệ 2 — Quản lý sản phẩm: Trang chủ, danh sách và chi tiết sản phẩm, tìm kiếm/lọc, quản lý danh mục, nhà sản xuất, hình ảnh và giá bán.
•	Phân hệ 3 — Tài khoản & phân quyền: Đăng ký, đăng nhập, đăng xuất, quản lý hồ sơ, đổi mật khẩu, bảo vệ tài nguyên theo vai trò và xác thực CSRF.
•	Phân hệ 4 — Giỏ hàng & đơn hàng: Thêm/cập nhật/xóa giỏ hàng, tính tổng tiền, thanh toán tạo đơn hàng, xem lịch sử mua hàng và quản lý đơn hàng.
•	Phân hệ 5 — Thống kê & đánh giá: Dashboard quản trị (KPI tổng quan), thống kê & biểu đồ doanh thu theo tháng/năm, Top 10 sản phẩm bán chạy/bán chậm, bình luận & đánh giá sao theo sản phẩm và quản lý bình luận (lọc, ẩn/hiện, xóa). 
Quy tắc làm việc
•	Mỗi thành viên phát triển trên phần chức năng/nhánh riêng, đồng bộ code mới nhất từ GitHub trước khi cập nhật và kiểm thử chạy ổn định trên máy local trước khi đẩy code lên cho nhóm.
•	Không đẩy mật khẩu SQL Server cá nhân hoặc cấu hình riêng của máy trong file application.properties lên repository chung.
•	Mọi thay đổi cấu trúc bảng trong SQL Server (như mở rộng bảng Comments) cần được cập nhật thống nhất vào file Dmart.sql để các thành viên khác chạy lại đồng bộ.
Chạy ứng dụng local
1. Yêu cầu môi trường
•	JDK 25 đã được cài đặt (.\mvnw.cmd --version hiển thị Java 25).
•	Microsoft SQL Server đang chạy (đã bật TCP/IP cổng 1433 và chế độ SQL Server and Windows Authentication mode).
•	SQL Server Management Studio (SSMS) (hoặc công cụ tương đương) để khởi tạo database Dmart.
2. Cấu hình kết nối
Mở file dmart/dmart/src/main/resources/application.properties và cập nhật lại thông tin kết nối SQL Server phù hợp với máy local của bạn:
Properties
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=Dmart;encrypt=true;trustServerCertificate=true;
spring.datasource.username=YOUR_SQL_USERNAME
spring.datasource.password=YOUR_SQL_PASSWORD
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
server.port=8080
Lưu ý: Giữ spring.jpa.hibernate.ddl-auto=none để Hibernate không tự ý thay đổi cấu trúc bảng đã khởi tạo từ Dmart.sql. Không commit lại file này nếu bạn chỉ thay đổi tài khoản/mật khẩu SQL của máy cá nhân.
3. Khởi động ứng dụng
Di chuyển vào thư mục chứa file pom.xml (dmart/dmart) rồi chạy lệnh:
•	Windows (Command Prompt / PowerShell):
PowerShell
cd dmart\dmart
.\mvnw.cmd spring-boot:run
•	macOS / Linux:
Bash
cd dmart/dmart
./mvnw spring-boot:run
Sau khi console hiển thị Started DmartApplication in ... seconds, truy cập:
•	Trang chủ khách hàng: http://localhost:8080
•	Đăng nhập: http://localhost:8080/login.html
•	Dashboard quản trị (Admin/Staff): http://localhost:8080/admin-dashboard.html
•	Quản lý bình luận (Admin/Staff): http://localhost:8080/admin-comments.html
Dừng ứng dụng bằng tổ hợp phím Ctrl + C.
Cơ sở dữ liệu local (SQL Server)
1.	Mở SSMS, kết nối vào SQL Server local và chạy toàn bộ file Dmart.sql ở thư mục gốc repository. Script sẽ tự tạo database Dmart với 10 bảng (Accounts, Roles, Authorities, Categories, Manufactures, Products, Product_Distribute, Orders, OrderDetails, Comments) cùng dữ liệu mẫu (6 tài khoản, 7 danh mục, 52 sản phẩm, 5 đơn hàng và 5 bình luận). 
2.	Để sử dụng đầy đủ tính năng Bình luận & đánh giá sản phẩm của Phân hệ 5 (nếu file Dmart.sql chưa gộp sẵn), chạy bổ sung đoạn SQL mở rộng bảng Comments (Contents NVARCHAR(500), thêm cột ProductId, Rating, Status và khóa ngoại FK_Comments_Products). 
3.	Khi cần làm mới dữ liệu local từ đầu, dừng ứng dụng, xóa database Dmart trên SQL Server local rồi chạy lại Dmart.sql.
Tài khoản mẫu mặc định dùng cho môi trường local:
Vai trò	Username	Password	Ghi chú
Admin	Acc1	123	Toàn quyền quản trị & truy cập Dashboard
Staff	nhanvien01, quanly01	123456	Quản lý sản phẩm, đơn hàng, bình luận, thống kê
Customer	khachhang01, khachhang02, khachhang03	123456	Mua hàng, xem lịch sử, bình luận & đánh giá
Kiểm thử
Chạy bộ kiểm thử tự động (JUnit 5) từ thư mục dmart/dmart:
PowerShell
# Windows
.\mvnw.cmd test

# macOS / Linux
./mvnw test
Bộ test hiện có gồm DmartApplicationTests, CompactPasswordEncoderTest và ChatbotServiceTest. Đối với kiểm thử giao diện và phân quyền, khởi động ứng dụng local và kiểm tra trực tiếp trên trình duyệt theo từng nhóm vai trò (Acc1, nhanvien01, khachhang01). 
Cấu trúc repository
Plaintext
DienTu_Dmart/
├── Dmart.sql                        # Kịch bản tạo database SQL Server và dữ liệu mẫu
├── README.md                        # Tài liệu hướng dẫn dự án
└── dmart/
    └── dmart/                       # Thư mục dự án Spring Boot (chứa pom.xml)
        ├── .mvn/                    # Cấu hình Maven Wrapper
        ├── mvnw
        ├── mvnw.cmd
        ├── pom.xml                  # Khai báo dependencies và Java 25
        └── src/
            ├── main/
            │   ├── java/com/dmart/dmart/
            │   └── resources/
            │       ├── application.properties
            │       ├── static/      # Ảnh sản phẩm (images/) và script Chatbot (js/chatbot.js)
            │       └── templates/   # Giao diện HTML Thymeleaf (khách hàng & quản trị)
            └── test/                # Mã nguồn kiểm thử JUnit 5
Cấu trúc package chính (com.dmart.dmart):
Plaintext
com.dmart.dmart/
├── DmartApplication.java            # Điểm khởi chạy ứng dụng Spring Boot
├── config/                          # SecurityConfig, CompactPasswordEncoder, UploadResourceConfig
├── controller/                      # REST API & View Controller (Catalog, Auth, Cart, Order, Chatbot, Dashboard, Comment)
├── dto/                             # Request/Response & View DTO (Cart, Order, Dashboard, Revenue, TopProduct, Comment)
├── entity/                          # 10 JPA Entity ánh xạ tới bảng SQL Server
├── repository/                      # Spring Data JPA Repository và Native Query thống kê
└── service/                         # Xử lý nghiệp vụ (CartService, OrderService, ChatbotService, ReportService, CommentService)
Luồng kiến trúc chuẩn của ứng dụng là Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ SQL Server.
Các tệp và thư mục quan trọng:
•	Dmart.sql: Tệp gốc khởi tạo schema và dữ liệu mẫu cho database Dmart.
•	dmart/dmart/src/main/resources/application.properties: Cấu hình kết nối SQL Server, JPA và cổng chạy ứng dụng.
•	dmart/dmart/src/main/java/com/dmart/dmart/config/SecurityConfig.java: Cấu hình xác thực, CSRF và phân quyền đường dẫn theo vai trò.
•	dmart/dmart/src/main/resources/templates/: Giao diện người dùng (index.html, products.html, product-detail.html, cart.html, checkout.html, history.html, profile.html) và giao diện quản trị (admin-dashboard.html, admin-products.html, admin-categories.html, admin-manufactures.html, admin-orders.html, admin-comments.html, admin-accounts.html).
•	dmart/dmart/target/: Thư mục build do Maven tự sinh, không đưa lên GitHub. 

