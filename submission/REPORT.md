# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Chử Văn Hiệp · MSSV: 2A202603382 · Mã học viên (`--team`): 2A202603382

Máy đo: CPU `12th Gen Intel(R) Core(TM) i5-12450H`, số lõi `8 lõi vật lý / 12 luồng`, RAM `16 GB`, hệ điều hành `Windows 11`, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml`.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng & API Gateway (vào/ra) | 25 | TLS, xác thực và parse bản tin giao dịch hai chiều |
| Đọc ngữ cảnh & tạo feature | 15 | Đọc Redis/DB lấy trạng thái thẻ, hạn mức, velocity features và mã hoá thành vector |
| Tra vector | ≤ 25 (p99) | Tìm top-k hàng xóm gần nhất theo chi nhánh; 75 ms còn lại gánh toàn bộ các bước bắt buộc khác và phần đệm |
| Rule engine | 5 | Kiểm tra luật cứng trong RAM (thẻ khoá, hạn mức, quốc gia/MCC chặn) |
| Chấm điểm mô hình gian lận (ML scoring) | 5 | Chạy mô hình nhẹ (GBDT/logistic) trong tiến trình với điểm hàng xóm gần nhất |
| Ghi log & quyết định | 10 | Ghi nhận quyết định tối thiểu đồng bộ để đối soát/audit trước khi phản hồi (phần nặng đẩy async) |
| Khoảng dự phòng (headroom) | 15 | Đệm cho cộng đuôi p99, jitter mạng, GC và biến động hàng đợi |

Vì sao SLO đặt trên p99 chứ không phải trung bình: mean bị che khuất bởi số đông request nhanh (vd 99% nhanh 3 ms, 1% chậm 200 ms thì mean vẫn ~5 ms nhưng 1% khách bị timeout/lọt sang giám sát bất đồng bộ). Ở 2 000 TPS, 1% tương đương 20 giao dịch/giây vượt ngân sách.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`): p50 = `15.755 ms`, p99 = `52.339 ms`. **Cần ANN** vì ngay ở ~70K dòng × 10 chiều với 1 client, p99 đã vượt hơn gấp đôi trần `25 ms`. Vì chi phí exact tăng tuyến tính theo số dòng, ngưỡng bắt buộc dùng ANN trên máy này là từ ~33K dòng (`52.339 × 33k/70k ≈ 25 ms`) ở 10 chiều (hoặc vài chục nghìn dòng ở 768 chiều / tải đồng thời).

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: QPS đạt đỉnh tại **`conc = 16`** (`results/ramp.csv`, dòng 6: `2411.8 QPS`, `p99 = 15.43 ms ≤ 25 ms`, `server_cores = 3.93 / 4.0`); từ **`conc = 32`** (dòng 7) QPS tụt còn `2266.2` và `p99` vọt lên `44.27 ms` (> 25 ms). Kiểm `L=X*R` vs `conc`: `littles_L` khớp sát `conc` ở mọi mức (`1.0`, `2.0`, `4.0`, `8.0`, `16.01`, `32.02`, `64.16`, dòng 2–8). Số replica cho 2 000 TPS: lý thuyết `2 000 / 2 411.8 ≈ 0.83` → **1 replica** sát đầu gối, nhưng để giữ `p99 ≤ 6.8 ms` (trước đầu gối, `conc ≤ 8` dòng 5) và dự phòng N+1 khi lỗi/ghi đồng thời cần **2 replica** (1 000 TPS/replica, tương ứng `conc = 2–4` dòng 3–4, `p99 ≈ 3.4–3.6 ms`).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | _(mặc định)_ | 69.1 | 371.1 | 839.8 | `ef_search=20` (`results/sweep.csv`, dòng 3) | 0.9005 | 3020.8 |
| `pg-vchordrq` | _(mặc định)_ | 13.0 | 394.4 | 877.9 | `probes=10` (`results/sweep.csv`, dòng 11) | 0.9016 | 1931.9 |
| `pg-halfvec` | _(mặc định)_ | 50.8 | 185.6 | 891.2 | `ef_search=20` (`results/sweep.csv`, dòng 16) | 0.9048 | 2750.6 |
| `qd-int8` | _(mặc định)_ | 11.1 | 755.0 | 512.1 | `ef=32` (`results/sweep.csv`, dòng 22) | 0.9034 | 2273.9 |

