#  Phần 06: Một số kiểu khác trong Python
##  Tổng quan bài học
- Từ điển bằng Python
- Cập nhật từ điển
- Xóa các phần tử từ điển
- Các chức năng & phương thức từ điển tích hợp
- Tuples bằng Python
- Truy cập Giá trị trong Tuples

###  Dictionaties
- Kiểu dữ liệu Từ điển được sử dụng để lưu bảng chuyển đổi 1-1 giữa hai tập hợp:
    - Bộ nguồn (hay bộ khóa) (khóa): chứa các thông tin cần tra cứu
    - Tập hợp mục tiêu (hoặc tập giá trị): chứa thông tin của từng khóa từ tập nguồn
- Cú pháp khai báo kiểu từ điển trong Python:
    ``
    d = {
        <key1>: <value1>,
        <key2>: <value2>,
        ...
    }
    ``
    Ví dụ:
    ``
    d = {"một": 1, "hai": 2, "ba": 3}
    ``
- Để truy cập phần tử khóa trong Từ điển, Python sử dụng phép toán []:
    ``
    d [<phím>]
    ``
    Ví dụ:
    ``
    >>> d = {"một": 1, "hai": 2, "ba": 3}
    print (d ['a'])
    1
    ``
- Trong trường hợp nếu khóa giá trị không có trong tệp nguồn của Từ điển, Python sẽ đưa ra thông báo Ngoại lệ:
    ``
    >>> d = {"một": 1, "hai": 2, "ba": 3}; print (d ['four'])
    ``
    ``
    Traceback (cuộc gọi gần đây nhất cuối cùng):
    Tệp "<pyshell # 118>", dòng 1, trong <module>
        d = {"một": 1, "hai": 2, "ba": 3}
        print (d ['four'])
    KeyError: 'bốn'
    ``
- Để tránh lỗi này, bạn có thể sử dụng chức năng get của Dictionary để chuyển giá trị mặc định trong trường hợp key không có trong nguồn của Dictionary:
    ``
    d.get (<phím>, <gia_tri_mac_dinh>)
    ``
    Ví dụ:
    ``
    >>> d = {"một": 1, "hai": 2, "ba": 3}
    print (d.get ('four', -1))
    -1
    ``
