# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price: int`, `percent: int` | Giá sau giảm (`int`), làm tròn xuống nghìn đồng, tối thiểu `1000` | Bẫy 1 (`percent` ngoài `1..90`): ném `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; Bẫy 2 (làm tròn): luôn làm tròn xuống; Bẫy 3 (giá sàn): kết quả `< 1000` trả về `1000` |
| `apply_discount_in_place(prices, percent)` | `prices: list[int]`, `percent: int` | `None` (sửa trực tiếp các phần tử trong `prices`) | Bẫy 1 (`percent` sai & `prices` không rỗng): ném `ValueError`; Bẫy 5: luôn trả về `None`, với `[]` không làm gì và trả về `None` |
| `discounted_copy(prices, percent)` | `prices: list[int]`, `percent: int` | `list[int]` mới chứa giá sau giảm theo đúng thứ tự | Bẫy 1 (`percent` sai & `prices` không rỗng): ném `ValueError`; Bẫy 4: `prices` gốc giữ nguyên; với `[]` trả về `[]` |
| `total_after_discount(prices, percent)` | `prices: list[int]`, `percent: int` | Tổng tiền (`int`) sau giảm của mọi sản phẩm | Bẫy 1 (`percent` sai & `prices` không rỗng): ném `ValueError`; với `[]` trả về `0` |

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức chỉ dùng phép tính số nguyên:
- `new_price = (price * (100 - percent) // 100000) * 1000`
- Nếu `new_price < 1000` thì trả về `1000`.

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | `259000 * 85 / 100 = 220150` | `220000` |
| 99.000 | `99000 * 85 / 100 = 84150` | `84000` |
| 1.500 | `1500 * 85 / 100 = 1275` | `1000` |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử ban đầu có `prices ---> [259000, 99000, 1490000, 1500]`:

- **Sau `apply_discount_in_place(prices, 15)`**: chỉ có **1 list** duy nhất trong bộ nhớ, `prices` vẫn trỏ tới chính list đó nhưng các giá trị bên trong đã bị ghi đè:
  ```text
  prices ---> [220000, 84000, 1266000, 1000]   (trả về None)
  ```
- **Sau `preview = discounted_copy(prices, 15)`**: có **2 list** trong bộ nhớ, `prices` trỏ tới list gốc, `preview` trỏ tới list mới:
  ```text
  prices  ---> [259000, 99000, 1490000, 1500]
  preview ---> [220000, 84000, 1266000, 1000]
  ```
- **Sau `total = total_after_discount(prices, 15)`**: chỉ có **1 list** gốc trong bộ nhớ, `total` chỉ là một số nguyên:
  ```text
  prices ---> [259000, 99000, 1490000, 1500]
  total  ---> 1571000 (int)
  ```

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | $O(1)$ | $O(1)$ |
| `apply_discount_in_place` | $O(n)$ | $O(1)$ |
| `discounted_copy` | $O(n)$ | $O(n)$ |
| `total_after_discount` | $O(n)$ | $O(1)$ |

- Với gian hàng 200.000 sản phẩm, hàm tạo thêm 200.000 phần tử là **`discounted_copy`**.
- Vì sao màn hình "Áp dụng" không dùng `discounted_copy` rồi gán đè:
  - Dùng `discounted_copy` sẽ cấp phát thêm một list mới 200.000 phần tử (bộ nhớ phụ $O(n)$), gây tốn RAM không cần thiết; ngoài ra nếu nơi khác vẫn đang giữ tham chiếu tới list `prices` cũ thì việc gán đè biến cục bộ sẽ không cập nhật list gốc.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

- Với gian hàng 200.000 sản phẩm, phép kiểm tra `percent` trong `discounted_price` chạy **200.000 lần** trong `discounted_copy`.
- Phép kiểm tra này **không làm đổi Big-O**: mỗi lần kiểm tra là $O(1)$, tổng cộng $200.000 \times O(1) = O(n)$ (vẫn tuyến tính theo $n$).
- Nếu `percent` sai, hàm `apply_discount_in_place` **không** để lại list bị giảm giá một nửa. Vì ngay ở lượt đầu tiên (`i = 0`), `discounted_price(prices[0], percent)` được gọi và ném `ValueError` trước khi lệnh gán `prices[0] = ...` kịp thực thi, nên vòng lặp dừng ngay lập tức và chưa phần tử nào bị sửa.
