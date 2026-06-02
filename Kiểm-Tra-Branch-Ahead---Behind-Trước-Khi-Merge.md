Xem thêm [Ahead Behind là gì](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Git-Ahead-and-Behind)

## Mục đích

Trước khi merge Pull Request (PR), cần kiểm tra branch hiện tại có đang bị **behind** branch đích hay không.

Một branch bị behind nghĩa là branch đích đã có thêm commit mới mà branch của bạn chưa cập nhật. Việc merge trong trạng thái này có thể gây conflict hoặc làm phát sinh lỗi không được phát hiện trước.

---

## Không được merge khi

❌ Branch đang **behind** branch đích

❌ Chưa resolve conflict

❌ Chưa chạy test sau khi cập nhật branch

❌ Pull Request chưa được review và approve theo quy định của dự án

---

## Bước 1: Cập nhật thông tin mới nhất từ remote

```bash
git fetch origin
```

Lệnh này tải thông tin commit mới nhất từ GitHub nhưng không thay đổi code trên máy.

---

## Bước 2: Kiểm tra branch ahead / behind

### So sánh branch hiện tại với develop

```bash
git rev-list --left-right --count origin/develop...HEAD
```

Ví dụ kết quả:

```text
3 5
```

Ý nghĩa:

| Giá trị | Ý nghĩa |
|----------|----------|
| 3 | Branch hiện tại đang thiếu 3 commit từ develop (behind 3) |
| 5 | Branch hiện tại có 5 commit chưa có trong develop (ahead 5) |

---

### So sánh branch hiện tại với main

```bash
git rev-list --left-right --count origin/main...HEAD
```

Ví dụ:

```text
0 4
```

Ý nghĩa:

- Không thiếu commit nào từ main
- Có 4 commit mới trên branch hiện tại

---

## Bước 3: Xem các commit còn thiếu

### Các commit branch hiện tại chưa có

```bash
git log HEAD..origin/develop --oneline
```

Ví dụ:

```text
a1b2c3d Fix login bug
e4f5g6h Update API document
```

Đây là các commit cần cập nhật trước khi merge.

---

## Bước 4: Cập nhật branch nếu đang behind

### Dùng Merge

```bash
git checkout feature/my-feature
git merge origin/develop
```

### Hoặc dùng Rebase

```bash
git checkout feature/my-feature
git rebase origin/develop
```

Sau khi cập nhật:

- Resolve conflict (nếu có)
- Chạy test lại
- Push branch lên remote

---

## Kiểm tra nhanh bằng Git Status

Nếu branch tracking remote branch:

```bash
git status
```

Ví dụ:

```text
Your branch is behind 'origin/feature/login' by 2 commits.
```

hoặc

```text
Your branch is ahead of 'origin/feature/login' by 3 commits.
```

---

## Quy trình đề xuất trước khi tạo Pull Request

```bash
git fetch origin

git rev-list --left-right --count origin/develop...HEAD
```

Nếu số bên trái > 0:

```text
Branch đang behind develop
```

➡️ Phải cập nhật branch trước khi tạo hoặc merge Pull Request.

Nếu số bên trái = 0:

```text
Branch đã đồng bộ với develop
```

➡️ Có thể tiếp tục review và merge theo quy trình của dự án.