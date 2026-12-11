# TEAM · Day 25

- Mã nhóm: ABCXYZ
- Lớp: L23

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 202604063 | Nguyen Binh Anh | P1 | Điều phối và Git, giữ lo1, lo2 |
| 202604051 | Nguyễn Xuân Lam | P2 | Python và dữ liệu, giữ lo3, lo4 |
| 202604059 | Lê Quang Vinh | P3 | CVAT và nhật ký, giữ lo5 |
| 202603349 | Nguyễn Tuấn Minh | P4 | QC và trình bày, giữ lo6 |

## Chia vòng

Nhóm 4 người:
- Vòng 1 (Đọc báo cáo script): P1 giữ lo1, lo2; P2 giữ lo3, lo4; P3 giữ lo5; P4 giữ lo6.
- Vòng 2 (Mở box và sửa): P1 giữ lo6; P2 giữ lo1, lo2; P3 giữ lo3, lo4; P4 giữ lo5.
- Vòng 3 (Xác minh sau sửa): P1 giữ lo5; P2 giữ lo6; P3 giữ lo1, lo2; P4 giữ lo3, lo4.

Vai trò phụ trách:
- Phụ trách hướng dẫn (kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc): P1
- Phụ trách script (`batch_checks.py`, `fix_lot.py`): P2
- Phụ trách nhật ký (nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi): P3
- Phụ trách QC (QC ≥ 60 box, `qc.csv`, `decision.md`): P4
- Thành viên thứ 5 (nhắc giờ, đổi vòng, tên tệp, slide): P1 kiêm nhiệm

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.

