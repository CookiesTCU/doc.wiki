# QUI ĐỊNH CHUNG VỀ CHUẨN LẬP TRÌNH
## I. TỔ CHỨC TẬP TIN, THƯ MỤC
- Đặt tên tập tin ngắn gọn (độ dài tên tập tin nên <=8 ký tự)
- Lưu mỗi lớp trong một tập tin riêng biệt và tên tập tin phải trùng với tên lớp.
- Mỗi Namespace được đặt trong một thư mục riêng, phân cấp thư mục theo phân cấp
của Namespace
## II. NGẮT DÒNG, THỤT VÀO ĐẦU DÒNG
- Khi một biểu thức quá dài, ta phải ngắt dòng biểu thức đó theo nguyên tắc sau:
o Ngắt sau dấu phẩy
o Ngắt sau phép toán
o Ngắt theo độ ưu tiên của các phép toán
o Canh lề dòng sau khi ngắt phải ngang bằng với dòng trên tại cùng độ ưu tiên
của phép toán
Ví dụ:
double x =a * b / (d – e + f) +
 4 * g;
- Các dòng lệnh cùng cấp phải đặt thẳng hàng (canh lề trái), các dòng lệnh cấp con
phải thụt vào 1 khoảng Tab so với dòng lệnh cấp cha.
## III. KHOẢNG TRẮNG
- Không được phép gõ 2 hoặc nhiều khoảng trắng liên tiếp nhau.
- Không được gõ khoảng trắng ở đầu dòng lệnh.
- Giữa các phép toán và toán hạng phải có khoảng trắng.
- Sau dấu phẩy phải có 1 khoảng trắng (trường hợp truyền tham số cho hàm)
## IV. CHÚ THÍCH
- Chú thích 1 đoạn: sử dụng cặp dấu /*….*/
- Chú thích 1 dòng: sử dụng //
- Tất cả các hàm tự tạo đều phải có chú thích phía trước theo cú pháp sau:

