# Hộ Chiếu Di Sản Điện Tử — Sắc Việt Travel

Trang web tĩnh sẵn sàng xuất bản lên **GitHub Pages**, đã tích hợp đầy đủ logo chính thức và **5 video giới thiệu thực tế** (chuẩn H.264/AAC, faststart) vào Trang chủ và các trang Bảo tàng số chi tiết.

## Cấu trúc thư mục

```text
ho-chieu-di-san-sac-viet/
├── index.html
├── .nojekyll
├── README.md
├── images/
│   └── logo-sac-viet-travel.jpg
└── videos/
    ├── gioi-thieu-bao-tang-lich-su-tphcm.mp4 (8.85 MB  • 16:9 • 01:09)
    ├── mua-roi-nuoc-bao-tang-lich-su.mp4     (12.46 MB • 16:9 • 00:51)
    ├── nghe-thuat-hat-cheo-mua-roi-nuoc.mp4  (6.27 MB  • 16:9 • 00:31)
    ├── trai-nghiem-saigon-waterbus.mp4       (11.68 MB • 9:16 • 00:46)
    └── bao-tang-gom-su-minh-long.mp4         (5.09 MB  • 16:9 • 00:50)
```

## Cách xuất web lên GitHub Pages

1. Tạo một Repository mới trên GitHub (chế độ **Public**), ví dụ `ho-chieu-di-san`.
2. Chọn **Add file → Upload files**, kéo thả toàn bộ tệp và thư mục bên trong thư mục này (`index.html`, `.nojekyll`, `README.md`, `images/`, và `videos/`).
   - Cả 5 video đều dưới giới hạn 25 MB/tệp của GitHub web nên tải lên trực tiếp được ngay.
3. Nhấn **Commit changes**.
4. Vào **Settings → Pages → Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` → thư mục `/ (root)` → **Save**.
5. Đợi 1–2 phút và mở `https://<ten-github-cua-ban>.github.io/<ten-repo>/`.
