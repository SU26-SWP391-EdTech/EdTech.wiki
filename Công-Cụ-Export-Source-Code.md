
## Tổng Quan

Công cụ `export-code.js` dùng để xuất source code của dự án thành một file duy nhất (`all-project-code.txt`).

Mục đích sử dụng:

* Phân tích source code bằng AI (ChatGPT, Claude, Gemini,...)
* Review kiến trúc hệ thống
* Sinh tài liệu kỹ thuật
* Sinh test case / test suite
* Hỗ trợ onboarding thành viên mới

---

# Vị Trí File

```txt
export-code.js
```

---

# File Kết Quả

Sau khi chạy script sẽ sinh ra:

```txt
all-project-code.txt
```

Ví dụ:

```txt
============================================================
FILE: src/modules/users/users.service.ts
============================================================

... source code ...
```

---

# Cách Sử Dụng

## Export Toàn Bộ Project

```bash
node export-code.js
```

Ví dụ kết quả:

```txt
✅ Exported 41 files
📄 Output: all-project-code.txt
```

---

## Export Theo Module

Ví dụ export module Users:

```bash
node export-code.js src/modules/users
```

Ví dụ export module Auth:

```bash
node export-code.js src/modules/auth
```

Kết quả:

```txt
✅ Exported 6 files
📄 Output: all-project-code.txt
📂 Filtered Path: src/modules/users
```

---

## Sử Dụng Qua NPM Script

Nếu đã khai báo trong `package.json`:

```json
{
  "scripts": {
    "export:code": "node export-code.js"
  }
}
```

Export toàn bộ project:

```bash
npm run export:code
```

Export một module:

```bash
npm run export:code -- src/modules/users
```

---

# Các Loại File Được Export

Hiện tại script hỗ trợ:

```txt
.ts
.js
.tsx
.jsx
.sql
.md
```

---

# Các File Bị Loại Trừ

Ví dụ:

```txt
package-lock.json
pnpm-lock.yaml
yarn.lock
```

Ngoài ra các file nằm trong `.gitignore` cũng sẽ tự động bị bỏ qua.

---

# Quy Trình Sử Dụng Với AI

### Bước 1: Export Source Code

Ví dụ:

```bash
node export-code.js src/modules/users
```

### Bước 2: Upload File

Upload file:

```txt
all-project-code.txt
```

lên ChatGPT hoặc công cụ AI khác.

### Bước 3: Sử Dụng Prompt

Ví dụ:

```txt
Phân tích module NestJS này.

Yêu cầu:
1. Giải thích kiến trúc hiện tại.
2. Xác định Entity, DTO, Service, Controller và Module.
3. Sinh ERD.
4. Phát hiện code smell.
5. Đề xuất cải tiến.
6. Sinh test case còn thiếu.
7. Kiểm tra các vấn đề bảo mật.
```

---

# Lưu Ý

* Nên export theo từng module thay vì toàn bộ project khi có thể.
* Export ít file hơn sẽ giúp AI phân tích chính xác hơn.
* Không commit file `all-project-code.txt` lên repository.

Khuyến nghị thêm vào `.gitignore`:

```gitignore
all-project-code.txt
```
