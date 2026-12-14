# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Số dùng (Khối 1, bài A · Keeply): giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · nhóm 10% dùng nặng 85.000đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 04/01/2027 | Khối 1 không có số nào suy ra được tỷ lệ kích hoạt, nên đo 2 nhóm đăng ký tuần (15/12 và 22/12), mỗi nhóm đủ 7 ngày, rồi lấy làm mốc |
| L2 | Giữ chân tuần 4 của người trả tiền | ≥ 75% | 53–74% | < 53% | NGÀNH: RevenueCat State of Subscription Apps 2026 (dữ liệu 2025), tỷ lệ gia hạn lần 1 của gói tháng 53–75% · kiểm tra 14/12/2026 | Người không còn dùng ở tuần 4 gần như không gia hạn, nên tỷ lệ còn dùng tuần 4 là trần của tỷ lệ gia hạn lần 1: dưới 53% (cận dưới ngành) thì gia hạn chắc chắn thấp hơn mọi mức ngành, đạt 75% (cận trên) mới đủ chỗ cho churn xanh ở G1 |
| O1 | Chuyển đổi miễn phí → trả tiền | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 27/01/2027 | Không dùng số ngành freemium 2,1% của RevenueCat vì mẫu số của họ là lượt cài, còn O1 chỉ tính người đã chạm giới hạn 3 cuộc họp; Khối 1 cũng không suy ngược được, nên đo 2 nhóm (tuần 15/12 và 22/12) đi hết 30 ngày |
| O2 | Chi phí AI mỗi người trả tiền (đo tuần) | ≤ 29.000đ | 29.001–51.800đ | > 51.800đ | TỰ TÍNH: xem phép tính O2 | Xanh là mức chi phí AI cao nhất còn giữ được hoàn vốn ≤ 6 tháng; đỏ là mức mà hoàn vốn vượt 8,9 tháng, tức LTV/CAC < 2 ngay cả khi churn đạt xanh |
| O3 | CAC mỗi người trả tiền | ≤ 426.000đ | 426.001–631.900đ | > 631.900đ | TỰ TÍNH: xem phép tính O3 | Với lãi gộp 71.000đ/tháng, CAC cao nhất còn hoàn vốn ≤ 6 tháng là 426.000đ; quá 631.900đ thì hoàn vốn > 8,9 tháng và LTV/CAC < 2 |
| G1 | Tỷ lệ rời bỏ hằng tháng của người trả tiền | ≤ 5,6% | 5,7–8,4% | > 8,4% | TỰ TÍNH: xem phép tính G1 · NGÀNH đối chiếu: RevenueCat State of Subscription Apps 2026, giữ chân 12 tháng của gói tháng trung vị 8% · kiểm tra 14/12/2026 | Churn ≤ 5,6% là mức cao nhất còn giữ LTV/CAC ≥ 3; trên 8,4% thì LTV/CAC < 2; trung vị ngành chỉ tương đương churn ≈ 19%/tháng nên không lấy làm đích, chỉ cho thấy mức xanh của Keeply rất khó đạt |
| G2 | Thời gian hoàn vốn CAC (tháng) | ≤ 6,0 tháng | 6,1–8,9 tháng | > 8,9 tháng | TỰ TÍNH: xem phép tính G2 | Xanh là đúng mục tiêu công ty; đỏ là mức mà dù churn đạt xanh (thời gian sống 17,75 tháng), LTV/CAC vẫn rơi xuống dưới 2 |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### G1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- Muốn LTV/CAC ≥ 3: LTV ≥ 3 × 420.000 = 1.260.000đ
- Thời gian sống tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Churn tối đa (xanh) = 1 ÷ 17,75 ≈ 5,63% → **xanh ≤ 5,6%**
- Mốc đỏ, LTV/CAC = 2: LTV = 2 × 420.000 = 840.000đ → thời gian sống = 840.000 ÷ 71.000 ≈ 11,83 tháng → churn = 1 ÷ 11,83 ≈ 8,45% → **đỏ > 8,4%**
- LTV tính trên lãi gộp (đã trừ chi phí AI), không tính trên doanh thu 99.000đ.
- Đối chiếu NGÀNH: giữ chân 12 tháng trung vị 8% → churn bình quân mỗi tháng = 1 − 0,08^(1/12) ≈ 1 − 0,810 ≈ 19%. Mức xanh 5,6% chặt hơn trung vị ngành hơn 3 lần: đây là mức kinh tế đơn vị đòi hỏi, không phải mức ngành đang đạt.

### G2

- Hoàn vốn CAC hiện tại theo Khối 1 = 420.000 ÷ 71.000 ≈ 5,92 tháng (sát mục tiêu 6 tháng)
- Xanh = mục tiêu công ty: **≤ 6,0 tháng**
- LTV/CAC = thời gian sống ÷ thời gian hoàn vốn (vì LTV = lãi gộp × thời gian sống, CAC = lãi gộp × thời gian hoàn vốn)
- Với churn ở mức xanh, thời gian sống ≈ 17,75 tháng → LTV/CAC < 2 khi hoàn vốn > 17,75 ÷ 2 ≈ 8,87 tháng → **đỏ > 8,9 tháng**

### O2

- Muốn hoàn vốn ≤ 6 tháng: lãi gộp mỗi tháng ≥ 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ → **xanh ≤ 29.000đ** (Khối 1 đang ở 28.000đ, chỉ còn 1.000đ đệm)
- Mốc đỏ theo G2 (hoàn vốn 8,9 tháng): lãi gộp tối thiểu = 420.000 ÷ 8,9 ≈ 47.191đ → chi phí AI = 99.000 − 47.191 ≈ 51.809đ → **đỏ > 51.800đ**
- Kiểm chéo: 90% người còn lại tốn (28.000 − 10% × 85.000) ÷ 90% = 19.500 ÷ 0,9 ≈ 21.667đ. Nếu nhóm dùng nặng lên 20% thì trung bình ≈ 80% × 21.667 + 20% × 85.000 ≈ 17.333 + 17.000 ≈ 34.300đ → đã sang vàng. Chỉ số này bật trước khi lãi gộp tháng chốt sổ.

### O3

- Lãi gộp mỗi người trả tiền = 71.000đ/tháng (xem G1)
- CAC tối đa để hoàn vốn ≤ 6 tháng = 71.000 × 6 = 426.000đ → **xanh ≤ 426.000đ** (Khối 1 đang 420.000đ)
- CAC tối đa trước khi hoàn vốn vượt 8,9 tháng = 71.000 × 8,9 = 631.900đ → **đỏ > 631.900đ**
