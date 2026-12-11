# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708 (so với quyết định cũ của nhân viên), tỷ lệ duyệt chung 0.539.
- Nhóm và chỉ số đáng lo nhất: khu_vuc, nhóm TINH_LAN_CAN (n=192) chỉ được duyệt 0.29 so với 0.60 ở NOI_THANH (n=427) và NGOAI_THANH (n=358): DI 0.47, EO 0.21. Nhóm từ 50 tuổi (n=40) cũng dưới ngưỡng bốn phần năm (DI 0.78), nhưng nhóm nhỏ nên kết luận dè dặt. gioi_tinh đạt DI 0.85 nhưng TPR của Nữ (n=122) thấp hơn Nam (n=855) 0.13.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: DI ≥ 0.80 (quy tắc bốn phần năm) cho mọi thuộc tính gioi_tinh, nhom_tuoi, khu_vuc. Theo dõi thêm EO: chênh TPR trên 0.10 thì ghi vào đánh đổi và báo Ủy ban.
- Vì sao chọn chỉ số này cho DriverFast: đây là quyết định tuyển dụng, được duyệt là cơ hội có việc làm, nên điều cần đo trước hết là mỗi nhóm có được trao cơ hội với tỷ lệ tương đương không. Nhãn `ket_qua` là quyết định cũ của nhân viên tuyển dụng, không phải "tài xế tốt" thật, nên EO và PP đo theo nhãn này có thể lặp lại thiên lệch cũ (TINH_LAN_CAN có tỷ lệ nhãn duyệt chỉ 0.38 so với 0.57). DI không dựa vào nhãn, và quy tắc bốn phần năm là ngưỡng quen thuộc trong kiểm định tuyển dụng. EO vẫn theo dõi để không bỏ sót người đủ điều kiện bị từ chối.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: bỏ gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi khỏi `ngay-10/dac-trung-v2.txt`, giữ diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe; `python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt` rồi `python3 scripts/do_cong_bang.py --ten v2 --so-sanh v1`
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI gioi_tinh 0.85 → 0.91 (Nữ n=122, Nam n=855); DI nhom_tuoi 0.78 → 0.95 (50 trở lên n=40, dưới 50 n=937); DI khu_vuc 0.47 → 0.99 (TINH_LAN_CAN n=192, NOI_THANH n=427, NGOAI_THANH n=358; ba nhóm có tỷ lệ duyệt gần như bằng nhau ở v2). Mọi thuộc tính đạt ngưỡng 0.80.
- Độ chính xác v2: 0.692 (giảm 0.016 so với v1); tỷ lệ duyệt chung 0.550.
- Đánh đổi: độ chính xác giảm 0.708 → 0.692, nhưng độ chính xác ở đây là mức lặp lại quyết định cũ, nên giảm một phần là do không còn lặp lại chênh lệch theo khu vực. Có chỉ số xấu đi: EO nhom_tuoi tăng 0.03 → 0.16 (nhóm 50 trở lên chỉ n=40, dè dặt); PP khu_vuc tăng 0.01 → 0.21 (PPV của TINH_LAN_CAN 0.54) và PP gioi_tinh tăng 0.10 → 0.14, vì theo nhãn cũ nhóm này ít được duyệt hơn. EO gioi_tinh vẫn 0.12, trên mức theo dõi 0.10. Bỏ biến không xóa hết đại diện: các biến còn lại vẫn có thể mang dấu vết khu vực hay giới tính, cần kiểm định lại định kỳ.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H01699
- Hai lý do chính, viết cho ứng viên: (1) Điểm bài kiểm tra lái xe và luật giao thông của bạn thấp hơn mức thường thấy ở những người được duyệt, và đây là yếu tố ảnh hưởng nhiều nhất đến kết quả. (2) Hồ sơ đăng ký lái xe máy được chấm thấp hơn một chút so với ô tô; ảnh hưởng này nhỏ. Ngược lại, việc bạn không có vi phạm giao thông nào và có nhiều năm kinh nghiệm đã giúp hồ sơ, nên kết quả của bạn chỉ thiếu rất ít so với mức được duyệt.
- Điều gì sẽ đổi kết quả: làm lại bài kiểm tra và đạt thêm một điểm là đủ để được duyệt; hoặc nếu bạn có thêm một năm kinh nghiệm lái xe chưa khai thì khai bổ sung cũng đủ. Bạn cũng có thể yêu cầu một nhân viên tuyển dụng xem xét lại hồ sơ. Người quyết định cuối cùng là nhân viên tuyển dụng, không phải máy.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Người quyết định cuối: v2 chỉ đề xuất, nhân viên tuyển dụng quyết định mọi hồ sơ, bắt buộc xem lại hồ sơ bị từ chối có điểm sát ngưỡng 0.50 như H01699. (2) Nhãn: thay quyết định cũ của nhân viên tuyển dụng bằng kết quả lái thử 3 tháng trước lần huấn luyện lại tiếp theo. (3) Dữ liệu kinh nghiệm: Trưởng phòng Tuyển dụng tài xế kiểm lại cách khai và xử lý ô trống của nam_kinh_nghiem theo giới. (4) Kiểm định lại: Nhóm Kiểm định mô hình đo DI, EO theo giới, tuổi, khu vực và giao thoa giới × khu vực trước mỗi phiên bản và trước hạn thẩm định lại 2027-09; EO gioi_tinh 0.12 và ô Nữ × NOI_THANH (impact ratio 0.72) phải được theo dõi. (5) Khiếu nại: thư từ chối nêu lý do bằng lời thường và kênh xin xem xét lại, Trưởng phòng Tuyển dụng tài xế trả lời trong 10 ngày làm việc.
