# Báo cáo cá nhân Day 25 · Nguyễn Xuân Lam

**MSSV** `202604051` · **Nhóm** `ABCXYZ` · **Vai** `P2`

## Phần việc của tôi

Tôi phụ trách chạy Python trên máy giữ dữ liệu sáu lô và tạo hai task CVAT cho `lo3`, `lo4`. Tôi đã bổ sung quy tắc thử nghiệm `L-SIZE` trong bản script trên máy để so kích thước trung vị theo class với Bảng 4.3 và với các lô còn lại. Báo cáo nhóm ở tag `lock-d25` ghi cảnh báo `L-Z`; các số đo kích thước dưới đây được tính lại trên nhãn gốc và hai tệp cuối đã khóa, trong bán kính ngang 50 m. [Báo cáo trước sửa của nhóm](../../ket-qua/batch_report.json) · [Báo cáo sau sửa của nhóm](../../ket-qua/batch_report_sau_sua.json)

Sau khi sửa tay, tôi xuất Job 32 thành `lo3_fixed.json` và Job 33 thành `lo4_fixed.json`. Lần xuất đầu của Job 32 dừng ở box có `ServerID=5305`, frame `s03f45`, vì box nghiêng. Sau khi chỉnh box đứng lại, tôi xuất được đủ sáu frame. Cả hai tệp đã được đưa lên `main` ở commit `c2dfcd4` và có mặt tại `lock-d25`. [Bản cuối lo3](../../ket-qua/lo3_fixed.json) · [Bản cuối lo4](../../ket-qua/lo4_fixed.json)

| Lô | Số box trước → sau | Số đo trước → sau |
| --- | ---: | --- |
| `lo3` | 183 → 95 | Đáy box Pedestrian trung vị từ −1,73 m trên 7 box lên −1,61 m trên 4 box. Cỡ mẫu sau sửa dưới ngưỡng 5 box mà quy tắc độ cao dùng để xét cảnh báo. |
| `lo4` | 170 → 97 | Car đạt cả ba khoảng kích thước trong Bảng 4.3 từ 0/135 lên 9/84. Chiều rộng trung vị tăng từ 1,49 m lên 1,56 m và chiều cao từ 1,27 m lên 1,33 m. Cả hai vẫn dưới mốc 1,70 m và 1,40 m. |

## Ghi chép theo chặng

| Phần | Dấu hiệu và kết quả | Điều cần đối chiếu |
| --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Báo cáo nhóm ghi kết quả ước tính. Tôi chưa có mã frame Day 24 và ba số đo công sửa để dẫn lại riêng cho phần của mình. [Báo cáo T1 của nhóm](../../ket-qua/prelabel_report.md) | Đối chiếu mã frame và kết quả `cost` với P1. |
| T4 · Vòng 1, đọc báo cáo | `lo3` có dấu hiệu lệch đáy trên nhóm Pedestrian. Ở `lo4`, ba cạnh trung vị của Car đều dưới Bảng 4.3, nên tôi chọn kích thước Car để theo dõi trước và sau khi sửa. | Đối chiếu đáy box với mặt đất và kích thước box với cụm điểm LiDAR. |
| T4 · Vòng 2, mở và sửa | Phần sửa có bằng chứng của tôi là hai Job 32 và 33. Nhật ký nhóm hiện chưa có dòng ghi lượt mở dưới mã `P2`. [Nhật ký kiểm định](../../ket-qua/audit_log.csv) · [Nhật ký sửa](../../ket-qua/fix_log.csv) | Đối chiếu số lượt đã mở thực tế với P3 để giải thích khi nộp. |
| T4 · Vòng 3, xác minh | Tôi đã chạy lại thống kê sau xuất. Ở `lo4`, Car `pp_id=372` tại `s02f06` vẫn có chiều rộng 1,507 m và chiều cao 1,202 m. Box này là `p3` trên bản gốc và `p1` trên bản cuối. | Xem hai box Car ở frame khác nhau trên bản cuối, ghi lại `frame`, `pp_id` và mức độ box ôm sát các điểm của xe. |
| T6 · QC và quyết định | Tệp QC ghi dưới mã `P2` 9 box `OK` ở `lo3` và 9 box `OK` ở `lo4`. Lệnh tổng hợp xác nhận cả 18 dòng hợp lệ với bản cuối. Nhóm ghi **Release** cho cả hai lô tại `lock-d25`. [Mẫu QC](../../ket-qua/qc.csv) · [Quyết định nhóm](../../ket-qua/decision.md) | Đối chiếu tỉ lệ đạt Bảng 4.3 trên toàn bộ Car của `lo4` với các box đã xem trong mẫu QC. |

## Điều còn phân vân

Ở `lo4`, 9 box trong mẫu QC được ghi `OK`, còn chỉ 9/84 box Car đạt đồng thời cả ba khoảng của Bảng 4.3. Tôi muốn đối chiếu thêm với kích thước vật thật trong CVAT để biết cảnh báo đến từ box ôm thiếu thân xe hay từ giới hạn của bảng tham chiếu. Box `s02f06` · `pp_id=372` là một ví dụ có thể xem lại.

## Exit ticket

1. **Phân biệt lỗi cả lô và lỗi một box.** Lỗi cả lô lặp cùng kiểu trên nhiều box trong một class. Ví dụ, ở `lo4` trước sửa, ba cạnh trung vị của Car là **3,54 × 1,49 × 1,27 m** và **0/135** box đạt cả ba khoảng của Bảng 4.3. Đây là số đo có thể chạy lại để kiểm chứng dấu hiệu `L-SIZE`. Một box rộng thiếu riêng lẻ được ghi là lỗi từng box.
2. **Bằng chứng để giữ hoặc hoàn tác phép sửa.** Chiều rộng trung vị Car ở `lo4` tăng từ **1,49 m** lên **1,56 m**. Tôi sẽ mở ít nhất hai box khác ở các frame khác nhau, đối chiếu chiều rộng và chiều cao với cụm điểm LiDAR, rồi ghi `frame` và `pp_id`. Giữ bản sửa nếu box ôm vật thật tốt hơn và số đo cải thiện. Nếu box ôm kém hơn hoặc vật thật mất nhãn, xem xét hoàn tác phần sửa gây ra vấn đề.
3. **Lô còn 7 box đủ điều kiện QC.** Xem hết 7 box, chọn **Hold** và ghi lý do thiếu mẫu ở trường `qc_shortfall` của lô trong `ket-qua/diagnosis.json`.
