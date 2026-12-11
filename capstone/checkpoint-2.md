# Checkpoint 2 · Khung quản trị AI v1 · Nhóm ZEPHYRUS

> Phiếu tự kiểm trước khi nộp Checkpoint 2 (25% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng (trong fork này, hoặc ghi rõ fork Ngày nào)
> và một câu nhóm tự đánh giá. Không còn ô “…” trước khi chạy `python3 -m labkit --checkpoint-2`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Dùng bản tham khảo của lớp; mọi hệ thống có chủ nghiệp vụ, A10 DriverFast thuộc Trưởng phòng Tuyển dụng tài xế. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Bản tham khảo của lớp; A10 là CAO theo EU AI Act (Phụ lục III điểm 4(a), tuyển dụng) và THAP theo luật Việt Nam, có căn cứ ghi trong file. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Chép từ fork Ngày 9, kiểm hình thức không lỗi; còn cảnh báo A08, A11 cấp 3 đang chạy chưa kiểm định độc lập, kế hoạch ở mục 8 chính sách. |
| DPIA (Ngày 6) | fork Ngày 6: https://github.com/aialphaproduct/K5-L3-Track5-DAY06-MRX-PrivacyLaw/blob/main/capstone/dpia-nhap.md | DPIA FaceCheck và SafeScore ở fork Ngày 6; đánh giá tác động A11 dùng lại luồng dữ liệu và biện pháp bảo vệ từ DPIA này. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Đánh giá A11 FaceCheck với ba tác hại có biện pháp và người chịu; chưa có đánh giá tác động riêng cho A10 DriverFast. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md | v1 có DI khu_vuc 0.47; v2 bỏ năm biến, mọi thuộc tính đạt DI ≥ 0.80, đánh đổi (độ chính xác, EO tuổi, PP khu vực) ghi rõ. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Model card DriverFast v2 đủ mười mục, số lấy từ ket-qua/v2-cong-bang.md, có bản tóm tắt cho ứng viên. |

## Soát chéo DriverFast (A10)

Cùng một hệ thống phải mang cùng thông tin ở mọi nơi. Ghi giá trị nhóm dùng ở từng file; cột cuối là `CO` hoặc `KHONG`.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế (owner tuân thủ) | Trưởng phòng Tuyển dụng tài xế | không đánh giá A10 (file đánh giá A11) | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | mức tác động CAO | CAO, THAP | CAO, THAP, CAP_3 | không đánh giá A10; câu dẫn ghi A10 là CAP_3 | CAO, THAP, CAP_3 | CO |
| Tác hại hay chỉ số công bằng chính | ứng viên tài xế bị từ chối, tác động CAO | nghĩa vụ EU-DG (quản trị dữ liệu), EU-HO (người giám sát) | quy tắc R3a; R3b, kiểm định gần nhất 2026-12 | không đánh giá A10 | DI ≥ 0.80 theo gioi_tinh, nhom_tuoi, khu_vuc | KHONG |

## Điểm yếu nhất nhóm tự thấy

DriverFast (A10) là hệ thống cấp 3 ra quyết định tuyển dụng nhưng chưa có đánh giá tác động riêng: đánh giá tác động của nhóm làm cho A11 FaceCheck, nên tác hại chính của A10 (ứng viên ở tỉnh lân cận bị từ chối vì nơi ở, nhãn huấn luyện là quyết định cũ) mới chỉ nằm trong `ngay-10/kiem-dinh.md` và model card. Sổ đăng ký đã ghi kiểm định Ngày 10 của A10 (`kiem_dinh_gan_nhat = 2026-12`), nhưng trạng thái vẫn `CHO_PHE_DUYET` cho tới khi Ủy ban xét đề xuất duyệt có điều kiện. Charter đã gom các mục Ngày 2–10 từ fork từng ngày, nhưng số ở mục Quản trị AI (Ngày 7: tỷ số duyệt 0,66 theo khu vực) khác số kiểm định Ngày 10 (DI khu_vuc v1 0.47) vì đo trên dữ liệu và cách tính khác nhau; cần ghi rõ nguồn khi rà Charter ở Ngày 12. Trước Checkpoint 3 nhóm sẽ làm đánh giá tác động cho A10 và cập nhật trạng thái A10 trong sổ đăng ký sau khi Ủy ban xét.
