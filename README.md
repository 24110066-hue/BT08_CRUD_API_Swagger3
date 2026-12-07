# BT08 Mục 2 – CRUD API Category với Swagger 3

**Sinh viên:** Nguyễn Hữu Vinh – 24110066

Project thực hành theo hai tài liệu **Hướng dẫn CRUD API Category trên Spring Boot 3** và **Cấu hình Swagger2 và Swagger 3 trên Spring Boot**. Dữ liệu ban đầu là **Quần Áo Nam** và **Quần Áo Nữ**, với ID 1 và 2 khi chạy lần đầu.

## Cấu hình Swagger 3

Spring Boot 3.1.5, `springdoc-openapi-starter-webmvc-ui` 2.0.2 và `springfox-swagger-ui` 3.0.0 được khai báo trong `pom.xml` theo phần Swagger 3 của tài liệu. `springdoc` tạo [JSON OpenAPI 3](http://localhost:8082/v3/api-docs) và cung cấp [Swagger UI](http://localhost:8082/swagger-ui/index.html).

## Chạy project trên Windows

Giải nén bằng **Extract All**, mở thư mục có `pom.xml` và `mvnw.cmd` trong VS Code, rồi chạy bằng JDK 21.

```powershell
java -version
.\mvnw.cmd spring-boot:run
```

- Swagger UI mở tại [http://localhost:8082/swagger-ui/index.html](http://localhost:8082/swagger-ui/index.html).
- Danh sách danh mục trả JSON tại [http://localhost:8082/api/category](http://localhost:8082/api/category).
- Lần đầu cần Internet để Maven Wrapper tải thư viện. Cơ sở dữ liệu H2 nằm trong `.catalog-data/` và ảnh tải lên nằm trong `uploads/`.

## Thử CRUD trên Postman theo mẫu PDF

Dùng địa chỉ `http://localhost:8082` trước các đường dẫn dưới đây. Có thể thực hiện các thao tác tương tự từ **Try it out** trên Swagger UI.

| Bước | Phương thức và đường dẫn | Dữ liệu |
| --- | --- | --- |
| Xem tất cả | `GET /api/category` | Kết quả ban đầu có Quần Áo Nam và Quần Áo Nữ. |
| Xem một danh mục | `POST /api/category/getCategory` | Thêm `id=1` trong **Params**. |
| Thêm danh mục | `POST /api/category/addCategory` | **Body → form-data**. Thêm `categoryName` kiểu Text với giá trị `Quần Áo Trẻ em` và `icon` kiểu File. Chọn một ảnh PNG hoặc JPEG của bạn. |
| Sửa danh mục | `PUT /api/category/updateCategory` | **Body → form-data**. Nhập `categoryId` nhận được ở bước thêm và `categoryName=Quần Áo Trẻ em 2`. Bỏ trống `icon` để dùng lại ảnh đã tải. |
| Xóa danh mục | `DELETE /api/category/deleteCategory` | Nhập `categoryId` của danh mục vừa thử trong **Params** hoặc **Body → form-data**. |

Phản hồi JSON có ba trường `status`, `message` và `body`. Năm thao tác trên trả HTTP 200 khi thành công. Tên ảnh theo định dạng `p<UUID>.<phần mở rộng>` xuất hiện trong trường `icon`. Có thể kiểm tra file đó trong thư mục `uploads/`.

## Các API bổ sung xuất hiện trong ảnh Swagger của PDF

- `GET /api/product` liệt kê sản phẩm.
- `POST /api/product/addProduct` thêm sản phẩm bằng multipart. Ví dụ `productName=Áo thun nam`, `unitPrice=150000`, `discount=0`, `description=Áo thun cotton`, `categoryId=1`, `quantity=10`, `status=1`. Có thể gửi ảnh qua `imageFile`.
- `GET /admin/products/images/{filename}` mở ảnh đã tải lên theo tên file trả về từ API.

Category và Product được liên kết theo mô hình một-nhiều trong PDF. Việc xóa Category sẽ xóa các Product liên kết. Project cấu hình UTF-8, dùng H2 để khởi động ngay và giới hạn ảnh PNG hoặc JPEG ở 2 MB.

## Upload mã nguồn lên GitHub

Giải nén ZIP. Trong thư mục chứa `pom.xml`, chọn các mục `src/`, `.mvn/`, `.gitattributes`, `.gitignore`, `README.md`, `mvnw`, `mvnw.cmd` và `pom.xml`.

Ở [repo BT08_muc2](https://github.com/24110066-hue/BT08_muc2) trên nhánh main, mở **Add file → Upload files** rồi kéo các mục đã chọn vào trang upload. Nếu repo trống, dùng **uploading an existing file** trong khu vực **Quick setup**. Nhập thông điệp commit và bấm **Commit changes**. Kiểm tra `src/`, `.mvn/` và `pom.xml` hiện ở cấp đầu của repo.
