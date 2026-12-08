# 1. Copy code và hỏi "Tại sao không thấy link hiện ra sau # khi submit"
## Response
Bạn không thấy dữ liệu được điền vào đường link trên thanh địa chỉ vì bạn đang sử dụng method="post".
1. Sử dụng POST
<form action="#" method="post">


Khi Submit, dữ liệu được gửi trong Request Body của HTTP Request, không xuất hiện trên URL.

Ví dụ URL vẫn là:
http://localhost:5500/index.html#


Dữ liệu được gửi ngầm trong Request Body.
2. Sử dụng GET
Nếu bạn đổi thành:
<form action="#" method="get">


Dữ liệu sẽ được nối vào URL dưới dạng Query String.

Ví dụ minh họa với các trường không chứa mật khẩu:
http://localhost:5500/index.html?fullName=Silas&level=newbie&platforms=web#


Trình duyệt sử dụng thuộc tính name làm key và dữ liệu được nhập hoặc lựa chọn làm value.
3. So sánh GET và POST
Tiêu chí	GET	POST
Dữ liệu xuất hiện trên URL	Có	Không
Vị trí dữ liệu	Query String	Request Body
Tìm kiếm, lọc dữ liệu	Phù hợp	Ít phù hợp
Đăng ký tài khoản	Không phù hợp	Phù hợp
Gửi mật khẩu	Không nên	Kết hợp HTTPS

4. Cách kiểm tra dữ liệu POST
Trong Chrome:
1. Mở Developer Tools (Cmd + Option + I trên Mac).
2. Chọn tab Network.
3. Bật Preserve log.
4. Điền form và nhấn Submit.
5. Chọn request vừa được gửi.
6. Mở tab Payload để xem Form Data.
Bạn không cần sửa action="#". Form của bạn có trường mật khẩu nên sử dụng POST là đúng. Tuy nhiên, nếu đang chạy HTML tĩnh mà chưa có Back-end, server có thể trả về lỗi khi nhận POST request.

Lưu ý: POST không tự mã hóa dữ liệu; cần HTTPS để bảo mật đường truyền.

