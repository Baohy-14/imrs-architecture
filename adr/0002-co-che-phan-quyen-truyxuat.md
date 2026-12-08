# ADR-0002: Cơ chế phân quyền truy xuất tài liệu

## Status

Accepted (2026-12-04)

## Context

Kho tri thức có hai loại tài liệu: phác đồ chuyên môn (chỉ dành cho bác sĩ) và tài liệu hướng dẫn cho bệnh nhân (Lab 4). ASR-2 yêu cầu không để người không có thẩm quyền lấy được dữ liệu; DR-05 yêu cầu phân quyền theo vai trò; DR-04 yêu cầu độ trễ TTFT trong ngưỡng. Ba phương án: pre-filter, post-filter, tách collection theo vai trò (Lab 4 mục 2.3).

## Decision

Dùng **pre-filter**: mỗi vector lưu metadata `allowed_role`; truy vấn vector luôn kèm điều kiện lọc `allowed_role` được suy ra **phía máy chủ** từ danh tính đã xác thực (AccessPolicy), không bao giờ lấy từ giá trị client khai báo. Mọi lần truy xuất được ghi bởi AuditLogger.

## Alternatives Considered

- **Post-filter**: bị loại vì tài liệu bị cấm vẫn nằm trong tập ứng viên, bộ nhớ và có thể vào log trước khi bị loại; một lỗi ở bước lọc gây rò rỉ; và có thể trả ít hơn k kết quả.
- **Collection riêng theo vai trò**: bị loại vì phải nhân bản dữ liệu và cấu hình theo từng vai trò; thêm vai trò mới phải tạo collection và nạp lại, làm giảm khả năng thay thế và tăng công vận hành trong 4 tháng.

## Consequences

Tích cực:

- Tài liệu không được phép không bao giờ vào danh sách ứng viên, prompt hay log, phù hợp chiến thuật Authorize Actors.
- Thêm vai trò mới chỉ là thêm một giá trị metadata.

Tiêu cực và rủi ro:

- Mọi tài liệu phải được gán đúng `allowed_role` lúc nạp; gán sai là rò rỉ hoặc ẩn nhầm tài liệu, nên quy trình nạp cần kiểm tra và kiểm toán.
- Bộ lọc phụ thuộc vào đúng một trường metadata, nếu chỉ mục payload hỏng hoặc thiếu thì độ trễ tăng.
- Quyền chi tiết hơn vai trò (ví dụ theo khoa) sẽ cần mở rộng mô hình metadata và có thể phải thiết kế lại.

Việc cần làm tiếp theo:

- Viết bộ kiểm thử tự động: người dùng vai trò bệnh nhân không bao giờ nhận đoạn thuộc phác đồ chuyên môn.
