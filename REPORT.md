# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (ghi trong `results/round3/metrics.json`).
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh; car 78 box, truck 11 box, pedestrian 10 box.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: dùng danh sách 20 ảnh khác nhau trong `selections/round0.txt`, do lệnh `init` tạo; danh sách này làm tập khởi đầu để train vòng 0.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): N/A — không ghi nhận quy ước nào ngoài `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.673 | 0.776 | 0.768 | 0.772 | 0.854 | 0.425 | 0.741 |
| round0 | 20 | 0.527 | 0.794 | 0.778 | 0.786 | 0.876 | 0.241 | 0.463 |
| round1 | 35 | 0.589 | 0.788 | 0.788 | 0.788 | 0.888 | 0.172 | 0.706 |
| round2 | 50 | 0.593 | 0.768 | 0.768 | 0.768 | 0.872 | 0.150 | 0.758 |
| round3 | 65 | 0.623 | 0.802 | 0.818 | 0.810 | 0.902 | 0.258 | 0.708 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 45 / 17 / 3 / 4 / 10 | d19_053.jpg; do model xếp ảnh này vào nhóm bất định để chọn cho vòng 1. |
| round2 | 15 / 15 | 34 / 1 / 0 / 5 / 2 | d19_012.jpg; do model xếp ảnh này vào nhóm bất định để chọn cho vòng 2. |
| round3 | 15 / 15 | 25 / 4 / 0 / 0 / 0 | d19_008.jpg; do model xếp ảnh này vào nhóm bất định để chọn cho vòng 3. |

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp nếu có): baseline mAP50 0.673, round3 0.623 (-0.050). Round3 AP50: car 0.902 (+0.049), truck 0.258 (-0.166), pedestrian 0.708 (-0.033). Thêm nhãn giúp car tốt hơn, nhưng chưa cải thiện tổng thể và truck vẫn yếu.
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? Car cải thiện nhiều nhất: AP50 tăng từ 0.854 lên 0.902. Truck kém nhất: round3 chỉ 0.258 so với baseline 0.425; test có 11 box truck nên mẫu lớp nhỏ, kết quả dễ dao động.
- **Lỗi theo ID ảnh** (một ví dụ bỏ sót và một ví dụ nhận nhầm nếu có, kèm giả thuyết cho từng lỗi): N/A — metrics xác nhận round3 còn 18 FN và 20 FP tổng cộng, nhưng chưa đối chiếu prediction với nhãn test theo từng ảnh để xác nhận ID và giả thuyết.
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? Model chọn theo độ bất định và lọc ảnh gần trùng/cùng đoạn ghi; vòng 0 dùng 20 ảnh khởi đầu. Tập ảnh model chọn ở các vòng sau khác danh sách `selections/round0.txt`.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? Bộ test nhỏ, chỉ 99 box (car 78, truck 11, pedestrian 10), nên chưa đại diện mọi tình huống; chênh lệch giữa các vòng có thể do mẫu test và không chứng minh model tổng quát tốt hơn.
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? Dừng sau round3, đã train và đo đủ ba vòng active learning. Nếu có thêm hai giờ, kiểm tra các FN/FP theo ID, bổ sung nhãn có mục tiêu cho truck và pedestrian, rồi đánh giá lại trên cùng bộ test cố định.
