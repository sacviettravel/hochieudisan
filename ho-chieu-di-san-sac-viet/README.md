# Hộ Chiếu Di Sản Điện Tử — Sắc Việt Travel

Trang web tĩnh sẵn sàng xuất bản lên **GitHub Pages**, đã tích hợp đầy đủ 3 video giới thiệu thực tế (chuẩn H.264/AAC, faststart) vào Trang chủ và trang Bảo tàng số chi tiết.

## Cấu trúc thư mục

```text
ho-chieu-di-san-sac-viet/
├── index.html
├── .nojekyll
├── README.md
├── images/
│   └── logo-sac-viet-travel.jpg
└── videos/
    ├── mua-roi-nuoc-bao-tang-lich-su.mp4    (12.46 MB • 16:9 • 00:51)
    ├── nghe-thuat-hat-cheo-mua-roi-nuoc.mp4 (6.27 MB  • 16:9 • 00:31)
    └── trai-nghiem-saigon-waterbus.mp4      (11.68 MB • 9:16 • 00:46)
```

## Cách xuất web lên GitHub Pages

### Cách 1: Tải trực tiếp trên giao diện web GitHub (nhanh nhất)
1. Tạo một Repository mới trên GitHub (chế độ **Public**), ví dụ `ho-chieu-di-san`.
2. Chọn **Add file → Upload files**.
3. Kéo thả toàn bộ các tệp và thư mục bên trong thư mục này (`index.html`, `.nojekyll`, `README.md`, và thư mục `videos/`).
   - Cả 3 video đều dưới giới hạn 25 MB/tệp của GitHub web nên tải lên trực tiếp được ngay.
4. Nhấn **Commit changes**.
5. Vào **Settings → Pages → Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` → thư mục `/ (root)` → **Save**.
6. Chờ 1–2 phút và mở đường dẫn `https://<ten-github-cua-ban>.github.io/<ten-repo>/`.

### Cách 2: Đẩy bằng Git
```bash
git init
git add .
git commit -m "Publish Ho Chieu Di San Dien Tu with intro videos"
git branch -M main
git remote add origin https://github.com/<ten-github>/<ten-repo>.git
git push -u origin main
```
