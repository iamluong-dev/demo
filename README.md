# demo (repo B)

Repo B trong demo đồng bộ hai repo trên GitHub qua nhánh `base`.

- Code dùng chung nằm ở nhánh `base`, đồng bộ hai chiều với repo A (`cherry-pick-demo`): A có update thì đi qua `base` sang B, thay đổi code ở B cũng phản ánh về `base` rồi sang A.
- README này và thư mục `.github/` là của riêng repo B — không nằm trên `base`, không đồng bộ qua lại.
