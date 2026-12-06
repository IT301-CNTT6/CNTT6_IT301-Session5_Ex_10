
# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | capacity: int | Khởi tạo hàng chờ có capacity ô | ValueError nếu capacity không phải số nguyên dương |
| `enqueue(code)` | code: str | True, thêm đơn vào cuối hàng | False nếu hàng đầy, hàng giữ nguyên |
| `dequeue()` | Không có | Mã đơn đứng đầu và xóa đơn đó | None nếu hàng rỗng |
| `peek()` | Không có | Mã đơn đầu hàng, không xóa | None nếu hàng rỗng |
| `size()` | Không có | Số nguyên biểu thị số đơn đang chờ | 0 nếu hàng rỗng |
| `is_full()` | Không có | True nếu đầy, False nếu chưa đầy | False nếu hàng rỗng |
| `to_list()` | Không có | List đơn hàng theo thứ tự FIFO | [] nếu hàng rỗng; vẫn đúng thứ tự khi hàng quay vòng |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Các thuộc tính cần lưu:

- `_data`: vùng lưu trữ cố định.
- `_capacity`: sức chứa tối đa của hàng.
- `_head`: chỉ số của đơn đứng đầu hàng.
- `_size`: số đơn hiện đang chờ.
- `tail`: biến tính vị trí ghi đơn mới, không cần lưu thành thuộc tính.

Sử dụng hàng đợi vòng (Circular Queue) để tận dụng
các ô trống ở đầu vùng lưu trữ mà không cần dồn phần tử.

Ví dụ hàng có capacity = 3:

| Bước | _data | Đầu hàng (_head) | Số đơn |
|---|---|---|---|
| Khởi tạo | [None, None, None] | 0 | 0 |
| enqueue("GF1") | ["GF1", None, None] | 0 | 1 |
| enqueue("GF2") | ["GF1", "GF2", None] | 0 | 2 |
| enqueue("GF3") | ["GF1", "GF2", "GF3"] | 0 | 3 |
| dequeue() | [None, "GF2", "GF3"] | 1 | 2 |
| dequeue() | [None, None, "GF3"] | 2 | 1 |
| enqueue("GF4") | ["GF4", None, "GF3"] | 2 | 2 |
| enqueue("GF5") | ["GF4", "GF5", "GF3"] | 2 | 3 |

Sau khi thực hiện các thao tác:

- Vùng lưu trữ: ["GF4", "GF5", "GF3"].
- Đầu hàng: GF3 tại chỉ số 2.
- Thứ tự đơn thực tế: ["GF3", "GF4", "GF5"].
- Hàng đã đầy vì _size = _capacity = 3.

Các đơn mới được ghi vào những ô trống ở đầu vùng,
không cần dịch chuyển các đơn cũ.

## 3. Công thức ô ghi và ô đầu hàng

Công thức tính vị trí ghi đơn mới:

tail = (_head + _size) % _capacity

Công thức cập nhật đầu hàng sau khi lấy đơn:

_head = (_head + 1) % _capacity

Ví dụ:

- capacity = 3.
- head = 2.
- size = 1.

Vị trí ghi đơn mới:

tail = (2 + 1) % 3 = 0

Như vậy đơn mới được ghi vào ô 0.

Nếu lấy đơn tại ô 2:

head = (2 + 1) % 3 = 0

Phép chia lấy dư (%) giúp chỉ số quay về 0
khi đi qua ô cuối cùng của vùng lưu trữ.

Khi capacity = 1, mọi chỉ số sau phép chia lấy dư
cho 1 đều bằng 0, nên hàng một chỗ vẫn hoạt động đúng.

## 4. So với list và pop(0)

### 4.1. Số tham chiếu phải dịch

Bản cũ sử dụng list và pop(0).

Khi lấy phần tử đầu tiên, các phần tử phía sau
phải dịch sang trái một ô.

Giả sử mỗi lần lấy đơn, hàng đang có đủ 50 đơn:

- Một lần pop(0) phải dịch 50 - 1 = 49 tham chiếu.
- 200.000 lần lấy phải dịch:

200.000 x 49 = 9.800.000 tham chiếu.

Hàng đợi vòng không dịch phần tử:

200.000 x 0 = 0 tham chiếu.

| Tiêu chí | List và pop(0) | Hàng đợi vòng |
|---|---|---|
| Số tham chiếu dịch mỗi lần lấy khi đầy | 49 | 0 |
| Tổng số tham chiếu dịch | 9.800.000 | 0 |
| Thời gian lấy một đơn | O(n) | O(1) |
| Vùng lưu trữ | List có thể thay đổi kích thước | Cố định |
| Thứ tự phục vụ | FIFO | FIFO |

Lưu ý: 9.800.000 là số tham chiếu phải dịch
nếu hàng luôn có đủ 50 đơn trước mỗi lần lấy.

