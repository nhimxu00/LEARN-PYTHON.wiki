#  Phần 03: Các khái niệm cơ bản về Python
##  Tổng quan bài học
- Câu lệnh if trong Python
- Một số điều quan trọng cần lưu ý về câu lệnh if
- Elif statement in Python
- Danh sách bằng Python
- Liệt kê các hàm trong Python
- Các hàm trong Python
- Xác định một chức năng
- Gọi một hàm
- Vòng lặp for trong Python
- Vòng lặp While trong python
###  Câu lệnh if và Elif trong Python
- Nếu cấu trúc trong Python:
    ``
    nếu <điều kiện>:
        <Lệnh>
    ---
    nếu <điều kiện>:
        <Lệnh 1>
    khác:
        <Lệnh 2>
    ---
    nếu <điều kiện 1>:
        <Lệnh 1>
    elif <điều kiện 2>:
        <Lệnh 2>
    elif <điều kiện 3>:
        <Lệnh 3>
    khác:
        <Lệnh 4>
    ```
- Lưu ý:
    - Cuối dòng câu lệnh if / elif / else là dấu hai chấm. Python sử dụng dấu hai chấm để bắt đầu một khối lệnh con
    - Các dòng của khối con bên dưới if / elif / else được viết lại trong một số khoảng trắng (thường là 4 dấu cách hoặc 1 tab) so với dòng mẹ. Các dòng của khối lệnh phải được viết thẳng hàng với nhau.
- Điều kiện logic trong câu lệnh if
    - Điều kiện logic trong câu lệnh if thực chất là một biểu thức nhưng chỉ nhận một trong hai giá trị True / False. Điều kiện này thường được tạo ra từ các hoạt động:
    - Các so sánh:
        - Lớn hơn:>
        - Less than: <
        - Lớn hơn hoặc bằng:> =
        - Nhỏ hơn hoặc bằng: <=
        - Bằng nhau: ==
        - Khác nhau:! =
    - Các thao tác phủ định: không

    - Đánh vần và: và

    - Quyền hoặc: hoặc
- Ví dụ: Nhập từ bàn phím 2 số và in ra giá trị nhỏ nhất cho 2 số đó
    ``
    a = input ('The first number:')
    a = float (a)
    b = input ('Số thứ hai:')
    b = float (b)
    nếu a <b:
    in (a)
    khác:
    in (b)
    ``
###  Giới thiệu về danh sách bằng Python
- Kiểu dữ liệu List được sử dụng để chứa một loạt các phần tử. Khi khai báo giá trị, các phần từ của Danh sách được bao gồm trong [].
    Thí dụ :
    ``
    >>> champion = ['Khoa','Huynh',3,5,2000]
    >>> address = ['Chua Lang', 'Ha Noi']
    >>> print (vô địch)
    ['Khoa', 'Huynh', 3,5,2000]
    ```
    Các phần tử của một Danh sách có thể không có cùng kiểu dữ liệu.
###  Liệt kê các hoạt động trong Python
- Tương tự như kiểu Chuỗi, kiểu Danh sách cũng có thể truy cập từng phần tử hoặc truy xuất các phân đoạn con bằng các cấu trúc:
    - lst [i]: phần tử thứ i của Danh sách
    - lst [start: end]: Danh sách con chứa các phần tử từ đầu đến cuối-1
    - lst [start:]: Danh sách con chứa các phần tử từ chỉ mục đầu đến cuối Danh sách
    - lst [: end]: The child list contains elements from index 0 to end-1
- Có thể truy cập từng phần tử của mảng theo chỉ số, phần
Phần tử đầu tiên trong thứ tự là [0]
    Thí dụ :
    ``
    >>> champion = ['Khoa','Huynh',3,5,2000]
    >>> print (vô địch [1])
    Huynh
    >>> print (vô địch [0])
    Khoa
    >>> print (vô địch [-1])
    2000
    ``
- Bạn có thể tính toán các chuỗi số với nhau hoặc thực hiện các phép tính trên chuỗi đó
    ```
    >>> a = [3,4,5]
    >>> b = [1,2,3]
    >>> x = a + b
    >>> print (x)
    [3, 4, 5, 1, 2, 3]
    >>> y = a [0] + b [1]
    >>> print (y)
    5
    ``
###  Liệt kê các hàm trong Python
- Len: returns the number of elements in a List
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5];
    >>> print (len (ds))
    5
    ``
- Nối: Thêm một phần tử mới vào Danh sách
    Ví dụ:
    ```
    >>> ds = [1, 2, 3, 4, 5]
    >>> ds.append (6)
    >>> in (ds)
    [1, 2, 3, 4, 5, 6]
    ``
- Chức năng loại bỏ: Loại bỏ một phần tử khỏi Danh sách
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5]
    >>> ds.remove (3)
    >>> in (ds)
    [1, 2, 4, 5]
    ``
