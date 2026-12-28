# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

List ban đầu: [259, 99, 149, 389, 129, 99, 459, 75, 199]

| Lượt | min_index | List sau lượt |
|---|---|---|
| i = 0 | 7 (giá 75) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| i = 1 | 1 (giá 99) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| i = 2 | 5 (giá 99) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

Sau 3 lượt, `prices[:3]` là `[75, 99, 99]` nên dải Giá tốt hiện đúng. Nhưng trang shop vẫn lỗi vì hàm trả về lát cắt của chính list `prices`, và list đó đã bị sửa tại chỗ: các phần tử bị đổi chỗ ở vị trí 0, 2, 7 nên trang gốc không còn theo thứ tự đăng bán.

## 2. Lỗi đổi list gốc

Dòng 9 `prices[i], prices[min_index] = prices[min_index], prices[i]` sửa trực tiếp list được truyền vào. Cách sửa: chép list trước (`result = prices[:]`) rồi chạy Selection sort trên `result`, trả về `result[:k]`. Như vậy vẫn dùng đúng giải thuật và `prices` gốc không đổi.

## 3. Lỗi với k âm

Với `k = -2`, `range(-2)` rỗng nên vòng `for` chạy 0 lượt, không có phép so sánh nào. Sau đó `prices[:-2]` bỏ hai phần tử cuối và trả về các phần tử còn lại (7 giá trong ví dụ, do list đã bị các lần gọi trước sửa thành `[75, 99, 99, 389, 129, 149, 459, 259, 199]`). Với `k = 0`, vòng lặp cũng chạy 0 lượt nhưng `prices[:0]` luôn là `[]`, nên tình cờ đúng dù chưa kiểm tra `k <= 0`.

## 4. Lỗi khi k lớn hơn số món

List có 4 món, `k = 10`: vòng ngoài `range(10)` chạy tới `i = 4` (lượt thứ 5). Lúc này `min_index = 4`, vòng trong `range(5, 4)` rỗng, rồi dòng 9 truy cập `prices[4]` trên list chỉ có chỉ số 0..3 nên gây `IndexError: list index out of range`. Nguyên nhân là vòng lặp không giới hạn theo độ dài list. Cách sửa: `k = min(k, len(result))` trước khi lặp.

## 5. Số phép so sánh của k lượt

Lượt `i` tốn `n - 1 - i` phép so sánh, tổng cộng:

`(n - 1) + (n - 2) + ... + (n - k) = k * (2n - k - 1) / 2`

Với n = 2000, k = 5: 1999 + 1998 + 1997 + 1996 + 1995 = 9985 phép so sánh. Xếp cả list bằng Selection sort tốn n * (n - 1) / 2 = 2000 * 1999 / 2 = 1.999.000 phép so sánh, nhiều hơn khoảng 200 lần.

## 6. Khi nào chạy k lượt

Nên chạy k lượt khi k nhỏ hơn nhiều so với n, ví dụ dải Giá tốt chỉ cần k = 3 đến 6 trên shop hàng nghìn món. Hai cách tốn số phép so sánh như nhau khi k = n - 1 hoặc k = n (lượt cuối của Selection sort trên cả list vốn tốn 0 phép so sánh, nên k = n - 1 đã bằng xếp cả list); khi k lớn hơn n thì cũng chỉ chạy tối đa n lượt. Về lý thuyết nếu được dùng `sorted()` thì xếp cả list O(n log n) sẽ nhanh hơn khi k gần n, nhưng đề bài không cho phép.

## 7. Bộ nhớ phụ

Sau khi sửa, hàm chép toàn bộ list nên bộ nhớ phụ là O(n), thêm vài biến đếm O(1); lát cắt trả về tốn thêm O(k). Có thể giữ list gốc mà không chép cả list bằng cách chỉ giữ một list kết quả k phần tử và mỗi lượt quét `prices` để chọn giá nhỏ nhất chưa được lấy (đánh dấu vị trí đã lấy), hoặc thực hiện hoán đổi trên `prices` rồi hoán đổi ngược lại theo thứ tự để khôi phục, chỉ tốn O(k) bộ nhớ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `cheapest_k([], 3)` | `[]` | `[]` |
| `k = 0`: `cheapest_k([3, 1, 2], 0)` | `[]` | `[]` |
| `k` âm: `cheapest_k([3, 1, 2], -2)` | `[]` | `[]` |
| `k` lớn hơn số món: `cheapest_k([120, 80, 95, 60], 10)` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| Giá trùng nhau: `cheapest_k([259, 99, 149, 389, 129, 99, 459, 75, 199], 3)` | `[75, 99, 99]` | `[75, 99, 99]` |
