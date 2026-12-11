# Phân công nhiệm vụ tuần tự · Day 25 Zenavi

> Mục đích: hoàn thiện bốn sản phẩm của Day 25 theo đúng thứ tự phụ thuộc. Mỗi người chỉ chuyển sang chặng tiếp theo sau khi chặng trước đã đủ checklist bàn giao. **Trịnh Gia Huy là người chốt cuối.**

## 1. Thông tin điều phối

| Mục | Nội dung |
| --- | --- |
| Dự án | Zenavi |
| Trưởng nhóm / người chốt cuối | Trịnh Gia Huy · 2A202603924 |
| Thành viên 1 | Vũ Đức Anh · 2A202603714 |
| Thành viên 2 | Nguyễn Thành Tâm · 2A202603933 |
| Thứ tự sản phẩm | 01 Stakeholder → 02 Pitch + RACI → 03 AI team → 04 Team Health & Growth |
| Nơi cập nhật | Các file trong `report/team/`, `TEAM.md` và file này |

### Quy ước trạng thái

- `[ ]` Chưa làm
- `[-]` Đang làm / chờ bổ sung
- `[x]` Người phụ trách đã hoàn tất
- `[✓]` Trịnh Gia Huy đã kiểm tra và chốt

Không đánh dấu `[✓]` nếu còn `[điền]`, thiếu bằng chứng hoặc chưa đạt điều kiện bàn giao.

## 2. Quy tắc làm việc tuần tự

1. Người phụ trách đọc mẫu tương ứng và điền trực tiếp vào đúng file sản phẩm.
2. Khi hoàn thành, người phụ trách đánh dấu checklist của mình, ghi bằng chứng/file đã sửa và bàn giao cho người kế tiếp.
3. Người kế tiếp chỉ bắt đầu sau khi checklist bàn giao của chặng trước đã được kiểm tra.
4. Nếu phát hiện lỗi, trạng thái quay về `[-]`; người phụ trách sửa xong mới được chuyển tiếp.
5. Cuối cùng, Trịnh Gia Huy kiểm tra toàn bộ rubric, TEAM.md, commit/push và xác nhận nộp LMS.

## 3. Phân công theo chặng

### Chặng 0 — Chuẩn bị và chốt phạm vi

**Phụ trách:** Trịnh Gia Huy  
**Thời điểm:** trước khi bắt đầu CP1  
**Đầu ra:** phạm vi dự án đủ rõ để các thành viên dùng chung một bối cảnh.

- [x] Điền tên nhóm, dự án, một câu mô tả việc AI hỗ trợ và giai đoạn hiện tại trong `README.md`.
- [x] Chốt người dùng trực tiếp, người có quyền quyết định và vấn đề cần xử lý tiếp.
- [x] Ghi phân công CP1–CP4 vào `TEAM.md`; link fork chung vẫn chờ bổ sung.
- [x] Không còn mục `[điền]` ở phần thông tin dự án của `README.md`.

**Bàn giao đạt khi:** Vũ Đức Anh và Nguyễn Thành Tâm xác nhận đã đọc bối cảnh; Huy đánh dấu `[✓]` dưới đây.

- [✓] Trịnh Gia Huy đã chốt phạm vi
- [✓] Vũ Đức Anh đã xác nhận nhận CP1
- [✓] Nguyễn Thành Tâm đã xác nhận nhận CP2

### Chặng 1 — CP1: Stakeholder và chiến lược

**Phụ trách:** Vũ Đức Anh  
**File:** [`report/team/01-stakeholder.md`](report/team/01-stakeholder.md)  
**Phụ thuộc:** Chặng 0  
**Bàn giao cho:** Nguyễn Thành Tâm

- [x] Liệt kê tối thiểu 6 stakeholder, bao phủ người quyết định, người dùng, nguồn dữ liệu, người bị ảnh hưởng và kỹ thuật/bảo mật.
- [x] Điền đủ bốn ô ma trận theo đúng hai trục ảnh hưởng và quan tâm.
- [x] Ghi thái độ, được/mất cho từng stakeholder chính.
- [x] Chọn rõ Top 2 Champion và Top 2 người thận trọng hoặc Blocker (nếu xác định được); bản CP1 ghi rõ ứng viên/giả định cần xác minh.
- [x] Với người ưu tiên, ghi mối lo, hành động cụ thể và thời điểm.
- [x] Dùng giả định có ghi chú nếu chưa có số liệu; không để lại `[điền]`.
- [x] Ghi bằng chứng bàn giao: [bản Markdown](report/team/01-stakeholder.md), [PDF một trang](report/team/01-stakeholder.pdf); khai báo AI trong `TEAM.md`.

**Bàn giao sản phẩm CP1:** Đã soạn nội dung với Codex theo CP1.1–CP1.5, có 7 vai trò và kế hoạch xác minh D0. Chờ Huy đọc và nghiệm thu; chưa có xác nhận thái độ/quyền từ stakeholder. Gợi ý cho Tâm chuẩn bị CP2 sau khi Huy chốt: pitch cho chủ nhà xe (S1), tham vấn vận hành, nhân viên duyệt và IT (S2–S4). Các ô nghiệm thu dưới đây dành cho Huy xác nhận.

**Điều kiện nghiệm thu CP1 của Huy:**

- [✓] Có đủ 6 stakeholder và bốn ô ma trận.
- [✓] Cách xếp hạng nhất quán với ảnh hưởng/quan tâm.
- [✓] Có nhãn Champion và thận trọng/Blocker.
- [✓] Mỗi người ưu tiên có mối lo + hành động + thời điểm.
- [✓] Trịnh Gia Huy đã đọc và đánh dấu `[✓]`; các nhãn Champion/attitude vẫn là giả định cần xác minh D0.

### Chặng 2 — CP2: Pitch kết luận trước và RACI

**Phụ trách:** Nguyễn Thành Tâm  
**File:** [`report/team/02-pitch-raci.md`](report/team/02-pitch-raci.md)  
**Phụ thuộc:** CP1 đã được Huy chốt  
**Bàn giao cho:** Trịnh Gia Huy

- [x] Chọn một stakeholder chính từ CP1 và nêu mối lo cụ thể gắn với tác động.
- [x] Viết pitch theo thứ tự: kết luận/đề xuất → lý do → bằng chứng hoặc cách đo → việc cần quyết định.
- [x] Giữ pitch chính tối đa nửa trang.
- [x] Ghi ít nhất một phản biện sát mối lo và câu trả lời có hành động/bằng chứng.
- [x] Điền RACI 5–6 dòng; mỗi dòng đúng một `A`, ít nhất một `R`, AI không là `A`.
- [x] Có dòng **Tạm dừng hệ thống** và dòng **Xin quyết định dùng chính thức**.
- [x] Phân biệt rõ `C` (tham vấn trước) và `I` (thông báo sau).
- [x] Ghi bằng chứng bàn giao: [Bài 2 · Pitch và RACI](report/team/02-pitch-raci.md), [Nháp pitch cá nhân](report/working/02-pitch-ca-nhan.md); đã khai báo AI và đóng góp trong `TEAM.md`.

**Bàn giao sản phẩm CP2:** Đã hoàn thiện pitch cho **S1 (Chủ nhà xe)** dựa trên CP1, bổ sung phản biện giờ cao điểm, bảng RACI 5 dòng (có 2 dòng bắt buộc, giữ `R/A` việc nội bộ trong team và `A` quyết định dùng chính thức cho S1 cần xác nhận tại D0) cùng nháp pitch 3 câu cho S4. CP1 và CP2 đã được Trịnh Gia Huy rà soát; có thể chuyển sang CP3.

**Điều kiện nghiệm thu CP2 của Huy:**

- [✓] Pitch bắt đầu bằng đề xuất và xác định đúng người có quyền quyết định.
- [✓] Bằng chứng có kế hoạch đo D1–D7 và nguồn log/ghi nhận cuối ca.
- [✓] RACI có 5 dòng, hai dòng bắt buộc và mỗi dòng đúng một `A`, ít nhất một `R`.
- [✓] Trịnh Gia Huy đã đọc; quyền S1 là giả định cần xác nhận tại D0.

### Chặng 3 — CP3: Thiết kế AI team

**Phụ trách:** Trịnh Gia Huy  
**File:** [`report/team/03-ai-team.md`](report/team/03-ai-team.md)  
**Phụ thuộc:** CP2 đã được Huy chốt  
**Bàn giao cho:** Nguyễn Thành Tâm rà soát

- [x] Chọn kiến trúc tập trung, nhúng hoặc kết hợp; giải thích theo giai đoạn dự án.
- [x] Ghi rõ nhu cầu phối hợp, lợi ích và hạn chế cần quản lý.
- [x] Vẽ sơ đồ thể hiện vai trò và quan hệ; phân biệt vai trò hiện có/còn thiếu.
- [x] Nêu nhu cầu vai trò hiện tại và trong 6 tháng tới.
- [x] Chọn đúng loại team theo Team Topologies và mục tiêu team sở hữu.
- [x] Xếp thứ tự 3 vị trí cần bổ sung; mỗi vị trí có cách bổ sung và lý do.
- [x] Giữ sản phẩm gói trong 1 trang Markdown theo yêu cầu.

**Rà soát của Nguyễn Thành Tâm:**

- [x] Sơ đồ và bảng tuyển khớp với giai đoạn dự án (pilot có người duyệt sau shadow mode, mô hình tập trung + stream-aligned).
- [x] Mỗi vị trí có đúng thứ tự, cách có (hợp tác / thuê ngoài / hợp tác) và lý do gắn với điểm nghẽn pilot.
- [x] Không còn `[điền]` trong `report/team/03-ai-team.md`; các giả định cần xác minh được ghi rõ.
- [x] Nguyễn Thành Tâm xác nhận rà soát đạt chuẩn CP3.1–CP3.4.

**Chốt CP3 của Huy:** `[✓]` Đã chốt sau khi nhận rà soát.

### Chặng 4 — CP4: Team Health & Growth Plan

**Phụ trách chính:** Nguyễn Thành Tâm  
**Đóng góp bắt buộc:** Vũ Đức Anh và Trịnh Gia Huy  
**File:** [`report/team/04-team-health-growth.md`](report/team/04-team-health-growth.md)  
**Phụ thuộc:** CP3 đã được rà soát

- [x] Điền điểm khởi tạo 1–5 của Vũ Đức Anh, Nguyễn Thành Tâm và Trịnh Gia Huy cho 4 khía cạnh trong `report/working/04-diem-ca-nhan.md`; hai thành viên cần xác nhận lại điểm cá nhân trước khi nộp.
- [x] Tính điểm trung bình và ghi khoảng thấp–cao cho từng khía cạnh; ghi rõ đây là điểm nhóm khởi tạo cần xác nhận.
- [x] Ghi chú dựa trên quan sát, không chỉ ghi con số.
- [x] Chỉ ra chỗ lệch lớn nhất và điều nhóm rút ra (lệch 1 điểm ở tinh thần team).
- [x] Chọn 2–3 việc cải thiện trong 30 ngày.
- [x] Mỗi việc có người phụ trách và dấu hiệu hoàn thành đo được.
- [x] Ghi một năng lực cần nâng (Technical/Business/Governance) và một vị trí cần tuyển hoặc hỗ trợ.
- [x] Gói kế hoạch trong 1 trang, không còn `[điền]`; phần điểm có chú thích cần xác nhận.

**Bàn giao CP3 & CP4 của Tâm:** CP3 đạt đủ tiêu chí CP3.1–CP3.4. CP4 đã có bảng điểm khởi tạo, trung bình, khoảng thấp–cao, chỗ lệch lớn nhất và kế hoạch 30 ngày. Trịnh Gia Huy và Vũ Đức Anh cần xác nhận lại điểm cá nhân trước khi nộp chính thức.

**Điều kiện nghiệm thu CP4 của Huy:**

- [x] Đủ điểm khởi tạo của cả ba thành viên và đủ bốn khía cạnh; chờ xác nhận điểm cá nhân.
- [x] Có chênh lệch lớn nhất, 3 việc 30 ngày, chủ sở hữu và tiêu chí hoàn thành.
- [x] Có năng lực cần nâng và vị trí cần tuyển/hỗ trợ, kèm lý do.
- [✓] Trịnh Gia Huy đã rà soát nội dung; cần xác nhận cuối điểm cá nhân trước khi nộp.

## 4. Chặng cuối — Huy chốt bài và nộp

**Người thực hiện:** Trịnh Gia Huy  
**Phụ thuộc:** CP1–CP4 đều đã được chốt

- [x] Rà theo `RUBRIC.md`: CP1 20 điểm, CP2 25 điểm, CP3 25 điểm, CP4 20 điểm.
- [x] Kiểm tra `TEAM.md`: tên, MSSV, vai trò, phân công và bằng chứng đóng góp của cả ba người.
- [x] Khai báo việc sử dụng AI trong `TEAM.md` theo `RULES.md`.
- [x] Kiểm tra mọi file/ảnh sản phẩm đã nằm trong repo và mở được từ các link README.
- [x] Kiểm tra không còn placeholder `[điền]` trong các phần phải nộp; các giả định cần xác minh đã ghi rõ.
- [ ] Commit và push toàn bộ thay đổi lên fork chung.
- [ ] Dán link fork chung lên LMS; nhắc từng thành viên tự nộp link trước hạn.
- [ ] Ghi commit cuối và thời điểm chốt vào bảng dưới đây.

| Hạng mục | Người xác nhận | Trạng thái | Commit/link | Ghi chú |
| --- | --- | --- | --- | --- |
| CP1 | Trịnh Gia Huy | [✓] | `report/team/01-stakeholder.md` + PDF | Giả định stakeholder cần xác minh D0 |
| CP2 | Trịnh Gia Huy | [✓] | `report/team/02-pitch-raci.md` | Quyền S1 cần xác nhận D0 |
| CP3 | Trịnh Gia Huy | [✓] | `report/team/03-ai-team.md` | Đã có sơ đồ, vai trò và thứ tự 3 vị trí |
| CP4 | Trịnh Gia Huy | [✓] | `report/team/04-team-health-growth.md` | Điểm nhóm khởi tạo cần thành viên xác nhận |
| TEAM.md + khai báo AI | Trịnh Gia Huy | [✓] | `TEAM.md` | Đã ghi phân công và đóng góp |
| Commit/push cuối + LMS | Trịnh Gia Huy | [ ] |  |  |

## 5. Mẫu bàn giao ngắn

Mỗi người thêm nội dung này vào commit description hoặc phần ghi chú khi bàn giao:

```text
Chặng: CP__
Người phụ trách: __
File đã cập nhật: __
Đã kiểm tra: __/__/__ mục checklist
Bằng chứng: commit/link __
Còn vướng mắc hoặc giả định: __
Đề nghị người tiếp theo: __
```

