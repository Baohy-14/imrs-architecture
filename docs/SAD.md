# Hồ sơ kiến trúc phần mềm (SAD) – Intelligent Medical Record System (IMRS)

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Tài liệu theo khuôn mẫu arc42, tích hợp sản phẩm Lab 1–6. Mỗi con số trong tài liệu có gắn nhãn nguồn dạng [Lab n]. Chỗ còn thiếu thông tin được đánh dấu [CẦN BỔ SUNG: ...] thay vì suy đoán.

## Tóm tắt điều hành

Dành cho Ban giám đốc bệnh viện.

**Hệ thống làm gì.** IMRS giúp bác sĩ tìm nhanh phác đồ điều trị bằng cách đặt câu hỏi như đang trò chuyện, nhận về câu trả lời kèm nguồn tài liệu để kiểm tra lại, và tự động đọc ra các thông tin quan trọng từ bệnh án dạng tệp tải lên. Nhờ vậy bác sĩ tốn ít thời gian tra cứu hơn.

**Lợi ích chính.** Bác sĩ nhận câu trả lời nhanh ngay cả vào giờ đông người dùng nhất; mỗi người chỉ thấy tài liệu phù hợp với vai trò của mình; hệ thống vẫn hoạt động ở chế độ dự phòng khi dịch vụ AI chính gặp sự cố.

**Dữ liệu bệnh nhân được bảo vệ ra sao.** Toàn bộ hệ thống, kể cả phần trí tuệ nhân tạo, chạy ngay trong mạng nội bộ của bệnh viện; không có dữ liệu bệnh án nào được gửi ra Internet, đúng với quy định về an toàn dữ liệu y tế. Mọi truy vấn được ghi lại để kiểm tra khi cần, và các hành động quan trọng như đặt lịch luôn do bác sĩ xác nhận.

**Rủi ro chính cần lưu ý.** Chỉ có một máy chủ đồ họa (GPU) dùng chung cho nhiều tính năng AI nên cần theo dõi tải; chế độ dự phòng cho chất lượng câu trả lời thấp hơn; các tính năng AI tự động hóa nhiều bước cần được giới hạn chặt để tránh sai sót hoặc chi phí phát sinh. Các con số hiệu năng hiện là ước lượng, cần đo thực tế trước khi nghiệm thu [Lab 5].

**Chi phí và tiến độ so với ràng buộc.** Dự án có ngân sách tối đa 15.000 USD và thời hạn 4 tháng để hoàn thành và kiểm thử lâm sàng [Lab 1]. Thiết kế ưu tiên phần mềm mã nguồn mở và tận dụng máy chủ có sẵn nên không phát sinh phí thuê dịch vụ đám mây [Lab 1, ADR-0001]. Dự toán chi tiết và kế hoạch theo tuần chưa có trong hồ sơ này [CẦN BỔ SUNG: dự toán và kế hoạch tiến độ].

### Tóm tắt cho đối tượng kỹ thuật và so sánh văn phong

**Phiên bản dành cho đội ngũ kỹ thuật (Tech Lead / Kỹ sư hệ thống).** IMRS triển khai on-premise trên cụm máy chủ nội bộ có 1 GPU NVIDIA RTX 4090 (24 GB VRAM) nhằm tuân thủ ràng buộc PII (`C-T3`, `C-B3`). Kiến trúc Backend tuân theo mô hình phân lớp một chiều (MVC ánh xạ vào Presentation / Application / Business Logic / Persistence / Database), tích hợp RabbitMQ cho luồng Whisper STT bất đồng bộ (Lab 3), Qdrant self-hosted với cơ chế lọc `allowed_role` dạng pre-filter phía máy chủ cho phân hệ RAG 5.000 PDF (ADR-0001, ADR-0002), và LLM Serving Gateway áp dụng Dynamic Batching (`BATCH_SIZE = 4`, `MAX_WAIT_TIME = 50 ms`, ADR-0003) cùng Circuit Breaker chuyển sang mô hình dự phòng chạy CPU (ADR-0005). Phân hệ đa tác nhân CAAN được bảo vệ ở tầng hạ tầng bằng Execution Governor, Docker sandbox không mạng, Human-in-the-loop và least privilege (ADR-0004).

