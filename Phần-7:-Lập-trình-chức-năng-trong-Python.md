#  Phần 07: Lập trình chức năng trong Python
##  Tổng quan bài học
- Lập trình hàm trong python
- Lambdas bằng Python
- Hàm map ()
- Lọc
###  Lập trình chức năng
- Lập trình hàm là một mô hình lập trình trong đó chúng ta cố gắng ràng buộc mọi thứ theo kiểu hàm toán học thuần túy.
    - Là kiểu lập trình kiểu khai báo.
    - Trọng tâm chính của nó là “giải quyết những gì” trái ngược với phong cách mệnh lệnh trong đó trọng tâm chính là “cách giải quyết”.
    - Nó sử dụng các biểu thức thay vì các câu lệnh.
    - Một biểu thức được đánh giá để tạo ra một giá trị trong khi một câu lệnh được thực hiện để gán các biến.
- Python cũng hỗ trợ các mô hình Lập trình chức năng mà không cần sự hỗ trợ của bất kỳ tính năng hoặc thư viện đặc biệt nào.
    Chức năng thuần túy
    - Như đã thảo luận ở trên, hàm thuần túy có hai thuộc tính.
    - Nó luôn tạo ra cùng một đầu ra cho các đối số giống nhau. Ví dụ, 3 + 7 sẽ luôn là 10 cho dù thế nào đi nữa.
    - Nó không thay đổi hoặc sửa đổi biến đầu vào.

    Thí dụ:
    ``
    def pure_func (Danh sách): 
        New_List = [] 
        cho tôi trong Danh sách: 
            New_List.append (i ** 2) 
        trả về New_List 
    Original_List = [1, 2, 3, 4] 
    Modified_List = pure_func (Original_List) 
    print ("Danh sách gốc:", Original_List) 
    print ("Danh sách được sửa đổi:", Modified_List) 
    ``
    Đầu ra:
    ``
    Danh sách ban đầu: [1, 2, 3, 4]
    Danh sách được sửa đổi: [1, 4, 9, 16]
    ``
###  Lambdas bằng Python
- Một hàm lambda là một hàm ẩn danh nhỏ.
- Một hàm lambda có thể nhận bất kỳ số lượng đối số nào, nhưng chỉ có thể có một biểu thức.
- Cú pháp: `` `lambda objects: expression '' '
- Biểu thức được thực thi và trả về kết quả
- Ví dụ:
    ``
    x = lambda a: a + 10
    in (x (5))
    ``

###  Bản đồ bằng Python
- Hàm map () thực thi một hàm xác định cho từng mục trong một tệp có thể lặp lại. Mục được gửi đến hàm dưới dạng tham số.
- Cú pháp: `` `map (function, iterables) '' '
    Thí dụ:
    ``
    list_old = [10, 9, 8, 7, 6, 1, 2, 3, 4, 5]
    list_new = list (map (lambda a: a * 2, list_old))
    print (list_old)
    ``
    Đầu ra:
    ``
    [20, 18, 16, 14, 12, 2, 4, 6, 8, 10]
    ``
###  Bộ lọc bằng Python
- Hàm filter () trả về một trình lặp là các mục được lọc thông qua một hàm để kiểm tra xem mục đó có được chấp nhận hay không.
- Cú pháp: `` `filter (chức năng, có thể lặp lại)` `'
    Thí dụ:
    ``
    tuổi = [5, 12, 17, 18, 24, 32]
    def myFunc (x):
    nếu x <18:
        trả về Sai
    khác:
        trả về True
    người lớn = bộ lọc (myFunc, độ tuổi)
    cho x ở người lớn:
    print (x)
    ``
    Đầu ra:
    ``
    18
    24
    32
    ``
### Trình  tạo bằng Python
- Máy phát điện là một phương tiện tuyệt vời để tạo ra một dòng dữ liệu vô hạn. Các luồng vô hạn này không cần phải được lưu trữ hoàn toàn trong bộ nhớ vì bộ tạo chỉ tạo ra một phần tử tại một thời điểm, vì vậy nó có thể biểu diễn luồng dữ liệu vô hạn.
    ``
    def all_even ():
        n = 0f
        trong khi Đúng:
            năng suất n
            n + = 2
    ``
###  Thử thách mã hóa 9
- Giả sử bạn muốn xây dựng hai chức năng giảm giá sản phẩm trên một trang web.
    - Chức năng số 1 là giảm giá cho sinh viên, giảm giá hiện tại xuống 10%.
    - Chức năng số 2 là chiết khấu thêm cho người mua thường xuyên, chiết khấu thêm 5% trên giá chiết khấu sinh viên hiện hành.
- Tùy trường hợp mà chúng tôi mong muốn có thể áp dụng cả giảm giá sản phẩm.

Thiết kế hai chức năng đã đề cập ở trên và áp dụng chúng đồng thời trên giá.
###  Giải pháp thử thách mã hóa 9
    ``
    def student_discount (price):
        price = price - (giá * 10) / 100
        giá trả lại
    
    def bổ sung_discount (giá mới):
        newprice = newprice - (newprice * 5) / 100
        trả lại giá mới
    
    sell_price = 100
    
    # áp dụng đồng thời cả hai chiết khấu
    
    in (số_khoản bổ sung (số_khoản_sinh_viên (giá_bán)))
    ``
###  Thử thách mã hóa 10
- Tính giá trị của biểu thức toán học x * (x + 5) ^ 2 trong đó x = 5 bằng cách sử dụng biểu thức lambda.
###  Giải pháp thử thách lập trình 10
    ``
    kết quả = (lambda x: x * (x + 5) ** 2) (5)
    in (kết quả)
    ``
###  Thử thách mã hóa 11
- Xem xét một danh sách bằng Python bao gồm giá của tất cả các mặt hàng trong một cửa hàng.
- Xây dựng chức năng giảm giá 10% tất cả các sản phẩm.
- Sử dụng bản đồ để áp dụng chức năng cho tất cả các phần tử của danh sách để tất cả các sản phẩm được giảm giá
###  Giải pháp thử thách mã hóa 11
    ``
    giảm giá def (giá):
        price = price - (giá * 10) / 100
        giá trả lại
    
    product_prices = [100, 200, 300, 400, 500]
    
    updated_prices = list (map (giảm giá, product_prices))
    
    in ấn
    ``