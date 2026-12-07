# LapTrinhWeb - Mục 2

Dự án Spring Boot hiển thị sản phẩm trên trang home với các tính năng:
- Hiển thị tất cả sản phẩm sắp xếp theo giá từ thấp đến cao
- Hiển thị danh sách danh mục
- Xem sản phẩm theo từng danh mục

## Công nghệ sử dụng

- Java 21
- Spring Boot 4.2.0
- Spring Data JPA
- PostgreSQL
- Thymeleaf
- Lombok
- Maven

## Cấu trúc dự án

```
src/main/java/com/example/demo/
├── entity/
│   ├── Category.java       # Entity Category
│   └── Product.java        # Entity Product
├── repository/
│   ├── CategoryRepository.java
│   └── ProductRepository.java
├── controller/
│   └── HomeController.java
└── DemoApplication.java

src/main/resources/
├── application.properties  # Cấu hình database
└── templates/
    ├── home.html           # Trang home
    └── category-products.html  # Trang sản phẩm theo category
```

## Cài đặt

### Yêu cầu

- JDK 21 trở lên
- PostgreSQL
- Maven

### Cấu hình Database

Đảm bảo PostgreSQL đang chạy và tạo database:

```sql
CREATE DATABASE LapTrinhWeb_Ngay_07_12_2026;
```

Cấu hình trong `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/LapTrinhWeb_Ngay_07_12_2026
spring.datasource.username=postgres
spring.datasource.password=Trieuphupro2006@
```

## Chạy ứng dụng

```bash
# Sử dụng Maven wrapper
./mvnw.cmd spring-boot:run

# Hoặc sử dụng Maven
mvn spring-boot:run
```

## Truy cập ứng dụng

- Trang Home: http://localhost:8080/
- Sản phẩm theo Category: http://localhost:8080/category/{id}

## Tính năng

### 1. Trang Home (/)
- Hiển thị danh sách tất cả sản phẩm
- Sắp xếp theo giá từ thấp đến cao
- Hiển thị danh sách các category để lọc

### 2. Trang Category (/category/{id})
- Hiển thị tất cả sản phẩm của một category cụ thể
- Sắp xếp theo giá từ thấp đến cao
- Thông tin chi tiết về category

## Database Schema

### Category
- id (Long, Primary Key)
- name (String, unique)
- description (String)
- created_at (LocalDateTime)
- updated_at (LocalDateTime)

### Product
- id (Long, Primary Key)
- name (String)
- description (String)
- price (Double)
- category_id (Long, Foreign Key)
- created_at (LocalDateTime)
- updated_at (LocalDateTime)