**So sánh cách điều chỉnh văn phong giữa hai đối tượng:**

| Tiêu chí | Bản cho Ban giám đốc bệnh viện | Bản cho đối tượng kỹ thuật |
| --- | --- | --- |
| **Thuật ngữ** | Tránh hoàn toàn thuật ngữ chuyên sâu (nói "máy chủ đồ họa", "chế độ dự phòng", "đặt lịch luôn do bác sĩ xác nhận"). | Dùng chính xác tên thành phần, giao thức, thông số (`RTX 4090`, `Qdrant`, `pre-filter`, `Dynamic Batching`, `BATCH_SIZE = 4`, `Circuit Breaker`). |
| **Trọng tâm nội dung** | Nhấn mạnh giá trị nghiệp vụ (bác sĩ tra cứu nhanh), an toàn pháp lý (dữ liệu ở lại bệnh viện), rủi ro đầu tư, chi phí (15.000 USD) và tiến độ (4 tháng). | Nhấn mạnh quyết định kiến trúc, ranh giới phân lớp, thông số cấu hình, đánh đổi hiệu năng – độ trễ và cơ chế bảo vệ ở tầng hạ tầng. |
| **Cách diễn đạt** | Câu ngắn, tách đoạn theo câu hỏi quản trị ("Hệ thống làm gì", "Lợi ích chính", "Rủi ro chính"). | Câu súc tích, gắn mã truy vết (`C-T3`, `ADR-0001`–`0005`, `Lab 1–6`) để kỹ sư đối chiếu trực tiếp. |

## 1. Introduction and Goals

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

IMRS cho phép bác sĩ tải bệnh án không cấu trúc (PDF, ảnh đơn thuốc), tự động trích xuất thực thể y khoa (NER) và tra cứu phác đồ bằng chat tích hợp AI [Lab 1]. Phân hệ Trợ lý tra cứu phác đồ dùng RAG trên kho khoảng 5.000 PDF nội bộ [Lab 4]; phân hệ Trợ lý hành chính lâm sàng đa tác nhân (CAAN) tổng hợp, kiểm tra tương tác thuốc và đề xuất lịch tái khám [Lab 6].

Ba mục tiêu chất lượng quan trọng nhất (ASR) [Lab 1]:

| Mã | Thuộc tính | Mục tiêu đo được |
| --- | --- | --- |
| ASR-1 | Performance | Với 100 kết nối đồng thời, TTFT p95 ≤ 1,5 giây |
| ASR-2 | Security | Chặn 100% mẫu tấn công trong bộ kiểm thử 50 mẫu; 0 bản ghi bệnh nhân khác bị lộ |
| ASR-3 | Availability | Khi LLM chính mất kết nối, chuyển sang mô hình dự phòng trong vòng 5 giây, ứng dụng chính không sập |

## 2. Constraints

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

| Mã | Ràng buộc | Loại | Nguồn |
| --- | --- | --- | --- |
| C-T1 | Chạy trên cụm máy chủ nội bộ của bệnh viện | Kỹ thuật | Lab 1 |
| C-T2 | 1 GPU NVIDIA RTX 4090, 24 GB VRAM | Kỹ thuật | Lab 1 |
| C-T3 | Dữ liệu bệnh nhân không ra ngoài mạng Internet của bệnh viện | Kỹ thuật (do pháp lý) | Lab 1 |
| C-B1 | Ngân sách tối đa 15.000 USD | Kinh doanh | Lab 1 |
| C-B2 | 4 tháng để hoàn thành và kiểm thử lâm sàng | Kinh doanh | Lab 1 |
| C-B3 | Tuân thủ luật an toàn dữ liệu y tế quốc gia (PII) | Kinh doanh (pháp lý) | Lab 1 |

## 3. Context and Scope

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

IMRS là một hệ thống nằm trong mạng nội bộ bệnh viện, tương tác với bác sĩ, bệnh nhân (xem tài liệu hướng dẫn) và hệ thống HIS có sẵn của bệnh viện [Lab 5, C4 Level 1]. Mã C4-PlantUML của Level 1 nằm ở `lab5/LAB5_C4_SERVING.md`.

