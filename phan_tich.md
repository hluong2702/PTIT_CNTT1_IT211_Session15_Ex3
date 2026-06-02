Nguyên nhân gốc rễ của việc truy cập được vào /products mà không cần đăng nhập là do ứng dụng Spring Boot ban đầu thiếu cơ chế bảo mật (Security Mechanism).
•
Khi bạn xây dựng một ứng dụng web (dùng spring-boot-starter-web), Spring Boot sẽ dựa vào DispatcherServlet để định tuyến request tới Controller xử lý.
•
Mặc định, nếu bạn không thêm thư viện bảo mật như Spring Security, sẽ không có bộ lọc (Filter) nào đứng chặn ở giữa để kiểm tra xem người gửi request đã đăng nhập hay chưa. Do đó, request tới URL /products sẽ chạy thẳng vào phương thức getAllProducts() trong ProductController và trả về kết quả ngay lập tức cho bất kỳ ai biết được đường dẫn này.