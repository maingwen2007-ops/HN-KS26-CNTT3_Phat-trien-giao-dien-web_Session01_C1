# 1.
| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
|---|---|---|---|
| A | 	Chỉ máy có tệp ở đúng đường dẫn đó | Trình duyệt hiện ERR_FILE_NOT_FOUND | Đây là đường dẫn tuyệt đối chỉ có ở trên máy Vy, những máy khác không có cây thư mục giống hệt sẽ không mở được |
| B | Tất cả mọi người đều có thể mở khi máy có kết nối mạng | Trình duyệt hiện ra nội dung trang web | File index.html đã được Vy đẩy lên máy chủ có đường dẫn là https://kytucxa.example/phong-tu-hoc/index.html |
| C | Không ai mở được | Không thể truy cập trang web | Đường dẫn bị gõ sai thiếu chữ e trong **index.html** thành **indx.html** |
# 2.
Đường dẫn: https://kytucxa.example/phong-tu-hoc/index.html

- **https://**: GIúp trình duyệt biết cách giao tiếp an toàn  với máy chủ.
- **kytucxa.example**: Giúp trình duyệt xác định máy chủ đích trên mạng cần gửi yêu cầu tới.
- **phong-tu-hoc/index.html**: Cho máy chủ biết tệp index.html đang được yêu cầu trên máy chủ
# 3.
Mã lỗi: **ERR_FILE_NOT_FOUND**
# 4.
Chọn địa chỉ B để dán lên bảng tin vì nó có thể truy cập được ở nhiều máy khác nhau.
