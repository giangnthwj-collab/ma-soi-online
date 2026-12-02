MA SÓI ONLINE — Cách chạy
1. Cài Node.js 18 trở lên từ https://nodejs.org/
2. Giải nén, mở Terminal trong thư mục và chạy: node server.js
3. Mở http://localhost:3000 trên máy chủ. Trên điện thoại cùng Wi-Fi, mở http://IP-LAN-CUA-MAY-CHU:3000 (cho phép cổng 3000 qua firewall). Tạo phòng từ địa chỉ LAN để link mời dùng được trên điện thoại.
4. Để chơi qua Internet, triển khai thư mục lên dịch vụ hosting hỗ trợ Node.js chạy liên tục, lệnh start: node server.js, một instance duy nhất, HTTPS. Không dùng hosting chỉ phục vụ HTML tĩnh.
Không cần npm install. Dữ liệu phòng lưu RAM, mất khi máy chủ khởi động lại; phòng hết hạn sau 24 giờ không hoạt động. Đồng bộ bằng polling 1,2 giây. Phiên người chơi lưu trong sessionStorage của tab. Quản trò tham gia nhận bài không được xem vai người khác. Không có QR hoặc tranh minh họa riêng; dùng biểu tượng. Luật vai mở rộng chỉ là gợi ý; quản trò xử lý ngoài đời. Chưa có rate limiting, lưu trữ lâu dài hay kiểm thử tải; không phù hợp mở công khai quy mô lớn.
