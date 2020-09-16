#  Phần 04: Các khái niệm Python cơ bản
## Lesson overview
- Trả về giá trị từ một hàm
- Truyền các đối số chức năng cho các hàm
- Mô-đun bằng Python
###  Truyền đối số cho các hàm trong Python
- Bạn có thể gọi một hàm bằng cách sử dụng các loại đối số chính thức sau:
    - Các đối số bắt buộc
    - Đối số từ khóa
    - Đối số mặc định
    - Đối số có độ dài thay đổi
- Các đối số bắt buộc
    Các đối số bắt buộc là các đối số được truyền cho một hàm theo đúng thứ tự vị trí. Ở đây, số đối số trong lệnh gọi hàm phải khớp chính xác với định nghĩa hàm.
    Để gọi hàm printme (), bạn chắc chắn cần truyền một đối số, nếu không nó sẽ báo lỗi cú pháp như sau
    ``
    # Định nghĩa hàm ở đây
    def printme (str):
    "Điều này sẽ in một chuỗi được truyền vào hàm này"
    in str
    trở về;
    # Bây giờ bạn có thể gọi hàm printme
    printme ()
    ``
    Khi đoạn mã trên được thực thi, nó tạo ra kết quả sau
    ``
    Traceback (cuộc gọi gần đây nhất cuối cùng):
        Tệp "test.py", dòng 11, trong <module>
            printme ();
    TypeError: printme () nhận đúng 1 đối số (0 cho trước)
    ``
- Đối số từ khóa
    Các đối số từ khóa có liên quan đến các lệnh gọi hàm. Khi bạn sử dụng các đối số từ khóa trong một lệnh gọi hàm, trình gọi sẽ xác định các đối số bằng tên tham số.

    Điều này cho phép bạn bỏ qua các đối số hoặc sắp xếp chúng không theo thứ tự vì trình thông dịch Python có thể sử dụng các từ khóa được cung cấp để khớp các giá trị với các tham số. Bạn cũng có thể gọi từ khóa đến hàm printme () theo những cách sau
    ``
    def printme (str):
    "Điều này sẽ in một chuỗi được truyền vào hàm này"
    in str
    trở về;
    # Bây giờ bạn có thể gọi hàm printme
    printme (str = "Chuỗi của tôi")
    ``
    Khi đoạn mã trên được thực thi, nó tạo ra kết quả sau
    ``
    Chuỗi của tôi
    ``
    Ví dụ sau đây cho hình ảnh rõ ràng hơn. Lưu ý rằng thứ tự của các tham số không quan trọng.
    ``
    # Function definition is here
    def printinfo (tên, tuổi):
    "Điều này in một thông tin được chuyển vào chức năng này"
    print "Tên:", tên
    in "Tuổi", tuổi
    trở về;
    # Bây giờ bạn có thể gọi hàm printinfo
    printinfo (age = 50, name = "miki")
    ``
    Khi đoạn mã trên được thực thi, nó tạo ra kết quả sau
    ``
    Tên: miki
    Tuổi 50
    ``
