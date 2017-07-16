# TÀI LIỆU MÔ TẢ THIẾT KẾ PHẦN MỀM
## 1. GIỚI THIỆU
### 1.1. Mục đích tài liệu
Đây là tài liệu mô tả chi tiết thiết kế của phần mềm CalculatorMT
### 1.2. Phạm vi tài liệu
Tài liệu này là cơ sở giao tiếp của các thành viên phát triển, là căn cứ để kiểm thử, vận hành, bảo trì.
### 1.3. Thuật ngữ và các từ viết tắt
<table>
<tr>
<th>Thuật ngữ</th>	<th>Định nghĩa</th>	<th>Giải thích</th>
</tr>
<tr>
<td></td><td></td><td></td>
</tr>
</table>

### 1.4. Tài liệu tham khảo<br/>

* IEEE 1016-1998]
## 1.5. Mô tả tài liệu<br/>
Tài liệu này gồm 6 phần với các nội dung chính như sau:<br/>
* Phần 1: Giới thiệu đưa ra mục đích và phạm vi của tài liệu<br/>
* Phần 2:Tổng quan về phần mềm. Mô tả khái quát về yêu cầu của  phần mềm đang thiết kế<br/>
* Phần 3:Thiết kế kiến trúc phần mềm. Mô tả các thành phần và sự phân rã của nó<br/>
* Phần 4: Thiết kế dữ liệu. Đưa ra danh sách chi tiết các thuộc tính, phương thức và các kiểu dữ liệu của chúng.<br/>
* Phần 5: Thiết kế thành phần. Mô tả các phương thức của các đối tượng đã nhận được trong phần 3 giả mã<br/>
* Phần 6:Thiết kế giao diện người sử dụng. Mô tả các chức năng của phần mềm từ quan điểm của người sử dụng. Giải thích làm thế nào người sử dụng sẽ có thể sử dụng phần mềm đang thiết kế để thực hiện tất cả các chức năng đã xác định và những  thông tin phần mềm phản hồi cho người sử dụng khi thực hiện các chức năng đó.<br/>
* Phần 7: Phụ lục: <br/>
		
## 2. TỔNG QUAN VỀ PHẦN MỀM <br/>
 Phần mềm máy tính (Calculator) bằng ngôn ngữ Java <br/>
* Phần mềm CalculatorMT là phần mềm máy tính đơn giản với các chức năng tính toán cơ bản nhất. Được xây dựng với ý tưởng hoàn toàn mới để tạo ra sự khác biệt về tính năng đối với các sản phẩm cùng loại.Bằng cách sử dụng hệ kí pháp Balan.
* CalculatorMT được phát triển theo mô hình 2 lớp. Presentation Layer và Business Logic Layer
* Calculator cung cấp một mô hình toàn diện cho người dùng và người lập trình dựa trên Java hiện đại-trên bất kì loại nền tảng triển khai nào.Một yếu tố quan trọng của Calculator là cung cấp nhiều chức năng thuận tiện cho việc tính toán cơ bản và cho người lập trình khi biểu diễn số nhị phân.
## 3. THIẾT KẾ KIẾN TRÚC PHẦN MỀM
### 3.1. Mô hình kiến trúc
Chức  năng của phần mềm được chia thành các mode. Sử dụng các phương thức khỏi tạo giao diện ở tầng giao diện và các phương thức xử lý logic ở tầng business. 
### 3.2. Mô tả kiến trúc
[Mô tả sự phân rã của từng thành phần. Có thể sử dụng phương pháp hướng cấu trúc hoặc phương pháp hướng đối tượng để mô tả. Nếu sử dụng phương pháp hướng cấu trúc, cần đưa ra lược đồ DFD mức đỉnh và các lược đồ phân rã cấu trúc trong các thành phần (phân hệ). Nếu sử dụng phương  pháp hướng đối tượng, cần đưa ra mô hình phân hệ, các lược đồ đối tượng, các lược đồ phân cấp (thừa kế - generalization), các lược đồ liên hợp (aggregation), và nếu có thể đưa ra đặc tả giao diện và các lược đồ tuần tự trong các thành phần (phân hệ)]
## 4. THIẾT KẾ DỮ LIỆU  <br/>
### 4.1. Mô tả dữ liệu  <br/>
[Giải thích các thông tin liên quan đến phần mềm được chuyển thành các cấu trúc dữ liệu nào]
### 4.2. Từ điển dữ liệu
[Đưa ra theo thứ tự alphabet các thực thể dữ liệu hoặc các dữ liệu chính của phần mềm cùng với kiểu và sự mô tả của chúng. Nếu trong 3.2 sử dụng phương pháp hướng cấu trúc, cần đưa ra ở đây danh sách các hàm và tham số của các hàm đó. Nếu trong 3.2 sử dụng phương pháp hướng đối tượng, cần đưa ra danh sách các đối tượng (lớp), thuộc tính, phương thức của các đối tượng (lớp) cùng với các tham số]

![diagram1](https://github.com/tranhieukk/HocOpenSource/blob/master/Untitled%20Diagram1.jpg?raw=true)
![diagrammm](https://raw.githubusercontent.com/tranhieukk/HocOpenSource/master/Untitled%20Diagram.jpg)
## 5. THIẾT KẾ CÁC THÀNH PHẦN (PHÂN HỆ)
### 5.1. Thành phần 1
[Nếu trong phần 3.2 sử dụng phương pháp hướng cấu trúc thì trong các thành phần (phân hệ) cần mô tả các chức năng bằng ngôn ngữ PDL (procedure description language) hoặc giả mã. Nếu sử dụng phương pháp hướng đối tượng trong 3.2 thì trong các thành phần (phân hệ) cần mô tả các phương thức của các đối tượng đã nhận được trong 3.2 bằng PDL hoặc giả mã.]
### 5.2. Thành phần 2
…
### 5.n. Thành phần n
## 6. THIẾT KẾ GIAO DIỆN NGƯỜI SỬ DỤNG
### 6.1. Mô tả tổng quan
[Mô tả các chức năng của phần mềm  từ quan điểm của người sử dụng. Giải thích làm thế nào người sử dụng sẽ có thể sử dụng phần mềm đang thiết kế để thực hiện tất cả các chức năng đã xác định và những thông tin phần mềm phản hồi cho người sử dụng khi thực hiện các chức năng đó.]
### 6.2. Hình ảnh giao diện

[Đưa ra hình ảnh màn hình hiển thị giao diện từ quan điểm của người sử dụng.Đây có thể là hình ảnh vẽ tay hoặc được vẽ bằng công cụ nào đó. Chỉ cần đưa ra hình ảnh càng chính xác càng tốt.]
![](https://image.ibb.co/da1aiQ/Capture.png)
![](https://image.ibb.co/mFs4ck/Capture2.png)
![](https://image.ibb.co/f4RfHk/Capture3.png)

### 6.3. Các đối tượng giao diện và hoạt động đi kèm
[Mô tả các đối tượng (button, menu,…) trên giao diện và hoạt động đi kèm với các đối tượng đó]
## 7. PHỤ LỤC
[Optional]
