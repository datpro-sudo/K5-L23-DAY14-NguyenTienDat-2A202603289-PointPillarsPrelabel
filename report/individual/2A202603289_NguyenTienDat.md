# Báo cáo Day 14 — Nguyễn Tiến Đạt — 2A202603289

- Mã học viên dùng với `--student`: `2A202603289`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- **Tham số tôi nghĩ giảm công sửa nhiều nhất:** `score_thr` (cấu hình gốc đang đặt rất thấp ở mức `0.1`, chưa tách ngưỡng riêng theo lớp).
- **Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):**
  - **Box thừa áp đảo hoàn toàn:** Trên cả 3 frame tập A có **77/101 box thừa** phải xóa (`s03f32` thừa 38, `s04f39` thừa 8, `s05f33` thừa 31), chiếm **23.1/25.1 (~92%)** tổng chi phí gốc; trong khi chỉ sót **2 box** (1 Bus, 1 Cyclist ở `s03f32`) và **0 box cần sửa**.
  - **Phân tách `score` giữa box đúng và box thừa rất rõ:** Có tới **69/77 box thừa (~90%)** nằm ở vùng điểm thấp `score < 0.50` (nhiều box `Cyclist` giả và nhiễu quanh vùng gần xe), ngược lại **20/24 box đúng** có `score > 0.65` (riêng `s04f39` cả 10/10 box đúng đều đạt `0.81–0.95`).
  - **Tác động kỳ vọng:** Tăng `score_thr` lên khoảng `0.50–0.75` sẽ cắt trực tiếp phần lớn công xóa (chỉ có nguy cơ đánh đổi nhẹ ở 4 box đúng có score `0.21–0.29`), hiệu quả hơn nhiều so với `min_points` vì rất nhiều box thừa vẫn chứa hàng trăm điểm nên không lọc hết được bằng số điểm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 77 | 2 | 0 | 25.1 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603289/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603289/frames_B.txt --config d14_2A202603289/best_config.json --gt d14_2A202603289/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
