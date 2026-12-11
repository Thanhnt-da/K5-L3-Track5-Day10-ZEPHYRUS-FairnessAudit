# TEAM · Track 5 · Day 10

- **Tên nhóm**: ZEPHYRUS
- **Lớp**: E305
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub           | Họ và tên           | MSSV        | Phân công |
| --: | -------------------- | ------------------- | ----------- | --------- |
|   1 | hann1holic           | Lê Huy Anh          | 2A202603786 | Chu trình 1 · Biến đại diện (#2); Phần A Bước 4 + 6 · Giải thích, `lab-10.md` (#6); Phần B Mục 5 · Fairness theatre (#10) |
|   2 | aialphaproduct       | Lưu Thanh Mỹ        | 2A202603532 | Chu trình 2 · Tính tay (#3); Phần A Bước 5 · Model card, đề xuất cho Ủy ban (#7); Phần B Mục 0–2 · Thẻ vai, giao thoa, Rashomon (#8) |
|   3 | thanhnt-da           | Nguyễn Trường Thành | 2A202603512 | Chuẩn bị, chép bản Ngày 9 (#1); Phần A Bước 1–3 · Mô hình gốc, chọn chỉ số, giảm thiểu v2 (#5); Checkpoint 2 · phiếu tự kiểm, soát chéo A10, Charter, push cuối (#12) |
|   4 | dungtran16042003-afk | Nguyễn Tấn Dũng     | 2A202603734 | Chu trình 3 · Thư từ chối (#4); Phần B Mục 3–4 · Khiếu nại, thiếu nhân khẩu (#9); Phần B Mục 6 · Kiểm định LLM (#11) |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | @hann1holic | @aialphaproduct | @dungtran16042003-afk |
| Chu trình 2 · Đo công bằng | @aialphaproduct | @dungtran16042003-afk | @hann1holic |
| Chu trình 3 · Thư từ chối | @dungtran16042003-afk | @hann1holic | @aialphaproduct |
| Lab 10 | @aialphaproduct | @hann1holic | @thanhnt-da |
| Checkpoint 2 · người trình bày nếu được gọi | @thanhnt-da | @aialphaproduct | @hann1holic · trình bày: @thanhnt-da |

Ở ba chu trình, @thanhnt-da là người thứ tư: soát bài và giữ giờ. Lab 10 Phần B chia theo issue (#8–#11), xem cột Phân công.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hann1holic

- Việc đã làm: điền loại đại diện, quyết định và lý do cho 10 đặc trưng F01–F10. Chạy bộ kiểm tra bảng biến đại diện và ghi lý do cho sáu đoạn có lỗi trong báo cáo HireRank ở mục 5 Phần B (#2, #10, PR #13).
- Điều học được: tên đệm có Cramér’s V với giới tính bằng 1,00 trong dữ liệu bài lab, nên mô hình vẫn có thể nhận tín hiệu giới tính qua tên đệm sau khi bỏ cột giới tính. Khi đọc báo cáo, cần xem nhóm nào bị lược và chỉ số chính được chọn lúc nào để đánh giá kết luận về công bằng.

### @thanhnt-da

- Việc đã làm: chạy Lab 10 Phần A bước 1–3: huấn luyện v1, thấy khu_vuc có DI 0.47 (TINH_LAN_CAN n=192 chỉ được duyệt 0.29); chọn DI ≥ 0.80 làm chỉ số chính; bỏ gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi để ra v2 với mọi thuộc tính DI ≥ 0.91 (`ngay-10/kiem-dinh.md` mục 1–3). Chép bản Ngày 9 và gom các mục Charter Ngày 2–8 từ fork từng ngày, điền mục Ngày 10 của Charter và phiếu Checkpoint 2.
- Điều học được: sửa được một chỉ số không có nghĩa là mô hình đã công bằng. Bỏ biến làm DI khu_vuc tăng từ 0.47 lên 0.99, nhưng PP theo khu vực xấu đi từ 0.01 lên 0.21 và EO theo tuổi từ 0.03 lên 0.16, vì nhãn là quyết định cũ của nhân viên tuyển dụng. Phải chọn chỉ số trước khi xem số và ghi cả chỉ số xấu đi.
### @aialphaproduct

- Việc đã làm: Tính tay chu trình 2 (DI = 1.0, TPR Nam 1.00 vs Nữ 0.63), phân tích giao thoa (Nam × TINH_LAN_CAN impact ratio 0.45), tính Rashomon set (6/20 mô hình, 160 hồ sơ bị lật quyết định), viết thẻ vai Mục 0 tra-loi.md.
- Điều học được: Cùng một mô hình vừa đạt demographic parity vừa vi phạm equal opportunity -- không có thước đo công bằng nào đúng hoàn toàn khi base rate giữa hai nhóm khác nhau.
  
### @dungtran16042003-afk

- Việc đã làm: viết thư từ chối cho hồ sơ H01232 (`ngay-10/thu-tu-choi.md`): hai lý do bằng lời thường, không số, không nhắc nơi ở; lý do thật lớn nhất là khu vực sống (TINH_LAN_CAN, −0.84) nên ghi vào dòng cho Ủy ban. Chạy Phần B mục 3–4: đường khiếu nại (TINH_LAN_CAN phải thêm 13.42 điểm ở v1, còn 9.94 ở v2) và thiếu nhân khẩu học (DI nằm trong [0.82, 1.00]); mục 6: kiểm định LLM lọc CV (đổi danh tính lật 2/40 CV, gọi lại y hệt cũng lật 2/40 CV). Ghi vào `tra-loi.md` và đẩy các file `ket-qua/` tương ứng.
- Điều học được: một con số công bằng đứng một mình dễ gây hiểu lầm. DI 0.94 trên người còn biết giới tính nghe như đạt, nhưng khi 15% hồ sơ bị giấu thì DI thật có thể từ 0.82 đến 1.00, nên phải báo cả khoảng. Với LLM, đổi danh tính lật bằng số CV với gọi lại y hệt (2/40 và 2/40) nghĩa là không có nhóm nào bị ghét, nhưng quyết định với từng người vẫn tùy tiện, nên vẫn cần người xem xét lại.

