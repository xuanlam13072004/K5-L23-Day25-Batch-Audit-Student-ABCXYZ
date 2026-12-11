# Báo cáo lỗi model · Nhóm ABCXYZ

## 1. Tóm tắt

Lô `lo5` (6 frame, 127 box), `lo3` (6 frame, 95 box), `lo4` (6 frame, 97 box) và `lo6` (6 frame, 192 box) ghi nhận nhiều lỗi pre-label tập trung ở nhóm vật thể xa tầm (`30–50 m`), điểm tin cậy thấp (`score < 0.30` hoặc `null`), và các box có kích thước/hình khối lệch chuẩn thực tế (`E3`/`E4`). Nhiều trường hợp xe lớn (`Bus`, `Truck`) hoặc xe bị che khuất bị bỏ sót ở pre-label và phải bổ sung tay trên CVAT (`CVAT-4102` đến `CVAT-4104`, `CVAT-5588` đến `CVAT-5599`)[cite: 3, 7, 8, 9]. Ngoài ra, ở các lô `lo1`–`lo2` cũng xuất hiện box ma trên tán cây/công trình (`E6`, mức `nang`) và sai lệch kích thước chiều cao (`E3`, mức `nhe`)[cite: 2, 10]. Đã xuất các file `lo3_fixed.json`, `lo4_fixed.json`, `lo5_fixed.json`, `lo6_fixed.json` kèm nhật ký kiểm tra/sửa và phiếu lỗi `tickets/TK-1.md`, `tickets/TK-2.md`, `tickets/TK-3.md`[cite: 3, 7, 8, 9, 10].

## 2. Lỗi theo class × khoảng cách × batch

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo3 | Car | 18 | 24 | 28 | lo3_fixed.json (70 box) |
| lo3 | Cyclist | 5 | 7 | 7 | lo3_fixed.json (19 box) |
| lo3 | Pedestrian | 0 | 2 | 2 | lo3_fixed.json (4 box) |
| lo3 | Truck | 1 | 1 | 0 | lo3_fixed.json (2 box) |
| lo4 | Bus | 0 | 3 | 1 | lo4_fixed.json (4 box) |
| lo4 | Car | 18 | 30 | 36 | lo4_fixed.json (84 box) |
| lo4 | Cyclist | 2 | 1 | 3 | lo4_fixed.json (6 box) |
| lo4 | Pedestrian | 0 | 0 | 1 | lo4_fixed.json (1 box) |
| lo4 | Truck | 1 | 1 | 0 | lo4_fixed.json (2 box) |
| lo5 | Bus | 0 | 1 | 0 | lo5_fixed.json (1 box) |
| lo5 | Car | 18 | 19 | 38 | lo5_fixed.json (75 box) |
| lo5 | Cyclist | 0 | 21 | 20 | lo5_fixed.json (41 box) |
| lo5 | Pedestrian | 2 | 6 | 2 | lo5_fixed.json (10 box) |
| lo6 | Car | 32 | 51 | 45 | lo6_fixed.json (128 box) |
| lo6 | Cyclist | 9 | 31 | 19 | lo6_fixed.json (59 box) |
| lo6 | Pedestrian | 0 | 3 | 2 | lo6_fixed.json (5 box) |

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo3 | model / nhãn | Pre-label thiếu `Truck` (`CVAT-5591` tại `s05f12`, dài `7.14m`) và một số `Car` cỡ lớn/bị che (`CVAT-5588` tại `s03f14` dài `5.21m`, cao `2.53m`; `CVAT-5590` tại `s05f12` cao `2.31m`) phải thêm tay trên CVAT; 48/95 box có `score: null` |
| lo4 | model / nhãn | Pre-label bỏ sót nhiều `Bus` và `Truck` (`CVAT-5592`, `CVAT-5593` ở `s02f06`; `CVAT-5594` ở `s03f52`; `CVAT-5596`, `CVAT-5597` ở `s04f07`; `CVAT-5598` ở `s05f09`); `s04f27:357` (`Cyclist`) có `warn: "l"`, dài `2.21m`; 59/97 box có `score: null` |
| lo5 | model / cảm biến / quy trình | 10 box có `score < 0.25` (như `s04f58:290` và `s04f58:268` cùng `score: 0.12` ở `35.2m` và `31.6m`; `s02f33:611` `Pedestrian` có `warn: "l"`, `score: 0.21`, dài `1.43m` ở `48.2m`); thêm tay `CVAT-4102` (`Car`, dài `5.77m`, `yaw: 0.0`), `CVAT-4103` (`Bus`, `12.90x3.42x2.86m`, `yaw: 0.0`), `CVAT-4104` (`Car`, rộng `1.39m`, `yaw: 0.0`); 63/127 box có `score: null` |
| lo6 | model / cảm biến | 16 box có `score < 0.25` (như `s04f47:818` `score: 0.1008` ở `36.1m`; `s04f47:641` `score: 0.1097`; `s04f47:3` `score: 0.1179`; `s04f47:672` `Pedestrian` `score: 0.1234` ở `29.5m`); `s01f56:580` (`Car`) có `z = 5.7174` lệch độ cao bất thường; 106/192 box có `score: null` |
| lo1, lo2 | model / cảm biến | Box ma trên tán cây và công trình (`s01f29:p5`, `s01f29:p7`, `s01f59:p1` — `E6` mức `nang`) và lệch chiều cao/kích thước box (`s01f05:p3`, `s01f05:p4` — `E3` mức `nhe`) |

## 4. So với Day 24

Lỗi người gán ở Day 24 chủ yếu đến từ thao tác vẽ tay của annotator (lệch góc xoay `yaw`, vẽ box chưa sát điểm point cloud hoặc bỏ sót do thao tác thủ công), còn lỗi pre-label ở Day 25 phản ánh thiên lệch của model PointPillars: tự tin thấp (`score` thấp) hoặc mất `score` (`null`) ở vật thể xa/thưa điểm LiDAR, bỏ sót phương tiện kích thước lớn (`Bus`, `Truck`) hoặc xe bị che khuất, và đôi khi sinh box lệch độ cao (`z`) hoặc kích thước (`length`/`width`). Điểm giống nhau giữa hai bài là các lỗi về kích thước/biên box không khớp vật thể và tình trạng bỏ sót vật thể khó quan sát trên point cloud đều đòi hỏi rà soát kỹ trên CVAT và ghi nhận rõ lý do chỉnh sửa.

## 5. Chưa xem

Chưa đối chiếu đầy đủ toàn bộ các box không có `score` (`score: null`: 48 box ở `lo3`, 59 box ở `lo4`, 63 box ở `lo5`, 106 box ở `lo6`) và các box ở dải xa `> 30 m` (đặc biệt là `Pedestrian` và `Cyclist` điểm thưa) với ảnh camera/point cloud gốc do hạn chế ngân sách kiểm tra và thời gian rà soát theo lô. Các phiếu lỗi đính kèm hiện tại gồm `tickets/TK-1.md`, `tickets/TK-2.md`, `tickets/TK-3.md`.