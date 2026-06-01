

## Mục đích

Conflict xảy ra khi Git không thể tự động xác định cách kết hợp các thay đổi giữa hai branch.

Tất cả conflict phải được resolve hoàn toàn trước khi Pull Request được merge.

---

## Không được merge khi

❌ Còn file đang conflict

❌ Chưa commit kết quả sau khi resolve conflict

❌ Chưa kiểm tra lại code sau khi resolve conflict

---

## Cách kiểm tra conflict

Sau khi merge hoặc rebase:

```bash
git status
```

Ví dụ:

```text
both modified: src/user.service.ts
both modified: src/auth.service.ts
```

Điều này cho thấy vẫn còn conflict cần xử lý.

---

## Cách tìm file conflict

```bash
git diff --name-only --diff-filter=U
```

Ví dụ:

```text
src/user.service.ts
src/auth.service.ts
```

---

## Resolve Conflict

Mở file conflict và tìm các đoạn:

```text
<<<<<<< HEAD
Code của branch hiện tại
=======
Code của branch được merge
>>>>>>> develop
```

Chỉnh sửa lại thành nội dung mong muốn và xóa toàn bộ marker:

```text
<<<<<<<
=======
>>>>>>>
```

---

## Đánh dấu đã resolve

```bash
git add .
```

Kiểm tra lại:

```bash
git status
```

Nếu không còn mục:

```text
Unmerged paths
```

thì conflict đã được xử lý.

---

## Hoàn tất Merge

Nếu đang merge:

```bash
git commit
```

Nếu đang rebase:

```bash
git rebase --continue
```

---

## Kiểm tra cuối cùng

```bash
git status
```

Kết quả mong muốn:

```text
nothing to commit, working tree clean
```

Khi đó branch mới đủ điều kiện để tiếp tục review hoặc merge.