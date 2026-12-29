# MCGS Recovery Tool — bản phát hành

Repo này chỉ chứa bản build để khách tải cập nhật, không chứa source.
- `update.json`: manifest tool đọc khi kiểm tra cập nhật.
- File exe nằm ở GitHub Releases (đính kèm từng bản).

Source nằm ở repo private riêng.

## Quy trình phát hành bản mới
1. Build exe trên Windows bằng `BUILD-EXE.bat` (repo source private), lấy SHA-256 in ra lúc build.
2. Tạo GitHub Release ở repo này, tag `vX.Y.Z`, đính kèm `MCGS-Recovery-Tool.exe`.
3. Sửa `update.json` trên nhánh `main`: `version` = X.Y.Z, `sha256` = SHA thật của exe, `notes` = ghi chú ngắn. Commit.
4. Khách bấm Trợ giúp → Kiểm tra cập nhật, tool tự tải và thay bản mới.
