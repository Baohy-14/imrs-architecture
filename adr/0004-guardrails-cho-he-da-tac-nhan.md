# ADR-0004: Guardrails hạ tầng cho hệ đa tác nhân (CAAN)

## Status

Accepted (2026-12-04)

## Context

Kiến trúc CAAN ban đầu (Lab 6) có nhiều điểm yếu: vòng lặp Orchestrator không giới hạn, đưa nguyên văn tài liệu truy xuất vào prompt (indirect prompt injection), SchedulingAgent ghi lịch trực tiếp, DataAnalysisAgent chạy mã tự sinh trên máy chủ ứng dụng bằng tài khoản dịch vụ của backend, và Redis dùng chung không cô lập theo phiên hoặc bệnh nhân. Các điểm này đe dọa ASR-2 (bảo mật PII) và ASR-1 (GPU bị chiếm bởi vòng lặp).

## Decision

Áp dụng các kiểm soát ở **tầng hạ tầng và mã điều phối**, không dựa vào lời dặn trong prompt: (1) Execution Governor giới hạn số bước, ngân sách token, thời gian tổng, retry có backoff và chuyển trạng thái FAILED; (2) CodeExecutionTool chạy trong container sandbox (người dùng không phải root, không mạng, giới hạn tài nguyên, hệ thống tệp chỉ đọc, giới hạn thời gian); (3) Human-in-the-loop cho mọi hành động ghi (đặt lịch, sửa bệnh án); (4) Least privilege cho công cụ, tách không gian trạng thái theo phiên và bệnh nhân, audit log mọi lời gọi công cụ, coi nội dung truy xuất là dữ liệu không tin cậy.

## Alternatives Considered

- **Chỉ dặn trong system prompt (không chặn ở hạ tầng)**: bị loại vì LLM có thể bị prompt injection làm vô hiệu hóa lời dặn; kiểm soát an toàn phải thực thi bằng mã và hạ tầng.
- **Bỏ DataAnalysisAgent**: bị loại làm phương án chính vì mất chức năng phân tích xét nghiệm; được giữ làm phương án rút lui nếu sandbox không đạt yêu cầu bảo mật.
- **Cho agent ghi lịch tự động, chỉ ghi log**: bị loại vì hành động ghi vào hệ thống lâm sàng không thể thu hồi dễ dàng và không bảo đảm đúng ý bác sĩ.

## Consequences

Tích cực:

- Rủi ro lớn nhất (thực thi mã tùy ý, rò rỉ qua indirect injection, chi phí mất kiểm soát) bị chặn bằng cơ chế không phụ thuộc hành vi của LLM.
- Có audit log và trạng thái FAILED rõ ràng để điều tra.

Tiêu cực và rủi ro:

- Human-in-the-loop làm chậm quy trình và thêm một thao tác cho bác sĩ; có nguy cơ bác sĩ xác nhận máy móc (approval fatigue).
- Sandbox mỗi lần chạy làm tăng độ trễ và chi phí vận hành; giới hạn 256 MB và 0,5 CPU có thể quá chặt với phân tích lớn.
- Governor giới hạn bước có thể cắt ngang một tác vụ hợp lệ nhưng dài.

Việc cần làm tiếp theo:

- Kiểm thử bằng bộ kịch bản tấn công (indirect injection, đọc tệp cấu hình, gửi dữ liệu ra ngoài mạng).
