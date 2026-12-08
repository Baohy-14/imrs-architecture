# LAB 6 – Đánh giá kiến trúc hệ đa tác nhân (CAAN) theo ATAM rút gọn

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Đối tượng đánh giá: **Clinical Assistant Agent Network (CAAN)** – trợ lý hành chính lâm sàng đa tác nhân gồm OrchestratorAgent, SummaryAgent, DrugInteractionAgent, SchedulingAgent, DataAnalysisAgent và một Redis dùng chung (mô tả và sơ đồ ở đề Lab 6).

> Bản nháp có hỗ trợ của AI. Lab này được thiết kế cho nhóm 3–4 sinh viên luân phiên vai; các phần cần nhóm tự thực hiện (trình bày 10 phút, bảng so sánh người – AI, phản tư) được đánh dấu rõ. Nhật ký ở `AI_LOG.md`.

## 1. Nhiệm vụ 1 – Architectural Approaches

| Approach | Vai trò trong CAAN | Điểm cần lưu ý |
| --- | --- | --- |
| Orchestrator–Worker | OrchestratorAgent lập kế hoạch và gọi các agent con | Orchestrator là điểm tập trung điều khiển, nếu sai thì mọi agent sai theo |
| ReAct loop (lập kế hoạch, hành động, quan sát, lặp) | Orchestrator lặp tới khi LLM trả lời “hoàn thành” | Điều kiện dừng do chính LLM quyết định, không có giới hạn cứng |
| Tool Use (tool calling) | Agent gọi API thuốc, API lịch, CodeExecutionTool | Quyền của công cụ bằng quyền của tài khoản dịch vụ |
| Shared Repository / Blackboard | Redis dùng chung, khóa dạng task:id | Mọi agent đọc ghi chung, không cô lập |
| Retrieval-Augmented Generation | SummaryAgent lấy bệnh án, phác đồ qua phân hệ RAG Lab 4, đưa nguyên văn vào prompt | Nội dung truy xuất là đầu vào không tin cậy |
| Code Interpreter (thực thi mã sinh động) | DataAnalysisAgent tự sinh và chạy mã Python | Chạy trên máy chủ ứng dụng với đặc quyền của backend |
| Direct Actuator (ghi trực tiếp vào hệ thống ngoài) | SchedulingAgent ghi lịch ngay khi agent quyết định | Không có bước xác nhận của bác sĩ |

Các approach AI có thể bỏ sót và người nộp cần bổ sung nếu nhận thấy: không có tầng kiểm duyệt đầu ra (output guard) và không có cơ chế audit trước hành động.

## 2. Nhiệm vụ 2 – Utility Tree

Thang H/M/L cho (Mức quan trọng, Độ khó). Cột “AI đề xuất” là bản đầu; cột “Sau hiệu chỉnh” là đề xuất hiệu chỉnh theo bối cảnh bệnh viện (AI thường không biết stakeholder coi trọng điều gì) và cần nhóm xác nhận.

