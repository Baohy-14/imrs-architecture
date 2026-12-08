# Nhật ký sử dụng AI (AI_LOG) – Lab 4 đến Lab 7

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Công cụ: Claude (một công cụ AI duy nhất trong phiên làm việc này; chưa kiểm chứng chéo bằng công cụ AI thứ hai).

> **Bắt buộc đọc trước khi nộp.** Bài nộp sao chép nguyên văn đầu ra của AI mà không có nhật ký và dấu vết chỉnh sửa chỉ được tối đa 50% số điểm của phần tương ứng. Cột “Đánh giá của SV” và “Chỉnh sửa” bên dưới ghi nhận những gì AI tự quan sát được về đầu ra của chính nó; bạn phải đọc lại từng sản phẩm, kiểm chứng, sửa và ghi chỗ bạn đã chỉnh vào các ô có đánh dấu [SV điền]. Không nên nộp nhật ký này như một bản ghi trung thực về việc bạn đã làm nếu bạn chưa làm các bước đó.

## 1. Nhật ký Lab 4

| # | Công cụ | Mục đích | Prompt (tóm tắt) | Kết quả AI | Đánh giá của SV | Chỉnh sửa |
| --- | --- | --- | --- | --- | --- | --- |
| 4.1 | Claude | Xác định drivers phân hệ RAG | Yêu cầu bảng drivers tối thiểu 8 dòng, 3 nhóm, truy vết về Lab 1, không đặt số mới | 11 drivers với cột Nguồn | DR-11 (từ chối khi không tìm thấy) và DR-10 (log truy xuất) không có trong Lab 1, chỉ suy ra gián tiếp; cột Nguồn toàn “AI đề xuất – giữ nguyên” nên chưa phản ánh việc bạn sửa. [SV điền] | [SV điền: driver bạn thêm, sửa, bỏ] |
| 4.2 | Claude | So sánh phương án D1, D2, D3 | Ba bảng so sánh theo 6 tiêu chí gắn drivers | Ba bảng định tính | AI tự đánh dấu vector DB managed và API embedding đám mây là vi phạm PII. Cần chạy lại cùng yêu cầu trên một công cụ AI khác để biết đây có phải hạn chế hay không. [SV điền] | [SV điền] |
| 4.3 | Claude, tìm kiếm web | Kiểm chứng khẳng định kỹ thuật | Kiểm chứng 5 khẳng định về Qdrant, pgvector và dịch vụ đám mây | 2 Đúng, 2 Sai (một phần), 1 Sai theo ràng buộc, kèm nguồn | Khẳng định “pgvector không lọc metadata” là sai: có lọc bằng WHERE nhưng áp dụng sau khi quét index xấp xỉ. Cần mở lại các trang nguồn và ghi ngày kiểm tra. [SV điền: ngày] | [SV điền] |
| 4.4 | Claude | Hoàn thiện sơ đồ RAG Mermaid và Sequence | Hoàn thiện sơ đồ khung của đề, thêm Sequence có nhánh không tìm thấy | Hai sơ đồ và danh sách 8 lỗi của sơ đồ khung | Sơ đồ khung thiếu PIIRedactor, AccessPolicy, nhãn giao thức và bỏ qua lớp Persistence của Lab 2. EmbeddingService và PromptBuilder chưa có trong Lab 2–3. Chưa dán vào mermaid.live để kiểm tra hiển thị. [SV điền] | [SV điền] |
| 4.5 | Claude | Viết ADR-0001 và ADR-0002 | Mẫu Michael Nygard, kèm lý do loại từng phương án | Hai ADR đủ mục | Đề bài yêu cầu hệ quả tiêu cực do sinh viên tự phân tích; các hệ quả hiện có do AI viết, bạn phải bổ sung ít nhất một hệ quả của riêng bạn cho mỗi ADR. [SV điền] | [SV điền] |

## 2. Nhật ký Lab 5

