# LAB 4 – Thiết kế phân hệ tra cứu tri thức RAG và ghi quyết định kiến trúc

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Tính năng: **Trợ lý tra cứu phác đồ** – bác sĩ hỏi bằng ngôn ngữ tự nhiên, hệ thống tìm các đoạn phác đồ liên quan trong kho khoảng 5.000 tài liệu PDF nội bộ rồi dùng LLM nội bộ tổng hợp câu trả lời có trích dẫn nguồn. Các ràng buộc của Lab 1 giữ nguyên (xem `context-pack.md`).

> Tài liệu này là bản nháp có sự hỗ trợ của AI. Theo nguyên tắc của môn học, người nộp phải đọc, kiểm chứng và sửa; mọi chỗ cần người nộp xác nhận được đánh dấu rõ. Nhật ký tương tác nằm ở `AI_LOG.md`.

## 1. Nhiệm vụ 1 – Architectural Drivers của phân hệ RAG

Cột Nguồn dùng ba giá trị của đề bài. Toàn bộ bảng dưới đây do AI đề xuất; người nộp cần đối chiếu từng dòng với `lab1/LAB1_REPORT.md` và đổi giá trị cột Nguồn cho trung thực (ví dụ thành “AI đề xuất – SV sửa” hoặc “SV bổ sung” khi bạn tự thay đổi). Không có con số hiệu năng mới nào ngoài số liệu của Lab 1.

| Mã | Nhóm | Mô tả | Liên quan ASR/ràng buộc Lab 1 | Mức ưu tiên | Nguồn |
| --- | --- | --- | --- | --- | --- |
| DR-01 | Chức năng | Bác sĩ hỏi đáp phác đồ bằng ngôn ngữ tự nhiên trên kho khoảng 5.000 PDF nội bộ | Chức năng chính (mục 1 Lab 1) | Cao | AI đề xuất – giữ nguyên |
| DR-02 | Chức năng | Câu trả lời phải có trích dẫn nguồn (tài liệu, đoạn) để bác sĩ kiểm chứng | Mô tả tính năng ở bối cảnh Lab 4 | Cao | AI đề xuất – giữ nguyên |
| DR-03 | Chức năng | Luồng nạp tri thức: tải tài liệu, trích xuất văn bản, chia đoạn, sinh embedding, lưu vector kèm metadata | Mô tả luồng Ingestion của Lab 4 | Trung bình | AI đề xuất – giữ nguyên |
| DR-04 | ASR | Độ trễ TTFT: bắt đầu stream câu trả lời trong ngưỡng đã cam kết ở giờ cao điểm 100 kết nối đồng thời | ASR-1 Performance | Cao | AI đề xuất – giữ nguyên |
| DR-05 | ASR | Phân quyền truy xuất tài liệu theo vai trò: phác đồ chuyên môn chỉ dành cho bác sĩ; tài liệu bệnh nhân dành cho bệnh nhân | ASR-2 Security; C-B3 | Cao | AI đề xuất – giữ nguyên |
| DR-06 | ASR | Khả năng thay thế mô hình embedding và kho vector mà ít sửa mã (Modifiability) | C-B2 (4 tháng, nhiều thay đổi dự kiến) | Trung bình | AI đề xuất – giữ nguyên |
| DR-07 | Ràng buộc | Dữ liệu và nội dung tài liệu không rời mạng nội bộ bệnh viện: embedding, vector DB, LLM đều chạy nội bộ | C-T3, C-B3 | Cao | AI đề xuất – giữ nguyên |
| DR-08 | Ràng buộc | Embedding và LLM chia sẻ một GPU RTX 4090 (24 GB VRAM) | C-T2 | Cao | AI đề xuất – giữ nguyên |
| DR-09 | Ràng buộc | Ưu tiên giải pháp mã nguồn mở, ít thành phần vận hành để vừa 15.000 USD và 4 tháng | C-B1, C-B2 | Trung bình | AI đề xuất – giữ nguyên |
| DR-10 | ASR | Ghi nhật ký kiểm toán cho mọi lần truy xuất và truy vấn đáng ngờ | ASR-2 (ghi nhật ký bảo mật) | Trung bình | AI đề xuất – giữ nguyên |
| DR-11 | Chức năng | Khi không tìm thấy tài liệu phù hợp, hệ thống nói rõ là không tìm thấy thay vì tự bịa câu trả lời | Không có trong Lab 1 (suy ra từ yêu cầu sơ đồ nhánh “không tìm thấy”) | Cao | AI đề xuất – giữ nguyên |

### Kết quả đối chiếu với Lab 1 (bản nháp để người nộp xác nhận)

- Driver AI có thể đã bỏ sót: không phát hiện driver Lab 1 nào bị bỏ sót; cần người nộp tự kiểm tra lại.
- Driver có căn cứ gián tiếp, cần người nộp quyết định giữ hay bỏ: DR-11 (không có trong Lab 1) và DR-10 (Lab 1 chỉ nói ghi log bảo mật, chưa nói log truy xuất nói chung).
- Driver diễn đạt sai: chưa phát hiện; không có con số mới được đặt ra.

## 2. Nhiệm vụ 2 – So sánh phương án và kiểm chứng

Thang đánh giá: Tốt, Trung bình, Kém, Loại (vi phạm ràng buộc). Các đánh giá về độ trễ là định tính vì chưa có số đo thực tế trên hạ tầng của bệnh viện.

### 2.1 D1 – Kho lưu trữ vector

| Tiêu chí (driver) | Qdrant tự triển khai nội bộ | pgvector trên PostgreSQL sẵn có | Dịch vụ vector DB đám mây (managed) |
| --- | --- | --- | --- |
| Độ trễ (DR-04) | Tốt: lọc ngay trong lúc tìm kiếm | Trung bình: với index xấp xỉ, bộ lọc chạy sau khi quét index | Kém: thêm chặng mạng ra Internet |
| Bảo mật, PII (DR-05, DR-07) | Tốt: dữ liệu ở lại mạng nội bộ | Tốt: dữ liệu ở lại mạng nội bộ | Loại: nội dung tài liệu rời mạng bệnh viện |
| Chi phí (DR-09) | Tốt: mã nguồn mở, chạy trên máy chủ sẵn có | Tốt: không thêm dịch vụ | Kém: phí thuê bao tính theo dung lượng |
| Độ phức tạp vận hành | Trung bình: thêm một dịch vụ cần sao lưu và giám sát | Tốt: tận dụng PostgreSQL đang vận hành | Tốt nếu được dùng, nhưng không áp dụng được |
| Khả năng thay thế (DR-06) | Tốt: ẩn sau VectorDBConnector | Tốt: ẩn sau VectorDBConnector | Kém: phụ thuộc nhà cung cấp |
| Phù hợp ràng buộc Lab 1 | Phù hợp | Phù hợp | Không phù hợp (C-T3) |

### 2.2 D2 – Dịch vụ embedding

| Tiêu chí (driver) | Mô hình embedding mã nguồn mở đa ngôn ngữ chạy nội bộ | API embedding của nhà cung cấp đám mây |
| --- | --- | --- |
| Độ trễ (DR-04) | Trung bình: tốn thời gian GPU dùng chung | Kém: chặng mạng ra Internet |
| Bảo mật, PII (DR-07) | Tốt: văn bản và câu hỏi không rời mạng | Loại: nội dung tài liệu và câu hỏi gửi ra ngoài |
| Chi phí (DR-09) | Tốt: không phí theo lượt gọi | Kém: phí theo lượng token |
| Độ phức tạp vận hành | Trung bình: tự quản lý mô hình | Tốt: nhà cung cấp quản lý |
| Khả năng thay thế (DR-06) | Tốt: ẩn sau EmbeddingService | Trung bình |
| Tác động GPU (DR-08) | Cần tính VRAM dùng chung với LLM | Không dùng GPU nội bộ |
| Phù hợp ràng buộc Lab 1 | Phù hợp | Không phù hợp (C-T3) |

### 2.3 D3 – Cơ chế phân quyền truy xuất

| Tiêu chí (driver) | Pre-filter (lọc metadata trong truy vấn vector) | Post-filter (lọc sau khi truy xuất) | Collection riêng theo vai trò |
| --- | --- | --- | --- |
| Độ trễ (DR-04) | Tốt: chỉ tìm trong tập được phép | Trung bình: tìm rồi bỏ bớt, có thể phải truy xuất thêm | Tốt: mỗi collection nhỏ hơn |
| Bảo mật (DR-05) | Tốt: tài liệu không được phép không bao giờ vào danh sách ứng viên | Kém: tài liệu bị cấm vẫn nằm trong bộ nhớ, log, ứng viên trước khi bị loại | Tốt: tách vật lý |
| Chất lượng kết quả | Tốt: luôn đủ k nếu còn tài liệu được phép | Kém: có thể trả ít hơn k | Tốt |
| Chi phí vận hành | Trung bình: cần chỉ mục payload cho trường lọc | Tốt: đơn giản | Kém: nhân bản dữ liệu và cấu hình theo số vai trò |
| Khả năng thay thế (DR-06) | Tốt: thêm vai trò chỉ cần thêm giá trị metadata | Tốt | Kém: thêm vai trò phải tạo collection mới và nạp lại |
| Phù hợp ràng buộc Lab 1 | Phù hợp (được chọn) | Không khuyến nghị cho dữ liệu nhạy cảm | Phù hợp nhưng cồng kềnh khi tăng số vai trò |

### 2.4 Kiểm chứng khẳng định của AI bằng tài liệu chính thức

| # | Khẳng định kỹ thuật | Kết quả | Nguồn và ghi chú |
| --- | --- | --- | --- |
| 1 | “pgvector không hỗ trợ lọc theo metadata” (khẳng định sai thường gặp, cũng là ví dụ trong mẫu AI_LOG của đề) | Sai | pgvector cho phép lọc bằng mệnh đề WHERE; tuy nhiên với index xấp xỉ, bộ lọc được áp dụng sau khi quét index nên có thể trả ít hơn k kết quả. Từ phiên bản 0.8.0 có iterative index scan, mặc định tắt. Nguồn: [pgvector – iterative index scans (bản sao README, pgEdge)](https://docs.pgedge.com/pgvector/v0-8-5/iterative-index-scans/); [AWS Database Blog – pgvector 0.8.0](https://aws.amazon.com/blogs/database/supercharging-vector-search-performance-and-relevance-with-pgvector-0-8-0-on-amazon-aurora-postgresql) |
| 2 | “Qdrant áp dụng bộ lọc payload ngay trong lúc tìm kiếm, không phải trước hoặc sau” | Đúng | Tài liệu Qdrant mô tả việc lọc diễn ra trong quá trình tìm trên đồ thị HNSW. Nguồn: [Qdrant – Filtering in Vector Search](https://qdrant.tech/documentation/search-design/vector-search-filtering/) |
| 3 | “Post-filter có thể trả về ít hơn k kết quả” | Đúng | Tài liệu Qdrant nêu rõ nếu nhiều kết quả hàng đầu không qua bộ lọc thì số kết quả ít hơn yêu cầu; pgvector có hiện tượng tương tự với index xấp xỉ. Nguồn: cùng hai trang ở dòng 1 và 2 |
| 4 | “Qdrant lọc theo payload hiệu quả mà không cần cấu hình thêm” | Sai một phần | Tài liệu khuyến nghị tạo payload index cho mọi trường dùng để lọc (ví dụ allowed_role), tốt nhất trước khi nạp dữ liệu; không có chỉ mục thì phải đọc payload để đánh giá bộ lọc. Nguồn: [Qdrant – Filtering in Vector Search](https://qdrant.tech/documentation/search-design/vector-search-filtering/) |
| 5 | “Dịch vụ vector DB và API embedding đám mây phù hợp với hệ thống này” | Sai theo ràng buộc | Không phải vấn đề tài liệu sản phẩm mà vi phạm C-T3 và C-B3 của Lab 1: nội dung tài liệu y tế sẽ rời mạng nội bộ |

Mức đáng tin: các dòng 2 đến 4 dựa trên tài liệu chính thức của sản phẩm tại thời điểm tra cứu; người nộp nên mở lại các đường dẫn để xác nhận và ghi ngày kiểm tra vào `AI_LOG.md`.

### 2.5 AI có tự phát hiện phương án vi phạm ràng buộc PII không

Trong bản nháp này, hai phương án vi phạm đã được đánh dấu: vector DB managed trên đám mây (D1) và API embedding đám mây (D2), cùng với dòng 5 của mục 2.4. Người nộp cần chạy lại cùng yêu cầu trên công cụ AI của mình: nếu công cụ đó không tự phát hiện, hãy ghi nhận đây là một hạn chế của AI trong `AI_LOG.md` như đề bài yêu cầu.

### 2.6 Vì sao pre-filter an toàn hơn post-filter (bản nháp, hãy viết lại bằng lời của bạn)

Chiến thuật bảo mật *Authorize Actors* yêu cầu kiểm tra quyền trước khi cho phép một tác nhân tiếp cận tài nguyên. Pre-filter áp dụng điều kiện `allowed_role` ngay trong truy vấn vector nên tài liệu mà người dùng không được phép xem không bao giờ nằm trong tập ứng viên, không đi vào bộ nhớ của dịch vụ truy xuất, không vào prompt gửi cho LLM và không vào log. Post-filter lấy top-k trên toàn kho rồi mới loại bỏ, nên tài liệu bị cấm vẫn đi qua nhiều thành phần trước khi bị loại; một lỗi ở bước lọc là đủ để rò rỉ. Post-filter còn có thể trả ít hơn k kết quả vì top-k được chọn trước khi lọc: nếu trong k kết quả đầu có m tài liệu bị cấm thì chỉ còn k − m kết quả, thậm chí không còn kết quả nào dù kho vẫn có tài liệu được phép phù hợp hơn ở vị trí thấp hơn.

## 3. Nhiệm vụ 3 – Sơ đồ kiến trúc RAG (Mermaid)

Dán từng khối vào mermaid.live để kiểm tra hiển thị; GitHub cũng hiển thị trực tiếp.

### 3.1 Sơ đồ luồng RAG

```mermaid
flowchart LR
  subgraph Ingestion["Luồng nạp tri thức (Ingestion)"]
    A[Tài liệu PDF phác đồ] -->|upload, HTTP/REST| B[DocumentParser]
    B -->|văn bản thô| C[Chunker]
    C -->|các đoạn văn bản| D[EmbeddingService]
    D -->|vector + metadata allowed_role| VC1[VectorDBConnector]
    VC1 -->|upsert, gRPC/HTTP| E[(VectorStore Qdrant)]
  end
  subgraph Query["Luồng truy vấn (Query)"]
    U[Bác sĩ] -->|câu hỏi, HTTPS/REST| Q[QueryOrchestrator]
    Q -->|danh tính từ token| AP[AccessPolicy]
    AP -->|allowed_role đã xác thực| Q
    Q -->|kiểm tra trùng lặp| RC[ResponseCache]
    Q -->|câu hỏi| D2[EmbeddingService]
    D2 -->|vector câu hỏi| Q
    Q -->|vector + allowed_role| RS[RetrievalService]
    RS -->|top-k, filter allowed_role| VC2[VectorDBConnector]
    VC2 -->|search, gRPC/HTTP| E
    RS -->|các đoạn tìm được| Q
    Q -->|đoạn tìm được| PR[PIIRedactor]
    PR -->|ngữ cảnh đã ẩn danh| P[PromptBuilder]
    P -->|prompt| L[LLM nội bộ]
    L -->|stream token + trích dẫn| Q
    Q -->|stream câu trả lời| U
    Q -.->|ghi log truy xuất| AL[AuditLogger]
  end
```

![Sơ đồ luồng kiến trúc RAG](img/rag_flow.png)

### 3.2 Sơ đồ tuần tự: bác sĩ đặt câu hỏi, truy xuất có lọc quyền, trả lời có trích dẫn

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

![Sơ đồ Sequence Diagram tra cứu phác đồ có lọc quyền](img/rag_sequence.png)

### 3.3 Danh sách lỗi và thiếu sót đã phát hiện trong sơ đồ khung và cách sửa

| # | Vấn đề trong sơ đồ khung của đề bài | Cách sửa |
| --- | --- | --- |
| 1 | Thiếu PIIRedactor, ngữ cảnh đi thẳng từ truy xuất tới PromptBuilder | Thêm PIIRedactor trước bước gửi ngữ cảnh sang LLM |
| 2 | Bộ lọc allowed_role không nói rõ lấy từ đâu, dễ hiểu nhầm là client tự khai báo | Thêm AccessPolicy; vai trò được suy ra phía máy chủ từ token đã xác thực |
| 3 | Mũi tên không có nhãn hành động hoặc giao thức | Gắn nhãn dữ liệu và giao thức (HTTPS/REST, gRPC/HTTP) lên mọi mũi tên |
| 4 | QueryOrchestrator và EmbeddingService nối thẳng VectorStore, bỏ qua lớp Persistence của Lab 2 | Thêm RetrievalService (Business Logic) và VectorDBConnector (Persistence) để giữ phân lớp nghiêm ngặt |
| 5 | Các TODO còn trống: AuditLogger, ResponseCache | Bổ sung hai thành phần, có lý do rõ (ASR-2 ghi log; ASR-1 giảm độ trễ truy vấn lặp) |
| 6 | Sơ đồ chỉ có luồng thành công, không có nhánh không tìm thấy | Thêm nhánh alt trong Sequence Diagram |
| 7 | EmbeddingService và PromptBuilder chưa xuất hiện ở Lab 2–3 | Ghi nhận là thành phần mới của phân hệ RAG thuộc Business Logic; cập nhật vào SAD mục 5 |
| 8 | Ví dụ sai tên: nhãn chung chung “top-k, filter allowed_role” ở mũi tên tới VectorStore, chưa nêu ai gọi | Tách thành RS gọi VC (VectorDBConnector) rồi mới tới VectorStore |

## 4. Nhiệm vụ 4 – ADR

Hai ADR theo mẫu Michael Nygard nằm ở thư mục `adr/`:

- [ADR-0001 – Chọn kho lưu trữ vector](../adr/0001-chon-vector-store.md)
- [ADR-0002 – Cơ chế phân quyền truy xuất](../adr/0002-co-che-phan-quyen-truyxuat.md)

Mục Consequences của mỗi ADR có hệ quả tiêu cực; người nộp cần tự phân tích thêm và ghi lại hệ quả của riêng mình.

## 5. Phần mở rộng tùy chọn

Phần kiểm chứng khái niệm trên laptop (Rule-Based Embedder bằng thư viện chuẩn) chưa được thực hiện trong bản này. Nếu muốn lấy điểm cộng tối đa 5 điểm, hãy tự viết hoặc nhờ AI viết script và giải thích vì sao Cosine Similarity so sánh hướng của vector chứ không phải độ dài.

## 6. Kiểm tra theo rubric

| Tiêu chí | Đáp ứng ở |
| --- | --- |
| Phân tích drivers đầy đủ, truy vết được về Lab 1 | Mục 1 |
| So sánh phương án và kiểm chứng khẳng định có nguồn | Mục 2.1 đến 2.6 |
| Sơ đồ đúng, nhất quán, hiển thị được | Mục 3.1, 3.2, 3.3 |
| Chất lượng ADR | `adr/0001-chon-vector-store.md`, `adr/0002-co-che-phan-quyen-truyxuat.md` |
| Nhật ký AI và tư duy phản biện | `AI_LOG.md` |
