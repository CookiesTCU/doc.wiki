# Tài khoản quản lý
***

* Kho code chính của Calculator (Cookies Repository) được quản lý thông qua tài khoản của Trần Trung Hiếu [CookiesTCU](https://github.com/CookiesTCU)

* Tài khoản của tổ chức Calculator được quản lý bởi Ban quản trị CalculatorMT và đội ngũ phát triển code chính.

# Nguyên tắc phát triển code

***

* Tự do đóng góp: Tất cả mọi người dù là người quản lý kho code, thành viên đội code hay những người đóng góp thuộc các tổ chức, công ty, các cá nhân... đều có thể đóng góp phát triển code một cách tự do.

* Ghi công đóng góp: Việc phát triển code phải thực hiện trên kho code riêng, không được code trực tiếp trên kho code chính của CookiesTCU (kể cả tài khoản của người quản lý kho code).

* Kiểm duyệt chéo: Người quản lý kho code sẽ chịu trách nhiệm việc kiểm duyệt code được đóng góp vào kho code chính. (Nên hạn chế việc tự duyệt code của mình trên kho code chính).

# Quy trình tham gia phát triển code

***

* Để tham gia phát triển code, chỉ cần 1 tài khoản trên Github. Sau đó truy cập kho code của CalculatorMT, ấn nút Fork để copy project có sẵn thành project của mình, rồi sau đó ta có thể tự do chỉnh sửa project đó của mình.

* Chỉnh sửa xong thì ấn nút Pull Request để gửi yêu cầu đóng góp lên cho những người quản lý kho code.

* Những người quản lý kho code sẽ kiểm tra và phê duyệt các đóng góp này. Nếu đóng góp chưa đạt hoặc cần chỉnh sửa thì những người quản lý có thể viết góp ý ngay tại yêu cầu đóng góp và trả lại để người đóng góp chỉnh sửa theo góp ý và gửi lại sau khi đã sửa xong. Quá trình này diễn ra cho đến khi yêu cầu đóng góp được chấp nhận, đóng góp đó sẽ được trộn (merge) vào các nhánh phù hợp với dự án được đóng góp.

# Các chú ý

* Trong quá trình làm phải commit thường xuyên lên nhánh develop, khi xong xuôi thì merge/rebase vào nhánh master. Không nên chờ đến khi có kết quả cuối cùng mới commit lên kho code chính, vì như thế sẽ gia tăng nguy cơ xung đột code giữa các thành viên trong nhóm và giữa các nhóm với nhau.

* Quá trình phát triển, kho cá nhân của bạn (fork) trên GitHub có thể cũ so với kho gốc chính của dự án (upstream). Tham khảo thủ tục bên dưới để đồng bộ kho local với kho upstream rồi push lên kho cá nhân (fork) trên GitHub.

# Cấu hình upstream (để có thể đồng bộ các thay đổi với kho gốc chính của dự án)
* Kiểm tra các kho remote hiện tại: $ git remote -v

* Thêm kho gốc chính thành upstream: $ git remote add upstream git@github.com:CookiesTCU/CalculatorMT.git

* Kiểm tra lại lần nữa (sẽ thấy kho upstream vừa được thêm vào)


