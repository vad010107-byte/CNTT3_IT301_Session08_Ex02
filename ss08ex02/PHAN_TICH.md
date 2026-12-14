# PHÂN TÍCH LỖI DANH SÁCH PHÁT

## 1. Lỗi trong add_last()

Ban đầu danh sách rỗng:

head = None
tail = None
size = 0

Sau add_last("ZM001"):

head -> ZM001 -> None
tail -> ZM001
size = 1

Sau add_last("ZM002"):

head -> ZM001 -> ZM002 -> None
tail vẫn trỏ tới ZM001
size = 2

Sau add_last("ZM003"):

Do tail vẫn trỏ tới ZM001, lệnh tail.next = node nối ZM003 trực tiếp sau ZM001, làm mất liên kết tới ZM002.

Danh sách lúc này:

head -> ZM001 -> ZM003 -> None
tail vẫn trỏ tới ZM001
size = 3

Node ZM002 vẫn có thể còn trong bộ nhớ nhưng không còn node nào trong danh sách trỏ tới nó.

Cần thêm lệnh:

`self.tail = node`

ở nhánh else, ngay sau khi nối node mới vào cuối danh sách.

## 2. Lỗi trong add_first()

Khi gọi morning.add_first("ZM010") trên danh sách rỗng:

head trỏ tới node ZM010.
tail vẫn là None.

Khi gọi add_last("ZM011"), chương trình thực hiện:

`self.tail.next = node`

Do tail đang là None nên gây lỗi AttributeError.

Cần kiểm tra nếu danh sách đang rỗng thì sau khi thêm node đầu tiên bằng add_first, phải cập nhật:

`self.tail = node`

## 3. Lỗi biến size

Số bài in ra là 3 thay vì 4 vì phương thức add_first() quên tăng size.

Cần thêm:

`self.size += 1`

vào phương thức add_first().

Mỗi lần thêm một node, size phải tăng đúng 1.

## 4. Độ phức tạp Big-O

- add_first(): O(1), vì chỉ cần tạo node mới và cập nhật một số con trỏ.
- add_last(): O(1), vì có tail nên có thể nối node mới trực tiếp vào cuối danh sách mà không cần duyệt toàn bộ danh sách.

Sau khi sửa, cả hai phương thức đều hoạt động trong O(1).