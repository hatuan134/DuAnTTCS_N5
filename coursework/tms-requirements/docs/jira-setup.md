# Thực hành 5.4 — Jira RM cho TMS

Tài liệu thao tác bám theo mục 5.4 của `chapter05.pdf`. **Đây là cấu hình mẫu, chưa triển khai trên Jira Cloud.**

## 1. Scrum Project
- Project name: **TMS — Hệ thống Quản lý Đào tạo (ICTU)**.
- Key: `TMS`; chọn Scrum.
- Jira Free được tài liệu dùng để minh họa; một số tính năng quản trị/custom workflow có thể phụ thuộc giao diện, loại project và gói dịch vụ hiện hành.

## 2. Issue types
- Epic: NEED (ví dụ NEED-01).
- Story: FEAT hoặc UC (phân biệt bằng label `feature` / `use-case` và FEAT ID).
- Task: SUPL (label `non-functional`).
- Bug: lỗi.
- **Change Request**: custom issue type nếu gói/quyền hỗ trợ; nếu không, dùng Task + label `change-request` và ghi rõ là giải pháp thay thế.

## 3. Custom fields
| Field | Kiểu | Ví dụ |
|---|---|---|
| NEED ID | Text | NEED-01 |
| FEAT ID | Text | FEAT-01 |
| Kano Category | Single select | Basic, Performance, Delighter, Indifferent, Reverse |
| MoSCoW Priority | Single select | Must-have, Should-have, Could-have, Won't-have |
| Acceptance Criteria | Multiline text | Danh sách điều kiện kiểm thử |
| Stakeholder | Multiple select | Sinh viên, Giảng viên, Phòng Đào tạo, Ban Giám hiệu, Phụ huynh |
| FURPS+ Type | Single select | F, U, R, P, S, Design, Implementation, Interface, Physical |

Gắn các field vào screen của Story/Task/Change Request, tùy cấu hình Jira.

## 4. Dữ liệu 3 Epic, 3 FEAT, 5 UC, 2 SUPL
| Loại | Mã | Tiêu đề | Cha/FEAT |
|---|---|---|---|
| Epic | NEED-01 | Tự động hóa đăng ký môn học | — |
| Epic | NEED-02 | Minh bạch thông tin đào tạo | — |
| Epic | NEED-03 | Cảnh báo học vụ sớm | — |
| Story FEAT | FEAT-01 | Đăng ký môn học trực tuyến | NEED-01 |
| Story FEAT | FEAT-02 | Kiểm tra điều kiện đăng ký | NEED-01 |
| Story FEAT | FEAT-03 | Tra cứu kết quả học tập | NEED-02 |
| Story UC | UC-DK-01 | Sinh viên đăng ký môn học | FEAT-01 |
| Story UC | UC-DK-02 | Sinh viên xem trạng thái đăng ký | FEAT-01 |
| Story UC | UC-DK-03 | Sinh viên hủy đăng ký môn | FEAT-01 |
| Story UC | UC-DK-04 | Sinh viên xem lý do đăng ký thất bại | FEAT-02 |
| Story UC | UC-KQ-01 | Sinh viên xem kết quả học tập | FEAT-03 |
| Task SUPL | SUPL-P-01 | Đáp ứng ≤ 2s với 5.000 CCU | FEAT-01, FEAT-02 |
| Task SUPL | SUPL-U-01 | Giao diện sử dụng thuận tiện trên di động | FEAT-03 |

Đây là **10 issues** ngoài 3 Epic. Các UC bổ sung và SUPL-U-01 là nội dung mẫu xây dựng để đủ số lượng bài tập, không phải nguyên văn toàn bộ từ sách. Mỗi Story cần mô tả user story, acceptance criteria, Kano, MoSCoW và stakeholder theo ngữ cảnh; liên kết `relates to` với FEAT cha. Mỗi SUPL link đến FEAT và UC có liên quan.

## 5. Workflow RE Lifecycle
`Proposed → In Analysis → Specified → In Development → In Review → Done`, thêm `Rejected` (7 trạng thái).
- Transition **In Analysis → Specified**: bắt buộc Acceptance Criteria, MoSCoW Priority và FEAT ID (đối với UC); quyền chuyển thuộc BA.
- Transition **In Development → In Review**: validator 1: có evidence PR/review; validator 2: test case và kết quả kiểm thử unit; validator 3: acceptance criteria được map với kiểm thử. Đây là đề xuất kiểm soát chất lượng, tùy Jira cần app/automation để tự động kiểm tra các trường ngoài.
- Change Request riêng: `Submitted → Impact Analysis → CCB Review → Approved/Rejected → Implemented → Verified → Closed`.

## 6. Traceability và JQL
Sử dụng `relates to` UC ↔ FEAT và SUPL ↔ UC/FEAT. Sau khi tạo, tìm đúng **Jira issue key** của NEED Epic và thay `TMS-EPIC-KEY` phía dưới.

### Tìm UC thiếu FEAT ID
```jql
project = TMS AND issuetype = Story AND labels = use-case AND "FEAT ID" IS EMPTY
```
### Tìm UC thiếu Epic/NEED
```jql
project = TMS AND issuetype = Story AND labels = use-case AND parent IS EMPTY
```
### Tìm SUPL thiếu FURPS
```jql
project = TMS AND issuetype = Task AND labels = non-functional AND "FURPS+ Type" IS EMPTY
```
### UC Must-have quá 5 ngày chưa cập nhật ở In Analysis (câu hỏi tự kiểm tra)
```jql
project = TMS AND issuetype = Story AND labels = use-case AND parent = TMS-EPIC-KEY AND "MoSCoW Priority" = "Must-have" AND status = "In Analysis" AND updated <= -5d
```
**Giới hạn:** Jira native JQL không bảo đảm lọc được issue **thiếu loại Issue Link cụ thể** nếu không có plugin/JQL extension; các truy vấn trên tìm thiếu field/parent để rà soát GAP, sau đó đối chiếu link thủ công. Tên custom fields cần khớp chính xác với cấu hình.

### Theo dõi NEED-01 hàng tuần
```jql
project = TMS AND issuetype = Story AND labels = use-case AND parent = TMS-EPIC-KEY ORDER BY status ASC, updated DESC
```
Lưu filter `NEED-01 - UC weekly`, cấp quyền xem phù hợp, đặt Filter Subscription hàng tuần gửi stakeholder có quyền truy cập Jira (khả năng subscription phụ thuộc gói/quyền).

## 7. Dashboard TMS RE Dashboard
Thêm tối thiểu 4 gadget:
1. Filter Results: UC In Analysis / Specified.
2. Two Dimensional Filter Statistics: theo FEAT (nếu hỗ trợ field làm chiều) và Status.
3. Pie Chart: phân bố MoSCoW.
4. Issue Statistics: UC theo Assignee.
Có thể thêm Created vs Resolved và Sprint Burndown.

## 8. So sánh và lựa chọn
- **GitHub:** có templates/Actions, đơn giản, tích hợp Git rất tốt, nhưng traceability và báo cáo chuyên sâu phần lớn phải tự xây dựng.
- **Jira:** custom fields/workflow và dashboards mạnh hơn; đổi lại cần quyền cấu hình, quản trị và chi phí có thể phát sinh.
- Với TMS quy mô 12 thành viên và khoảng 80 UC nêu trong tài liệu, Jira đáp ứng rõ hơn các nhu cầu kiểm soát RE; nếu ưu tiên tiết kiệm và team thạo Git thì GitHub kết hợp Actions vẫn khả thi. Không coi tệp cấu hình là bằng chứng đã tạo Jira project.
