# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603320
Link fork GitHub: https://github.com/entity-solo/K5-L2B-Lab-DAY18-NguyenTheTung-2A202603320-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Kaggle, GPU CUDA (device 0)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Trên 24 ảnh `test_real` giữ 121 box, chỉnh 7, thêm 1 và xóa 15; trên 30 ảnh `real_train` giữ 138, chỉnh 5, thêm 5, xóa 34. Các sửa đổi bao gồm xóa box ở vùng nắp ca-pô đáy ảnh `r019`, `r030`, `r045` và `r061`, xóa một box người đi xe ở `r014`, và thêm box xe ở `r016`. Vùng sát mép ảnh `r014` và các vật nhỏ, chồng lấp ở `r032` khó quyết định vì độ phân giải thấp; ảnh tổng hợp trong `results/` giúp kiểm tra lại các box đã xuất.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 63.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 44.9 | 61.9 | 27.8 | 77.5 |
| synth_only | 31.9 | 37.1 | 26.6 | 95.5 |

Mô hình chỉ học ảnh mô phỏng đạt 95,5 AP50 trên test synth nhưng chỉ 31,9 trên ảnh thật, chênh lệch 63,6 điểm. Ảnh thật có ánh sáng, bóng đổ và vật bị che phức tạp hơn ảnh giả lập. Trong `results/synth_only_misses.jpg`, ảnh `r028` có nhiều xe nhỏ và vật chồng lấp bị bỏ sót; đây là một ví dụ cần xem xét bên cạnh số tổng hợp.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Các lượt dùng 400 bước, ảnh 480 và freeze 10. `thu1` trộn 30 ảnh thật với 200 synthetic, đạt 52,2 AP50; `thu2` giảm còn 100 synthetic, đạt 48,0. Kết quả gợi ý thử tiếp mức 200. `thu3` thêm lật ngang 0,5 đạt 53,2; `thu4` thêm mosaic đạt 53,1, gần như không cải thiện so với chỉ lật. `thu5` dán vật từ simulator vào hai bản sao của mỗi ảnh thật, thêm 60 ảnh, đạt 51,3. `thu6` giữ 200 synthetic nhưng lọc `night=0`, dùng lật ngang và đạt 54,2; `thu7` thêm mosaic vào bộ lọc này đạt 51,6. Không có bộ lọc thời tiết khác được đặt trong các lượt này. Có thể xem ảnh và box sau biến đổi tại `results/thu5_augmented.jpg` và các ảnh `*_batch.jpg`; các kết quả là một lần chạy cùng seed, không chứng minh tác động nhân quả ổn định.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 44.9 | 61.9 | 27.8 | 52.7 | 73.9 | 77.5 |
| synth_only | 0+448+0 | 31.9 | 37.1 | 26.6 | 25.6 | 78.6 | 95.5 |
| thu6 | 30+200+0 | 54.2 | 70.7 | 37.6 | 53.5 | 79.3 | 99.5 |
| thu3 | 30+200+0 | 53.2 | 65.4 | 41.1 | 54.3 | 73.7 | 99.8 |
| thu4 | 30+200+0 | 53.1 | 67.5 | 38.7 | 50.4 | 74.7 | 99.5 |
| thu1 | 30+200+0 | 52.2 | 66.0 | 38.4 | 51.2 | 83.5 | 99.8 |
| thu7 | 30+200+0 | 51.6 | 67.0 | 36.3 | 51.9 | 77.0 | 99.8 |
| thu5 | 30+200+60 | 51.3 | 65.8 | 36.9 | 55.0 | 71.0 | 99.8 |
| thu2 | 30+100+0 | 48.0 | 66.0 | 30.1 | 51.9 | 73.6 | 100.0 |

Chọn `thu6` theo AP50 trên 24 ảnh thật: 54,2 so với 44,9 của `real_only`, tăng 9,3 điểm. Tuy nhiên cùng 24 ảnh được dùng để chọn cấu hình và báo cáo nên kết quả có thể lạc quan, đặc biệt với số ảnh và số đối tượng ít. Cần đánh giá trên tập độc lập lớn hơn hoặc nhiều seed trước khi kết luận cấu hình này tổng quát tốt nhất.