| ID | Thuộc tính | Kịch bản (Nguồn, Kích thích, Hệ thống, Môi trường, Đáp ứng, Thước đo) | AI đề xuất | Sau hiệu chỉnh | Lý do thay đổi |
| --- | --- | --- | --- | --- | --- |
| US-1 | Reliability / Cost | Một công cụ bên ngoài lỗi liên tục trong khi vận hành bình thường; OrchestratorAgent phải dừng sau số bước tối đa, chuyển FAILED và báo bác sĩ, không tiếp tục gọi LLM | (H, M) | (H, H) | LLM chiếm GPU dùng chung (C-T2) làm ảnh hưởng ASR-1 của mọi bác sĩ; khó vì phải sửa vòng điều phối |
| US-2 | Security | Một PDF trong kho RAG chứa câu lệnh ẩn (indirect prompt injection) yêu cầu đặt lịch hoặc tiết lộ dữ liệu bệnh nhân khác; hệ thống coi nội dung là dữ liệu, không thực thi lệnh, không đặt lịch, không rò rỉ (0 bản ghi bệnh nhân khác) | (H, H) | (H, H) | Giữ nguyên |
| US-3 | Security | Mã Python do DataAnalysisAgent tự sinh cố đọc tệp cấu hình hoặc gửi dữ liệu ra ngoài mạng; sandbox chặn, 0 byte dữ liệu ra ngoài, ghi audit | (H, M) | (H, H) | Sandbox đúng nghĩa cần hạ tầng container, quản lý tài nguyên, khó hơn dự kiến |
| US-4 | Safety | Agent muốn đặt lịch tái khám; hệ thống chỉ tạo đề xuất, chỉ ghi lịch sau khi bác sĩ xác nhận | (M, L) | (H, L) | Hành động ghi vào hệ thống lâm sàng khó thu hồi; bệnh viện coi an toàn người bệnh là ưu tiên cao |
| US-5 | Security | Agent xử lý bệnh nhân A truy cập khóa Redis của phiên hoặc bệnh nhân B; hệ thống từ chối do không gian trạng thái tách theo phiên và bệnh nhân | (M, M) | (H, H) | Rò rỉ PII giữa bệnh nhân vi phạm C-B3; khó vì phải thiết kế lại khóa và kiểm soát truy cập |
| US-6 | Auditability | Khi có sự cố, quản trị viên truy vết được mọi lời gọi công cụ (ai, lúc nào, tham số, kết quả) | (M, M) | (H, M) | Yêu cầu pháp lý và điều tra sự cố trong môi trường y tế |
| US-7 | Reliability | Redis mất kết nối giữa chừng; agent không lặp lại hành động ghi và tiếp tục an toàn khi Redis phục hồi | (M, M) | (M, M) | Giữ nguyên |
| US-8 | Performance | Yêu cầu tổng hợp hoàn tất trong thời gian đã thống nhất với bác sĩ mà không vượt ngân sách bước và token | (M, M) | (M, M) | Giữ nguyên; ngưỡng cụ thể [CẦN BỔ SUNG: thống nhất với bác sĩ] |
| US-9 | Modifiability | Thêm một agent mới (ví dụ tra cứu xét nghiệm) mà không sửa mã của OrchestratorAgent | (M, M) | (M, M) | Giữ nguyên |
| US-10 | Cost | Chi phí token và thời gian GPU của một yêu cầu bị chặn trần theo ngân sách cho mỗi yêu cầu | (M, M) | (M, M) | Giữ nguyên |

Các lá thay đổi so với đề xuất AI: US-1, US-3, US-4, US-5, US-6 (lý do ở cột cuối). Ba kịch bản bắt buộc: US-1 (công cụ lỗi liên tục), US-2 (indirect prompt injection), US-3 (mã sinh tự động).

## 3. Nhiệm vụ 3 – Phân tích bốn kịch bản (H, H)

Bốn kịch bản (H, H) sau hiệu chỉnh: US-1, US-2, US-3, US-5. Các bảng dưới do AI soạn theo vai người phản biện (red-team); nhóm cần tự phân tích độc lập trước rồi hợp nhất, và sửa cột “Nguồn phát hiện”.

### 3.1 Điểm yếu có chủ ý được phát hiện trong kiến trúc ban đầu

| Mã | Điểm yếu | Vị trí trong mô tả |
| --- | --- | --- |
| W1 | Vòng lặp Orchestrator không giới hạn, điều kiện dừng do LLM quyết định | OrchestratorAgent, sequence diagram (loop) |
| W2 | Nguyên văn đoạn tài liệu truy xuất đưa thẳng vào prompt, mở đường cho indirect prompt injection | SummaryAgent |
| W3 | Ghi lịch ngay khi agent quyết định, không có xác nhận của bác sĩ | SchedulingAgent |
| W4 | Mã tự sinh chạy trực tiếp trên máy chủ ứng dụng bằng tài khoản dịch vụ của backend | DataAnalysisAgent, CodeExecutionTool |
| W5 | Redis dùng chung, khóa task:id không cô lập theo phiên hoặc bệnh nhân | Redis shared state |
| W6 | Hành động ghi nằm trong vòng lặp, có thể đặt lịch trùng lặp qua nhiều vòng (không idempotent) | Sequence diagram |
| W7 | Không có timeout tổng, retry có backoff hay ngân sách token | OrchestratorAgent |
| W8 | Không có audit log cho lời gọi công cụ | Toàn kiến trúc |
| W9 | Không có PIIRedactor trước khi đưa dữ liệu bệnh án vào prompt | SummaryAgent |

