# Dữ liệu mẫu tạo GitHub Issues — mục 5.3.5 và 5.3.10

**Bộ 8 issue tối thiểu** theo tài liệu: 2 NEED + 3 FEAT + 3 UC. Đây là bản nháp để tạo issues trong repository TMS, **không phải issue đã được tạo thật**. Khi tạo, giữ nhãn NEED và ưu tiên tương ứng.

| ID | Loại | Tiêu đề | NEED | Nhãn bổ sung |
|---|---|---|---|---|
| NEED-01 | Epic NEED | Tự động hóa đăng ký môn học | NEED-01 | P1-High |
| NEED-02 | Epic NEED | Minh bạch thông tin đào tạo | NEED-02 | P1-High |
| FEAT-01 | FEAT | Đăng ký môn học trực tuyến | NEED-01 | feature, P1-High |
| FEAT-02 | FEAT | Kiểm tra điều kiện đăng ký | NEED-01 | feature, P1-High |
| FEAT-03 | FEAT | Xem tiến độ và kết quả học tập | NEED-02 | feature, P2-Medium |
| UC-DK-01 | UC | Sinh viên đăng ký môn học | NEED-01 | use-case, P1-High |
| UC-DK-02 | UC | Sinh viên xem trạng thái đăng ký | NEED-01 | use-case, P2-Medium |
| UC-KQ-01 | UC | Sinh viên xem kết quả học tập | NEED-02 | use-case, P2-Medium |

## NEED-01
Tự động hóa đăng ký môn học; mục tiêu giảm thời gian xử lý từ khoảng 5 ngày xuống dưới 1 ngày và giảm sai sót xuống dưới 0,1%.

## NEED-02
Minh bạch, dễ truy cập và cập nhật thông tin đào tạo cho sinh viên.

## FEAT-01
- NEED: NEED-01.
- Mô tả: Cho phép sinh viên xem môn đang mở, đăng ký trực tuyến và nhận xác nhận.
- Stakeholder: Sinh viên, Phòng Đào tạo.
- Kano: Performance.
- Acceptance criteria: (1) chỉ người đăng nhập hợp lệ mới đăng ký; (2) xác minh điều kiện tiên quyết, sĩ số, trùng lịch; (3) xác nhận kết quả rõ ràng.
- UC con cần tạo task list liên kết: UC-DK-01 (#issue sau khi tạo), UC-DK-02 (#issue sau khi tạo).

## FEAT-02
- NEED: NEED-01.
- Mô tả: Kiểm tra trước khi ghi nhận đăng ký: tiên quyết, sĩ số và xung đột thời khóa biểu.
- Kano: Basic; ưu tiên Must-have.
- UC con: UC-DK-01 (liên kết chéo như dependency).

## FEAT-03
- NEED: NEED-02.
- Mô tả: Tra cứu kết quả học tập theo kỳ và thông báo tiến độ tín chỉ.
- Kano: Performance; ưu tiên Should-have.
- UC con: UC-KQ-01.

## UC-DK-01
**Là một** sinh viên, **tôi muốn** đăng ký môn trong danh sách đang mở **để** hoàn thành đăng ký học kỳ từ xa.
- FEAT cha: FEAT-01; liên quan FEAT-02.
- AC: đã đăng nhập; có danh sách mở; tự kiểm tra tiên quyết, chỗ trống, trùng lịch; gửi xác nhận trong 5 phút.
- Happy path: mở danh sách → chọn môn → bấm đăng ký → kiểm tra → lưu và thông báo.
- Exception: hết chỗ, trùng lịch, thiếu tiên quyết → không ghi đăng ký, hiển thị lỗi.
- Pre-condition: tài khoản sinh viên còn hiệu lực.
- Post-condition: phát sinh lượt đăng ký hợp lệ.

## UC-DK-02
**Là một** sinh viên, **tôi muốn** xem trạng thái môn đã đăng ký **để** biết kết quả và điều chỉnh kế hoạch.
- FEAT cha: FEAT-01.
- AC: xem môn/trạng thái; dữ liệu đúng tài khoản; thông báo khi chưa có đăng ký.
- Happy path: đăng nhập → mở mục đăng ký → xem trạng thái.

## UC-KQ-01
**Là một** sinh viên, **tôi muốn** xem điểm và tín chỉ tích lũy **để** theo dõi tiến độ học tập.
- FEAT cha: FEAT-03.
- AC: hiển thị điểm theo học kỳ; dữ liệu chỉ thuộc sinh viên đăng nhập; hiển thị trường hợp chưa có điểm.
- Happy path: đăng nhập → chọn kết quả học tập → chọn học kỳ → xem bảng điểm.

## Phương pháp tạo link thật
1. Tạo NEED và FEAT trước, ghi lại số issue của từng FEAT.
2. Tạo 3 UC, thêm trong body `FEAT issue: #<number>` và FEAT ID tương ứng.
3. Quay lại từng FEAT thêm task list `- [ ] #<UC_issue_number>`.
4. Tạo milestone/board và gắn từng issue vào Project.
