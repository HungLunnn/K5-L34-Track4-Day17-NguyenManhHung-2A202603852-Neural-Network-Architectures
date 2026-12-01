# Báo cáo Day 17 · MLP, CNN và diffusion

## 1. MLP thô so với CNN

MLP thô `raw_mlp/default` có 50.890 tham số; CNN gốc `cnn/w8-flatten` chỉ có 9.098 tham số, tức ít hơn khoảng 5,6 lần. Ở seed 0, validation accuracy lần lượt là 94.82% và 98.18%; test accuracy là 95.52% và 98.48%. Độ trễ p95 trên CPU là 0.065 ms cho MLP và 0.875 ms cho CNN. CNN dùng kernel 3×3 chung cho mọi vị trí ảnh, nhờ weight sharing chỉ một tập trọng số học được mẫu local và được áp dụng lặp lại ở khắp ảnh, giảm tham số mà vẫn giữ tính cấu trúc không gian.

## 2. Hiệu ứng xáo pixel ở seed 0

Với hoán vị cố định cho mọi ảnh, MLP thô thay đổi từ 94.82% lên 95.28% trên validation và test tăng từ 95.52% lên 95.86%. CNN gốc giảm mạnh từ 98.18% xuống 94.56% val và từ 98.48% xuống 94.92% test. Sự khác biệt này cho thấy CNN khai thác quan hệ vị trí tương đối của các pixel cạnh nhau. MLP hòa trộn toàn ảnh thành vector 784 số nên chịu ít hơn trong thí nghiệm hoán vị hiện tại, dù không giữ cấu trúc không gian bền vững như CNN.

## 3. Các thay đổi seed 0 và cấu hình chọn

| Model/config | Val acc | Val shift4 | Tham số | p95 ms | Train s |
|---|---:|---:|---:|---:|---:|
| CNN gốc `w8-flatten` | 98.18% | 61.40% | 9.098 | 0.875 | 38.7 |
| CNN augmentation `w8-flatten-aug2` | 98.02% | 90.94% | 9.098 | 0.735 | 44.9 |
| CNN BatchNorm `w8-flatten-bn` | 98.16% | 64.16% | 9.146 | 1.020 | 44.6 |
| LSTM `default` | 96.98% | 49.82% | 24.714 | 0.790 | 13.3 |

CNN gốc ở seed 0 đạt ngưỡng ban đầu 98.18%; ngưỡng val acc Bước 3 là 97.68%. Cả augmentation và BatchNorm đều vượt ngưỡng. Augmentation được chọn vì val_shift4 cao nhất, 90.94%, tăng 29.54 điểm phần trăm so với CNN gốc ở seed 0 trong khi chỉ mất 0.16 điểm val acc. Qua ba seed, CNN chọn `cnn/w8-flatten-aug2` đạt val acc **97.91% ± 0.10%**, val_shift4 **90.11% ± 0.74%** và test acc **98.50% ± 0.09%**. CNN gốc qua ba seed đạt val acc **98.09% ± 0.12%**, val_shift4 **60.33% ± 1.40%** và test acc **98.47% ± 0.10%**. LSTM là kiến trúc thay thế hợp lệ với 24.714 tham số nhưng val acc và khả năng chịu dịch đều thấp hơn CNN; cũng đáng lưu ý CNN augmentation huấn luyện chậm hơn CNN gốc khoảng 7.5 giây trung bình nhưng latency p95 tương đương hoặc tốt hơn ở kết quả seed 0.

## 4. Kết luận và rủi ro thực tế

Chọn cấu hình cuối: **`cnn/w8-flatten-aug2`**, seed 0, 1 và 2. Lý do là nó vẫn giữ val acc trong giới hạn 0.5 điểm phần trăm so với CNN gốc và có val_shift4 cao nhất rõ rệt. Trên test, trung bình ba seed của augmentation là **98.50% bình thường, 97.73% dịch 2 pixel và 91.05% dịch 4 pixel**. Rủi ro thực tế là số liệu MNIST chỉ đánh giá chữ số viết tay đã căn chỉnh tương đối sạch; dịch ngẫu nhiên chỉ mô phỏng một dạng biến đổi. Model có thể vẫn yếu với nhiễu nền, biến dạng nghiêm trọng, bút/màu khác hoặc lệch ngoài phạm vi ±2 pixel mà augmentation học.

## Bonus: diffusion

Tiny U-Net có 349.633 tham số, huấn luyện 3 epoch trên 20.000 ảnh mất 552.2 giây CPU. DDIM eta=1 tạo batch 64 ảnh trong 40.82 giây với 200 lần gọi mạng, 4.11 giây với 20 lần gọi và 1.04 giây với 5 lần gọi; thời gian trung bình mỗi lần gọi khoảng 204–209 ms. Giảm bước lấy mẫu gần như tuyến tính giảm thời gian sinh, nhưng ảnh ở 5 bước có thể kém chi tiết và ít ổn định hơn ảnh ở 20 hoặc 200 bước.