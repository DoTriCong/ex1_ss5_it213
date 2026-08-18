# BÀI 1: Phân tích & Lựa chọn - Thiết kế mô tả Tool (Metadata Description) tối ưu

## Phương án lựa chọn

**Phương án B**

## Phân tích phương án chọn

Phương án B là phương án tối ưu nhất vì mô tả Tool vừa đủ chi tiết, rõ ràng về **mục đích nghiệp vụ**, **đầu vào**, **định dạng dữ liệu**, **điều kiện sử dụng** và **kết quả mong đợi**. Đây là những thông tin quan trọng để LLM lựa chọn đúng Tool và tạo đúng tham số khi thực hiện Function Calling trong Spring AI.

### 1. Phân biệt rõ mục đích của hai Tool

Hai Tool có nhiệm vụ khác nhau:

- `getRoomAvailability`: dùng để **kiểm tra tình trạng phòng trống** dựa trên ngày nhận phòng, ngày trả phòng và loại phòng.
- `calculateTotalPrice`: dùng để **tính tổng chi phí lưu trú** sau khi đã xác định loại phòng và số ngày ở.

Phương án B mô tả hai mục đích này rất rõ, giúp LLM phân biệt được khi nào cần kiểm tra phòng và khi nào cần tính tiền.

Ví dụ, với yêu cầu:

> "Khách muốn đặt phòng Deluxe từ ngày 2026-09-01 đến 2026-09-04, còn phòng không?"

LLM có cơ sở để lựa chọn `getRoomAvailability` và trích xuất:

- `checkInDate = 2026-09-01`
- `checkOutDate = 2026-09-04`
- `roomType = Deluxe`

Trong khi đó, nếu người dùng đã xác định phòng Deluxe và ở 3 ngày, LLM có thể lựa chọn `calculateTotalPrice` với:

- `roomType = Deluxe`
- `numberOfDays = 3`

### 2. Mô tả rõ tham số đầu vào

Phương án B chỉ rõ:

- `checkInDate` và `checkOutDate` sử dụng định dạng `yyyy-MM-dd`.
- `roomType` là loại phòng, ví dụ `Deluxe`, `Standard`.
- `numberOfDays` là số ngày lưu trú và phải lớn hơn 0.

Việc mô tả định dạng và ý nghĩa tham số giúp LLM chuyển đổi thông tin tự nhiên từ câu nói của người dùng thành dữ liệu phù hợp với schema của Tool.

Đặc biệt, ràng buộc `numberOfDays` phải lớn hơn 0 giúp hạn chế việc LLM truyền giá trị không hợp lệ.

### 3. Mô tả được mối quan hệ trong quy trình nghiệp vụ

Phương án B còn thể hiện rằng `calculateTotalPrice` **chỉ được gọi sau khi đã xác định loại phòng và số ngày lưu trú thực tế**.

Điều này rất hữu ích trong Agent có nhiều Tool, bởi LLM không chỉ cần biết Tool làm gì mà còn cần biết **khi nào nên sử dụng Tool đó**.

Một quy trình hợp lý có thể là:

1. Nhận yêu cầu đặt phòng.
2. Xác định ngày nhận phòng, ngày trả phòng và loại phòng.
3. Gọi `getRoomAvailability` để kiểm tra phòng.
4. Nếu phòng phù hợp và số ngày lưu trú đã được xác định, gọi `calculateTotalPrice`.
5. Trả kết quả cho khách hàng.

### 4. Tránh mô tả quá mức về chi tiết triển khai

Phương án B tập trung vào **ngữ nghĩa nghiệp vụ** thay vì mô tả cách Tool được triển khai bên trong.

LLM cần biết Tool có tác dụng gì, cần tham số nào và kết quả có ý nghĩa gì; LLM không cần biết Tool đang sử dụng JPA, MySQL hay một class Service cụ thể.

Do đó, B cung cấp đúng loại thông tin mà mô hình cần để quyết định Function Calling.

## Phân tích các phương án loại trừ

### Phương án A - Loại vì mô tả quá sơ sài

Phương án A có ưu điểm là ngắn gọn nhưng thiếu nhiều thông tin quan trọng.

`getRoomAvailability` chỉ được mô tả là:

> "Check phòng trống khách sạn"

Trong khi đó, `calculateTotalPrice` chỉ được mô tả là:

> "Tính toán giá tiền phòng"

Các mô tả này chưa cho LLM biết rõ:

- Cần những tham số nào.
- Ý nghĩa của từng tham số.
- Định dạng ngày tháng.
- Loại phòng được truyền như thế nào.
- Khi nào nên gọi Tool.
- Kết quả của Tool có ý nghĩa gì.

Rủi ro lớn nhất là LLM có thể lựa chọn Tool không chính xác khi câu hỏi của người dùng liên quan đồng thời đến tình trạng phòng và chi phí.

Ngoài ra, việc thiếu mô tả tham số có thể khiến LLM tạo arguments không đầy đủ hoặc không đúng định dạng. Trong Function Calling, schema của tham số vẫn rất quan trọng, nhưng description tốt giúp mô hình hiểu **ngữ nghĩa** của từng trường và ánh xạ thông tin từ câu tự nhiên sang tham số chính xác hơn.

### Phương án C - Loại vì quá thiên về kỹ thuật nội bộ

Phương án C mô tả chi tiết cách Tool được triển khai:

- Gọi phương thức trong `BookingService`.
- Kết nối MySQL.
- Sử dụng JPA.
- Truy vấn bảng `room_status`.
- Đếm bản ghi trong database.
- Mô tả kiểu trả về `double`.

Đây không phải là thông tin quan trọng đối với LLM khi lựa chọn Tool.

LLM cần hiểu **Tool dùng để làm gì trong nghiệp vụ**, chứ không cần biết Tool truy vấn MySQL bằng JPA như thế nào.

Việc đưa quá nhiều chi tiết kỹ thuật nội bộ có thể làm metadata dài và nhiễu, trong khi lại thiếu các thông tin nghiệp vụ quan trọng như định dạng `checkInDate`, `checkOutDate`, loại phòng và điều kiện `numberOfDays > 0`.

Đặc biệt, mô tả:

> "trả về kiểu double đại diện cho tích của đơn giá phòng nhân với số ngày"

chỉ nói về cách tính ở mức kỹ thuật mà chưa nhấn mạnh rõ ngữ cảnh nghiệp vụ là **tổng chi phí lưu trú của khách hàng**.

## Kết luận

**Phương án B là lựa chọn tốt nhất.**

Mô tả Tool hiệu quả cho Spring AI Function Calling nên tập trung vào:

- **Tool dùng để làm gì.**
- **Khi nào nên gọi Tool.**
- **Cần những tham số nào.**
- **Ý nghĩa và định dạng của tham số.**
- **Điều kiện/ràng buộc của dữ liệu đầu vào.**
- **Kết quả trả về có ý nghĩa nghiệp vụ gì.**

Phương án A quá ngắn nên dễ gây mơ hồ; phương án C quá thiên về chi tiết triển khai nội bộ và có thể gây nhiễu. Phương án B đạt sự cân bằng tốt nhất giữa **độ rõ ràng, tính chính xác và thông tin nghiệp vụ**, từ đó giúp LLM lựa chọn đúng Tool và truyền tham số phù hợp.