Trong kịch bản chạy thử của đề, hàng có 41 đơn
trước mỗi lần lấy và thực hiện 199.960 lần lấy.

Nếu dùng pop(0), số tham chiếu phải dịch là:

199.960 x 40 = 7.998.400 tham chiếu.

### 4.2. Nếu hàng cần tự mở rộng khi đầy

Nếu sau này cần mở rộng hàng, phải tạo vùng lưu trữ
mới có sức chứa lớn hơn, ví dụ gấp đôi capacity cũ.

Không được chép theo thứ tự vật lý từ ô 0,
vì đầu hàng có thể không nằm tại ô 0.

Cần chép theo thứ tự FIFO bằng công thức:

new_data[i] = _data[(_head + i) % _capacity]

Ví dụ:

- _data = ["GF4", "GF5", "GF3"].
- _head = 2.
- _size = 3.
- _capacity = 3.

Sau khi mở rộng lên 6 ô:

new_data = ["GF3", "GF4", "GF5", None, None, None]

Cập nhật:

- _data = new_data.
- _capacity = 6.
- _head = 0.
- _size vẫn bằng 3.

Code minh họa:

```python
new_capacity = self._capacity * 2
new_data = [None] * new_capacity

for i in range(self._size):
    new_data[i] = self._data[
        (self._head + i) % self._capacity
    ]

self._data = new_data
self._capacity = new_capacity
self._head = 0
```

Việc mở rộng có độ phức tạp O(capacity) khi hàng đầy.

Đây chỉ là phương án mở rộng trong tương lai,
không triển khai vào bài hiện tại vì đề yêu cầu
vùng lưu trữ có kích thước cố định.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| KitchenQueue(0), KitchenQueue(-1), KitchenQueue(1.5), KitchenQueue(True), KitchenQueue("2") | ValueError("Sức chứa phải là số nguyên dương") | Đúng thông báo ValueError |
| capacity = 2, thêm A, B, C | [True, True, False], hàng ["A", "B"], đầy True | [True, True, False], hàng ["A", "B"], đầy True |
| capacity = 2, hàng rỗng, gọi dequeue(), peek(), size(), is_full(), to_list() | None, None, 0, False, [] | None, None, 0, False, [] |
| capacity = 3, thêm A, B, C, lấy 2 đơn, thêm D, E | Hàng ["C", "D", "E"], _data = ["D", "E", "C"] | Hàng ["C", "D", "E"], _data = ["D", "E", "C"] |
| capacity = 1, thêm A, lấy A, thêm B, lấy B | True, A, True, B | True, A, True, B |
| capacity = 3, thêm A, B, C rồi lấy hết | _data = [None, None, None] | _data = [None, None, None] |
| capacity = 50, thực hiện 200.000 cặp thêm và lấy | Dưới 1 giây, size = 0, vùng lưu trữ vẫn có 50 ô | Khoảng 0,058 giây, size = 0, đủ 50 ô và tất cả đều là None |

Nhận xét:

- Hàng đầy không làm mất đơn cũ.
- Hàng rỗng không gây IndexError.
- Đơn mới tận dụng được ô trống ở đầu vùng.
- Hàng một chỗ hoạt động đúng.
- Các ô được gán None sau khi lấy đơn.
- Vùng lưu trữ không thay đổi kích thước.
- Không dùng pop, insert, append, remove hoặc del trên _data.

## 6. Độ phức tạp

Gọi n là số đơn hiện có và c là capacity,
với 0 <= n <= c.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| KitchenQueue(capacity) | O(c) | O(c) để tạo vùng lưu trữ |
| enqueue(code) | O(1) | O(1) |
| dequeue() | O(1) | O(1) |
| peek() | O(1) | O(1) |
| size() | O(1) | O(1) |
| is_full() | O(1) | O(1) |
| to_list() | O(n), tối đa O(c) | O(n) tính cả list kết quả |

Giải thích:

- enqueue(): tính vị trí ghi bằng phép chia lấy dư,
  gán một ô và tăng _size, không cần vòng lặp.
- dequeue(): lấy một đơn, gán None, cập nhật _head
  và giảm _size, không dịch phần tử.
- peek(): truy cập trực tiếp ô _head.
- size(): trả về thuộc tính _size.
- is_full(): so sánh _size với _capacity.
- to_list(): duyệt qua n đơn để tạo list kết quả.

Tổng bộ nhớ lưu trữ của hàng là O(capacity).

Các thuộc tính _head, _size và _capacity chỉ chiếm
O(1) bộ nhớ bổ sung.

Kết luận:

Hàng đợi vòng phù hợp với bài toán quản lý đơn
GrabFood tại bếp trung tâm vì đảm bảo FIFO,
tận dụng vùng lưu trữ cố định và thực hiện
enqueue, dequeue trong thời gian O(1).