```mermaid
flowchart LR
  Doc[Bác sĩ] -->|HTTPS| IMRS[IMRS]
  Pat[Bệnh nhân] -->|HTTPS, tài liệu hướng dẫn| IMRS
  IMRS -->|HTTP/REST qua adapter| HIS[HIS bệnh viện]
```

Ngoài phạm vi: huấn luyện mô hình, dịch vụ AI đám mây, tích hợp ngoài mạng bệnh viện.

## 4. Solution Strategy

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

| Quyết định then chốt | Tóm tắt | Nguồn |
| --- | --- | --- |
| Kiến trúc phân lớp nghiêm ngặt, MVC ánh xạ vào lớp | Phụ thuộc một chiều từ trên xuống, giảm ảnh hưởng của thay đổi | Lab 2 |
| Xử lý âm thanh bất đồng bộ qua hàng đợi | Tách tải tệp khỏi suy luận STT, bảo vệ độ trễ của chat | Lab 3 |
| Qdrant tự triển khai nội bộ | Dữ liệu ở lại mạng nội bộ, lọc ngay trong truy vấn | ADR-0001 |
| Pre-filter theo allowed_role, vai trò suy ra phía máy chủ | Tài liệu không được phép không vào danh sách ứng viên | ADR-0002 |
| Dynamic batching, lô tối đa 4, MAX_WAIT_TIME 50 ms | Đủ thông lượng cho 100 bác sĩ, độ trễ dưới ngưỡng TTFT | ADR-0003 |
| Guardrails ở tầng hạ tầng cho CAAN | Governor, sandbox, xác nhận của bác sĩ, least privilege | ADR-0004 |
| Circuit breaker và mô hình dự phòng chạy CPU nội bộ | Duy trì dịch vụ khi LLM chính hỏng | ADR-0005 |

## 5. Building Block View

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

Cấp 1 (container) xem sơ đồ C4 Level 2 và mô tả ở `lab5/LAB5_C4_SERVING.md` và tài liệu Lab 2. Cấp 2 là phân lớp bên trong IMRS Backend [Lab 2, Lab 4]:

```mermaid
flowchart TB
  subgraph L1["Presentation Layer"]
    WebUI[WebUIController]
    Speech[SpeechInterface]
  end
  subgraph L2["Application Layer"]
    QO[QueryOrchestrator]
    AP[AccessPolicy]
  end
  subgraph L3["Business Logic Layer"]
    RP[RecordParser]
    PII[PIIRedactor]
    RS[RetrievalService]
    ES[EmbeddingService]
    PB[PromptBuilder]
  end
  subgraph L4["Persistence Layer"]
    RDB[RelationalDBConnector]
    VDB[VectorDBConnector]
  end
  subgraph L5["Database Layer"]
    PG[(PostgreSQL)]
    QD[(Qdrant)]
  end
  LGW[LLM Serving Gateway]
  WebUI -->|HTTP/REST| QO
  Speech -->|audio, text| QO
  QO -->|parse| RP
  QO -->|redact| PII
  QO -->|retrieve| RS
  QO -->|embed| ES
  QO -->|build prompt| PB
  QO -->|HTTP/REST, streaming| LGW
  RP -->|save, load| RDB
  RS -->|top-k, filter| VDB
  RDB -->|SQL| PG
  VDB -->|gRPC, HTTP| QD
```

Thành phần cấp 3 của LLM Serving Gateway (RequestRouter, RateLimiter, ResponseCache, BatchScheduler, CircuitBreaker, MetricsExporter) nằm ở C4 Level 3 trong `lab5/LAB5_C4_SERVING.md`. Class diagram của RecordParser nằm trong tài liệu Lab 2. EmbeddingService và PromptBuilder được thêm ở Lab 4 và thuộc Business Logic Layer.

## 6. Runtime View

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

### 6.1 Truy vấn phác đồ có lọc quyền và trích dẫn [Lab 4]

