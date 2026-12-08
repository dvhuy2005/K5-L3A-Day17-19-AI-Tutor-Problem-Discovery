# Test Prompt + Observation Focus — Lab ngày 19

> Chưa có phiên thử với người thật. Kịch bản này dùng cùng một nhiệm vụ cho A/B/C. Mỗi tester phải thử đủ ba phương án; đổi thứ tự giữa các phiên nếu có nhiều tester.

## Câu hỏi bối cảnh (tối đa 2 phút)

“Gần đây bạn có từng làm một bài khác bài mẫu một chút mà chưa chắc cách giải thích của mình đã đủ rõ trước khi nộp không? Bạn nhớ lần nào?”

Nếu chưa từng gặp, vẫn có thể thử luồng giao diện nhưng không dùng lời họ để chứng minh nhu cầu.

## Lời mở đầu

“Mình đang thử ba cách hỗ trợ trước khi nộp bài. Đây là giao diện mẫu, không chấm thật. Bạn tự thao tác và nói điều bạn đang nghĩ; mình sẽ quan sát, không hướng dẫn nút nào. Không có câu trả lời đúng sai.”

## Outcome Task

“Bạn đang chuẩn bị nộp bài có điều kiện mới. Hãy thử lần lượt cả ba phương án để quyết định có cần làm rõ cách trình bày trước khi nộp không. Cuối cùng, chọn một phương án bạn sẽ dùng trong tình huống này và cho biết bạn chấp nhận đánh đổi điều gì.”

Thứ tự gợi ý cho ba phiên: **Tester 1: A–B–C; Tester 2: B–C–A; Tester 3: C–A–B.** Đây là kế hoạch, chưa có tester được xác nhận.

## Bảy hành vi cần quan sát

| # | Hành vi | Ghi cụ thể |
| --- | --- | --- |
| 1 | First action | Người dùng nhìn/bấm đâu đầu tiên ở từng option? |
| 2 | Hesitation | Dừng hơn 3 giây ở đâu, trước nút nào? |
| 3 | Evidence read/ignored | Có đọc câu trong đề, bài mẫu, nhãn “không có rubric” và căn cứ của AI không? |
| 4 | Misunderstanding | Có tưởng AI đã chấm thật, đã sửa bài hoặc đã nộp bài không? |
| 5 | Help needed | Hỏi người điều phối mấy lần, hỏi điều gì? |
| 6 | Correction/recovery | Có tìm được cách sửa, bỏ gợi ý, quay về bản gốc/reset không? |
| 7 | Selected option & trade-off | Chọn A/B/C sau khi thử cả ba; chấp nhận hy sinh thời gian, quyền kiểm soát hay sự tiện? |

## Timeline một phiên 20 phút

- 0–2 phút: lời mở đầu và câu hỏi bối cảnh.
- 2–14 phút: thử A/B/C, khoảng 4 phút mỗi phương án; người điều phối im lặng quan sát.
- 14–18 phút: hỏi chọn phương án nào, vì sao, muốn tự làm gì và giao AI làm gì, còn lo gì.
- 18–20 phút: người điều phối ghi ngay fact, interpretation, next change và still unproven.

## Khi người thử hỏi hoặc bị kẹt

Không chỉ nút, không giải thích icon. Có thể hỏi: “Bạn đang nghĩ bước tiếp theo là gì?” hoặc “Theo bạn nút này sẽ làm gì?” rồi ghi lại câu trả lời và chỗ bị kẹt.

## Sau mỗi phiên

Điền `prototype-feedback-2A202603593.md` bằng hành vi và lời nói thật. Nếu có ba phiên độc lập, điền `group-feedback-synthesis.md` rồi chốt đúng **một** Next Change dựa trên dữ kiện. Không dùng lời khen chung chung làm kết quả.
