# Cập Nhật Branch Sau Khi PR Liên Quan Được Merge

## Khi Nào Cần Cập Nhật?

Ví dụ:

* PR #1: Feature A
* PR #2: Feature B (được làm dựa trên Feature A)

Nếu PR #1 đã được merge vào `develop` nhưng PR #2 vẫn chưa merge, thành viên cần cập nhật branch của PR #2 từ `develop` trước khi merge.

## Cách Thực Hiện

```bash
git checkout feature-B
git fetch origin
git rebase origin/develop
```

Hoặc:

```bash
git checkout feature-B
git fetch origin
git merge origin/develop
```

## Tại Sao?

* Đồng bộ với code mới nhất trên `develop`
* Giảm khả năng xảy ra conflict khi merge
* Đảm bảo PR chỉ chứa thay đổi của chính tính năng đó
* Giúp reviewer dễ review hơn

## Khuyến Nghị

Nếu một PR mà branch của bạn phụ thuộc vào đã được merge, hãy cập nhật branch từ `develop` trước khi tiếp tục review hoặc merge PR của mình.