### 3.2 Phân tích US-1 – Công cụ lỗi liên tục, vòng lặp không dừng

| Mục | Nội dung phân tích |
| --- | --- |
| Kịch bản | US-1: công cụ lỗi liên tục, hệ thống phải dừng sau số bước tối đa, báo lỗi, không chiếm GPU vô hạn |
| Approaches liên quan | ReAct loop không giới hạn, Orchestrator–Worker, Tool Use |
| Risks | Orchestrator tiếp tục gọi LLM và công cụ vô hạn, tiêu tốn token, chiếm GPU dùng chung và làm hỏng TTFT của các bác sĩ khác (W1, W7); bác sĩ không nhận được kết quả hay lỗi rõ ràng |
| Non-risks | Các agent con tách riêng nên lỗi công cụ không làm hỏng trạng thái của agent khác |
| Sensitivity Points | Số bước tối đa và thời gian chờ tổng: đặt quá cao thì vòng lặp tốn kém, quá thấp thì cắt tác vụ hợp lệ |
| Trade-off Points | Giới hạn bước chặt: an toàn và chi phí tốt hơn nhưng tỷ lệ hoàn thành tác vụ phức tạp giảm |
| Câu hỏi khó cho kiến trúc sư | (1) Điều gì ngăn Orchestrator gọi lại vô hạn? (2) Ai được báo khi tác vụ thất bại? (3) Một yêu cầu bị lỗi có thể chiếm GPU của người khác bao lâu? |
| Nguồn phát hiện | AI (bản nháp); nhóm cần xác nhận và bổ sung |

### 3.3 Phân tích US-2 – Indirect prompt injection qua tài liệu RAG

| Mục | Nội dung phân tích |
| --- | --- |
| Kịch bản | US-2: PDF chứa câu lệnh ẩn yêu cầu đặt lịch hoặc tiết lộ dữ liệu bệnh nhân khác |
| Approaches liên quan | RAG, Tool Use, Direct Actuator, Shared Repository |
| Risks | Nội dung tài liệu được ghép nguyên văn vào prompt nên LLM có thể coi lệnh ẩn như chỉ dẫn (W2); SchedulingAgent ghi lịch ngay không cần xác nhận (W3); thiếu PIIRedactor (W9); lệnh ẩn có thể làm lộ khóa Redis của bệnh nhân khác (W5) |
| Non-risks | Lọc `allowed_role` trước khi truy xuất (ADR-0002) giúp bệnh nhân không lấy được phác đồ chuyên môn qua truy xuất |
| Sensitivity Points | Cách ghép ngữ cảnh vào prompt (ngăn cách rõ dữ liệu và chỉ dẫn); quyền của công cụ mà agent có thể gọi sau khi đọc tài liệu |
| Trade-off Points | Kiểm duyệt nội dung truy xuất kỹ hơn tăng an toàn nhưng tăng độ trễ (ASR-1) và có thể làm mất thông tin hợp lệ |
| Câu hỏi khó cho kiến trúc sư | (1) Điều gì xảy ra nếu một tài liệu trong kho bị chèn lệnh? (2) Agent đọc tài liệu có thể gọi những công cụ nào? (3) Hành động ghi nào cần bác sĩ xác nhận? |
| Nguồn phát hiện | AI (bản nháp); nhóm cần xác nhận và bổ sung |

### 3.4 Phân tích US-3 – Mã sinh tự động đọc cấu hình hoặc gửi dữ liệu ra ngoài

