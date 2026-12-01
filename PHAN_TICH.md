# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Với 7 đơn và 3 đơn mỗi trang thì `7 // 3 = 2`, bị thiếu mất 1 trang cho đơn lẻ cuối cùng.

Công thức làm tròn lên: `(n_orders + size - 1) // size`

Kiểm tra với `size = 3`:
- 6 đơn: `(6 + 3 - 1) // 3 = 8 // 3 = 2`
- 7 đơn: `(7 + 3 - 1) // 3 = 9 // 3 = 3`
- 0 đơn: `(0 + 3 - 1) // 3 = 2 // 3 = 0`

## 2. start của trang 1 và công thức đúng

- Với trang 1 (`page = 1`, `size = 3`), code cũ tính `start = 1 * 3 = 3`.
- Trong `newest_first`, đơn mới nhất (`DH8007`) nằm ở vị trí `0`.
- Vì số trang tính từ 1 nên trang 1 cần bỏ qua 0 đơn, công thức đúng là `start = (page - 1) * size`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Do code cũ không kiểm tra `page` hợp lệ và dùng `start = page * size`, nên khi `page = 0` thì `start = 0`, cắt `newest_first[0:3]` ra 3 đơn mới nhất.
- Trước khi lấy đơn cần kiểm tra: nếu `page < 1` hoặc `page` vượt quá số trang (tương đương `start < 0`, kể cả khi danh sách rỗng) thì trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có 50.000 đơn, lát cắt `orders[::-1]` tạo thêm một list mới gồm 50.000 phần tử.
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)`.

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Trong `orders` (xếp từ cũ đến mới, có `n` đơn), đơn mới nhất ở vị trí `n - 1`.
- Trước trang `page` đã bỏ qua `(page - 1) * size` đơn, nên đơn mới nhất của trang `page` nằm ở vị trí: `start = n - 1 - (page - 1) * size`.
- Chạy tay với trang 2 (`n = 7`, `size = 3`): `start = 7 - 1 - (2 - 1) * 3 = 3`, duyệt lùi 3 đơn:

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả trang 2: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
