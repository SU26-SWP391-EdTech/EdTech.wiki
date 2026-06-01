Ví dụ bạn có lịch sử:

```text
a1b2c3 feat: add login page
d4e5f6 fix: login validation
g7h8i9 fix: typo
j0k1l2 update tests
```

Sau khi squash:

```text
m3n4o5 feat: add login feature
```

4 commit cũ biến thành 1 commit mới.

---

### Khi nào squash xảy ra?

#### 1. Interactive rebase

```bash
git rebase -i HEAD~4
```

rồi đổi:

```text
pick a1b2c3
pick d4e5f6
pick g7h8i9
pick j0k1l2
```

thành:

```text
pick a1b2c3
squash d4e5f6
squash g7h8i9
squash j0k1l2
```

---

#### 2. GitHub "Squash and merge"

Khi merge PR, GitHub có các lựa chọn:

```text
Create a merge commit
Squash and merge
Rebase and merge
```

**Squash and merge** sẽ biến toàn bộ commit trong PR thành một commit duy nhất trên `main`.

---

### Tại sao có người thích squash?

Ví dụ bạn có:

```text
fix typo
fix typo 2
fix typo again
oops forgot file
review fix
review fix 2
```

Sau khi squash:

```text
feat: add course enrollment feature
```

Lịch sử trên `main` sẽ gọn hơn.

---

### Tại sao team bạn muốn hạn chế squash?

Giả sử:

```text
feat: learner dashboard
feat: course search
fix: login bug
```

bị squash thành:

```text
feat: iteration 1 update
```

3 tháng sau phát hiện lỗi ở dashboard.

Bạn muốn rollback dashboard:

```bash
git revert <dashboard_commit>
```

Nhưng không thể, vì dashboard đã bị gộp chung với course search và login bug trong cùng một commit.

Khi revert sẽ mất luôn các thay đổi khác.

Đó là lý do nhiều team yêu cầu:

> Commit theo từng thay đổi logic và hạn chế squash toàn bộ lịch sử thành một commit duy nhất.

Như vậy việc:

* Debug dễ hơn
* `git bisect` hiệu quả hơn
* Rollback dễ hơn
* Audit lịch sử thay đổi dễ hơn

Tuy nhiên squash **không phải lúc nào cũng xấu**. Nhiều công ty vẫn dùng "Squash and merge" cho các commit rác như:

```text
fix typo
fix typo again
oops
forgot semicolon
```

Nhưng thường họ sẽ giữ các commit có ý nghĩa nghiệp vụ riêng biệt thay vì gộp cả feature lớn thành một commit.


```
“các commit được gộp lại thành một commit” nên hiểu là: “khi đưa sang branch đích, Git tạo một commit mới đại diện cho tổng thay đổi của các commit đó”
```