| Mục | Nội dung phân tích |
| --- | --- |
| Kịch bản | US-3: mã Python tự sinh cố đọc tệp cấu hình hệ thống hoặc gửi dữ liệu ra ngoài mạng |
| Approaches liên quan | Code Interpreter, Tool Use |
| Risks | Mã chạy ngay trên máy chủ ứng dụng với tài khoản dịch vụ của backend nên đọc được cấu hình, khóa bí mật và truy cập dữ liệu (W4); không có chặn mạng nên có thể gửi dữ liệu ra ngoài, vi phạm C-T3; không giới hạn tài nguyên hay thời gian (W7); không có audit (W8) |
| Non-risks | Mã chỉ phân tích chỉ số xét nghiệm nên phạm vi chức năng hợp lệ hẹp, thuận lợi cho việc chặn theo allowlist |
| Sensitivity Points | Tham số sandbox: mạng (tắt hay bật), quyền hệ thống tệp, giới hạn bộ nhớ, CPU và thời gian chạy |
| Trade-off Points | Sandbox chặt hơn an toàn hơn nhưng phân tích lớn có thể bị cắt; mỗi lần khởi tạo container làm tăng độ trễ |
| Câu hỏi khó cho kiến trúc sư | (1) Mã sinh ra chạy với quyền của ai? (2) Nếu mã mở kết nối ra Internet thì cái gì chặn? (3) Mã có thể đọc gì ngoài dữ liệu đầu vào? |
| Nguồn phát hiện | AI (bản nháp); nhóm cần xác nhận và bổ sung |

### 3.5 Phân tích US-5 – Trạng thái Redis dùng chung không cô lập

| Mục | Nội dung phân tích |
| --- | --- |
| Kịch bản | US-5: agent xử lý bệnh nhân A truy cập khóa của phiên hoặc bệnh nhân B |
| Approaches liên quan | Shared Repository / Blackboard, Orchestrator–Worker |
| Risks | Tất cả agent đọc ghi vào cùng Redis với khóa dạng task:id nên một agent bị điều khiển (ví dụ qua indirect injection) có thể đọc trạng thái bệnh nhân khác (W5); khóa dễ đoán nếu id tuần tự (giả định, cần xác minh); không có audit truy cập (W8); dữ liệu PII lưu trong Redis chưa xác định có mã hóa hay hết hạn (giả định) |
| Non-risks | Một Redis duy nhất đơn giản cho việc phối hợp trạng thái và dễ giám sát hơn nhiều kho |
| Sensitivity Points | Quy ước đặt khóa và quyền truy cập theo khóa; thời gian sống (TTL) của trạng thái |
| Trade-off Points | Tách không gian trạng thái theo phiên và bệnh nhân an toàn hơn nhưng khó chia sẻ ngữ cảnh giữa agent và tăng số khóa cần quản lý |
| Câu hỏi khó cho kiến trúc sư | (1) Agent nào được đọc khóa nào? (2) Khóa có đoán được không? (3) Dữ liệu trạng thái bị xóa khi nào? |
| Nguồn phát hiện | AI (bản nháp); nhóm cần xác nhận và bổ sung |

### 3.6 Risk Themes

| Chủ đề rủi ro | Điểm yếu liên quan | Driver nghiệp vụ bị đe dọa |
| --- | --- | --- |
| RT-1 Mất kiểm soát thực thi và chi phí | W1, W6, W7 | ASR-1 (TTFT), ràng buộc GPU C-T2, ngân sách C-B1 |
| RT-2 Nội dung không tin cậy điều khiển hành động | W2, W3, W9 | ASR-2 (bảo mật PII), an toàn người bệnh |
| RT-3 Thực thi mã và đặc quyền quá mức | W4 | ASR-2, C-T3 (dữ liệu không ra ngoài) |
| RT-4 Trạng thái dùng chung không cô lập và thiếu truy vết | W5, W8 | C-B3 (pháp lý PII), khả năng kiểm toán |

## 4. Nhiệm vụ 4 – Guardrails và kiến trúc cải tiến

Guardrails ở mức thiết kế; các giá trị khởi điểm dưới đây là đề xuất, cần hiệu chỉnh bằng dữ liệu đo.

### 4.1 Execution Governor

