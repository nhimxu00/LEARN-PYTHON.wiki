#  Phần 02: Các khái niệm Python cơ bản
##  Tổng quan bài học
- Python là gì?
- Chương trình Hello world bằng Python
- Các phép toán trong Python
- Chuỗi trong Python
- Chấp nhận đầu vào của người dùng bằng Python 3
- Các biến trong Python

###  Đặc điểm của Python
- Python có lợi thế:
    - Cú pháp ngắn gọn, dễ hiểu, dễ đọc, phù hợp với người mới bắt đầu
    - Hỗ trợ nhiều nền tảng và hệ điều hành khác nhau
    - Cộng đồng phát triển rất lớn (thư viện lớn, tài liệu đầy đủ)
- Ngoài ra Python có một số nhược điểm:
    - Là ngôn ngữ thông dịch, tốc độ thực thi chương trình Python chậm hơn các ngôn ngữ biên dịch
    - Là ngôn ngữ kiểu động nên không thể kiểm tra hết các lỗi khi viết chương trình.
    - Python không phải là một ngôn ngữ tốt cho đa luồng.
###  Cài đặt Python và PyCharm
####  Cài đặt Python
- Tải python tại đây: https://www.python.org/
- Chạy tệp setup.exe với các tùy chọn mặc định.
Lưu ý: Tại màn hình cửa sổ đầu tiên khi chạy chương trình cài đặt, bạn nên chọn tùy chọn "Thêm Python 3.x vào PATH", để thuận tiện cho việc chạy python từ các cửa sổ cmd sau khi cài đặt
Thí dụ : 
! [ Thêm vào đường dẫn ] (add-to-path.png "Thêm Python vào Đường dẫn trong cửa sổ")
####  Cài đặt PyCharm
- Python IDE: Pycharm https://www.jetbrains.com/pycharm/download/
! [ IDE PyCharm ] (https://blog.jetbrains.com/wp-content/uploads/2018/02/pycharm-Selection_015.png)
- Hỗ trợ môi trường lập trình, quản lý thư mục / tập tin, thư viện, trình soạn thảo, chạy, gỡ lỗi, kiểm thử ...
- Gợi ý mã, dòng cao, cảnh báo lỗi cú pháp, kiểu mã.
###  Hello World Progranm bằng Python
- Tạo chương trình mới và chạy lần đầu tiên
Từ menu Bắt đầu Windows, IDLE tốt và mở Ứng dụng:
! [ Mở IDLE ] (open-nhàn rỗi.png "Mở IDLE Python")
- Khi cửa sổ IDLE khởi động xong, hãy nhập vào cửa sổ lệnh để chạy thử nghiệm:
    ``
    print ('Xin chào Thế giới!')
    ``
! [ Chạy IDLE ] (run-nhàn rỗi.png "Chạy IDLE Python")
###  Một số phép toán khác trong Python
- Python hỗ trợ các phép tính toán học thông thường. Các phép tính thường được sử dụng là:
    - Phép cộng (+)
    - Phép trừ (-)
    - Phép nhân (*)
    - Bộ phận (/)
    - Phép chia số nguyên (//)
    - Trợ cấp còn lại (%)
    - Nguồn (**)
    - Hoạt động làm tròn (vòng)
    - Các phép toán giá trị tuyệt đối (abs)
- Các phép tính +, -, *, / tương tự như cấp số cộng mà chúng ta đã biết.
Thí dụ:
    ``
    >>> in (1 + 2)
    3
    >>> in (3 - 2)
    1
    >>> in (3 * 4)
    12
    >>> in (1/2)
    0,5
    ``
- Phép chia số nguyên (//) và số dư (%) được thực hiện để chia các số nguyên.
    Thí dụ:
    ``
    >>> in (5/2)
    2
    >>> in (5% 2)
    1
    >>> in (10% 2)
    0
    ``
- Trong Python, lũy thừa được biểu diễn bằng hai dấu * liên tiếp. (**)
    Ví dụ: 2 ^
    ``
    >>> 2 ** 3
    số 8
    >>> 3 ** 2
    9
    ``
- Tính toán dạng rút gọn
    - Python cho phép sử dụng các phép tính rút gọn: + =, - =, * =, / =, // =,% =, ** =
    - Ý nghĩa của phép tính rút gọn như sau:
        - a + = b tương đương với a = a + b
        - a - = b tương đương với a = a - b
        - ...
###  Chuỗi trong Python
- Dữ liệu chuỗi được đặt trong dấu ngoặc kép (') hoặc dấu ngoặc kép (")
    ``
    >>> print ('Huynh Tan Khoa')
    Huỳnh Tấn Khoa
    print ("Hanoi")
    Hà nội
    ``
- Chuỗi nhiều dòng, bạn có thể gán một chuỗi nhiều dòng cho một biến bằng cách sử dụng ba dấu ngoặc kép:
    Thí dụ :
    ``
    a = "" "Lorem ipsum dolor sit amet,
    consectetur adipiscing elit,
    sed do eiusmod tempor incididunt
    ut labre et dolore magna aliqua. "" "
    in (a)
    ``
hoặc trích dẫn duy nhất:
``
a = '' 'Lorem ipsum dolor sit amet, consectetur adipiscing elit,
sed do eiusmod tempor incididunt
ut labre et dolore magna aliqua. ''
in (a)
``
###  Chấp nhận đầu vào từ người dùng bằng Python
- Giá trị của các biến có thể được khai báo trực tiếp trong chương trình, tuy nhiên, trong nhiều trường hợp chúng ta muốn sử dụng lại chương trình đã viết với các bộ dữ liệu đầu vào khác, trong trường hợp này chúng ta cần cho phép người dùng nhập dữ liệu cho các biến từ bàn phím.
Trong Python, điều này được thực hiện thông qua lệnh đầu vào:
    ``
    >>> input_sthing = input ('Nhắn tin cho cái gì đó:')
    Nhắn tin gì đó: Khoa
    'Khoa'
    ``
- Lệnh trên sẽ đọc các ký tự được nhập từ bàn phím cho đến khi gặp ký tự Enter, giá trị được lưu trong biến được khai báo ở đầu dòng lệnh, giá trị này có kiểu dữ liệu là văn bản (String).
- Trong trường hợp muốn lấy giá trị đầu vào ở dạng số, chúng ta sử dụng các lệnh sau để chuyển từ dữ liệu chuỗi sang dữ liệu số:
    - int (text): chuyển đổi giá trị văn bản của kiểu Chuỗi thành số nguyên
    - float (text): chuyển đổi các giá trị văn bản của kiểu Chuỗi thành số thập phân
###  Thực hiện các thao tác trên một chuỗi trong Python
- Phép cộng 2 giá trị chuỗi:
    - Chuỗi + Chuỗi luôn xuất chuỗi
    ``
    >>> 'Khoa' + 'Huỳnh'
    KhoaHuynh
    >>> 'Khoa' + '' + 'Huỳnh'
    Khoa Huỳnh
    >>> '5' + '5'
    55
    ``
    - Chuỗi + Số nguyên bị lỗi
    ``
    >>> 'khoa' + 5
    Traceback (cuộc gọi gần đây nhất cuối cùng):
    Tệp "<pyshell # 0>", dòng 1, trong <module>
        'khoa' + 5
    TypeError: chỉ có thể nối str (không phải "int") với str
    ``
- Chuỗi nhân và Int
    - string * int
    ``
    >>> 'Khoa' * 3
    KhoaKhoaKhoa
    ``
    - string * string (Lỗi)
    ``
    >>> 'Khoa' * 'Khoa'
    Traceback (cuộc gọi gần đây nhất cuối cùng):
    Tệp "<pyshell # 0>", dòng 1, trong <module>
    'Khoa' * 'Khoa'
    TypeError: không thể nhân chuỗi với không phải int của kiểu 'str'
    ``
###  Biến trong Python
- Các biến được sử dụng để lưu trữ các giá trị trong quá trình tính toán chương trình
- Cách khai báo biến trong Python:
    ``
    bienSo = <gia_tri>
    ``
- Trong đó bienSo là tên biến cần khai báo, <gia_tri> là giá trị ban đầu ta muốn đặt cho biến. Giá trị này có thể là một hằng số hoặc một biểu thức của biến được khai báo.
Ví dụ:
    ``
    >>> x = 1
    >>> y = 2
    >>> z = x + y
    >>> print (z)
    3
    ``
- Sau khi khai báo, giá trị của biến có thể được thay đổi bằng cách gán lại một biểu thức mới cho biến:
    ``
    >>> x = 1
    >>> x = 2
    >>> x = x + 1
    ``
    - Dòng đầu tiên khai báo biến x và đặt giá trị của nó là 1
    - Dòng thứ hai thay đổi giá trị của x thành 2
    - Dòng thứ ba tăng x lên 1 đơn vị
- Để xóa một biến khỏi bộ nhớ, bạn có thể sử dụng lệnh del:
    ``
    >>> a = 3
    >>> print (a)
    3
    >>> del a
    in (a)
    Traceback (cuộc gọi gần đây nhất cuối cùng):
    Tệp "<pyshell # 12>", dòng 1, trong <module>
        in (a)
    NameError: tên 'a' không được xác định
    ``
- Mỗi biến sau khi được khai báo sẽ chứa một giá trị nhất định, gọi là dữ liệu. Giá trị dữ liệu này sẽ phụ thuộc vào một trong các kiểu dữ liệu mà Python hỗ trợ
    - Kiểu dữ liệu số
    - Kiểu dữ liệu chuỗi
    - Liệt kê kiểu dữ liệu
    - Kiểu dữ liệu Tuple
    - Đặt kiểu dữ liệu
    - Kiểu dữ liệu từ điển
    - Kiểu dữ liệu đối tượng
- Ở giai đoạn đầu, chúng ta chủ yếu quan tâm đến 2 kiểu dữ liệu: số và chuỗi. Các kiểu dữ liệu còn lại sẽ được tìm hiểu trong các phần sau.
### In place operators in Python
- Toán tử gán thường dùng để gán giá trị của vế phải cho vế trái. Bảng hiển thị các toán tử gán:
    Toán tử | Ví dụ | Giống như 
    | ------- | ------- | ----------- |
    | = | x = 5 | x = 5 |
    | + = | x + = 3 | x = x + 3 |
    | - = | x - = 3 | x = x - 3 |
    | * = | x * = 3 | x = x * 3 |
    |/=     |x /= 3 |x = x /= 3 |
    |% = | x% = 3 | x = x% = 3 |
    | // = | x // = 3 | x = x // = 3 |
    | ** = | x ** = 3 | x = x & = 3 |
    | & = | x & = 3 | x = x & = 3 |
    | ^ = | x ^ = 3 | x = x ^ = 3 |
    | >> = | x >> = 3 | x = x >> = 3 |
    | << = | x << = 3 | x = x << = 3 |
###  Viết chương trình đầu tiên của chúng tôi trong PyCharm
###  Thử thách viết mã Phần 1
###  Câu đố cho Phần 2
- Một chuỗi trong Python có thể được chỉ định trong: Cả hai và kép đơn
- Toán tử nào sau đây được sử dụng để thực hiện phép tính lũy thừa: **
- Điều nào sau đây có thể được sử dụng để thực hiện nối một chuỗi: +
- Điều nào sau đây cho phép bạn lưu trữ giá trị: Biến
- PyCharm là một: Pycharm IDE
###  Ghi chú & Tóm tắt cho Phần 2