VectorChord vs HNSW: `pg-vchordrq` build `13.0 s`, nhanh hơn `pg-hnsw` (`69.1 s`) **5.3×**; đổi lại tại `recall ≥ 0.90` (`probes=10`), QPS giảm còn `1931.9` (`p99 = 10.55 ms`) so với `3020.8 QPS` (`p99 = 5.24 ms`) của `pg-hnsw`, dung lượng `394.4` vs `371.1 MB`. `pg-halfvec` giảm dung lượng từ `371.1` xuống `185.6 MB` (**-50%**); vì vector `float16` nhỏ bằng nửa `float32`, nhiều nút nằm gọn trong RAM/cache và băng thông đọc giảm nửa nên có thể giữ/tăng QPS.

**B2.** Ba lần chạy `qd-int8`, `ef=64` (`results/sweep.csv`, dòng 23, 26, 27): QPS `2143.1` / `1933.8` / `1924.4`, recall `0.9487` cả 3 lần. `recall` dao động `0%`, còn QPS lệch tối đa `218.7` (**~10.9%** so với TB `2000.4`); nên chênh lệch QPS chỉ đáng tin khi **> 12–15%** (hoặc lấy trung bình nhiều lần).

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` | `exact` (`results/fraud.csv`, dòng 2) | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 52.339 |
| `hnsw` | `m=16, ef_construction=64; ef_search=5` (dòng 3) | 0.4557 | 0.5006 | 0.8568 | 0.9628 | 1.421 |
| `hnsw` | `m=16, ef_construction=64; ef_search=10` (dòng 4) | 0.8896 | 1.0000 | 0.8654 | 0.9771 | 1.666 |
| `hnsw` | `m=16, ef_construction=64; ef_search=20` (dòng 5) | 0.8955 | 1.0000 | 0.8688 | 0.9776 | 1.667 |
| `hnsw` | `m=16, ef_construction=64; ef_search=40` (dòng 6) | 0.9088 | 1.0000 | 0.8732 | 0.9781 | 2.022 |
| `hnsw` | `m=16, ef_construction=64; ef_search=100` (dòng 7) | 0.9210 | 1.0000 | 0.8811 | 0.9786 | 1.985 |
| `hnsw` | `m=4, ef_construction=16; ef_search=5` (dòng 18; lần 2 dòng 22, lần 3 dòng 26) | 0.4563 | 0.5006 | 0.8891 | 0.9650 | 1.403 |
| `hnsw` | `m=4, ef_construction=16; ef_search=10` (dòng 19; lần 2 dòng 23, lần 3 dòng 27) | 0.8630 | 1.0000 | 0.8897 | 0.9778 | 1.720 |
| `hnsw` | `m=4, ef_construction=16; ef_search=40` (dòng 21; lần 2 dòng 25, lần 3 dòng 29) | 0.8879 | 1.0000 | 0.8937 | 0.9797 | 1.739 |
| `ivfflat` | `lists=265; probes=1` (dòng 30) | 0.8775 | 0.9996 | 0.8869 | 0.9780 | 2.857 |
| `ivfflat` | `lists=265; probes=2` (dòng 31) | 0.9779 | 1.0000 | 0.8909 | 0.9792 | 1.870 |
| `ivfflat` | `lists=265; probes=4` (dòng 32) | 0.9983 | 1.0000 | 0.8913 | 0.9796 | 2.704 |
| `ivfflat` | `lists=265; probes=8` (dòng 33) | 0.9999 | 1.0000 | 0.8913 | 0.9796 | 3.134 |
| `ivfflat` | `lists=265; probes=32` (dòng 34) | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 6.524 |

- **B3a.** `fill < 1` xảy ra ở `hnsw ef_search=5` (`0.5003–0.5006`, dòng 3, 8, 13, 18, 22, 26) và `ivfflat probes=1` (`0.9996`, dòng 30) vì danh sách ứng viên/cụm ít hơn `k=10`. Truy vấn **không phát sinh exception**; production phát hiện qua metric **`fill_rate` (`returned_rows / k`)**.
- **B3b.** Với `m=16, ef_search=5`, `recall` tụt mạnh xuống `0.4557–0.4904` (-43–47 điểm %) nhưng `catch@1%` chỉ giảm nhẹ (`0.8568–0.8727`, < 1 điểm %) vì trọng số `1/(dist+0.001)` bị chi phối bởi vài hàng xóm gần nhất vốn vẫn tìm được trên đồ thị `m=16`. Với `m=4`, đồ thị thưa và nhạy với chọn tầng ngẫu nhiên lúc build nên `recall` ở `ef_search=40` dao động mạnh qua 3 lần (`0.8879`/`0.7377`/`0.8358`), kéo `catch@1%` tụt từ `0.8937` xuống `0.8460`. **Kết luận:** đặt SLO trên **cả hai** (`recall`/`fill` và `catch@1%`).
- **B3c.** Ở ~70K giao dịch, `exact` (`p99 = 52.339 ms`) đã vượt trần 25 ms, còn `hnsw m=16, ef_search=40` đạt `2.022 ms` (nhanh hơn ~26×). Ở quy mô **100 triệu giao dịch** (~1 400×), exact kNN tốn hàng chục giây và nghẽn băng thông RAM/disk, bắt buộc dùng ANN.
- **B3d.** Khi thủ đoạn gian lận biến đổi theo tuần (concept drift), hồ sơ cũ làm `catch@1%` giảm dù `recall@k` vẫn cao; do đó Phần D bắt buộc `insert_lag_p99_s ≤ 2 s` để nạp ngay ca gian lận mới.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (`0.0978`, ~10%) | `post-filter` | 0.394 | 0.3730 | 2.276 | 0 | `HNSW index scan` |
| 1 (`0.0978`, ~10%) | `iterative-strict` | 1.000 | 0.9233 | 1.847 | 0 | `HNSW index scan` |
| 1 (`0.0978`, ~10%) | `iterative-relaxed` | 1.000 | 0.9300 | 15.736 | 0 | `HNSW index scan` |
| 1 (`0.0978`, ~10%) | `exact-btree` | 1.000 | 1.0000 | 11.449 | 0 | `btree bitmap + sort` |
| 1 (`0.0978`, ~10%) | `rls` | 0.394 | 0.3730 | 5.853 | 0 | `HNSW index scan` |
| 1 (`0.0978`, ~10%) | `rls-iterative` | 1.000 | 0.9233 | 6.027 | 0 | `HNSW index scan` |
| 1 (`0.0978`, ~10%) | `qdrant` | 1.000 | 0.9867 | 4.354 | 0 | `qdrant filtered HNSW: 17605 points match` |
| 18 (`0.0104`, ~1%) | `post-filter` | 0.045 | 0.0440 | 2.344 | 0 | `HNSW index scan` |
| 18 (`0.0104`, ~1%) | `iterative-strict` | 1.000 | 0.9163 | 22.803 | 0 | `HNSW index scan` |
| 18 (`0.0104`, ~1%) | `iterative-relaxed` | 1.000 | 0.9553 | 6.177 | 0 | `HNSW index scan` |
| 18 (`0.0104`, ~1%) | `exact-btree` | 1.000 | 1.0000 | 3.067 | 0 | `btree bitmap + sort` |
| 18 (`0.0104`, ~1%) | `rls` | 0.045 | 0.0440 | 4.954 | 0 | `HNSW index scan` |
| 18 (`0.0104`, ~1%) | `rls-iterative` | 1.000 | 0.9163 | 18.541 | 0 | `HNSW index scan` |
| 18 (`0.0104`, ~1%) | `qdrant` | 1.000 | 1.0000 | 6.559 | 0 | `qdrant payload-index scan (exact): 1864 points match` |
| 95 (`0.002`, ~0.2%) | `post-filter` | 1.000 | 1.0000 | 2.250 | 0 | `btree bitmap + sort` |
| 95 (`0.002`, ~0.2%) | `iterative-strict` | 1.000 | 1.0000 | 1.430 | 0 | `btree bitmap + sort` |
| 95 (`0.002`, ~0.2%) | `iterative-relaxed` | 1.000 | 1.0000 | 1.803 | 0 | `btree bitmap + sort` |
| 95 (`0.002`, ~0.2%) | `exact-btree` | 1.000 | 1.0000 | 2.516 | 0 | `btree bitmap + sort` |
| 95 (`0.002`, ~0.2%) | `rls` | 1.000 | 1.0000 | 8.915 | 0 | `btree bitmap + sort` |
| 95 (`0.002`, ~0.2%) | `rls-iterative` | 1.000 | 1.0000 | 5.680 | 0 | `btree bitmap + sort` |
| 95 (`0.002`, ~0.2%) | `qdrant` | 1.000 | 1.0000 | 3.939 | 0 | `qdrant payload-index scan (exact): 358 points match` |

- **C1.** Fill kỳ vọng = `min(10, 40 × tỉ lệ) / 10`: chi nhánh 1 (`0.0978`) kỳ vọng `0.391` vs đo `0.394` (`results/branch.csv`, dòng 2, 6); chi nhánh 18 (`0.0104`) kỳ vọng `0.042` vs đo `0.045` (dòng 9, 13). Ở chi nhánh 1%, giao dịch viên chỉ thấy trung bình **0.45 dòng** (nhiều lần 0 dòng), nên kiểm thử chỉ đếm `foreign_rows = 0` vẫn báo đạt dù chức năng đã hỏng (`recall = 0.044`).
- **C2.** Ở chi nhánh 0.2% (`95`, 358 dòng), planner chọn **`btree bitmap + sort`** (lọc B-tree + exact kNN, `recall = 1.0`, `p99 = 1.43–2.52 ms` ở các chế độ non-RLS dòng 16–19; có RLS là `5.68–8.92 ms` ở dòng 20–21). Ở chi nhánh 10%, `exact-btree` tốn `p99 = 11.449 ms` (dòng 5), chậm ~6× so với `iterative-strict` (`1.847 ms`, dòng 3). Luật chọn đường: chi nhánh nhỏ (< ~0.5–1%) dùng B-tree + exact; chi nhánh vừa/lớn dùng HNSW `iterative_scan`.
- **C3.** `iterative-strict` giữ đúng thứ tự khoảng cách nhưng tốn thêm thời gian ở chi nhánh nhỏ (`p99 = 22.803 ms` ở 1%, dòng 10); `iterative-relaxed` nới thứ tự để nhanh hơn (`6.177 ms`, dòng 11) nhưng bắt buộc bọc CTE `MATERIALIZED` + `ORDER BY` lại bên ngoài, nếu quên `LIMIT k` sẽ cắt sai top-k hàng xóm.
- **C4.** Kết quả `leak` (`results/leak-20261207-165947.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | Đường an toàn: thấy đúng 1 864 dòng của chi nhánh 18 |
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: thiếu ngữ cảnh thì trả 0 dòng, không rò |
| `pool: request trước SET (session), request sau quên` | 17605 | 17605 | Rò chéo chi nhánh: ngữ cảnh `SET` mức session còn bám trên connection |
| `view của superuser (security_invoker=false)` | 180000 | 178136 | Rò toàn ngân hàng: view chạy bằng quyền owner (superuser) nên bỏ qua RLS |
| `view security_invoker=true` | 1864 | 0 | Đã sửa: view chạy bằng quyền người gọi (`analyst`) |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Rò top-k toàn ngân hàng: hàm chạy bằng quyền owner |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Đã sửa: mặc định `INVOKER` tuân thủ RLS |
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho ETL, nhưng phải quản lý & audit chặt |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4:
  1. *Connection pool:* chỉ dùng `SET LOCAL` trong transaction (hoặc `RESET ALL` khi trả connection). CI test: dùng 1 connection trong pool đặt session `app.branch_id=1`, thực thi truy vấn thứ hai không đặt `branch_id` và assert `0` dòng.
  2. *View thường:* luôn tạo với `WITH (security_invoker = true)`. CI test: kiểm tra `pg_class.reloptions` của mọi view hoặc query view dưới role `analyst` với `branch=18` và assert `foreign_rows = 0`.
  3. *Hàm `SECURITY DEFINER`:* đổi sang `SECURITY INVOKER` (hoặc kiểm tra bắt buộc `current_setting('app.branch_id')` bên trong hàm nếu thực sự cần `DEFINER`). CI test: quét `pg_proc` đảm bảo không có hàm nghiệp vụ nào bật `prosecdef = true`, và test gọi hàm dưới `analyst` assert `foreign_rows = 0`.
  4. *Role `BYPASSRLS`:* tách riêng role ETL khỏi role ứng dụng, không cấp `BYPASSRLS`/`SUPERUSER` cho tài khoản dịch vụ app. CI test: truy vấn `pg_roles` assert chỉ các role trong danh sách whitelist ETL mới có `rolbypassrls = true`.
