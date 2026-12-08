# ADR-0005: Circuit Breaker và mô hình dự phòng cho LLM Serving Gateway

## Status

Accepted (2026-12-04)

## Context

ASR-3 yêu cầu khi LLM chính mất kết nối, hệ thống phát hiện và chuyển sang mô hình dự phòng trong vòng 5 giây mà ứng dụng chính không sập. Hạ tầng chỉ có một GPU RTX 4090 (C-T2) và ngân sách giới hạn (C-B1). Mô hình dự phòng nhỏ hơn được đề xuất chạy trên CPU (Lab 5).

## Decision

Đặt `CircuitBreaker` trong LLM Serving Gateway với ba trạng thái Closed, Open, Half-Open. Khi nhiều lần quá thời gian chờ liên tiếp, breaker chuyển sang Open và `RequestRouter` đưa yêu cầu sang `FallbackWorker` (mô hình nhỏ chạy CPU); phản hồi mang cờ `degraded` để giao diện báo cho bác sĩ. Sau một khoảng chờ, breaker sang Half-Open và thử lại mô hình chính. Các ngưỡng cụ thể (số lần lỗi, thời gian chờ) phải suy ra từ mục tiêu 5 giây của ASR-3 và được hiệu chỉnh khi đo thật.

## Alternatives Considered

- **Retry vô hạn tới LLM chính**: bị loại vì kéo dài thời gian chết, chiếm luồng và không đáp ứng mục tiêu 5 giây.
- **Dự phòng bằng LLM đám mây**: bị loại vì vi phạm ràng buộc dữ liệu không rời mạng nội bộ (C-T3).
- **Hai GPU chạy song song (Redundant Spare)**: bị loại vì vượt phạm vi ngân sách và phần cứng hiện có (C-B1, C-T2).

## Consequences

Tích cực:

- Ứng dụng chính tiếp tục phục vụ khi LLM chính hỏng; người dùng được thông báo chế độ suy giảm.
- Tránh dồn yêu cầu vào dịch vụ đang lỗi.

Tiêu cực và rủi ro:

- Chất lượng câu trả lời của mô hình dự phòng thấp hơn, có rủi ro với nội dung y khoa nên cần cảnh báo rõ và có thể hạn chế tính năng ở chế độ degraded.
- Mô hình chạy CPU chậm, có thể không đạt TTFT của ASR-1 khi tải cao.
- Ngưỡng mở breaker đặt sai gây chuyển đổi nhầm hoặc phát hiện chậm.

Việc cần làm tiếp theo:

- Đo thời gian phát hiện và chuyển đổi thực tế so với mục tiêu 5 giây.
