# Báo cáo cá nhân · Day 25

## Thông tin

- Nhóm: ABCXYZ
- MSSV: 202603349
- Họ tên: Nguyễn Tuấn Minh
- Mã vai: P4

## Phần việc P4 theo phân công

P4 phụ trách ghi kết quả T1, rút và chia mẫu QC cho nhóm, tổng hợp kết quả, làm 5 slide; đồng thời đọc báo cáo lô 6 ở T4 vòng 1, kiểm lô 5 ở vòng 2, kiểm lô 3 và lô 4 ở vòng 3, và phối hợp với P1 về quyết định/chẩn đoán.

### T1 · Ghi kết quả đối chiếu

Theo `ket-qua/prelabel_report.md`, nhóm dùng frame chuẩn trên CVAT và ước tính trên khung mẫu: giữ nguyên khoảng 68%, sửa khoảng 20% (`E2`/`E3`), xóa box ma khoảng 8% (`E6`), thêm box thiếu khoảng 4% (`E5`). Ví dụ được ghi là `lo1/s01f29:p37` chạm mặt đường và `lo1/s01f29:p5` là box ma trên tán cây. Đây là số liệu tổng hợp của nhóm; phần P4 trực tiếp ghi/đối chiếu T1: **[CẦN P4 XÁC NHẬN]**.

### T6 · Rút và chia mẫu QC

`decision.md` ghi seed `random.seed("ABCXYZ")` và lệnh rút 60 box. Theo `qc.csv`, số dòng được phân cho từng reviewer là P1=20, P2=18, P3=10, P4=12; phân theo lô như bảng dưới. Việc P4 trực tiếp gửi/chia danh sách cho các thành viên: **[CẦN P4 XÁC NHẬN]**.

Theo `ket-qua/qc.csv`, có 60 dòng QC, không có ID trùng; số dòng và mã ghi nhận theo lô:

| Lô | Số dòng | Reviewer trong CSV | Kết quả ghi trong CSV |
|---|---:|---|---|
| lo1 | 11 | P1 | 10 `OK`, 1 `E6/nang` |
| lo2 | 9 | P1 | 9 `OK` |
| lo3 | 9 | P2 | 9 `OK` |
| lo4 | 9 | P2 | 9 `OK` |
| lo5 | 10 | P3 | 10 `OK` |
| lo6 | 12 | P4 | 12 `OK` |

Các mã và mức độ trong CSV phù hợp định dạng; mỗi lô có ít nhất 8 dòng. Số đếm giữa `qc.csv` và `decision.md` bị lệch: `qc.csv` có lo1=11, lo6=12; `decision.md` ghi lo1 `QC n=12`, lo6 `QC n=11` (tổng cả hai phía vẫn là 60). Ngoài ra, `lo6_fixed.json` xuất hiện sau `lock-d25`; kiểm tra của `labkit` không chấp nhận 12 dòng QC lô 6 theo tệp cuối hiện tại, nên chỉ tính 48/60 dòng và báo lô 6 là 0/8. Vì vậy, 12 dòng `OK` trong CSV chưa đủ để kết luận QC trên hình học/tệp cuối hiện tại.

### Tổng hợp kết quả 6 lô

Trạng thái dưới đây chép theo `decision.md`; chưa tự giải quyết mâu thuẫn giữa các đầu ra:

| Lô | Quyết định ghi nhận | Lỗi/chỉnh sửa ghi nhận |
|---|---|---|
| lo1 | Release | `L-NONE`; cảnh báo `L-Z` giả do box ma `E6` theo `script_note.md` |
| lo2 | Release | `L-NONE`; median đáy Car `-1.75 m` (n=61) theo quyết định |
| lo3 | Release | `L-XY` đã sửa; 583 trường theo quyết định |
| lo4 | Release | `L-XY` đã sửa; 695 trường theo quyết định |
| lo5 | Release | `L-NONE` sau sửa lẻ; quyết định ghi đã soi 7 box CVAT |
| lo6 | Hold | `L-Z`; quyết định ghi chưa đủ bằng chứng CVAT |

### T7–T8 · 5 slide

Đã tạo `ket-qua/present.pdf` gồm 5 slide: phát hiện và số đo, ngân sách/mẫu QC, cảnh báo đúng và cảnh báo giả hoặc chưa phân xử, quyết định và điểm cần xác minh, bài học về giới hạn của model. Slide phân biệt dữ liệu ghi trong hồ sơ với bằng chứng CVAT chưa có; không trình bày trải nghiệm cá nhân chưa xác nhận. “Điều tôi bỏ sót”/bài học riêng của P4: **[CẦN P4 XÁC NHẬN]**.

## T4 · Các vòng được phân công

### Vòng 1 · Lô 6