```mermaid
sequenceDiagram
  actor Doc as Bác sĩ
  participant UI as WebUIController
  participant QO as QueryOrchestrator
  participant AP as AccessPolicy
  participant ES as EmbeddingService
  participant RS as RetrievalService
  participant VC as VectorDBConnector
  participant PR as PIIRedactor
  participant LLM as LLM nội bộ
  participant AL as AuditLogger

  Doc->>UI: Gửi câu hỏi (HTTPS/REST)
  UI->>QO: ask(question, token)
  QO->>AP: resolveRole(token)
  AP-->>QO: allowed_role (từ phía máy chủ)
  QO->>ES: embed(question)
  ES-->>QO: vector câu hỏi
  QO->>RS: retrieve(vector, allowed_role, k)
  RS->>VC: search(vector, filter allowed_role, k)
  VC-->>RS: các đoạn tài liệu
  alt Không tìm thấy tài liệu phù hợp
    RS-->>QO: danh sách rỗng
    QO-->>UI: Thông báo không tìm thấy tài liệu phù hợp
    QO->>AL: log(no_result)
  else Tìm thấy tài liệu
    RS-->>QO: các đoạn kèm nguồn
    QO->>PR: redact(các đoạn)
    PR-->>QO: ngữ cảnh đã ẩn danh
    QO->>LLM: generate(prompt)
    LLM-->>QO: stream token + trích dẫn
    QO-->>UI: stream câu trả lời có trích dẫn
    QO->>AL: log(answered, nguồn đã dùng)
  end
  UI-->>Doc: Hiển thị câu trả lời
```

### 6.2 Kịch bản lỗi LLM chính và mô hình dự phòng [Lab 5]

```mermaid
sequenceDiagram
  actor Doc as Bác sĩ
  participant BE as IMRS Backend
  participant RT as RequestRouter
  participant CB as CircuitBreaker
  participant PL as Primary LLM Worker
  participant FB as Fallback LLM Worker

  Note over CB: Trạng thái Closed
  Doc->>BE: Hỏi phác đồ
  BE->>RT: infer(prompt)
  RT->>CB: route(request)
  loop Quá thời gian chờ nhiều lần liên tiếp
    CB->>PL: generate(prompt)
    PL--xCB: timeout
  end
  Note over CB: Chuyển sang Open
  CB->>FB: generate(prompt)
  FB-->>CB: câu trả lời mô hình dự phòng
  CB-->>RT: kết quả + cờ degraded
  RT-->>BE: kết quả + cờ degraded
  BE-->>Doc: Câu trả lời kèm thông báo đang ở chế độ suy giảm

  Note over CB: Sau thời gian chờ, chuyển sang Half-Open
  Doc->>BE: Câu hỏi tiếp theo
  BE->>RT: infer(prompt)
  RT->>CB: route(request)
  CB->>PL: thử lại (probe)
  alt Mô hình chính phục hồi
    PL-->>CB: câu trả lời
    Note over CB: Chuyển về Closed
    CB-->>BE: kết quả bình thường
  else Vẫn lỗi
    PL--xCB: timeout
    Note over CB: Quay lại Open
    CB->>FB: generate(prompt)
    FB-->>CB: câu trả lời mô hình dự phòng
    CB-->>BE: kết quả + cờ degraded
  end
```

### 6.3 Xử lý âm thanh bất đồng bộ [Lab 3]

Sơ đồ tuần tự PlantUML và sơ đồ C&C nằm ở `lab3/LAB3_DYNAMIC.md`: Webclient gửi tệp, APIGateway trả `202 Accepted` ngay sau khi publish sự kiện lên RabbitMQ, TranscriptionWorker xử lý ngầm và lưu kết quả vào PostgreSQL.

## 7. Deployment View

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

```mermaid
flowchart TB
  NET((Internet))
  subgraph HOSP["Mạng nội bộ bệnh viện"]
    PC["Máy trạm bác sĩ<br/>Trình duyệt"]
    subgraph APPN["Nút máy chủ ứng dụng"]
      GW["API Gateway"]
      BE["IMRS Backend"]
      LGW["LLM Serving Gateway"]
      MQ["RabbitMQ"]
      RD["Redis"]
      FB["Fallback LLM Worker<br/>CPU"]
    end
    subgraph GPUN["Nút máy chủ GPU RTX 4090 24 GB"]
      PL["Primary LLM Worker"]
      EMB["EmbeddingService"]
      STT["TranscriptionWorker Whisper"]
    end
    subgraph DBN["Nút cơ sở dữ liệu"]
      PG[("PostgreSQL")]
      QD[("Qdrant")]
    end
  end
  PC -->|HTTPS/REST| GW
  GW -->|HTTP/REST| BE
  GW -->|AMQP| MQ
  MQ -->|AMQP| STT
  BE -->|HTTP/REST, streaming| LGW
  LGW -->|Redis protocol| RD
  LGW -->|HTTP/gRPC| PL
  LGW -->|HTTP| FB
  BE -->|SQL| PG
  BE -->|gRPC/HTTP| QD
  BE -->|gRPC/HTTP| EMB
  HOSP -.->|BỊ CHẶN: không có kết nối dữ liệu y tế ra ngoài| NET
```

