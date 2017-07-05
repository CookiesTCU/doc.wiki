
Đây là trang mô tả quy ước code theo chuẩn dự án CalculatorMT!

### 1. Quy tắc đặt tên của dự án

**Đối với gói (package)**

Cách đặt tên gói cho một thành phần
   
* Các thành phần giao diện được đặt trong thư mục CalculatorMT/Calculator/src/calculatormt,  đây là tầng giao diện.
* Các thành phần xử lý được đặt trong thư mục CalculatorMT/Calculator/src/calculatormt/Balan/, đây là tầng xử lý logic


Tất cả các ký tự tên của packet phải đưọc viết thường.

Ví dụ:

    org.caculator.balan.convert-> Đúng

**Đối với lớp (class)**

Tên của class đặt sử dụng theo cú pháp [Camel Case] (https://en.wikipedia.org/wiki/CamelCase). Sử dụng danh từ để đặt tên cho các class. Ví dụ:

    class Customer
    class Account

Interfaces: Có thế sử dụng cú pháp [Camel Case] (https://en.wikipedia.org/wiki/CamelCase).

    Class = UserImpl, Interface = User

**Đối với biến (Variables)**

Đặt tên biến theo quy tắc mix case, viết thường ký hiệu đầu tiên của biến, và viết hoa ký tự tiếp theo. Ví dụ:

    String firstName
    int orderNumber

**Đối với hằng (Constants)**