`batch_report.json` cảnh báo `L-Z` cho lô 6. Các trung vị đáy box và độ lệch so với mốc trong README:

| Class | n | Median đáy box (m) | Mốc (m) | Độ lệch (m) |
|---|---:|---:|---:|---:|
| Car | 128 | -1.23 | -1.74 | +0.51 |
| Cyclist | 59 | -0.89 | -1.56 | +0.67 |
| Pedestrian | 5 | -0.852 | -1.46 | +0.608 |

Cả ba độ lệch vượt ngưỡng `0.15 m` trong `audit_plan.md`; kết quả script là cảnh báo cần điều tra, không tự nó chứng minh từng box sai. QC hiện tại ghi 12 box lô 6 là `OK`, nhưng các dòng không khớp tệp cuối theo kiểm tra `labkit`, và QC không thay thế bằng chứng CVAT để xác minh cảnh báo. Trải nghiệm/nhận xét trực tiếp của P4 khi đọc báo cáo: **[CẦN P4 XÁC NHẬN]**.

### Vòng 2 · Lô 5

P4 được phân công lô 5. `audit_log.csv` hiện có các dòng lô 5 do P3 ghi; chưa có bằng chứng trong các tệp đã kiểm tra xác nhận phần P4 trực tiếp thực hiện ở vòng này. **[CẦN P4 XÁC NHẬN: box đã kiểm tra, quan sát và quyết định giữ/sửa]**.

### Vòng 3 · Lô 3 và lô 4

P4 được phân công xác minh lô 3 và lô 4. `fix_log.csv` ghi lô 3 và lô 4 đã được căn chỉnh và đánh dấu `rechecked=Y`, nhưng không xác định người thực hiện xác minh hay box đã kiểm tra. **[CẦN P4 XÁC NHẬN: box xác minh, chỉ số trước/sau và kết luận]**.

### Việc còn chờ thành viên khác

- **P1:** xác nhận bằng chứng CVAT và việc xử lý lô 6 ở vòng 2 theo phân công; đối chiếu vì `diagnosis.json` ghi `opened=0` trong khi `audit_log.csv` có dòng lô 6 ghi `pass=2`, `reviewer=P4`, `opened=Y`.
- **P2:** xác nhận việc xác minh lô 6 ở vòng 3 theo phân công và cung cấp kết quả/box đã kiểm tra.
- Nhóm/P1: đối chiếu quyết định, chẩn đoán, nhật ký và tệp cuối; không suy ra lô 6 đã hết `L-Z` từ các `OK` trong QC.

## Exit ticket

1. **Lỗi cả lô và lỗi một box:** `L-Z` là cảnh báo lệch độ cao trên một lô/class; báo cáo gốc của lô 6 ghi Car có median đáy `-1.23 m`, lệch `+0.51 m` so với mốc `-1.74 m`. Ngược lại, QC ghi một lỗi box riêng `E6/nang` tại `lo1`, frame `s01f29`, box `p5`; lỗi một box không tự chứng minh lỗi lặp trên cả lô.
2. **Bằng chứng để giữ hay hoàn tác sửa:** báo cáo sau sửa hiện ghi Car lô 6 từ `-1.23 m` xuống `-1.53 m`, cải thiện `0.30 m` nhưng vẫn lệch `+0.21 m` so với mốc `-1.74 m`, lớn hơn ngưỡng `0.15 m`; Cyclist và Pedestrian vẫn lệch lần lượt `+0.67 m` và `+0.608 m`, và báo cáo vẫn gắn cờ `L-Z`. Chưa có bằng chứng xác minh trực tiếp trên box khác để kết luận giữ/hoàn tác. **[CẦN P4 XÁC NHẬN: kết quả đối chiếu CVAT/box khác và quyết định của P4]**.
3. **Nếu chỉ còn 7 box đủ điều kiện QC:** chọn `Hold`, kiểm hết các box có thể kiểm và ghi lý do `qc_shortfall` trong `ket-qua/diagnosis.json`; giữ `Hold` đến lúc nộp theo hướng dẫn T6.

## Giới hạn bằng chứng

Tag `lock-d25` đã tồn tại. Không sửa dữ liệu/nhật ký đã khóa trong báo cáo này. Ở `HEAD` hiện tại, `ket-qua/audit_log.csv`, `ket-qua/batch_report_sau_sua.json`, `ket-qua/decision.md` và `ket-qua/lo6_fixed.json` khác với tag khóa; `audit_log.csv` hiện không parse được như CSV chuẩn. `diagnosis.json` ghi `root_cause` lô 6 là `quy tr?nh` (không thuộc danh sách cho phép) và `final_file` rỗng dù `lo6_fixed.json` hiện có. Các chênh lệch này cần nhóm đối chiếu với bằng chứng gốc và quy định khóa trước khi nộp.
