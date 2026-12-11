# Kế hoạch kiểm định · Nhóm ABCXYZ

Nhóm 4 người: P1 (lo1, lo2) · P2 (lo3, lo4) · P3 (lo5) · P4 (lo6). Ngân sách 40 lượt mở box `opened=Y`, tính cả box mở ở T1 và box mở lại để xác minh ở T4. Chạy script không tốn lượt. QC ở T6 không tính.

Nguyên tắc chung: **script sàng lọc toàn bộ 6 lô trước**, chỉ mở box ở lô/class có cảnh báo bất thường. Không mở box "cho chắc" ở lô sạch.

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 — Lệch độ cao đáy box (`L-Z`):** pre-label của một hoặc vài lô bị dịch đều theo trục z, vì model dự đoán tâm box chứ không ràng buộc mặt đất. Bác bỏ nếu trung vị đáy box (z − h/2) theo từng class lệch dưới 0,15 m so với đáy tham chiếu trong README (Car −1,74 · Truck −1,65 · Bus −1,73 · Cyclist −1,56 · Pedestrian −1,46) và độ lệch so với `ctx.ground_z` quanh box cũng dưới 0,3 m.
- **H2 — Sai kích thước (`L-SIZE`):** một lô có trung vị dài/rộng/cao ra ngoài Bảng 4.3 hoặc lệch trên 15% so với lô khác cùng model. Bác bỏ nếu cả 6 lô có trung vị nằm trong Bảng 4.3 và chênh nhau dưới 10%.
- **H3 — Ngược hướng (`L-YAW`):** yaw của Cyclist bị lật 180° so với Car gần nhất (dấu hiệu: tỉ lệ Cyclist lệch yaw > 135° so với Car trong 8 m cao hơn hẳn các lô khác). Bác bỏ nếu mở ít nhất 2 box Cyclist cảnh báo và xem ảnh camera thấy hướng đầu xe đúng.
- **H4 — Lệch tâm mặt bằng (`L-XY`):** tâm box lệch khỏi tâm điểm LiDAR bên trong (`ctx.points_in`) trên 0,3 m ở một lô cụ thể. Bác bỏ nếu độ lệch trung vị dưới 0,3 m và không có box nào vượt 0,5 m.
- **H5 — Lỗi cả lô là do quy trình chia lô, không phải model:** các lô cùng model sẽ lệch cùng chiều như nhau. Bác bỏ nếu chỉ 1–2 lô lệch còn các lô khác bình thường (khi đó là lỗi cài riêng của lô, không phải lỗi model đặc trưng).

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box (z − h/2) | Car, Truck, Bus, Cyclist, Pedestrian | đáy tham chiếu trong README | lệch > 0,15 m |
| Trung vị đáy box − `ctx.ground_z` | mọi class | mặt đất quanh box | lệch > 0,3 m (E2) |
| Trung vị dài × rộng × cao | từng class | Bảng 4.3 | ra ngoài khoảng, hoặc lệch > 15% (E3) |
| Tâm box − tâm `ctx.points_in` | từng class | chính các điểm bên trong | lệch > 0,3 m (E7) |
| Tỉ lệ Cyclist lệch yaw > 135° so với Car ≤ 8 m | Cyclist | Car gần nhất | > 30% thì cảnh báo, phải xem camera (E1) |
| Số box theo class mỗi lô | mọi class | các lô còn lại | lô lệch > 2 lần trung vị 5 lô kia |
| Tỉ lệ box bị cảnh báo theo mã E | từng lô | cùng model ở lô khác | > 20% số box của class |

Đối chiếu ba chiều cho mỗi chỉ số: (1) với mặt đất và điểm LiDAR, (2) với Bảng 4.3, (3) với các lô còn lại.

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 4 | 2 | 1 | 7 |
| lo2 | 0 | 4 | 2 | 1 | 7 |
| lo3 | 0 | 4 | 2 | 1 | 7 |
| lo4 | 0 | 4 | 2 | 0 | 6 |
| lo5 | 0 | 3 | 2 | 0 | 5 |
| lo6 | 0 | 3 | 2 | 1 | 6 |
| **Cộng** | **0** | **22** | **12** | **4** | **40** |

Cách rút box: mỗi lô, ở class bị cảnh báo nặng nhất, lấy 2 box cảnh báo nặng nhất + 2 box ngẫu nhiên (seed = mã nhóm `ABCXYZ` + tên lô) để tránh bỏ sót lỗi không bị script bắt. Vòng 3 mở lại 2 box khác với box đã mở ở vòng 2 để xác minh sau sửa. 4 lượt dự phòng chỉ dùng khi một lô nghi lỗi cả lô mà chưa đủ bằng chứng.

## 4. Khi nào dừng, khi nào kết luận

- **Script cảnh báo một lô:** mở tối đa 3 box ở class bị cảnh báo, xem góc nhìn bên (BEV) và ảnh camera trước khi sửa cả lô. Nếu 3 box cùng một kiểu sai thì sửa bằng tham số đo được (`fix_lot.py`), không sửa tay từng box.
- **Coi lô không có lỗi hàng loạt khi:** cảnh báo dựa trên dưới 3 box, hoặc độ lệch trung vị trong ngưỡng, hoặc đã xem 2 box ngẫu nhiên thấy đúng. Vẫn mở ngẫu nhiên 1 box để tránh bỏ sót.
- **Kết luận là lỗi hàng loạt khi:** một mã `L-*` lặp trên cả một class, độ lệch rõ hơn hẳn các lô khác cùng model, và ít nhất 3 box đã xem đều sai cùng kiểu.
- **Dừng mở box cho một lô** khi đã dùng hết ngân sách của lô đó, và ghi vào nhật ký là còn chỗ "chưa kiểm".

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- (chưa có)
