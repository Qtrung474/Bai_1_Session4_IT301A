# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | months_to_goal(1.800.000, 5.000.000, 800.000) | Lỗi từ tầng dưới |
| 2 | 1.800.000 | months_to_goal(2.600.000, 5.000.000, 800.000) | Lỗi từ tầng dưới |
| 3 | 2.600.000 | months_to_goal(3.400.000, 5.000.000, 800.000) | Lỗi từ tầng dưới |
| 4 | 3.400.000 | months_to_goal(4.200.000, 5.000.000, 800.000) | Lỗi TypeError khi tính None + 1 |
| 5 | 4.200.000 | months_to_goal(5.000.000, 5.000.000, 800.000) | None (tính 0 + 1 nhưng quên return) |
| 6 | 5.000.000 | Không gọi tiếp (đạt balance == goal) | 0 |

Tầng trả về None và lý do; vì sao lỗi là TypeError:
- Tầng 5 (balance = 4.200.000) trả về None vì dòng `months_to_goal(balance + monthly, goal, monthly) + 1` thiếu từ khóa return, nên chạy xong Python mặc định trả về None.
- Lỗi là TypeError vì khi quay về tầng 4, chương trình lấy giá trị tầng 5 trả về (là None) đem cộng với 1 (None + 1), mà Python không hỗ trợ cộng kiểu NoneType với int.

## 2. Điều kiện balance == goal và cơ sở đúng

Với số dư 0đ, mục tiêu 1.000.000đ, góp 300.000đ mỗi tháng, giá trị balance lần lượt là 0, 300.000, 600.000, 900.000, 1.200.000, 1.500.000... nhảy vượt qua 1.000.000 nên điều kiện balance == goal không bao giờ đúng.

Khi đó hàm cứ gọi đệ quy mãi không dừng cho đến khi tràn call stack và báo RecursionError.

Cách sửa cơ sở: đổi điều kiện `if balance == goal:` thành `if balance >= goal: return 0`.

## 3. Góp 0đ: kiểm tra cần thêm

Khi góp 0đ (hoặc số âm), balance + monthly không tăng lên nên lời gọi đệ quy không tiến về điều kiện cơ sở balance >= goal, dẫn đến chạy mãi rồi báo RecursionError.

Cần thêm kiểm tra `if monthly <= 0: return None` đặt ở ngay đầu hàm (sau dòng kiểm tra `if balance >= goal: return 0`), trước khi vào vòng lặp hoặc đệ quy.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Với số dư 0đ, mục tiêu 100.000.000đ và góp 50.000đ/tháng, cần 2.000 tháng nên đệ quy cần 2.001 tầng gọi (từ balance = 0 cho tới balance = 100.000.000).

Hàm vẫn báo RecursionError vì giới hạn đệ quy mặc định của Python (sys.getrecursionlimit()) chỉ khoảng 1.000 tầng, nhỏ hơn nhiều so với 2.001 tầng.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

Viết lại hàm bằng vòng lặp:

```python
def months_to_goal(balance, goal, monthly):
    if balance >= goal:
        return 0
    if monthly <= 0:
        return None

    months = 0
    while balance < goal:
        balance += monthly
        months += 1
    return months
```

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n) vì mỗi tầng gọi chưa xong phải giữ một khung trên call stack |
| Vòng lặp | O(1) vì chỉ dùng cố định vài biến (balance, months), không tăng theo n |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

- Cách này chỉ đẩy giới hạn ra xa chứ không giải quyết gốc vấn đề: nếu người dùng đặt mục tiêu cần hơn 100.000 tháng thì chương trình vẫn lỗi lại.
- Mỗi tầng đệ quy đều tốn bộ nhớ thật trên ngăn xếp (call stack) của hệ thống; đặt giới hạn quá lớn dễ làm tràn stack và khiến tiến trình Python bị sập hẳn (crash) thay vì chỉ báo lỗi bình thường.

## 7. Bốn bộ dữ liệu thử

| Trường hợp | Lời gọi | Kết quả mong đợi |
|---|---|---|
| Số dư vượt mục tiêu | months_to_goal(6000000, 5000000, 800000) | 0 |
| Góp vượt ở tháng cuối | months_to_goal(0, 1000000, 300000) | 4 |
| Góp 0đ | months_to_goal(1000000, 5000000, 0) | None |
| Mục tiêu cần 20.000 tháng | months_to_goal(0, 20000000, 1000) | 20000 |
