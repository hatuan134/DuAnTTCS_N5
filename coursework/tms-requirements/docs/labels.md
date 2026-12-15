# Labels cho TMS — mục 5.3.4

Tạo nhãn ở **Issues → Labels → New label** trong repository TMS.

| Nhóm | Label | Màu | Ý nghĩa |
|---|---|---|---|
| Loại | feature | 0E8A16 | FEAT |
| Loại | use-case | 1D76DB | UC |
| Loại | non-functional | F9D0C4 | SUPL |
| Loại | bug | D73A4A | Bug |
| Loại | change-request | B60205 | CR |
| NEED | NEED-01 | 0B2E59 | Đăng ký môn |
| NEED | NEED-02 | 0B2E59 | Minh bạch đào tạo |
| NEED | NEED-03 | 0B2E59 | Cảnh báo học vụ |
| Ưu tiên | P0-Critical | B60205 | Blocker |
| Ưu tiên | P1-High | D93F0B | Must-have |
| Ưu tiên | P2-Medium | FBCA04 | Should-have |
| Ưu tiên | P3-Low | 0E8A16 | Could-have |
| Trạng thái | needs-analysis | 5319E7 | Cần BA phân tích |
| Trạng thái | ready-for-dev | 006B75 | Đã đặc tả |
| Trạng thái | in-progress | FBCA04 | Đang phát triển |
| Trạng thái | blocked | D73A4A | Phụ thuộc chưa xong |
| FURPS+ | FURPS-F | BFDADC | Functionality |
| FURPS+ | FURPS-U | BFDADC | Usability |
| FURPS+ | FURPS-R | BFDADC | Reliability |
| FURPS+ | FURPS-P | BFDADC | Performance |
| FURPS+ | FURPS-S | BFDADC | Supportability |

## 3 Milestones (tên minh họa, chưa tạo trên GitHub)
1. **Phase 1 — Analysis & Baseline**: thu thập, phân tích, phê duyệt yêu cầu.
2. **Phase 2 — Development & Integration**: triển khai và tích hợp.
3. **Phase 3 — Verification & Release**: kiểm thử, nghiệm thu và phát hành.

## Kanban và automation
Tạo board Project có 6 trạng thái: Backlog, In Analysis, Specified, In Development, In Review, Done. Ở workflows của Project bật auto-add phù hợp (filter `label:use-case` khi khả dụng) và item closed → Done. Các thiết lập này phải cấu hình trên **GitHub Projects**, không thể chỉ định bằng file Markdown.
