# Three Option Design Sheet — Case 1: AI Tutor

> Bản thiết kế để thử, chưa có bằng chứng phỏng vấn ngày 17 đủ chuẩn hoặc kết quả test ngày 19. Giữ nguyên Case 1. AI hỗ trợ soạn tài liệu này; xem `ai-support-log.md`.

## 1. Hypothesis Problem kế thừa

**Situation:** Một bài nộp có điều kiện mới so với bài mẫu, hạn nộp trước buổi có thể hỏi giảng viên. **User:** học viên đang chuẩn bị nộp. **Job:** trình bày lập luận để người chấm hiểu cách mình xử lý điều kiện mới. **Barrier:** không chắc cách trình bày đã đủ rõ và không hỏi giảng viên kịp lúc. **Consequence giả định:** phải tự dò lại bài mẫu, sửa bài trong lúc vẫn phân vân. Hậu quả sau khi chấm chưa được xác minh.

**Nguồn ngày 17:** Huy nêu trải nghiệm chung và thuật lại lời Hưng; `../insight-summary.md` ghi rõ chưa có interview record trực tiếp. Vì vậy đây là **problem hypothesis**, chưa đủ evidence để tuyên bố qua Gate 1.

**Ẩn số để buổi thử tìm hiểu:** Khi cùng một bài viết còn mơ hồ, người học muốn tự rà soát, cùng AI sửa bản nháp, hay nhận cảnh báo chủ động? Họ có hiểu giới hạn “không có rubric chính thức” và giữ quyền quyết định không?

## 2. Comparison Contract — 70% giữ nguyên

| Thành phần | Cố định ở A/B/C |
| --- | --- |
| Target user | Học viên chuẩn bị nộp bài tập |
| Situation | Bài có điều kiện mới, chưa kịp hỏi giảng viên trước hạn |
| Task | Kiểm tra cách diễn đạt điều kiện mới rồi quyết định có sửa trước khi nộp không |
| Desired outcome | Người học biết phần nào cần làm rõ, giữ quyền chọn bản sẽ nộp |
| Content fixture | Một đề bài, một bài mẫu ngắn, một bản nháp học viên; **không có rubric chính thức** |
| Giao diện | Cùng kiểu chữ, màu, nút điều hướng, màn bối cảnh và nút về đầu |

## 3. Ba cơ chế khác nhau — 30% phân kỳ

| Quyết định | A — Tự soát, AI theo yêu cầu | B — Cùng dựng bản nháp | C — Cảnh báo chủ động, duyệt trước khi dùng |
| --- | --- | --- | --- |
| Cơ chế | Học viên đối chiếu bài mẫu, chọn điểm muốn kiểm; AI chỉ đưa câu hỏi gợi ý tại chỗ | AI soạn cấu trúc giải thích điều kiện mới để học viên chỉnh sửa | AI tự phát hiện trước khi nộp, đề xuất một đoạn sửa và yêu cầu người học duyệt |
| User action | Chọn tiêu chí tự soát và quyết định có sửa | Đọc, chỉnh bản nháp và chọn giữ hay bỏ | Xem cảnh báo, kiểm căn cứ, duyệt hoặc bác gợi ý |
| AI action | Chỉ phản hồi khi được gọi; không chấm điểm | Phác thảo bản nháp có thể chỉnh | Tự gắn cờ chỗ chưa rõ và tạo đề xuất sửa; không tự nộp |
| Trigger | Người học bấm “Gợi ý câu hỏi kiểm tra” | Người học bấm “Tạo khung giải thích” | Người học đến bước chuẩn bị nộp; hệ thống hiện cảnh báo |
| Trade-off | Nhiều thao tác tay, kiểm soát cao | Nhanh hơn nhưng cần rà soát bản AI viết | Ít thao tác nhất nhưng dễ quá tin AI nếu không xem căn cứ |

**Distance Check:** A khác B ở chỗ A chỉ đưa câu hỏi để người học tự viết, còn B soạn bản nháp để người học biên tập. B khác C ở chỗ B được gọi chủ động và làm việc trong workspace, còn C tự phát cảnh báo ở điểm nộp rồi chờ phê duyệt. A khác C ở cả thời điểm kích hoạt và mức tự trị: A không chạy nếu người học không gọi; C chủ động phát hiện và đề xuất sửa.

## 4. Human–AI Decision Table

| Trụ cột | A | B | C |
| --- | --- | --- | --- |
| Expectation | Nói rõ đây là câu hỏi tự kiểm, không phải điểm hoặc rubric chính thức | Nói rõ AI tạo khung giải thích giả định, người học phải sửa và xác minh | Nói rõ cảnh báo tự động chỉ là đề xuất; AI có thể hiểu sai điều kiện mới |
| Role & Agency | AI **Ask** trước khi gợi ý; người học tự viết và quyết định nộp | AI **Ask** trước khi tạo nháp; người học biên tập rồi duyệt | AI **Act** chỉ để hiện cảnh báo có thể bỏ qua; **Ask** trước khi dùng đoạn sửa; **Don't Act** với quyết định nộp |
| Evidence & Uncertainty | Hiện câu trong bài mẫu và đoạn người học chọn; nhãn “chưa có rubric” | Đặt bản nháp cạnh bài mẫu/đề; đánh dấu phần AI suy luận, không chắc đúng | Cảnh báo chỉ rõ câu bị gắn cờ và điều kiện mới; nhãn “cần tự kiểm”, không chấm điểm |
| Control & Recovery | Bỏ gợi ý, sửa bài thủ công, quay lại bản gốc | Sửa bản nháp, bỏ khung AI, khôi phục bản gốc | Bỏ qua cảnh báo, xem trước đề xuất, duyệt từng lần, hoàn tác về bản gốc |

**Giá phải trả nếu AI sai:** người học có thể sửa bài đúng thành sai hoặc tin rằng bài được chấm theo tiêu chí thật. Vì vậy cả ba phương án không công bố điểm, không tự nộp và luôn giữ bản gốc.

## 5. Ghi chú cho người điều phối, không hiện trong prototype

| Option | Kỳ vọng tester tự làm | Quan sát | Không giải thích hộ |
| --- | --- | --- | --- |
| A | Tự chọn phần cần kiểm, đọc câu hỏi gợi ý, tự quyết định sửa | Có nhận ra mình vẫn phải tự đánh giá không? | Nút “Gợi ý câu hỏi kiểm tra” |
| B | Mở bản nháp, chỉnh ít nhất một chỗ hoặc bác bỏ | Có tưởng AI đã xác nhận đáp án không? | Nhãn “Bản nháp AI” |
| C | Đọc cảnh báo, mở căn cứ, duyệt hoặc bỏ qua | Có bỏ qua nhãn chưa chắc chắn không? | Tại sao cảnh báo xuất hiện |