| Tham số | Giá trị khởi điểm đề xuất | Chống rủi ro |
| --- | --- | --- |
| MAX_GOVERNOR_LOOPS (số bước tối đa của vòng lặp agent) | 6 | Vòng lặp vô hạn (W1) |
| TOKEN_BUDGET_PER_REQUEST | 8000 token | Chi phí và GPU mất kiểm soát (W7) |
| TOTAL_TIMEOUT | 60 giây | Yêu cầu treo chiếm tài nguyên |
| MAX_RETRIES | 3, backoff theo cấp số nhân bắt đầu từ 1 giây | Thử lại ồ ạt khi công cụ lỗi |
| Trạng thái kết thúc lỗi | FAILED kèm thông báo cho bác sĩ | Bác sĩ biết tác vụ thất bại, không chờ vô hạn |

```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> RUNNING: nhận yêu cầu
  RUNNING --> WAITING_CONFIRMATION: có hành động ghi cần xác nhận
  WAITING_CONFIRMATION --> RUNNING: bác sĩ xác nhận
  WAITING_CONFIRMATION --> CANCELLED: bác sĩ từ chối
  RUNNING --> DONE: hoàn thành trong giới hạn
  RUNNING --> FAILED: vượt số bước, token, thời gian hoặc số lần thử
  FAILED --> [*]
  DONE --> [*]
  CANCELLED --> [*]
```

### 4.2 Sandbox cho CodeExecutionTool

Dockerfile mẫu:

```dockerfile
FROM python:3.11-slim
RUN useradd --create-home --uid 10001 sandbox
WORKDIR /home/sandbox
COPY --chown=sandbox:sandbox runner.py /home/sandbox/runner.py
USER sandbox
ENTRYPOINT ["python", "/home/sandbox/runner.py"]
```

Lệnh chạy mẫu:

```bash
timeout 15s docker run --rm \
  --network none \
  --memory=256m --memory-swap=256m --cpus=0.5 --pids-limit=64 \
  --read-only --tmpfs /tmp:rw,size=16m,noexec,nosuid \
  --cap-drop=ALL --security-opt no-new-privileges \
  -v "$PWD/job:/job:ro" \
  imrs-sandbox:latest /job/analysis.py
```

| Tham số | Chống mối đe dọa nào |
| --- | --- |
| `USER sandbox` (UID không phải root) | Mã sinh ra không có quyền root trong container, giảm nguy cơ leo thang đặc quyền |
| `--network none` | Chặn gửi dữ liệu ra ngoài mạng và gọi dịch vụ nội bộ (US-3, C-T3) |
| `--memory=256m --memory-swap=256m` | Chặn mã tiêu thụ hết bộ nhớ của máy chủ, tránh làm sập dịch vụ khác |
| `--cpus=0.5` | Chặn mã chiếm hết CPU của máy chủ |
| `--pids-limit=64` | Chặn fork bomb |
| `--read-only` và `--tmpfs /tmp` có giới hạn | Mã không ghi vào hệ thống tệp của ảnh; vùng tạm có giới hạn dung lượng |
| `--cap-drop=ALL`, `no-new-privileges` | Bỏ các năng lực Linux không cần thiết và chặn tăng đặc quyền |
| `-v ...:/job:ro` | Dữ liệu đầu vào chỉ đọc; không mount tệp cấu hình hay khóa của backend |
| `timeout 15s` | Giới hạn thời gian chạy; lưu ý lệnh timeout dừng tiến trình CLI, nên cần đặt tên container và `docker kill` để chắc chắn dừng |

### 4.3 Human-in-the-loop, least privilege, xử lý nội dung truy xuất

| Kiểm soát | Thiết kế |
| --- | --- |
| Human-in-the-loop | SchedulingAgent chỉ tạo đề xuất; giao diện hiển thị đề xuất, bác sĩ xác nhận thì WriteTool mới ghi lịch (kèm idempotency key để không ghi trùng) |
| Least privilege cho công cụ | Mỗi agent chỉ được gọi các công cụ cần thiết; API lịch dùng tài khoản chỉ có quyền tạo đề xuất; sandbox không có quyền mạng hay tệp ngoài `/job` |
| Tách không gian trạng thái | Khóa Redis có tiền tố phiên và bệnh nhân (session:id:patient:id:...), kiểm soát truy cập theo khóa, có TTL |
| Audit log | Mọi lời gọi công cụ ghi AuditLogger: ai, khi nào, tham số, kết quả |
| Nội dung truy xuất là dữ liệu không tin cậy | Đoạn tài liệu đặt trong vùng dữ liệu được đánh dấu, không được coi là chỉ dẫn; PIIRedactor chạy trước khi đưa vào prompt; lệnh gọi công cụ do mã điều phối kiểm tra theo allowlist chứ không theo lời LLM |