- **C5.** Qdrant dùng `payload-index scan (exact)` ở chi nhánh 1% (`1 864` điểm) và 0.2% (`358` điểm) vì dưới `full_scan_threshold ~2560`, còn ở 10% (`17 605` điểm) dùng `filtered HNSW` — tương đồng trực tiếp với luật C2. Do không có RLS, phải ép filter `branch_id` tại **API gateway / data-access service** lấy từ JWT claim (hoặc tách collection riêng). Cái giá: mất defense-in-depth ở tầng DB và thêm một hệ thống phải vận hành, audit theo chuẩn ngân hàng.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 4): `2026-12-07 19:58:15, 2A202603382, qd-turbo, build="" (mặc định), params="ef=36,rescore=1,oversampling=1.5", qps=2758.2, p99_ms=11.27, recall=0.9159, ghosts=0, write_ratio=0.996, mem_mb=397.0, size_mb=686.0, slo_met=True, score=2758.2`; tệp JSON tương ứng: `results/race-2A202603382-qd-turbo-20261207-195815.json`. *(Hai lượt còn lại đều `slo_met=True`: `qd-turbo` `ef=48,rescore=1,oversampling=2.0` đạt `2702.2 QPS`, dòng 3; `pg-halfvec` `m=16,ef_construction=32`, `ef_search=30` đạt `2350.7 QPS`, dòng 2.)*

