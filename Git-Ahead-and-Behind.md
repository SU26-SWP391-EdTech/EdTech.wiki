Bạn đã từng thấy dòng chữ này trên GitHub ở tab Code chưa?

“This branch is [4 commits ahead of](https://github.com/SU26-SWP391-EdTech/EdTech/compare/main...view/users) and [6 commits behind](https://github.com/SU26-SWP391-EdTech/EdTech/compare/view/users...main) main.”

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/89c19c07-4eec-4d59-8002-635b7d53d3d3" />

# Vậy nó là gì?

# Git: Ahead và Behind

## 🔵 Ahead (đi trước)

**Định nghĩa:**
Bạn đang *ahead* khi branch của bạn có các commit mà `main` chưa có.

**Ý nghĩa:**

* Bạn có code mới ở local
* Những commit này chưa được merge vào `main`

**Ví dụ:**

```
main:   A — B — C — D
your:   A — B — C — D — X — Y
```

👉 Branch của bạn **ahead 2 commits (X, Y)**

---

## 🔴 Behind (đi sau)

**Định nghĩa:**
Bạn đang *behind* khi `main` có các commit mà branch của bạn chưa có.

**Ý nghĩa:**

* `main` đã được cập nhật
* Branch của bạn chưa lấy các thay đổi đó về

**Ví dụ:**

```
main:   A — B — C — D — E — F
your:   A — B — C — D
```

👉 Branch của bạn **behind 2 commits (E, F)**

---

## 🔀 Ahead + Behind cùng lúc

Một branch có thể vừa **ahead vừa behind** khi 2 bên phát triển độc lập:

```
main:   A — B — C — D — E — F
                 \
your:            X — Y
```

* **Ahead:** X, Y (commit của bạn)
* **Behind:** E, F (commit từ main)

👉 Điều này gọi là **diverged (phân nhánh khác nhau)**

---

## 🧠 Ý tưởng chính

Git so sánh dựa trên **common ancestor (commit gốc chung)**:

* Ahead = commit bạn có mà main không có
* Behind = commit main có mà bạn không có

---

## ⚙️ Cách xử lý

Khi vừa ahead vừa behind, bạn thường cần:

### Merge

```bash
git merge origin/main
```

### Hoặc Rebase (lịch sử sạch hơn)

```bash
git rebase origin/main
```

---

