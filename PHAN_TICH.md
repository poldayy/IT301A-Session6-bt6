# Bài 6: Lỗi chèn điểm dừng vào lộ trình GrabCar

## 1. Chạy tay lần chèn Chợ Lớn với mã hiện tại

Sau ba lần append:

- `_size = 3`, `_capacity = 4`, `moves = 0`.
- `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`.

Vòng lặp cũ `for j in range(index, self._size)` chạy với `j = 1, 2`.

| Bước | Thao tác | `_data` sau bước | `moves` |
|---|---|---|---:|
| Ban đầu | Chưa dịch | `['Đón khách', 'Bến Thành', 'Sân bay', None]` | 0 |
| j = 1 | `data[2] = data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]` | 1 |
| j = 2 | `data[3] = data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` | 2 |
| Chèn | `data[1] = 'Chợ Lớn'` | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']` | 2 |

Ngay ở vòng `j = 1`, điểm Sân bay bị ghi đè trước khi được dịch. Vòng `j = 2` chỉ sao chép tiếp Bến Thành.

## 2. Sửa chiều dịch và chạy tay lại

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

| Bước | Thao tác | `_data` sau bước | `moves` |
|---|---|---|---:|
| Ban đầu | Chưa dịch | `['Đón khách', 'Bến Thành', 'Sân bay', None]` | 0 |
| j = 3 | `data[3] = data[2]` | `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']` | 1 |
| j = 2 | `data[2] = data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']` | 2 |
| Chèn | `data[1] = 'Chợ Lớn'` | `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']` | 2 |

Tổng cộng dịch 2 tham chiếu, đúng công thức `n - i = 3 - 1 = 2`. Không mất điểm nào.

## 3. Nguyên nhân IndexError khi chèn lần hai

Sau lần chèn đầu, `_size = 4` và `_capacity = 4`. Mảng đã đầy, chỉ có các ô hợp lệ từ 0 đến 3. Mã cũ không gọi `_resize` trước khi dịch. Với `insert(-1, 'Quận 3')`, vòng lặp cũ chạy từ `j = -1` đến `j = 3`; đến `j = 3`, phép gán `self._data[4] = self._data[3]` gây IndexError.

Cần gọi `_resize(2 * self._capacity)` trước vòng dịch khi `_size == _capacity`. Lần này sức chứa tăng từ 4 lên 8; `_size` vẫn là 4 trước khi chèn.

## 4. Xử lý chỉ số âm

- Mã cũ không chuẩn hóa chỉ số âm. Với `index = -1`, vòng lặp bắt đầu ở -1, khiến phép gán đầu tiên lấy phần tử vật lý cuối của `_data` ghi vào ô 0. Đây không phải hành vi chèn trước điểm cuối.
- Theo đặc tả, với 4 điểm, `-1 + 4 = 3`. Điểm mới phải được chèn ở chỉ số 3, trước điểm cuối.
- Với `index = -99`, mã cũ không chặn chỉ số âm quá nhỏ nên sẽ truy cập ngoài phạm vi và báo IndexError đối với lộ trình 4 điểm. Theo đặc tả, `-99 + 4 = -95`, nhỏ hơn 0 nên được chuẩn hóa thành 0 (chèn đầu).
- Chỉ số lớn hơn `_size` được đưa về `_size` để chèn cuối.

## 5. Số tham chiếu dịch và độ phức tạp

Với lộ trình có 6 điểm, số tham chiếu dịch là `n - i` sau khi chuẩn hóa chỉ số.

| Vị trí chèn | Công thức | Số tham chiếu dịch |
|---|---|---:|
| 0 | 6 - 0 | 6 |
| 2 | 6 - 2 | 4 |
| len = 6 | 6 - 6 | 0 |

- Xấu nhất: O(n), khi chèn đầu hoặc khi phải mở rộng mảng. Mở rộng sao chép n tham chiếu, vòng dịch tối đa n tham chiếu, tổng vẫn O(n).
- Tốt nhất: O(1), khi chèn cuối và mảng còn chỗ. Nếu chèn cuối nhưng mảng đầy, lần chèn đó vẫn là O(n) do mở rộng.
- `moves` chỉ đếm tham chiếu dịch khi chèn; `copies` đếm riêng tham chiếu sao chép khi mở rộng. Hai bộ đếm là tích lũy, không tự đặt lại sau mỗi lần chèn.

## 6. Bốn bộ dữ liệu thử

Mỗi bộ bắt đầu với một đối tượng Route mới, các điểm ban đầu được thêm bằng append. Cột dịch và chép là số tăng thêm trong lần gọi insert.

| Bộ thử | Lộ trình ban đầu (size/capacity) | Thao tác | Kết quả mong đợi | Dịch | Chép | Size/capacity sau |
|---|---|---|---|---:|---:|---|
| Rỗng | `[]` (0/1) | `insert(0, 'A')` | `['A']` | 0 | 0 | 1/1 |
| Đầy | `['A', 'B']` (2/2) | `insert(1, 'X')` | `['A', 'X', 'B']` | 1 | 2 | 3/4 |
| Âm | `['A', 'B', 'C']` (3/4) | `insert(-1, 'X')` | `['A', 'B', 'X', 'C']` | 1 | 0 | 4/4 |
| Vượt | `['A', 'B', 'C']` (3/4) | `insert(99, 'X')` | `['A', 'B', 'C', 'X']` | 0 | 0 | 4/4 |

Kiểm tra bổ sung: với `['A', 'B', 'C']`, `insert(-99, 'X')` phải cho `['X', 'A', 'B', 'C']`, dịch 3 tham chiếu.