`insert_lag_p99_s`: `0.266 s` · `erasure_lag_p99_s`: `0.193 s` · `write_ratio`: `0.996`

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Đầu gối đồng thời và ngân sách p99 (Phần A1, A3):** Ở Phần A3 (`results/ramp.csv`, dòng 6–7), `pg-hnsw` đã chạm trần CPU tại `conc = 16` (`3.93/4` lõi, `p99 = 15.43 ms`), nên khi cộng thêm tải ghi/xoá song song thì `pg-halfvec` tốt nhất bị đẩy `p99` lên `21.4 ms` (`results/leaderboard.csv`, dòng 2); trong khi `qd-turbo` nén 4-bit giúp giữ `p99 = 11.27 ms`, còn dư hơn một nửa trần `25 ms` của Phần A1.
2. **Đánh đổi nén, RAM và ngưỡng nhiễu QPS (Phần B1, B2):** Phần B1 (`results/sweep.csv`, dòng 22–23) cho thấy Qdrant có nén (`qd-int8`) tiêu tốn ít RAM hơn Postgres (`512.1 MB` so với `839.8–891.2 MB`) và Phần B2 (dòng 23, 26, 27) xác định nhiễu QPS giữa các lần chạy là ~10.9%; chuyển sang `qd-turbo` (nén 4-bit + `rescore=1, oversampling=1.5`) giảm tiếp RAM xuống `397.0 MB` và đạt `2758.2 QPS` (`results/leaderboard.csv`, dòng 4), cao hơn `pg-halfvec` (`2350.7 QPS`, dòng 2) tới **+17.3%** (vượt ngưỡng tin cậy 12–15%).
3. **Biên an toàn recall gắn với chỉ số gian lận (Phần B3b):** Phần B3b (`results/fraud.csv`, dòng 3, 18–29) chỉ ra đồ thị HNSW dao động theo lần build và giảm chất lượng ứng viên có thể kéo `catch@1%` tụt mạnh; do đó giữ `rescore=1, oversampling=1.5, ef=36` để đạt `recall = 0.9159` (`results/race-2A202603382-qd-turbo-20261207-195815.json`, biên +1.59 điểm % trên `0.90` phòng trượt khi chạy lại trên máy khác) thay vì tắt `rescore=0` (từng làm `recall` tụt còn `0.8691` ở `results/churn-qd-int8-20261207-191325.json`).
4. **Độ tươi chống concept drift (Phần B3d):** Để cập nhật ngay thủ đoạn gian lận mới theo phân tích Phần B3d, hệ thống phải đạt `insert_lag_p99_s ≤ 2 s`; khi dượt 60 s, `pg-halfvec` mặc định (`ef_construction=64`) trượt `insert_lag_p99_s = 5.576 s` (`results/churn-pg-halfvec-20261207-193008.json`) vì `INSERT` đồng bộ vào đồ thị HNSW, còn `qd-turbo` ghi vào mutable segment nên giữ `insert_lag_p99_s = 0.266 s`, `erasure_lag_p99_s = 0.193 s`, `write_ratio = 0.996` và `0` ghost hit.
5. **Khả năng lọc chi nhánh của Qdrant (Phần C1, C2, C5):** Phần C5 (`results/branch.csv`, dòng 8, 15, 22) cho thấy Qdrant tự chuyển sang `payload-index scan (exact)` ở chi nhánh 1% (`fill = 1.0`, `recall = 1.0`, `p99 = 6.559 ms`) và 0.2% (`p99 = 3.939 ms`), khắc phục triệt để lỗi thiếu dòng `fill = 0.045` của `post-filter` ở Phần C1 (dòng 9), miễn là tầng API gateway bắt buộc chèn filter `branch_id` từ JWT.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn:** **pgvector (`pg-halfvec`) trong Postgres sẵn có** cho giai đoạn triển khai đầu (lưu lượng ≤ 2 000 TPS), nhằm tận dụng RLS gốc và hệ sinh thái tuân thủ TT 09/2020 sẵn có; chỉ tách tầng Qdrant (`qd-turbo`) khi lưu lượng vượt ~4 000–5 000 TPS.

