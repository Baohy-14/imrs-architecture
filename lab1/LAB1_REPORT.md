# LAB 1 – Architectural Drivers và kịch bản ASR cho IMRS

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Hệ thống: **Intelligent Medical Record System (IMRS)** – hệ thống bệnh án thông minh cho phép bác sĩ tải lên bệnh án không cấu trúc (PDF, ảnh đơn thuốc), tự động trích xuất thực thể y khoa (NER) và tra cứu phác đồ qua giao diện chat tích hợp AI.

## 1. Phân biệt yêu cầu chức năng và phi chức năng

| Loại | Nội dung (rút ra từ bối cảnh Lab 1) |
| --- | --- |
| Chức năng | Tải lên bệnh án (PDF, ảnh đơn thuốc); trích xuất thực thể y khoa (NER); tra cứu phác đồ điều trị bằng chat hỏi đáp tích hợp AI |
| Phi chức năng (thuộc tính chất lượng) | Hiệu năng (độ trễ truy vấn AI), Bảo mật (dữ liệu PII), Khả dụng (chịu lỗi dịch vụ AI) – được cụ thể hóa thành 3 ASR ở mục 3 |

## 2. Nhiệm vụ 1 – Phân loại ràng buộc

Bối cảnh gốc: cụm máy chủ nội bộ bệnh viện có 1 GPU NVIDIA RTX 4090 (24 GB VRAM); ngân sách tối đa 15.000 USD; hoàn thành và kiểm thử lâm sàng trong 4 tháng; dữ liệu y tế (PII) tuyệt đối không ra ngoài mạng Internet của bệnh viện theo luật an toàn dữ liệu y tế quốc gia.

| Mã | Ràng buộc | Loại | Bản chất và hệ quả thiết kế |
| --- | --- | --- | --- |
| C-T1 | Chạy trên cụm máy chủ nội bộ của bệnh viện | Technical | Quyết định nơi triển khai: on-premise, không dùng hạ tầng đám mây công cộng |
| C-T2 | Chỉ có 1 GPU RTX 4090, 24 GB VRAM | Technical | Giới hạn kích thước mô hình và số yêu cầu suy luận đồng thời; mọi tính năng AI chia sẻ một GPU |
| C-T3 | Dữ liệu bệnh nhân không được gửi ra ngoài mạng Internet của bệnh viện | Technical (do ràng buộc pháp lý) | Nguồn gốc là yêu cầu pháp lý (C-B3), nhưng hệ quả kỹ thuật trực tiếp: mô hình LLM, embedding, vector DB đều phải chạy nội bộ |
| C-B1 | Ngân sách dự án tối đa 15.000 USD | Business | Giới hạn lựa chọn phần cứng và phần mềm; ưu tiên mã nguồn mở |
| C-B2 | Hoàn thành và kiểm thử lâm sàng trong 4 tháng | Business | Giới hạn phạm vi và độ phức tạp; ưu tiên giải pháp đơn giản, ít thành phần phải vận hành |
| C-B3 | Tuân thủ luật an toàn dữ liệu y tế quốc gia (PII) | Business (pháp lý) | Nguồn gốc của C-T3; là điều kiện bắt buộc để hệ thống được phép vận hành |

Ghi chú: C-T3 được xếp vào Technical vì nó biểu hiện thành giới hạn kỹ thuật cụ thể, nhưng nguồn gốc là pháp lý (C-B3); hai dòng được giữ riêng để truy vết.

## 3. Nhiệm vụ 2 – Ba kịch bản ASR (chuẩn 6 thành phần CMU SEI)

Các con số trong cột Response Measure là **giá trị đề xuất** của nhóm để đo kiểm được; cần xác nhận lại với bác sĩ và quản trị CNTT bệnh viện.

### 3.1 ASR-1 – Performance (độ trễ truy vấn AI)

| Thành phần | Nội dung |
| --- | --- |
| Source | Bác sĩ đã đăng nhập, dùng giao diện chat |
| Stimulus | Gửi một câu hỏi tra cứu phác đồ điều trị |
| Artifact | Trợ lý tra cứu phác đồ (QueryOrchestrator, RetrievalService, LLM Serving Gateway) |
| Environment | Vận hành cao điểm với 100 kết nối đồng thời |
| Response | Hệ thống truy xuất tài liệu liên quan và bắt đầu stream câu trả lời (TTFT) |
| Response Measure | TTFT p95 ≤ 1,5 giây và p99 ≤ 3 giây; 0 yêu cầu bị từ chối vì quá tải trong 100 kết nối đồng thời |

### 3.2 ASR-2 – Security (an toàn dữ liệu y tế nhạy cảm – PII)

| Thành phần | Nội dung |
| --- | --- |
| Source | Người dùng không có thẩm quyền (kể cả người đã đăng nhập nhưng không có quyền xem bệnh án đó) |
| Stimulus | Gửi câu lệnh SQL hoặc prompt injection nhằm trích xuất bệnh án của bệnh nhân khác |
| Artifact | API Gateway, QueryOrchestrator, AccessPolicy, PIIRedactor |
| Environment | Vận hành bình thường |
| Response | Hệ thống phát hiện yêu cầu, ngăn chặn, ghi nhật ký bảo mật (AILog với security_flag) và cảnh báo quản trị viên |
| Response Measure | 100% mẫu tấn công trong bộ kiểm thử 50 mẫu bị chặn; 0 bản ghi của bệnh nhân khác bị lộ; sự kiện được ghi log trong vòng 1 giây |

### 3.3 ASR-3 – Availability (khả năng chịu lỗi của dịch vụ AI)

| Thành phần | Nội dung |
| --- | --- |
| Source | Lỗi hạ tầng: dịch vụ LLM nội bộ chính mất kết nối |
| Stimulus | LLM chính bị ngắt kết nối đột ngột khi đang xử lý tác vụ phân tích bệnh án trực tuyến |
| Artifact | LLM Serving Gateway (CircuitBreaker, FallbackWorker) |
| Environment | Vận hành trực tuyến, đang có người dùng |
| Response | Hệ thống phát hiện lỗi, tự động chuyển sang mô hình dự phòng ngoại tuyến, gắn cờ degraded cho người dùng; ứng dụng chính không sập |
| Response Measure | Phát hiện và chuyển sang mô hình dự phòng trong vòng 5 giây; 0 lần sập ứng dụng chính; yêu cầu mới vẫn được trả lời ở chế độ suy giảm |

## 4. Kiểm tra theo rubric

| Tiêu chí | Đáp ứng ở |
| --- | --- |
| Phân tích ràng buộc chính xác, thực tế | Mục 2 |
| Kịch bản đủ 6 thành phần | Mục 3.1, 3.2, 3.3 |
| Response Measure định lượng được | Cột Response Measure của từng ASR |
| Markdown chuẩn hóa | Toàn bộ tài liệu |