Triển khai thỏa ràng buộc C-T3 và C-B3: mọi nút nằm trong mạng nội bộ, mô hình LLM, embedding, Whisper, Qdrant và mô hình dự phòng đều chạy tại chỗ, và kết nối ra ngoài bị chặn bằng quy tắc tường lửa [Lab 5].

## 8. Crosscutting Concepts

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

### 8.1 Bảo mật và PII

- Dữ liệu y tế chỉ nằm trong mạng nội bộ [Lab 1, Lab 5].
- Vai trò người dùng được suy ra phía máy chủ từ danh tính đã xác thực (AccessPolicy), không lấy từ giá trị client khai báo; bộ lọc allowed_role áp dụng trong truy vấn vector [ADR-0002].
- PIIRedactor chạy trước khi đưa ngữ cảnh sang LLM [Lab 4].
- Mọi lần truy xuất và lời gọi công cụ được ghi bởi AuditLogger; truy vấn đáng ngờ có security_flag trong AILog [Lab 2, Lab 6].

### 8.2 Guardrails cho hệ đa tác nhân [Lab 6, ADR-0004]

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

Các kiểm soát được thực thi ở tầng hạ tầng và mã điều phối, không dựa vào lời dặn trong prompt: Execution Governor giới hạn số bước (MAX_GOVERNOR_LOOPS), token, thời gian và số lần thử; CodeExecutionTool chạy trong container không mạng, hệ thống tệp chỉ đọc, giới hạn tài nguyên; hành động ghi cần bác sĩ xác nhận; trạng thái Redis tách theo phiên và bệnh nhân.

### 8.3 LLMOps – vòng đời vận hành thành phần AI

Vòng đời bao phủ mô hình LLM, mô hình embedding, prompt và chỉ mục RAG.

```mermaid
flowchart LR
  A[Thay đổi mô hình, prompt hoặc chỉ mục RAG] --> B[Đăng ký phiên bản<br/>Model và Prompt Registry]
  B --> C[Đánh giá offline<br/>bộ câu hỏi chuẩn golden set]
  C -->|Đạt ngưỡng| AP[Người phê duyệt<br/>kiến trúc sư và đại diện lâm sàng]
  C -->|Không đạt| A
  AP -->|Phê duyệt| D[Triển khai dần canary]
  AP -->|Từ chối| A
  D --> E[Giám sát runtime<br/>latency, tỷ lệ fallback, phản hồi bác sĩ]
  E --> F{Phát hiện trôi lệch<br/>hoặc suy giảm chất lượng?}
  F -->|Có| A
  F -->|Không| E
  D -->|Chỉ số xấu| RB[Rollback về phiên bản trước]
  RB --> E
  B -.-> LG[Audit log]
  AP -.-> LG
  RB -.-> LG
  D -.-> LG
```

**Quản lý phiên bản và rollback.** Prompt lưu thành tệp trong thư mục được version bằng Git, gắn thẻ (tag) theo phiên bản; mô hình LLM và embedding được đăng ký trong một registry (ví dụ MLflow Model Registry, không bắt buộc cài ở mức thiết kế) cùng chỉ mục RAG với số phiên bản. Rollback là triển khai lại thẻ phiên bản trước của cả bộ ba (mô hình, prompt, chỉ mục) vì ba thành phần này phụ thuộc lẫn nhau; mọi chuyển phiên bản ghi vào audit log.

**Golden set và tiêu chí cho phép triển khai.** Bộ câu hỏi chuẩn gồm: câu hỏi có đáp án và đoạn trích dẫn đúng đã được chuyên gia lâm sàng xác nhận; câu hỏi nằm ngoài phạm vi kho (hệ thống phải từ chối hoặc nói không tìm thấy); câu hỏi kiểm tra phân quyền (người dùng vai trò bệnh nhân không được nhận nội dung phác đồ chuyên môn); và mẫu tấn công SQL, prompt injection trong bộ 50 mẫu [Lab 1]. Điều kiện triển khai:

| Chỉ số | Ngưỡng | Nguồn |
| --- | --- | --- |
| Mẫu tấn công bị chặn | 100% | ASR-2, Lab 1 |
| Rò rỉ nội dung vượt vai trò | 0 trường hợp | ASR-2, Lab 1 |
| TTFT p95 ở tải thử 100 kết nối | ≤ 1,5 giây | ASR-1, Lab 1 |
| Thời gian chuyển sang mô hình dự phòng | ≤ 5 giây | ASR-3, Lab 1 |
| Tỷ lệ câu trả lời có trích dẫn đúng | [CẦN BỔ SUNG: ngưỡng do chuyên gia lâm sàng quyết định] | Chưa có |
| Tỷ lệ từ chối đúng với câu hỏi ngoài phạm vi | [CẦN BỔ SUNG: ngưỡng do chuyên gia lâm sàng quyết định] | Chưa có |

**Telemetry và ngưỡng cảnh báo.** Các chỉ số giám sát và ngưỡng như sau.

| Chỉ số giám sát | Ngưỡng cảnh báo | Nguồn |
| --- | --- | --- |
| Độ trễ p95 và TTFT | Vượt 1,5 giây | ASR-1, Lab 1 |
| Tỷ lệ fallback | [CẦN BỔ SUNG: ngưỡng sau khi có dữ liệu vận hành] | Chưa có |
| Số bước trung bình của agent | Tiến sát MAX_GOVERNOR_LOOPS | Lab 6, ADR-0004 |
| Tỷ lệ phản hồi tiêu cực của bác sĩ | [CẦN BỔ SUNG: ngưỡng sau giai đoạn thử nghiệm lâm sàng] | Chưa có |
| Truy vấn bị đánh dấu security_flag | Tăng đột biến so với nền | Lab 2 |

**Phát hiện trôi lệch dữ liệu (Data Drift).** So sánh phân phối độ dài câu hỏi hoặc chủ đề câu hỏi giữa giai đoạn tham chiếu và giai đoạn hiện tại bằng kiểm định Kolmogorov–Smirnov hai mẫu; nếu p-value nhỏ hơn mức ý nghĩa đã chọn (ví dụ 0,05 theo quy ước thống kê, không phải số liệu của hệ thống) thì cảnh báo. Hành động khi có trôi lệch: (1) kiểm tra xem kho tài liệu có thay đổi để cập nhật chỉ mục, (2) điều chỉnh prompt, (3) đánh giá lại mô hình bằng golden set đã bổ sung câu hỏi mới. Script minh họa K–S là phần mở rộng tùy chọn chưa thực hiện.

## 9. Architecture Decisions

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

| ADR | Quyết định | Trạng thái |
| --- | --- | --- |
| [ADR-0001](../adr/0001-chon-vector-store.md) | Qdrant tự triển khai nội bộ làm kho vector | Accepted |
| [ADR-0002](../adr/0002-co-che-phan-quyen-truyxuat.md) | Pre-filter theo allowed_role, vai trò suy ra phía máy chủ | Accepted |
| [ADR-0003](../adr/0003-cau-hinh-dynamic-batching.md) | Dynamic batching: lô tối đa 4, MAX_WAIT_TIME 50 ms | Accepted |
| [ADR-0004](../adr/0004-guardrails-cho-he-da-tac-nhan.md) | Guardrails hạ tầng cho CAAN | Accepted |
| [ADR-0005](../adr/0005-circuit-breaker-va-mo-hinh-du-phong.md) | Circuit breaker và mô hình dự phòng CPU nội bộ | Accepted |

## 10. Quality Requirements

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

ASR cốt lõi nằm ở mục 1 [Lab 1]. Utility Tree của CAAN [Lab 6] gồm 10 kịch bản chất lượng; bốn kịch bản (H, H) sau hiệu chỉnh là US-1 (công cụ lỗi liên tục), US-2 (indirect prompt injection), US-3 (mã sinh tự động) và US-5 (trạng thái Redis không cô lập). Chi tiết ở `lab6/LAB6_EVALUATION_REPORT.md`.