1. **Số đo:** Cấu hình `pg-halfvec` (`m=16, ef_construction=32`, `ef_search=30`) đạt **`2350.7 QPS`** (> 2 000 TPS giờ cao điểm), **`p99 = 21.4 ms ≤ 25 ms`**, **`recall = 0.9225 ≥ 0.90`**, `insert_lag_p99_s = 0.919 s`, `ghosts = 0` (`results/leaderboard.csv`, dòng 2; ở tải đọc thuần `conc=8`, `pg-halfvec ef_search=20` đạt `2750.6 QPS`, `p99 = 5.8 ms`, `results/sweep.csv`, dòng 16). Trên PaySim, HNSW (`m=16, ef_construction=64, ef_search=40`) đạt **`catch@1% = 0.8732`**, `AUC = 0.9781`, `p99 = 2.022 ms` (`results/fraud.csv`, dòng 6). Tại chi nhánh 1% (chi nhánh 18), `rls-iterative` đạt **`fill = 1.000`**, `recall = 0.9163`, `p99 = 18.541 ms`, `foreign_rows = 0` (`results/branch.csv`, dòng 14); chi nhánh < 1% định tuyến `exact-btree` (`fill = 1.000`, `recall = 1.000`, `p99 = 3.067 ms`, dòng 12).
2. **Cô lập chi nhánh:** Áp dụng `FORCE ROW LEVEL SECURITY` fail-closed với `current_setting('app.branch_id', true)` qua `SET LOCAL` trong từng transaction, kết hợp `hnsw.iterative_scan`. Đã kiểm thử 8 kịch bản trong `results/leak-20261207-165947.json`, phát hiện và chặn bằng CI cả 4 đường lách: rò session trên connection pool (`17 605` dòng), view thiếu `security_invoker = true` (`178 136` dòng), hàm `SECURITY DEFINER` (`8` dòng lạ), và lạm dụng role `BYPASSRLS` (`178 136` dòng). **Rủi ro còn lại:** lỗi ứng dụng truyền sai `branch_id` vào `SET LOCAL`, hoặc lạm dụng quyền `SUPERUSER`/`BYPASSRLS` của DBA/ETL.
3. **Dữ liệu nhạy cảm và quyền xoá:** Áp dụng **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** (hiệu lực 01/01/2026, Điều 38) và **Nghị định 356/2025/NĐ-CP** (Điều 42 thay thế NĐ 13/2023 đã hết hiệu lực). Lịch sử giao dịch/thẻ thuộc **dữ liệu cá nhân nhạy cảm** (NĐ 356, Điều 4 khoản 1 điểm k; phân quyền và bảo mật theo Điều 4 khoản 2). Vector embedding vẫn gắn `customer_id` và phản ánh hành vi giao dịch nên **không mặc nhiên coi là đã khử nhận dạng** (Luật 91, Điều 2 khoản 1; dữ liệu đã mã hoá vẫn là dữ liệu cá nhân theo Điều 12 khoản 1). Cơ chế xoá thực hiện theo `customer_id` qua bảng lineage trong 1 lệnh `DELETE` nguyên tử (`0` ghost hit); đo được `erasure_lag_p99_s = 0.918 s` (`results/leaderboard.csv`, dòng 2), rất nhỏ so với hạn **phản hồi 02 ngày làm việc, thực hiện 20 ngày** (NĐ 356, Điều 5 khoản 4; 30 ngày nếu qua bên thứ ba) → **nút thắt nằm ở quy trình xác minh và phối hợp liên hệ thống**, không phải kỹ thuật DB. Do MVCC của Postgres chỉ đánh dấu dead tuple (tương tự segment cũ ở Qdrant chờ optimizer gộp), dữ liệu chỉ biến mất khỏi trang đĩa sau **`VACUUM`**; để đáp ứng xoá **"bằng biện pháp an toàn, chặn khôi phục trái phép"** (Luật 91, Điều 14 khoản 3) cần chạy `autovacuum` tích cực, mã hoá đĩa/backup và giới hạn vòng đời bản sao lưu. Quyền xoá (Luật 91, Điều 4 khoản 1 điểm d; Điều 14 khoản 1) **được loại trừ** trong các trường hợp không cần đồng ý tại **Điều 14 khoản 2 dẫn chiếu Điều 19** (phòng, chống tội phạm/gian lận theo Điều 19 khoản 1 điểm b và nghĩa vụ lưu trữ theo luật chuyên ngành; phải thông báo lý do cho khách theo Điều 14 khoản 5): khi đó **xoá vector khỏi index tra cứu trực tuyến** (`items`) và chỉ giữ hồ sơ gốc tại kho lưu trữ đối soát cách ly (cold archive).
4. **Vận hành theo TT 09/2020/TT-NHNN** *(cần rà soát các văn bản sửa đổi sau năm 2020 trước khi trình ký)*: Luồng phê duyệt thẻ 24/7 không chấp nhận ngừng ngoài kế hoạch nên thuộc tối thiểu **Cấp độ 3** (Điều 5 khoản 4 điểm c; lên **Cấp độ 4** nếu ≥ 10 triệu khách theo khoản 5 điểm b; hệ thống nhiều thành phần lấy cấp độ cao nhất theo khoản 7). Vector giao dịch là **thông tin cá nhân** (Điều 4 khoản 3) và nên phân loại **thông tin bí mật** hạn chế tiếp cận (Điều 4 khoản 4) → bắt buộc **mã hoá khi truyền và lưu trữ** (TLS + mã hoá đĩa/TDE, Điều 8 khoản 3) và có DLP (Điều 8 khoản 4). Tuân thủ tách môi trường prod/dev-test (Điều 20 khoản 3), **sao lưu tự động trong 24 giờ**, đưa ra ngoài địa điểm chính chậm nhất ngày làm việc kế tiếp, diễn tập khôi phục ≥ 1 lần/năm (Điều 22) và DR thay thế trong ≤ 4 giờ (Điều 49–52). **Log tập trung** lưu ≥ 3 tháng trực tuyến, 1 năm sao lưu, đồng bộ giờ, quản trị viên không sửa/xoá log của mình (Điều 26; kết hợp ghi log xử lý dữ liệu và báo lộ dữ liệu nhạy cảm trong **72 giờ** theo NĐ 356 Điều 8, Luật 91 Điều 23 khoản 1 và Điều 27 khoản 1). **Tài khoản dịch vụ** gán cá nhân chịu trách nhiệm, tài khoản quản trị (`SUPERUSER`/`BYPASSRLS`) qua máy trung gian giới hạn thời gian (Điều 28 khoản 1 điểm c–d), phân quyền tối thiểu (Điều 30 khoản 3). **Nếu thêm Qdrant tách riêng:** phải nhân đôi toàn bộ vòng đời tuân thủ TT 09/2020 (đánh giá an toàn Điều 37/42, mã hoá, backup/DR 4 giờ, log tập trung, quản trị tài khoản riêng và tự gánh rủi ro kiểm soát `branch_id` ngoài DB).
5. **Rollback (Điều 41 TT 09/2020):** Bọc bước tra vector sau feature flag cho phép chuyển tức thì về rule engine + mô hình cơ bản (hoặc chuyển view `security_invoker` về index phiên bản cũ). Thời gian quay lại: **< 1 phút** qua feature flag; build lại `pg-halfvec` trên 100K dòng mất `39.1 s` (`results/state.json`), ở quy mô lớn áp dụng blue-green index.
6. **Giới hạn của bằng chứng:** (i) PaySim là dữ liệu mô phỏng, không thay thế dữ liệu gian lận thực tế của ngân hàng; (ii) Cohere 768 chiều chỉ là proxy độ khó tính toán, không phản ánh phân bố vector giao dịch thật; (iii) load generator closed loop đánh giá thấp đuôi độ trễ (coordinated omission) so với lưu lượng open loop thực tế; (iv) 100K vector nằm gọn trong RAM (`185.6 MB` index / `856 MB` container), ở quy mô hàng chục–trăm triệu giao dịch cần phân mảnh theo chi nhánh/thời gian và đo lại I/O đĩa.

## Ghi chú dùng AI

Đã dùng Antigravity để hỗ trợ chẩn đoán lỗi kết nối môi trường Windows (`PGHOSTADDR=127.0.0.1`, tắt `http_proxy` cho gRPC), lên kịch bản chuẩn bị và thực hiện cho các phần chạy rồi kiểm tra chấm điểm lại theo yêu cầu. Toàn bộ số liệu trong báo cáo đều được chạy thực nghiệm trực tiếp trên máy cục bộ, đối chiếu từng con số từ thư mục `results/` và kiểm tra lại bằng `python lab.py leaderboard` và `python -m labkit`.
