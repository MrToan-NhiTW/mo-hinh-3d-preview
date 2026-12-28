# Xem nhanh mô hình 3D hạ tầng kỹ thuật

Kho lưu trữ tĩnh phục vụ chia sẻ và trao đổi lâu dài các mô hình 3D tương tác (mở trực tiếp trên iPhone Safari, Android Chrome và máy tính qua GitHub Pages).

- **Trang chủ danh mục**: `https://mrtoan-nhitw.github.io/mo-hinh-3d-preview/`
- **HT-001 · Bản mới nhất (`V0.3`, 28/12/2026 — ánh sáng & môi trường)**: `https://mrtoan-nhitw.github.io/mo-hinh-3d-preview/ht-001/v0.3/`
- **HT-001 · Bản `V0.2` (19/12/2026)**: `https://mrtoan-nhitw.github.io/mo-hinh-3d-preview/ht-001/v0.2/`
- **HT-001 · Bản gốc (`V0.1`, 17/12/2026)**: `https://mrtoan-nhitw.github.io/mo-hinh-3d-preview/ht-001/v0.1/`

## Cấu trúc thư mục

```text
.
├── .nojekyll
├── index.html                  # Danh mục mô hình
├── vendor/
│   └── three-0.146.0/          # Tự lưu Three.js r146 + OrbitControls + RoomEnvironment + LICENSE (MIT)
└── ht-001/
    ├── index.html              # Chuyển hướng nhanh sang bản mới nhất (./v0.3/)
    ├── v0.1/index.html         # Bản gốc V0.1 (nguồn SHA-256: 17DF73F2...FC5C3)
    ├── v0.2/index.html         # Bản V0.2 ngày 19/12/2026 (nguồn SHA-256: 59BB4486...8B140)
    └── v0.3/index.html         # Bản V0.3 ngày 28/12/2026 (ánh sáng Sau mưa/Nắng ngày/Studio + bối cảnh nháp)
```

## Tự lưu thư viện (không phụ thuộc CDN bên ngoài)

Các bản HTML xuất bản trong kho này đã được chuyển 3 thẻ `<script>` của Three.js `0.146.0` sang đường dẫn tương đối `../../vendor/three-0.146.0/...` (đồng thời bổ sung `'self'` vào `script-src` của CSP) để đảm bảo mô hình vẫn hoạt động ổn định về lâu dài ngay cả khi CDN bên ngoài thay đổi.

- **Nguồn gốc `HT-001/V0.1`**: SHA-256 `17DF73F2BA2BD6E401FD47CEE2745E1E080FB088DF9D178BB4D8BEA20D8FC5C3`
- **Nguồn gốc `HT-001/V0.2` (19/12/2026)**: SHA-256 `59BB4486067D6E10D4B6A1C779A512D22DCB1294E33B2B1A8DF9D78083E8B140`

## Lưu ý khi góp ý & thêm mô hình mới

- Góp ý cho từng mã mô hình có thể mở ngay tại tab **Issues** của kho này (nên ghi rõ mã như `[HT-001][V0.2]`).
- Bản gốc dự án, hồ sơ CAD/PDF và dữ liệu nội bộ luôn được lưu riêng trên máy tính / OneDrive. Chỉ đưa lên kho công khai này các bản xem trước HTML được phép chia sẻ.
- Khi thêm phiên bản mới (`v0.3`, `ht-002/v0.1`, ...), giữ nguyên thư mục phiên bản cũ để đối chiếu lịch sử.

## Giấy phép bên thứ ba

Thư viện `Three.js` `0.146.0` nằm trong `vendor/three-0.146.0/` thuộc giấy phép **MIT** (xem `vendor/three-0.146.0/LICENSE`).
