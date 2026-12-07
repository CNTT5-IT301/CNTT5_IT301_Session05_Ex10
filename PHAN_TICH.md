# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity: int` (số nguyên dương $\ge 1$) | Khởi tạo đối tượng `KitchenQueue` rỗng với vùng lưu trữ cố định `_data` gồm `capacity` ô `None` | `capacity` không phải `int` (ví dụ `float`, `str`, `bool`) hoặc `capacity < 1` (ví dụ `0`, `-3`): ném `ValueError("Sức chứa phải là số nguyên dương")`. Với `capacity = 1` (Bẫy 3): khởi tạo hợp lệ với 1 ô. |
| `enqueue(code)` | `code: Any` (mã đơn, thường là `str` hoặc `int`) | `True` (thêm đơn vào cuối hàng, tăng số đơn lên 1) | Hàng đã đầy (Bẫy 1, Bẫy 3): trả `False`, giữ nguyên hàng. Đầu vùng đã trống sau khi `dequeue` (Bẫy 2): ghi vòng về chỉ số `0, 1, ...`, trả `True`. |
| `dequeue()` | Không có | `code` của đơn đứng đầu hàng; ô cũ trong `_data` được gán về `None` (Bẫy 4) | Hàng rỗng (Bẫy 1, hoặc sau khi nấu hết): trả `None`, trạng thái hàng không đổi. Hàng 1 chỗ (Bẫy 3): trả đúng mã đơn vừa thêm và đưa hàng về rỗng. |
| `peek()` | Không có | `code` của đơn đứng đầu hàng (không xóa, không đổi trạng thái) | Hàng rỗng (Bẫy 1): trả `None`. |
| `size()` | Không có | `int` — số đơn hiện đang chờ (`0 <= size() <= capacity`) | Hàng rỗng: `0`; hàng đầy: `capacity`. |
| `is_full()` | Không có | `bool` — `True` nếu `size() == capacity`, ngược lại `False` | Hàng 1 chỗ sau 1 lần `enqueue` (Bẫy 3): `True`; sau `dequeue`: `False`. |
| `to_list()` | Không có | `list` chứa các đơn theo đúng thứ tự từ đầu hàng đến cuối hàng | Hàng rỗng: `[]`. Hàng vòng quanh có `_head != 0` (Bẫy 2): vẫn trả đúng thứ tự từ `_head` vòng qua cuối mảng rồi sang đầu mảng (ví dụ `['C', 'D', 'E']`). |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

### Thông tin cần lưu thêm trong `__init__`
Để vừa thêm đơn vào cuối hàng vừa lấy đơn ở đầu hàng trong $O(1)$ mà không dịch phần tử trong `_data`, ngoài vùng lưu trữ cố định `_data = [None] * capacity`, ta chỉ cần lưu thêm 3 số nguyên:
- `_capacity` (`int`): sức chứa cố định của hàng chờ.
- `_head` (`int`, khởi tạo `0`): chỉ số ô đang chứa đơn đứng đầu hàng (đơn sẽ được `dequeue` tiếp theo).
- `_count` (`int`, khởi tạo `0`): số đơn hiện đang chờ trong hàng.

Từ `_head`, `_count` và `_capacity`, ta tính trực tiếp được vị trí ghi đơn mới (`write_index`) mà không cần lưu thêm con trỏ đuôi riêng, đồng thời phân biệt rạch ròi trạng thái **rỗng** (`_count == 0`) và **đầy** (`_count == _capacity`).

### Vùng lưu trữ 3 ô (`capacity = 3`) qua từng bước của bẫy 2

| Bước | Thao tác | `_data` | Đầu hàng (`_head`) | Số đơn (`_count`) | Thứ tự logic (`to_list()`) |
|---|---|---|---|---|---|
| 0 | `KitchenQueue(3)` | `[None, None, None]` | `0` | `0` | `[]` |
| 1 | `enqueue('A')` → `True` (ghi ô 0) | `['A', None, None]` | `0` | `1` | `['A']` |
| 2 | `enqueue('B')` → `True` (ghi ô 1) | `['A', 'B', None]` | `0` | `2` | `['A', 'B']` |
| 3 | `enqueue('C')` → `True` (ghi ô 2) | `['A', 'B', 'C']` | `0` | `3` | `['A', 'B', 'C']` |
| 4 | `dequeue()` → `'A'` (xóa ô 0) | `[None, 'B', 'C']` | `1` | `2` | `['B', 'C']` |
| 5 | `dequeue()` → `'B'` (xóa ô 1) | `[None, None, 'C']` | `2` | `1` | `['C']` |
| 6 | `enqueue('D')` → `True` (ghi ô `(2+1)%3 = 0`) | `['D', None, 'C']` | `2` | `2` | `['C', 'D']` |
| 7 | `enqueue('E')` → `True` (ghi ô `(2+2)%3 = 1`) | `['D', 'E', 'C']` | `2` | `3` | `['C', 'D', 'E']` |

