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

Domain gap (điểm AP50): …

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | … | … | … | … |
| synth_only | … | … | … | … |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…
