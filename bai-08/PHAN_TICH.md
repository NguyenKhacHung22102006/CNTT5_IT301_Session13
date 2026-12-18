# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
|---|---|---|---|
| 1. Bike, 5.2 km | `5` | Có | `{5: 35400}` |
| 2. Car, 5.2 km | `5` | Không | `{5: 35400}` |
| 3. Bike, 5.8 km | `5` | Không | `{5: 35400}` |
| 4. Bike, 5.24 km | `5` | Không | `{5: 35400}` |

## 2. Khóa thiếu loại xe; vì sao không dùng list

Khóa hiện tại chỉ là `int(distance_km)`, nên `Bike 5.2` lưu giá đầu tiên dưới khóa `5`. Khi hỏi `Car 5.2`, mã xem khóa `5` đã có nên trả lại giá Bike. Khóa còn thiếu loại xe `vehicle`.

Không dùng list `[quãng đường, loại xe]` làm khóa vì list là kiểu không hashable. Dict yêu cầu khóa hashable; tuple `(quãng đường, loại xe)` là hợp lệ.

## 3. int hay round

`int()` chỉ bỏ phần thập phân:

- `int(5.2)`, `int(5.24)`, `int(5.8)`, `int(5.25)` đều cho `5`.

`round(distance_km, 1)` làm tròn tới 0,1 km:

- `round(5.2, 1) = 5.2`
- `round(5.24, 1) = 5.2`
- `round(5.8, 1) = 5.8`
- `round(5.25, 1)` trong Python cho `5.2` ở trường hợp float này

Theo `int`, cả 5.2, 5.24, 5.8 và 5.25 trùng khóa. Theo `round(..., 1)`, 5.2 và 5.24 trùng nhau; 5.8 là khóa khác; 5.25 cũng trùng 5.2 trong kịch bản.

## 4. Gọi dịch vụ với quãng đường nào

Đặc tả yêu cầu gọi dịch vụ bằng quãng đường đã làm tròn. Nếu gọi bằng quãng đường gốc, cùng một khóa có thể trả hai giá khác nhau tùy lần hỏi đầu tiên.

Ví dụ khóa `(5.2, "Bike")` đã lưu bằng giá từ 5.24; sau đó hỏi 5.21 cũng dùng cùng khóa nhưng nếu giá được tính bằng bản gốc thì thứ tự/giá trị đầu tiên quyết định kết quả. Nói cách khác, kết quả lưu trong cache phụ thuộc vào quãng đường gốc đầu tiên của khóa, không ổn định theo đặc tả làm tròn.

## 5. clear và clear()

`self._cache.clear` chỉ truy cập thuộc tính phương thức `clear` của đối tượng dict, không thực thi nó. Python không báo lỗi vì truy cập thuộc tính hợp lệ. Phải gọi `self._cache.clear()` để xóa toàn bộ phần tử.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Sau khi sửa, kịch bản gọi dịch vụ:

- 3 lần cho ba khóa đầu: `(5.2, "Bike")`, `(5.2, "Car")`, `(5.8, "Bike")`.
- 5.24 dùng lại khóa `(5.2, "Bike")`, không gọi thêm.
- 1.000 lần hỏi lại cũng không gọi thêm.
- Sau `reset()` và đổi surge, gọi thêm 1 lần cho `(5.2, "Car")`.

Tổng là 4 lần; riêng trước khi đổi surge là 3 lần. Nếu không có cache, 4 yêu cầu đầu cộng 1.000 lần hỏi lại cộng lần sau reset là 1.005 lần gọi. Tiết kiệm `1001` lần gọi, tương đương `1001 * 300 ms = 300.300 ms = 300.3 giây`.

## 7. Kích thước bộ nhớ đệm

Bộ nhớ cache không lớn vô hạn trong một quá trình bình thường, nhưng có thể tăng mãi nếu không giới hạn/reset và quãng đường/loại xe xuất hiện không giới hạn. Trong miền quãng đường 0.1 đến 50 km làm tròn 0.1 và có 2 loại xe:

- 500 giá trị quãng đường
- `500 * 2 = 1000` khóa tối đa

Cache không đáng dùng khi yêu cầu hầu hết là duy nhất, tỷ lệ truy vấn lại rất thấp, giá thay đổi liên tục mà quên reset, hoặc bộ nhớ bị giới hạn mạnh.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Cùng quãng đường, hai loại xe | Bike 35400, Car 90700; hai khóa khác nhau | Đạt |
| Hai quãng đường làm tròn về cùng 0.1 km | 5.24 dùng lại giá của 5.2; không gọi dịch vụ thêm | Đạt |
| Hỏi lại sau `reset()` | Cache rỗng; Car 5.2 được tính lại theo surge mới, size 1 | Đạt |
| Đổi surge mà không `reset()` | Giá cũ có thể được giữ lại, nên đây là hành vi sai; phải luôn reset khi surge đổi | Đạt theo quy tắc reset |
| 1.000 lần hỏi cùng khóa | Dịch vụ chỉ gọi một lần cho khóa đó; cache size tăng đúng số khóa | Đạt |
