# Lab ngày 19 — Case 1: AI Tutor

> **Trạng thái:** Đã hoàn thành phần thiết kế và nguyên mẫu A/B/C. Huy cho biết giảng viên cho phép làm cá nhân và **miễn toàn bộ phần thử với người dùng**. Không có dữ liệu kiểm thử hoặc kết luận validated.

## 1. Case và thành viên

Giữ Case 1 — AI Tutor: Chấm nhanh bài nộp từ ngày 17. Xem [TEAM.md](TEAM.md). Bài đang được Huy thực hiện cá nhân theo ngoại lệ Huy cho biết.

## 2. Hypothesis Problem

Khi làm bài khác bài mẫu và hạn nộp đến trước buổi có thể hỏi giảng viên, học viên chuẩn bị nộp gặp khó khi trình bày điều kiện mới sao cho người chấm hiểu, vì chưa chắc cách giải thích của mình đủ rõ và không hỏi được kịp lúc; họ phải tự xem lại bài cũ và sửa trong lúc vẫn phân vân. Đây là **giả thuyết**, không phải kết luận đã được xác thực. [Insight Summary ngày 17](../insight-summary.md) hiện chỉ có trải nghiệm Huy và lời Huy thuật lại từ Hưng, chưa có ba Practice Notes trực tiếp.

## 3. Three Solution Options

Xem [three-option-design-sheet.md](three-option-design-sheet.md) để đọc Comparison Contract, Distance Check và Human–AI Decision Table.

| Option | Cơ chế | Trải nghiệm |
| --- | --- | --- |
| A | Người học tự soát; AI chỉ đưa câu hỏi khi được gọi | [Mở prototype, chọn A](index.html) |
| B | AI dựng bản nháp; người học chỉnh và duyệt | [Mở prototype, chọn B](index.html) |
| C | AI chủ động cảnh báo; người học xem căn cứ và quyết định | [Mở prototype, chọn C](index.html) |

Ba option dùng chung đề, bài mẫu, bản nháp, nhiệm vụ và kiểu giao diện. [Mở bản công khai trên GitHub Pages](https://dvhuy2005.github.io/K5-L3A-Day17-19-AI-Tutor-Problem-Discovery/day19/); xem thêm [prototype-link.md](prototype-link.md).

## 4. Đóng góp

- **Đoàn Việt Huy — 2A202603593:** *Huy tự viết phần đóng góp cá nhân sau khi thực hiện và kiểm lại bài.* Đề ngày 19 không cho AI viết thay phần này.
- **AI hỗ trợ:** Những phần AI đã tạo được ghi riêng trong [ai-support-log.md](ai-support-log.md); AI không phải thành viên hoặc tester.

## 5. Dữ liệu kiểm thử và bài học

Phần thử với người dùng được miễn theo thông tin Huy cung cấp, vì vậy [Feedback Note](prototype-feedback-2A202603593.md) là mẫu chưa điền, **không phải kết quả**. [Group Feedback Synthesis](group-feedback-synthesis.md) phân biệt rõ phần rà soát thiết kế nội bộ với dữ liệu thực địa. **Next Change đề xuất từ rà soát nội bộ:** bổ sung bước yêu cầu giảng viên xác nhận tiêu chí hoặc nêu rõ “chỉ kiểm độ rõ của lời giải” trước khi hệ thống đưa ra bất kỳ nhận xét nào có vẻ như chấm điểm. Chưa có cơ sở nói người học thích A/B/C hay cách nào hiệu quả hơn.

## 6. AI Support Log

Xem [ai-support-log.md](ai-support-log.md). AI được dùng để gợi ý cơ chế, tạo dữ liệu mẫu, phản hồi giả lập và mã prototype. Không dùng AI để tạo lời nói, hành vi hay phản hồi của tester thật.
