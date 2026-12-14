# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 · hiện 34% ở Đợt 2, 20% ở Đợt 3 (tính trên cả đợt, xem ghi chú) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt 7 ngày | Chưa tính được: Khối 2 chỉ có biên bản ngày đầu 4.080 ÷ 12.000 = 34%, không có số 7 ngày; ngưỡng chưa có mốc | chưa có mốc | TỰ ĐO, mốc 04/01/2027 | O1, G1 | XÁM |
| BÁO SỚM | L2 | Giữ chân tuần 4 của người trả tiền | W4: Đợt 1 37% · Đợt 2 34% · Đợt 3 20%; cả 3 đợt < 53%. Khối 2 tính trên cả đợt đăng ký, chưa tách người trả tiền | Xanh ≥ 75% · Vàng 53–74% · Đỏ < 53% | NGÀNH: RevenueCat 2026 | G1 | ĐỎ |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền | Chưa tính được: Khối 2 cho 610 ÷ 12.000 ≈ 5,1% trên mọi người đăng ký, không phải trên người chạm giới hạn 3 cuộc họp; ngưỡng chưa có mốc | chưa có mốc | TỰ ĐO, mốc 27/01/2027 | G2 | XÁM |
| VẬN HÀNH | O2 | Chi phí AI mỗi người trả tiền | Chưa tính được: Khối 2 không có hoá đơn chi phí AI của tháng | Xanh ≤ 29.000đ · Vàng 29.001–51.800đ · Đỏ > 51.800đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | CAC mỗi người trả tiền | Chưa tính được: Khối 2 không có chi quảng cáo của tháng | Xanh ≤ 426.000đ · Vàng 426.001–631.900đ · Đỏ > 631.900đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Churn hằng tháng của người trả tiền | Chưa tính được: mới qua tháng đầu, chưa có kỳ gia hạn nào | Xanh ≤ 5,6% · Vàng 5,7–8,4% · Đỏ > 8,4% | TỰ TÍNH + NGÀNH | – | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | Chưa tính được: cần O2 và O3 của tháng thật (số kế hoạch Khối 1 là 420.000 ÷ 71.000 ≈ 5,9 tháng, không dùng để tô) | Xanh ≤ 6,0 tháng · Vàng 6,1–8,9 · Đỏ > 8,9 | TỰ TÍNH | – | XÁM |

Ghi chú L2: tô ĐỎ dù Khối 2 tính trên cả đợt đăng ký, vì cả 3 đợt đều dưới 53% và đường của Đợt 3 (sau chiến dịch quảng cáo lớn) chưa phẳng: 25 → 20 → 16 → 13%. Đợt mua bằng quảng cáo giữ người kém nhất. Cần tách số người trả tiền để xác nhận (xem "Chưa đo được").

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 < 53% TRONG 2 nhóm tuần liên tiếp VÀ mỗi nhóm ≥ 100 người trả tiền THÌ dừng tăng ngân sách quảng cáo, gọi 15 người ngừng dùng ở tuần 4, chuyển 1 kỹ sư sửa bước kẹt trong 2 tuần KHÔNG THÌ không đổ thêm quảng cáo, không giảm giá gói 99.000đ
2. ⏹ NẾU O2 > 51.800đ TRONG 2 tuần liên tiếp THÌ dừng mô hình đắt cho họp > 60 phút, giới hạn giờ ghi âm của gói 99.000đ, tách gói cho người dùng nặng KHÔNG THÌ không tăng giá cho mọi người trả tiền, không cắt dịch vụ giữa kỳ đã trả
3. ⏹ NẾU O3 > 631.900đ TRONG 2 lần đọc tuần liên tiếp VÀ ≥ 50 người trả tiền từ quảng cáo THÌ cắt nhóm quảng cáo có CAC > 631.900đ, đóng băng tổng ngân sách KHÔNG THÌ không tăng ngân sách, không khuyến mãi tháng đầu 0đ
4. NẾU G1 > 8,4% TRONG 2 tháng liên tiếp VÀ ≥ 200 thuê bao đầu tháng THÌ gọi 20 người huỷ, xếp 3 lý do, đóng băng tính năng mới 2 tuần KHÔNG THÌ không giảm giá 50% hàng loạt, không đổ thêm quảng cáo
5. NẾU G2 > 8,9 tháng TRONG 2 tháng chốt sổ liên tiếp THÌ tách nguyên nhân sang Luật 2 hoặc 3, giới hạn ngân sách quảng cáo ở mức người mới dự kiến × 426.000đ KHÔNG THÌ không bỏ chi phí AI khỏi lãi gộp, không gọi thêm vốn để chi tăng trưởng

