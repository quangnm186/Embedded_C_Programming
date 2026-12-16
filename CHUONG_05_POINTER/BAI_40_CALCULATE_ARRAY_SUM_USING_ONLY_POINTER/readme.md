Bạn được cho một mảng số nguyên và kích thước của nó là `n`.
Chỉ sử dụng phép toán trên con trỏ (pointer arithmetic):

* Duyệt qua mảng
* Tính và in ra tổng của tất cả các phần tử.
❌ Không sử dụng cách truy cập chỉ số mảng như `arr[i]`.
✅ Chỉ sử dụng việc di chuyển con trỏ và giải tham chiếu (dereferencing).

**Ví dụ 1**
Đầu vào (Input): n = 5, arr = [1 2 3 4 5]
Đầu ra (Output): 15

**Ví dụ 2**
Đầu vào (Input): n = 4, arr = [10 20 30 40]
Đầu ra (Output): 100

**Ví dụ 3**
Đầu vào (Input): n = 3, arr = [-5 5 10]
Đầu ra (Output): 10