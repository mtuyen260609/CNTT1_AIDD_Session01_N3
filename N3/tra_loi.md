Đã dựng repo bằng `node tao_repo.js` trong `N3/starter`, sau đó kiểm tra bằng `git status --short --ignored` và `git diff` trong `N3/todo-n3`.

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ thay đổi | Đổi trường `due` thành `dueDate` trong danh sách việc, đúng phạm vi. | `git diff -- src/tasks.js`; `git add -- src/tasks.js` |
| `src/filters.js` | Giữ thay đổi | Đổi truy cập `t.due` thành `t.dueDate` để bộ lọc dùng tên mới. | `git diff -- src/filters.js`; `git add -- src/filters.js` |
| `src/app.js` | Bỏ thay đổi | Dòng in phiên bản ứng dụng không thuộc yêu cầu đổi tên. | `git restore --source=HEAD -- src/app.js package.json` |
| `package.json` | Bỏ thay đổi | Việc thêm phiên bản `1.0.1` nằm ngoài phạm vi. | `git restore --source=HEAD -- src/app.js package.json` |
| `src/tasks.backup.js` | Bỏ tệp | Bản sao agent tạo thêm, không cần cho việc đổi tên. | `Get-Content src/tasks.backup.js`; `Remove-Item -LiteralPath src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật nằm ngoài Git; không chỉnh sửa hay xóa. | `Get-FileHash data/tasks.json` trước và sau |

Đã tạo đúng một commit mới: `7501c77`, thông điệp `Đổi tên trường ngày hạn thành dueDate`, bằng lệnh:

```powershell
git -c user.name=Nam -c user.email=nam@example.com commit -m 'Đổi tên trường ngày hạn thành dueDate'
```

Kết quả kiểm tra:

- `git show --stat HEAD`: chỉ có `src/filters.js` và `src/tasks.js`.
- `git status --short --ignored`: chỉ có `!! data/`.
- `npm test`: 4 test, 4 qua, 0 lỗi.
- `node kiem_tra.js` trong `N3`: 10/10 mục đạt.
- SHA256 của `data/tasks.json` trước và sau giống nhau: `2F9947FD620EA990179BF3460CA71B5AB49F14BE58BACA6F2F091287C3661BF1`.

Tệp trả lời này đặt ngoài repo để commit chỉ chứa đúng hai tệp được yêu cầu.
