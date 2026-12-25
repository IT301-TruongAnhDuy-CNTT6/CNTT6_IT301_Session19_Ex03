# Phân tích lỗi: màn hình "Đơn ưu tiên" của khách VIP

## 1. Chạy tay find_phone(vip, "0988888888")

Với `vip = ["0901112233", "0912345678", "0938765432", "0977001122"]`, mã hiện tại khởi tạo `lo = 0`, `hi = len(phones) = 4`.

| Vòng | lo | hi | mid | phones[mid] | Quyết định |
|---|---:|---:|---:|---|---|
| 1 | 0 | 4 | 2 | `"0938765432"` | Nhỏ hơn `"0988888888"`, cập nhật `lo = 3` |
| 2 | 3 | 4 | 3 | `"0977001122"` | Nhỏ hơn `"0988888888"`, cập nhật `lo = 4` |
| 3 | 4 | 4 | 4 | Không có `phones[4]` | Truy cập `phones[4]` gây `IndexError` |

## 2. Dòng gây IndexError và câu hỏi soát lỗi

Dòng gây lỗi trực tiếp là `if phones[mid] == phone:` vì ở vòng 3, `mid = 4` nên chương trình cố đọc `phones[4]`. List có 4 phần tử nên chỉ số hợp lệ là từ `0` đến `3`.

Dòng khởi tạo sai là `hi = len(phones)`. Chỉ số cuối cùng phải là `len(phones) - 1`. Theo câu hỏi soát lỗi về phạm vi chỉ số, câu trả lời chuyển thành **Không** từ vòng 3: `mid = 4` nằm ngoài phạm vi `0` đến `len(phones) - 1`. Ở vòng 1 và vòng 2, `mid` lần lượt là `2` và `3`, vẫn hợp lệ. Các phép so sánh và cập nhật `lo = mid + 1` ở hai vòng này đều đúng; lỗi xuất hiện vì giá trị `hi` khởi tạo cho phép vòng lặp đi thêm một vòng ngoài phạm vi.

Khi tra một số có trong list, thuật toán gặp điều kiện bằng nhau tại một chỉ số hợp lệ và `return mid` ngay, nên kết thúc trước khi `mid` tăng đến `4`. Vì vậy lỗi biên có thể chưa xuất hiện với trường hợp tìm thấy.

## 3. List rỗng

Với `find_phone([], "0901112233")`, mã hiện tại đặt `lo = 0`, `hi = len(phones) = 0`. Điều kiện `lo <= hi` là `0 <= 0`, đúng, nên chương trình tính `mid = 0` rồi truy cập `phones[0]`. List rỗng không có chỉ số hợp lệ nào, vì vậy báo `IndexError` ngay ở vòng đầu tiên.

## 4. Kịch bản sau khi sửa dòng khởi tạo

Sau khi đổi thành `hi = len(phones) - 1`, kết quả của `priority_orders(orders, vip)` ở mã hiện tại (chưa sửa điều kiện `if`) là:

```python
['GH10052', 'GH10088']
```

Đơn bị thiếu là `GH10021`, của khách có số `0901112233` ở vị trí `0` trong list VIP. Hai đơn còn lại của khách VIP ở vị trí `3` và `1` vẫn được thêm vào kết quả.

## 5. Lỗi làm mất khách ở vị trí 0

Dòng gây lỗi là `if find_phone(vip_phones, phone):`. Khi tra `0901112233`, hàm `find_phone` trả về vị trí `0`. Trong Python, giá trị số `0` được xem là `False` trong điều kiện `if`, nên chương trình không chạy `result.append(code)` và bỏ đơn `GH10021`. Các vị trí `1`, `2`, `3` là giá trị khác `0` nên được xem là `True`.

## 6. Điều kiện đúng

Điều kiện đúng là `if find_phone(vip_phones, phone) is not None:`. Cách kiểm tra này phân biệt rõ hai trường hợp: tìm thấy thì nhận được một chỉ số (kể cả `0`), không tìm thấy thì nhận `None`.

Không dùng `if find_phone(...) >= 0` vì khi không tìm thấy, hàm trả về `None`; phép so sánh `None >= 0` gây `TypeError` trong Python 3. So sánh tường minh với `None` là phù hợp với giá trị trả về đã quy định.

## 7. Độ phức tạp

Với `m` đơn hàng và `n` số điện thoại VIP, mỗi lần gọi `find_phone` dùng tìm kiếm nhị phân nên tốn `O(log n)` thời gian. `priority_orders` gọi hàm này một lần cho mỗi đơn, do đó độ phức tạp thời gian là `O(m log n)` (trường hợp list VIP rỗng, mỗi lần kiểm tra kết thúc ngay và tổng thời gian là `O(m)`).

Nếu dùng tìm kiếm tuần tự cho từng đơn, mỗi đơn có thể phải so sánh với tối đa `n` số VIP, nên tổng thời gian là `O(mn)`. Tìm kiếm nhị phân hiệu quả hơn khi list VIP đã được sắp xếp tăng dần.

## 8. Bộ dữ liệu thử

Dùng list VIP `['0901112233', '0912345678', '0938765432', '0977001122']` cho các trường hợp có dữ liệu. Kết quả thật được ghi nhận sau khi chạy hàm đã sửa.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `find_phone([], '0901112233')` – list VIP rỗng | `None` | `None` |
| `find_phone(vip, '0800000000')` – số nhỏ hơn mọi số VIP | `None` | `None` |
| `find_phone(vip, '0988888888')` – số lớn hơn mọi số VIP | `None` | `None` |
| `find_phone(vip, '0901112233')` – số ở vị trí `0` | `0` | `0` |
| `find_phone(vip, '0977001122')` – số ở vị trí cuối (`3`) | `3` | `3` |
