LAB 5 – HÀM BĂM, CHỨNG CHỈ SỐ X.509 VÀ BCRYPT

Sinh viên thực hiện: Phạm Hồng Duy

MSSV: 1150070008

Ứng dụng Java Swing (Maven) thực hành các thuật toán hàm băm (MD5, SHA-1/256/512), kiểm tra tính toàn vẹn tệp tin, tạo chứng chỉ số X.509 tự ký (SHA256withRSA) và băm mật khẩu an toàn bằng BCrypt, kết hợp lưu trữ lịch sử và tài khoản trên Microsoft SQL Server.

1. Môi trường & Thư viện

JDK: Java 17

IDE: Apache NetBeans (Maven Project)

CSDL: Microsoft SQL Server Express (TCP/IP Port 14333, chế độ xác thực Mixed Mode) + SSMS

Thư viện chính (pom.xml):

mssql-jdbc (12.8.1.jre11) – Kết nối SQL Server

bcprov-jdk18on & bcpkix-jdk18on (1.78.1) – Tạo chứng chỉ số X.509

jbcrypt (0.4) – Băm và xác minh mật khẩu BCrypt

2. Cấu trúc Project (package week_05)

Lớp xử lý & DAO:

HashUtil.java, FileTextIO.java: Tiện ích băm chuỗi/tệp và đọc/ghi tệp .txt (UTF-8).

DbConfig.java, HistoryDao.java, UserDao.java: Quản lý kết nối JDBC, lưu lịch sử băm/chứng chỉ và đăng ký/đăng nhập BCrypt.

MD5Util.java, SHAUtil.java, FileHashUtil.java, SSLUtil.java, BCryptUtil.java: Xử lý nghiệp vụ cho các bài 5.1 – 5.5.

Giao diện (JFrame Form):

frm_Menu: Cửa sổ chính (main class).

frm_KetNoiSQL, frm_LichSu: Cấu hình kết nối SQL Server và xem lịch sử băm (dbo.HashHistory).

frm_MD5, frm_SHA, frm_FileHash, frm_SSL, frm_BCrypt: Giao diện thực hành tương ứng các bài 5.1 – 5.5.

3. Thiết lập cơ sở dữ liệu (SQL Server)

Mở SQL Server Configuration Manager, đảm bảo dịch vụ SQL Server (SQLEXPRESS) đang chạy, đã bật TCP/IP với TCP Port = 14333 (để trống Dynamic Ports).

Mở SSMS (Windows Authentication) và chạy lần lượt 2 script:

01_TAO_CSDL.sql: Tạo database LAB5_HamBam gồm 3 bảng (HashHistory, PasswordUsers, CertificateHistory).

02_TAO_TAI_KHOAN.sql: Tạo tài khoản lab5_user (mật khẩu LabUser@2026) và cấp quyền SELECT, INSERT.

Kiểm tra đăng nhập trong SSMS với Server 127.0.0.1,14333, tài khoản lab5_user / LabUser@2026 (tích chọn Trust server certificate).

4. Hướng dẫn biên dịch và chạy

Mở NetBeans → File → Open Project... → chọn thư mục LAB5_HamBam.

Nhấp phải tên project → chọn Clean and Build (Shift + F11) để tải thư viện và biên dịch.

Nhấn Run Project (F6) để khởi chạy cửa sổ chính frm_Menu.

Trên frm_Menu, chọn Kết nối SQL Server → nhập mật khẩu LabUser@2026 → bấm Test Connection.

Thực hiện kiểm thử lần lượt các chức năng:

5.1 MD5: Nhập abc → kiểm tra kết quả 900150983cd24fb0d6963f7d28e17f72 (32 ký tự HEX).

5.2 SHA: Nhập abc → đối chiếu SHA-1 (40), SHA-256 (64), SHA-512 (128 ký tự HEX).

5.3 File Hash: Chọn tệp hopdong.txt → bấm File Hash → Save Hash → Verify Hash (MATCH). Sửa nội dung tệp và kiểm tra lại (MISMATCH).

5.4 Chứng chỉ X.509: Bấm Generate Certificate → Save Certificate (đổi đuôi .pem.txt thành .crt để xem trên Windows).

5.5 BCrypt: Nhập mật khẩu (tối thiểu 8 ký tự) → Hash Password (2 lần ra 2 chuỗi khác nhau) → Verify Password → Register SQL → Login SQL.

Chọn Xem lịch sử băm trên ứng dụng hoặc chạy 03_KIEM_TRA.sql trong SSMS để kiểm tra dữ liệu đã lưu.
