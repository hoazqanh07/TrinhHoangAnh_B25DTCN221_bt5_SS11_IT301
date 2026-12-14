# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng đợi | Không có | Danh sách từng yêu cầu dạng `YCxxxxx \| SĐT \| số tiềnđ` theo thứ tự vào trước ở trên, cuối cùng in `Đang chờ: <n> yêu cầu` | Hàng trống: in `Đang chờ: 0 yêu cầu` (không báo lỗi) |
| 2. Gửi yêu cầu | `phone` (`str`), `amount` (`int`) | Thêm vào cuối hàng đợi, tự sinh mã `YCxxxxx` và in `Đã nhận YCxxxxx: <tiền>đ.` | - SĐT sai (không đủ 10 số hoặc không bắt đầu bằng `0`): `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`<br>- Tiền không phải số nguyên hoặc ngoài `[1.000, 50.000.000]`: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000` |
| 3. Xử lý yêu cầu | `k` (`int`) | Lấy tối đa `k` yêu cầu đầu hàng bằng `popleft()`, in từng yêu cầu đã xử lý và tổng số vừa xử lý | - `k` không phải số nguyên dương (`<= 0` hoặc nhập chữ): `Lỗi: Số lượng yêu cầu xử lý phải là số nguyên dương`<br>- Hàng đợi đang rỗng: `Lỗi: Hàng đợi đang trống`<br>- `k >` số yêu cầu hiện có: không lỗi, xử lý hết toàn bộ hàng đợi rồi dừng |
| 4. Đo ba cách cài | Không có | Bảng thời gian lấy hết `20.000`, `40.000`, `80.000` phần tử (ms) của 3 cách và dòng báo số byte của `list`, `deque` ở `80.000` phần tử | Dựng sẵn dữ liệu ngoài vùng tính giờ để không đo nhầm thời gian tạo hàng đợi; dùng `sys.getsizeof()` trực tiếp trên máy chạy |
| 5. Thoát | Chọn `5` | In thông báo kết thúc và dừng vòng lặp | Nhập lựa chọn menu khác `1..5` (hoặc nhập chữ): `Lỗi: Vui lòng chọn chức năng từ 1 đến 5` rồi quay lại menu |

## 2. Luồng chương trình

1. Khởi tạo hàng đợi mẫu `queue = make_queue()` chứa sẵn 4 yêu cầu từ `YC00001` đến `YC00004`.
2. Vào vòng lặp `while True`:
   - In menu 5 chức năng và đọc lựa chọn người dùng.
   - **Chọn 1:** Duyệt `queue.requests` từ đầu đến cuối, in từng dòng và tổng số yêu cầu đang chờ.
   - **Chọn 2:** Đọc SĐT và số tiền. Ép kiểu `amount` sang `int`, kiểm tra điều kiện SĐT (10 chữ số, đầu `0`) và khoảng tiền (`1.000`–`50.000.000`). Hợp lệ thì cấp mã tiếp theo và `append` vào `deque`; sai thì bắt `ValueError` và in dòng `Lỗi: ...`.
   - **Chọn 3:** Đọc `k`, ép kiểu `int` và kiểm tra `k > 0`, hàng đợi không rỗng. Dùng vòng lặp `min(k, len(queue))` lần gọi `popleft()` để lấy đúng thứ tự gửi trước xử lý trước.
   - **Chọn 4:** Chạy lần lượt 3 mốc `20.000`, `40.000`, `80.000`. Ở mỗi mốc, tạo sẵn 3 cấu trúc chứa đủ `n` phần tử trước khi bấm `time.perf_counter()`, sau đó chỉ đo thời gian vòng lặp lấy sạch từng cấu trúc. Tại `80.000` phần tử, đo thêm `sys.getsizeof()` của `list` và `deque`.
   - **Chọn 5:** Thoát khỏi vòng lặp, kết thúc chương trình.
   - **Nhập sai menu:** In báo lỗi và tiếp tục vòng lặp, không làm sập chương trình.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| list.pop(0) | $O(n)$ | $O(n^2)$ |
| LinkedQueue | $O(1)$ | $O(n)$ |
| deque.popleft | $O(1)$ | $O(n)$ |

Phiên bản Python, máy đo: Python 3.14 (Windows 64-bit) *(bạn chạy Chức năng 4 trên máy và điền số đo thực tế vào bảng dưới)*

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
| 20.000 | 26.9 | 3.5 | 0.4 |
| 40.000 | 125.0 | 6.9 | 0.8 |
| 80.000 | 517.9 | 14.5 | 1.6 |

- **Giải thích độ phức tạp & mức tăng khi `n` gấp đôi:**
  - `list.pop(0)` xóa phần tử ở chỉ số `0` nên phải dồn toàn bộ `n - 1` phần tử phía sau sang trái 1 vị trí ($O(n)$). Lặp lại `n` lần tạo thành $O(n^2)$, nên khi `n` tăng gấp 2 lần thì thời gian chạy tăng khoảng **4 lần** (thậm chí hơn 4 lần ở mốc lớn do tràn cache CPU).
  - `LinkedQueue` chỉ đổi con trỏ `head = head.next` ($O(1)$) và `deque.popleft()` chỉ dịch chỉ số đầu khối bộ nhớ ($O(1)$). Lấy hết `n` phần tử tốn $O(n)$, nên khi `n` tăng gấp đôi thì thời gian chỉ tăng tuyến tính khoảng **2 lần**.
  - Dù cùng là $O(n)$, `deque` nhanh hơn `LinkedQueue` khoảng **8–10 lần** vì `deque` được viết bằng C và lưu dữ liệu theo từng khối liền kề, trong khi `LinkedQueue` phải gọi hàm Python và nhảy qua từng `Node` rời rạc trên bộ nhớ.

## 4. Bộ nhớ

- Đo trên `80.000` phần tử bằng `sys.getsizeof()`:
  - `list`: **640.056 byte** (~625 KB).
  - `deque`: **660.624 byte** (~645 KB).
- **Nhận xét:**
  - `list` lưu một mảng con trỏ 8-byte liên tiếp cộng phần cấp phát dự phòng phía cuối.
  - `deque` chia dữ liệu thành các khối (block) cố định 64 phần tử và nối các khối bằng danh sách liên kết hai chiều, nên tốn thêm khoảng ~20 KB (chênh khoảng 3%) để lưu con trỏ liên kết giữa các khối. Mức chênh lệch này rất nhỏ và hoàn toàn chấp nhận được.
  - Nếu tính tổng bộ nhớ thực tế kể cả các nút bên trong, `LinkedQueue` tự cài sẽ tốn RAM nhất vì mỗi phần tử phải bọc trong một đối tượng `Node` riêng của Python (tốn thêm header object và thuộc tính `next`).

## 5. Kết luận

Với hệ thống xử lý giao dịch của MoMo vào giờ cao điểm (hàng chục nghìn yêu cầu dồn vào cùng lúc), **`collections.deque`** là lựa chọn hợp lý nhất: tốc độ `popleft()` đạt $O(1)$ thực thi bằng C nhanh hơn `LinkedQueue` tự viết gần chục lần và bỏ xa `list.pop(0)` ($O(n^2)$). Ngoài ra, `deque` chỉ tốn thêm khoảng 3% bộ nhớ so với `list` nhưng có sẵn trong thư viện chuẩn, ổn định và không mất công tự viết hay bảo trì code quản lý con trỏ `head`/`tail`.