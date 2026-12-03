# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---|---|---|
| 1 | 1.000.000 | months_to_goal(1800000, 5000000, 800000) | Lỗi TypeError tại phép cộng với tầng 2 |
| 2 | 1.800.000 | months_to_goal(2600000, 5000000, 800000) | Lỗi TypeError tại phép cộng với tầng 3 |
| 3 | 2.600.000 | months_to_goal(3400000, 5000000, 800000) | Lỗi TypeError tại phép cộng với tầng 4 |
| 4 | 3.400.000 | months_to_goal(4200000, 5000000, 800000) | Lỗi TypeError tại phép cộng với tầng 5 |
| 5 | 4.200.000 | months_to_goal(5000000, 5000000, 800000) | None (vì dòng gọi đệ quy thiếu từ khóa return) |
| 6 | 5.000.000 | Không gọi tiếp (chạm điều kiện cơ sở) | 0 |

Tầng trả về None và lý do; vì sao lỗi là TypeError:
- Tầng 5 là tầng đầu tiên trả về None. Khi tầng 6 chạm điều kiện cơ sở balance == goal và trả về số 0, luồng chạy quay lại tầng 5 để thực hiện biểu thức months_to_goal(5000000, 5000000, 800000) + 1 (tức 0 + 1 = 1), nhưng do dòng này không có từ khóa return nên hàm ở tầng 5 chạy hết thân hàm và mặc định trả về None.
- Lỗi là TypeError vì ngay khi tầng 5 trả về None cho tầng 4, tầng 4 thực hiện phép cộng None + 1. Trong Python không thể cộng kiểu NoneType với số nguyên int nên chương trình báo lỗi TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'.

## 2. Điều kiện balance == goal và cơ sở đúng

- Với số dư ban đầu 0đ, mục tiêu 1.000.000đ và góp 300.000đ mỗi tháng, điều kiện balance == goal không bao giờ đúng vì số dư tăng qua các tháng lần lượt là 0, 300.000, 600.000, 900.000 rồi nhảy thẳng lên 1.200.000đ, bỏ qua mốc 1.000.000đ.
- Hậu quả là hàm không gặp điểm dừng, tiếp tục cộng thêm 300.000đ mãi mãi cho đến khi tràn ngăn xếp gọi hàm và báo lỗi RecursionError.
- Cách sửa cơ sở đúng: Đổi điều kiện dừng từ balance == goal thành balance >= goal để bao quát cả trường hợp số dư ban đầu đã vượt mục tiêu lẫn trường hợp tháng cuối góp vượt qua mục tiêu.

## 3. Góp 0đ: kiểm tra cần thêm

- Khi mức góp là 0đ (hoặc số âm), lời gọi đệ quy không tiến về điều kiện cơ sở vì số dư sau mỗi lần gọi giữ nguyên bằng balance (hoặc giảm đi), khiến khoảng cách tới mục tiêu không bao giờ thu hẹp và gây ra lỗi RecursionError.
- Cần thêm kiểm tra điều kiện mức góp không dương (monthly <= 0) để trả về None ngay lập tức.
- Vị trí đặt: Đặt ngay ở dòng đầu tiên của hàm, trước cả điều kiện cơ sở balance >= goal (hoặc ngay sau khi kiểm tra balance >= goal tùy quy ước, nhưng đặt ngay đầu hàm khi chưa đạt mục tiêu hoặc kiểm tra balance >= goal trước rồi kiểm tra monthly <= 0 sẽ đảm bảo mọi trường hợp góp 0đ khi chưa đủ tiền đều dừng ngay lập tức mà không gọi đệ quy). Cụ thể nếu đặt kiểm tra monthly <= 0 trước hoặc ngay sau if balance >= goal: return 0 đều ngăn được vòng gọi vô tận; đặt if monthly <= 0: return None ngay đầu hàm giúp loại bỏ dữ liệu đầu vào không hợp lệ ngay từ bước đầu.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

- Với số dư 0đ, mục tiêu 100.000.000đ và góp 50.000đ mỗi tháng, hàm đệ quy cần mở tổng cộng 2.001 tầng gọi hàm (từ tầng 1 với balance = 0 đến tầng 2.001 với balance = 100.000.000 chạm điều kiện cơ sở).
- Dù đã sửa hết cả ba lỗi logic trên, chương trình vẫn báo lỗi RecursionError vì giới hạn độ sâu đệ quy mặc định của Python chỉ khoảng 1.000 tầng (sys.getrecursionlimit()). Khi vượt quá ngưỡng này, Python chủ động ngắt chương trình để bảo vệ bộ nhớ ngăn xếp.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

Hàm viết lại bằng vòng lặp:

    def months_to_goal(balance, goal, monthly):
        if monthly <= 0:
            return None
        months = 0
        while balance < goal:
            balance += monthly
            months += 1
        return months

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n) vì phải lưu n khung gọi hàm chưa kết thúc trên call stack |
| Vòng lặp | O(1) vì chỉ dùng cố định vài biến đơn lẻ (balance, months) bất kể n lớn bao nhiêu |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

- Không nên dùng sys.setrecursionlimit(100000) vì lệnh này chỉ nới lỏng ngưỡng cảnh báo an toàn của trình thông dịch Python chứ không mở rộng dung lượng bộ nhớ ngăn xếp (call stack) thực tế mà hệ điều hành cấp cho tiến trình. Nếu người dùng đặt mục tiêu dài hạn hơn nữa (ví dụ vài trăm nghìn tháng), chương trình sẽ làm tràn bộ nhớ ngăn xếp của hệ điều hành và gây sập ứng dụng đột ngột (Segmentation Fault / Stack Overflow) mà không bắt được ngoại lệ.
- Ngoài ra, việc tạo hàng chục nghìn khung gọi hàm tốn rất nhiều RAM và thời gian khởi tạo/thu hồi hàm, trong khi chuyển sang vòng lặp chỉ mất O(1) bộ nhớ và chạy nhanh hơn nhiều.

## 7. Bốn bộ dữ liệu thử

| Trường hợp kiểm thử | Đầu vào (balance, goal, monthly) | Kết quả mong đợi |
|---|---|---|
| Số dư đã vượt mục tiêu | (6000000, 5000000, 800000) | 0 |
| Góp vượt mục tiêu ở tháng cuối | (0, 1000000, 300000) | 4 |
| Góp 0đ mỗi tháng | (1000000, 5000000, 0) | None |
| Mục tiêu cần 20.000 tháng | (0, 200000000, 10000) | 20000 |
