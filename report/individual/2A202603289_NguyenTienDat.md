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
| `best_config.json` | 8 | 6 | 0 | 8.4 |

- **Tham số đã đổi trong `best_config.json`:** Chỉ đổi duy nhất `score_thr` từ `0.1` lên `0.5` (các tham số khác giữ nguyên; ở `score_thr = 0.5`, `min_points = 0, 5, 10` đều cho cùng chi phí `8.4` nên giữ `min_points = 0`).
- **Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):**
  ```text
  s03f32: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.9 (tốt nhất có thể 3.9)
  s04f39: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 0.3 (tốt nhất có thể 0.3)
  s05f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.2 (tốt nhất có thể 4.2)
  ```
- **Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:**
  - **Ổn định trên cả 3 frame:** Cả 3 vòng leave-one-out đều chọn cùng một ngưỡng `score_thr = 0.5` và đều đạt đúng mức tốt nhất có thể (`oracle`) trên frame giữ lại (`s03f32`: `13.4 → 3.9`, `s04f39`: `2.4 → 0.3`, `s05f33`: `9.3 → 4.2`), không có frame nào bị tăng công sửa.
  - **Lý do chọn:** Chỉ điều chỉnh 1 tham số duy nhất nên đơn giản, ít rủi ro overfit khi áp dụng sang tập B, đồng thời giảm mạnh **66.5%** tổng công sửa trên tập A (`25.1 → 8.4`).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603289/compare/s03f32.jpg)

- `scripts/pp_compare.py` báo **giảm 67%** (chính xác `66.5%`) công sửa trên tập A (từ `25.1` xuống `8.4`, giảm `16.7` điểm chi phí).
- **Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:**
  - **Đúng.** Mục 1 đã dự đoán chính xác `score_thr` là tham số giảm công sửa nhiều nhất (còn `min_points` không giảm thêm được chi phí ở mức `score_thr = 0.5`).
  - **Giải thích theo số liệu:**
    - **Xóa:** giảm mạnh từ **77 xuống 8** (-69 box thừa, tiết kiệm `20.7` điểm chi phí).
    - **Thêm:** tăng từ **2 lên 6** (+4 box sót, tăng `4.0` điểm chi phí — đúng 4 box đúng có `score` thấp `0.21–0.29` đã nhận diện trước gồm 1 `Pedestrian` ở `s03f32` và 3 `Car` ở `s05f33`).
    - **Sửa:** giữ nguyên **0 → 0**.
    - Công xóa tiết kiệm được (`-20.7`) vượt xa công thêm phát sinh (`+4.0`), kéo tổng chi phí giảm ròng `16.7` điểm (`-66.5%`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603289/frames_B.txt --config d14_2A202603289/best_config.json --gt d14_2A202603289/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 42 | 13 | 9 | 30.1 |

*(Chi phí trung bình: `2.51` điểm/frame trên 12 frame, tương đương tập A sau tune `2.80` điểm/frame và thấp hơn nhiều so với cấu hình gốc trên tập A `8.37` điểm/frame.)*

- **Loại box tốn công sửa nhất ở tập B:**
  - **Xét theo tổng chi phí tuyệt đối:** `Car` cao nhất với **14.5/30.1 điểm (48.2%)** gồm **25 xóa** (`7.5`), **3 thêm** (`3.0`) và **8 sửa** (`4.0`, chủ yếu do lệch hướng `yaw > 10°` kèm lật ngược đầu `~180°` và chỉnh kích thước/vị trí). Tuy nhiên do `Car` chiếm đa số GT (`124/142` box), chi phí bình quân trên mỗi box GT rất thấp (`0.12` điểm/box).
  - **Xét theo mức độ khó và chi phí trên mỗi đối tượng:** `Cyclist` tốn công nhất với **11.3/30.1 điểm (37.5%)** dù chỉ có **11 box GT** (`1.03` điểm/box GT), do vừa bị sót tới **6/11 box** (`6.0` điểm — cao nhất về công thêm), vừa sinh **16 box giả** (`4.8` điểm xóa) và **1 box lệch hướng `yaw`** (`0.5` điểm).
  - **Nhóm xe cỡ lớn và người đi bộ:** **100% `Truck` (1/1 ở `s01f05`) và `Bus` (1/1 ở `s01f24`)** bị bỏ sót hoàn toàn (phải vẽ tay mới, `1.0` điểm/box); `Pedestrian` sót `2/5` và thừa `1` (`2.3` điểm).
  - **Xét theo thao tác:** Công **Thêm** (`13 × 1.0 = 13.0`) và **Xóa** (`42 × 0.3 = 12.6`) gần tương đương nhau, còn **Sửa** (`9 × 0.5 = 4.5`) chủ yếu đến từ các ca lệch hướng `yaw > 10°` (nhiều trường hợp kèm xoay ngược đầu `~180°` và căn lại tâm/kích thước).

## 5. Giới hạn

- **Tập tune quá nhỏ (chỉ 3 frame) và thiếu đa dạng nhãn/lỗi:** Tập A chỉ có 3 frame (`26` box GT), không có `Truck`, rất ít `Pedestrian` (1) và `Cyclist` (2), đồng thời không xuất hiện lỗi cần sửa kích thước hay hướng (`Sửa = 0`). Khi áp dụng sang tập B (12 frame, `142` box GT), các trường hợp chưa gặp ở tập A lộ rõ (`9` box cần sửa hướng/tâm/kích thước và `13` box sót).
- **Giới hạn của mô hình pretrain KITTI đối với xe cỡ lớn (`Truck`/`Bus`):** Mô hình chỉ dự đoán 3 lớp cơ bản (`Car`, `Cyclist`, `Pedestrian`) và dựa vào rule kích thước (`truck_l_min/h_min`, `bus_l_min/h_min`) để đổi nhãn. Trên thực tế, toàn bộ `Bus` và `Truck` ở cả tập A (`s03f32`) lẫn tập B (`s01f05`, `s01f24`) đều không được phát hiện, buộc người gán nhãn phải vẽ mới 100%.
- **Dùng một ngưỡng `score_thr` chung cho tất cả các lớp:** Chỉ tăng `score_thr = 0.5` (không tách `thr_car`, `thr_cyc`, `thr_ped`) giúp giảm mạnh box thừa của `Car`, nhưng chưa xử lý tốt `Cyclist` (vừa sót 6/11 box thật vừa còn 16 box giả vượt ngưỡng `0.5`) và `Pedestrian` (sót 2/5 box thật).
- **Chi phí tính theo công thức quy ước, chưa phản ánh thời gian sửa thực tế:** Trọng số cố định (`Xóa = 0.3`, `Thêm = 1.0`, `Sửa = 0.5`) chưa phân biệt độ khó thật khi thao tác trên CVAT — ví dụ vẽ mới một box `Bus`/`Truck` hoặc căn chỉnh box cho cụm điểm thưa ở khoảng cách xa tốn nhiều thời gian hơn đáng kể so với các box gần, rõ hình dạng. Ngoài ra, hàm `needs_edit` so góc `yaw` theo `mod 180°`, nên không tính chi phí cho các box chỉ bị ngược đầu đúng `180°` dù trên CVAT người gán nhãn vẫn phải xoay lại.