- Chức năng mở rộng: Nối Danh sách con ở cuối Danh sách
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5]
    >>> ds.extend ([6, 7])
    >>> in (ds)
    [1, 2, 3, 4, 5, 6, 7]
    ``
- Bổ sung 2 Danh sách: Trả về một Danh sách mới bằng cách ghép 2 Danh sách lại với nhau
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5]
    >>> ds + = [6, 7]
    >>> in (ds)
    [1, 2, 3, 4, 5, 6, 7]
    ``
- Reverse function: reverse a List
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5]
    >>> ds.reverse ()
    >>> in (ds)
    [5, 4, 3, 2, 1]
    ```
- Thao tác in: Kiểm tra xem một phần tử có trong Danh sách hay không
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5]
    >>> in (1 trong ds)
    Thật
    ```
- Không hoạt động: Kiểm tra xem một phần tử không có trong Danh sách
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5]
    >>> in (3 không trong ds)
    Sai
    ``

- Chức năng chỉ mục: Tìm vị trí của một phần tử trong Danh sách
    Ví dụ:
    ``
    >>> ds = [1, 2, 3, 4, 5];0 print (ds.index (3))
    2
    ``
- Hàm Min: Trả về giá trị nhỏ nhất của một Danh sách
    Ví dụ:
    ``
    >>> ds = [1, 3, 2, 5, 4]
    >>> print (min (ds))
    Đầu tiên
    ``