* //Description: <mô tả chức năng của hàm>
* //Return: <Mô tả kết quả trả về của hàm>
* //Input:
* //biến 1: <mô tả>
* //biến 2: <mô tả>
………………….
*Output: (đối với hàm có các biến tham chiếu)
* //biến 1: <mô tả>
* //biến 2: <mô tả>
## V. KHAI BÁO BIẾN
- Nên khai báo mỗi biến trên 1 dòng.
- Phía sau biến chú thích công dụng của biến, giá trị có thể nhận được (nếu cần)
Ví dụ:
int nCount = 0; // đếm số lượng mặt hàng thoả điều kiện
- Tất cả các biến khi khai báo đều phải khởi tạo giá trị ban đầu.
- Nếu có nhiều biến khai báo gần nhau  định dạng các khai báo đó theo dạng bảng
(table).
Ví dụ:
string strConn = “DSN=ABC”;
int nRow = 0;
float fTotal = 0;
## VI. ĐỊNH NGHĨA LỚP / INTERFACE
- Dấu “{“ phải được đặt ở dòng kế tiếp sau dòng định nghĩa lớp (hoặc khai báo phương
thức)
- Dấu “}” phải được đặt thẳng hàng với dấu “{“ tương ứng của nó và phải được đặt
trên 1 dòng riêng.
- Giữa tên phương thức và dấu “(“ phía sau không có khoảng trắng.
- Bên trong 1 lớp / Interface, dữ liệu + phương thức phải được nhóm lại và được đặt
theo trình tự sau:
o Biến public
o Biến cục bộ
o Phương thức khởi tạo + huỷ
o Các hàm xử lý sự kiện
o Các hàm tự tạo
(Có thể dùng #region để nhóm các biến, phương thức cùng loại lại với nhau)
## VII. CÂU LỆNH <br/>
- Mỗi câu lệnh nên đặt trên 1 dòng riêng. <br/>
- Câu lệnh return cuối cùng trong hàm nên có dòng trống phía trước. <br/>
### 1. Câu lệnh if, if-else, if else – ifelse <br/>
if (điều kiện) <br/>
Lệnh P; <br/>
if (điều kiện) <br/>
Lệnh P; <br/>
else <br/>
Lệnh Q; <br/>
if (điều kiện 1) <br/>
Lệnh P1; <br/>
else if (điều kiện 2) <br/>
Lệnh P2; <br/>
………………………
else <br/>
Lệnh Q; <br/>
### 2. for / foreach <br/>
for (int i=0; i<n; i++) <br/>
{ <br/>
Lệnh P1; <br/>
Lệnh P2; <br/>
………….. <br/>
} <br/>
foreach (int i in IntList) <br/>
{ <br/>
Lệnh P1; <br/>
Lệnh P2; <br/>
………….. <br/>
} <br/>
### 3. while / do-while <br/>
while (điều kiện) <br/>
Lệnh P; <br/>
do <br/>
{ <br/>
Lệnh P1; <br/>
Lệnh P2; <br/>
…………… <br/>
}while (điều kiện) <br/>
### 4. switch case <br/>
switch (điều kiện) <br/>
{ <br/>
case <giá trị 1>: <br/>
Lệnh P1; <br/>
………….. <br/>
break; <br/>
case <giá trị 2>: <br/>
Lệnh P1; <br/>
………….. <br/>
break; <br/>
…………………… <br/>
default: <br/>
Lệnh Q1; <br/>
……… <br/>
} <br/> 
### 5. try-catch <br/>
try <br/>
{ <br/>
………… <br/>
}catch() <br/>
{ <br/>
………... <br/>
} <br/>
Hoặc <br/>
try <br/>
{ <br/>
…………. <br/>
}catch(…..) <br/>
{ <br/>
………… <br/>
} <br/>
finally <br/>
{ <br/>
……….. <br/>
} <br/>
### 6. Dòng trống (Blank Lines) <br/>
- Giữa các phương thức trong 1 lớp phải có 1 dòng trống tách biệt. <br/>
- Giữa các phương thức và các thuộc tính phải có 1 dòng trống. <br/>
- Giữa các biến cục bộ và câu lệnh đầu tiên trong phương thức nên có 1 dòng trống (để dễ đọc) <br/>
- Giữa các phần (section) bên trong 1 phương thức nên có 1 dòng trống (để dễ đọc) <br/>
## VIII. QUI ƯỚC ĐẶT TÊN <br/>
### 1. Tên lớp <br/>
- Tên lớp phải là danh từ hoặc cụm danh từ <br/>
- Sử dụng cách viết hoa của Pascal <br/>
### 2. Tên Interface <br/>
- Tên interface phải là danh từ, cụm danh từ hoặc tính từ <br/>
- Sử dụng cách viết hoa của Pascal <br/>
- Bắt đầu bằng tiếp đầu ngữ “I” <br/>
### 3. Tên phương thức (hàm) <br/>
- Tên phương thức sử dụng động từ hay cụm động từ. <br/>
- Sử dụng cách viết hoa của Pascal <br/>
- Tiếp đầu ngữ: <br/>
o Phương thức cục bộ: “mfnc” <br/>
o Phương thức toàn cục: ”pfnc” <br/>
o Phương thức tĩnh: ”sfnc” <br/>
### 4. Tên biến <br/>
- Các biến chạy dùng trong vòng lặp: i, j, k, l, m, n <br/>
- Các biến khác được đặt tên theo nguyên tắc sau: <br/>
[<Phạm vi>_]<tiếp đầu ngữ><tên biến> <br/>
Trong đó: <br/>
• Phạm vi: <br/>
+ Biến public trong lớp/interface: dùng “p”. <br/>
Đối với biến public chỉ input dữ liệu vào  dùng “pi” <br/>
Đối với biến public chỉ output dữ liệu vào  dùng “po” <br/>
+ Biến private/protected: dùng “m” <br/>
Tham khảo thêm [Quy tắc viết mã  nguồn](https://github.com/CookiesTCU/doc/wiki/Quy-t%E1%BA%AFc-vi%E1%BA%BFt-m%C3%A3-ngu%E1%BB%93n-CalculatorMT)
