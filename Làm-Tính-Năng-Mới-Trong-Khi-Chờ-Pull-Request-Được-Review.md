## Tổng Quan

Sau khi tạo Pull Request (PR) cho một tính năng và đang chờ review, thành viên có thể tiếp tục làm các công việc khác. Tuy nhiên, cần tạo nhánh đúng cách để giữ lịch sử Git sạch sẽ và tránh phát sinh xung đột không cần thiết.

---

## Cách Làm Được Khuyến Nghị

### Tạo Nhánh Mới Từ `develop`

Đối với các tính năng độc lập, luôn tạo nhánh mới từ nhánh `develop` mới nhất.

```bash
git checkout develop
git pull origin develop
git checkout -b feature/ten-tinh-nang-moi
```

Ví dụ:

```text
develop
├── feature/login      (đang chờ review)
└── feature/profile    (tính năng mới)
```

### Lợi Ích

- Pull Request chỉ chứa code của một tính năng.
- Dễ review và kiểm tra hơn.
- Tránh việc các commit không liên quan xuất hiện trong PR.
- Giảm nguy cơ xảy ra merge conflict.
- Các tính năng có thể được merge độc lập với nhau.

---

## Trường Hợp Ngoại Lệ

### Khi Tính Năng Mới Phụ Thuộc Vào Tính Năng Đang Chờ PR

Nếu tính năng mới cần sử dụng code từ một nhánh chưa được merge vào `develop`, có thể tạo nhánh mới từ nhánh đó.

Ví dụ:

```text
develop
└── feature/auth       (đang chờ review)
    └── feature/oauth
```

Trong trường hợp này, `feature/oauth` cần code xác thực từ `feature/auth` để hoạt động.

Sau khi `feature/auth` được merge vào `develop`, cần đồng bộ lại:

```bash
git checkout feature/oauth
git rebase develop
```

Việc này giúp loại bỏ các commit đã có trong `develop` và giữ cho Pull Request của `feature/oauth` sạch sẽ.

---

## Không Nên Tạo Chuỗi Nhánh Quá Dài

❌ Không khuyến khích:

```text
develop
└── feature-a
    └── feature-b
        └── feature-c
```

Nếu `feature-a` bị trì hoãn, cần sửa lớn hoặc bị từ chối, các nhánh phía sau đều bị ảnh hưởng và có thể phải xử lý lại nhiều lần.

---

## Quy Tắc Cho Nhóm

| Tình huống | Nhánh gốc nên sử dụng |
|------------|----------------------|
| Tính năng mới độc lập | `develop` |
| Sửa lỗi (bug fix) | `develop` |
| Cải tiến không liên quan đến PR hiện tại | `develop` |
| Tính năng phụ thuộc vào code chưa được merge | Nhánh chứa code đó |

---

## Kết Luận

**Mặc định, mọi tính năng mới nên được tạo từ `develop`.**

Chỉ tạo nhánh từ một nhánh tính năng khác khi thực sự cần sử dụng code chưa được merge của nhánh đó.

---

Xem thêm
[Trường hợp có nhiều hơn 1 PR đang pending](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Khi-C%C3%B3-Pull-Request-Kh%C3%A1c-%C4%90%C6%B0%E1%BB%A3c-Merge-Tr%C6%B0%E1%BB%9Bc)
> Xử Lý Nhiều Pull Request Đang Chờ Review