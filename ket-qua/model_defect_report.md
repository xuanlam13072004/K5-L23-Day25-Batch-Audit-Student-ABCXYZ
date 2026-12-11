# Báo cáo lỗi model PointPillars (T5) · Nhóm ABCXYZ
1. **Box ma trên tán cây và công trình (`E6`, mức `nang`):** Xuất hiện ở `lo1` (`s01f29:p5`, `s01f29:p7`, `s01f59:p1`), làm lệch trung vị độ cao toàn lô.
2. **Box xa tầm `pp_score < 0.30` sai class/kích thước (`E4`/`E3`, mức `nhe`):** Xuất hiện ở `lo5` (`s02f33:611`, `s02f33:690`, `s04f58:290`) tại `y > 40 m`.
3. **Thiếu nhãn hoặc bóp hẹp chiều rộng vùng che khuất (`E5`/`E3`, mức `nhe`–`nang`):** Ghi nhận ở `lo5` (`s01f18`, `s05f19`) và `lo2` (`s01f05:p3`).
- Phiếu lỗi đính kèm: `tickets/TK-1.md`, `tickets/TK-2.md`, `tickets/TK-3.md`.
