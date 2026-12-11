# Bài 2 · Pitch kết luận trước và RACI

**Phụ trách:** Nguyễn Thành Tâm · 2A202603933. **Cơ sở:** Kế thừa stakeholder từ [CP1](01-stakeholder.md) và bối cảnh dự án tại [README](../../README.md).

## Stakeholder chính

- **Người / vai trò:** **S1 · Chủ nhà xe** (ứng viên Champion 1, thuộc nhóm *Giữ hài lòng* — ảnh hưởng cao, quyền duyệt phạm vi/ngân sách và quyết định dùng chính thức).
- **Mối lo chính:** AI báo sai lịch chạy, giá vé hoặc số chỗ trống khiến khách khiếu nại, làm mất uy tín nhà xe, gây thất thoát và dồn áp lực xử lý sự cố lên đội ngũ vận hành.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất triển khai giai đoạn thử nghiệm có kiểm soát (pilot có người duyệt) trong **7 ngày đầu (D1–D7)** cho trợ lý Zalo: AI chỉ đọc tin nhắn đặt vé/hỏi lịch, trích xuất 8 trường dữ liệu và soạn bản nháp để nhân viên bán vé kiểm tra, xác nhận trước khi gửi; hệ thống **không tự đặt hoặc giữ vé**.
- **Lý do:** (1) Giảm thao tác đọc và nhập tay 8 trường lặp lại cho nhân viên bán vé khi tin nhắn tăng; (2) Giữ lớp kiểm soát con người (*human-in-the-loop*) để chặn lỗi sai lịch/giá trước khi phản hồi tới khách; (3) Có sẵn ngưỡng tạm dừng tức thì và quy trình quay về trả lời thủ công nếu phát hiện rủi ro.
- **Bằng chứng và kế hoạch đo:** Nhóm vừa qua giai đoạn chuẩn bị sau *shadow mode* nên **chưa có số liệu pilot chính thức**; toàn bộ hiệu quả sẽ được đo trực tiếp từ **D1 đến D7** trên tin nhắn Zalo thật qua 3 chỉ số: (a) thời gian xử lý trung bình mỗi tin nhắn so với cách làm thủ công trước pilot, (b) tỷ lệ bản nháp nhân viên phải sửa (đặc biệt ở 4 trường trọng yếu: ngày, tuyến, giá vé, số vé), và (c) số ca khiếu nại/nhầm lẫn từ khách. Dữ liệu lấy từ log hệ thống đã che số điện thoại đối chiếu với ghi nhận cuối ca của **S2 (Quản lý vận hành)** và **S3 (Nhân viên bán vé)**.
- **Việc cần quyết định:** Xin **S1 (Chủ nhà xe)** duyệt phạm vi pilot 7 ngày (tuyến/ca áp dụng), xác nhận nguyên tắc mọi phản hồi phải qua nhân viên duyệt và phê duyệt ngưỡng điều kiện tạm dừng hệ thống **trước mốc D0** để kịp chạy từ D1.

**Phản biện có khả năng gặp:** *"Vào giờ cao điểm, nhân viên bận quá không kịp đọc kỹ mà bấm gửi nhầm bản nháp sai lịch/giá của AI, dẫn đến khách tưởng đã giữ vé thì ai chịu trách nhiệm?"*

**Câu trả lời:** Trước D1, nhóm cùng **S3 (Nhân viên bán vé)** khóa 4 trường bắt buộc phải đối chiếu bằng mắt (ngày, tuyến, giá, số vé) và tự động gắn câu nhắc *"Thông tin dự kiến, nhân viên sẽ xác nhận giữ vé"* vào cuối mỗi bản nháp. Song song, **S2 (Quản lý vận hành)** phân ca duyệt và người thay thế; khi quá tải sẽ chuyển thẳng về trả lời thủ công thay vì duyệt vội. Nếu trong ca phát sinh lỗi sai trường trọng yếu vượt ngưỡng hoặc có khiếu nại từ khách, **Trịnh Gia Huy** kích hoạt tạm dừng hệ thống ngay để rà soát và chỉ mở lại khi đã khắc phục.

## RACI · 5 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn trước · I: thông báo sau. Mỗi dòng đúng một `A` là người cụ thể, ít nhất một `R`; AI không là `A`. Việc nội bộ dự án có `R` và `A` thuộc nhóm; `S1 Chủ nhà xe` chỉ là `A` ở quyết định dùng chính thức (giả định thẩm quyền từ CP1, cần xác nhận lại tại D0).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi pilot, tiêu chí đo và điều kiện dừng (trước D0) | Nguyễn Thành Tâm | Trịnh Gia Huy | S2 Quản lý vận hành, S3 Nhân viên bán vé, S5 Quản lý lịch/giá | S1 Chủ nhà xe |
| Thiết lập quyền tối thiểu, che log và bộ kiểm thử 8 trường | Trịnh Gia Huy, Vũ Đức Anh | Trịnh Gia Huy | S4 Phụ trách IT/bảo mật, S3 Nhân viên bán vé | S2 Quản lý vận hành |
| Theo dõi chỉ số từng ca và tổng hợp báo cáo pilot (D1–D7) | Nguyễn Thành Tâm, Vũ Đức Anh | Trịnh Gia Huy | S2 Quản lý vận hành, S3 Nhân viên bán vé | S1 Chủ nhà xe |
| **Tạm dừng hệ thống** khi sai trường trọng yếu hoặc có sự cố | Nguyễn Thành Tâm | Trịnh Gia Huy | S2 Quản lý vận hành, S4 Phụ trách IT/bảo mật | S1 Chủ nhà xe, S3 Nhân viên bán vé |
| **Xin quyết định dùng chính thức** sau đánh giá D7 | Nguyễn Thành Tâm, Trịnh Gia Huy | S1 Chủ nhà xe *(cần xác nhận)* | S2 Quản lý vận hành, S4 Phụ trách IT/bảo mật | S3 Nhân viên bán vé, S5 Quản lý lịch/giá, S7 Chi nhánh chưa pilot |

- **Phân biệt `C` và `I`:** Nhóm tham vấn trước (`C`) với S2, S3, S4, S5 vì họ nắm quy trình ca trực, tiêu chí kiểm tra thực tế, chuẩn bảo mật và nguồn lịch/giá chuẩn; chỉ thông báo sau (`I`) cho S1 ở các bước vận hành nội bộ, và thông báo kết quả quyết định dùng chính thức cho S3, S5, S7 sau khi S1 chốt.
- **Nháp pitch cá nhân 3 câu** cho stakeholder khác (S4 Phụ trách IT/bảo mật): xem [phiếu nháp](../working/02-pitch-ca-nhan.md).
