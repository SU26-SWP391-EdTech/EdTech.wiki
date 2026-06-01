
[Nhánh develop đọc đây](https://github.com/SU26-SWP391-EdTech/EdTech/wiki/Quy-t%E1%BA%AFc-c%E1%BA%ADp-nh%E1%BA%ADt-branch-tr%C6%B0%E1%BB%9Bc-khi-merge-(Khi-n%C3%A0o-d%C3%B9ng-Rebase,-khi-n%C3%A0o-d%C3%B9ng-Merge)#tr%C6%B0%E1%BB%9Dng-h%E1%BB%A3p-feature--dev))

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


