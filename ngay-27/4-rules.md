# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.

L1 và O1 chưa có luật vì ngưỡng còn TỰ ĐO (chưa có mốc); viết luật cho hai chỉ số này khi có mốc (04/01/2027 và 27/01/2027).

## Luật 1 · L2 ⏹
- NẾU: L2 (giữ chân tuần 4 của người trả tiền) < 53%
- TRONG: 2 nhóm tuần bắt đầu trả tiền liên tiếp
- VÀ: mỗi nhóm ≥ 100 người trả tiền (dưới 100 người, một nhóm lệch ±10 điểm % chỉ vì ngẫu nhiên)
- THÌ: Dừng tăng ngân sách quảng cáo, giữ đúng mức tuần trước; gọi cho 15 người trả tiền đã ngừng dùng ở tuần 4 để hỏi họ kẹt ở bước nào; chuyển 1 kỹ sư sang sửa đúng bước đó trong 2 tuần
- KHÔNG THÌ: Không đổ thêm quảng cáo để bù số người mới cho người đang rơi; không giảm giá gói 99.000đ để kéo người mới vào một sản phẩm đang không giữ được người

## Luật 2 · O2 ⏹
- NẾU: O2 (chi phí AI mỗi người trả tiền, quy tháng) > 51.800đ
- TRONG: 2 tuần liên tiếp
- THÌ: Dừng dùng mô hình đắt cho phần tóm tắt các cuộc họp dài hơn 60 phút, chuyển sang mô hình rẻ hơn; giới hạn số giờ ghi âm mỗi tháng của gói 99.000đ ở mức nhóm 90% người dùng nhẹ đang dùng; tách gói riêng có giá cao hơn cho người vượt giới hạn
- KHÔNG THÌ: Không tăng giá gói cho toàn bộ người trả tiền (90% người dùng nhẹ đang có lãi sẽ bị phạt thay cho 10% người dùng nặng); không cắt dịch vụ của người dùng nặng giữa kỳ họ đã trả tiền

## Luật 3 · O3 ⏹
- NẾU: O3 (CAC mỗi người trả tiền, cuộn 4 tuần) > 631.900đ
- TRONG: 2 lần đọc tuần liên tiếp
- VÀ: ≥ 50 người trả tiền lần đầu từ quảng cáo trong 4 tuần
- THÌ: Cắt mọi nhóm quảng cáo có CAC > 631.900đ ngay trong tuần; dồn ngân sách còn lại cho các nhóm có CAC ≤ 426.000đ; đóng băng tổng ngân sách quảng cáo đến khi O3 về vàng
- KHÔNG THÌ: Không tăng tổng ngân sách với hy vọng "chạy to thì CAC giảm"; không chạy khuyến mãi tháng đầu 0đ để làm CAC trên giấy đẹp hơn

## Luật 4 · G1
- NẾU: G1 (churn hằng tháng của người trả tiền) > 8,4%
- TRONG: 2 tháng liên tiếp
- VÀ: ≥ 200 thuê bao trả tiền đầu mỗi tháng
- THÌ: Gọi cho 20 người huỷ gói trong tháng để ghi lý do huỷ; xếp hạng 3 lý do hay gặp nhất; đóng băng việc ra tính năng mới 2 tuần, dồn đội sửa lý do đứng đầu
- KHÔNG THÌ: Không tặng giảm giá 50% hàng loạt cho người bấm huỷ (mua thêm 1 tháng chứ không sửa lý do họ đi); không đổ thêm quảng cáo để bù số thuê bao mất

## Luật 5 · G2
- NẾU: G2 (thời gian hoàn vốn CAC) > 8,9 tháng
- TRONG: 2 tháng chốt sổ liên tiếp
- THÌ: Tách nguyên nhân trong tuần đầu tháng: O3 đỏ thì chạy Luật 3, O2 đỏ thì chạy Luật 2; giới hạn ngân sách quảng cáo tháng sau ở mức số người trả tiền mới dự kiến × 426.000đ
- KHÔNG THÌ: Không đổi cách tính lãi gộp (bỏ chi phí AI ra) để số hoàn vốn đẹp hơn; không vay hay gọi thêm vốn để chi tăng trưởng nhanh hơn khi mỗi khách mới còn chưa hoàn vốn

## Guardrail

- Khi đẩy L1 hoặc O1 lên (onboarding mới, nhắc dùng, mở rộng gói miễn phí), O2 không được vượt 29.000đ và chi phí AI của người dùng miễn phí không được vượt 2.500đ/người/tháng; vượt thì thay đổi đó không tính là thắng.
- Khi cắt chi phí AI theo Luật 2, L2 không được rơi dưới 53% ở 2 nhóm tuần sau thay đổi; rơi thì hoàn lại mô hình cũ cho nhóm bị ảnh hưởng.
