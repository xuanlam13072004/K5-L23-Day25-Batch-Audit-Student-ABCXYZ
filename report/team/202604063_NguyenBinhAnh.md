- Mã sinh viên đầy đủ: **2A202604063**
# Phiếu cá nhân · Day 25 — Nguyễn Bình Anh (2A202604063 · P1)

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Phối hợp nhóm đo mốc đối chiếu trước khi audit 6 lô | Pre-label PointPillars có sai số vị trí/kích thước cá biệt cần đo chi phí sửa trước | Đối chiếu kết quả T1 của nhóm với dữ liệu 6 lô |
| Lô của tôi ở vòng 1 | `lo1` bị script cắm cờ `L-Z`; `lo2` sạch lỗi cả lô (`L-NONE`) | Ở `lo1`, `median_base_cyclist = -1.183 m` (cao hơn chuẩn `-1.56 m` tới `+0.38 m`); ở `lo2` `Car` đạt `-1.75 m` chuẩn mặt đường | Mở CVAT (Task 66 & 67) kiểm tra thực tế các box bị cắm cờ để phân biệt lỗi cả lô với lỗi lẻ |
| Lô của tôi ở vòng 2 | Cả `lo1` và `lo2` đều không có lỗi hệ thống cả lô (`L-NONE`), giữ nguyên pre-label gốc (`Release`) | Mở 4 box ở `lo1` (`s01f29:p5,p7,p37`; `s01f59:p1`) và 3 box ở `lo2` (`s01f05:p3,p4`; `s01f44:p6`): xe thật chạm đúng mặt đường, không ngược hướng | Ghi nhận 7 lượt mở (`opened=Y`) vào `audit_log.csv` và lập phiếu `TK-1.md` cho lỗi box ma `E6` |
| Lô của tôi ở vòng 3 | Xác nhận `lo1` và `lo2` ổn định sau đối chiếu, không phát sinh sai số biến đổi | Không áp dụng phép biến đổi tọa độ hàng loạt nên không làm lệch các box đúng hiện có | Chờ rút mẫu QC 60 box (`qc.csv`) ở T6 để kiểm tra chéo lần cuối |
| Một cảnh báo của script mà tôi cho là nhầm | Cảnh báo `L-Z` trên `lo1` là báo động giả do nhiễu box ma | Nhiều box `Cyclist`/`Car` ở `lo1` (`pp_id=171, 754, 317`) bị model vẽ nhầm trên tán cây và công trình, kéo trung vị độ cao đáy lên `-1.183 m` trong khi xe thật (`pp_id=339`) chạm đất | Đề xuất đội model lọc bỏ box ma `E6` nằm trên tán cây/ngoài hành lang đường |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Không tự ý sửa tay box lẻ trên CVAT; chỉ sửa cả lô bằng script khi có lỗi hệ thống lặp lại | Một số box `Cyclist` ở `lo2` (`s01f05:p3`, `s01f44:p6`) thấp hơn ngưỡng 1,4 m (`E3` nhẹ) nhưng là lỗi lẻ cá biệt | Ghi nhận vào nhật ký/phiếu lỗi cho đội model thay vì sửa cả lô |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Sau khi đối chiếu toàn bộ 6 lô, điểm tôi rút kinh nghiệm sâu nhất là quy trình đồng bộ giữa tệp sửa dữ liệu (lo6_fixed.json) với mẫu kiểm định qc.csv và diagnosis.json trước khi đóng tag lock-d25. Dù lo1 và lo2 đã xác minh sạch ngay từ đầu, việc thành viên sửa bổ sung lo6 (dz = -0.30 m cho 128 box Car) sát giờ khóa khiến nhóm phải tính lại mã băm sha256 cho 11 mẫu QC của lo6 để đảm bảo tính nhất quán.

## Exit ticket

1. **Lỗi cả lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box (`E1`–`E8`) chỉ xảy ra cá biệt trên từng đối tượng đơn lẻ (ví dụ một box ma trên tán cây), không làm hỏng cấu trúc chung của cả tập dữ liệu; ngược lại, lỗi cả lô (`L-*`) là sai lệch hệ thống lặp lại đồng loạt trên phần lớn box của một hoặc nhiều class và có thể khắc phục bằng một phép biến đổi tọa độ duy nhất (`fix_lot.py`).
   - Ví dụ mã `L-Z`: đo trung vị độ cao đáy box (`z - h/2`) theo từng class (như `Car` hoặc `Cyclist`) trên toàn lô và đối chiếu với độ cao mặt đường LiDAR quanh box (`ground_z`) cùng mốc tham chiếu (`-1,74 m` cho `Car`, `-1,56 m` cho `Cyclist`); nếu độ lệch trung vị vượt ngưỡng `> 0,25 m` trên số lượng mẫu đủ lớn (`n >= 5`) và xác nhận bằng mắt trên CVAT thấy xe thật đều lơ lửng, đó là lỗi cả lô `L-Z`.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Quyết định giữ bản sửa (`lo<n>_fixed.json`) khi chỉ số thống kê toàn lô sau khi chạy lại `batch_checks.py --fixed` hết cờ cảnh báo (`flag: false`, các chỉ số về sát ngưỡng chuẩn) và việc kiểm tra trực quan trên CVAT xác nhận box khớp vật thể; ngược lại phải hoàn tác nếu chỉ số xấu đi hoặc làm lệch các box vốn đang đúng.
   - Ví dụ chỉ số: trung vị độ cao đáy box `median_base` của class bị lệch Z (trước sửa lệch `> 0,30 m` so với `ground_z`, sau khi dịch `--dz` độ lệch giảm về `< 0,10 m`). Cách xác minh: mở ít nhất 2 box mới (khác với các box đã soi ở vòng trước) trên CVAT hoặc qua lượt rút mẫu QC để kiểm tra đáy box đã chạm đúng mặt đường LiDAR chưa.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Nhóm bắt buộc chọn quyết định **Hold** (và giữ nguyên trạng thái `Hold` đến lúc nộp bài vì không đủ tối thiểu 8 box trong bán kính ngang 50 m để kết luận chất lượng lô).
   - Đồng thời ghi rõ trường `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"` vào đối tượng của lô đó trong tệp `ket-qua/diagnosis.json` (và giải thích lý do trong `ket-qua/decision.md`).

