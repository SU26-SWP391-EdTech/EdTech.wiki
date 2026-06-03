

## ⚠️ Bắt buộc đọc

Tất cả thành viên phải đọc wiki này trước khi:

- Tạo Pull Request vào `dev`
- Tạo Pull Request vào `main`
- Resolve conflict
- Thực hiện merge code

---

## Mục đích

Đảm bảo branch chuẩn bị merge đã tương thích với phiên bản mới nhất của branch đích, giảm nguy cơ conflict và tránh làm hỏng code của người khác sau khi merge.

---

## Quy tắc chung

Trước khi tạo Pull Request hoặc merge code, branch nguồn phải được cập nhật từ branch đích mới nhất.

| Merge từ | Merge vào | Cần cập nhật từ |
|----------|-----------|----------------|
| feature/login | dev | dev |
| feature/course | dev | dev |
| dev | main | main |

---

## Trường hợp Feature → Dev

Trước khi merge feature vào `dev`, cần cập nhật feature bằng phiên bản mới nhất của `dev`.

### Cách 1: Merge

```bash
git checkout dev
git pull origin dev

git checkout feature/login
git merge dev
````

### Cách 2: Rebase

```bash
git checkout dev
git pull origin dev

git checkout feature/login
git rebase dev
```

Sau đó:

1. Resolve conflict (nếu có)
2. Chạy test
3. Push lại branch
4. Tạo Pull Request

---

## Trường hợp Dev → Main

Trước khi merge `dev` vào `main`, cần kiểm tra xem `main` có thay đổi mới hay không.

Nếu có:

### Cách 1: Merge

```bash
git checkout main
git pull origin main

git checkout dev
git merge main
```

### Cách 2: Rebase

```bash
git checkout main
git pull origin main

git checkout dev
git rebase main
```

Sau đó:

1. Resolve conflict
2. Test toàn bộ hệ thống
3. Push lại branch `dev`
4. Tạo Pull Request từ `dev` vào `main`

---

## Khi nào dùng Merge?

Khuyến nghị sử dụng khi:

* Branch được nhiều người cùng làm việc
* Không muốn thay đổi lịch sử commit
* Branch đã được chia sẻ lên remote và có người khác đang sử dụng
* Muốn giữ lại đầy đủ lịch sử tích hợp giữa các branch

Ví dụ:

```bash
git merge dev
```

hoặc

```bash
git merge main
```

---

## Khi nào dùng Rebase?

Khuyến nghị sử dụng khi:

* Branch cá nhân
* Muốn lịch sử commit gọn gàng
* Chưa có nhiều người cùng làm việc trên branch đó
* Muốn cập nhật branch theo branch đích trước khi tạo Pull Request

Ví dụ:

```bash
git rebase dev
```

hoặc

```bash
git rebase main
```

> ⚠️ Không rebase branch mà nhiều thành viên đang cùng sử dụng nếu chưa thống nhất với team.

---

## Không được merge khi

* ❌ Branch đang behind branch đích  [ (xem thêm)](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Ki%E1%BB%83m-Tra-Branch-Ahead---Behind-Tr%C6%B0%E1%BB%9Bc-Khi-Merge)
* ❌ Chưa resolve conflict [ (xem thêm)](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Resolve-Conflict-Tr%C6%B0%E1%BB%9Bc-Khi-Merge)
* ❌ Chưa chạy test sau khi cập nhật branch
* ❌ Pull Request chưa được review và approve theo quy định của dự án

---

## Ví dụ luồng chuẩn

### Feature → Dev

```text
dev mới nhất
    ↓
merge/rebase dev vào feature
    ↓
fix conflict
    ↓
test
    ↓
PR feature → dev
```

### Dev → Main

```text
main mới nhất
    ↓
merge/rebase main vào dev
    ↓
fix conflict
    ↓
test toàn hệ thống
    ↓
PR dev → main
```

---

## Lý do của quy tắc này

* Phát hiện conflict sớm
* Giảm rủi ro khi merge
* Đảm bảo code tương thích với phiên bản mới nhất
* Hạn chế lỗi phát sinh trên branch chính
* Giúp quá trình review và release ổn định hơn

