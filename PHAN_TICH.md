# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Dữ liệu: keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"] (len(keys) = 7), target = "KH03".

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | "KH03" | 7 | keys[3] == "KH03" nên return 3 ngay lập tức |

- Kết quả trả về của mã hiện tại là 3.
- Kết quả đúng phải là 1 (chỉ số đầu tiên xuất hiện "KH03").

## 2. Lỗi làm thiếu đơn

- Dòng gây lỗi trong insert_position là:
  python
  if keys[mid] == target:
      return mid
  
- Lỗi này trái với bước 3 của giải thuật vị trí chèn: không được dừng khi bằng nhau, mà khi keys[mid] >= target phải ghi ket_qua = mid rồi tiếp tục tìm về bên trái (hi = mid - 1).
- Tra "KH01" vẫn đúng vì "KH01" chỉ có duy nhất một đơn trong orders (ở chỉ số 0), nên bất kỳ lần dừng nào khi bằng nhau cũng trúng đúng đơn đó.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

Với orders gồm 7 phần tử (len(keys) = 7), insert_position(keys, "KH07") trả về i = 5.

| Vòng | i | keys[i] | Điều kiện keys[i] == "KH07" | Hành động |
|---|---|---|---|---|
| 1 | 5 | "KH07" | Đúng | Thêm "GH10160" vào result, tăng i = 6 |
| 2 | 6 | "KH07" | Đúng | Thêm "GH10194" vào result, tăng i = 7 |
| 3 | 7 | *(không tồn tại)* | Lỗi IndexError: list index out of range | Chương trình dừng khi đọc keys[7] |

## 4. Lỗi IndexError và điều kiện while đúng

- Lỗi IndexError chỉ xảy ra với khách có đơn ở cuối list (hoặc khách lớn hơn mọi mã trong list) vì khi duyệt qua phần tử cuối cùng (chỉ số len(keys) - 1), i tăng lên bằng len(keys). Lúc này vòng lặp không kiểm tra biên nên vẫn cố truy cập keys[len(keys)], vượt quá chỉ số hợp lệ của list.
- Điều kiện while đúng:
  python
  while i < len(keys) and keys[i] == customer:
  
- Thứ tự hai vế rất quan trọng nhờ cơ chế **đánh giá ngắn mạch (short-circuit evaluation)** của toán tử and: Python sẽ kiểm tra i < len(keys) trước. Nếu i >= len(keys) (đã đi qua cuối list), biểu thức lập tức trả về False và không thực thi vế keys[i] == customer, giúp tránh được IndexError. Nếu đảo ngược thứ tự, Python sẽ đọc keys[i] trước rồi mới kiểm tra i, vẫn gây lỗi.

## 5. Chạy tay bản đã sửa

Chạy tay insert_position(keys, "KH03") với keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"], target = "KH03":

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | "KH03" | 3 | keys[3] >= "KH03" → ghi ket_qua = 3, hi = 2 |
| 2 | 0 | 2 | 1 | "KH03" | 1 | keys[1] >= "KH03" → ghi ket_qua = 1, hi = 0 |
| 3 | 0 | 0 | 0 | "KH01" | 1 | keys[0] < "KH03" → lo = 1 |
| 4 | 1 | 0 | - | - | 1 | lo > hi, dừng vòng lặp, trả về 1 |

## 6. Số bước của orders_of

- Với n đơn và khách có k đơn:
  - Tạo list keys: $O(n)$.
  - Gọi insert_position(keys, customer): $O(\log n)$.
  - Vòng while thu thập k đơn: $O(k)$.
- Tổng số bước (nếu chỉ tính phần tìm kiếm và lấy đơn khi keys đã có sẵn) là $O(\log n + k)$. So với việc duyệt tuyến tính cả list ($O(n)$), cách này nhanh hơn rõ rệt khi k nhỏ hơn nhiều so với n và keys được duy trì sẵn.

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Dùng hai lần tìm nhị phân dạng vị trí chèn:
- left = insert_position(keys, customer) (vị trí đầu tiên có keys[i] >= customer, tức bisect_left).
- right = upper_position(keys, customer) (vị trí đầu tiên có keys[i] > customer, tức bisect_right).

Công thức số đơn của khách:
$$\text{so\_don} = \text{right} - \text{left}$$

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| orders = [], customer = "KH01" | [] | [] |
| orders = ORDERS, customer = "KH00" (nhỏ hơn mọi mã) | [] | [] |
| orders = ORDERS, customer = "KH99" (lớn hơn mọi mã) | [] | [] |
| orders = ORDERS, customer = "KH03" (nhiều đơn ở giữa) | ['GH10047', 'GH10052', 'GH10088'] | ['GH10047', 'GH10052', 'GH10088'] |
| orders = ORDERS, customer = "KH07" (nhiều đơn ở cuối) | ['GH10160', 'GH10194'] | ['GH10160', 'GH10194'] |
[cite: 4]