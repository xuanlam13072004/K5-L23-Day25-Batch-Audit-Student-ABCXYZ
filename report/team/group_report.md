# Báo cáo nhóm · Day 25

## 1. Mã nhóm và level
- **Mã nhóm:** ABCXYZ
- **Lớp / Level:** L23 · AI20K Khóa 5 (Day 25 — Batch Audit)

## 2. Phân công trong [TEAM.md](../../TEAM.md)
- **P1 (`202604063` · Nguyễn Bình Anh):** Điều phối nhóm, quản lý Git và mốc khóa `lock-d25`, giữ `lo1`, `lo2` (Vòng 1).
- **P2 (`202604051` · Nguyễn Xuân Lam):** Phụ trách script kiểm định và sửa hàng loạt (`batch_checks.py`, `fix_lot.py`), giữ `lo3`, `lo4` (Vòng 1).
- **P3 (`202604059` · Lê Quang Vinh):** Phụ trách nhật ký CVAT (`audit_log.csv`), báo cáo lỗi model và phiếu lỗi (`TK-4.md`), giữ `lo5` (Vòng 1).
- **P4 (`202603349` · Nguyễn Tuấn Minh):** Phụ trách rút mẫu QC 60 box (`qc.csv`), bảng phán quyết (`decision.md`) và slide (`present.pdf`), giữ `lo6` (Vòng 1).

## 3. Bảng tổng hợp 6 batch

| Batch | Chẩn đoán ban đầu | Phép sửa giữ lại | Kết quả QC (Seed `"ABCXYZ"`) | Quyết định |
|---|---|---|---|---|
| `lo1` | Cảnh báo giả `L-Z` do 1 box ma `E6` kéo lệch trung vị `Cyclist` (`-1.183 m`) | Không sửa (giữ dữ liệu gốc) | `n = 12` (0 lỗi `chinh`, 1 lỗi `nang` ngoại lai) | **Release** |
| `lo2` | `L-NONE` (`median_base_car = -1.75 m`, đạt chuẩn) | Không sửa (giữ dữ liệu gốc) | `n = 9` (0 lỗi `chinh`, 0 lỗi `nang`) | **Release** |
| `lo3` | Lỗi hàng loạt `L-XY` do quy trình | Hiệu chỉnh lệch tọa độ `XY` cho 583 trường (`lo3_fixed.json`) | `n = 9` (0 lỗi `chinh`, 0 lỗi `nang`) | **Release** |
| `lo4` | Lỗi hàng loạt `L-XY` do quy trình | Hiệu chỉnh lệch tọa độ `XY` cho 695 trường (`lo4_fixed.json`) | `n = 9` (0 lỗi `chinh`, 0 lỗi `nang`) | **Release** |
| `lo5` | `L-NONE` nhưng phát hiện lỗi lẻ khi soi CVAT | Sửa 7 box trên CVAT sang `lo5_fixed.json`, lập phiếu `TK-4.md` | `n = 10` (0 lỗi `chinh`, 0 lỗi `nang`) | **Release** |
| `lo6` | Lỗi hệ thống `L-Z` trên lớp `Car` do quy trình | Hạ `dz = -0.30 m` cho 128 box `Car` sang `lo6_fixed.json` | `n = 11` (0 lỗi `chinh`, 0 lỗi `nang`) | **Hold** |

## 4. Dẫn chứng trong [thư mục bài nộp](../../ket-qua/)
- **Dữ liệu sau sửa:** `ket-qua/lo3_fixed.json`, `ket-qua/lo4_fixed.json`, `ket-qua/lo5_fixed.json`, `ket-qua/lo6_fixed.json`.
- **Kiểm định & nhật ký:** `ket-qua/qc.csv` (đủ 60/60 box đồng bộ mã băm `lot_sha256`), `ket-qua/audit_log.csv`, `ket-qua/fix_log.csv`.
- **Chẩn đoán, phiếu lỗi & trình bày:** `ket-qua/diagnosis.json`, `ket-qua/decision.md`, `ket-qua/tickets/TK-4.md`, `ket-qua/present.pdf`.

## 5. Kết luận sau phản biện và điều nhóm bỏ sót
- **Kết luận chính:** Việc kết hợp kiểm tra thống kê tự động với mở box xác minh trực tiếp trên CVAT giúp nhóm tách bạch được cảnh báo giả do nhiễu ngoại lai (`lo1`) với lỗi hệ thống thực sự (`lo3`, `lo4`, `lo6`) và lỗi cục bộ (`lo5`).
- **Điều nhóm bỏ sót & rút kinh nghiệm:** Khi cập nhật bổ sung `lo6_fixed.json` sát giờ khóa, nhóm từng bỏ sót bước cập nhật lại mã băm `lot_sha256` trong `qc.csv` và `final_file` trong `diagnosis.json`, đồng thời đặt nhầm tiền tố `2A` ở tên tệp báo cáo cá nhân. Nhóm đã rà soát và đồng bộ lại toàn bộ trước khi chốt nộp.
