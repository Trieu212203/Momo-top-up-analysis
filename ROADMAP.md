# Roadmap: đưa MoMo Top-up Analysis lên production-ready

Mục tiêu: pipeline chạy lại được bằng **một lệnh**, có **test và kiểm tra chất lượng dữ liệu tự động**, mô hình dữ liệu rõ ràng cho BI, và người khác clone repo về là chạy được.

---

## Hiện trạng (điểm xuất phát)

| Hạng mục | Hiện tại | Vấn đề |
|---|---|---|
| Logic xử lý | Nằm hết trong 4 notebook | Không tái sử dụng, không test được, phải chạy tay theo thứ tự |
| Môi trường | Không có `requirements.txt` / `pyproject.toml` | Kết quả phụ thuộc version pandas (lỗi `dayfirst` đã gặp là ví dụ) |
| Đường dẫn | `Path.cwd().parent` | Chỉ chạy được khi mở notebook đúng thư mục |
| Dữ liệu | `Data/` bị gitignore, file gốc không public | Người khác không chạy lại được, CI không có data để test |
| Kiểm tra dữ liệu | Kiểm tra bằng mắt trong notebook | Lỗi như `revenue_share` sai, ngày bị đảo không bị phát hiện |
| Mô hình cho BI | 8 mart tổng hợp sẵn | Khó tái sử dụng, dễ lệch số giữa các trang dashboard |
| Dashboard | File `.pbix` nhị phân | Không review được thay đổi, số trên ảnh chụp đang lệch với dữ liệu đã sửa |
| CI/CD | Không có | Không có gì chặn code lỗi khi push |

---

## Phase 0 – Tái lập môi trường (≈ 2–3 ngày)

- [ ] Tạo `pyproject.toml` (hoặc `requirements.txt`) và **pin version** pandas, openpyxl, jupyter.
- [ ] Tạo file config `config.yaml`: đường dẫn raw / processed / mart, ngưỡng nghiệp vụ (churn 90 ngày, tỉ lệ cashback…).
- [ ] Bỏ `Path.cwd().parent`, đọc đường dẫn từ config.
- [ ] Thêm `Makefile` (hoặc `justfile`): `make setup`, `make run`, `make test`.
- [ ] Thêm `nbstripout` để notebook không commit output khổng lồ.

**Done khi:** clone repo mới → `make setup && make run` chạy ra đủ mart, không cần mở notebook.

---

## Phase 1 – Tách logic khỏi notebook thành package (≈ 1 tuần)

```
src/momo_topup/
├── ingest.py      # đọc 4 sheet Excel, đổi tên cột
├── clean.py       # parse_dates(), fix_typo_years(), dedup_users(), standardize_*()
├── features.py    # add_revenue(), add_type_user()
├── marts.py       # build_fact_transactions(), build_dim_*()
└── pipeline.py    # chạy end-to-end: python -m momo_topup.pipeline
```

- [ ] Mỗi bước làm sạch là **một hàm thuần** (nhận DataFrame, trả DataFrame) để test được.
- [ ] Notebook chỉ còn để **khám phá và kể chuyện**, gọi hàm từ package thay vì viết lại logic.
- [ ] Thêm logging: số dòng vào/ra mỗi bước, số dòng bị loại và lý do.

**Done khi:** notebook 02–04 không còn code xử lý riêng; pipeline chạy được từ dòng lệnh.

---

## Phase 2 – Test & Data Quality (≈ 1 tuần) ⭐ ưu tiên cao nhất

**Unit test (pytest)** cho đúng những lỗi đã gặp:
- [ ] `parse_dates`: `2020-01-02` phải ra 2/1, không bị đảo thành 1/2; `30/9/2020` parse đúng.
- [ ] `fix_typo_years`: `9919-…` → `2019-…`, `3020-…` → `2020-…`.
- [ ] `dedup_users`: dedup **sau** khi sửa năm, giữ ngày sớm nhất.
- [ ] `revenue_share` theo tháng cộng lại = 1.
- [ ] Mô phỏng cashback: Viettel (2% commission, 2% cashback) → không thể hoà vốn.

**Data contract (pandera hoặc Great Expectations):**
- [ ] `order_id` unique, không null; `Amount` thuộc tập mệnh giá chuẩn; `Date` nằm trong 2020.
- [ ] `Merchant_id` ∈ {12..16}; mọi transaction join được commission và user.
- [ ] **Reconciliation:** tổng GMV/doanh thu ở mart = ở fact table.

**Dữ liệu cho test:** tạo **bộ dữ liệu giả (synthetic)** cùng schema, có cài sẵn các lỗi bẩn (ngày 2 format, năm 99xx, user trùng, amount lạ). File này commit vào repo, dùng cho CI và cho người ngoài chạy thử.

