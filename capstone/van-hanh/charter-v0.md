# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–9 từ fork Ngày 9. Ngày 10 điền mục "Công bằng và minh bạch của mô hình". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

Điền ở Ngày 8.

> Thay dòng "Điền ở Ngày 8." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): <...>
> - Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: <link capstone/khung-ai/xep-loai-rui-ro.csv>
> - Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: <...>
> - Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): <...>
> - Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: <...>

## Bộ máy quản trị AI

- Ủy ban Quản trị AI: Giám đốc Rủi ro (CRO) chủ trì; thành viên gồm Pháp chế, DPO, Giám đốc Công nghệ, Giám đốc Vận hành, Giám đốc Chăm sóc khách hàng, Trưởng phòng Tuyển dụng tài xế; họp hàng tháng. Nối với Hội đồng quản trị dữ liệu: dùng chung danh mục hệ thống (A01–A11), cùng lịch thẩm định lại, và Giám đốc Rủi ro tham dự cả hai ủy ban.
- Ba tuyến cho AI: Tuyến 1 — chủ hệ thống nghiệp vụ (Giám đốc Vận hành, Giám đốc Sản phẩm, Trưởng phòng Tuyển dụng) sở hữu rủi ro; Tuyến 2 — Phòng Rủi ro AI, Nhóm Kiểm định mô hình, DPO thách thức và giám sát (Nhóm Kiểm định báo cáo cho CRO, không báo cáo cho CTO); Tuyến 3 — Kiểm toán nội bộ báo cáo Ủy ban Kiểm toán thuộc HĐQT. Chi tiết tại `ngay-09/ba-tuyen.csv`.
- Chính sách AI (bản phác thảo): sử dụng bị cấm có hai nhóm. Mức sàn theo CM1–CM5 dùng ở bước sàng lọc tiếp nhận (như suy luận cảm xúc từ giọng nói hay khuôn mặt, biến thay thế cho dân tộc hay quốc tịch, dữ liệu hành vi ngoài nền tảng). Ba mục CaseCo cấm thêm từ chu trình 2: (1) không dùng GPS của tài xế khi ngoại tuyến làm biến cho mô hình về thưởng, kỷ luật hay tuyển dụng, (2) không để điểm mô hình tự động trừ hay giữ thu nhập tài xế khi chưa có người xem lại và kênh khiếu nại, (3) không để chatbot tự đóng hay từ chối khiếu nại về an toàn. Chi tiết tại `capstone/khung-ai/chinh-sach-ai.md` (mục 6) và `ngay-09/cam-su-dung.md`.
- Sổ đăng ký AI: 7 hệ thống — 3 cấp 2 (A01, A03, A06), 4 cấp 3 (A05, A08, A10, A11), chưa có hệ thống cấp 1; ba hệ thống cấp 3 đang chạy (A05, A08, A11) chưa kiểm định độc lập, kế hoạch và hạn ở mục 8 của chính sách AI; Phòng Rủi ro AI giữ sổ; cập nhật mỗi khi có hệ thống mới hoặc thay đổi trạng thái. Chi tiết tại `capstone/khung-ai/so-dang-ky-ai.csv`.
- Quy trình tiếp nhận: Cấp 1 — chủ hệ thống tự phê duyệt với phiếu tiếp nhận và tự đánh giá rủi ro; Cấp 2 — Trưởng phòng Rủi ro AI (và DPO nếu có dữ liệu cá nhân) phê duyệt với thêm DPIA và đánh giá nhà cung cấp nếu bên thứ ba; Cấp 3 — Ủy ban Quản trị AI phê duyệt sau báo cáo kiểm định độc lập, đánh giá tác động AI, kế hoạch giám sát và ý kiến Pháp chế.
- Hệ thống làm đánh giá tác động trước Checkpoint 2: A11 FaceCheck (cấp 3 theo R3b, R3c) — xử lý dữ liệu sinh trắc mỗi đầu ca, một lần so khớp sai có thể làm tài xế mất thu nhập ngay, và production đang chạy bản SDK khác bản ghi trong sổ; phần luồng dữ liệu và biện pháp bảo vệ dùng lại từ DPIA Ngày 6 của FaceCheck. BonusFit (T1) đã có đánh giá tác động riêng ở Lab 9 (`ngay-09/danh-gia-tac-dong.md`). Chi tiết tại `capstone/khung-ai/danh-gia-tac-dong.md`.

## Công bằng và minh bạch của mô hình

- Chỉ số công bằng chính và ngưỡng: tỷ số tỷ lệ duyệt (DI) ≥ 0.80 theo quy tắc bốn phần năm cho mọi hệ thống ra quyết định về người (tuyển dụng như DriverFast A10, thưởng, khóa tài khoản), theo dõi thêm chênh TPR (EO) và báo Ủy ban khi trên 0.10. Lý do: nhãn huấn luyện thường là quyết định cũ của con người nên EO, PP đo theo nhãn có thể lặp lại thiên lệch cũ; DI đo trên kết quả, không dựa vào nhãn. Hệ thống nào chọn chỉ số khác phải ghi lý do trong model card trước khi xem số.
- Thuộc tính được đo công bằng: giới tính, nhóm tuổi (dưới 50 / từ 50), khu vực sống (NOI_THANH, NGOAI_THANH, TINH_LAN_CAN); ghi n cạnh mọi tỷ lệ, nhóm dưới 50 người kết luận dè dặt. Dữ liệu này chỉ dùng để đo, không đưa vào mô hình; giữ ở vùng dữ liệu kiểm định tách khỏi dữ liệu huấn luyện, chỉ Nhóm Kiểm định mô hình và DPO được xem, mọi truy cập ghi nhật ký.
- Kiểm định công bằng: Nhóm Kiểm định mô hình (tuyến 2, báo cáo cho Giám đốc Rủi ro, không báo cáo cho CTO) chạy trước mỗi phiên bản mới, khi đổi đặc trưng hay dữ liệu, và theo hạn thẩm định lại trong sổ đăng ký (A10: 2027-09); kết quả gửi chủ hệ thống và Ủy ban Quản trị AI. Kiểm định DriverFast lần đầu: `ngay-10/kiem-dinh.md`.
- Thư từ chối và kênh khiếu nại: Phòng Tuyển dụng tài xế viết thư từ giải thích của mô hình bằng lời thường, không số, không nhắc thuộc tính nhạy cảm, nêu việc ứng viên tự làm được để được duyệt; nhân viên tuyển dụng quyết định cuối. Khiếu nại do Trưởng phòng Tuyển dụng tài xế trả lời, có người xem lại hồ sơ, trong 10 ngày làm việc (mức nhóm đề xuất, Pháp chế xác nhận).
- Model card: Trưởng phòng Tuyển dụng tài xế sở hữu, Nhóm Kiểm định mô hình cập nhật số sau mỗi lần huấn luyện lại hay kiểm định; bản cho ứng viên công bố cùng thư từ chối. `capstone/khung-ai/model-card.md`.
