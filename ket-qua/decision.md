# Quy?t ??nh cho 6 batch ? Nh?m ABCXYZ

Seed QC: `random.seed("ABCXYZ")` ? l?nh: `python scripts/qc_sample.py draw data --group ABCXYZ --fixed ket-qua --out ket-qua/qc.csv` ? s? box: 60

| Batch | Quy?t ??nh | L?i h?ng lo?t | S? l?i `chinh` trong m?u | S? l?i `nang` | Nguy?n nh?n g?c | S? li?u |
|---|---|---|---:|---:|---|---|
| lo1 | Release | L-NONE (c?nh b?o gi? L-Z) | 0 | 1 | model | Box ma E6 keo lech median_base_cyclist=-1.183m (QC n=12) |
| lo2 | Release | L-NONE | 0 | 0 | model | median_base_car=-1.75m (n=61), dat chuan (QC n=9) |
| lo3 | Release | L-XY (?? s?a) | 0 | 0 | quy tr?nh | Sua 583 truong sang lo3_fixed.json (QC n=9) |
| lo4 | Release | L-XY (?? s?a) | 0 | 0 | quy tr?nh | Sua 695 truong sang lo4_fixed.json (QC n=9) |
| lo5 | Release | L-NONE (?? s?a l?) | 0 | 0 | model | Soi 7 box CVAT, cap nhat lo5_fixed.json (QC n=10) |
| lo6 | Hold | L-Z | 0 | 0 | quy tr?nh | Chua du bang chung mo box CVAT xac minh (QC n=11) |

Lu?t quy?t ??nh nh?m d?ng: Gi? nguy?n lu?t quy?t ??nh trong `README.md`.
