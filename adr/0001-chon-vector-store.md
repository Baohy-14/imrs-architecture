# ADR-0001: Chọn kho lưu trữ vector cho phân hệ RAG

## Status

Accepted (2026-12-04)

## Context

Phân hệ Trợ lý tra cứu phác đồ cần tìm đoạn tài liệu liên quan trong kho khoảng 5.000 PDF nội bộ (Lab 4). Các driver liên quan: dữ liệu không rời mạng nội bộ bệnh viện (DR-07, C-T3, C-B3); phân quyền theo vai trò khi truy xuất (DR-05, ASR-2); TTFT trong ngưỡng ở giờ cao điểm (DR-04, ASR-1); khả năng thay thế kho vector (DR-06); ngân sách 15.000 USD và 4 tháng (C-B1, C-B2); hạ tầng đã có PostgreSQL. Số lượng đoạn (chunk) sau khi chia tài liệu chưa được xác định. Ba phương án được xem xét ở Lab 4 mục 2.1.

## Decision

Chọn **Qdrant tự triển khai trong mạng nội bộ** làm VectorStore, truy cập qua `VectorDBConnector` (lớp Persistence). Bộ lọc `allowed_role` được lưu trong payload và có payload index. `pgvector` được giữ làm phương án dự phòng nếu không đủ nhân lực vận hành thêm một dịch vụ.

## Alternatives Considered

- **pgvector trên PostgreSQL sẵn có**: bị loại làm lựa chọn chính vì với index xấp xỉ, bộ lọc được áp dụng sau khi quét index nên có thể trả ít hơn k kết quả (cần bật iterative scan từ phiên bản 0.8.0 và tinh chỉnh), trong khi phân quyền là driver ưu tiên cao. Ưu điểm là ít thành phần vận hành nên vẫn là phương án dự phòng.
- **Dịch vụ vector DB đám mây (managed)**: bị loại vì vi phạm ràng buộc dữ liệu không rời mạng nội bộ (C-T3, C-B3).

## Consequences

Tích cực:

- Phân quyền theo vai trò thực hiện ngay trong truy vấn (xem ADR-0002) và dữ liệu ở lại mạng nội bộ.
- Đổi sang pgvector sau này chỉ ảnh hưởng `VectorDBConnector`, nhờ phân lớp ở Lab 2.

Tiêu cực và rủi ro:

- Thêm một dịch vụ phải triển khai, sao lưu, giám sát và cập nhật trong 4 tháng, làm tăng độ phức tạp vận hành so với pgvector.
- Cần tạo payload index cho `allowed_role` trước khi nạp dữ liệu; quên bước này làm lọc chậm.
- Dữ liệu vector và dữ liệu quan hệ nằm ở hai nơi, có nguy cơ lệch nhau khi xóa hoặc cập nhật tài liệu.

Việc cần làm tiếp theo:

- Xác định số đoạn thực tế và đo độ trễ truy vấn có lọc trên hạ tầng bệnh viện.
- Lập quy trình sao lưu và khôi phục cho Qdrant.
