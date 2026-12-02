# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202604035
Link fork GitHub: https://github.com/HoaNguyen1903/K5-L2B-Lab-Day18-NguyenHuyThienHoa-2A202604035-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab (T4 GPU)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Kết quả chạy `python scripts/lab.py labels`:
- Tập `test_real` (24 ảnh): 103 `car`, 23 `person` · so với nhãn gán sẵn: giữ nguyên 120, chỉnh 5, thêm 1, xóa 18.
- Tập `real_train` (30 ảnh): 136 `car`, 12 `person` · so với nhãn gán sẵn: giữ nguyên 143, chỉnh 3, thêm 2, xóa 31.

Lỗi gán nhãn phổ biến ở bộ prelabel từ YOLO26x là gán nhầm người đang đi xe máy/xe đạp thành `person` hoặc giữ các vật thể quá nhỏ, bị che khuất nặng (ví dụ ở ảnh `r011.jpg` phải xóa bớt 3 box từ 10 xuống 7, ở `r047.jpg` xóa 2 box từ 7 xuống 5). Trường hợp khó quyết định nhất là các xe hoặc người ở xa gần ngưỡng kích thước 12×12 pixel và các box bị che một phần cần co sát phần nhìn thấy (như ở `r020.jpg`).

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 64.7

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 41.8 | 60.1 | 23.4 | 83.2 |
| synth_only | 30.8 | 39.8 | 21.9 | 95.5 |

`synth_only` đạt 95.5 AP50 trên ảnh mô phỏng nhưng chỉ đạt 30.8 AP50 trên ảnh thật (chênh lệch 64.7 điểm). Trong `results/synth_only_misses.jpg`, ở ảnh `r028.jpg` model bỏ sót hàng loạt xe đỗ và người đi bộ trong vùng bóng râm dưới hàng cây, thậm chí bỏ sót cả xe SUV trắng lớn ở sát góc phải; ở `r020.jpg` model cũng bỏ sót các xe ở xa hai bên ngã tư. Nguyên nhân là do khác biệt miền dữ liệu: ảnh mô phỏng CARLA có bề mặt CG mượt, ánh sáng đồng đều hoặc tối/sương mù nhân tạo và thường chỉ có 1–2 vật thể tách biệt, trong khi ảnh thật có độ tương phản nắng–bóng râm gắt, phản chiếu kính lái và nhiều xe đỗ san sát đa dạng kiểu dáng.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

