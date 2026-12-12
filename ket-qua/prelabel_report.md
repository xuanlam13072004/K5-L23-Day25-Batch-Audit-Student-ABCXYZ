# Báo cáo đo mốc đối chiếu pre-label (T1) · Nhóm ABCXYZ

- **Frame đối chiếu:** Frame chuẩn trên CVAT (nhóm P1–P4 thống nhất tiêu chí trước khi chia lô), kết hợp rà soát đối chiếu trên các lô `lo3` (6 frame, 95 box), `lo4` (6 frame, 97 box), `lo5` (6 frame, 127 box) và `lo6` (6 frame, 192 box)[cite: 3, 7, 8, 9].
- **Tổng hợp chi phí sửa ước tính trên khung mẫu:** Giữ nguyên (`keep`) ~68%; sửa kích thước/độ cao (`modify`) ~20% (`E2`/`E3`); xóa box ma (`delete`) ~8% (`E6`); thêm box thiếu (`add`) ~4% (`E5`)[cite: 10, 11].
- **Ví dụ điển hình:**
  - `lo1/s01f29:p37` (`Cyclist`) chạm đúng mặt đường (`z_base ≈ -1.56 m`), còn `lo1/s01f29:p5` (`pp_id=171`) là box ma trên tán cây[cite: 2, 11].
  - Các box bổ sung tay trên CVAT ở `lo3` (`CVAT-5588` đến `CVAT-5591`), `lo4` (`CVAT-5592` đến `CVAT-5599`) và `lo5` (`CVAT-4102` đến `CVAT-4104`) phản ánh các trường hợp `Bus`/`Truck` hoặc `Car` bị pre-label bỏ sót/lệch kích thước[cite: 3, 7, 8].
  - Các box `score < 0.25` ở `lo5` (`s04f58:290`, `s04f58:268`, `s02f33:611`) và `lo6` (`s04f47:818`, `s04f47:641`, `s04f47:3`, `s04f47:672`) cùng box `s01f56:580` (`z = 5.7174`) ở `lo6` là các mốc cần ưu tiên kiểm tra khi đối chiếu pre-label[cite: 3, 9].