# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

List ban đầu: `[A, B, C, D, E, F]`, chỉ số từ 0 đến 5.

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| pop(0) | B: 1→0, C: 2→1, D: 3→2, E: 4→3, F: 5→4 | 5 | 6 |
| pop(5) | Không có | 0 | 1 |
| insert(0, x) | A: 0→1, B: 1→2, C: 2→3, D: 3→4, E: 4→5, F: 5→6 | 6 | 5 |
| insert(6, x) | Không có | 0 | -1 |

```text
Ban đầu:      [A, B, C, D, E, F]
pop(0):       [B, C, D, E, F]       (dịch trái 5)
pop(5):       [A, B, C, D, E]       (không dịch)
insert(0, x): [x, A, B, C, D, E, F] (dịch phải 6)
insert(6, x): [A, B, C, D, E, F, x] (không dịch)
```

Công thức pop đúng là `n - i - 1`, mã cũ thiếu `- 1`. Công thức insert đúng là `n - i`, mã cũ trừ thừa 1.

## 2. pop(-1)

Mã cũ tính `6 - (-1) = 7`. Chỉ số -1 phải đổi thành `-1 + 6 = 5`. Công thức đúng cho kết quả `6 - 5 - 1 = 0`.

## 3. insert(99, x)

Chỉ số 99 được kẹp về 6 nhưng mã cũ tính `6 - 6 - 1 = -1`. Công thức đúng là `6 - 6 = 0`. Với chỉ số âm, cộng n trước rồi kẹp vào đoạn [0, n].

## 4. queue_cost: vì sao gấp đôi; công thức đóng

Mã cũ giữ nguyên kích thước hàng và dùng công thức pop sai, nên tính k*n. Thực tế hàng ngắn đi sau mỗi lần lấy. Đặt k = min(k, n).

Tổng đúng: S = (n-1) + (n-2) + ... + (n-k) = k*(2*n-k-1)/2.

Khi k = n: S = n*(n-1)/2. Mã cũ tính n*n, gần gấp đôi tổng đúng khi n lớn.

Ví dụ n = 5, k = 3: 4 + 3 + 2 = 9.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

- pop(0): 200000*199999/2 = 19.999.900.000 tham chiếu dịch, O(n²).
- reverse() rồi pop(): đảo hàng cần 100.000 lần hoán đổi cặp, tương ứng 200.000 vị trí tham chiếu được ghi lại; các lần pop() không dịch dồn tham chiếu nào. Tổng thời gian O(n).

Đảo hàng rồi lấy cuối vẫn giữ thứ tự FIFO. Chi phí đảo là hoán đổi, không phải dịch dồn như pop(0).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| shift_cost("pop", 0, 0) | ValueError("chỉ số không hợp lệ") | Đúng |
| shift_cost("pop", 6, -6) | 5 | 5 |
| shift_cost("insert", 6, -99) | 6 | 6 |
| queue_cost(5, 9) | 10 | 10 |
