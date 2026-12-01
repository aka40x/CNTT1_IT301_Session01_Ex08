# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: `(n_orders + size - 1) // size`

Kiểm tra với size = 3:

- 6 đơn: `(6 + 2) // 3 = 2`
- 7 đơn: `(7 + 2) // 3 = 3`
- 0 đơn: `(0 + 2) // 3 = 0`

## 2. start của trang 1 và công thức đúng

Mã cũ tính `start = page * size = 1 * 3 = 3`. Đơn mới nhất nằm ở vị trí 0 của `newest_first`, nên 3 đơn mới nhất bị bỏ qua.

Công thức đúng trên `newest_first`: `start = (page - 1) * size`

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Với trang 0, `start = 0 * 3 = 0`, nên lát cắt `newest_first[0:3]` trả về 3 đơn mới nhất.

Cần kiểm tra trước khi lấy đơn: nếu `page < 1` hoặc `page > total_pages(len(orders), size)` thì trả về list rỗng.

## 4. Bộ nhớ phụ của orders[::-1]

Với khách có 50.000 đơn, `orders[::-1]` tạo list mới gồm 50.000 phần tử. Bộ nhớ phụ của `get_page` hiện tại là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Đơn mới nhất của trang `page` nằm ở vị trí `n - 1 - (page - 1) * size` trong `orders`.

Trang 2, với n = 7 và size = 3:

- `start = 7 - 1 - (2 - 1) * 3 = 3`
- `stop = max(3 - 3, -1) = 0` (không lấy vị trí stop)

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả: `['DH8004', 'DH8003', 'DH8002']`

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |