# LAB 2 – STATIC STRUCTURAL MODELING

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Trường Đào tạo Quốc tế – Đại học Duy Tân

CMU-SE 403 – Kiến trúc và Thiết kế Phần mềm (tích hợp AI/ML)

Thiết kế kiến trúc phân lớp & module hóa nâng cao

Hệ thống: **Intelligent Medical Record System (IMRS)** • Sản phẩm bàn giao: LAB2_DIAGRAMS

| **Thông tin**   | **Nội dung**                                                                                                                |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Họ và tên**   | \[Điền họ tên\]                                                                                                             |
| **MSSV / Lớp**  | \[Điền MSSV\] / \[Điền lớp\]                                                                                                |
| **Phương pháp** | C4 Model (Container → Component → Code) kết hợp MVC ánh xạ vào các lớp (layer)                                              |
| **Công cụ**     | PlantUML (mã nguồn kèm theo từng sơ đồ); hình minh họa trong tài liệu được vẽ lại bằng công cụ đồ họa để hiển thị đồng nhất |

## 1. Tổng quan và cách tiếp cận

Lab 2 yêu cầu ba sơ đồ tĩnh: **Layered View**, **Class Diagram** của module RecordParser và **Data Model**. Để bản thiết kế “nâng cao” và dễ giải thích, bài làm kết hợp hai mô hình tư duy:

- **C4 Model** – nhìn hệ thống ở nhiều mức phóng đại: Container (Hình 2) → Component (Hình 1, Layered View của IMRS Backend) → Code (Hình 3, Class Diagram). Mỗi sơ đồ trả lời một câu hỏi khác nhau, không trộn mức trừu tượng.

- **MVC** – được ánh xạ vào các layer: View + Controller nằm ở Presentation; Model được tách thành Domain (Business Logic) và Repository (Persistence). Nhờ vậy giao diện, nghiệp vụ và dữ liệu thay đổi độc lập nhau.

| **Mức C4**              | **Sơ đồ trong bài**            | **Câu hỏi sơ đồ trả lời**                                                           |
|-------------------------|--------------------------------|-------------------------------------------------------------------------------------|
| **Level 2 – Container** | Hình 2 (mục 3)                 | Hệ thống gồm những khối triển khai nào và nói chuyện với nhau bằng giao thức gì?    |
| **Level 3 – Component** | Hình 1 – Layered View (mục 2)  | Bên trong IMRS Backend chia thành những lớp, thành phần nào và ai được phép gọi ai? |
| **Level 4 – Code**      | Hình 3 – Class Diagram (mục 4) | Module RecordParser được cài đặt bằng những lớp, thuộc tính, phương thức nào?       |
| **Dữ liệu**             | Hình 4 – Data Model (mục 5)    | Dữ liệu được lưu thành những thực thể nào, khóa và bội số quan hệ ra sao?           |

| **Thành phần MVC**     | **Vai trò**                                               | **Hiện thực trong IMRS**                                                                            |
|------------------------|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| **View**               | Hiển thị, nhận thao tác của bác sĩ                        | Giao diện chat, tải tệp, ghi âm (Web App trên trình duyệt)                                          |
| **Controller**         | Nhận request, kiểm tra đầu vào, chuyển cho tầng nghiệp vụ | WebUIController, SpeechInterface (Presentation); QueryOrchestrator điều phối use-case (Application) |
| **Model – Domain**     | Quy tắc nghiệp vụ, không biết gì về UI hay CSDL           | RecordParser, PIIRedactor, RetrievalService                                                         |
| **Model – Repository** | Che giấu cách lưu trữ dữ liệu                             | RelationalDBConnector, VectorDBConnector                                                            |

## 2. Nhiệm vụ 1 – Layered View nâng cao

### 2.1 Sơ đồ

Hình 1 thể hiện kiến trúc 5 lớp theo yêu cầu đề bài (Presentation, Business Logic, Persistence, Database) và **tách thêm lớp Application** để giữ phân lớp nghiêm ngặt. Mọi mũi tên đậm đều hướng xuống và chỉ đi sang lớp liền kề.

![Hình 1 – IMRS Advanced Layered View (C4 Level 3 của IMRS Backend, kèm ánh xạ MVC)](img/layered.png)

