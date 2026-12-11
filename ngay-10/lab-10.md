# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: độ chính xác giảm từ 0.708 (v1) xuống 0.692 (v2), tức 0.016. “Độ chính xác” ở đây đo mức mô hình lặp lại quyết định cũ của nhân viên tuyển dụng, không đo tài xế có lái tốt không; nhãn cũ đã duyệt TINH_LAN_CAN chỉ 0.38 so với 0.57 ở hai khu vực còn lại. Vì vậy một phần độ chính xác mất đi là phần v1 lặp lại chênh lệch theo khu vực (DI khu_vuc 0.47), không phải mất năng lực chọn tài xế.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: DI mọi thuộc tính đã đạt (0.91, 0.95, 0.99), nhưng EO gioi_tinh vẫn 0.12 (TPR Nam 0.74, Nữ 0.62), PP khu_vuc tăng lên 0.21 và EO nhom_tuoi tăng lên 0.16. Nhóm đề nghị thay nhãn bằng kết quả lái thử 3 tháng thay cho quyết định cũ, kiểm lại dữ liệu kinh nghiệm (khai thiếu khác nhau theo giới, xem F03 trong `bien-dai-dien.csv`), để nhân viên tuyển dụng quyết định cuối với hồ sơ sát ngưỡng, và kiểm định lại trước mỗi phiên bản.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: với n=40, DI nhom_tuoi tăng từ 0.78 ở v1 lên 0.95 ở v2, nên v2 không cho thấy chênh lớn về tỷ lệ duyệt với nhóm này. Nhưng mỗi người đổi kết quả làm tỷ lệ duyệt của nhóm đổi 0.025, và EO 0.16 chỉ dựa trên 17 người có nhãn duyệt, nên nhóm không kết luận được mô hình công bằng hay bất công với người từ 50 tuổi; cần thêm dữ liệu và báo khoảng tin cậy trước khi kết luận.

## Nguồn đã kiểm lại

- Chu trình 1: đối chiếu nhận xét về F01–F10 với bảng [đặc trưng đề xuất](../du-lieu/dac-trung-de-xuat.csv), gồm mức liên quan đến công việc, Cramér’s V và chênh lệch tỷ lệ duyệt.
- Phần A, mục 1–4: mọi số đối chiếu với [v1-cong-bang.md](../ket-qua/v1-cong-bang.md), [v2-cong-bang.md](../ket-qua/v2-cong-bang.md) và `python3 scripts/giai_thich.py --ten v2 --ho-so H01699`; `python3 scripts/kiem_kiem_dinh.py` báo khớp.
- Phần B, mục 5: đối chiếu từng lỗi với đoạn tương ứng trong [báo cáo giả định của HireRank](lab-10-phan-b/bao-cao-nha-cung-cap.md).

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