- **Lượt 1 (`thu1`)**: Giả thuyết là trộn thêm 200 ảnh mô phỏng với 30 ảnh thật (`real=1`, `synth.count=200`, 400 bước, `imgsz=480`) sẽ giúp tăng đặc biệt lớp `person` vốn rất ít ở tập train thật. Kết quả AP50 thật tăng mạnh từ 41.8 lên **53.1** (`car` 66.6, `person` 39.6). Quyết định giữ hướng trộn synthetic và thử giảm số lượng xuống 100 để kiểm tra tỉ lệ tối ưu.
- **Lượt 2 (`thu2`)**: Giả thuyết là giảm `synth.count` từ 200 xuống 100 sẽ giảm nguy cơ ảnh mô phỏng lấn át phân bố ảnh thật. Kết quả AP50 giảm từ 53.1 xuống **47.9** (`car` 64.4, `person` 31.4), cho thấy với `real=1`, 100 ảnh mô phỏng chưa đủ bù thiếu hụt mẫu `person`. Quyết định dùng `thu2` làm mốc sạch để đo riêng tác động của augmentation đơn giản.
- **Lượt 3 (`thu3`)**: Giả thuyết là bật lật ngang `fliplr=0.5` (augmentation đơn giản riêng) giúp tăng gấp đôi biến thiên hướng nhìn mà không làm sai nhãn. Kết quả AP50 nhích nhẹ từ 47.9 lên **48.2** (`car` tăng 64.4 → 66.8, Precision tăng 68.8 → 75.0). Quyết định giữ `fliplr=0.5` và mở rộng thêm biến đổi màu và hình học.
- **Lượt 4 (`thu4`)**: Giả thuyết là tăng lặp ảnh thật lên `real=2` (60 lượt), tăng `iterations=600` và bật thêm `hsv_h=0.015, hsv_s=0.4, hsv_v=0.4, scale=0.3, translate=0.1` sẽ giúp model thích nghi tốt hơn với ánh sáng và kích thước khác nhau. Kết quả AP50 đạt **48.0** (`car` 67.0, Recall tăng lên 57.9), chưa vượt `thu3` do thiếu ghép cảnh đa tỉ lệ. Quyết định bổ sung augmentation nâng cao.
- **Lượt 5 (`thu5`)**: Giả thuyết là bật thêm `mosaic=0.8` và `mixup=0.1` (augmentation nâng cao) trên nền `thu4` sẽ tạo nhiều cảnh có vật thể nhỏ và che khuất hơn. Kiểm tra `results/thu5_batch.jpg` cho thấy ảnh ghép mosaic giữ đúng tọa độ box `car`/`person` quanh các góc cắt. Kết quả AP50 tăng lên **50.1** (`person` tăng 28.9 → 33.2). Quyết định kết hợp thêm lọc điều kiện và domain adaptation offline.
- **Lượt 6 (`thu6`)**: Áp dụng lọc điều kiện `fog=0` (chỉ lấy **120** ảnh mô phỏng không sương mù trong tổng số 336 ảnh thỏa điều kiện), tăng `real=3` (90 lượt), dùng offline augmentation (`copies=1`, `apply_to="synth"`, `style="fda"`, `paste_car=3`, `paste_person=2`, `brightness=0.2`, `contrast=0.2`), giữ `mosaic=0.8` và các phép đơn giản, đồng thời tăng `imgsz=640`, `iterations=800`. Quan sát `results/thu6_augmented.jpg` thấy FDA kéo tông màu ảnh synth gần với ảnh thật và các xe/người dán thêm nằm đúng phối cảnh đường (một số ảnh đêm có quầng sáng hơi gắt nhưng vật thể vẫn rõ); trên `results/thu6_batch.jpg`, box sau mosaic và lật/thu phóng vẫn khớp sát vật thể. Kết quả AP50 thật nhảy vọt lên **63.5** (`car` 75.0, `person` 52.0, Recall 68.3).

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 41.8 | 60.1 | 23.4 | 50.8 | 68.1 | 83.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.8 | 39.8 | 21.9 | 26.2 | 78.6 | 95.5 |
| thu6 | 90+120+120 | 800 | 640 | 10 | 63.5 | 75.0 | 52.0 | 68.3 | 73.5 | 99.9 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 53.1 | 66.6 | 39.6 | 53.2 | 77.0 | 99.8 |
| thu5 | 60+100+0 | 600 | 480 | 10 | 50.1 | 66.9 | 33.2 | 57.9 | 68.9 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 48.2 | 66.8 | 29.7 | 54.8 | 75.0 | 99.8 |
| thu4 | 60+100+0 | 600 | 480 | 10 | 48.0 | 67.0 | 28.9 | 57.9 | 69.5 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 47.9 | 64.4 | 31.4 | 52.4 | 68.8 | 100.0 |

Cấu hình đã chọn là **`thu6`**, đạt **63.5 AP50** trên tập `test_real`, cải thiện **+21.7 điểm AP50** so với `real_only` (41.8 → 63.5; trong đó `car` tăng +14.9 và `person` tăng +28.6). Trong `results/thu6_misses.jpg`, phần lớn xe và người ở các ảnh `r028.jpg`, `r020.jpg`, `r019.jpg` đã được phát hiện chính xác hơn hẳn so với hai baseline.

Giới hạn của bằng chứng: toàn bộ quá trình tinh chỉnh và chọn cấu hình đều so sánh lặp lại trên cùng một tập 24 ảnh `test_real`, nên mức tăng AP50 có thể chịu một phần hiệu ứng quá khớp (overfitting) vào phân bố của 24 ảnh này và ngẫu nhiên khi lấy mẫu (`seed=0`), cần kiểm chứng thêm trên tập chấm độc lập.
