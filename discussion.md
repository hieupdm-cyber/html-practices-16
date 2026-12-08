# 1. Sự khác biệt giữa id và name là gì?
- id: Định danh duy nhất cho một phần tử HTML, dùng để liên kết với label, CSS hoặc JavaScript.
- name: Xác định tên trường dữ liệu khi gửi form đến Backend.
Backend nhận dữ liệu dựa trên name, không phải id.

# 2. Tại sao các nút radio trong phần "Trình độ" chỉ cho phép chọn một?

Vì các nút radio có cùng thuộc tính name="level". Trình duyệt hiểu chúng thuộc cùng một nhóm nên chỉ cho phép chọn một giá trị. Trong code của em hiện có 2 lựa chọn.

# 3. Giải thích ý nghĩa của chuỗi trên URL sau khi bấm Submit.

Khi sử dụng method="GET", dữ liệu được nối vào URL dưới dạng Query String:
?fullName=Silas&level=newbie&platforms=web
- ?: Bắt đầu chuỗi truy vấn.
- =: Phân cách tên trường (name) và giá trị (value).
- &: Phân cách các cặp dữ liệu.
Tuy nhiên, code hiện tại của em sử dụng method="POST" nên dữ liệu được gửi trong Request Body thay vì hiển thị trên URL. Đây là lựa chọn phù hợp vì form có trường mật khẩu.