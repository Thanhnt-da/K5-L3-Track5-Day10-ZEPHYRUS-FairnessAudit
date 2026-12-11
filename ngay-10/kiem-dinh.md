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

- Hồ sơ (mã một hồ sơ v2 từ chối): …
- Hai lý do chính, viết cho ứng viên: …
- Điều gì sẽ đổi kết quả: …

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): …
- Điều kiện hoặc việc còn phải làm: …