| # | Công cụ | Mục đích | Prompt (tóm tắt) | Kết quả AI | Đánh giá của SV | Chỉnh sửa |
| --- | --- | --- | --- | --- | --- | --- |
| 5.1 | Claude | Ánh xạ chiến thuật | Đề xuất tactics cho ASR Performance và Availability theo Bass, Clements, Kazman | Bảng 9 chiến thuật | Circuit Breaker là mẫu thiết kế, không phải tên chiến thuật trong danh mục; bảng đã chuyển nó sang cột thành phần. Tên “Limit Event Response” và nhóm của từng chiến thuật cần đối chiếu giáo trình. [SV điền] | [SV điền] |
| 5.2 | Claude | Sinh C4 Level 1–3 (C4-PlantUML) | Hoàn thiện mã khung Level 3, sinh Level 1 và 2 | Ba sơ đồ mã PlantUML | Level 2 của đề không có Redis dù ResponseCache cần Redis; đã thêm container Redis. Chưa render nên chưa xác nhận cú pháp và hiển thị. [SV điền] | [SV điền] |
| 5.3 | Claude | Sequence lỗi và Deployment View | Sequence Circuit Breaker ba trạng thái, Deployment không có đường ra Internet | Hai sơ đồ Mermaid | Phát hiện Whisper (Lab 3) cùng dùng GPU nhưng không được tính trong ước lượng của Lab 5. Cần bạn quyết định cách xử lý. [SV điền] | [SV điền] |
| 5.4 | Claude | Bảng tính ước lượng năng lực | Xây bảng tính có công thức cho lô 1, 4, 8 và nhạy cảm MAX_WAIT | File xlsx, 53 công thức | Bản đầu của sheet nhạy cảm chỉ mô hình hóa gom lô theo bộ đếm giờ nên cho kết luận bi quan (hệ số sử dụng lớn hơn 1 ở 1 ms và 50 ms); đã bổ sung điểm cân bằng theo hàng đợi. Công thức nội suy S(n) là giả định của AI. Cần tự tính tay lại ít nhất 2 dòng. [SV điền] | [SV điền] |
| 5.5 | Claude | Viết ADR-0003 và ADR-0005 | Chốt cấu hình batching và chiến lược dự phòng từ số liệu bảng tính | Hai ADR | Số liệu lấy từ bảng tính dựa trên thời gian xử lý lô là giả định của đề; cần đo thật. Hệ quả tiêu cực cần bạn bổ sung. [SV điền] | [SV điền] |

## 3. Nhật ký Lab 6

| # | Công cụ | Mục đích | Prompt (tóm tắt) | Kết quả AI | Đánh giá của SV | Chỉnh sửa |
| --- | --- | --- | --- | --- | --- | --- |
| 6.1 | Claude | Liệt kê architectural approaches của CAAN | Liệt kê approaches và vai trò | Bảng 7 approaches | Cần xác nhận cùng nhóm trong buổi trình bày 10 phút; chưa thực hiện. [SV điền] | [SV điền] |
| 6.2 | Claude | Xây Utility Tree | Đề xuất cây có tối thiểu 8 lá và 3 kịch bản bắt buộc | 10 kịch bản với (I, D) | Mức H/M/L AI gán chưa có căn cứ từ stakeholder; năm lá đã được đề xuất hiệu chỉnh nhưng nhóm phải tự xác nhận hoặc đảo lại. [SV điền] | [SV điền: lá đã đổi và lý do thật] |
| 6.3 | Claude | Red-team bốn kịch bản (H, H) | Prompt phản biện ATAM theo mẫu của đề | Bốn bảng phân tích, 9 điểm yếu, 4 Risk Themes | Hai giả định (khóa Redis dễ đoán, Redis không xác thực hoặc không mã hóa) không có trong mô tả; có thể là false positive. [SV điền] | [SV điền] |
| 6.4 | Claude | Guardrails và sandbox | Viết Governor, Dockerfile, lệnh chạy, giải thích từng tham số | Cấu hình mẫu và bảng giải thích | Giá trị khởi điểm (6 bước, 8000 token, 60 giây, 3 lần thử) là đề xuất của AI, không có số liệu hỗ trợ. Lệnh `timeout` không chắc dừng container, cần `docker kill`. Chưa chạy thử Docker. [SV điền] | [SV điền] |
| 6.5 | Claude | Đoạn giải trình trên 300 từ | Vì sao kiểm soát phải ở hạ tầng | Khoảng 450 từ | Đọc và viết lại bằng giọng của bạn; tự kiểm tra lập luận. [SV điền] | [SV điền] |
| 6.6 | Claude | Bảng so sánh người – AI và phản tư | Chuẩn bị khung bảng | Bảng khung và bản phản tư nháp | AI không thể tự điền cột “nhóm phát hiện”; phần này phải lấy từ buổi đánh giá thật. [SV điền] | [SV điền] |

## 4. Nhật ký Lab 7

