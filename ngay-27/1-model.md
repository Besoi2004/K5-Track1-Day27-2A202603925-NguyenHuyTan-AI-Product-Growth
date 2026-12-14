# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Một cá nhân tự bấm thanh toán gói tháng 99.000đ bằng thẻ hoặc ví của mình; không có doanh nghiệp ký hợp đồng, không có đối tác chia doanh thu.
- Ai dùng: Chính người trả tiền đó, mở app để ghi và đọc biên bản các cuộc họp của mình; ngoài ra có người dùng gói miễn phí (tối đa 3 cuộc họp/tháng), là người trả tiền tiềm năng.
- Chạm người dùng cuối: Không có trung gian: người dùng tự tải app, tự đăng ký, Keeply thấy toàn bộ dữ liệu sử dụng trong app và thương hiệu Keeply đứng trước mặt họ ở mọi lần dùng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính người dùng cá nhân tự trả 99.000đ/tháng, người dùng thật cũng là người trả tiền, và chúng tôi chạm trực tiếp họ qua app của mình mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt: % tài khoản mới ghi xong biên bản cuộc họp thật đầu tiên trong 7 ngày | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện của app: cần gắn sự kiện "biên bản đầu tiên hoàn tất" và loại tài khoản nội bộ, cuộc họp mẫu |
| Giữ chân tuần 4 (W4 retention) theo nhóm đăng ký | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện của app: cần định nghĩa "dùng" = ghi ≥ 1 cuộc họp trong tuần, rồi dựng bảng nhóm theo tuần đăng ký; mốc đầu tiên phải chờ đủ 4 tuần |
| Chuyển đổi miễn phí → trả tiền | Chưa đo được, làm được trong 2 tuần | Ghép bảng sự kiện (người chạm giới hạn 3 cuộc họp) với cổng thanh toán; cần khoá chung là id tài khoản |
| Tỷ lệ rời bỏ hằng tháng của người trả tiền (churn) | Đo được hôm nay | Cổng thanh toán: số thuê bao huỷ hoặc không gia hạn trong tháng ÷ số thuê bao đầu tháng |
| Chi phí AI mỗi người trả tiền mỗi tháng | Đo được hôm nay | Khối 1: trung bình 28.000đ, nhóm 10% dùng nặng 85.000đ; hằng tháng lấy từ hoá đơn nhà cung cấp mô hình chia theo log số phút xử lý của từng tài khoản |
| Tỷ trọng người dùng nặng (chi phí AI > giá gói) | Chưa đo được, làm được trong 2 tuần | Cần gắn chi phí AI theo từng tài khoản (log phút ghi âm × đơn giá) rồi đếm người vượt 99.000đ/tháng |
| Chi phí AI của người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/người/tháng; hằng tháng lấy từ hoá đơn nhà cung cấp mô hình × log của tài khoản miễn phí |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ; hằng tháng = chi quảng cáo (báo cáo nền tảng quảng cáo) ÷ người trả tiền mới (cổng thanh toán) |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ Khối 1: CAC ÷ (giá − chi phí AI mỗi người trả tiền) |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần churn thực đo ít nhất 1–2 tháng từ cổng thanh toán; LTV = lãi gộp mỗi tháng ÷ churn |
| Lý do rời bỏ của người huỷ gói | Chưa biết cách đo | Chưa có kênh hỏi người huỷ; khảo sát khi huỷ thường có rất ít người trả lời nên chưa biết số thu được có đại diện được không |
