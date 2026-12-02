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

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…