Ở bước 6 và 7, `'D'` và `'E'` tái sử dụng hai ô trống `0` và `1` ở đầu vùng lưu trữ, trong khi `_head` vẫn trỏ ở ô `2` (`'C'`), nên thứ tự nấu vẫn giữ nguyên `'C' → 'D' → 'E'`.

## 3. Công thức ô ghi và ô đầu hàng

- **Ô ghi đơn mới khi `enqueue(code)`** (khi `_count < _capacity`):
  $$\text{write\_index} = (\text{\_head} + \text{\_count}) \bmod \text{\_capacity}$$
  Sau khi ghi `_data[write_index] = code`, tăng `_count += 1`.

- **Ô đầu hàng mới sau khi `dequeue()`** (khi `_count > 0`):
  Lấy `code = _data[_head]`, gán `_data[_head] = None` để không giữ tham chiếu thừa, rồi cập nhật:
  $$\text{\_head} = (\text{\_head} + 1) \bmod \text{\_capacity}$$
  và giảm `_count -= 1`.

- **Cách "quay về đầu vùng" khi chạm ô cuối:**
  Mảng `_data` có các chỉ số hợp lệ từ `0` đến `capacity - 1`. Phép chia lấy dư `% _capacity` ánh xạ mọi chỉ số chạm ngưỡng `capacity` quay vòng về `0` (ví dụ với `capacity = 3`: `(2 + 1) % 3 = 0`, `(2 + 2) % 3 = 1`). Nhờ đó mảng thẳng được coi như một **vòng tròn khép kín (ring buffer / circular queue)**, tận dụng lại các ô đã giải phóng ở đầu vùng mà không cần dịch chuyển bất kỳ phần tử nào.

## 4. So với list và `pop(0)` & Mở rộng khi tăng bộ nhớ

### So sánh số lần dịch tham chiếu khi lấy 200.000 đơn từ hàng 50 chỗ
- **Bản cũ (`list` + `pop(0)`):** mỗi lần `pop(0)` phải dồn toàn bộ các phần tử còn lại sang trái 1 ô.
  - Khi hàng đang đầy 50 đơn, mỗi lần lấy phải dịch **49 tham chiếu** → sau 200.000 lượt lấy phải dịch tới $200{,}000 \times 49 = \mathbf{9{,}800{,}000}$ lần (trong kịch bản chạy thử giữ 40 đơn đang chờ, mỗi lần lấy từ 41 đơn dịch 40 ô → $199{,}960 \times 40 = 7{,}998{,}400$ lần).
  - Hàng càng dài thì `pop(0)` càng chậm ($O(n)$), khớp với hiện tượng thiết bị chậm dần vào cuối ca khi đơn đông nhất.
- **Hàng chờ vòng (`KitchenQueue`):** mỗi lần `dequeue()` chỉ tăng `_head` thêm 1 theo modulo → **0 lần dịch tham chiếu**, luôn là $O(1)$ bất kể đang có 1 hay 50 đơn, và không cấp phát thêm bộ nhớ.

### Cách mở rộng sang vùng nhớ mới nếu sau này cho phép tăng sức chứa
Khi `_head != 0`, thứ tự logic của các đơn bị cắt làm hai đoạn trong `_data` (từ `_head` tới `capacity - 1`, rồi vòng từ `0` tới `_head - 1`). Vì vậy **không thể** chép nguyên mảng `_data` sang đầu mảng mới theo chỉ số cũ (sẽ làm sai thứ tự FIFO hoặc tạo khoảng trống ở giữa).

