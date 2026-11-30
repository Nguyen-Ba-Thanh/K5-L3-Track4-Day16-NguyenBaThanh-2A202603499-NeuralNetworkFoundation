# Báo cáo Day 16 · Track 4

**Mã số** 2A202603499 · **Seed** 249679551 · **Seed offset của bản nộp** 0

## 0. Kết quả

Bản final đạt **93,39% validation**, macro-F1 **90,73%**. Có **28 lượt** trong runs.csv, gồm final. Dự đoán của final là 93,4%. Đã sinh 12.630 dự đoán từ checkpoint final trên tập test không nhãn. Test accuracy sẽ do coach chấm.

## 1. Chẩn đoán A

- Loss bước 0 là 3,77, gần ln(43) = 3,76, mốc cross-entropy khi xác suất cho 43 lớp gần đồng đều. Phép kiểm giảm nghi ngờ về mất ổn định ngay lúc khởi tạo hoặc lỗi lớn ở thang loss. Lỗi ánh xạ nhãn vẫn có thể tồn tại với loss gần mốc này.
- Trên cùng 16 ảnh sau 200 bước, loss là 1,5753 với đặc trưng gốc và 0,0141 khi chuẩn hoá. Mạng có thể ghi nhớ một batch sau chuẩn hoá, giảm nghi ngờ pipeline cập nhật trọng số bị hỏng hoàn toàn. Phép kiểm batch nhỏ đo khả năng tối ưu, còn khả năng tổng quát hoá phải xem validation.
- Mean từng cột HOG nằm trong 0,019–0,318, std trong 0,047–0,205. Với màu, các khoảng lần lượt là 0,267–0,390 và 0,186–0,275. Trừ mean và chia std tính trên train giúp các cột có thang đo tương đương.
- B chỉ bật chuẩn hoá. Train accuracy tăng 51,77 → 97,60%, validation tăng 45,01 → 88,19%, tương ứng +43,18 điểm %. A còn giảm loss cuối lượt nên bằng chứng phù hợp với tối ưu chậm trong ngân sách 10 epoch.

## 2. Thí nghiệm

| Mã | Mốc | Thay đổi | Dự đoán % | Val % | Hiện tượng và bằng chứng |
|---|---|---|---:|---:|---|
| A | — | Khởi điểm | 46,0 | 45,01 | Học chậm, train 51,77% |
| B | A | Chuẩn hoá | 89,0 | 88,19 | Loss giảm nhanh hơn A |
| C | B | Momentum 0,9 | 91,0 | 90,83 | Hội tụ nhanh, val loss nhích lên cuối lượt |
| D-1e-4 | C | LR 0,0001 | 53,0 | 51,58 | Bước nhỏ, train chỉ 60,13% |
| D-3e-3 | C | LR 0,003 | 90,5 | 90,59 | Ổn, val gần C |
| D-0.5 | C | LR 0,5 | 5,0 | 2,33 | Phân kỳ, 2,33% là giá trị dự phòng của labkit |
| E | C | AdamW | 88,0 | 85,71 | Train 99,03%, khoảng cách train–val rộng |
| E-lr | E | LR 0,001 | 91,5 | 91,40 | Giảm LR đi kèm val tốt hơn |
| F | C | Batch 512 | 89,5 | 90,57 | Ít cập nhật mỗi epoch, val gần C |
| F-lr | F | LR 0,04 | 91,0 | 90,65 | Chênh +0,08 điểm %, cần thêm seed |
| G | C | Hidden 512, 256 | 91,5 | 90,93 | Val gần C |
| H | G | 35 epoch | 91,5 | 91,29 | Train 100%, val tăng nhẹ |
| M-relu | C | Sáu lớp ẩn, mỗi lớp 256 | 81,0 | 84,78 | Train 99,53%, tổng quát kém hơn C |
| M-sig | M-relu | Sigmoid | 5,5 | 4,65 | Gradient lớp đầu/cuối chỉ 5,94 × 10⁻⁵ |
| M-tanh | M-relu | Tanh | 85,0 | 86,38 | Train 100%, val hơn ReLU ở phép so này |
| I | H | Dropout 0,4 | 92,3 | 92,45 | Val tăng 1,16 điểm % |
| J | I | Weight decay 0,0005 | 92,5 | 92,53 | Val gần I |
| K | J | Cosine scheduler | 92,8 | 92,61 | Val gần J |
| L-noise | K | Nhiễu đầu vào 0,05 | 93,0 | 92,22 | Val giảm |
| L-smooth | L-noise | Label smoothing 0,05 | 93,1 | 91,96 | Val giảm tiếp |
| X1-arch | E-lr | Hidden 512, 256 | 92,0 | 89,82 | Train 99,87%, val giảm |
| X2-drop | X1-arch | Dropout 0,4 | 92,6 | 89,51 | Val giảm trong ngân sách 10 epoch |
| X3-wd | X2-drop | Weight decay 0,01 | 92,8 | 91,11 | Val tăng 1,60 điểm % |
| X4-ep | X3-wd | 35 epoch | 93,2 | 90,75 | Thêm epoch, val cuối giảm |
| X5-cos | X4-ep | Cosine scheduler | 93,5 | 93,00 | Giảm LR dần, val tăng 2,25 điểm % |
| X6-smooth | X5-cos | Label smoothing 0,05 | 93,6 | 93,39 | Val tăng 0,39 điểm % |
| X7-noise | X6-smooth | Nhiễu đầu vào 0,05 | 93,7 | 93,20 | Val giảm 0,19 điểm % |
| final | X6-smooth | Lặp lại để xuất checkpoint | 93,4 | 93,39 | Cùng seed, kết quả khớp |

