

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
