# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

Xét list ban đầu `["A", "B", "C", "D", "E", "F"]`, các chỉ số từ 0 đến 5. Mỗi mũi tên biểu diễn vị trí cũ → vị trí mới của một tham chiếu.

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---:|---:|
| pop(0) | B: 1→0; C: 2→1; D: 3→2; E: 4→3; F: 5→4 | 5 | 6 |
| pop(5) | Không có | 0 | 1 |
| insert(0, x) | A: 0→1; B: 1→2; C: 2→3; D: 3→4; E: 4→5; F: 5→6 | 6 | 5 |
| insert(6, x) | Không có | 0 | -1 |

```text
pop(0):       [A, B, C, D, E, F] → [B, C, D, E, F]
pop(5):       [A, B, C, D, E, F] → [A, B, C, D, E]
insert(0, x): [A, B, C, D, E, F] → [x, A, B, C, D, E, F]
insert(6, x): [A, B, C, D, E, F] → [A, B, C, D, E, F, x]
```

Công thức đúng của pop là `n - i - 1`, mã cũ dùng `n - i` nên thừa 1. Công thức đúng của insert là `n - i`, mã cũ dùng `n - i - 1` nên thiếu 1 (với chỉ số đã chuẩn hóa).

## 2. pop(-1)

Với n = 6, mã cũ kiểm tra `-6 <= -1 < 6` nên cho qua, sau đó tính `6 - (-1) = 7`. Chỉ số âm -1 phải được đổi thành `-1 + 6 = 5`. Áp dụng công thức đúng: `6 - 5 - 1 = 0`. Lấy phần tử cuối không làm dịch các tham chiếu còn lại.

## 3. insert(99, x)

Mã cũ kẹp 99 về 6 nhưng dùng công thức sai `6 - 6 - 1 = -1`. Công thức đúng là `6 - 6 = 0`. Với chỉ số âm, cộng n trước rồi kẹp vào [0, n]; ví dụ `-99 + 6 = -93`, kẹp về 0, chi phí bằng 6.

## 4. queue_cost: vì sao gấp đôi; công thức đóng

Mã cũ tính `k * n` vì `shift_cost("pop", n, 0)` trả về n và không cập nhật độ dài hàng. Thực tế lần thứ t dịch `n - t - 1` tham chiếu. Đặt `m = min(k, n)` với n, k không âm:

```text
S = (n - 1) + (n - 2) + ... + (n - m)
  = m * (2 * n - m - 1) // 2
```

Khi k = n, `S = n(n - 1) / 2`, trong khi mã cũ tính `n²`. Tỷ lệ là `2n/(n - 1)` với n > 1, gần 2 khi n lớn. Với n = 200.000, mã cũ cho 40.000.000.000, đúng là 19.999.900.000. Hàm ước lượng dùng công thức đóng nên có thời gian O(1) và bộ nhớ phụ O(1) trong mô hình phép toán số nguyên đơn vị.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

| Cách phục vụ | Chi phí tham chiếu | Big-O thời gian |
|---|---|---|
| pop(0) liên tiếp | 19.999.900.000 lượt dịch | O(n²) |
| reverse() một lần, rồi pop() liên tiếp | 100.000 cặp hoán đổi (200.000 vị trí tham chiếu được ghi lại); 0 lượt dịch do pop() | O(n) |

Đảo list tại chỗ đổi thứ tự để người đầu hàng cũ trở thành phần tử cuối. Mỗi `pop()` sau đó lấy đúng người theo FIFO và không dịch các phần tử còn lại. Hoán đổi khi đảo khác với dịch tham chiếu khi pop(0); nếu tính cả các vị trí được ghi lại khi đảo, chi phí là 200.000. Cả hai cách dùng O(1) bộ nhớ phụ khi thao tác tại chỗ. So sánh bỏ qua chi phí cấp phát lại bộ nhớ của list.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| List rỗng: `shift_cost("pop", 0, 0)`; `shift_cost("insert", 0, 0)`; `queue_cost(0, 3)` | `ValueError("chỉ số không hợp lệ")`; 0; 0 | Đạt |
| `shift_cost("pop", 6, -6)` | 5 | Đạt |
| `shift_cost("insert", 6, -99)` | 6 | Đạt |
| `queue_cost(5, 9)` | 10 | Đạt |

Kết quả kiểm thử: 4 test gốc đều đạt.