Cách chép đúng để giữ nguyên thứ tự đơn:
1. Cấp phát mảng mới lớn hơn, ví dụ `new_capacity = self._capacity * 2`, `new_data = [None] * new_capacity`.
2. Trải thẳng các đơn theo đúng thứ tự FIFO từ chỉ số `0` của mảng mới:
   ```python
   for i in range(self._count):
       new_data[i] = self._data[(self._head + i) % self._capacity]
   ```
3. Cập nhật lại trạng thái: `self._data = new_data`, `self._capacity = new_capacity`, `self._head = 0`.

Chi phí một lần mở rộng là $O(\text{capacity})$, nhưng khi nhân đôi sức chứa thì chi phí khấu hao (amortized) cho mỗi `enqueue` vẫn là $O(1)$.

## 5. Bộ dữ liệu thử

| STT | Mục tiêu / Bẫy | Dữ liệu & chuỗi thao tác | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | Kiểm tra đầu vào `__init__` | `KitchenQueue(x)` với `x` lần lượt là `0`, `-3`, `2.5`, `"3"` | Cả 4 lần đều ném `ValueError("Sức chứa phải là số nguyên dương")` | Cả 4 lần ném đúng `ValueError("Sức chứa phải là số nguyên dương")` (PASS) |
| 2 | Bẫy 1 — Đầy và rỗng | `q = KitchenQueue(2)`; `enqueue("A")`, `enqueue("B")`, `enqueue("C")`; sau đó `dequeue()` 3 lần và `peek()` | Thêm: `[True, True, False]`; lấy & peek: `['A', 'B', None, None]` | Thêm: `[True, True, False]`; lấy & peek: `['A', 'B', None, None]` (PASS) |
| 3 | Bẫy 2 — Vòng quanh đầu vùng | `q = KitchenQueue(3)`; thêm `A, B, C`; `dequeue()` 2 lần; thêm `D, E`; đọc `_data`, `_head`, `to_list()`, `is_full()` | `_data = ['D', 'E', 'C']`, `_head = 2`, `to_list() = ['C', 'D', 'E']`, `is_full() = True` | `_data = ['D', 'E', 'C']`, `_head = 2`, `to_list() = ['C', 'D', 'E']`, `is_full() = True` (PASS) |
| 4 | Bẫy 3 — Hàng 1 chỗ | `q = KitchenQueue(1)`; lặp `k = 0..4`: `enqueue(k)`, `enqueue(99)`, `dequeue()` | Mỗi vòng: `True`, `False`, `k`; kết thúc `size() == 0`, `_data == [None]` | Tất cả 5 vòng khớp hoàn toàn, cuối cùng `size() = 0`, `_data = [None]` (PASS) |
| 5 | Bẫy 4 — Không giữ tham chiếu thừa | `q = KitchenQueue(3)`; thêm `A, B`; `dequeue()` 2 lần; kiểm tra `q._data` | `q._data == [None, None, None]` (mọi ô đều là `None`) | `q._data = [None, None, None]` (`all(x is None)` là `True`, PASS) |
| 6 | Bẫy 5 — Hiệu năng & không dồn mảng | `q = KitchenQueue(50)`; lặp `k = 0..199999`: `enqueue(f"GF{k}")`, nếu `size() > 40` thì `dequeue()` | `served = 199960`, `size() = 40`, `peek() = 'GF199960'`, thời gian `< 1s`, không dùng `pop/insert/append/remove/del` trên `_data` | `served = 199960`, `size() = 40`, `peek() = 'GF199960'`, chạy hết `0.194s`; `pytest -q` xanh 8/8 test trong `0.17s` (PASS) |

## 6. Độ phức tạp

Gọi $C = \text{capacity}$ là sức chứa cố định của hàng chờ và $n = \text{size}() \le C$ là số đơn hiện có trong hàng.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `KitchenQueue(capacity)` | $O(C)$ | $O(C)$ (cấp phát cố định `_data` gồm $C$ ô và 3 biến nguyên) |
| `enqueue(code)` | $O(1)$ | $O(1)$ |
| `dequeue()` | $O(1)$ | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| `size()` | $O(1)$ | $O(1)$ |
| `is_full()` | $O(1)$ | $O(1)$ |
| `to_list()` | $O(n)$ (tối đa $O(C)$) | $O(n)$ (tối đa $O(C)$ cho list kết quả trả về) |
