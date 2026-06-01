### Commit theo từng thay đổi, hạn chế gộp thành một commit lớn

Mỗi chức năng, sửa lỗi hoặc thay đổi đáng kể nên được commit riêng biệt và có mô tả rõ ràng.

❌ Hạn chế:

* Dồn nhiều thay đổi không liên quan vào một commit duy nhất
* Squash toàn bộ lịch sử làm việc thành 1 commit lớn chỉ vì thấy các commit trước đó "quá nhỏ"

📖 [Squash là gì?](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Squash-trong-Git-l%C3%A0-vi%E1%BB%87c-g%E1%BB%99p-nhi%E1%BB%81u-commit-th%C3%A0nh-m%E1%BB%99t-commit-duy-nh%E1%BA%A5t)

Lý do:

* Dễ xác định nguyên nhân khi phát sinh lỗi
* Dễ rollback một thay đổi cụ thể
* Dễ review lịch sử phát triển của dự án
* Tránh trường hợp cần revert một lỗi nhưng commit đó lại chứa nhiều tính năng khác

Ví dụ:

```text
feat: add course enrollment API
feat: add learner dashboard
fix: resolve login validation bug
docs: update API wiki
```

Thay vì:

```text
update project
```

hoặc

```text
final version
```

---

### Một lỗi chỉ nên có một branch xử lý

Khi phát hiện bug:

```text
bug/login-error
```

hoặc

```text
fix/login-error
```

Nếu bug chưa được xử lý xong thì tiếp tục làm việc trên branch hiện có.

❌ Không tạo:

```text
fix-login-v2
fix-login-v3
fix-login-final
fix-login-final-final
```

hoặc:

```text
bug-login
bug-login-2
bug-login-3
```

Lý do:

* Dễ theo dõi toàn bộ lịch sử xử lý của một bug
* Tránh phân tán commit ở nhiều branch khác nhau
* Dễ liên kết với Issue và Pull Request tương ứng
* Giảm nguy cơ bỏ sót thay đổi giữa các branch

Trong trường hợp branch cũ đã merge hoặc đã đóng nhưng bug xuất hiện lại với nguyên nhân khác, hãy tạo Issue mới và branch mới tương ứng với Issue đó.

---