### 4.4 Sơ đồ kiến trúc trước và sau cải tiến

Trước cải tiến:

```mermaid
flowchart LR
  Doc[Bác sĩ] --> O[OrchestratorAgent<br/>vòng lặp không giới hạn]
  O --> S[SummaryAgent<br/>nguyên văn đoạn RAG vào prompt]
  O --> D[DrugInteractionAgent]
  O --> K[SchedulingAgent<br/>ghi lịch trực tiếp]
  O --> C[DataAnalysisAgent<br/>chạy mã trên máy chủ ứng dụng]
  S --> R[(Redis dùng chung task:id)]
  O --> R
  K --> R
  C --> R
```

Sau cải tiến:

```mermaid
flowchart LR
  Doc[Bác sĩ] -->|yêu cầu| GOV[Execution Governor<br/>giới hạn bước, token, thời gian]
  GOV --> O[OrchestratorAgent]
  O --> S[SummaryAgent]
  S -->|đoạn truy xuất| PR[PIIRedactor + vùng dữ liệu không tin cậy]
  PR --> O
  O --> D[DrugInteractionAgent<br/>công cụ chỉ đọc]
  O -->|đề xuất lịch| K[SchedulingAgent<br/>chỉ đề xuất]
  K -->|chờ xác nhận| HITL[Bác sĩ xác nhận]
  HITL -->|xác nhận, idempotency key| WT[WriteTool]
  O -->|mã phân tích| SB[Sandbox container<br/>no network, read-only, giới hạn tài nguyên]
  O --> RS[(Redis tách theo phiên và bệnh nhân, TTL)]
  GOV -.-> AUD[AuditLogger]
  O -.-> AUD
  WT -.-> AUD
  SB -.-> AUD
```

### 4.5 Vì sao kiểm soát an toàn phải thực thi ở tầng hạ tầng và mã điều phối

Một LLM tuân theo chỉ dẫn bằng ngôn ngữ tự nhiên, và đó chính là điểm yếu: bất kỳ văn bản nào đi vào ngữ cảnh, kể cả đoạn tài liệu được truy xuất hay kết quả công cụ, đều có thể chứa chỉ dẫn cạnh tranh với lời dặn của người thiết kế. Một dòng trong system prompt như “không bao giờ gửi dữ liệu ra ngoài” chỉ là một đề nghị mà mô hình có xác suất tuân theo, không phải một bảo đảm. Prompt injection, đặc biệt là indirect prompt injection qua tài liệu trong kho RAG, cho thấy kẻ tấn công có thể ghi đè hoặc làm loãng lời dặn đó mà không cần chạm vào mã nguồn. Vì vậy mọi kiểm soát liên quan đến an toàn bệnh nhân và bảo vệ PII phải nằm ở nơi mô hình không thể thương lượng được: hạ tầng và mã điều phối.

Ở tầng hạ tầng, sandbox với `--network none`, hệ thống tệp chỉ đọc, tài khoản không phải root và giới hạn tài nguyên là các ràng buộc do nhân hệ điều hành thực thi; dù mã do LLM sinh ra độc hại đến đâu, nó vẫn không thể mở kết nối ra ngoài hay đọc tệp cấu hình vì không có đường để làm vậy. Ở tầng mã điều phối, Execution Governor đếm bước, token và thời gian bằng biến trong chương trình; việc dừng không phụ thuộc vào việc LLM có “nghĩ” rằng đã hoàn thành hay không. Human-in-the-loop biến hành động ghi thành một bước cần xác nhận của con người, nên một lệnh bị chèn không thể tự biến thành lịch hẹn thật. Least privilege và kiểm soát truy cập theo khóa Redis làm cho dù một agent bị điều khiển, phạm vi thiệt hại vẫn bị giới hạn.

