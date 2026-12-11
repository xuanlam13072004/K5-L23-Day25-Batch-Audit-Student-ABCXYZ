# Ghi chú script kiểm tra cả lô (T3) · Nhóm ABCXYZ
- **Script sử dụng:** `src/batch_checks.py` kiểm tra phân bố từng class (`Car`, `Cyclist`, `Pedestrian`, `Truck`, `Bus`).
- **Quy tắc chính:** `L-Z` so sánh `median_base = median(z - h/2)` với mốc chuẩn VF (`Car -1.74 m`, `Cyclist -1.56 m`, `Pedestrian -1.46 m`, ngưỡng `|dz| > 0.25 m`, `n >= 5`); `L-SIZE` đối chiếu Bảng 4.3.
- **Cảnh báo giả:** Ở `lo1`, script cắm cờ `L-Z` cho `Cyclist` (`median_base = -1.183 m`) do box ma `E6` trên tán cây kéo lệch trung vị, thực tế xe thật chạm đúng mặt đường.
