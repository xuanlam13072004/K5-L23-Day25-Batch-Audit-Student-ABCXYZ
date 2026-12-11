# Phiếu lỗi TK-1: Model sinh nhiều box ma (E6) trên tán cây và công trình tại lo1

- **Lô ảnh hưởng:** `lo1` (và rải rác ở các lô khác)
- **Class bị ảnh hưởng:** `Cyclist`, `Car`, `Pedestrian`
- **Mã lỗi & Mức độ:** `E6` · `nang`
- **Nguyên nhân gốc:** `model` (PointPillars nhận nhầm cụm điểm LiDAR mật độ cao từ tán cây và công trình ven đường thành phương tiện/người đi xe đạp).
- **Số liệu định lượng:**
  - Script `batch_checks.py` cắm cờ `L-Z` giả cho `lo1` do `median_base_cyclist = -1.183 m` (cao hơn chuẩn `-1.56 m` tới `+0.38 m` trên 69 box).
  - Kiểm tra thực tế trên CVAT (Task 66): các box thật như `s01f29:p37` (`pp_id=339`) chạm đúng mặt đường, trong khi các box bị cảnh báo cao (`s01f29:p5` `pp_id=171`, `s01f29:p7` `pp_id=754`, `s01f59:p1` `pp_id=317`) đều nằm trên tán cây/công trình.
- **Khuyến nghị cho đội model:** Bổ sung hậu xử lý loại bỏ box nằm ngoài hành lang mặt đường hoặc lọc theo phân bố chiều cao điểm LiDAR để giảm false-positive `E6`.
