# ADR-0003: Cấu hình dynamic batching cho LLM Serving Gateway

## Status

Accepted (2026-12-04)

## Context

Một GPU RTX 4090 phục vụ cả Trợ lý tra cứu phác đồ và tóm tắt bệnh án (C-T2). Giờ cao điểm có 100 bác sĩ, mỗi người gửi trung bình 1 câu hỏi mỗi 30 giây, nên tải đến là khoảng 3,33 req/s (ASR-1). Theo giả định của đề bài Lab 5: thời gian GPU xử lý một lô là 0,4 giây (lô 1), 0,6 giây (lô 4), 0,9 giây (lô 8); `MAX_WAIT_TIME` là 50 ms. Bảng tính `lab5/capacity-estimation.xlsx` cho kết quả: lô 1 có hệ số sử dụng 1,33 (quá tải); lô 4 có 0,50 (thông lượng tối đa 6,67 req/s); lô 8 có 0,375 (thông lượng tối đa 8,89 req/s). Độ trễ tối đa ước lượng gồm chờ gom lô và xử lý lô là 0,65 giây (lô 4) và 0,95 giây (lô 8), đều dưới ngưỡng TTFT 1,5 giây của ASR-1.

## Decision

Cấu hình `BatchScheduler` với kích thước lô tối đa **4** và `MAX_WAIT_TIME` **50 ms**. Số liệu thời gian xử lý lô là giả định và phải được đo lại trên máy thật trước khi chốt.

## Alternatives Considered

- **Lô 1 (không gom)**: bị loại vì thông lượng tối đa 2,5 req/s thấp hơn tải đến 3,33 req/s; hàng đợi tăng vô hạn.
- **Lô tối đa 8**: bị loại vì độ trễ tối đa ước lượng lên 0,95 giây trong khi lô 4 đã có hệ số an toàn tải khoảng 2 lần (6,67 so với 3,33 req/s) và độ trễ thấp hơn; lô 8 đáng xem xét lại nếu tải tăng.
- **`MAX_WAIT_TIME` 500 ms**: bị loại vì cộng thêm tối đa 0,5 giây vào mỗi yêu cầu khi tải thấp, làm hao hụt ngân sách độ trễ của TTFT.

## Consequences

Tích cực:

- Ở tải đỉnh, lô tự co giãn quanh khoảng 1,4 yêu cầu theo mô hình điểm cân bằng của bảng tính và vẫn còn van an toàn đến 6,67 req/s khi lô đầy.
- Độ trễ gom lô và xử lý ước lượng dưới ngưỡng TTFT.

Tiêu cực và rủi ro:

- Mô hình dựa trên giả định thời gian xử lý lô và nội suy tuyến tính giữa lô 1 và lô 4; nếu số đo thật khác, kết luận có thể đổi.
- Ở tải đỉnh GPU gần như luôn bận, gần như không còn dư địa nếu tóm tắt bệnh án cũng chạy cùng lúc.
- Gom lô làm mỗi yêu cầu phải chờ thêm tối đa 50 ms, đánh đổi độ trễ lấy thông lượng.

Việc cần làm tiếp theo:

- Đo thời gian xử lý lô thực tế và chạy lại bảng tính.
