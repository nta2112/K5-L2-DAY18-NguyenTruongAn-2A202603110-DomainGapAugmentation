# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2a202603110
Link fork GitHub: https://github.com/nta2112/K5-L2-Day18-NguyenTruongAn-2A202603110-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

 test_real giữ nguyên 118 box, chỉnh 3, thêm 1, xóa 22; real_train giữ nguyên 138 box, chỉnh 0, thêm 2, xóa 39. Lỗi phổ biến là gán thừa box cho vật nhỏ: r028.jpg mô hình gán 17 box nhưng sau kiểm thì còn 13 box. Trường hợp khó quyết định là trong r019.jpg: một hàng xe nối đuôi nhau, rất khó đánh box cho xe ở gần vì bị che khuất bởi xe trước.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 49.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 60.5 | 68.8 | 52.3 | 83.3 |
| synth_only | 50.1 | 59.3 | 41.0 | 100.0 |

Train chỉ trên ảnh mô phỏng đạt 100.0 AP50 trên test_synth nhưng giảm xuống 50.1 trên ảnh thật. Trong results\synth_only_misses.jpg có thể thấy một số bị bỏ sót ô tô khi nằm trong bóng râm hoặc bị che một phần hay chen giữa nhiều xe. Sự khác biệt giữa ảnh mô phỏng với ảnh thật đó là ảnh thật phản ánh chính xác nhiễu cảm biến, vật lý ánh sáng và các tình huống giao thông hỗn loạn ngoài thực tế, trong khi ảnh AI tuy tái tạo được các kịch bản hiếm gặp nhưng thường thiếu chi tiết vật lý vi mô và tạo ra khoảng cách miền khi triển khai.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

- thu1: thêm 200 ảnh synthetic vào 30 ảnh thật. AP50 thật = 66.1. Quyết định: thử giảm lượng synthetic.
- thu2: giảm synth.count còn 100. AP50 thật = 62.7. Quyết định: Vẫn giữ 100 dù thấp đi để đo augmentation.
- thu3: thêm fliplr 0.5. AP50 thật = 68.1. Lật ngang có ích, thử thêm mosaic.
- thu4: thêm mosaic 1.0. AP50 thật = 71.7. 

Trong thu4_batch.jpg, vật thể sau biến đổi vẫn nhận ra được và box bám đúng vật, mosaic làm cảnh và quy mô vật đa dạng hơn.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 60.5 | 68.8 | 52.3 | 57.4 | 81.4 | 83.3 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 50.1 | 59.3 | 41.0 | 41.8 | 92.7 | 100.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 71.7 | 73.3 | 70.0 | 66.4 | 75.7 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 68.1 | 73.4 | 62.8 | 65.6 | 74.8 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 66.1 | 72.4 | 59.7 | 59.0 | 82.8 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 62.7 | 73.8 | 51.6 | 61.5 | 79.8 | 99.8 |

Chọn cấu hình thu4: AP50 thật = 71.7, cao hơn real_only. Ảnh mô phỏng chỉ có ích khi trộn với ảnh thật và đi kèm augmentation.

Giới hạn: cả sáu lượt đều so trên cùng 24 ảnh test_real, nên cấu hình tốt nhất chỉ tốt tương đối trên bộ nhỏ này, ko thể đánh giá là tốt trên dataset khác.