**Hình 1:** IMRS Advanced Layered View (C4 Level 3 của IMRS Backend, kèm ánh xạ MVC)

> **Cách đọc sơ đồ (chú thích)**
>
> **Dải màu ngang** = một lớp (layer). Ô màu đậm bên trái ghi tên lớp và vai trò MVC tương ứng.
>
> **Mũi tên đậm đặc** = lời gọi một chiều từ lớp trên xuống lớp liền kề; **nhãn** trên mũi tên là hành động hoặc giao thức.
>
> **Mũi tên đứt nét** trong cùng một lớp = quan hệ “sử dụng” giữa hai thành phần cùng lớp.
>
> **Cột bên phải (nét đứt)** = thành phần xuyên suốt (cross-cutting); mũi tên chấm là lời gọi qua interface, không tạo phụ thuộc ngược.
>
> Dấu **\*** = thành phần bổ sung ngoài danh sách của đề bài (giải thích ở mục 2.2).

### 2.2 Chú thích chi tiết từng lớp

| **Lớp**              | **Trách nhiệm**                                                                                                          | **Thành phần**                                                 | **Vai trò MVC / ghi chú**                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| **Presentation**     | Nhận yêu cầu từ giao diện web hoặc giọng nói; kiểm tra đầu vào; không chứa quy tắc nghiệp vụ.                            | WebUIController, SpeechInterface                               | View + Controller. Chỉ được gọi lớp Application.                                                   |
| **Application \***   | Điều phối một use-case hoàn chỉnh (truy vấn phác đồ, xử lý bệnh án); kiểm tra quyền phía server trước khi gọi nghiệp vụ. | QueryOrchestrator (đề bài), AccessPolicy (bổ sung)             | Facade / Use-case. Tách ra để Controller không phải biết thứ tự gọi các service.                   |
| **Business Logic**   | Quy tắc nghiệp vụ thuần: trích xuất thực thể y khoa, ẩn danh PII, truy xuất tri thức có lọc quyền.                       | RecordParser, PIIRedactor (đề bài); RetrievalService (bổ sung) | Model – Domain. RetrievalService là cầu nối để Business gọi VectorDBConnector mà không bỏ qua lớp. |
| **Persistence**      | Che giấu chi tiết truy cập dữ liệu (SQL, API vector); chuyển đổi giữa đối tượng và bản ghi.                              | RelationalDBConnector, VectorDBConnector                       | Model – Repository. Là điểm duy nhất biết cách nói chuyện với CSDL.                                |
| **Database**         | Lưu trữ vật lý.                                                                                                          | PostgreSQL, Qdrant                                             | Không chứa logic ứng dụng.                                                                         |
| **Cross-cutting \*** | Dịch vụ dùng chung cho mọi lớp: xác thực/phân quyền, nhật ký kiểm toán, cấu hình và bí mật.                              | AuthN/AuthZ, AuditLogger, ConfigService                        | Gọi qua interface (Dependency Inversion) nên không tạo vòng phụ thuộc.                             |

