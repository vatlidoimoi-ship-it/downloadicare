# Trang tải ICARE và CHATBOT ICARE

Hai ứng dụng riêng biệt:

- **ICARE**: `app-debug.apk`
- **CHATBOT ICARE**: `2969e54f-16d3-4d00-9651-c73d26cab788_ut-nguyen-android-release-build-20261103-160929.apk`

## Đưa website lên GitHub Pages

1. Tạo repository **Public** trên GitHub.
2. Upload `index.html`, `anhnenthaythe.png`, `README.md` và `.gitignore` vào repository. Không upload APK bằng mục Add file: file CHATBOT ICARE vượt giới hạn 100 MiB của Git.
3. Vào **Releases → Create a new release**, tạo tag tên chính xác là **`apk`**, chọn nhánh chứa website.
4. Đính kèm **cả hai file APK với nguyên tên file hiện tại**, rồi bấm **Publish release**. Không chọn chỉ lưu draft.
5. Vào **Settings → Pages → Build and deployment**, chọn **Deploy from a branch**, chọn nhánh chứa `index.html` (thường là `main`) và thư mục **/ (root)**, rồi Save.
6. Chờ GitHub triển khai và mở URL Pages được hiển thị trong Settings → Pages. Thử bấm cả hai nút tải.

Trang tự nhận diện tài khoản và tên repository khi chạy trên `https://TAI-KHOAN.github.io/TEN-REPOSITORY/`. Hỗ trợ cả repository `TAI-KHOAN.github.io` ở tên miền gốc.

Nếu dùng tên miền riêng hoặc muốn thử link tải ngay trên máy, mở `index.html` và điền biến `GITHUB_REPOSITORY`, ví dụ `"nguyenvana/icare-download"`.

Nếu đổi tag phát hành, sửa `RELEASE_TAG` trong `index.html`. Nếu đổi tên APK trên Releases, sửa giá trị `data-file` của nút tương ứng.

APK được giữ nguyên trên máy. `.gitignore` giúp tránh đưa APK vào lịch sử Git khi dùng `git add .`. Dung lượng file trên trang tính theo MiB.
