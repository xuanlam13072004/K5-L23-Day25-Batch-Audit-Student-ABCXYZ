# Phiếu lỗi TK-2: Box xa tầm (y > 40 m) có pp_score thấp sai class và kích thước tại lo5
- **Lô ảnh hưởng:** `lo5` · **Class:** `Pedestrian`, `Cyclist` · **Mã lỗi:** `E4`, `E3` (`nhe`) · **Nguyên nhân gốc:** `model`
- **Số liệu:** `lo5/s02f33` box `611` (`Pedestrian`, `pp_score=0.21`, dài `1.43 m`); `lo5/s02f33` box `690` (`Cyclist`, `pp_score=0.29`, `y=40.46 m`).
- **Khuyến nghị:** Lọc ngưỡng `pp_score >= 0.30` cho vùng `|y| > 40 m`.
