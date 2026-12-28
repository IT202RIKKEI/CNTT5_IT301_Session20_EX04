# Phân tích lỗi: cước giao theo khối lượng

## 1. Bảng tra chín kiện

Với `LIMITS = [500, 1000, 2000, 5000]` và `FEES = [22000, 27000, 33000, 45000, 60000]`:

| Khối lượng (g) | `bisect_right` | `bisect_left` | Cước mã lỗi cũ (`bisect_right`, chưa chặn) | Cước đúng (mã đã sửa) |
|---|---|---|---|---|
| 350 | 0 | 0 | 22.000 đ | 22.000 đ |
| 500 | 1 | 0 | 27.000 đ | 22.000 đ |
| 501 | 1 | 1 | 27.000 đ | 27.000 đ |
| 1000 | 2 | 1 | 33.000 đ | 27.000 đ |
| 2000 | 3 | 2 | 45.000 đ | 33.000 đ |
| 5000 | 4 | 3 | 60.000 đ | 45.000 đ |
| 7200 | 4 | 4 | 60.000 đ | 60.000 đ |
| 0 | 0 | 0 | 22.000 đ | `Khối lượng không hợp lệ: 0` |
| -50 | 0 | 0 | 22.000 đ | `Khối lượng không hợp lệ: -50` |

*(Ghi chú: trong đoạn mã bạn gửi hiện tại đã dùng `bisect_left` và có `if weight < 1:`, nên khi chạy thực tế sẽ ra đúng cột cuối cùng.)*

## 2. Vì sao kiện 500 g lên mức trên

- Theo nghiệp vụ, mỗi mức cước tính **"đến" ngưỡng (bao gồm cả ngưỡng)**, nghĩa là kiện đúng `500 g` vẫn thuộc mức 0 (`<= 500 g`, giá `22.000 đ`).
- Tuy nhiên, `bisect_right(LIMITS, x)` trả về vị trí chèn **ngay bên phải (phía sau)** mọi phần tử bằng `x` trong `LIMITS`.
- Do đó, khi `weight = 500`, `bisect_right([500, 1000, 2000, 5000], 500)` trả về chỉ số `1` (đứng sau `500`), làm chương trình lấy `FEES[1] = 27.000 đ` thay vì `FEES[0] = 22.000 đ`. Tình trạng tương tự cũng xảy ra ở tất cả các mốc biên `1000`, `2000`, `5000`.

## 3. Vì sao kiểm thử trước không lộ lỗi

- Với mọi khối lượng **không nằm đúng trên các mốc ngưỡng** trong `LIMITS` (ví dụ `350`, `501`, `7200`), `bisect_left` và `bisect_right` luôn trả về cùng một chỉ số.
- Nếu bộ kiểm thử trước đó chỉ chọn các giá trị nằm giữa khoảng (hoặc lớn hơn mốc cuối) mà bỏ qua **giá trị biên** (`500`, `1000`, `2000`, `5000`) và **dữ liệu không hợp lệ** (`0`, `-50`), lỗi sẽ không bao giờ lộ ra.

## 4. Chọn `bisect_left` hay `bisect_right`

- Chọn **`bisect_left`**.
- Vì `bisect_left(LIMITS, weight)` trả về vị trí chèn **bên trái (đầu tiên)** của `weight`:
  - Nếu `weight <= 500`: chỉ số là `0` → `FEES[0]` (`22.000 đ`).
  - Nếu `500 < weight <= 1000`: chỉ số là `1` → `FEES[1]` (`27.000 đ`).
  - Nếu `1000 < weight <= 2000`: chỉ số là `2` → `FEES[2]` (`33.000 đ`).
  - Nếu `2000 < weight <= 5000`: chỉ số là `3` → `FEES[3]` (`45.000 đ`).
  - Nếu `weight > 5000`: chỉ số là `4` → `FEES[4]` (`60.000 đ`).

## 5. Chặn khối lượng không dương

- Hàm `bisect_left` hay `bisect_right` đều chỉ tìm vị trí chèn theo thứ tự số học, không tự kiểm tra tính hợp lệ của nghiệp vụ. Nếu không chặn trước, `0` hoặc `-50` đều nhỏ hơn `500` nên trả về chỉ số `0` và bị tính cước `22.000 đ`.
- Thêm điều kiện kiểm tra ngay đầu hàm:
  ```python
  if weight < 1:
      return f"Khối lượng không hợp lệ: {weight}"