**Done khi:** `make test` pass; cố tình đưa lại lỗi cũ thì test fail.

---

## Phase 3 – Mô hình dữ liệu với SQL: DuckDB + dbt (≈ 1–2 tuần)

Chuyển phần transform sang SQL, đúng kiểu analytics engineering:

```
models/
├── staging/        stg_transactions, stg_users, stg_commission, stg_cashback   (làm sạch, đổi kiểu)
├── intermediate/   int_transactions_enriched                                   (join + revenue + Type_user)
└── marts/          fct_transactions, dim_user, dim_carrier, dim_date           (star schema)
                    + vài bảng tổng hợp thật sự cần (vd. mart_simulation)
```

- [ ] Dùng **DuckDB** (một file, không cần server) làm warehouse local.
- [ ] dbt tests: `unique`, `not_null`, `relationships`, `accepted_values`, và custom test cho reconciliation.
- [ ] `dbt docs` làm data dictionary + lineage.
- [ ] Định nghĩa metric một chỗ (GMV, Revenue, AOV = GMV / số giao dịch, ARPU, take rate).

**Vì sao star schema:** Power BI chạy tốt nhất với fact + dim, measure tính bằng DAX → các trang dashboard dùng chung một nguồn số, hết cảnh lệch số như hiện tại (13.462 vs 13.389 user).

**Done khi:** `dbt build` chạy xanh; Power BI chỉ đọc từ `fct_` / `dim_`.

---

## Phase 4 – CI/CD (≈ 2–3 ngày)

GitHub Actions chạy mỗi lần push / pull request:
- [ ] `ruff` (lint + format), `pre-commit`.
- [ ] `pytest` trên dữ liệu giả.
- [ ] `dbt build` trên DuckDB với dữ liệu giả.
- [ ] (Tuỳ chọn) publish `dbt docs` lên GitHub Pages.

**Done khi:** có badge CI xanh trên README; PR có lỗi bị chặn.

---

## Phase 5 – Lớp BI (≈ 1 tuần)

- [ ] Kết nối lại `.pbix` vào star schema, viết lại measure:
  - Active Users = `DISTINCTCOUNT(user_id)` (không cộng dồn theo tháng).
  - AOV = GMV / số giao dịch (không lấy trung bình của AOV từng tháng).
  - Sắp tháng theo số tháng (*Sort by column*).
- [ ] Thêm trang **Top-up for others (Mua hộ)** và **Cashback what-if**: hai insight mạnh nhất hiện chưa có trên dashboard.
- [ ] Ghi chú cảnh báo "~1 giao dịch/user" ngay trên các visual về retention / churn (hoặc bỏ hẳn).
- [ ] Vì `.pbix` không xem được trên GitHub: export PDF mỗi lần cập nhật, hoặc làm thêm bản **Streamlit** nhẹ đọc từ DuckDB để có link demo public.
- [ ] Tự động chụp lại ảnh dashboard sau mỗi lần refresh để README không bị lệch số.

---

## Phase 6 – Vận hành & mở rộng (khi có dữ liệu thật / định kỳ)

- [ ] **Incremental load:** chỉ xử lý giao dịch mới (dbt incremental model theo `Date`).
- [ ] **Orchestration:** lịch chạy hằng ngày bằng Dagster / Airflow / GitHub Actions cron.
- [ ] **Monitoring:** cảnh báo khi volume ngày lệch bất thường, khi có `Merchant_id` mới, khi test dữ liệu fail.
- [ ] **Dữ liệu đầy đủ hơn:** xin lịch sử giao dịch đầy đủ theo user, khi đó mới phân tích được retention / churn / RFM thật.
- [ ] Bảo mật: `user_id` là dữ liệu cá nhân → hash trước khi đưa lên BI/public.

---

## Thứ tự ưu tiên đề xuất

| Tuần | Việc | Kết quả nhìn thấy được |
|---|---|---|
| 1 | Phase 0 + bắt đầu Phase 1 | `make run` chạy end-to-end |
| 2 | Xong Phase 1 + Phase 2 | Test bắt được các lỗi đã từng gặp |
| 3–4 | Phase 3 (dbt + DuckDB) | Star schema, dbt docs, lineage |
| 5 | Phase 4 (CI) + Phase 5 (BI) | Badge CI xanh, dashboard số đúng, link demo |
| Sau đó | Phase 6 | Khi có dữ liệu thật / muốn chạy định kỳ |

Nếu thời gian ít: làm **Phase 0 → 2 → 4** trước. Đây là phần nhà tuyển dụng nhìn vào để phân biệt "notebook phân tích" với "pipeline có kỷ luật kỹ thuật". Phase 3 (dbt) là bước nâng cấp lên hướng Analytics Engineer.
