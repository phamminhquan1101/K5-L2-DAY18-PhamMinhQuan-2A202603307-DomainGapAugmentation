# Báo cáo Day 18

Mã số: 2A202603307
Link fork GitHub: https://github.com/phamminhquan1101/K5-L2-DAY18-PhamMinhQuan-2A202603307-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4

## 1. Dữ liệu và rà nhãn

Sau khi rà, tập test_real (24 ảnh) giữ lại 143 box gồm 110 car và 33 person. Tập real_train (30 ảnh) giữ lại 150 box gồm 138 car và 12 person. Nhãn gốc do YOLO26x gán sẵn hay bỏ sót xe ở xa hoặc bị che một phần, đồng thời gán nhầm người đang ngồi trên xe máy thành person. Trường hợp khó quyết định là ảnh r011.jpg: có một người đứng sát đuôi xe, phần dưới bị xe che, khó xác định đây là person đứng hay chỉ là phần thân xe. Ảnh r013.jpg chỉ có hai xe ở xa, nhãn gốc bỏ sót cả hai và phải vẽ thêm thủ công. Nhìn chung nhãn gốc thiên về bỏ sót hơn là gán thừa.

## 2. Baseline và domain gap

Model train trên ảnh mô phỏng (synth_only) đạt AP50 95.5 trên ảnh mô phỏng nhưng chỉ 33.2 trên ảnh thật, cho thấy model học tốt đặc trưng synthetic nhưng không khái quát hóa được sang ảnh thật. Domain gap chủ yếu đến từ màu sắc và kết cấu bề mặt: ảnh CARLA có ánh sáng đều và bóng cứng, trong khi ảnh thật có nhiều chi tiết nhiễu và màu sắc biến đổi theo thời tiết. Ảnh r012.jpg là ví dụ điển hình: synth_only bỏ sót hoàn toàn hai xe ở góc trên do màu xe trùng với nền đường trong ảnh thật.

Domain gap (điểm AP50): 62.3

| Baseline   | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
| ---------- | ---------: | --------------------: | -----------------------: | ---------: |
| real_only  |       51.2 |                  61.5 |                     41.0 |       85.2 |
| synth_only |       33.2 |                  37.7 |                     28.7 |       95.5 |

## 3. Quá trình thử nghiệm

**thu1** (giả thuyết: thêm 200 ảnh synthetic giúp model thấy nhiều góc độ hơn, AP50 thật sẽ tăng): Trộn 30 ảnh thật với 200 ảnh CARLA, không dùng augmentation. Kết quả AP50 thật tăng từ 51.2 lên 62.2, tức tăng 11 điểm. Kiểm ảnh thu1_batch.jpg cho thấy box vẫn bám sát vật thể, không bị méo. Quyết định: thử giảm số synthetic xuống 100 để xem liệu số lượng hay chất lượng dữ liệu mới là yếu tố quyết định.

**thu2** (giả thuyết: 100 ảnh synthetic đủ để cải thiện mà không làm loãng phân phối ảnh thật): Giảm synth.count từ 200 xuống 100, giữ nguyên mọi thứ khác. AP50 thật đạt 62.8, cao hơn thu1 một chút. Kết quả cho thấy 100 ảnh đã đủ hiệu quả, tăng thêm không giúp nhiều. Quyết định: giữ 100 synthetic, thêm fliplr để kiểm tra tác động augmentation đơn giản.

**thu3** (giả thuyết: lật ngang giúp model học phát hiện xe từ cả hai phía, kỳ vọng person tăng vì tư thế đa dạng hơn): Thêm augment.fliplr=0.5 vào cấu hình thu2. AP50 thật đạt 60.3, thấp hơn thu2 khoảng 2.5 điểm. Kiểm thu3_batch.jpg thấy box sau lật vẫn đúng. Fliplr không giúp trong trường hợp này, có thể do xe ở Việt Nam đi bên phải nên hướng xe trong ảnh thật ít đa dạng hơn kỳ vọng. Quyết định: thử augmentation nâng cao với style FDA để thu hẹp khoảng cách màu sắc.

**thu4** (giả thuyết: style transfer FDA làm cho ảnh synthetic trông giống ảnh thật hơn về màu sắc, giúp giảm domain gap và tăng AP50 thật): Dùng real=2, 150 ảnh synthetic, fliplr 0.5, HSV augmentation, và offline style=fda trên ảnh synthetic. Kết quả AP50 thật đạt 60.1, không vượt qua thu2. Kiểm thu4_augmented.jpg thấy ảnh synthetic sau FDA có màu sắc gần với ảnh thật hơn rõ rệt, nhưng AP50 không cải thiện thêm. Có thể do số lượng ảnh tăng lên (150 synthetic × 2 lần lặp thật) làm tỉ lệ ảnh thật giảm tương đối.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật |  car | person | Recall | Precision | AP50 synth |
| ------------ | --------------- | -----: | ----: | -----: | ---------: | ---: | -----: | -----: | --------: | ---------: |
| real_only    | 30+0+0          |    400 |   480 |     10 |       51.2 | 61.5 |   41.0 |   50.3 |      78.3 |       85.2 |
| synth_only   | 0+448+0         |    400 |   480 |     10 |       33.2 | 37.7 |   28.7 |   24.5 |      83.3 |       95.5 |
| thu2         | 30+100+0        |    400 |   480 |     10 |       62.8 | 66.7 |   58.8 |   53.1 |      80.9 |       99.8 |
| thu1         | 30+200+0        |    400 |   480 |     10 |       62.2 | 68.6 |   55.8 |   51.7 |      86.0 |       99.8 |
| thu3         | 30+100+0        |    400 |   480 |     10 |       60.3 | 64.8 |   55.9 |   50.3 |      82.8 |       99.2 |
| thu4         | 60+150+150      |    400 |   480 |     10 |       60.1 | 69.0 |   51.3 |   56.6 |      81.8 |      100.0 |

Cấu hình đã chọn là **thu2**: trộn 30 ảnh thật với 100 ảnh synthetic, không dùng augmentation bổ sung. Thu2 đạt AP50 thật 62.8, cao nhất trong tất cả các lượt, cải thiện 11.6 điểm so với real_only (51.2). Kết quả cho thấy việc bổ sung dữ liệu synthetic đa dạng hóa phân phối đầu vào hiệu quả hơn các kỹ thuật augmentation phức tạp hơn trong bài lab này. Giới hạn của kết luận: tất cả các lượt đều dùng chung 24 ảnh thật làm tập so cấu hình, nên điểm AP50 có thể phản ánh việc một vài cấu hình tình cờ phù hợp hơn với phân phối cụ thể của 24 ảnh đó thay vì thực sự tổng quát hóa tốt hơn.