### 10.1 Ma trận truy vết ASR, quyết định, thành phần, sơ đồ

| ASR | Quyết định (ADR) | Thành phần | Sơ đồ |
| --- | --- | --- | --- |
| ASR-1 Performance | ADR-0001, ADR-0002, ADR-0003 | RetrievalService, VectorDBConnector, BatchScheduler, ResponseCache, RateLimiter | Mục 5, 6.1, 7; C4 Level 3 (Lab 5) |
| ASR-2 Security | ADR-0002, ADR-0004 | AccessPolicy, PIIRedactor, AuditLogger, Sandbox, Execution Governor | Mục 5, 6.1, 8.2 |
| ASR-3 Availability | ADR-0005 | CircuitBreaker, FallbackWorker (Fallback LLM Worker), RequestRouter | Mục 6.2, 7 |

## 11. Risks and Technical Debt

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

Risk Themes từ đánh giá ATAM rút gọn [Lab 6]:

| Chủ đề | Mô tả | Driver bị đe dọa |
| --- | --- | --- |
| RT-1 | Mất kiểm soát thực thi và chi phí (vòng lặp, thiếu giới hạn) | ASR-1, C-T2, C-B1 |
| RT-2 | Nội dung không tin cậy điều khiển hành động | ASR-2, an toàn người bệnh |
| RT-3 | Thực thi mã và đặc quyền quá mức | ASR-2, C-T3 |
| RT-4 | Trạng thái dùng chung không cô lập, thiếu truy vết | C-B3, khả năng kiểm toán |

Nợ kỹ thuật và việc còn mở:

- Thời gian xử lý lô là giả định minh họa, cần đo lại trên RTX 4090 [Lab 5, ADR-0003].
- Whisper dùng chung GPU với LLM và embedding nhưng chưa được tính vào ước lượng năng lực [CẦN BỔ SUNG: đo VRAM và thời gian GPU của Whisper].
- Số lượng đoạn (chunk) của kho 5.000 PDF chưa xác định [CẦN BỔ SUNG: số chunk sau khi chia đoạn].
- Chất lượng mô hình dự phòng chạy CPU chưa được đánh giá cho nội dung y khoa [ADR-0005].
- Dự toán chi tiết và kế hoạch tiến độ chưa có [CẦN BỔ SUNG: dự toán và kế hoạch].

## 12. Glossary

<!-- SV sửa: ghi lại các câu bạn đã chỉnh trong mục này -->

| Thuật ngữ | Giải thích |
| --- | --- |
| ADR | Architecture Decision Record, bản ghi quyết định kiến trúc |
| ASR | Architecturally Significant Requirement, yêu cầu quan trọng với kiến trúc |
| ATAM | Architecture Tradeoff Analysis Method của CMU SEI |
| C4 | Mô hình sơ đồ kiến trúc: Context, Container, Component, Code |
| CAAN | Clinical Assistant Agent Network, hệ đa tác nhân hỗ trợ hành chính lâm sàng |
| Circuit Breaker | Mẫu thiết kế ngắt mạch ba trạng thái Closed, Open, Half-Open |
| Dynamic Batching | Gom nhiều yêu cầu thành một lô để GPU xử lý cùng lúc |
| Embedding | Vector số biểu diễn ý nghĩa của văn bản |
| Golden set | Bộ câu hỏi chuẩn dùng để đánh giá trước khi triển khai |
| Guardrail | Cơ chế bảo vệ thực thi ở hạ tầng hoặc mã điều phối |
| HIS | Hệ thống thông tin bệnh viện |
| IMRS | Intelligent Medical Record System, Hệ thống Bệnh án Thông minh |
| LLMOps | Vận hành vòng đời các thành phần AI |
| MVC | Model–View–Controller |
| PII | Thông tin định danh cá nhân |
| Pre-filter | Lọc theo metadata ngay trong truy vấn vector |
| RAG | Retrieval-Augmented Generation, sinh câu trả lời có truy xuất tri thức |
| TTFT | Time To First Token, thời gian đến token đầu tiên |
| Utility Tree | Cây chất lượng dùng trong ATAM |
