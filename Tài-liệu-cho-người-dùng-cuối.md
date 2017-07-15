``1.Cài đặt JDK 8.0

2.Cài đặt Netbean 8.2

3.Tải bộ mã nguồn trên git tại [đây](https://github.com/CookiesTCU/CalculatorMT/releases) 

4.Tiến hành biên dịch và chạy
## Phần mềm máy tính (Calculator) bằng ngôn ngữ Java 
Calculator cung cấp một mô hình toàn diện cho người dùng và người lập trình dựa trên Java hiện đại-trên bất kì loại nền tảng triển khai nào.Một yếu tố quan trọng của Calculator là cung cấp nhiều chức năng thuận tiện cho việc tính toán cơ bản và cho người lập trình khi biểu diễn số nhị phân.


### Độ tương thích
Calculator được xây dựng trên nền tảng Java,do đó nó có thể được sử dụng ở nhiều nền tảng bao gồm Windows,Linux hay Mac OS
### Các chức năng chính
Có ba chế độ:Basic,Advanced,Program


**1.Basic**

![](https://image.ibb.co/da1aiQ/Capture.png)
Phần Basic hiển thị chức năng tính toán cơ bản gồm cộng trừ nhân chia,căn bậc 2,bình phương 

**2.Advanced**

Phần này,ngoài chức năng tính toán cơ bản,còn có tính các góc trong hình học:sin,cos,tan,tính pi,đổi góc ra radian

![](https://image.ibb.co/mFs4ck/Capture2.png)

**3.Program**

Phần này trình bày các chức năng bổ sung của các phép toán thao tác bit được sử dụng trong chương trình máy tính:AND,OR,XOR,NOT,lựa chọn đổi số nhị phân sang hệ hexa,hệ oct,hệ dec

![](https://image.ibb.co/f4RfHk/Capture3.png)

### Điều kiện tiên quyết
Bạn phải cài đặt Netbeans with JDK 8 trước khi sử dụng chương trình

Đường link:[http://http://www.oracle.com/technetwork/articles/javase/jdk-netbeans-jsp-142931.html](http://http://www.oracle.com/technetwork/articles/javase/jdk-netbeans-jsp-142931.html)

###Hướng dẫn sử dụng
Bạn nhấn vào ô màu xanh Clone or download chọn Download Zip đề tải về máy

![](https://image.ibb.co/nuc4ck/Capture4.png)

Sau khi tải về,giải nén ra,sử dụng Netbeans để mở ra

Chọn File,sau đó chọn Open Projects
 
![](https://image.ibb.co/kmUynk/Capture5.png)

Mở đến thư mục bạn vừa giải nén, chọn Calculator sau đó mở ra,chọn nút biểu tượng tam giác màu xanh để chạy chương trình.

![](https://image.ibb.co/c79nf5/Capture6.png)

Nếu bạn không thể chạy chương trình,hãy chạy nó trong command-line máy tính các bạn 

Windows 7/8
 
Nhấn **Start** , trong ô tìm kiếm nhấn tìm **Command-prompt**

Windows 10

Nhấn chuột phải vào **Start**,chọn **Command-prompt**

Sau khi mở ra, bạn biên dịch chương trình trong thư mục Calculator/src/calculatormt/CalculatorMT.java

Bấm lệnh javac Calculator.java để biên dịch

Bấm lệnh java Calculator để chãy chương trình
# Cú pháp
1. CHỨC NĂNG
    Máy tính gồm có 3 giao diện chính tương đương với 3 mảng đó là:
    - Basic: Chế độ bình thường
    - Advanced: Chế độ nâng cao
    - Program: Chế độ dành cho lập trình viên
    
2. CÁCH SỬ DỤNG CƠ BẢN
    - Trong mỗi chế độ có các nút để nhập biểu thức hoặc bạn cũng có thể nhập biểu thức bằng tay
    - Sau khi nhập xong bạn ấn bằng để xem kết quả, nếu biểu thức sai thì sẽ có thông báo Math error!
    - Riêng trong chế độ Advanced có các biến vA, vB, ... để lưu lại giá trị tính toán, sử dụng phím STO để lưu kết quả vào các biến đó
    - Với chế độ Program một số phím sẽ không thể sử dụng được (nếu dùng sẽ thông báo Math error!) tùy vào hệ cơ số bạn dùng là hệ nào (ví dụ trong hệ 10 thì không dùng được các số A, B, ...)
    
3. CÁC TỔ HỢP PHÍM THAY THẾ
<table>
<tr>
    <th>Phím</th><th>Khi ấn nút</th><th>Khi gõ tay</th>
</tr>
   <tr>
    <td>√</td>	     <td>   √</td>	        <td>   sqrt</td>
</tr>
   <tr>
  <td>  ⁿ√</td>	      <td> 3ⁿ√81 </td>  	<td>3sqrt81</td>
</tr>
   <tr>
  <td>  ²</td>	        <td> ²	 </td>        <td>   ^2</td>
</tr>
   <tr>
 <td>   π</td>	        <td> π    </td>            <td>  pi</td>
</tr>
   <tr>
   <td> nCr </td> 	<td>ℂ   </td>          <td>	nCr</td>
</tr>
   <tr>
  <td>  nPr</td>	        <td> ℙ	  </td>     <td> nPr</td>
</tr>
   <tr>
  <td>  arsin</td>	<td>arcsin </td> 	<td>arcsin</td>
</tr>
   <tr>
  <td>STO</td>	        <td> sto  </td>  	<td>sto</td>
</tr>
   <tr>
  <td>  ≪</td>	        <td> ≪ </td>           <td>  <<</td>
</tr>
   <tr>
  <td>  ≫</td>	          <td>≫</td>	        <td> >></td>
</tr>
   <tr>
    <td>And</td>	         <td> ∧	</td>       <td> And</td>
</tr>
   <tr>
   <td> Or </td>       	<td>∨	</td>       <td>  Or</td>
</tr>
   <tr>
   <td> Xor</td>	         <td> ⊻ </td>    	<td>Xor</td>
</tr>
   <tr>
    <td>Not  </td>	<td>¬  </td>     	<td>Not</td>
</tr>
   </table>
