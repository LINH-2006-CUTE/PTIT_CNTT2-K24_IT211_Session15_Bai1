Phần 1: Phân tích logic - Tại sao 'USER' vẫn vào được trang 'ADMIN'?
Nguyên nhân gốc rễ nằm ở cách SecurityFilterChain xử lý các quy tắc (rules) mà bạn đã cấu hình:

Thiếu kiểm tra quyền: .anyRequest().authenticated() chỉ kiểm tra xem
người dùng đã đăng nhập hay chưa. Nó hoàn toàn không quan tâm đến việc người dùng đó là ADMIN hay USER. Miễn là có tài
khoản, hệ thống sẽ cho phép đi tiếp.
Thứ tự ưu tiên: Spring Security áp dụng quy tắc theo thứ tự từ trên xuống dưới.
Bạn đã cấu hình permitAll() cho /.
Sau đó, bạn dùng anyRequest().authenticated().
Vì /admin/orders không khớp với /, nó sẽ rơi vào quy tắc anyRequest(). Vì quy tắc này chỉ yêu cầu "đã xác thực", nên bất
kỳ ai có tài khoản đều truy cập được.