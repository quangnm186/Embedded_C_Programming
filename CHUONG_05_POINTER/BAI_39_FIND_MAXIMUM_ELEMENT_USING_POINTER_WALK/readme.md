Bạn được cho một mảng số nguyên và kích thước của nó là `n`.
Chỉ sử dụng phép toán trên con trỏ (pointer arithmetic):

* Duyệt qua mảng
* Tìm và in ra phần tử lớn nhất trong mảng.
❌ Không sử dụng cách truy cập chỉ số mảng như `arr[i]`.
✅ Chỉ sử dụng việc di chuyển con trỏ và giải tham chiếu (dereferencing).

**Ví dụ 1**
Đầu vào (Input): n = 5, arr = [10 25 5 30 15]
Đầu ra (Output): 30

**Ví dụ 2**
Đầu vào (Input): n = 4, arr = [1 1 1 1]
Đầu ra (Output): 1

**Ví dụ 3**
Đầu vào (Input): n = 3, arr = [-5 -2 -9]
Đầu ra (Output): -2