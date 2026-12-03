
PHÂN TÍCH LỖI HÀM TIẾT KIỆM ONLINE

1. Phân tích lỗi tính lãi kép

Hàm balance_after ban đầu có đoạn code:

```python
return balance_after(principal, rate, years - 1) + principal * rate // 100
```

Lỗi nằm ở chỗ chương trình luôn tính lãi dựa trên số tiền gửi ban đầu (principal), không tính lãi trên số dư đã được cộng lãi từ năm trước.

Vì vậy, chương trình đang tính lãi đơn thay vì lãi kép.

Cách sửa:

```python
previous_balance = balance_after(principal, rate, years - 1)
interest = previous_balance * rate // 100
return previous_balance + interest
```

Sau khi sửa, tiền lãi mỗi năm được tính trên số dư đầu năm trước đó.

2. Phân tích trường hợp cơ sở của balance_after

Hàm ban đầu sử dụng:

```python
if years == 1:
    return principal + principal * rate // 100
```

Điều kiện này bỏ sót trường hợp years = 0.

Khi người dùng rút tiền ngay, hàm tiếp tục gọi đệ quy với years = -1, -2, -3... dẫn đến RecursionError.

Cách sửa:

```python
if years == 0:
    return principal
```

Khi chưa gửi đủ một năm, số dư vẫn bằng số tiền gửi ban đầu và chưa có lãi.

3. Phân tích lỗi hàm history

Hàm ban đầu:

```python
return history(principal, rate, years - 1).append(balance_after(principal, rate, years))
```

Lỗi do phương thức append() chỉ thêm phần tử vào danh sách và trả về None.

Vì vậy, hàm history trả về None thay vì danh sách số dư.

Khi tầng đệ quy tiếp theo gọi append() trên kết quả None sẽ phát sinh AttributeError.

Cách sửa:

```python
result = history(principal, rate, years - 1)
result.append(balance_after(principal, rate, years))
return result
```

Như vậy, chương trình thêm số dư cuối năm vào danh sách rồi trả về danh sách cho tầng gọi trước.

4. Kết quả tính lãi kép

Dữ liệu đầu vào:

- Số tiền gửi: 10.000.000đ
- Lãi suất: 6%/năm
- Thời gian: 3 năm

Bảng tính:

| Năm | Số dư đầu năm | Tiền lãi | Số dư cuối năm |
|---|---:|---:|---:|
| 0 | 10.000.000 | 0 | 10.000.000 |
| 1 | 10.000.000 | 600.000 | 10.600.000 |
| 2 | 10.600.000 | 636.000 | 11.236.000 |
| 3 | 11.236.000 | 674.160 | 11.910.160 |

Kết quả sau 3 năm là 11.910.160đ.

5. Kết quả lịch sử số dư

Lịch sử số dư từ năm 0 đến năm 3:

```python
[10000000, 10600000, 11236000, 11910160]
```

Danh sách bao gồm số tiền gửi ban đầu và số dư cuối mỗi năm.

6. Độ phức tạp

Hàm balance_after:

- Thời gian: O(n).
- Bộ nhớ phụ: O(n) do sử dụng đệ quy.

Hàm history:

- Thời gian: O(n²) với cách triển khai hiện tại vì mỗi tầng gọi lại balance_after.
- Bộ nhớ phụ: O(n) cho ngăn xếp đệ quy và danh sách kết quả.

Trong đó n là số năm gửi tiết kiệm.

7. Kết quả kiểm thử

| STT | Trường hợp | Kết quả mong đợi |
|---|---|---|
| 1 | Gửi 10 triệu, lãi 6%, sau 1 năm | 10.600.000đ |
| 2 | Gửi 10 triệu, lãi 6%, sau 3 năm | 11.910.160đ |
| 3 | Lịch sử số dư sau 3 năm | [10000000, 10600000, 11236000, 11910160] |
| 4 | Rút ngay sau 0 năm | 10.000.000đ |

8. Kết quả chạy chương trình

```text
Gửi 10.000.000đ, lãi 6%/năm, sau 1 năm: 10600000
Gửi 10.000.000đ, lãi 6%/năm, sau 3 năm: 11910160
Lịch sử 3 năm: [10000000, 10600000, 11236000, 11910160]
Rút ngay trong năm đầu (0 năm): 10000000
```

9. Kết luận

Đã xác định và sửa được ba lỗi chính:

- Sửa cách tính lãi từ lãi đơn thành lãi kép.
- Bổ sung trường hợp cơ sở years == 0.
- Sửa lỗi append() trả về None trong hàm history.

Sau khi sửa, chương trình tính đúng số dư qua từng năm, tạo được danh sách lịch sử số dư và xử lý chính xác trường hợp rút tiền ngay sau 0 năm.