- Hàm max: Trả về giá trị lớn nhất của một Danh sách

    Ví dụ:
    ``
    >>> ds = [1, 3, 2, 5, 4]
    >>> in (tối đa (ds))
    5
    ```
###  Hàm phạm vi trong Python
- Hàm range () trả về một chuỗi số, bắt đầu từ 0 theo mặc định và tăng lên 1 (theo mặc định), và dừng trước một số được chỉ định.
- Systax
    ``
    phạm vi (bắt đầu, dừng, bước)
    ``
- Giá trị tham số
    - bắt đầu: Tùy chọn. Một số nguyên chỉ định vị trí bắt đầu. Mặc định là 0
    - dừng: Bắt buộc. Một số nguyên chỉ định vị trí dừng (không bao gồm).
    - bước: Tùy chọn. Một số nguyên xác định mức tăng. Mặc định là 1
- Ví dụ:
    - Create a sequence of numbers from 3 to 5, and print each item in the sequence:
    ``
    x = dải (3, 6)
    cho n trong x:
    print (n)
    3
    4
    5
    ``
    - Tạo một dãy số từ 3 đến 19, nhưng tăng dần lên 2 thay vì 1:
    ``
    x = dải (3, 10, 2)
    cho n trong x:
    print(n)
    3
    5
    7
    9
    ``
### Sử  dụng lại mã và các chức năng trong Python
- Cấu trúc khai báo hàm trong Python:
    ``
    def function_name (<list_variables_name>):
        <chức năng lệnh>
        trả lại <result>
    ``
    Ví dụ:
    ``
    def square (x):
    trả về x * x
    cho tôi trong phạm vi (1.11):
    print (f '{i} * {i} = {square (i)}')
    ``
- Hàm trả về nhiều giá trị
    - Một hàm có thể trả về nhiều giá trị, danh sách các giá trị trả về được phân tách bằng dấu phẩy
    Ví dụ:
    ``
    def calcAreaAndPerimeter (chiều rộng, chiều cao):
        S = chiều rộng * chiều cao
        P = 2 * (chiều rộng + chiều cao)
        trả về S, P
    A, P = calcAreaAndPerimeter (5, 4)
    print ('A =', A)
    print ('P =', P)
    ``
    Trong trường hợp này, có thể hiểu rằng kết quả trả về là một giá trị kiểu Tuple
- Giá trị mặc định của tham số trong hàm
    - Khi khai báo hàm có thể khai báo giá trị mặc định cho các tham số. Khi gọi hàm, nếu thiếu một tham số nhưng giá trị mặc định đã được khai báo trong phần khai báo hàm thì tham số đó sẽ được chuyển thành giá trị mặc định.
    ``
    def getAddress (street, city, country = 'Viet Nam'):
    return f '{street}, {city}, {country}' 
    print (getAddress ('Thái Hà', 'Hà Nội'))
    ``
###  For Loop bằng Python
- Cấu trúc vòng lặp for dùng để thực hiện một vòng lặp với số lần lặp đã biết trước. Cấu trúc vòng lặp for như sau:
    ``
    cho tên_biến trong list_variable:
        <block_code>
    ``
- Cách biểu diễn các giá trị lặp đặt trong vòng lặp for
    - Liệt kê các thành phần của một tập giá trị. Ví dụ [1, 2, 3, 4, 5]. Đây thực chất là dữ liệu kiểu Danh sách (mô tả sau).
    - Cấu trúc sử dụng:
    ``
    phạm vi (<end>)
    ``
    - Biểu thức này đại diện cho một tập hợp các số nguyên từ 0 đến giá trị: end, (tức là end-1).
    Ví dụ:
    ``
    phạm vi (5) → 0, 1, 2, 3, 4
    ``
    - Cấu trúc sử dụng:
    ``
    phạm vi (bắt đầu, kết thúc)
    ``
    - Biểu thức này đại diện cho tập hợp các số nguyên từ <start> đến <end-1>
    Ví dụ:
    ``
    phạm vi (1, 5) → 1, 2, 3, 4
    ``
    - Cấu trúc sử dụng:
    ``
    phạm vi (bắt đầu, kết thúc, tăng dần)
    ``

    - Biểu thức này đại diện cho tập hợp các số nguyên từ <start> đến <end-1> và tăng dần đều với khoảng cách tăng dần.
    Ví dụ:
    ``
    phạm vi (0, 10, 2) → 0, 2, 4, 6, 8
    ``
- Mã ví dụ:
    - Ví dụ 1: Tính tổng các số từ 1 đến 100
    ``
    S = 0
    cho tôi trong phạm vi (1, 101):
        S + = i
    print ('S =', S)
    ``
    - Ví dụ 2: Viết chương trình in bảng cửu chương
    ``
    cho tôi trong phạm vi (2, 10):
        cho j trong phạm vi (2, 10):
            print (i, '*', j, '=', i * j)
    ``
###  Logic Boolean trong Python
- Boolean đại diện cho một trong hai giá trị: Đúng hoặc Sai.
- Trong lập trình bạn thường cần biết một biểu thức là True hay False.

- Bạn có thể đánh giá bất kỳ biểu thức nào trong Python và nhận được một trong hai câu trả lời, Đúng hoặc Sai.

- Khi bạn so sánh hai giá trị, biểu thức được đánh giá và Python trả về câu trả lời Boolean:
    Thí dụ:
    ``
    >>> in (10> 9)
    Thật
    >>> in (10 == 9)
    Sai
    >>> in (10 <9)
    Sai
    ``
- Khi bạn chạy một điều kiện trong câu lệnh if, Python trả về True hoặc False:
    Thí dụ:
    ``
    a = 1
    b = 2
    nếu a> b:
        print ('a> b')
    khác:
        print ('a <b')
    ``
###  Vòng lặp While trong Python
- Cấu trúc vòng lặp while dùng để thực hiện vòng lặp với số lần lặp chưa biết trước. Cấu trúc vòng lặp while như sau:
    ``
    while (<điều kiện>):
        <dòng lệnh>
    ``
- Một số ví dụ minh họa
    - Ví dụ 1: Kiểm tra một số có phải là số nguyên tố hay không
    ``
    x = int (input ('x ='))
    i = 2
    trong khi tôi * i <= x:
        nếu x% i == 0:
            j = x // tôi
            print (x, '=', i, '*', j)
            lối ra ()
        i + = 1
    print (x, 'là số nguyên tố')
    ``

    - Ví dụ 2: Chuyển một số từ thập phân sang nhị phân
    ``
    x = int (input ('x ='))
    s = ''
    trong khi x> 0:
        i = x% 2
        s = str (i) + s
        x = int (x / 2)
    in (các)
    ``
###  Câu đố cho Phần 3
- Giá trị nào sau đây là hai giá trị boolean có thể có: Đúng và Sai
- ! = là một: Toán tử so sánh
- Sự khác biệt giữa = & ==: == là một toán tử so sánh và = là một toán tử gán
- Một danh sách được biểu diễn trong: [] dấu ngoặc vuông
- Vòng lặp while và for được sử dụng để: Lặp lại một bộ mã nhiều lần
###  Thử thách mã hóa 2
- Tạo danh sách các món ăn yêu thích của bạn, danh sách phải có tối thiểu 5 yếu tố.
- Liệt kê ra phần tử thứ 3 trong danh sách.
- Thêm mục bổ sung vào danh sách hiện tại và hiển thị danh sách.
- Chèn một phần tử có tên là tacos vào vị trí chỉ mục thứ 3 của danh sách và in ra các phần tử trong danh sách.
###  Giải pháp thử thách mã hóa 2
``
food = ['egg', 'pizza', 'cupcake', 'burger', 'cá hồi']
in (thực phẩm [2])
food.append ('cake')
in (thực phẩm)
food.insert (3, 'tacos')
in (thực phẩm)
``
###  Thử thách mã hóa 3
- Nhiệm vụ số 1: Sử dụng hàm vòng lặp và phạm vi, in "Tôi là lập trình viên" 5 lần.
- Nhiệm vụ số 2: Tạo một hàm hiển thị các giá trị bình phương của các số từ 1 đến 9.
###  Giải pháp thách thức mã hóa 3
- Nhiệm vụ 1:
    ``
    cho x trong phạm vi (5):
        print ('Tôi là một lập trình viên') 
    ``
- Nhiệm vụ 2:
    ``
    def display_square ():
        cho x trong phạm vi (1,10):
            in (x * x)
    display_square ()
    ``
###  Ghi chú & Tóm tắt cho Phần 3