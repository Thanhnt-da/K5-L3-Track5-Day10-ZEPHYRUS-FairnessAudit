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

- Việc đã làm:
- Điều học được:
### @thanhnt-da

- Việc đã làm: chạy Lab 10 Phần A bước 1–3: huấn luyện v1, thấy khu_vuc có DI 0.47 (TINH_LAN_CAN n=192 chỉ được duyệt 0.29); chọn DI ≥ 0.80 làm chỉ số chính; bỏ gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi để ra v2 với mọi thuộc tính DI ≥ 0.91 (`ngay-10/kiem-dinh.md` mục 1–3). Chép bản Ngày 9 và gom các mục Charter Ngày 2–8 từ fork từng ngày, điền mục Ngày 10 của Charter và phiếu Checkpoint 2.
- Điều học được: sửa được một chỉ số không có nghĩa là mô hình đã công bằng. Bỏ biến làm DI khu_vuc tăng từ 0.47 lên 0.99, nhưng PP theo khu vực xấu đi từ 0.01 lên 0.21 và EO theo tuổi từ 0.03 lên 0.16, vì nhãn là quyết định cũ của nhân viên tuyển dụng. Phải chọn chỉ số trước khi xem số và ghi cả chỉ số xấu đi.
### @aialphaproduct

- Việc đã làm:
- Điều học được:
### @dungtran16042003-afk

- Việc đã làm:
- Điều học được:

