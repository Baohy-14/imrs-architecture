# LAB 5 – Mô hình C4 và chiến thuật phục vụ mô hình LLM (Model Serving)

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Bối cảnh: một LLM nội bộ chạy trên máy chủ có 1 GPU RTX 4090 phục vụ Trợ lý tra cứu phác đồ và tóm tắt bệnh án. Theo ASR của Lab 1: giờ cao điểm 100 kết nối đồng thời, TTFT p95 ≤ 1,5 giây; khi LLM chính mất kết nối phải chuyển sang mô hình dự phòng trong vòng 5 giây.

> Bản nháp có hỗ trợ của AI; người nộp phải render sơ đồ, đối chiếu tên chiến thuật với giáo trình và điền lại bảng rà soát theo kết quả thực tế. Nhật ký ở `AI_LOG.md`.

## 1. Nhiệm vụ 1 – Ánh xạ chiến thuật (tactics mapping)

Tên chiến thuật theo danh mục của Bass, Clements và Kazman (*Software Architecture in Practice*). Người nộp cần mở giáo trình để xác nhận tên và nhóm.

| Chiến thuật | Nhóm | ASR phục vụ | Thành phần hiện thực | Tác động phụ (trade-off) |
| --- | --- | --- | --- | --- |
| Schedule Resources (dynamic batching) | Performance – Manage Resources | ASR-1: thông lượng giờ cao điểm | BatchScheduler | Tăng độ trễ chờ gom lô (tối đa MAX_WAIT_TIME) |
| Introduce Concurrency (xử lý bất đồng bộ, streaming) | Performance – Manage Resources | ASR-1: TTFT | RequestRouter, asyncio | Tăng độ phức tạp, khó gỡ lỗi |
| Bound Queue Sizes | Performance – Control Resource Demand | ASR-1: tránh hàng đợi tăng vô hạn | Hàng đợi của BatchScheduler | Yêu cầu vượt hàng đợi bị từ chối hoặc phải thử lại |
| Limit Event Response (giới hạn tần suất theo người dùng) | Performance – Control Resource Demand | ASR-1: bảo vệ GPU dùng chung | RateLimiter | Người dùng gửi nhanh có thể bị chậm hoặc từ chối |
| Maintain Multiple Copies of Data (cache câu trả lời) | Performance – Manage Resources | ASR-1: giảm tải cho câu hỏi lặp | ResponseCache | Dữ liệu cũ nếu nguồn tri thức đổi; cache phải tôn trọng phân quyền |
| Exception Detection (phát hiện quá thời gian chờ và lỗi) | Availability – Detect Faults | ASR-3: phát hiện LLM chính hỏng | CircuitBreaker | Phát hiện nhầm (báo lỗi giả) hoặc chậm |
| Heartbeat | Availability – Detect Faults | ASR-3: phát hiện sớm mất kết nối | Primary LLM Worker và Gateway | Thêm lưu lượng kiểm tra định kỳ |
| Degradation (mô hình dự phòng nhỏ hơn) | Availability – Recover from Faults (Preparation and Repair) | ASR-3: tiếp tục phục vụ | FallbackWorker | Chất lượng câu trả lời giảm |
| Retry (thử lại có giới hạn) | Availability – Recover from Faults | ASR-3: lỗi tạm thời | RequestRouter | Tăng độ trễ; thử lại ồ ạt gây quá tải |

Ghi nhận khi kiểm tra tên: **Circuit Breaker** là một mẫu thiết kế (pattern) chứ không phải tên một chiến thuật trong danh mục của giáo trình; nó hiện thực các chiến thuật Exception Detection và Degradation, nên bảng ghi chiến thuật ở cột đầu và để CircuitBreaker ở cột thành phần.

## 2. Nhiệm vụ 2 – Bộ sơ đồ C4 (C4-PlantUML)

Dán từng khối vào máy chủ PlantUML trực tuyến hoặc kroki.io; lưu ảnh vào `lab5/img/`.

### 2.1 Level 1 – System Context

```plantuml
@startuml
!include <C4/C4_Context>
title IMRS - System Context (C4 Level 1)

Person(doctor, "Bác sĩ", "Tra cứu phác đồ, tải bệnh án, dùng trợ lý AI")
Person(patient, "Bệnh nhân", "Xem tài liệu hướng dẫn dành cho bệnh nhân")
System(imrs, "IMRS", "Hệ thống bệnh án thông minh: trích xuất thực thể y khoa và tra cứu phác đồ bằng AI")
System_Ext(his, "HIS bệnh viện", "Hệ thống thông tin bệnh viện hiện có")

Rel(doctor, imrs, "Sử dụng", "HTTPS")
Rel(patient, imrs, "Xem tài liệu hướng dẫn", "HTTPS")
Rel(imrs, his, "Đọc thông tin hành chính", "HTTP/REST")
SHOW_LEGEND()
@enduml
```

![Sơ đồ C4 Level 1 – System Context](img/c4_context.png)

### 2.2 Level 2 – Container

```plantuml
@startuml
!include <C4/C4_Container>
title IMRS - Container (C4 Level 2)

Person(doctor, "Bác sĩ")
System_Ext(his, "HIS bệnh viện", "Hệ thống ngoài")

System_Boundary(imrs, "IMRS") {
  Container(web, "Web App", "Trình duyệt, SPA", "Giao diện chat, tải tệp, ghi âm")
  Container(gateway, "API Gateway", "Reverse proxy", "Xác thực, định tuyến, giới hạn tần suất")
  Container(backend, "IMRS Backend", "Python, FastAPI", "Điều phối nghiệp vụ và truy vấn RAG")
  Container(llm, "LLM Serving Gateway", "Python", "Phục vụ mô hình: batching, cache, fallback")
  ContainerDb(vector, "Vector Store", "Qdrant", "Vector embedding và metadata allowed_role")
  ContainerDb(pg, "PostgreSQL", "CSDL quan hệ", "Bệnh nhân, bệnh án, nhật ký AI")
  ContainerDb(redis, "Redis", "Bộ nhớ đệm", "Cache câu trả lời của LLM Serving Gateway")
  ContainerQueue(mq, "Message Queue", "RabbitMQ", "Xử lý bất đồng bộ tác vụ audio")
}

Rel(doctor, web, "Sử dụng", "HTTPS")
Rel(web, gateway, "Gọi API", "HTTPS/REST")
Rel(gateway, backend, "Chuyển tiếp", "HTTP/REST")
Rel(gateway, mq, "Publish sự kiện audio", "AMQP")
Rel(mq, backend, "Consume tác vụ", "AMQP")
Rel(backend, llm, "Gửi yêu cầu suy luận", "HTTP/REST, streaming")
Rel(backend, vector, "Tìm top-k có lọc quyền", "gRPC/HTTP")
Rel(backend, pg, "Đọc, ghi", "SQL")
Rel(llm, redis, "Đọc, ghi cache", "Redis protocol")
Rel(backend, his, "Gọi qua adapter", "HTTP/REST")
SHOW_LEGEND()
@enduml
```

![Sơ đồ C4 Level 2 – Container](img/c4_container.png)

### 2.3 Level 3 – Component của LLM Serving Gateway

```plantuml
@startuml
!include <C4/C4_Component>
title LLM Serving Gateway - Component View (C4 Level 3)

Container(backend, "IMRS Backend", "Python/FastAPI", "Điều phối nghiệp vụ và truy vấn RAG")
ContainerDb(redis, "Redis", "Bộ nhớ đệm", "Cache câu trả lời")

Container_Boundary(gw, "LLM Serving Gateway") {
  Component(router, "RequestRouter", "Python", "Định tuyến yêu cầu theo loại tác vụ")
  Component(limiter, "RateLimiter", "Token bucket", "Giới hạn tần suất theo người dùng")
  Component(cache, "ResponseCache", "Redis client", "Trả lời lại câu hỏi trùng lặp")
  Component(batcher, "BatchScheduler", "asyncio queue", "Gom lô động theo BATCH_SIZE / MAX_WAIT")
  Component(breaker, "CircuitBreaker", "Python", "Theo dõi lỗi, chuyển sang mô hình dự phòng")
  Component(metrics, "MetricsExporter", "Python", "Xuất độ trễ p95, TTFT, tỷ lệ fallback")
}

Container(primary, "Primary LLM Worker", "GPU RTX 4090", "Mô hình chính")
Container(fallback, "Fallback LLM Worker", "CPU", "Mô hình nhỏ dự phòng")

Rel(backend, router, "Gửi yêu cầu suy luận", "HTTP/REST, streaming")
Rel(router, limiter, "Kiểm tra giới hạn tần suất", "gọi hàm")
Rel(router, cache, "Tra cache", "gọi hàm")
Rel(cache, redis, "Đọc, ghi", "Redis protocol")
Rel(router, batcher, "Đưa vào hàng đợi", "asyncio queue")
Rel(batcher, breaker, "Gửi lô", "gọi hàm")
Rel(breaker, primary, "Suy luận (trạng thái Closed, Half-Open)", "HTTP/gRPC, streaming")
Rel(breaker, fallback, "Suy luận (trạng thái Open), kèm cờ degraded", "HTTP, streaming")
Rel(router, metrics, "Ghi số đo", "gọi hàm")
Rel(breaker, metrics, "Ghi tỷ lệ fallback", "gọi hàm")
SHOW_LEGEND()
@enduml
```

![Sơ đồ C4 Level 3 – Component (LLM Serving Gateway)](img/c4_component.png)

### 2.4 Bảng rà soát sơ đồ do AI sinh

Kết quả dưới đây là rà soát của bản nháp; người nộp cần render, kiểm tra lại từng dòng và sửa cột “Đạt?” cho đúng thực tế.

| # | Tiêu chí rà soát | Đạt? | Lỗi AI đã sửa |
| --- | --- | --- | --- |
| 1 | Mỗi phần tử có tên, loại, công nghệ, trách nhiệm rõ ràng | Đạt sau khi sửa | Mã khung Level 3 thiếu MetricsExporter; thêm với đủ bốn thuộc tính |
| 2 | Mọi quan hệ có nhãn hành động và giao thức | Đạt sau khi sửa | Mã khung chỉ có một quan hệ (backend tới router); hoàn thiện toàn bộ quan hệ còn lại |
| 3 | Không có phần tử “ma” do AI tự thêm | Đạt | Mọi phần tử thêm đều có lý do: Redis (ResponseCache cần nơi lưu), MetricsExporter (giám sát p95 TTFT, tỷ lệ fallback) |
| 4 | Tên nhất quán giữa Level 1, 2, 3 và với Lab 4 | Đạt sau khi sửa | Level 2 của đề không có Redis dù ResponseCache dùng Redis; thêm container Redis; tên Vector Store, PostgreSQL, Message Queue giữ như Lab 2–4 |
| 5 | Đúng cấp độ trừu tượng | Đạt | Level 2 chỉ có container; component chỉ xuất hiện ở Level 3 |
| 6 | Có chú giải và hiển thị không lỗi cú pháp | Cần xác nhận khi render | Đã thêm SHOW_LEGEND() ở cả ba sơ đồ; chưa chạy được máy chủ PlantUML nên chưa xác nhận hiển thị |

## 3. Nhiệm vụ 3 – Sequence Diagram kịch bản lỗi và Deployment View

### 3.1 Sequence Diagram: Circuit Breaker ba trạng thái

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

![Sơ đồ Sequence Diagram kịch bản lỗi Circuit Breaker](img/sequence_circuit_breaker.png)

Sơ đồ thể hiện đủ ba trạng thái Closed, Open, Half-Open và thông báo cho người dùng khi hệ thống chạy chế độ suy giảm.

### 3.2 Deployment View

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

![Sơ đồ Deployment View mạng nội bộ bệnh viện](img/deployment_view.png)

Giải thích vì sao triển khai này thỏa ràng buộc PII (C-T3, C-B3):

- Mọi nút (máy trạm, ứng dụng, GPU, cơ sở dữ liệu) nằm trong mạng nội bộ; LLM, mô hình embedding, Whisper và Qdrant đều chạy tại chỗ nên không có lời gọi nào đưa nội dung bệnh án hoặc tài liệu ra dịch vụ bên ngoài.
- Không có mũi tên đi từ mạng nội bộ ra Internet; thực thi bằng quy tắc tường lửa chặn lưu lượng ra khỏi các nút chứa dữ liệu (cần cấu hình thật, không chỉ vẽ trên sơ đồ).
- Mô hình dự phòng cũng chạy nội bộ (CPU), không dùng LLM đám mây (ADR-0005).

Lưu ý còn mở: Whisper (Lab 3) và LLM, embedding cùng dùng một GPU, trong khi đề Lab 5 chỉ tính hai tính năng chia sẻ GPU. Cần bổ sung tải Whisper vào ước lượng năng lực [CẦN BỔ SUNG: đo VRAM và thời gian GPU của Whisper].

## 4. Nhiệm vụ 4 – Ước lượng năng lực và phân tích đánh đổi Latency – Throughput

Bảng tính có công thức: [`capacity-estimation.xlsx`](capacity-estimation.xlsx) (ba sheet: GiaDinh, NangLuc, NhayCam_MAXWAIT). Giả định đầu vào lấy từ đề bài: 100 bác sĩ, mỗi người 1 câu hỏi mỗi 30 giây; thời gian xử lý lô 1, 4, 8 là 0,4, 0,6, 0,9 giây; MAX_WAIT_TIME 50 ms. Các thời gian xử lý lô là giả định minh họa.

### 4.1 Tính tải đến, thông lượng tối đa và hệ số sử dụng

Tải đến λ = 100 / 30 ≈ 3,33 req/s.

| Cấu hình lô | Thông lượng tối đa = n / S(n) (req/s) | Hệ số sử dụng = λ / thông lượng | Kết luận tải |
| --- | --- | --- | --- |
| 1 | 1 / 0,4 = 2,50 | 1,33 | Quá tải, hàng đợi tăng vô hạn |
| 4 | 4 / 0,6 = 6,67 | 0,50 | Đáp ứng |
| 8 | 8 / 0,9 = 8,89 | 0,375 | Đáp ứng |

### 4.2 Cấu hình nào không đáp ứng và cấu hình nào phù hợp nhất

Lô 1 không đáp ứng vì hệ số sử dụng lớn hơn 1. Giữa lô 4 và lô 8, cả hai đều đáp ứng tải; độ trễ tối đa ước lượng gồm chờ gom lô và xử lý lô là 0,05 + 0,6 = 0,65 giây (lô 4) và 0,05 + 0,9 = 0,95 giây (lô 8), đều dưới ngưỡng TTFT 1,5 giây nhưng lô 8 dùng nhiều ngân sách độ trễ hơn mà lợi ích thông lượng chưa cần ở tải hiện tại. Lô 4 là cấu hình được chọn (ADR-0003). Độ trễ này chưa gồm truy xuất RAG, mạng và sinh token.

### 4.3 Tự tính lại bằng tay để kiểm chứng bảng tính

- Lô 4: 4 / 0,6 = 6,667 req/s; 3,333 / 6,667 = 0,50. Khớp ô D7 của sheet NangLuc.
- Lô 8: 8 / 0,9 = 8,889 req/s; 3,333 / 8,889 = 0,375. Khớp ô D8.
- Lô 1: 1 / 0,4 = 2,5 req/s; 3,333 / 2,5 = 1,333. Khớp ô D6.

Ghi nhận về lỗi của AI: bản đầu của sheet nhạy cảm MAX_WAIT chỉ mô hình hóa việc gom lô theo bộ đếm giờ, cho kết luận bi quan (hệ số sử dụng lớn hơn 1 ở cả 1 ms và 50 ms) dù thực tế khi GPU bận lô hình thành từ hàng đợi. Đã bổ sung Bảng B (điểm cân bằng) để sửa; người nộp cần tự kiểm tra lại công thức này.

### 4.4 Phân tích Sensitivity Point MAX_WAIT_TIME

Theo Bảng A (chỉ gom theo giờ), ở tải 3,33 req/s: với 1 ms hầu như không gom được (cỡ lô kỳ vọng khoảng 1,0); với 50 ms chỉ gom thêm khoảng 0,17 yêu cầu (cỡ lô kỳ vọng khoảng 1,17); với 500 ms cỡ lô kỳ vọng khoảng 2,67 và thông lượng ước tính khoảng 5,2 req/s, nhưng độ trễ tối đa tăng lên khoảng 1,0 giây, tức chiếm khoảng hai phần ba ngân sách TTFT 1,5 giây trước khi tính các chặng khác. Theo Bảng B (gom theo hàng đợi khi GPU bận), ở tải đỉnh lô tự co giãn quanh cỡ khoảng 1,43 với S khoảng 0,43 giây và độ trễ tối đa khoảng 0,86 giây; hệ thống còn hệ số an toàn khoảng 2 lần nhờ lô đầy có thể đạt 6,67 req/s. Vì vậy tăng MAX_WAIT_TIME không cần thiết ở tải đỉnh hiện tại và chỉ làm tăng độ trễ khi tải thấp (mỗi yêu cầu có thể chờ thêm tối đa MAX_WAIT_TIME), còn giảm xuống 1 ms làm mất khả năng gom khi GPU rảnh nhưng ít ảnh hưởng ở tải đỉnh.

MAX_WAIT_TIME vừa là **Sensitivity Point** (thay đổi nhỏ đổi mạnh độ trễ ở tải thấp) vừa là **Trade-off Point** giữa độ trễ và thông lượng (kèm chi phí phần cứng): tăng giá trị làm lô lớn hơn, thông lượng trên mỗi GPU cao hơn và ít GPU hơn, nhưng độ trễ mỗi yêu cầu tăng. Mô hình là xấp xỉ, dựa trên giả định thời gian xử lý lô và nội suy tuyến tính; cần đo thực tế hoặc chạy mô phỏng asyncio (phần mở rộng tùy chọn, chưa thực hiện trong bản này).

## 5. Sản phẩm bàn giao

| Mục | Vị trí |
| --- | --- |
| Bảng ánh xạ chiến thuật, sơ đồ C4, Sequence, Deployment, bảng rà soát | Tài liệu này |
| Bảng tính ước lượng năng lực | `lab5/capacity-estimation.xlsx` |
| ADR cấu hình dynamic batching | [`adr/0003-cau-hinh-dynamic-batching.md`](../adr/0003-cau-hinh-dynamic-batching.md) |
| ADR mô hình dự phòng (bổ sung) | [`adr/0005-circuit-breaker-va-mo-hinh-du-phong.md`](../adr/0005-circuit-breaker-va-mo-hinh-du-phong.md) |
| Nhật ký AI | `AI_LOG.md` |