- GUARDRAIL: Khi đẩy L1 hoặc O1, O2 không được vượt 29.000đ và chi phí AI người dùng miễn phí không vượt 2.500đ/người/tháng; khi cắt chi phí AI theo Luật 2, L2 không được rơi dưới 53%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì L2 ở Đợt 2 (34%) và Đợt 3 (20%) là 2 nhóm liên tiếp dưới ngưỡng đỏ 53%, và mỗi đợt đủ lớn (12.000 đăng ký, 610 người trả tiền trong tháng, trung bình khoảng 200 người trả tiền mỗi đợt ≥ 100); chạy với điều kiện tuần này tách được số người trả tiền để xác nhận.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 | Đo được L2 tách riêng người trả tiền cho ≥ 2 nhóm tuần, mỗi nhóm ≥ 100 người, và biết bước kẹt số 1 từ ≥ 15 cuộc gọi | File bảng nhóm xuất từ bảng sự kiện + ghi chép 15 cuộc gọi | FIX: gắn sự kiện theo id tài khoản trả tiền, gọi bù cho đủ 15 người trong 2 tuần |
| Ngày 60 | L2 | L2 ≥ 53% ở 2 nhóm tuần liên tiếp sau khi sửa bước kẹt | Bảng nhóm L2 của 2 nhóm tuần đó | PIVOT: đổi đối tượng sang người họp ≥ 3 cuộc/tuần, dừng nhắm quảng cáo đại trà |
| Ngày 90 | G1 | Churn tháng thứ 3 của người trả tiền ≤ 8,4% | Báo cáo huỷ / gia hạn từ cổng thanh toán | KILL: dừng chi quảng cáo trả tiền và đóng gói tháng B2C |

- KILL CRITERIA: Nếu đến 14/03/2027 churn hằng tháng của người trả tiền vẫn > 8,4% trong 2 tháng liên tiếp (LTV/CAC < 2) thì dừng mọi chi quảng cáo trả tiền và đóng gói tháng B2C của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt 7 ngày | Gắn sự kiện "biên bản đầu tiên hoàn tất" theo id tài khoản, lọc cuộc họp ≥ 10 phút; đo 2 nhóm tuần | 04/01/2027 |
| L2 · Giữ chân tuần 4 (người trả tiền) | Ghép bảng sự kiện với cổng thanh toán theo id tài khoản để tách người trả tiền khỏi đợt đăng ký | 19/01/2027 |
| O1 · Chuyển đổi miễn phí → trả tiền | Sự kiện "chạm giới hạn 3 cuộc họp" ghép với cổng thanh toán; chờ 2 nhóm đi hết 30 ngày | 27/01/2027 |
| O2 · Chi phí AI mỗi người trả tiền | Hoá đơn nhà cung cấp mô hình theo tuần, chia theo log phút xử lý của từng tài khoản trả tiền | 28/12/2026 |
| O3 · CAC mỗi người trả tiền | Báo cáo chi quảng cáo 4 tuần + nguồn cài đặt của người trả tiền lần đầu | 28/12/2026 |
| G1 · Churn hằng tháng | Báo cáo huỷ / không gia hạn từ cổng thanh toán sau kỳ gia hạn đầu tiên | 31/01/2027 |
| G2 · Hoàn vốn CAC | O2 và O3 của tháng thật | 31/01/2027 |
