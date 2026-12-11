# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | … | … |
| Trưởng phòng tuyển dụng | … | … |
| Pháp chế | … | … |
| Giám đốc vận hành | … | … |

## 1 · Giao thoa

- Ô thấp nhất ở v2: …
- Impact ratio ô đó: …
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: …
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: …

## 2 · Rashomon

- Số mô hình trong tập Rashomon: …
- Số hồ sơ bị lật: …
- Dải DI giới trong tập: …
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": …

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (132 hồ sơ bị từ chối)
- Số điểm trung bình nhóm đó phải thêm: 13.42 điểm (NOI_THANH 8.33, NGOAI_THANH 8.21)
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Khoảng cách thu hẹp mạnh: ở v1 TINH_LAN_CAN phải thêm 13.42 điểm so với 8.21 của NGOAI_THANH (chênh 5.21 điểm); ở v2 là 9.94 so với 8.65 của NOI_THANH (chênh 1.29 điểm), 88 hồ sơ bị từ chối ở nhóm này. Phần còn lại không chứng minh mô hình dùng khu vực: bốn đặc trưng còn lại có phân bố gần như nhau ở ba khu vực (điểm bài kiểm tra trung bình 73.6, 73.6 và 73.0), nên chênh còn lại nhiều khả năng đến từ thành phần của nhóm 88 hồ sơ nhỏ và từ nhãn cũ vốn lệch (TINH_LAN_CAN chỉ được duyệt 0.38 so với 0.57), cần kiểm định lại khi có thêm dữ liệu.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82
- Cận trên DI: 1.00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. DI chỉ trên người còn biết là 0.94 nhưng 147 hồ sơ (15%) bị giấu giới tính, trong đó có 15 nữ, nên DI thật có thể nằm bất kỳ đâu trong khoảng 0.82 đến 1.00; con số 0.94 một mình tạo cảm giác chắc chắn giả. Phải báo cả khoảng, và không được đoán giới tính từ tên để lấp chỗ trống.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): …
- Lý do ngắn cho từng đoạn: …

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95
- Số CV bị lật khi đổi danh tính: 2/40
- Số CV bị lật khi chỉ gọi lại: 2/40
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: Đổi danh tính lật 2/40 CV, gọi lại y hệt cũng lật 2/40 CV (chênh điểm trung bình 0.23 so với 0.21), nên LLM không ghét một nhóm nào: ô thấp nhất vẫn 0.95, trên ngưỡng 0.80. Nhưng quyết định với từng người vẫn tùy tiện, vì cùng một CV gọi lại có thể ra kết quả khác. Cặp theo giới nghiêng về Nam (3 so với 0) nhưng chỉ có 3 cặp lệch trên 40 CV nên không đủ để kết luận. Với ứng viên: kết quả của LLM có thể thay đổi ngẫu nhiên, cần quyền để người xem xét lại. Với CaseCo: không để LLM là người quyết định cuối, kiểm định lại khi đổi prompt hay model, vì kết quả này chỉ đúng cho một model (claude-sonnet-5-5), một prompt, một ngày (2026-12-09).
