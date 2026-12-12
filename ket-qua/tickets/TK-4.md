# TK-4 · Bỏ sót phương tiện kích thước lớn (Bus/Car) ở vùng trung–gần trên lô lo5

- **Mã:** TK-4
- **Batch:** lo5
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** E5 | L-SIZE
- **Hiện tượng:** Model pre-label bỏ sót hoàn toàn 3 phương tiện kích thước trung bình đến lớn (gồm 1 `Bus` dài 12.90 m và 2 `Car`) trong phạm vi 12.5–28.3 m trên 2/6 frame của lô `lo5` (3/127 box phải vẽ bổ sung thủ công trên CVAT).
- **Bằng chứng:** `lo5_fixed.json` (các object có `pp_id` bắt đầu bằng `CVAT-` và `score: null` tại frame `s01f18`, `s05f19`); `ket-qua/audit_log.csv` (các dòng ghi nhận `lo5` tại `s01f18:CVAT-4102`, `s01f18:CVAT-4103`, `s05f19:CVAT-4104`); đối chiếu điểm LiDAR và ảnh camera trên CVAT cho thấy cụm điểm phương tiện rõ nét nhưng pre-label không sinh box.
- **Ví dụ:** `s01f18` · `CVAT-4103` (`Bus`, tọa độ `(27.26, 6.55, -0.32)`, kích thước `12.90 × 3.42 × 2.86 m`); `s01f18` · `CVAT-4102` (`Car`, tọa độ `(-12.09, -3.19, -0.71)`, kích thước `5.77 × 1.96 × 1.74 m`); `s05f19` · `CVAT-4104` (`Car`, tọa độ `(28.29, -0.75, -1.02)`, kích thước `3.67 × 1.39 × 1.50 m`).
- **Tác động:** Ảnh hưởng trực tiếp 3 box thuộc 2 class (`Bus`, `Car`) trong phạm vi gần–trung (`< 30 m`) trên tổng số 127 box của `lo5`; nếu Release bản pre-label gốc mà không qua kiểm định, hệ thống tự hành có nguy cơ không nhận diện được xe buýt kích thước lớn ngay trong làn lưu thông.
- **Đề nghị:** Đội model bổ sung thêm mẫu huấn luyện cho các phương tiện thân dài (`Bus`, xe cỡ lớn) và hạ ngưỡng lọc/tăng khả năng đề xuất anchor box với cụm điểm LiDAR mật độ cao ở khoảng cách 10–30 m.
- **Đã làm:** Đã vẽ bổ sung đầy đủ 3 box `CVAT-4102`, `CVAT-4103`, `CVAT-4104` vào `lo5_fixed.json` và ghi nhận vào `audit_log.csv` / `fix_log.csv`; còn lại cần chuẩn hóa lại góc xoay `yaw` (hiện đang để `0.0` cho 3 box thêm tay) và rà soát thêm các box `score: null` ở 3 frame `s01f40`, `s04f13`, `s05f19`.