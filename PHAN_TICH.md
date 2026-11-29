# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn và 3 đơn mỗi trang, `7 // 3 = 2` (bị thiếu 1 trang cho đơn cũ nhất còn dư là `DH8001`).

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên (chỉ dùng phép tính số nguyên, với `n_orders > 0`, `size > 0`): `(n_orders + size - 1) // size` (nếu `n_orders <= 0` hoặc `size <= 0` thì trả về `0`).

## 2. start của trang 1 và công thức đúng

- Với trang 1 (`page = 1`, `size = 3`), mã hiện tại tính `start = page * size = 1 * 3 = 3`.
- Trong `newest_first`, đơn mới nhất (`DH8007`) nằm ở vị trí (chỉ số) `0`.
- Vì `page` được đánh số từ 1 (trang 1 ứng với `0` đơn đã đi qua), công thức đúng phải là: `start = (page - 1) * size`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Khi `page = 0`, mã hiện tại tính `start = 0 * 3 = 0`, nên `newest_first[0:3]` trả về 3 đơn mới nhất (`DH8007`, `DH8006`, `DH8005`) thay vì list rỗng.
- Trước khi lấy đơn, cần kiểm tra điều kiện hợp lệ: `size > 0` và `1 <= page <= total_pages(len(orders), size)`. Nếu không thỏa mãn thì trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có `50.000` đơn, lát cắt `orders[::-1]` tạo thêm một danh sách mới gồm `50.000` phần tử.
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)` (với `n` là tổng số đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Trong `orders` (dài `n`, xếp từ cũ đến mới), đơn mới nhất của trang `page` nằm ở chỉ số `newest_idx = n - 1 - (page - 1) * size`. Ta duyệt lùi từ `newest_idx` về `max(0, newest_idx - size + 1)` để lấy tối đa `size` phần tử.
- Chạy tay với trang 2 (`n = 7`, `size = 3`): `newest_idx = 7 - 1 - (2 - 1) * 3 = 3`, `oldest_idx = max(0, 3 - 3 + 1) = 1`.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả trả về: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