\*\*Vì sao có các thành phần bổ sung (\*)? **Đề bài đặt \`QueryOrchestrator\` cùng lớp với \`RecordParser\`, nhưng khi đó \`QueryOrchestrator\` phải gọi thẳng \`VectorDBConnector\` (nhảy cách một lớp) hoặc Presentation phải gọi thẳng nghiệp vụ. Hai cách đều phá nguyên tắc phân lớp. Giải pháp: tách lớp** Application\*\* và thêm RetrievalService ở Business Logic để mọi lời gọi chỉ đi qua lớp liền kề. AccessPolicy đảm bảo quyền được kiểm tra phía server, không tin vai trò do client tự khai báo.

### 2.3 Quy tắc phụ thuộc và kiểm tra tính hợp lệ

| **\#** | **Quy tắc**                       | **Cách thể hiện / lý do**                                                                                                                                                              |
|--------|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **R1** | Strict layering                   | Mỗi lớp chỉ gọi lớp liền kề bên dưới (-down-\>). Presentation không gọi trực tiếp Business, Persistence hay Database.                                                                  |
| **R2** | Không phụ thuộc ngược, không vòng | Lớp dưới không biết lớp trên tồn tại; kết quả quay lại qua giá trị trả về, không qua tham chiếu ngược. Đồ thị phụ thuộc là một cây có hướng, không có chu trình.                       |
| **R3** | Dependency Inversion              | Interface (ví dụ ExtractionEngine, kho lưu trữ vector) do tầng nghiệp vụ định nghĩa; Connector cài đặt. Hướng gọi vẫn đi xuống, nhưng mã nghiệp vụ không gắn chặt với sản phẩm cụ thể. |
| **R4** | Cross-cutting qua interface       | Xác thực, audit, cấu hình được gọi qua interface nên không kéo lớp dưới phụ thuộc ngược lên lớp trên.                                                                                  |
| **R5** | Kiểm tra quyền phía server        | AccessPolicy (Application) quyết định quyền từ danh tính đã xác thực; bộ lọc allowed_role được áp dụng ngay trong truy vấn vector (pre-filter).                                        |
| **R6** | PII đi qua PIIRedactor            | Nội dung bệnh án được ẩn danh ở Business Logic trước khi chuyển ngữ cảnh sang bước sinh câu trả lời, phục vụ ràng buộc PII của Lab 1.                                                  |

**Ma trận phụ thuộc giữa các lớp** (hàng = lớp gọi, cột = lớp được gọi). Chỉ các ô nằm ngay dưới đường chéo chính được phép; mọi ô còn lại bị cấm, vì vậy không thể có vòng lặp phụ thuộc.

| **Gọi →**        | **Presentation** | **Application** | **Business**   | **Persistence** | **Database**   |
|------------------|------------------|-----------------|----------------|-----------------|----------------|
| **Presentation** | –                | **✔ được gọi**  | ✘ cấm          | ✘ cấm           | ✘ cấm          |
| **Application**  | ✘ cấm            | –               | **✔ được gọi** | ✘ cấm           | ✘ cấm          |
| **Business**     | ✘ cấm            | ✘ cấm           | –              | **✔ được gọi**  | ✘ cấm          |
| **Persistence**  | ✘ cấm            | ✘ cấm           | ✘ cấm          | –               | **✔ được gọi** |
| **Database**     | ✘ cấm            | ✘ cấm           | ✘ cấm          | ✘ cấm           | –              |

### 2.4 Mã nguồn PlantUML – Layered View

```plantuml
@startuml
title IMRS - Advanced Layered View (Strict Layering + Cross-cutting)
skinparam componentStyle rectangle
skinparam defaultTextAlignment center
skinparam shadowing false
rectangle "Presentation Layer\n(MVC: View + Controller)" as L1 #E6F0FF {
component [WebUIController] as WebUI
component [SpeechInterface] as Speech
}
rectangle "Application Layer *\n(Use-case / Facade)" as L2 #E4F4DC {
component [QueryOrchestrator] as QO
component [AccessPolicy] as AP
}
rectangle "Business Logic Layer\n(MVC: Model - Domain)" as L3 #FFF4D1 {
component [RecordParser] as RP
component [PIIRedactor] as PII
component [RetrievalService] as RS
}
rectangle "Persistence Layer\n(MVC: Model - Repository)" as L4 #FBE3EA {
component [RelationalDBConnector] as RDB
component [VectorDBConnector] as VDB
}
rectangle "Database Layer" as L5 #ECE7F8 {
database "PostgreSQL" as PG
database "Qdrant" as QD
}
rectangle "Cross-cutting concerns *" as CC #F3F4F6 {
component [AuthN/AuthZ] as Auth
component [AuditLogger] as Audit
component [ConfigService] as Cfg
}
' --- one-way calls between adjacent layers (-down->)
WebUI -down-> QO : HTTP/REST (JSON)
Speech -down-> QO : audio -> text
QO .right.> AP : uses
QO -down-> RP : parse
QO -down-> PII : redact
QO -down-> RS : retrieve
RP -down-> RDB : save / load
RS -down-> VDB : top-k + filter
RDB -down-> PG : SQL
VDB -down-> QD : gRPC / HTTP
' --- cross-cutting (dotted, through interfaces)
WebUI ..> Auth : verify token
QO ..> Audit : log
RS ..> Audit : log
VDB ..> Cfg : read config
@enduml
```

## 3. Bổ trợ – C4 Level 2: Container Diagram

Sơ đồ Container đặt Layered View vào bối cảnh triển khai: khối **IMRS Backend** chính là hệ thống phân lớp ở Hình 1. Toàn bộ khối nằm trong mạng nội bộ bệnh viện, thỏa ràng buộc dữ liệu y tế không ra Internet (Lab 1).

![Hình 2 – IMRS C4 Level 2: Container Diagram](img/c4_container.png)

**Hình 2:** IMRS C4 Level 2: Container Diagram

| **Container**           | **Công nghệ**     | **Trách nhiệm**                                       | **Giao thức kết nối**                 |
|-------------------------|-------------------|-------------------------------------------------------|---------------------------------------|
| **Web App**             | Trình duyệt (SPA) | Chat hỏi đáp, tải bệnh án, ghi âm lời dặn             | HTTPS/REST tới API Gateway            |
| **API Gateway**         | Reverse proxy     | Xác thực, định tuyến, giới hạn tần suất               | HTTP/REST tới Backend; AMQP tới Queue |
| **Message Queue**       | RabbitMQ          | Xử lý bất đồng bộ tệp âm thanh (Lab 3)                | AMQP                                  |
| **IMRS Backend**        | Python / FastAPI  | Logic nghiệp vụ theo kiến trúc phân lớp (Hình 1)      | HTTP/REST, SQL, gRPC/HTTP             |
| **LLM Serving Gateway** | Python            | Định tuyến, batching, cache, mô hình dự phòng (Lab 5) | HTTP/REST, streaming                  |
| **PostgreSQL**          | CSDL quan hệ      | Bệnh nhân, bệnh án, nhật ký AI (Hình 4)               | SQL                                   |
| **Qdrant**              | Vector DB         | Vector embedding kèm metadata allowed_role            | gRPC/HTTP                             |
| **HIS bệnh viện**       | Hệ thống ngoài    | Hệ thống thông tin bệnh viện hiện có                  | HTTP/REST qua adapter                 |

Mã nguồn PlantUML – C4 Container

```plantuml
@startuml
!include <C4/C4_Container>
title IMRS - C4 Level 2: Container Diagram
Person(doctor, "Bác sĩ", "Tra cứu phác đồ, tải bệnh án")
System_Boundary(hospital, "Mạng nội bộ bệnh viện") {
Container(web, "Web App", "Trình duyệt, SPA", "Giao diện chat, tải tệp, ghi âm")
Container(gw, "API Gateway", "Reverse Proxy", "Xác thực, định tuyến, giới hạn tần suất")
ContainerQueue(mq, "Message Queue", "RabbitMQ", "Xử lý bất đồng bộ tác vụ audio")
Container(be, "IMRS Backend", "Python / FastAPI", "Logic nghiệp vụ phân lớp")
Container(llm, "LLM Serving Gateway", "Python", "Định tuyến, batching, cache, fallback")
ContainerDb(pg, "PostgreSQL", "CSDL quan hệ", "Bệnh nhân, bệnh án, nhật ký AI")
ContainerDb(qd, "Qdrant", "Vector DB", "Vector + metadata allowed_role")
System_Ext(his, "HIS bệnh viện", "Hệ thống thông tin bệnh viện hiện có")
}
Rel(doctor, web, "Sử dụng", "HTTPS")
Rel(web, gw, "Gọi API", "HTTPS/REST")
Rel(gw, be, "Chuyển tiếp yêu cầu", "HTTP/REST")
Rel(gw, mq, "Publish sự kiện audio", "AMQP")
Rel(mq, be, "Consume tác vụ", "AMQP")
Rel(be, llm, "Gửi yêu cầu suy luận", "HTTP/REST, streaming")
Rel(be, pg, "Đọc / ghi", "SQL")
Rel(be, qd, "Tìm top-k có lọc quyền", "gRPC/HTTP")
Rel(be, his, "Gọi qua adapter", "HTTP/REST")
SHOW_LEGEND()
@enduml
```

## 4. Nhiệm vụ 2 – Class Diagram module RecordParser

Class Diagram là mức **C4 Level 4 (Code)** của khối RecordParser trong lớp Business Logic. Sơ đồ giữ nguyên ba lớp gợi ý của đề bài và bổ sung các thuộc tính, phương thức thực tế cùng kiểu dữ liệu và phạm vi truy cập (- private, + public).

![Hình 3 – Class Diagram của module RecordParser (C4 Level 4)](img/class_diagram.png)

**Hình 3:** Class Diagram của module RecordParser (C4 Level 4)

### 4.1 Chú thích các lớp và phần bổ sung

| **Lớp**                 | **Trách nhiệm / phần đã bổ sung**                                                                                                                                                                           | **Nguồn**                   |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| **PatientRecord**       | Bản ghi bệnh án đầu vào. Bổ sung patientId, sanitizedText, fileType và phương thức setSanitizedText, isSanitized để theo dõi trạng thái đã ẩn danh.                                                         | Đề bài + bổ sung            |
| **RecordParser**        | Điều phối việc trích xuất. Đổi kiểu extractionEngine: String thành engine: ExtractionEngine (interface) để thay mô hình mà không sửa lớp này; thêm redactor, minConfidence, modelVersion, validate, filter. | Đề bài + bổ sung            |
| **ExtractionEngine**    | Interface trừu tượng hóa bộ trích xuất thực thể (NER). Là điểm mở rộng chính của module.                                                                                                                    | Bổ sung                     |
| **NerExtractionEngine** | Cài đặt cụ thể của ExtractionEngine (quan hệ realization). Có thể thêm cài đặt khác như OCR mà không động tới RecordParser.                                                                                 | Bổ sung                     |
| **PIIRedactor**         | Phát hiện và che dữ liệu định danh bằng danh sách mẫu (patterns); cho phép thêm mẫu mới bằng addPattern.                                                                                                    | Bổ sung (khớp Layered View) |
| **MedicalEntities**     | Tập kết quả trích xuất. Giữ entitiesList, confidenceScores, exportToJSON; thêm createdAt, size, getByType.                                                                                                  | Đề bài + bổ sung            |
| **MedicalEntity**       | Một thực thể y khoa (thuốc, bệnh, liều dùng…) với vị trí và độ tin cậy. Quan hệ composition 1 – 0..\* với MedicalEntities.                                                                                  | Bổ sung                     |
| **EntityType**          | Kiểu liệt kê các loại thực thể: DRUG, DISEASE, SYMPTOM, DOSAGE, LAB_TEST.                                                                                                                                   | Bổ sung                     |

### 4.2 Mã nguồn PlantUML – Class Diagram

```plantuml
@startuml
title Record Parser Class Model
skinparam classAttributeIconSize 0
class PatientRecord {
- recordId: String
- patientId: String
- rawText: String
- sanitizedText: String
- fileType: FileType
- uploadedAt: DateTime
+ getSanitizedText(): String
+ setSanitizedText(t: String): void
+ isSanitized(): boolean
}
class RecordParser {
- engine: ExtractionEngine
- redactor: PIIRedactor
- minConfidence: float
- modelVersion: String
+ parseRecord(r: PatientRecord): MedicalEntities
- validate(r: PatientRecord): void
- filter(e: MedicalEntities): MedicalEntities
}
interface ExtractionEngine {
+ extract(text: String): List<MedicalEntity>
+ getName(): String
}
class NerExtractionEngine {
- modelPath: String
- batchSize: int
+ extract(text: String): List<MedicalEntity>
+ getName(): String
- loadModel(): void
}
class PIIRedactor {
- patterns: List<Regex>
- maskToken: String
+ redact(text: String): String
+ detectPII(text: String): List<Span>
+ addPattern(p: Regex): void
}
class MedicalEntities {
- entitiesList: List<MedicalEntity>
- confidenceScores: Map<String, float>
- createdAt: DateTime
+ exportToJSON(): String
+ size(): int
+ getByType(t: EntityType): List<MedicalEntity>
}
class MedicalEntity {
- text: String
- type: EntityType
- startOffset: int
- endOffset: int
- confidence: float
+ isHighConfidence(): boolean
}
enum EntityType {
DRUG
DISEASE
SYMPTOM
DOSAGE
LAB_TEST
}
RecordParser .left.> PatientRecord : uses
RecordParser -right-> ExtractionEngine : engine
RecordParser -down-> MedicalEntities : creates
RecordParser .down.> PIIRedactor : uses
NerExtractionEngine .up.|> ExtractionEngine
MedicalEntities *-down- "0..*" MedicalEntity : contains
MedicalEntity -right-> EntityType : type
@enduml
```

## 5. Nhiệm vụ 3 – Data Model

Mô hình dữ liệu thể hiện mối liên kết giữa **Patient**, **MedicalRecord** và **AILog**, kèm khóa chính (PK), khóa ngoại (FK) và bội số quan hệ. Thực thể **Doctor** được bổ sung để AILog truy vết được người đặt câu hỏi (Auditability).

![Hình 4 – IMRS Data Model (ERD)](img/data_model.png)

**Hình 4:** IMRS Data Model (ERD)

### 5.1 Quan hệ và bội số

| **Quan hệ**                 | **Bội số**   | **Ý nghĩa**                                                                                  | **Khóa ngoại**                      |
|-----------------------------|--------------|----------------------------------------------------------------------------------------------|-------------------------------------|
| **Patient – MedicalRecord** | 1 – 0..\*    | Một bệnh nhân có không hoặc nhiều bệnh án; mỗi bệnh án thuộc đúng một bệnh nhân.             | MedicalRecord.patient_id (NOT NULL) |
| **Doctor – AILog**          | 1 – 0..\*    | Một bác sĩ gửi không hoặc nhiều truy vấn AI; mỗi bản ghi log thuộc đúng một bác sĩ.          | AILog.doctor_id (NOT NULL)          |
| **MedicalRecord – AILog**   | 0..1 – 0..\* | Một truy vấn AI có thể gắn hoặc không gắn với một bệnh án (tra cứu phác đồ chung thì không). | AILog.record_id (NULL)              |

### 5.2 Từ điển dữ liệu

#### Patient

| **Cột**       | **Kiểu**     | **Khóa** | **Ràng buộc / ghi chú**                                                    |
|---------------|--------------|----------|----------------------------------------------------------------------------|
| patient_id    | UUID         | PK       | NOT NULL, định danh duy nhất                                               |
| patient_code  | VARCHAR(20)  |          | UNIQUE, NOT NULL; mã nội bộ (pseudonym) dùng thay tên khi trao đổi dữ liệu |
| full_name     | VARCHAR(120) |          | NOT NULL; dữ liệu PII, mã hóa khi lưu                                      |
| date_of_birth | DATE         |          | PII, mã hóa khi lưu                                                        |
| gender        | CHAR(1)      |          | Giá trị hợp lệ: M, F, O                                                    |
| created_at    | TIMESTAMP    |          | NOT NULL, mặc định thời điểm tạo                                           |

#### MedicalRecord

| **Cột**           | **Kiểu**     | **Khóa** | **Ràng buộc / ghi chú**                                     |
|-------------------|--------------|----------|-------------------------------------------------------------|
| record_id         | UUID         | PK       | NOT NULL                                                    |
| patient_id        | UUID         | FK       | Tham chiếu Patient.patient_id, NOT NULL, ON DELETE RESTRICT |
| file_name         | VARCHAR(255) |          | Tên tệp tải lên                                             |
| file_type         | VARCHAR(20)  |          | PDF hoặc IMAGE (ảnh chụp đơn thuốc)                         |
| raw_text          | TEXT         |          | Văn bản gốc trích từ tệp; chứa PII nên hạn chế truy cập     |
| sanitized_text    | TEXT         |          | Văn bản sau PIIRedactor; NULL cho tới khi xử lý xong        |
| extraction_status | VARCHAR(20)  |          | PENDING, DONE hoặc FAILED                                   |
| uploaded_at       | TIMESTAMP    |          | NOT NULL                                                    |

#### Doctor

| **Cột**    | **Kiểu**     | **Khóa** | **Ràng buộc / ghi chú**                                                   |
|------------|--------------|----------|---------------------------------------------------------------------------|
| doctor_id  | UUID         | PK       | NOT NULL                                                                  |
| username   | VARCHAR(50)  |          | UNIQUE, NOT NULL                                                          |
| full_name  | VARCHAR(120) |          | NOT NULL                                                                  |
| role       | VARCHAR(20)  |          | Vai trò dùng để quyết định quyền truy xuất tài liệu (ví dụ DOCTOR, ADMIN) |
| department | VARCHAR(80)  |          | Khoa/phòng công tác                                                       |

#### AILog

| **Cột**       | **Kiểu**    | **Khóa** | **Ràng buộc / ghi chú**                                                                     |
|---------------|-------------|----------|---------------------------------------------------------------------------------------------|
| log_id        | UUID        | PK       | NOT NULL                                                                                    |
| doctor_id     | UUID        | FK       | Tham chiếu Doctor.doctor_id, NOT NULL                                                       |
| record_id     | UUID        | FK       | Tham chiếu MedicalRecord.record_id, cho phép NULL                                           |
| query_text    | TEXT        |          | Câu hỏi của bác sĩ (cần ẩn danh trước khi ghi)                                              |
| response_text | TEXT        |          | Câu trả lời của AI                                                                          |
| security_flag | VARCHAR(30) |          | Đánh dấu truy vấn đáng ngờ (ví dụ SQL hoặc prompt injection) phục vụ ASR Security của Lab 1 |
| ttft_ms       | INT         |          | Thời gian tới token đầu tiên, phục vụ giám sát ASR Performance của Lab 1                    |
| created_at    | TIMESTAMP   |          | NOT NULL                                                                                    |

### 5.3 Mã nguồn PlantUML – Data Model

```plantuml
@startuml
title IMRS - Data Model
hide circle
skinparam linetype ortho
entity Patient {
* patient_id : UUID <<PK>>
--
* patient_code : VARCHAR(20) <<UNIQUE>>
* full_name : VARCHAR(120)
date_of_birth : DATE
gender : CHAR(1)
* created_at : TIMESTAMP
}
entity MedicalRecord {
* record_id : UUID <<PK>>
--
* patient_id : UUID <<FK>>
* file_name : VARCHAR(255)
* file_type : VARCHAR(20)
raw_text : TEXT
sanitized_text : TEXT
* extraction_status : VARCHAR(20)
* uploaded_at : TIMESTAMP
}
entity Doctor {
* doctor_id : UUID <<PK>>
--
* username : VARCHAR(50) <<UNIQUE>>
* full_name : VARCHAR(120)
* role : VARCHAR(20)
department : VARCHAR(80)
}
entity AILog {
* log_id : UUID <<PK>>
--
* doctor_id : UUID <<FK>>
record_id : UUID <<FK, nullable>>
* query_text : TEXT
response_text : TEXT
security_flag : VARCHAR(30)
ttft_ms : INT
* created_at : TIMESTAMP
}
Patient ||--o{ MedicalRecord : "has (1 - 0..*)"
Doctor ||--o{ AILog : "issues (1 - 0..*)"
MedicalRecord |o--o{ AILog : "referenced by (0..1 - 0..*)"
@enduml
```

## 6. Chú giải (Legend) các đường nối

Bảng dưới định nghĩa ý nghĩa của từng loại đường nối được dùng trong cả bốn sơ đồ, bao gồm ba loại bắt buộc: association, dependency và realization.

![Hình 5 – Chú giải ký hiệu đường nối](img/legend.png)

**Hình 5:** Chú giải ký hiệu đường nối

| **Loại đường nối**    | **Ký hiệu**                     | **Dùng trong bài ở đâu**                                                          |
|-----------------------|---------------------------------|-----------------------------------------------------------------------------------|
| **Association**       | Đường liền, mũi tên mở          | RecordParser → ExtractionEngine, MedicalEntity → EntityType                       |
| **Dependency**        | Đường đứt, mũi tên mở           | RecordParser ⇢ PatientRecord, RecordParser ⇢ PIIRedactor; uses trong cùng một lớp |
| **Realization**       | Đường đứt, tam giác rỗng        | NerExtractionEngine ⇢▷ ExtractionEngine                                           |
| **Composition**       | Hình thoi đặc ở phía “toàn thể” | MedicalEntities ◆— MedicalEntity                                                  |
| **Layer call**        | Mũi tên đậm hướng xuống         | Mọi lời gọi giữa hai lớp liền kề trong Hình 1                                     |
| **Cross-cutting use** | Mũi tên chấm                    | Lời gọi tới AuthN/AuthZ, AuditLogger, ConfigService                               |

## 7. Thuyết minh: cấu trúc tĩnh giúp hệ thống dễ bảo trì (Modifiability)

**Giới hạn phạm vi ảnh hưởng của thay đổi.** Kiến trúc năm lớp với phụ thuộc một chiều áp dụng các chiến thuật Modifiability của Bass, Clements và Kazman: \*Increase Semantic Coherence\* (mỗi lớp một trách nhiệm), \*Restrict Dependencies\* (lớp chỉ gọi lớp liền kề, cấm gọi ngược) và \*Use an Intermediary\* (Connector và Facade). Xét kịch bản đổi kho vector từ Qdrant sang pgvector: chỉ VectorDBConnector và cấu hình phải sửa. RetrievalService, QueryOrchestrator và giao diện không đổi vì chúng chỉ biết hợp đồng của lớp bên dưới. Vì không có phụ thuộc ngược hay vòng, lập trình viên có thể dự đoán chính xác phần nào bị ảnh hưởng và kiểm thử từng lớp riêng bằng đối tượng giả (mock).

**Mở rộng mà không sửa mã cũ.** Ở mức lớp, RecordParser phụ thuộc vào interface ExtractionEngine thay vì một mô hình cụ thể. Đổi mô hình NER, hoặc thêm bộ trích xuất cho ảnh đơn thuốc, chỉ cần viết thêm một lớp cài đặt (nguyên lý Open/Closed). PIIRedactor được tách riêng nên khi luật bảo vệ dữ liệu y tế thay đổi, đội phát triển chỉ thêm mẫu bằng addPattern. Việc ánh xạ MVC cũng cho phép thay Web App bằng ứng dụng khác hoặc bổ sung SpeechInterface mà không chạm vào Model.

**Dữ liệu và đánh đổi.** Data Model tách raw_text khỏi sanitized_text và ghi riêng AILog, nên thay đổi cách ẩn danh hay cách ghi nhật ký không buộc phải thiết kế lại bảng bệnh án. Cái giá phải trả là nhiều lớp hơn đồng nghĩa với nhiều lời gọi và mã khuôn mẫu hơn, có thể tăng nhẹ độ trễ so với mục tiêu TTFT của Lab 1. Để hạn chế, bài giữ số lớp ở mức 5, các lớp chạy cùng một tiến trình (in-process) và chỉ tách thành dịch vụ riêng khi số liệu đo đạc ở các Lab sau chứng minh cần thiết.

## 8. Đối chiếu tiêu chí chấm điểm

| **Tiêu chí (Lab 2)**                              | **Đáp ứng tại**                                                                                                                   |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **Cú pháp PlantUML chính xác (30đ)**              | Mục 2.4, 3, 4.2, 5.3: mã nguồn đầy đủ cho từng sơ đồ; nên dán vào máy chủ PlantUML trực tuyến để kiểm tra biên dịch trước khi nộp |
| **Thiết kế phân lớp chuẩn hóa (30đ)**             | Mục 2: mũi tên -down-\>, quy tắc R1–R6, ma trận phụ thuộc không có vòng                                                           |
| **Độ chi tiết Class Diagram và Data Model (30đ)** | Mục 4 và 5: kiểu dữ liệu, phạm vi truy cập, PK/FK, bội số, từ điển dữ liệu                                                        |
| **Thuyết minh kiến trúc tĩnh (10đ)**              | Mục 7: ba đoạn thuyết minh về Modifiability                                                                                       |
| **Chú giải (Legend)**                             | Mục 6 và chú thích ngay dưới Hình 1, 2, 4                                                                                         |

> **Lưu ý trước khi nộp**
>
> Điền họ tên, MSSV, lớp ở đầu tài liệu.
>
> Dán lần lượt các khối mã PlantUML vào plantuml.com hoặc kroki.io, kiểm tra không lỗi cú pháp, rồi chụp ảnh kết xuất của chính bạn để đính kèm cùng (đề bài yêu cầu cả mã nguồn lẫn hình render).
>
> Nếu dùng công cụ AI để hỗ trợ, hãy ghi rõ phần nào do AI sinh và phần nào bạn đã sửa theo quy định chung của môn học.
