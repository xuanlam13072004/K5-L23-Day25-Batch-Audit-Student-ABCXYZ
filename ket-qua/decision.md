# Quyết định cho 6 batch · Nhóm ABCXYZ

Seed QC: `random.seed("ABCXYZ")` · lệnh: `python scripts/qc_sample.py draw data --group ABCXYZ --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---:|---:|---|---|
| lo1 | Release | L-NONE (cảnh báo giả L-Z) | 0 | 1 | model | Box ma E6 kéo lệch median_base_cyclist=-1.183m (QC n=12) |
| lo2 | Release | L-NONE | 0 | 0 | model | median_base_car=-1.75m (n=61), đạt chuẩn (QC n=9) |
| lo3 | Release | L-XY (đã sửa) | 0 | 0 | quy trình | Sửa 583 trường sang lo3_fixed.json (QC n=9) |
| lo4 | Release | L-XY (đã sửa) | 0 | 0 | quy trình | Sửa 695 trường sang lo4_fixed.json (QC n=9) |
| lo5 | Release | L-NONE (đã sửa lẻ) | 0 | 0 | model | Soi 7 box CVAT, cập nhật lo5_fixed.json (QC n=10) |
| lo6 | Hold | L-Z | 0 | 0 | quy trình | Chưa đủ bằng chứng mở box CVAT xác minh (QC n=11) |

Luật quyết định nhóm dùng: Giữ nguyên luật quyết định trong `README.md`.
