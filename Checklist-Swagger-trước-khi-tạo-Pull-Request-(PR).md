[📖 Swagger API Documentation Guide](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Swagger-API-Documentation-Guide)


## Checklist Swagger trước khi tạo Pull Request (PR)

### 1. Kiểm tra endpoint mới

Nếu tạo endpoint mới:

* [ ] Đã thêm `@ApiTags()`
* [ ] Đã thêm `@ApiOperation()`
* [ ] Đã thêm `@ApiResponse()`

Ví dụ:

```ts
@ApiTags('Users')
@ApiOperation({ summary: 'Lấy danh sách user' })
@ApiResponse({ status: 200, description: 'Thành công' })
```

---

### 2. Kiểm tra DTO

Nếu tạo hoặc sửa DTO:

* [ ] Mỗi field có `@ApiProperty()`
* [ ] Có `example`
* [ ] Có `description`

Ví dụ:

```ts
@ApiProperty({
  example: 'Sushi',
  description: 'Tên người dùng'
})
name: string;
```

---

### 3. Kiểm tra Route Parameter

Nếu endpoint có `:id`, `:slug`, ...

* [ ] Đã thêm `@ApiParam()`

Ví dụ:

```ts
@ApiParam({
  name: 'id',
  example: 1,
  description: 'ID của user'
})
```

---

### 4. Kiểm tra Query Parameter

Nếu endpoint nhận query:

```http
GET /users?page=1
```

* [ ] Đã thêm `@ApiQuery()`

Ví dụ:

```ts
@ApiQuery({
  name: 'page',
  example: 1
})
```

---

### 5. Kiểm tra Authentication

Nếu endpoint cần đăng nhập:

* [ ] Đã thêm `@ApiBearerAuth()`
* [ ] Swagger hiển thị biểu tượng khóa 🔒

---

### 6. Chạy ứng dụng

```bash
npm run start:dev
```

---

### 7. Mở Swagger UI

Truy cập:

```text
http://localhost:3000/api
```

Kiểm tra:

* [ ] Swagger mở được
* [ ] Không có lỗi
* [ ] Endpoint mới xuất hiện

---

### 8. Kiểm tra hiển thị dữ liệu

* [ ] Request Body hiển thị đúng
* [ ] Example hiển thị đúng
* [ ] Response Status hiển thị đúng
* [ ] Description hiển thị đúng

---

### 9. Test trực tiếp trên Swagger

* [ ] Bấm "Try it out"
* [ ] Gửi request thử
* [ ] API hoạt động đúng như mô tả

---

### 10. Tạo Pull Request

Chỉ tạo PR khi:

* [ ] Swagger đã cập nhật
* [ ] Swagger hoạt động bình thường
* [ ] Documentation khớp với code thực tế
