# Bài 4 · Team Health & Growth Plan — Zenavi

> **Bản nộp 1 trang.** Điểm dưới đây là điểm nhóm chốt sơ bộ theo bằng chứng CP1–CP3; mỗi thành viên cần xác nhận lại điểm cá nhân trước khi nộp chính thức.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | :---: | :---: | --- |
| Chất lượng AI | **3,0/5** | 3–3 | Đã qua shadow mode trích xuất 8 trường, nhưng chưa có tỷ lệ sửa bản nháp trên tin nhắn Zalo thật trong D1–D7. |
| Tiến độ | **4,0/5** | 4–4 | Nhóm hoàn thành tuần tự CP0–CP3; mốc tiếp theo là xác minh D0 với S1–S5 trước khi chạy pilot. |
| Tinh thần team | **4,3/5** | 4–5 | Phân công rõ người làm và người rà soát; các giả định và điều kiện dừng được ghi minh bạch. Đức Anh đánh giá cao hơn vì quy trình phối hợp đã rõ. |
| Tốc độ ra sản phẩm | **3,0/5** | 3–3 | Chưa thể tăng lưu lượng vì còn thiếu kỹ sư tích hợp Zalo và chưa chốt quyền tối thiểu/che log với IT (S4). |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Chênh lệch lớn nhất là **1 điểm ở tinh thần team (4–5)**. Nhóm thống nhất rằng phối hợp và phân công đang tốt, nhưng chất lượng AI và tốc độ ra sản phẩm vẫn chưa được chứng minh bằng dữ liệu pilot. Vì vậy 30 ngày tới phải ưu tiên đo trên tin nhắn thật, khai thông tích hợp/bảo mật và giữ ca duyệt có người thay thế.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Đo chất lượng AI trên tin nhắn thật | Chạy pilot D1–D7 có nhân viên duyệt; ghi thời gian xử lý, tỷ lệ sửa 4 trường trọng yếu (ngày, tuyến, giá, số vé) và số khiếu nại mỗi ca. | Nguyễn Thành Tâm | Có bảng số liệu D1–D7, định nghĩa chỉ số và báo cáo đối chiếu trước/sau pilot trình S1. |
| Khai thông tích hợp và bảo mật | Gửi sơ đồ luồng dữ liệu cho S4, khóa quyền tối thiểu, che số điện thoại trong log, thử rollback và mời kỹ sư tích hợp Zalo hỗ trợ. | Trịnh Gia Huy | Có xác nhận D0 của S4 và chạy thử thành công cơ chế tạm dừng/rollback. |
| Chuẩn hóa ca duyệt và nguồn lịch/giá | Chốt ca trực, người thay thế với S2–S3; thống nhất nguồn lịch/giá chuẩn với S5; dữ liệu thiếu thì chuyển xử lý thủ công. | Vũ Đức Anh | Có lịch ca D1–D7; 100% tin nhắn pilot được nhân viên xác nhận trước khi gửi. |

- **Một năng lực cần nâng cho một vai trò:** **Evaluation & data lead (Nguyễn Thành Tâm)** — nâng trục **Business** từ **L1 (AI Literate)** lên **L2 (AI Practitioner)** bằng việc thiết kế bộ chỉ số pilot, đọc tỷ lệ bản nháp không cần sửa và chuyển số liệu D1–D7 thành hồ sơ đề xuất quyết định dùng chính thức cho S1.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư triển khai / tích hợp Zalo** — hợp tác trước theo vị trí ưu tiên #1 ở CP3, vì đây là nút thắt trực tiếp của tốc độ ra sản phẩm; cần thiết lập webhook/API, giám sát lỗi và rollback an toàn.

**Giả định cần xác minh:** Điểm của Huy và Đức Anh là điểm nhóm khởi tạo dựa trên bằng chứng repo, không thay thế phiếu tự chấm cá nhân. Nếu một thành viên xác nhận điểm khác, cập nhật lại trung bình và khoảng thấp–cao nhưng giữ nguyên nguyên tắc ưu tiên đo pilot, bảo mật và ca duyệt.
