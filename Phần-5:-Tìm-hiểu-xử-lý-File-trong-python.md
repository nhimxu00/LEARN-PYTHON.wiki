#  Phần 05: Tìm hiểu Xử lý Ngoại lệ & Xử lý Tệp trong Python
##  Tổng quan bài học
- Lỗi và Ngoại lệ:
- Ngoại lệ
- Câu lệnh try hoạt động như sau
- Xử lý tệp trong python
- Chức năng mở
- Cú pháp
###  Lỗi và ngoại lệ trong Python
- Ngoại lệ là các lỗi có thể phát sinh trong quá trình thực hiện chương trình.
    - Biến truy cập không tồn tại
    - Tệp mở không tồn tại
    - Chuyển đổi một chuỗi không hợp lệ thành một số
    - Truy cập vượt quá chỉ mục của Danh sách
    - Quyền truy cập khóa không tồn tại trong Từ điển
    - ...
- Khi xảy ra lỗi, nếu không được xử lý, Python sẽ đưa ra thông báo lỗi và dừng chương trình.
    - Ví dụ:
    ``
    print (int ('a'))
    ``
    Chương trình trên khi chạy sẽ có thông báo như sau:
    `` khác biệt
    - ValueError: ký tự không hợp lệ cho int () với cơ số 10: 'a'
    ``

###  Xử lý ngoại lệ trong Python
- Cách xử lý các ngoại lệ trong Python:
    ``
    thử:
        # làm việc gì đó
    ngoại trừ:
        print ("Đã xảy ra ngoại lệ")
    ``
- Khi một ngoại lệ xảy ra, chương trình sẽ chạy vào khối bên dưới dòng ngoại trừ:, khi đó đoạn tiếp theo của khối thử / ngoại trừ sẽ tiếp tục thực thi.
- Để xử lý từng ngoại lệ ngoại lệ riêng lẻ, loại ngoại lệ có thể được chỉ định trong khai báo ngoại trừ
    ``
    thử:
        # làm việc gì đó
    ngoại trừ ErrorType1:
        print ("Loại lỗi 1")
    ngoại trừ ErrorType2:
        print ("Loại lỗi 2")
    ngoại trừ:
        print ("Ngoại lệ khác")
   `` 
   Thí dụ
   ``
    thử:
        x = int ('a')
    ngoại trừ ValueError:
        print ("Số đầu vào không hợp lệ")
    ngoại trừ:
        print ("Ngoại lệ khác")   
   ``

###  Cuối cùng chặn
- Trong trường hợp bạn muốn thực hiện một hành động sau khi hoàn thành một công việc bất kể ngoại lệ xảy ra trong quá trình thực hiện công việc đó, cấu trúc có thể được sử dụng:
    ``
    thử:
    # làm việc gì đó
    ngoại trừ:
    print ("Đã xảy ra ngoại lệ")
    cuối cùng:
    print ('Sau khi thử / ngoại trừ kết thúc')
    ``
### File handling
- Mở tệp bằng Python:
    ``
    f = open (<tên_tệp>, <mode>, encoding = <encoding>)
    ``
- Bên trong:
    - <file_name>: tên tệp cần mở
    - mode: Chế độ mở tệp, các giá trị thường được sử dụng:
        - 'r': Mở tệp để đọc, đây là giá trị mặc định
        - 'rb': Mở tệp để đọc ở định dạng nhị phân
        - 'w': Tạo tệp mới để ghi
        - 'wb': Tạo tệp mới để ghi ở định dạng nhị phân
        - 'a': Mở tệp để bổ sung (append)
        - 'ab': Mở tệp để thêm phần cuối của nó ở định dạng nhị phân

    - mã hóa: Chế độ mã hóa với tệp văn bản
        - Không: giá trị mặc định, tùy thuộc vào hệ thống
        - 'utf-8': Mã hóa Unicode trong UTF-8
###  Đọc dữ liệu từ tệp
- Đọc toàn bộ nội dung tệp:
    ``
    data = f.read ()
    ``
    Nếu tệp được mở ở chế độ văn bản ('r'), thì việc đọc tệp là một biến chuỗi. Nếu tệp được mở ở chế độ nhị phân ('rb'), thì kết quả đọc tệp là một biến có kiểu dữ liệu là byte.