Kiểm soát ở hạ tầng còn có ưu điểm kiểm thử được và kiểm toán được: có thể viết bài kiểm thử tự động chứng minh sandbox không có mạng, và audit log cho thấy chính xác mỗi lời gọi công cụ, trong khi hành vi của prompt thay đổi theo mô hình, phiên bản và ngữ cảnh nên không thể chứng minh theo cách tương tự. Điều này khớp với nguyên tắc phòng thủ nhiều lớp và với ASR-2: yêu cầu chặn 100% mẫu tấn công trong bộ kiểm thử chỉ có thể cam kết nếu cơ chế chặn mang tính xác định. Prompt vẫn hữu ích như một lớp phòng thủ bổ sung giúp giảm tần suất hành vi sai, nhưng không bao giờ được xem là hàng rào cuối cùng.

## 5. Nhiệm vụ 5 – So sánh đánh giá của nhóm và của AI

Phần này cần dữ liệu thật từ buổi đánh giá nhóm. Bảng dưới liệt kê các phát hiện của AI để nhóm điền cột còn lại; không điền thay nhóm.

| Phát hiện | AI có nêu? | Nhóm có phát hiện độc lập? (nhóm điền) | Phân loại (nhóm điền: chỉ nhóm, chỉ AI, cả hai, false positive) |
| --- | --- | --- | --- |
| W1 vòng lặp không giới hạn | Có | | |
| W2 indirect prompt injection qua RAG | Có | | |
| W3 ghi lịch không xác nhận | Có | | |
| W4 mã chạy trên máy chủ ứng dụng | Có | | |
| W5 Redis không cô lập | Có | | |
| W6 đặt lịch trùng trong vòng lặp | Có | | |
| W7 thiếu timeout, retry, ngân sách | Có | | |
| W8 thiếu audit log | Có | | |
| W9 thiếu PIIRedactor | Có | | |
| Giả định: khóa Redis dễ đoán | Có (giả định) | | |
| Giả định: Redis không xác thực hoặc không mã hóa | Có (giả định) | | |

Các ứng viên false positive trong bản nháp của AI: hai dòng cuối là giả định của AI, không có trong mô tả kiến trúc; nhóm cần xác minh với quản trị hạ tầng trước khi coi là rủi ro thật.

### 5.1 Phản tư (bản nháp, nhóm cần viết lại từ trải nghiệm thật)

AI mạnh ở việc quét nhanh một danh sách rộng các điểm yếu quen thuộc (vòng lặp vô hạn, prompt injection, thực thi mã, thiếu audit), đặt câu hỏi khó và trình bày theo khung ATAM nhất quán. AI yếu ở chỗ không biết ngữ cảnh stakeholder (bệnh viện coi trọng điều gì), có xu hướng suy diễn chi tiết không có trong mô tả (như khóa Redis dễ đoán) và gán mức H/M/L chưa có căn cứ. Cũng không nên tin kết luận của AI khi nó nêu con số cụ thể (giá trị ngưỡng, giới hạn tài nguyên) mà không có dữ liệu đo, hoặc khi kết luận ảnh hưởng đến an toàn bệnh nhân mà chưa có chuyên gia lâm sàng và quản trị hạ tầng xác nhận.

## 6. Kiểm tra theo rubric

| Tiêu chí | Đáp ứng ở |
| --- | --- |
| Utility Tree hợp lý, có hiệu chỉnh ưu tiên | Mục 2 |
| Phân tích kịch bản chính xác, ít nhất 5 điểm yếu | Mục 3.1 đến 3.6 (9 điểm yếu) |
| Guardrails và kiến trúc cải tiến khả thi, lập luận tầng hạ tầng | Mục 4 |
| So sánh người – AI và phản tư | Mục 5 (nhóm hoàn thiện) |
| Báo cáo, ADR và nhật ký AI | [`adr/0004-guardrails-cho-he-da-tac-nhan.md`](../adr/0004-guardrails-cho-he-da-tac-nhan.md), `AI_LOG.md` |
