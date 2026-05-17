Phần 1 - Phân tích Logic & Quyết định Kiến trúc

Hiệu suất (Performance):

REST: Rất nhẹ và nhanh. Việc hỗ trợ định dạng JSON giúp giảm thiểu băng thông mạng và tối ưu hóa thời gian phân tích cú pháp (parsing) trên các thiết bị di động/trình duyệt.

SOAP: Khá nặng nề do dữ liệu được gói gọn trong các phong bì XML (SOAP Envelope) phức tạp. Quá trình serialize/deserialize XML tốn nhiều tài nguyên CPU và băng thông hơn.

Bảo mật (Security):

SOAP: Vượt trội trong môi trường doanh nghiệp. Nó tích hợp sẵn bộ tiêu chuẩn WS-Security, cho phép mã hóa từng phần thông điệp (message-level security) và định tuyến an toàn qua nhiều máy chủ trung gian mà không làm mất tính toàn vẹn.

REST: Dựa chủ yếu vào bảo mật đường truyền (HTTPS/TLS) và các cơ chế token (OAuth2, JWT). Rất an toàn cho kết nối điểm - điểm (client-to-server), nhưng thiếu các tiêu chuẩn tích hợp sâu cho giao dịch đa bước phức tạp.

Độ phức tạp (Complexity):

SOAP: Độ phức tạp cao. Yêu cầu định nghĩa cấu trúc chặt chẽ qua WSDL. Mọi thay đổi đều đòi hỏi hai bên client-server phải cập nhật lại contract.

REST: Rất đơn giản, trực quan. Dựa trên các HTTP method quen thuộc (GET, POST, PUT, DELETE) nên việc học và áp dụng cực kỳ nhanh chóng.

Khả năng phát triển (Development & Scalability):

REST: Hoàn hảo cho Microservices nhờ bản chất "Stateless" (phi trạng thái). Hệ thống có thể dễ dàng nhân bản (scale out) để chịu tải. Quá trình CI/CD cũng diễn ra mượt mà hơn.

SOAP: Có thể lưu trạng thái (Stateful), khiến việc scale ngang trở nên khó khăn hơn. Quá trình phát triển các tính năng mới cũng chậm chạp hơn do sự cồng kềnh của giao thức.

Khả năng tích hợp (Integration):

SOAP: Tương thích tuyệt đối với các hệ thống Legacy (Mainframe, ESB) đã tồn tại hàng chục năm trong ngân hàng.

REST: Là "ngôn ngữ chung" của web và mobile hiện đại, dễ dàng tích hợp với bất kỳ nền tảng frontend nào.

Đề xuất chiến lược:

Hệ thống Legacy (Core Banking): Bắt buộc sử dụng SOAP.

Hệ thống Microservices (User-facing apps): Bắt buộc sử dụng REST.