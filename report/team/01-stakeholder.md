# CP1 · Zenavi — Bản đồ stakeholder và chiến lược

**Bản nộp một trang:** [01-stakeholder.pdf](01-stakeholder.pdf). **Phụ trách:** Vũ Đức Anh · 2A202603714.

**Bối cảnh đã có:** Theo [README](../../README.md), trợ lý Zalo trích xuất 8 trường và soạn phản hồi; nhân viên duyệt, AI không tự đặt/giữ vé. Dự án đang pilot có người duyệt, chuẩn bị mở rộng đánh giá sau shadow mode.

**Giả định cần xác minh:** Bảy vai trò, mức ảnh hưởng/quan tâm, thái độ và quyền bên dưới là đề xuất; chưa có phỏng vấn xác nhận. Top 2 Champion là ứng viên, hai người thận trọng là giả định; chưa có bằng chứng về Blocker. Vai trò có thể kiêm nhiệm. **D0** là buổi xác minh trước khi mở rộng pilot, **D1** là ngày đầu sau khi được duyệt, **D7** là cuối tuần thử đầu tiên; đây là mốc đề xuất.

## Ma trận ảnh hưởng – quan tâm

Ảnh hưởng cao khi có quyền duyệt/dừng, chặn kết nối, giữ nguồn dữ liệu hoặc quyết định sử dụng thực tế. Quan tâm cao khi công việc hằng ngày bị tác động; thấp khi chỉ tham gia ở mốc duyệt hoặc chưa nằm trong pilot.

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** S1 Chủ nhà xe — duyệt ngân sách/phạm vi, chỉ xem kết quả theo mốc; S4 Phụ trách IT/bảo mật — chặn kết nối, chỉ rà ở mốc cấp quyền. | **Quản lý chặt:** S2 Quản lý vận hành — phân ca, duyệt/dừng thử, theo dõi hằng ngày; S3 Nhân viên bán vé — quyết định dùng/sửa/bỏ nháp, kiểm tra từng tin; S5 Người quản lý lịch chạy/giá vé — giữ nguồn đầu vào, cập nhật hằng ngày. |
| **Ảnh hưởng thấp** | **Theo dõi:** S7 Nhân viên chi nhánh chưa pilot — chưa có quyền với pilot, chưa đổi quy trình. | **Thông tin đầy đủ:** S6 Khách nhắn Zalo — trực tiếp chịu phản hồi, từng khách không quyết định triển khai. |

## Đánh giá và chiến lược

| Người / vai trò | Thái độ dự kiến · ưu tiên | Được / mất | Mối lo | Hành động tiếp theo · đầu mối | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **S1 Chủ nhà xe** | Ủng hộ có điều kiện · ứng viên **Champion 1** | Phục vụ nhanh hơn / tốn chi phí, chịu rủi ro uy tín | AI báo sai lịch/giá gây khiếu nại | Huy trình phạm vi, cách đo thời gian/lỗi và điều kiện dừng; xin duyệt pilot có người kiểm tra. | D0; báo cáo D7 |
| **S2 Quản lý vận hành** | Ủng hộ có điều kiện · ứng viên **Champion 2** | Giảm việc lặp lại / thêm việc giám sát | Không có người duyệt khi đông khách | Đức Anh cùng quản lý chốt ca trực, người thay thế và cách quay về xử lý thủ công; xác nhận quyền dừng. | D0; rà cuối mỗi ca |
| **S3 Nhân viên bán vé** | **Thận trọng 2** | Bớt nhập tay / phải sửa nháp, lo bị thay thế | Sai ngày, tuyến hoặc số vé; tăng việc sửa | Đức Anh mời nhân viên thử tin thiếu/nhầm trường; cùng chốt mục bắt buộc kiểm tra và ghi thời gian sửa. Chỉ gửi sau khi người duyệt xác nhận. | Trước D1; lấy phản hồi cuối ca |
| **S4 Phụ trách IT/bảo mật** | **Thận trọng 1** | Rõ quyền truy cập / thêm trách nhiệm vận hành | Lộ số điện thoại, cấp quyền quá rộng | Huy gửi sơ đồ luồng dữ liệu; cùng IT chốt quyền tối thiểu, che dữ liệu log, thời hạn lưu và cách thu hồi quyền trước kết nối. | D0; rà lại khi đổi quyền |
| **S5 Người quản lý lịch chạy/giá vé** | Trung lập | Giảm hỏi lại / thêm việc cập nhật dữ liệu | AI dùng lịch/giá đã cũ | Đức Anh thống nhất nguồn chuẩn, người cập nhật và thời điểm cập nhật; thiếu dữ liệu mới thì nhân viên xác minh trước khi trả lời. | D0; khi đổi lịch/giá |
| **S6 Khách nhắn Zalo** | Trung lập | Được phản hồi sớm / rủi ro sai thông tin, riêng tư | Tưởng phản hồi là vé đã được giữ | Nhân viên duyệt nhắc rõ cần xác nhận đặt vé; cung cấp cách gặp người hỗ trợ, ghi phản hồi và khiếu nại để nhóm rà. | Mỗi hội thoại từ D1; tổng hợp D7 |
| **S7 Nhân viên chi nhánh chưa pilot** | Trung lập | Có thể dùng sau / có thể phải học quy trình mới | Bị áp dụng khi chưa được hướng dẫn | Đức Anh gửi thông báo phạm vi hiện tại, lấy nhu cầu khi xem xét mở rộng. | D7; trước mở rộng |

**Chốt xác minh D0:** Đức Anh hỏi S1–S5 để xác nhận người thực tế, quyền, mức quan tâm và thái độ; ghi kết quả và đổi ô nếu khác giả định. Ưu tiên S1/S2 vì nắm nguồn lực và vận hành; S4/S3 vì có thể chặn kết nối hoặc ngừng dùng. Nếu chưa có người ủng hộ, giữ nhãn ứng viên; chỉ dùng nhãn Blocker khi có bằng chứng phản đối. Đề xuất CP2 pitch cho S1, tham vấn S2–S4 về người duyệt và điều kiện dừng.