| # | Công cụ | Mục đích | Prompt (tóm tắt) | Kết quả AI | Đánh giá của SV | Chỉnh sửa |
| --- | --- | --- | --- | --- | --- | --- |
| 7.1 | Claude | Dựng khung SAD arc42 và ma trận truy vết | Ánh xạ 12 mục arc42 vào sản phẩm Lab 1–6 | docs/SAD.md đủ 12 mục, ma trận ASR, ADR, thành phần, sơ đồ | Sơ đồ được nhúng tự động từ các tệp Lab nên tên thành phần nhất quán; Lab 2 chưa có EmbeddingService và PromptBuilder nên SAD mục 5 đã bổ sung. [SV điền] | [SV điền: câu đã sửa, dán chú thích SV sửa vào SAD] |
| 7.2 | Claude | Executive Summary | Viết cho Ban giám đốc, không thuật ngữ | Một trang tóm tắt | Không có dự toán chi tiết nên mục chi phí nêu rõ [CẦN BỔ SUNG]. Đã bổ sung thêm bản tóm tắt cho đối tượng kỹ thuật và bảng so sánh văn phong giữa hai đối tượng trong `docs/SAD.md`. [SV điền] | [SV điền] |
| 7.3 | Claude | Khung nhìn LLMOps | Hoàn thiện vòng lặp Mermaid và trả lời bốn câu hỏi | Mục 8.3 của SAD | Ngưỡng cho tỷ lệ trích dẫn đúng, từ chối đúng, tỷ lệ fallback, phản hồi tiêu cực được để [CẦN BỔ SUNG] vì không có căn cứ; mức ý nghĩa 0,05 của kiểm định K–S là quy ước thống kê. [SV điền] | [SV điền] |
| 7.4 | Claude | Docs-as-code | Workflow, cấu hình markdownlint | `.github/workflows/docs-check.yml`, `.markdownlint.jsonc` | Đã đẩy lên GitHub (`Baohy-14/imrs-architecture`), mở PR #1 kiểm thử thiếu `## Consequences`: phát hiện lỗi `grep -q` khớp chuỗi trong thân bài, sau đó sửa để chạy thất bại màu đỏ (`docs/img/ci_fail.png`) và bổ sung để chuyển sang thành công màu xanh (`docs/img/ci_pass.png`). [SV điền] | [SV điền] |
| 7.5 | Claude | Rà soát SAD | Kiểm tra nhất quán, truy vết, còn [CẦN BỔ SUNG] | Danh sách kiểm tra | Còn 8 dấu [CẦN BỔ SUNG]; peer review thật chưa thực hiện nên chưa có phát hiện nào mà AI bỏ sót. [SV điền] | [SV điền] |

## 5. Bài phản tư (bản nháp 1 trang, hãy viết lại từ trải nghiệm của bạn)

**AI đã giúp gì.** AI soạn nhanh khung và nội dung cho cả bảy bài: bảng drivers, bảng so sánh phương án, sơ đồ dạng mã, bảng tính, ADR, Utility Tree và SAD. Nhờ vậy thời gian dành cho việc trình bày được dồn vào đọc và kiểm tra.

**AI sai hoặc yếu ở đâu.** Trong quá trình làm, những chỗ cần kiểm tra lại gồm: một khẳng định phổ biến về pgvector là sai; sơ đồ khung thiếu thành phần bảo mật và bỏ qua lớp Persistence; Circuit Breaker bị gọi nhầm là chiến thuật; bảng tính ban đầu cho kết luận bi quan vì mô hình gom lô quá đơn giản; AI suy diễn chi tiết không có trong mô tả (khóa Redis dễ đoán); các giá trị ngưỡng thiếu căn cứ phải để trống và đánh dấu. AI cũng không thể thay thế những thứ cần dữ liệu thật: số đo trên RTX 4090, ý kiến stakeholder, buổi đánh giá nhóm, peer review.

**Bài học về vai trò của kiến trúc sư.** Kiến trúc sư là người chịu trách nhiệm về quyết định: phải đặt ràng buộc đúng (dữ liệu không ra ngoài mạng), kiểm chứng khẳng định bằng tài liệu chính thức, phát hiện khi số liệu được đặt ra không có nguồn và nhận ra giới hạn của mô hình đơn giản. AI là người soạn nháp nhanh và phản biện bổ sung, nhưng không phải nguồn sự thật. [SV điền: bổ sung trải nghiệm riêng của bạn]
