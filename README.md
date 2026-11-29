# Nền tảng thuê gia sư trực tuyến và đăng ký khóa học – Backend

Backend cho nền tảng kết nối học viên với gia sư, hỗ trợ đặt lịch học, đăng ký khóa học, quản lý thanh toán và trao đổi thông tin trực tuyến.

Repository này chứa **Backend Application**, được xây dựng bằng Java và Spring Boot, cung cấp RESTful API và các dịch vụ xử lý nghiệp vụ cho hệ thống.

**Repository liên quan:** [Frontend – React Application](https://github.com/NDT080506/Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc-frontend)

---

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Các chức năng chính](#các-chức-năng-chính)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Yêu cầu môi trường](#yêu-cầu-môi-trường)
- [Cấu hình môi trường](#cấu-hình-môi-trường)
- [Khởi tạo cơ sở dữ liệu](#khởi-tạo-cơ-sở-dữ-liệu)
- [Cài đặt và chạy ứng dụng](#cài-đặt-và-chạy-ứng-dụng)
- [REST API và WebSocket](#rest-api-và-websocket)
- [Repository liên quan](#repository-liên-quan)

## 1. Giới thiệu

Hệ thống cung cấp một nền tảng trực tuyến giúp học viên tìm kiếm gia sư, đặt lịch học, đăng ký các khóa học và quản lý quá trình học tập.

Bên cạnh đó, hệ thống hỗ trợ gia sư quản lý hồ sơ, lịch dạy, khóa học và các giao dịch tài chính. Quản trị viên có thể quản lý người dùng, xét duyệt hồ sơ gia sư và xử lý các khiếu nại phát sinh.

Backend chịu trách nhiệm xử lý nghiệp vụ, quản lý dữ liệu, xác thực và phân quyền người dùng, đồng thời cung cấp API để Frontend giao tiếp với hệ thống.

## 2. Các chức năng chính

### 2.1. Xác thực và phân quyền

- Đăng ký và đăng nhập tài khoản.
- Xác thực bằng JWT với Access Token và Refresh Token.
- Kiểm tra tính hợp lệ của token thông qua cơ chế introspection.
- Thu hồi token khi đăng xuất.
- Mã hóa mật khẩu bằng BCrypt.
- Phân quyền theo vai trò người dùng (RBAC).
- Kiểm tra quyền truy cập tài nguyên theo người sở hữu.

### 2.2. Quản lý gia sư

- Quản lý hồ sơ và thông tin gia sư.
- Gửi hồ sơ đăng ký trở thành gia sư.
- Quản lý quy trình xét duyệt hồ sơ gia sư.
- Quản lý thông tin và dịch vụ giảng dạy.

### 2.3. Quản lý đặt lịch thuê gia sư

- Tạo lịch đặt gia sư.
- Truy vấn danh sách và chi tiết booking.
- Hủy lịch đặt.
- Xác nhận hoàn thành buổi học.
- Kiểm tra các điều kiện nghiệp vụ liên quan đến booking.

### 2.4. Quản lý khóa học

- Tạo và quản lý khóa học.
- Quản lý các bài học (Lessons).
- Đăng ký khóa học.
- Theo dõi trạng thái ghi danh và quá trình học tập.

### 2.5. Quản lý ví và thanh toán

- Quản lý ví người dùng.
- Nạp tiền và rút tiền.
- Quản lý các giao dịch thanh toán.
- Thanh toán cho booking và khóa học.
- Quản lý trạng thái giao dịch.
- Tổ chức xử lý thanh toán thông qua lớp trừu tượng Payment Gateway.

### 2.6. Nhắn tin thời gian thực

- Quản lý cuộc hội thoại giữa học viên và gia sư.
- Gửi và nhận tin nhắn.
- Sử dụng WebSocket kết hợp giao thức STOMP.
- Xác thực JWT khi thiết lập kết nối WebSocket.
- Kiểm tra quyền tham gia hội thoại trước khi cho phép đăng ký nhận tin nhắn.

### 2.7. Quản trị và cộng đồng

- Quản lý người dùng và trạng thái tài khoản.
- Quản lý hồ sơ đăng ký gia sư.
- Quản lý giao dịch và yêu cầu rút tiền.
- Tiếp nhận và xử lý khiếu nại.
- Quản lý bài viết và bình luận.
- Ghi nhận lịch sử hoạt động của người dùng.

## 3. Công nghệ sử dụng

| Nhóm | Công nghệ |
|---|---|
| Ngôn ngữ lập trình | Java 21 |
| Backend Framework | Spring Boot 4 |
| Security | Spring Security, OAuth2 Resource Server, JWT |
| ORM | Spring Data JPA, Hibernate |
| Cơ sở dữ liệu | PostgreSQL |
| Giao tiếp | RESTful API |
| Real-time Communication | WebSocket, STOMP |
| Object Mapping | MapStruct |
| Boilerplate Reduction | Lombok |
| Validation | Jakarta Validation |
| Build Tool | Maven |
| Containerization | Docker, Docker Compose |

## 4. Kiến trúc hệ thống

Backend được tổ chức theo mô hình **Layered Architecture**, giúp phân tách trách nhiệm giữa các tầng và hỗ trợ bảo trì, mở rộng hệ thống.

### 4.1. Tổng quan kiến trúc

```text
             React Frontend
                    |
                    | HTTP / REST API
                    v
             Controller Layer
                    |
                    v
              Service Layer
                    |
                    v
             Repository Layer
                    |
                    v
              PostgreSQL
```

### 4.2. Trách nhiệm các tầng

| Tầng | Trách nhiệm |
|---|---|
| Controller | Tiếp nhận request và trả response cho client |
| Service | Xử lý logic nghiệp vụ và điều phối các hoạt động |
| Repository | Truy vấn và thao tác dữ liệu thông qua Spring Data JPA |
| Entity | Biểu diễn các thực thể và quan hệ trong cơ sở dữ liệu |
| DTO | Định nghĩa dữ liệu đầu vào và đầu ra của API |
| Mapper | Chuyển đổi dữ liệu giữa DTO và Entity bằng MapStruct |

### 4.3. Cơ chế bảo mật

- Spring Security quản lý quá trình xác thực và phân quyền.
- JWT được sử dụng để xác thực các request đến API.
- Access Token và Refresh Token hỗ trợ duy trì phiên xác thực.
- Custom JWT Decoder kiểm tra tính hợp lệ và trạng thái token.
- RBAC kết hợp kiểm tra quyền sở hữu tài nguyên để bảo vệ các nghiệp vụ quan trọng.

### 4.4. Kiến trúc giao tiếp thời gian thực

Hệ thống sử dụng Spring WebSocket kết hợp STOMP:

- WebSocket cung cấp kết nối hai chiều liên tục giữa client và server.
- STOMP hỗ trợ tổ chức và định tuyến các message theo destination.
- JWT được kiểm tra khi client gửi STOMP CONNECT.
- Quyền truy cập conversation được kiểm tra khi client đăng ký SUBSCRIBE.

## 5. Cấu trúc dự án

```text
src/main/java/org/example/web_thue_gia_su_online/
│
├── configuration/       # Cấu hình Security, JWT, WebSocket
│
├── controller/          # REST Controller và WebSocket Controller
│
├── dto/
│   ├── request/         # Các đối tượng request
│   └── response/        # Các đối tượng response
│
├── entity/              # Các thực thể JPA
│
├── enums/               # Các kiểu dữ liệu Enum
│
├── exception/           # Xử lý ngoại lệ và mã lỗi
│
├── mapper/              # Chuyển đổi DTO và Entity
│
├── repository/          # Tầng truy cập dữ liệu
│
└── service/             # Xử lý nghiệp vụ
```

## 6. Yêu cầu môi trường

Trước khi chạy dự án, cần cài đặt:

- JDK 21.
- Maven 3.9 trở lên (hoặc sử dụng Maven Wrapper có sẵn).
- PostgreSQL 18.
- Git.

Có thể sử dụng thêm:

- Docker.
- Docker Compose.

## 7. Cấu hình môi trường

Ứng dụng sử dụng các biến môi trường để cấu hình kết nối cơ sở dữ liệu, bảo mật và dịch vụ bên ngoài.

| Biến môi trường | Mô tả |
|---|---|
| `PORT` | Cổng chạy ứng dụng, mặc định 10000 |
| `URL` | JDBC URL kết nối PostgreSQL |
| `USERNAME` | Tên đăng nhập database |
| `PASSWORD` | Mật khẩu database |
| `FRONTEND_URL` | Địa chỉ Frontend dùng cho cấu hình CORS |
| `BACKEND_URL` | Địa chỉ Backend |
| `SIGNER_KEY` | Khóa bí mật sử dụng để ký JWT |
| `MAIL_FROM` | Địa chỉ email gửi đi |
| `GMAIL_CLIENT_ID` | Gmail OAuth Client ID |
| `GMAIL_CLIENT_SECRET` | Gmail OAuth Client Secret |
| `GMAIL_REFRESH_TOKEN` | Gmail OAuth Refresh Token |

Các giá trị được cấu hình trong `src/main/resources/application.yaml`.

Cần thiết lập các biến môi trường trước khi khởi chạy ứng dụng.

**Lưu ý bảo mật:** Không commit mật khẩu database, JWT signing key, OAuth credentials hoặc các thông tin bí mật lên GitHub.

## 8. Khởi tạo cơ sở dữ liệu

Dự án cung cấp file `docker-compose.yaml` để khởi tạo PostgreSQL bằng Docker.

Chạy lệnh:

```bash
docker compose up -d
```

Cấu hình hiện tại ánh xạ:

```text
Host Port:      5434
Container Port: 5432
Database:       giasu
```

JDBC URL mẫu:

```text
jdbc:postgresql://localhost:5434/giasu
```

Các script khởi tạo database nằm trong thư mục:

```text
db/init/
```

Có thể điều chỉnh thông tin kết nối trong `docker-compose.yaml` và các biến môi trường cho phù hợp với máy cá nhân.

## 9. Cài đặt và chạy ứng dụng

### Bước 1: Clone repository

```bash
git clone https://github.com/NDT080506/Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc.git

cd Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc
```

### Bước 2: Khởi tạo PostgreSQL

```bash
docker compose up -d
```

### Bước 3: Cấu hình biến môi trường

Thiết lập các biến môi trường cần thiết theo mục [Cấu hình môi trường](#cấu-hình-môi-trường).

Đảm bảo PostgreSQL đang chạy và thông tin kết nối database chính xác.

### Bước 4: Khởi chạy Backend

**Windows:**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw spring-boot:run
```

### Bước 5: Build ứng dụng

Có thể build ứng dụng thành file JAR bằng lệnh:

```bash
./mvnw clean package
```

Sau khi build thành công, chạy file JAR trong thư mục `target/`:

```bash
java -jar target/*.jar
```

### Thông tin truy cập mặc định

```text
Server Port:   10000
Context Path:  /giasu
API Base URL:  http://localhost:10000/giasu
```

## 10. REST API và WebSocket

### REST API

Backend cung cấp các nhóm API phục vụ:

- Authentication và User Management.
- Tutor Management.
- Booking Management.
- Course và Enrollment Management.
- Wallet và Payment Management.
- Conversation và Message Management.
- Administration và Dispute Management.
- Article và Community Management.

### WebSocket

Thông tin cấu hình WebSocket:

```text
WebSocket Endpoint:       /giasu/ws
STOMP Application Prefix: /app
STOMP Broker Prefix:      /topic
```

Hệ thống sử dụng Simple Message Broker của Spring để định tuyến các message đến những client đã đăng ký destination tương ứng.

## 11. Repository liên quan

Dự án được chia thành hai repository riêng biệt:

| Thành phần | Repository |
|---|---|
| Backend (Repository hiện tại) | [Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc](https://github.com/NDT080506/Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc) |
| Frontend | [Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc-frontend](https://github.com/NDT080506/Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc-frontend) |

Để tìm hiểu giao diện người dùng, các component React và cách chạy Frontend, vui lòng tham khảo [Frontend Repository](https://github.com/NDT080506/Nen-tang-thue-gia-su-online-va-dang-ky-khoa-hoc-frontend).