### Ba hình trình chiếu

1. **Đường loss A và B.** A giảm chậm; B bật chuẩn hoá làm loss giảm nhanh với cùng optimizer và LR.
2. **Gradient D-0.5.** LR quá lớn làm lượt chạy phân kỳ; đối chiếu C để thấy giảm LR phục hồi quá trình học.
3. **Gradient M-sig và M-relu.** Gradient ở đầu mạng sigmoid suy yếu qua nhiều lớp; đổi activation về ReLU giúp khôi phục khả năng học trong so sánh này.

## 3. Cấu hình cuối

MLP 1812 → 512 → 256 → 43, ReLU để học ranh giới phi tuyến và dropout 0,4 để giảm phụ thuộc giữa các neuron. Dùng chuẩn hoá vì bằng chứng A/B. AdamW với LR 0,001 theo nhánh E-lr và weight decay 0,01 theo X3-wd. Batch 128, ngân sách 35 epoch và cosine giảm LR theo thời gian. Số epoch là một phần của cấu hình được kiểm tra cùng cosine; phép X4-ep riêng lẻ giảm val. Label smoothing 0,05 cho mục tiêu bớt cứng và tăng val trong nhánh này. Giữ input noise bằng 0 theo so sánh X6/X7. Trường momentum 0,9 được giữ trong cấu hình nhưng không được AdamW sử dụng.

Ba lượt tốt nhất trước khi lặp final là X6-smooth (93,39%), X7-noise (93,20%) và X5-cos (93,00%). Ba lượt thấp nhất là D-0.5 (2,33%, phân kỳ), M-sig (4,65%) và A (45,01%).

## 4. Điều còn chưa chắc

Khoảng cách giữa các lượt dẫn đầu nhỏ và có thể đổi thứ hạng theo seed. Validation đã dùng nhiều lần để chọn mô hình, nên cần test độc lập để đo khả năng tổng quát. Accuracy gộp che khuất lớp yếu: lớp 40 (vòng xuyến) có recall 0, còn STOP đạt F1 = 1,00. Cần xem số mẫu và cặp nhầm trước khi kết luận nguyên nhân. Với label smoothing, loss train dùng mục tiêu mềm còn loss validation dùng nhãn gốc, nên độ chênh hai loss cần đọc cùng accuracy.

## 5. Nếu có thêm 30 phút

So sánh riêng label smoothing 0 và 0,05 với cùng seed trên từng cặp, giữ các núm còn lại như nhánh X5-cos/X6-smooth. Giả thuyết mức 0,05 cho mức tăng nhỏ hoặc gần hoà. Xem thêm macro-F1 và recall lớp 40 để biết mức tăng accuracy có đi kèm cải thiện ở lớp yếu hay không.
