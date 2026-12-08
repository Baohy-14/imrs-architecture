# Context pack – IMRS (dán vào phần BỐI CẢNH của prompt)

## Hệ thống

Intelligent Medical Record System (IMRS): bác sĩ tải bệnh án không cấu trúc (PDF, ảnh đơn thuốc), hệ thống trích xuất thực thể y khoa (NER) và cho phép tra cứu phác đồ qua chat tích hợp AI. Tính năng bổ sung: Trợ lý tra cứu phác đồ dùng RAG trên kho khoảng 5.000 tài liệu PDF nội bộ (phác đồ chuyên môn chỉ dành cho bác sĩ; tài liệu hướng dẫn dành cho bệnh nhân), và Trợ lý hành chính lâm sàng đa tác nhân (CAAN).

## Ràng buộc (Lab 1)

- Kỹ thuật: chạy trên cụm máy chủ nội bộ bệnh viện; 1 GPU RTX 4090 (24 GB VRAM).
- Kinh doanh: ngân sách tối đa 15.000 USD; 4 tháng để hoàn thành và kiểm thử lâm sàng.
- Pháp lý (PII): dữ liệu y tế không được ra ngoài mạng nội bộ bệnh viện.

## ASR chính (Lab 1)

- ASR-1 Performance: 100 kết nối đồng thời, TTFT p95 ≤ 1,5 giây.
- ASR-2 Security: chặn 100% mẫu SQL/prompt injection trong bộ kiểm thử 50 mẫu, 0 rò rỉ bệnh án của bệnh nhân khác.
- ASR-3 Availability: LLM chính mất kết nối thì chuyển sang mô hình dự phòng trong vòng 5 giây, ứng dụng chính không sập.

## Kiến trúc đã có (Lab 2–3)

- Phân lớp: Presentation (WebUIController, SpeechInterface), Application (QueryOrchestrator, AccessPolicy), Business Logic (RecordParser, PIIRedactor, RetrievalService), Persistence (RelationalDBConnector, VectorDBConnector), Database (PostgreSQL, Qdrant).
- Runtime: Web Client, API Gateway, RabbitMQ, TranscriptionWorker (Whisper STT), PostgreSQL; xử lý âm thanh bất đồng bộ.
