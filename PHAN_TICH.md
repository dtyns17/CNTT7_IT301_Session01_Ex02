# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của total_revenue và số lần chạy

| Dòng lệnh | Số lần chạy với n đơn |
|---|---:|
| `total = 0` | 1 |
| `total += order["amount"]` | n |
| `return total, steps` | 1 |

Tổng số bước: f(n) = n + 2.

Mã cũ chỉ đếm một bước tương ứng với return, bỏ qua khởi tạo và thân vòng lặp.

## 2. Vị trí đúng của steps += 1

Ngoài vòng lặp, lệnh tăng chỉ chạy một lần dù n = 10 hay 1.000. Cần thêm lệnh tăng ngay sau dòng cộng doanh thu trong thân vòng lặp, đồng thời đếm khởi tạo và return.

## 3. Số bước của count_big_orders: f(n, k) = n + k + 2

Dòng if chạy n lần; count += 1 chạy k lần nếu có k đơn lớn. Khởi tạo và return mỗi dòng chạy một lần.

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---:|
| Nhỏ nhất | k = 0, tất cả đơn dưới ngưỡng | 1002 |
| Lớn nhất | k = 1000, tất cả đơn đạt ngưỡng | 2002 |

## 5. Dòng điều kiện sai

Đơn đúng 500.000đ là đơn lớn. Điều kiện `order["amount"] > threshold` sai vì loại bỏ trường hợp bằng ngưỡng. Sửa thành `order["amount"] >= threshold`.

## 6. Rút gọn Big-O

O(n + 2) = O(n); O(2n + 2) = O(n). Bỏ hằng số cộng và hệ số nhân. Cả hai hàm có tốc độ tăng tuyến tính theo n, kể cả trường hợp xấu nhất của count_big_orders.

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

Từ 1002 lên 10002 bước, tỷ lệ 10002 / 1002 ≈ 9,98 lần, tức khoảng 10 lần.
