Bạn được cho một mảng số nguyên và kích thước của nó là n.
Chỉ sử dụng phép toán trên con trỏ (pointer arithmetic):

Đảo ngược các phần tử của mảng ngay tại chỗ (in-place).

In ra mảng sau khi đã đảo ngược.
❌ Không sử dụng cách truy cập chỉ số mảng như arr[i].
✅ Chỉ sử dụng việc di chuyển con trỏ và giải tham chiếu (dereferencing).

Ví dụ 1
Đầu vào (Input): n = 5, arr = [1 2 3 4 5]
Đầu ra (Output): 5 4 3 2 1

Ví dụ 2
Đầu vào (Input): n = 4, arr = [10 20 30 40]
Đầu ra (Output): 40 30 20 10

Ví dụ 3
Đầu vào (Input): n = 3, arr = [7 8 9]
Đầu ra (Output): 9 8 7