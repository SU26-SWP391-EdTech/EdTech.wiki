---

## ⚠️ Giao tiếp trong dự án

Hạn chế trao đổi qua facebook vì tin nhắn dễ bị trôi, có vấn đề gì thì tạo request trên github


---

## 🔁 Luồng push code chuẩn

Tạo nhánh mới
→ commit & push lên remote
→ tạo Pull Request (PR)
→ review (tối thiểu 2 người comment & approve)
→ Merge vào nhánh chính
→ Xoá nhánh sau khi merge

Lưu ý: Nếu muốn lưu lại nhánh để tham khảo hoặc phát triển riêng, hãy fork hoặc tạo nhánh mới từ nhánh đó trước khi nhánh gốc bị xoá.

<img width="688" height="355" alt="image" src="https://github.com/user-attachments/assets/fc38915a-8575-4d42-8378-b4748e44415b" />


### 📌 Quy tắc cập nhật branch trước khi merge

Trước khi merge PR, branch cần được đồng bộ với phiên bản mới nhất của `main`.

Có thể sử dụng một trong hai cách:

**Merge**

```bash
git checkout main
git pull origin main

git checkout feature/my-feature
git merge main
```

**Rebase (khuyến nghị cho branch cá nhân)**

```bash
git checkout main
git pull origin main

git checkout feature/my-feature
git rebase main
```

Sau khi cập nhật:

* Resolve conflict (nếu có)
* Chạy test hoặc kiểm tra lại chức năng
* Push lại branch lên GitHub
* Chờ review cuối cùng trước khi merge

**Khuyến nghị:**

* Branch cá nhân → ưu tiên `rebase`
* Branch nhiều người cùng làm → ưu tiên `merge`
* Không rebase branch mà nhiều người đang cùng sử dụng nếu chưa thống nhất trong team

Lưu ý: Nếu muốn lưu lại nhánh để tham khảo hoặc phát triển riêng, hãy fork hoặc tạo nhánh mới từ nhánh đó trước khi nhánh gốc bị xoá.


---

## 🐛 Luồng xử lý bug

Tạo Issue trên GitHub
→ thảo luận / comment trực tiếp trong issue
→ tạo branch fix từ issue
→ sửa bug & commit
→ tạo Pull Request
→ review & approve
→ merge vào main/develop
→ Close issue sau khi đã fix xong

<img width="488" height="255" alt="image" src="https://github.com/user-attachments/assets/0ca9d7d8-fad3-4aa4-afd6-82fb18ba125d" />
---



## 📚 Quản lý tài liệu API

Mọi người nên viết API usage lên Wiki thay vì để rải rác trong các branch của repo

* Giúp tập trung tài liệu vào một nơi duy nhất
* Tránh tình trạng bị phân tán hoặc mất theo branch

<img width="365" height="176" alt="image" src="https://github.com/user-attachments/assets/6361a402-91b6-4ec0-950f-16b52f6d9ebd" />
<img width="265" height="230" alt="image" src="https://github.com/user-attachments/assets/92cf2865-66fc-47bc-af14-49119b9b73fc" />
---

## 💬 Lợi ích

* PR & Issue hỗ trợ Markdown → viết format đẹp, dễ đọc hơn chat
* Có thể upload ảnh, log, screenshot trực tiếp để debug
* Toàn bộ lịch sử được lưu lại → dễ trace lại khi cần

---