- Một số ví dụ minh họa
    - Ví dụ 1: Đếm tần số xuất hiện của các từ trong câu
    ``
    text = 'One year has twelve months, February has twenty-eight days, the remaining months have thirty or thirty-one days'
    text = text.lower ()
    cho c trong ['.', ',', ':']:
        text = text.replace (c, '')
    words_count = {}
    cho từng từ trong text.split ():
        words_count [word] = words_count.get (từ, 0) + 1
    cho từ trong words_count:
        print (word, ':', words_count [word])
    ``
    - Ví dụ 2: Chuyển cách phát âm tiếng Việt của một số trong phạm vi 1-99 thành giá trị số đó. Ví dụ: tám mươi lăm → 85
    ``
    bang_so1 = {'một': 1, 'hai': 2, 'ba': 3, 'bốn': 4, 'năm': 5, 'sáu': 6, 'bảy': 7, 'tám': 8 , 'chín': 9, 'dec': 10}
    bang_so2 = {'một' : 1, 'hai' : 2, 'ba' : 3, 'bốn' : 4, 'lăm' : 5, 'sáu' : 6, 'bảy' : 7, 'tám' : 8, 'chín' : 9}
    bang_so3 = {'mươi' : 0, 'mốt' : 1, 'hai' : 2, 'ba' : 3, 'bốn' : 4, 'tư' : 4, 'lăm' : 5, 'sáu' : 6, 'bảy' : 7, 'tám' : 8, 'chín' : 9}
    text = input('text=')
    words = text.lower().split()
    N = len(words)
    if N == 1:
        if words[0] in bang_so1:
            print(bang_so1[words[0]])        
    else:
        print('Không tồn tại số')
    exit()
    chuc, donvi = -1, -1
    if (N == 3 and words[1] == 'mươi') or N == 2:
        chuc = bang_so1.get(words[0], -1)
        donvi = bang_so3.get(words[-1], -1)
    if N == 2 and words[0] == 'mười':
        chuc = 1
        donvi = bang_so2.get(words[1], -1)
    if chuc >= 0 and donvi >= 0:
        print(10 * chuc + donvi)
    else:
        print('Không tồn tại số')
    ```
### Dictionaries Function
- dict.clear (): Delete all data inside the object
statue
- dict.copy (): Returns a copy of the object
- dict.fromkeys (seq [, value]): Create an object with
list key from seq and if passed value then get
That makes the values for the elements.
- dict.has_key (key): check if a key exists in
object or not.
- dict.keys (): Returns a List containing the keys
- dict.values (): Returns a List containing values
### Tuples
- Dữ liệu Tuple tương tự như kiểu List, chỉ khác là không thể sửa (thêm, xóa). Các phần tử của dữ liệu nhóm được bao gồm trong ()
    ``
    num_list = (1, 3, 5, 7, 9)
    list_fresher = ("Khoa", "Vinh", "Toàn", "Quân")
    ``
- Tính toán trên Tuple
    Các phép tính trên Tuple gần giống như các phép tính trong List, tuy nhiên Tuple chỉ hỗ trợ đọc thông tin của Tuple chứ không phải các phép tính làm thay đổi nội dung của Tuple.
    - len (): trả về số phần tử của một Tuple
    - Bổ sung 2 Tuple: trả lại Tuple mới bằng cách kết hợp 2 Tuple với nhau
    - in: Kiểm tra xem một phần tử có trong Tuple hay không
    - not in: Kiểm tra xem một phần tử không có trong Tuple
    - index (): Tìm vị trí của một phần tử trong Tuple
    - min (): Trả về giá trị nhỏ nhất của một Tuple
    - max (): Trả về giá trị lớn nhất của một Tuple
    - Truy cập phần tử thông qua chỉ mục: giống như Danh sách
### Lát  danh sách
- Quyền truy cập vào từng phần tử của Danh sách
    Tương tự như kiểu Chuỗi, kiểu Danh sách cũng có thể truy cập từng phần tử hoặc truy xuất các phân đoạn con bằng cách sử dụng cấu trúc:
    - lst [i]: phần tử thứ i của Danh sách
    - lst [start: end]: The child list contains elements from start to end-1
    - lst [start:]: Danh sách con chứa các phần tử từ chỉ mục đầu đến cuối Danh sách
    - lst [: end]: Danh sách con chứa các phần tử từ chỉ mục 0 đến cuối 1
###  Toàn bộ Danh sách
- Cú pháp:
    ``
    * kết quả * = [* biến đổi * * lặp lại * * bộ lọc *]
    ``
    Ví dụ: Tạo danh sách
    ``
    name_of_list = [item_to_append cho item trong danh sách]
    ``
    Sau đó, tạo điều kiện để tạo danh sách
    ``
    name_of_list = [item_to_append cho mục trong danh sách nếu điều kiện]
    ``
### Định  dạng chuỗi
- Để kết hợp nhiều giá trị chuỗi thành một, bạn có thể sử dụng phép cộng chuỗi như hình trên:
    ``
    x = 1
    y = 2
    z = 3
    st = 'Tổng của' + str (x) + 'và' + str (y) + 'là' + str (z)
    in (st)
    `` 
- Tuy nhiên, việc thêm nhiều chuỗi khiến chương trình khó theo dõi, vì vậy bạn có thể sử dụng hàm định dạng của kiểu dữ liệu chuỗi để ghép nhiều chuỗi (và kiểu dữ liệu khác) với nhau.
    ``
    x = 1
    y = 2
    z = 3
    st = 'Tổng của {} và {} là {}'. định dạng (x, y, z)
    in (st)
    ``
- Mỗi cặp {} trong mẫu chuỗi sẽ tương ứng với một biến / biểu thức bên trong hàm định dạng.
- Ngoài ra bạn có thể viết tên biến / biểu thức ngay bên trong cặp {} nếu sử dụng tiền tố f trước mẫu chuỗi, cách làm như sau:
    ``
    x = 1
    y = 2
    z = 3
    st = f'Tổng của {x} và {y} là {z} '
    in (st)
    ``
###  Hàm chuỗi
- str (): chuyển đổi từ các kiểu dữ liệu khác sang dữ liệu chuỗi
    ``
    >>> tuổi = 1
    >>> print (type (age))
    <lớp 'int'>
    >>> age = str (tuổi)
    >>> print (type (age))
    <lớp 'str'>
    ``
- Lower (): chuyển đổi các giá trị chuỗi thành chữ thường
    ``
    >>> a = 'KHOA'
    >>> print (a.lower ())
    khoa
    ``
- upper (): chuyển đổi giá trị chuỗi thành chữ hoa
    ``
    >>> 'khoa'.upper ()
    KHOA
    ``
- Replace (): Thay thế giá trị của một đoạn con trong một chuỗi bằng một giá trị khác
    ``
    >>> 'Tôi sống ở Đà Nẵng'.replace (' Đà Nẵng ',' Hà Nội ')
    'Tôi sống ở Hà Nội'
    ``
- split (): Chia một giá trị chuỗi thành nhiều đoạn
    ```
    >>> 'Hà Nội'.split ()
    ['Hà', 'Nội']
    >>> 'Hà Nội, Việt Nam'.split (', ')
    ['Hà Nội, Việt Nam']
    ``
- dải (): Loại bỏ các ký tự đầu và cuối:
    ``
    >>> 'Hà Nội' .strip ()
    'Hà Nội'
    ``
- len (): trả về số ký tự của một giá trị chuỗi
    ``
    >>> len ('Khoa')
    4
    ``
###  Hàm số
- abs ()
- max ()
- min ()
- https://www.tutorialspoint.com/python/python_numbers.html
###  Câu đố 5: Câu hỏi cho Phần 5:
- Từ điển được trình bày trong: {}
- Tuples tương tự như danh sách, nhưng chúng là: bất biến
###  Thử thách mã hóa 7
- Viết mã Python chấp nhận tên của sản phẩm và lần lượt trả về giá tương ứng của chúng.
- Đảm bảo sử dụng từ điển để lưu trữ sản phẩm và giá cả tương ứng của chúng.
- Từ điển nên bao gồm ít nhất 5 yếu tố.
###  Giải pháp thử thách lập trình 7
    ``
    Products = {"Ghế": 40, "Ghế sofa": 500, "Bàn": 90, "Màn hình": 100, "Thảm": 200}
    newproduct = input ('Nhập tên sản phẩm')
    nếu (sản phẩm mới trong các sản phẩm):
        print (products.get (newproduct))
    khác:
        print ('Không Tìm thấy Sản phẩm')
    ``
###  Thử thách mã hóa 8
- Liệt kê tất cả các số lẻ từ 1 đến 100 bằng cách sử dụng danh sách trong Python.
###  Giải pháp thử thách lập trình 8
``
new_list = list (range (1, 100))
cho x trong new_list:
    nếu x% 2! = 0:
        print (x)
``