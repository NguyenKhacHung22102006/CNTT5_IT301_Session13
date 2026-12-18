# Phân tích lỗi: bảng tài xế tự mở rộng

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
|---|---|---|---|---|
| put TX1001 | 1 | 8 | 0 | Không |
| put TX1002 | 2 | 8 | 0 | Không |
| put TX1003 | 3 | 8 | 0 | Không |
| put TX1004 | 4 | 8 | 0 | Không |
| put TX1005 | 5 | 8 | 0 | Không |
| put TX1006 | 6 | 8 | 0 | Không |
| put TX1007 | 7 | 8 | 0 | Không |
| put TX1008 | 24 | 32 | 0 | Có |
| put TX1009 | 25 | 32 | 0 | Không |
| put TX1010 | 26 | 32 | 0 | Không |
| put TX1011 | 27 | 32 | 0 | Không |
| put TX1012 | 28 | 32 | 0 | Không |
| put TX1013 | 29 | 32 | 0 | Không |

## 2. Phép chia trong load_factor và lần mở rộng đầu

Mã hiện tại dùng `self._size // self._capacity`, nên kết quả là số nguyên. Với dữ liệu kịch bản, `load_factor()` luôn là `0` cho đến khi `_size` bằng `_capacity`, khi đó có thể là `1`. Vì vậy trong bảng 8 ô nó không biểu diễn `7 / 8 = 0.875`.

Điều kiện hiện tại là `>= 0.75`. Vì `load_factor()` đang trả số nguyên, bảng không mở rộng ở tài xế thứ 7. Lần mở rộng đầu xảy ra ở tài xế thứ 8 (khi load factor nguyên tăng từ 0 lên 1), nhưng không còn đúng do `_resize` lại dùng `put` và làm sai `_size`.

## 3. put bên trong _resize

Trong `_resize` hiện tại, mỗi cặp cũ được truyền vào `self.put(pair[0], pair[1])`. `put` coi đó là một khóa mới, nên `_size` tăng thêm `1` cho mỗi cặp băm lại. Sau khi đưa 7 cặp vào bảng mới trong lần mở rộng đầu, `_size` có thể tăng từ 7 lên 14 trở đi; đồng thời `put` có thể mở rộng lại. Chuỗi điển hình:

`7 cặp` ở bảng 8 -> thêm lần thứ 7 kích hoạt `_resize` -> băm lại 7 cặp bằng `put` làm `_size` tăng thành 14 -> các lần `put` có thể kích hoạt resize tiếp -> `_size` không còn bằng số cặp thực.

## 4. Chỉ sửa phép chia thì còn lỗi gì

Nếu chỉ đổi `//` thành `/` nhưng giữ `self.put(...)` trong `_resize`, `_size` vẫn tăng mỗi khi băm lại cặp cũ. Khi kịch bản chạy 13 tài xế, kết quả sẽ không còn `_size == 13` và các lần mở rộng có thể kích hoạt thêm; phần tra cứu có thể vẫn đúng nhưng số ô, `_size` và hệ số tải trên màn hình theo dõi sẽ sai.

## 5. > 0.75 hay >= 0.75

Sau khi sửa `_resize` không gọi `put`, với `>= 0.75` bảng 8 ô mở rộng ở tài xế thứ 6 vì `6 / 8 = 0.75`. Với đặc tả `> 0.75`, bảng mở rộng ở tài xế thứ 7.

Đối với 1.000 tài xế, hai điều kiện cho cùng số ô cuối cùng là bảng **2048 ô**, vì hai chuỗi ngưỡng chỉ chênh ở các điểm load factor bằng đúng 0,75 (6, 12, 24, ...), còn đều phát triển gấp đôi và cuối cùng đạt 2048 ô. Điểm mở rộng `>`: 7, 13, 25, 49, 97, 193, 385, 769; điều kiện `>=` còn mở sớm một tài xế ở một số tầng. Có 8 lần mở rộng trong cả hai trường hợp.

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

Với đặc tả `> 0.75`, 100 tài xế mở rộng 5 lần, ở tài xế thứ 7, 13, 25, 49 và 97. Tổng số cặp được băm lại qua các lần resize là `7 + 13 + 25 + 49 + 97 = 191` cặp.

## 7. Gấp đôi hay cộng thêm 8 ô

Gấp đôi số ô tạo khoảng trống theo cấp số nhân, tăng dung lượng nhanh và duy trì ổn định hệ số tải trung bình. Chỉ cộng thêm 8 ô sẽ khiến nhiều lần mở rộng hơn và có thể duy trì load factor kém hiệu quả.

Tính với 1.000 tài xế và mở rộng `cap += 8`:

- Gấp đôi: 8 lần mở rộng, cuối cùng 2048 ô.
- Cộng 8: 166 lần mở rộng, cuối cùng 1336 ô.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| 6 tài xế | 8 ô, size 6, load factor 0.75 | Đạt |
| 7 tài xế | 16 ô, size 7, load factor 0.4375 | Đạt |
| Cập nhật tên 20 lần một tài xế | size không đổi, tên mới nhất được lưu | Đạt |
| 100 tài xế; mọi cặp tra đúng và đúng `_index` | 256 ô, size 100, 100/100 tra đúng, mọi cặp nằm đúng bucket | Đạt |
| Tra mã không có | `get` trả `default=None` hoặc giá trị mặc định truyền vào | Đạt |
