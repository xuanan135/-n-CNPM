# DMART — Website Quản Lý Cửa Hàng Đồ Điện Tử

Ứng dụng web xây dựng bằng **Spring Boot** phục vụ quản lý hoạt động kinh doanh cửa hàng máy tính, laptop và điện thoại **DMART**: quản lý danh mục sản phẩm, phân quyền người dùng, giỏ hàng, đặt hàng, Chatbot tư vấn, thống kê doanh thu và đánh giá sản phẩm.

## Công nghệ sử dụng

| Thành phần | Công nghệ / Phiên bản |
| :--- | :--- |
| **Ngôn ngữ & Framework** | Java 25, Spring Boot 4.2.0 (Spring Web, Spring Security, Spring Data JPA) |
| **Giao diện (Frontend)** | Thymeleaf, Bootstrap 5.3, Vanilla JavaScript, Chart.js |
| **Cơ sở dữ liệu** | Microsoft SQL Server (`Dmart`) |
| **Build & Kiểm thử** | Maven Wrapper (`mvnw`), JUnit 5 |

## Phân hệ chức năng

| Phân hệ | Nội dung chính |
| :--- | :--- |
| **1. Database & Chatbot** | Thiết kế CSDL SQL Server (`Dmart.sql`), Chatbot tư vấn sản phẩm và tra cứu đơn hàng. |
| **2. Quản lý sản phẩm** | Trang chủ, danh sách & chi tiết sản phẩm, tìm kiếm/lọc, CRUD sản phẩm, danh mục, thương hiệu. |
| **3. Tài khoản & Phân quyền** | Đăng ký, đăng nhập, quản lý hồ sơ, đổi mật khẩu, bảo vệ CSRF và phân quyền `ADMIN`, `STAFF`, `CUSTOMER`. |
| **4. Giỏ hàng & Đơn hàng** | Thêm/cập nhật/xóa giỏ hàng, thanh toán tạo đơn, lịch sử mua hàng và quản lý đơn hàng. |
| **5. Thống kê & Đánh giá** | Dashboard KPI, biểu đồ doanh thu theo tháng/năm, Top 10 bán chạy/bán chậm, bình luận & đánh giá sao, kiểm duyệt bình luận. |

## Hướng dẫn cài đặt & chạy Local

### 1. Chuẩn bị môi trường & Database
* Cài đặt **JDK 25** và **Microsoft SQL Server** (bật **TCP/IP cổng 1433** và chế độ **SQL Server and Windows Authentication mode**).
* Mở **SSMS**, chạy file `Dmart.sql` ở thư mục gốc để tạo database `Dmart` cùng dữ liệu mẫu.
* Chạy bổ sung đoạn SQL mở rộng bảng `Comments` (nếu bản `Dmart.sql` chưa gộp sẵn):

```sql
USE Dmart;
GO
ALTER TABLE dbo.Comments ALTER COLUMN Contents NVARCHAR(500);
ALTER TABLE dbo.Comments ADD ProductId INT NULL, Rating INT NOT NULL DEFAULT 5, Status BIT NOT NULL DEFAULT 1;
ALTER TABLE dbo.Comments ADD CONSTRAINT FK_Comments_Products FOREIGN KEY (ProductId) REFERENCES dbo.Products(Id) ON DELETE CASCADE;
GO
```

### 2. Cấu hình kết nối SQL Server
Mở file `dmart/dmart/src/main/resources/application.properties` và điền thông tin SQL Server trên máy của bạn:

```properties
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=Dmart;encrypt=true;trustServerCertificate=true;
spring.datasource.username=YOUR_SQL_USERNAME
spring.datasource.password=YOUR_SQL_PASSWORD
spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

spring.jpa.hibernate.ddl-auto=none
spring.jpa.show-sql=true
server.port=8080
```

### 3. Khởi chạy ứng dụng
Mở Terminal tại thư mục `dmart/dmart` (nơi chứa `pom.xml`) và chạy lệnh:

```powershell
.\mvnw.cmd spring-boot:run
```

Truy cập ứng dụng trên trình duyệt:
* **Trang chủ:** `http://localhost:8080`
* **Đăng nhập:** `http://localhost:8080/login.html`
* **Dashboard quản trị:** `http://localhost:8080/admin-dashboard.html`
* **Quản lý bình luận:** `http://localhost:8080/admin-comments.html`

Kiểm thử tự động bằng JUnit 5:

```powershell
.\mvnw.cmd test
```

## Tài khoản kiểm thử mặc định

| Vai trò | Username | Password | Phạm vi truy cập |
| :--- | :--- | :--- | :--- |
| **Admin** | `Acc1` | `123` | Toàn quyền quản trị hệ thống & quản lý tài khoản |
| **Staff** | `nhanvien01` / `quanly01` | `123456` | Quản lý sản phẩm, đơn hàng, bình luận & thống kê |
| **Customer** | `khachhang01` | `123456` | Mua hàng, xem lịch sử đơn hàng & đánh giá sản phẩm |

## Cấu trúc thư mục

```text
DienTu_Dmart/
├── Dmart.sql                                # Script khởi tạo database & dữ liệu mẫu
├── README.md                                # Tài liệu hướng dẫn dự án
└── dmart/dmart/                             # Thư mục dự án Spring Boot
    ├── pom.xml                              # Cấu hình Maven & thư viện (Java 25)
    ├── mvnw.cmd                             # Maven Wrapper cho Windows
    └── src/main/
        ├── java/com/dmart/dmart/
        │   ├── config/                      # Cấu hình Security, PasswordEncoder, Resource
        │   ├── controller/                  # REST API & View Controller
        │   ├── dto/                         # Đối tượng truyền tải dữ liệu (DTO)
        │   ├── entity/                      # JPA Entity ánh xạ bảng SQL Server
        │   ├── repository/                  # Spring Data JPA & Native Query
        │   └── service/                     # Xử lý nghiệp vụ
        └── resources/
            ├── application.properties       # Cấu hình kết nối DB & Server
            ├── static/                      # Ảnh sản phẩm & JS Chatbot
            └── templates/                   # Giao diện HTML Thymeleaf
```

## Quy tắc làm việc nhóm
* Kéo code mới nhất và chạy kiểm thử ổn định trên máy local trước khi đẩy thay đổi lên GitHub.
* **Không commit** mật khẩu SQL Server cá nhân trong `application.properties` hoặc thư mục `target/` lên repository chung.