- Đọc toàn bộ các dòng của tệp (với tệp văn bản):
    Nếu tệp được mở ở chế độ văn bản ('r'), nội dung tệp có thể được đọc từng dòng bằng lệnh:
    ``
    lines = f.readlines ()
    ``
    Kết quả là một Danh sách, mỗi phần tử là một chuỗi chứa nội dung các dòng của tệp
- Đọc từng dòng của tệp:
    Nếu tệp được mở ở chế độ văn bản ('r'), có thể đọc tệp theo dòng với cấu trúc:
    ``
    cho dòng trong f:
        # dòng quy trình
    ``
###  Thêm dữ liệu vào tệp
- Đối với tệp văn bản, dữ liệu để ghi vào tệp cần có kiểu chuỗi
    ``
    f.write (<chuỗi>)
    ``
    Ví dụ:
    ``
    f = open ('test.txt', 'w')
    f.write ('xin chào')
    f.close ()
    ``

- Đối với tệp nhị phân, dữ liệu được ghi vào tệp cần có kiểu byte
    ``
    f.write (<byte>)
    ``
    Ví dụ:
    ``
    f = open ('test.dat', 'wb')
    f.write ('hello'.encode ())
    f.close ()
    ``
### Thêm  vào một tệp
- Sau khi mở tệp bằng lệnh open, đóng tệp bằng lệnh close để tránh bỏ sót nội dung tệp khi kết thúc chương trình. Để tránh quên đóng tệp sau khi mở, bạn có thể sử dụng cấu trúc with:
    ``
    với open (<tên_tệp>, <mode>, <encoding>) là f:
        # Xử lý tệp
    ``
- Với cấu trúc with, tập tin sẽ tự động đóng khi chương trình chạy xong khối bên trong with.
    Ví dụ:
    ``
    với open ('test.txt', 'w') là f:
        f.write ('Dòng1 \ n')
        f.write ('Line2 \ n')
    ``
###  Câu đố 4: Câu hỏi cho Phần 5:
- Mã trong khối cuối cùng được thực thi: Không cần biết trường hợp ngoại lệ có xảy ra hay không
- Thêm vào một tệp: Giữ nội dung trước đó của tệp
- Ghi dữ liệu vào tệp: Xóa / loại bỏ nội dung trước đó
- Các khối sau có thể được sử dụng để chấp nhận các ngoại lệ: Cả khối try và khối ngoại trừ
###  Thử thách mã hóa 5
- Viết một hàm chia hai số, thiết kế hàm theo cách mà nó xử lý ngoại lệ chia cho số không.
###  Giải pháp thử thách lập trình 5
    ``
    def chia (a, b):
        thử:
            trả lại a / b
        ngoại trừ ZeroDivisionError:
            print ("Có lỗi chia cho 0")
            trả về 0
    
    x = float (input ('Nhập một số'))
    y = float (input ('Nhập giá trị mà bạn muốn chia số'))
    kết quả = chia (x, y)
    in (kết quả)
    ``
###  Thử thách mã hóa 6
- Viết mã Python để mở một tệp có tên demo.txt và ghi một số dữ liệu ngẫu nhiên vào đó.

- Mở tệp, đọc nội dung và hiển thị chúng dưới dạng đầu ra.

- Viết mã python để thêm văn bản bổ sung vào tệp hiện có trên một dòng mới mà không xóa nội dung trước đó.
###  Giải pháp thử thách mã hóa 6
    ``
    f = open ('demo.txt', 'w')
    f.write ("xin chào")
    f.close ()
    
    # đọc dữ liệu từ tệp
    
    f = open ('demo.txt', 'r')
    print (f.read ())
    f.close ()
    
    #adding nội dung bổ sung
    
    f = open ('demo.txt', 'a')
    f.write ('\ n Xin chào lần nữa')
    f.close ()
    ``
###  Ghi chú & Tóm tắt cho Phần 5