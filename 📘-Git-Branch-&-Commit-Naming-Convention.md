

## 🎯 Mục tiêu
Giúp team:
* Dễ đọc hiểu branch/commit.
* Dễ trace Issue ↔ Branch ↔ PR.
* Đồng bộ workflow làm việc nhóm.
* Tránh tên lộn xộn hoặc khó hiểu.

---

# 🌿 1. Quy tắc đặt tên Branch

## 🔹 Format chuẩn
`type/<issue-number>-description`

### Ví dụ:
* `feature/123-login-page`
* `bugfix/45-fix-crash-on-login`
* `hotfix/88-fix-production-error`
* `refactor/12-clean-auth-service`
* `chore/5-update-dependencies`

## 🔹 Các loại branch (type)

| Type | Ý nghĩa |
| :--- | :--- |
| **feature** | Thêm tính năng mới |
| **bugfix** | Sửa lỗi |
| **hotfix** | Sửa lỗi gấp trên production |
| **refactor** | Tái cấu trúc code (không đổi tính năng) |
| **chore** | Việc phụ (config, update lib, cleanup) |

## 🔹 Quy tắc đặt tên
* ✅ **Nên:** Dùng chữ thường, dùng dấu `-` thay khoảng trắng, ngắn gọn, có số issue.
* ❌ **Không nên:** `Feature/LoginPageFinal`, `fixbug123`, `feature/new feature page`.

---

# 💬 2. Git Commit Message Best Practices

## 🔹 Format chuẩn
`type: short message (#<số issue nếu có>) `

### Ví dụ:
* `feat: add login page UI (#123)`
* `fix: resolve null pointer error in auth service (#45)`
* `refactor: simplify user service logic (#12)`
* `docs: update API documentation (#111)`
* `chore: update dependencies (#5)`

## 🔹 Các type phổ biến

| Type | Ý nghĩa |
| :--- | :--- |
| **feat** | Thêm tính năng |
| **fix** | Sửa bug |
| **refactor** | Tái cấu trúc code |
| **docs** | Cập nhật tài liệu |
| **test** | Thêm/sửa test |
| **chore** | Việc phụ (config, cleanup) |

## 🔹 Quy tắc viết commit
* ✅ **Nên:** Viết ngắn gọn (thì hiện tại), mô tả rõ "what changed" (Ví dụ: `feat: add JWT auth`).
* ❌ **Không nên:** `fixed bug`, `I fixed login issue`, `update code`.

---

## 🔥 Best Practice - Bắt buộc phải có

### 1. Link với Issue
Luôn gắn ID issue vào commit message để dễ dàng track trên hệ thống quản lý (Jira/GitHub):
`feat: add login page (#123)`

### 2. Nguyên tắc nhỏ gọn
* Chia nhỏ các commit theo từng step logic.
* Không commit cả một feature khổng lồ trong 1 lần.

### 3. Loại bỏ rác
* Không commit: file build, file `.env`, code debug thừa, file log.

---

# 🚀 Tổng kết

* **Branch format:** `type/<issue-number>-description`
* **Commit format:** `type: short message (#<issue-number>)`

> **Mục tiêu:** Clean - Traceable - Team-friendly