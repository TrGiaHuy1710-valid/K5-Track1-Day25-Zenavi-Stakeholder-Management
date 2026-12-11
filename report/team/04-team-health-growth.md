# Bài 4 · Team Health & Growth Plan — Zenavi

> **Bản nộp 1 trang.** Khung kế hoạch bên dưới do Nguyễn Thành Tâm tổng hợp theo hiện trạng CP1–CP3. Điểm trung bình, khoảng thấp–cao và chỗ lệch lớn nhất đang dùng điểm khởi tạo của Tâm và **chờ Trịnh Gia Huy + Vũ Đức Anh điền điểm cá nhân** tại [phiếu nháp](../working/04-diem-ca-nhan.md) để chốt số cuối cùng.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | :---: | :---: | --- |
| Chất lượng AI | 3 *(tạm tính từ Tâm; chờ Huy & Đức Anh)* | [chờ đủ 3 người] | Đã qua *shadow mode* trích xuất 8 trường, nhưng chưa có số liệu đo tỷ lệ sửa bản nháp trên tin nhắn Zalo thật từ D1–D7. |
| Tiến độ | 4 *(tạm tính từ Tâm; chờ Huy & Đức Anh)* | [chờ đủ 3 người] | Nhóm hoàn thành tuần tự CP0–CP3 đúng hạn; mốc tiếp theo là xác minh D0 với S1–S5 trước khi chạy pilot. |
| Tinh thần team | 4 *(tạm tính từ Tâm; chờ Huy & Đức Anh)* | [chờ đủ 3 người] | Phân công rõ người làm và người rà soát theo từng chặng; mọi giả định đều được ghi minh bạch để tránh hiểu nhầm. |
| Tốc độ ra sản phẩm | 3 *(tạm tính từ Tâm; chờ Huy & Đức Anh)* | [chờ đủ 3 người] | Chưa thể tăng lưu lượng ngay vì còn thiếu vai trò tích hợp Zalo và chưa chốt quyền tối thiểu/che log với IT (S4). |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** `[Chờ đủ điểm của Trịnh Gia Huy và Vũ Đức Anh để xác định khía cạnh lệch cao nhất]`. Trước mắt, hai khía cạnh thấp nhất (3/5) đều rơi vào **Chất lượng AI (thiếu đo lường thực tế)** và **Tốc độ ra sản phẩm (vướng tích hợp & quyền bảo mật)** — cho thấy nhóm cần ưu tiên đưa hệ thống vào pilot có kiểm soát (D1–D7) và đo bằng chứng thay vì chỉ đánh giá nội bộ.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Đo chất lượng AI trên tin nhắn thật | Chạy pilot D1–D7 có nhân viên duyệt; ghi nhận thời gian xử lý, tỷ lệ sửa 4 trường trọng yếu (ngày, tuyến, giá, số vé) và số khiếu nại mỗi ca. | Nguyễn Thành Tâm | Có bảng tổng hợp số liệu D1–D7 và báo cáo đối chiếu trước/sau pilot trình S1. |
| Khai thông tích hợp & bảo mật trước mở rộng | Gửi sơ đồ luồng dữ liệu cho S4 (IT), khóa quyền tối thiểu, che số điện thoại trong log và mời kỹ sư tích hợp Zalo hỗ trợ kết nối + rollback. | Trịnh Gia Huy | Có xác nhận bằng văn bản/biên bản D0 từ S4 và cơ chế tạm dừng/rollback chạy thử thành công. |
| Chuẩn hóa ca duyệt & nguồn lịch/giá | Chốt ca trực duyệt, người thay thế khi đông khách với S2–S3 và thống nhất nguồn lịch/giá chuẩn với S5 để không dùng dữ liệu cũ. | Vũ Đức Anh | Đủ lịch ca trực D1–D7, 100% tin nhắn pilot có nhân viên xác nhận trước khi gửi. |

- **Một năng lực cần nâng cho một vai trò:** **Evaluation & data lead (Nguyễn Thành Tâm)** — nâng năng lực trên trục **Business** từ mức **L1 (AI Literate)** lên **L2 (AI Practitioner)** thông qua việc tự thiết kế bộ chỉ số đo hiệu quả pilot (tỷ lệ bản nháp không cần sửa, thời gian tiết kiệm thực tế) và chuyển hóa số liệu D1–D7 thành hồ sơ đề xuất quyết định dùng chính thức cho chủ nhà xe (S1).
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư triển khai / tích hợp Zalo (hợp tác trước ở vị trí ưu tiên #1 theo [CP3](03-ai-team.md))** — vì đây là điểm nghẽn trực tiếp làm chậm tốc độ ra sản phẩm; cần người thiết lập webhook/API ổn định, giám sát lỗi và rollback để team chuyển từ *shadow mode* sang pilot an toàn.
