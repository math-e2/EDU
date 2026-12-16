# SPARKLE – triển khai thành website HTML trên GitHub Pages

Dự án gốc dùng React + Vite. GitHub Actions sẽ tự biên dịch mã nguồn thành website tĩnh gồm `index.html`, CSS, JavaScript và assets trong thư mục `dist/`. Bạn không cần chạy Terminal trên Mac để tạo bản build nếu triển khai qua GitHub.

## Cách xuất bản

1. Tạo một repository mới trên GitHub, ví dụ `sparkle-web`.
2. Giải nén toàn bộ ZIP này và upload toàn bộ nội dung (bao gồm thư mục ẩn `.github`) lên repository.
3. Đặt nhánh mặc định là `main` (hoặc giữ `master`, workflow hỗ trợ cả hai).
4. Mở **Settings → Pages**. Ở mục Build and deployment, chọn **GitHub Actions**.
5. Vào tab **Actions**, đợi workflow **Build and deploy SPARKLE to GitHub Pages** chạy xong màu xanh.
6. Mở địa chỉ Pages mà GitHub hiển thị, thường có dạng `https://TEN-TAI-KHOAN.github.io/TEN-REPOSITORY/`.

## Chạy trên Mac

Nếu muốn chạy cục bộ: cài Node.js 22 LTS, mở Terminal tại thư mục dự án, chạy:

```bash
npm install
npm run build
npm run preview
```

Sau đó mở URL localhost mà Vite in ra. Bản HTML tĩnh nằm trong `dist/`.

## Lưu ý quan trọng

- `index.html` ở thư mục gốc là file đầu vào của Vite, chưa phải bản build độc lập để mở bằng nhấp đúp.
- Bản website tĩnh thực tế được tạo trong `dist/index.html` sau bước build.
- Cấu hình Supabase/API hiện có cần được cung cấp đúng theo thiết lập dự án. Không đưa khóa `service_role` hoặc bí mật máy chủ vào mã frontend. Nếu ứng dụng cần biến môi trường, hãy cấu hình chúng trong GitHub Actions Secrets/Variables và bổ sung bước build tương ứng.
- GitHub Pages chỉ host frontend tĩnh; không chạy backend Node/Express. Các chức năng phụ thuộc backend riêng cần tiếp tục dùng dịch vụ backend hiện tại.
- Không thay đổi schema SQL hay dữ liệu Supabase trong quá trình đóng gói này.
