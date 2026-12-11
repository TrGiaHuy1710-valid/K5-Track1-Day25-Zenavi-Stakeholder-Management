# Bài 3 · Thiết kế AI team — Zenavi

> **Bản nộp:** 1 trang Markdown. Các vai trò và khoảng trống dưới đây là phương án cho pilot; tên người ngoài nhóm và mức độ sẵn sàng cần xác minh trước khi triển khai thật.

- **Giai đoạn dự án:** Thử nghiệm nhỏ (pilot có người duyệt), sau shadow mode; mục tiêu trước mắt là đo chất lượng trích xuất 8 trường và độ an toàn của bản nháp trong 7 ngày.
- **Kiến trúc:** **Tập trung** — ba thành viên dùng một backlog, một bộ tiêu chí đánh giá và một quy trình duyệt chung cho trợ lý Zalo.
- **Lý do:** Team hiện nhỏ, cần ra quyết định nhanh và giữ một nguồn sự thật cho lịch/giá vé. Mô hình tập trung giúp thống nhất bộ test, quyền truy cập và điều kiện tạm dừng; hạn chế là dễ nghẽn khi vừa sửa AI vừa hỗ trợ vận hành, nên phải phân ca và bổ sung vai trò triển khai/bảo mật.
- **Loại team theo Team Topologies:** **Stream-aligned team** phục vụ luồng “tin nhắn Zalo → trích xuất → bản nháp → nhân viên duyệt → phản hồi khách”.
- **Mục tiêu team sở hữu:** Đưa ra bản nháp có thể kiểm tra an toàn, đo được chất lượng và thời gian xử lý; chịu trách nhiệm từ thay đổi prompt/bộ test đến vận hành pilot, ghi nhận lỗi và kích hoạt tạm dừng. Team không tự quyết định giữ vé hay dùng chính thức thay cho chủ nhà xe.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    S1[Chủ nhà xe / người duyệt dùng chính thức] --> H[Trịnh Gia Huy\nProduct & AI lead\nngười chốt cuối]
    H --> A[Vũ Đức Anh\nOperations & stakeholder]
    H --> T[Nguyễn Thành Tâm\nEvaluation & data]
    A --> O[Nhân viên bán vé\nngười duyệt bản nháp]
    T --> K[Kho test 8 trường\nmetrics & incident log]
    H -. phối hợp .-> D[Thiếu: kỹ sư triển khai / tích hợp]
    H -. phối hợp .-> G[Thiếu: phụ trách bảo mật dữ liệu]
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| Product & AI lead / người chốt cuối | **Có — Trịnh Gia Huy** | Cần có toàn thời gian hoặc được ủy quyền rõ | Chốt phạm vi, backlog, tiêu chí dừng, phối hợp S1 và chịu trách nhiệm cuối trong team |
| Operations & stakeholder lead | **Có — Vũ Đức Anh** | Cần có tại mỗi ca pilot | Chốt quy trình với quản lý vận hành, phân ca duyệt, thu phản hồi và bảo đảm có đường quay về thủ công |
| Evaluation & data lead | **Có — Nguyễn Thành Tâm** | Cần có; có thể tách thành QA/evaluation | Quản lý kho test 8 trường, đo thời gian/sửa lỗi/khiếu nại, tổng hợp báo cáo D1–D7 |
| Nhân viên bán vé / human reviewer | **Có theo phía vận hành; cần xác nhận người cụ thể** | Cần có người chính và người thay thế mỗi ca | Đối chiếu ngày, tuyến, giá, số vé; duyệt hoặc sửa bản nháp; không để AI tự gửi/giữ vé |
| Kỹ sư triển khai / tích hợp Zalo | **Thiếu** | **Cần có trong 6 tháng** | Kết nối webhook/API, giám sát lỗi, triển khai rollback và bàn giao vận hành |
| Phụ trách bảo mật và dữ liệu | **Thiếu/kiêm nhiệm IT hiện tại** | Cần có người chịu trách nhiệm rõ | Quyền tối thiểu, che số điện thoại trong log, thời hạn lưu, thu hồi quyền và xử lý sự cố |
| Cố vấn nghiệp vụ lịch/giá vé | **Có theo vai trò S5, chưa phân công người cụ thể** | Cần có người xác nhận nguồn chuẩn | Duy trì lịch chạy/giá vé chuẩn, thông báo thay đổi và xác nhận dữ liệu trước khi phản hồi |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư triển khai / tích hợp Zalo | **Hợp tác trước**, sau đó tự tuyển nếu pilot mở rộng | Pilot cần kết nối ổn định, giám sát và rollback; nếu thiếu, team không thể đo thật hoặc chuyển từ shadow mode sang dùng có kiểm soát. |
| 2 | Phụ trách bảo mật và dữ liệu | **Thuê ngoài rà soát độc lập** trong pilot; tự tuyển/kiêm nhiệm chính thức khi mở rộng | Tin nhắn có số điện thoại và thông tin đặt vé. Cần chốt quyền tối thiểu, log đã che dữ liệu và thời hạn lưu trước khi tăng lưu lượng. |
| 3 | Cố vấn nghiệp vụ/triển khai tại nhà xe | **Hợp tác** với quản lý vận hành hoặc tuyển part-time | Khi pilot có nhiều ca/tuyến, cần người hiểu lịch/giá và thay đổi quy trình để giảm lỗi dữ liệu, đào tạo reviewer và quyết định mở rộng có căn cứ. |

**Giả định cần xác minh:** Team hiện chưa có tên người cụ thể cho ba vị trí thiếu; “có” ở vai trò vận hành nghĩa là vai trò tồn tại trong nhà xe, không phải đã có người được phân công cho Zenavi. Huy sẽ xác nhận người thật, quyền truy cập và khả năng hợp tác trước D0.
