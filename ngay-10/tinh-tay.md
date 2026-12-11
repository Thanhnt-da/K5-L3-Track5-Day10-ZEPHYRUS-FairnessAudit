# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam |10|5 |0.5 |5 | 5 |1 |
| Nữ | 10 |5 | 0.5 |8 |5 |0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: ngang nhau vì DI = 1.0 → công bằng theo demographic parity
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: không công bằng theo equal opportunity — Nữ đủ ĐK nhưng bị từ chối nhiều hơn 
