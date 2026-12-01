LAB 4 – Trao đổi khóa Diffie–Hellman và TCP Socket
Sinh viên: Phạm Hồng Duy
MSSV: 1150070008
Nội dung thực hành
- Chuẩn bị: Tạo project Java Maven trên NetBeans, xây dựng các lớp xử lý CryptoUtil, LocalExchange, FileTextIO, DbConfig và HistoryDao.
- SQL Server: Tạo cơ sở dữ liệu LAB4_DHSocket, bảng dbo.EventHistory, cấu hình và kiểm tra kết nối.
- Bài 4.1 – Diffie–Hellman: Thực hành với Alice và Bob để tạo, trao đổi khóa công khai và tính khóa chung; sử dụng khóa dẫn xuất để mã hóa, giải mã bằng DESCS.
- Bài 4.2 – TCP Socket: Thực hành giao tiếp giữa Client và Server.
Công nghệ
Java 17, Apache NetBeans, Maven, Java Swing, Diffie–Hellman, DES/AES-GCM, TCP Socket và Microsoft SQL Server.
Cách chạy
1. Mở project LAB4_DHSocket trong NetBeans.
2. Chọn Clean and Build để biên dịch.
3. Chạy frm_Menu.java hoặc từng form để kiểm thử.
4. Tại form kết nối SQL Server, nhập thông tin tài khoản đã cấu hình và chọn Test Connection.
5. Thực hành theo thứ tự Alice → Bob → DESCS → Client/Server; xem lịch sử thao tác trên SQL Server nếu đã kết nối thành công.
Minh chứng trong báo cáo
Báo cáo MAVENLAB4.docx gồm hình ảnh Build Project, Build các lớp, tạo database, kết nối và kiểm tra SQL, giao diện Alice, Bob, trao đổi khóa, DESCS và Client–Server.