- Đối số mặc định
    Đối số mặc định là đối số giả định giá trị mặc định nếu giá trị không được cung cấp trong lệnh gọi hàm cho đối số đó. Ví dụ sau đưa ra ý tưởng về các đối số mặc định, nó sẽ in tuổi mặc định nếu nó không được thông qua
    ```
    # Định nghĩa hàm ở đây
    def printinfo (name, age = 35):
        "Điều này in một thông tin được chuyển vào chức năng này"
        print "Tên:", tên
        in "Tuổi", tuổi
        trở về
    # Bây giờ bạn có thể gọi hàm printinfo
    printinfo (age = 50, name = "miki")
    printinfo (name = "miki")
    ``
    Khi đoạn mã trên được thực thi, nó tạo ra kết quả sau
    ``
    Tên: miki
    Tuổi 50
    Tên: miki
    Tuổi 35
    ``
- Đối số có độ dài thay đổi
    Bạn có thể cần xử lý một hàm cho nhiều đối số hơn bạn đã chỉ định trong khi xác định hàm. Các đối số này được gọi là đối số có độ dài thay đổi và không có tên trong định nghĩa hàm, không giống như các đối số bắt buộc và mặc định.
    Cú pháp cho một hàm với các đối số biến không phải từ khóa là đây
    ``
    def functionname ([formal_args,] * var_args_tuple):
        "function_docstring"
        function_suite
        return [biểu thức]
    ``
    Dấu hoa thị (*) được đặt trước tên biến chứa các giá trị của tất cả các đối số biến không có từ khóa. Bộ giá trị này vẫn trống nếu không có đối số bổ sung nào được chỉ định trong khi gọi hàm. Sau đây là một ví dụ đơn giản
    ``
    # Định nghĩa hàm ở đây
    def printinfo (arg1, * vartuple):
        "Điều này in ra một đối số được truyền vào biến"
        print "Đầu ra là:"
        print arg1
        cho var trong vartuple:
            in var
        trở về
    # Bây giờ bạn có thể gọi hàm printinfo
    printinfo (10)
    printinfo (70, 60, 50)
    ``
    Khi đoạn mã trên được thực thi, nó tạo ra kết quả sau
    ``
    Đầu ra là:
    10
    Đầu ra là:
    70
    60
    50
    ``
###  Tạo giá trị trả về hàm trong Python
- Câu lệnh return được sử dụng để kết thúc việc thực hiện lệnh gọi hàm và “trả về” kết quả (giá trị của biểu thức theo sau từ khóa return) cho người gọi. Các câu lệnh sau câu lệnh trả về không được thực thi. Nếu câu lệnh trả về không có bất kỳ biểu thức nào, thì giá trị đặc biệt None được trả về.

- Lưu ý: Không thể sử dụng câu lệnh return bên ngoài hàm.
- Cú pháp:
    ``
    def fun ():
        các câu lệnh
        .
        .
        return [biểu thức]
    ``
    Thí dụ:
    ``
    def add (a, b): 
        # trả về tổng của a và b 
        trả về a + b 
    def is_true (a): 
        # trả về boolean của a 
        trả về bool (a) 
    # chức năng gọi 
    res = thêm (2, 3) 
    print ("Kết quả của hàm thêm là {}". format (res)) 
    res = is_true (2 <5) 
    print ("\ nKết quả của hàm is_true là {}". format (res)) 
    ``
    Đầu ra:
    ``
    Kết quả của hàm thêm là 5
    Kết quả của hàm is_true là True
    ``
### Passing functions as arguments in Python
- Một hàm có thể nhận nhiều đối số, các đối số này có thể là đối tượng, biến (cùng kiểu dữ liệu hoặc khác nhau) và hàm. Các hàm Python là các đối tượng lớp đầu tiên. Trong ví dụ dưới đây, một hàm được gán cho một biến. Phép gán này không gọi hàm. Nó lấy đối tượng chức năng được tham chiếu bằng la hét và tạo ra một tên thứ hai trỏ đến nó, la hét.
    ``
    def hét (văn bản):  
        trả về text.upper ()  
    print (hét lên ('Xin chào'))  
    yell = hét lên  
    print (la lên ('Xin chào'))  
    ``
    Đầu ra:
    ``
    XIN CHÀO
    XIN CHÀO
    ``
###  Mô-đun trong Python
- Khi xây dựng một chương trình lớn, thông thường các chức năng sẽ được chia nhỏ thành các module để dễ dàng phát triển và bảo trì.
    Thí dụ : 
    ``
    # main.py
    def add2num (a, b):
        trả về a + b
    print (add2num (1,2))
    ``
    - Khi chương trình lớn, thay vì đặt tất cả các chức năng trong một tệp, chúng ta tạo tệp nhỏ để chứa các hàm xử lý, chẳng hạn như tệp add.py có nội dung sau:
    ``
    def add2num (a, b):
        trả về a + b
    ``
    -
###  Câu đố cho Phần 4
- Tái sử dụng mã giúp:
    - Giảm sự lặp lại của mã
    - Tối ưu hóa mã
    - Làm cho mã dễ đọc hơn
- Có thể sử dụng lại mã bằng cách sử dụng:
- Một hàm trong Python có thể:
    - Trả lại giá trị
    - Accept values
###  Thử thách mã hóa 4
- Tạo một máy tính BMI, BMI là viết tắt của Chỉ số khối cơ thể có thể được tính bằng công thức:
    BMI = (cân nặng tính bằng Kg) / (chiều cao tính bằng mét) ^ 2.
- Viết mã python có thể chấp nhận cân nặng và chiều cao của một người và tính chỉ số BMI của người đó.
    lưu ý: Đảm bảo sử dụng một hàm chấp nhận giá trị chiều cao và cân nặng và trả về giá trị BMI.
###  Giải pháp thử thách mã hóa 4
    ``
    def tính_BMI (new_weight, new_height):
        new_bmi = new_weight / (pow (new_height, 2))
        trả lại new_bmi
    weight = float (input ('Nhập trọng lượng theo Kgs'))
    height = float (input ('Nhập chiều cao tính bằng mét'))
    bmi = tính_BMI (cân nặng, chiều cao)
    in (bmi)
    ``

###  Ghi chú & Tóm tắt cho Phần 4