1. Các Quyết định Kiến trúc & Lý do cụ thể
   A. Lựa chọn SOAP cho Hệ thống Legacy Core Banking

Đảm bảo tính ACID trong giao dịch phân tán: Core banking đòi hỏi tính nhất quán dữ liệu tuyệt đối (ví dụ: chuyển tiền liên ngân hàng). SOAP cung cấp tiêu chuẩn WS-AtomicTransaction, đảm bảo giao dịch hoặc thành công trọn vẹn, hoặc rollback hoàn toàn, điều mà REST không có sẵn.

Bảo mật cấp độ thông điệp: Các giao dịch tài chính cốt lõi đi qua nhiều hệ thống nội bộ cần tiêu chuẩn WS-Security để đảm bảo thông điệp không bị can thiệp, ngay cả khi đường truyền bị phá vỡ.

Tính toàn vẹn của Hợp đồng (Contract-driven): WSDL của SOAP hoạt động như một hợp đồng pháp lý nghiêm ngặt giữa các hệ thống, đảm bảo không có bất kỳ sai lệch nào về kiểu dữ liệu (data typing) trong quá trình xử lý tiền tệ.

B. Lựa chọn REST cho Hệ thống Microservices

Tối ưu Trải nghiệm Người dùng (UX): Ứng dụng Mobile và Web cần phản hồi tức thì. REST kết hợp với JSON mang lại tốc độ truyền tải nhanh chóng và tiêu tốn ít tài nguyên của thiết bị người dùng.

Khả năng Mở rộng Đàn hồi (Elastic Scalability): Do tính chất Stateless của REST, công ty có thể dễ dàng khởi tạo thêm hàng chục instance của Microservice trong các dịp cao điểm (lễ, tết) để chịu tải mà không lo đồng bộ trạng thái phức tạp.

Tăng tốc độ Time-to-Market: Nhóm phát triển Mobile/Web có thể đẩy nhanh tiến độ làm việc, dễ dàng tạo ra các phiên bản API mới (versioning) mà không làm ảnh hưởng đến toàn bộ hệ thống.

2. Khuyến nghị Triển khai (Mô hình cầu nối)
   Để hai hệ thống này (SOAP Legacy và REST Microservices) giao tiếp được với nhau mà không gây ảnh hưởng đến hiệu suất, công ty bắt buộc phải triển khai một API Gateway hoặc một Enterprise Service Bus (ESB) đứng ở giữa. Lớp trung gian này sẽ đóng vai trò "phiên dịch":

Nhận request REST/JSON từ Microservices.

Chuyển đổi (Transform) sang SOAP/XML để gọi vào Core Banking.

Nhận kết quả SOAP/XML, dịch ngược lại thành REST/JSON và trả về cho Client.

3. Bảng Thuật ngữ Cốt lõi (Glossary)
   SOAP (Simple Object Access Protocol): Giao thức nhắn tin tiêu chuẩn hóa, sử dụng định dạng XML. Phù hợp cho môi trường doanh nghiệp khắt khe nhờ các tiêu chuẩn tích hợp chặt chẽ (WS-*).

REST (Representational State Transfer): Kiểu kiến trúc phần mềm (không phải giao thức). Nó sử dụng các tiêu chuẩn web hiện có (thường là HTTP) để giao tiếp, nổi bật bởi sự đơn giản, nhẹ và linh hoạt.

WSDL (Web Services Description Language): Tài liệu XML mô tả chi tiết cách thức giao tiếp với một SOAP Web Service (các hàm, tham số, kiểu dữ liệu). Nó đóng vai trò như một bản hợp đồng ràng buộc.

XML (eXtensible Markup Language): Ngôn ngữ đánh dấu có cấu trúc chặt chẽ, nặng về cú pháp, là định dạng dữ liệu bắt buộc của SOAP.

JSON (JavaScript Object Notation): Định dạng trao đổi dữ liệu nhẹ, dễ đọc cho con người và dễ phân tích cú pháp cho máy tính, thường được sử dụng làm chuẩn giao tiếp cho REST.

Stateless (Phi trạng thái): Nguyên tắc thiết kế của REST, trong đó server không lưu trữ bất kỳ thông tin nào về client giữa các request. Mỗi request phải chứa đầy đủ thông tin cần thiết để server hiểu và xử lý.

WS-Security: Tiêu chuẩn bảo mật mở rộng của SOAP, cung cấp các tính năng mã hóa, chữ ký số và token ngay bên trong nội dung (payload) của thông điệp XML.