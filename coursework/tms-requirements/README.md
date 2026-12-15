# TMS — Quản lý yêu cầu (ICTU)
Bài thực hành **Chương 5, mục 5.3 và 5.4** từ `chapter05.pdf`. Đây là **bộ hồ sơ thực hành TMS tách biệt** với mã nguồn LIBRA của repository chứa nhánh này.

- Môn: Phân tích và Quản lý Yêu cầu (AMS331)
- Case study: Hệ thống Quản lý Đào tạo (TMS), thời gian 12 tháng, 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead).
- Quy trình Hybrid: lên kế hoạch ban đầu kết hợp Agile/Scrum.
- Phân cấp: NEED → FEAT → UC → SUPL.
- Trạng thái Kanban theo tài liệu: Backlog → In Analysis → Specified → In Development → In Review → Done.

## Mục 5.3 — GitHub Issues & Projects
1. Sử dụng bốn mẫu tại `.github/ISSUE_TEMPLATE/`: Feature, User Story, Bug, Change Request và `config.yml`.
2. Tạo labels theo [danh sách labels](docs/labels.md), milestones và tối thiểu 8 issues theo [bộ dữ liệu mẫu](docs/github-issues.md).
3. Tạo Projects Kanban gồm 6 cột; tự động thêm issues có label `use-case`, chuyển mục đã đóng sang Done (thiết lập qua giao diện GitHub Projects).
4. Mỗi FEAT ghi danh sách UC con bằng liên kết `#issue`; mỗi UC nhắc tới FEAT cha.
5. GitHub Actions tại `.github/workflows/`: gắn `needs-analysis` cho issue mới trừ bug; kiểm tra UC thiếu FEAT hàng tuần.

**Lưu ý:** Thư mục đang nằm *bên trong* một repository LIBRA không liên quan. Để 4 template và Actions được GitHub áp dụng cho một repository TMS riêng, chép **nội dung** thư mục này lên thư mục gốc của repository `tms-requirements`. Chỉ upload file vào nhánh này **không tự tạo** GitHub Project, milestones, labels hay issues.

## Mục 5.4 — Jira
Xem [hướng dẫn Jira hoàn chỉnh](docs/jira-setup.md) về Scrum project TMS, issue types, custom fields, workflow, traceability, JQL và dashboard. Tạo Jira Cloud cần kết nối riêng và thao tác với quyền quản trị Jira; các tài nguyên Jira chưa được tạo thực tế.

## Traceability
Xem [ma trận liên kết](docs/traceability.md). Các liên kết dùng mã ổn định NEED/FEAT/UC/SUPL trước khi có số issue thật.
