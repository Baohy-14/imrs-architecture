# LAB 3 – Runtime và Dynamic Behavior: Component & Connector (C&C) View

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Hệ thống: IMRS. Bài này mô tả trạng thái **runtime**: các thành phần đang chạy, cổng (port) của từng thành phần và đầu nối (connector) giữa chúng khi xử lý bất đồng bộ tệp âm thanh y tế.

Cách dùng: dán từng khối mã PlantUML vào máy chủ PlantUML trực tuyến hoặc kroki.io, kiểm tra biên dịch rồi chụp ảnh kết xuất đặt vào thư mục `lab3/img/` (ảnh do bạn tự render, xem mục 5).

## 1. Sơ đồ C&C (Concurrency và Attachment)

### 1.1 Mã nguồn PlantUML

```plantuml
@startuml
title IMRS - C&C View (Runtime): xử lý âm thanh bất đồng bộ
skinparam componentStyle uml2
skinparam shadowing false
left to right direction

component "Webclient\n(Browser)" as Web {
  portout "web_out" as webOut
}
component "APIGateway\n(Reverse Proxy)" as GW {
  portin "gw_in" as gwIn
  portout "gw_pub" as gwPub
}
queue "MessageQueue\n(RabbitMQ)" as MQ
component "TranscriptionWorker\n(Python service, Whisper STT)" as Worker {
  portin "w_in" as wIn
  portout "w_db" as wDb
}
database "Database\n(PostgreSQL)" as DB

webOut --> gwIn : HTTP/REST (HTTPS)\nPOST /audio/upload
gwPub --> MQ : AMQP\npublish audio_uploaded
MQ --> wIn : AMQP\nconsume (prefetch = 1)
wDb --> DB : SQL (TCP)\nINSERT transcription

note bottom of MQ
  Connector bất đồng bộ: tách thời điểm
  nhận tệp khỏi thời điểm xử lý STT.
end note
note bottom of Worker
  Tiến trình riêng, có thể nhân bản (scale-out)
  tùy dung lượng GPU.
end note
@enduml
```

![Sơ đồ C&C View (Runtime)](img/cc_view.png)

### 1.2 Chú giải (Legend)

| Ký hiệu | Ý nghĩa |
| --- | --- |
| Hình chữ nhật có cổng nhỏ (portin, portout) | Component đang chạy lúc runtime; cổng là điểm giao tiếp |
| Hình trụ | Kho dữ liệu (PostgreSQL) |
| Hình queue | Hàng đợi thông điệp (RabbitMQ) |
| Mũi tên có nhãn | Connector; nhãn ghi giao thức và hành động (HTTP/REST, AMQP, SQL) |

### 1.3 Bảng cổng và đầu nối

| Cổng | Thuộc component | Hướng | Giao thức | Kết nối tới |
| --- | --- | --- | --- | --- |
| web_out | Webclient | ra | HTTP/REST (HTTPS) | gw_in |
| gw_in | APIGateway | vào | HTTP/REST | nhận từ Webclient |
| gw_pub | APIGateway | ra | AMQP | MessageQueue |
| w_in | TranscriptionWorker | vào | AMQP | consume từ MessageQueue |
| w_db | TranscriptionWorker | ra | SQL | Database |

Phân biệt: **port** là điểm cắm thuộc về component (ví dụ `gw_in`); **connector** là kênh nối hai port và quy định giao thức (ví dụ HTTP/REST, AMQP). Component không biết nhau trực tiếp mà chỉ biết giao thức tại port của mình.

### 1.4 Concurrency và Attachment

- **Concurrency**: APIGateway, MessageQueue và TranscriptionWorker là các tiến trình chạy độc lập; Webclient không bị chặn trong lúc Worker chạy suy luận STT.
- **Attachment**: mỗi port được gắn với đúng một connector (web_out với HTTP/REST, gw_pub và w_in với AMQP, w_db với SQL). Nhiều TranscriptionWorker có thể cùng gắn vào một hàng đợi để chia tải (competing consumers).

## 2. Sơ đồ tuần tự xử lý bất đồng bộ

Kịch bản: bác sĩ tải lên file âm thanh ghi lời dặn; hệ thống phản hồi đã nhận tệp; worker chạy ngầm giải mã âm thanh và lưu kết quả. Mã dưới đây hoàn thiện mã mẫu của đề bài, bổ sung nhánh lỗi và thông báo trạng thái.

```plantuml
@startuml
autonumber
title IMRS - Sequence: tải âm thanh và xử lý STT bất đồng bộ
actor Doctor as Doc
boundary "API Gateway" as Gateway
queue "Audio Queue" as MQ
control "STT Worker" as Worker
database "Database" as DB

Doc -> Gateway : POST /audio/upload (file.wav)
activate Gateway
Gateway -> MQ : Publish "audio_uploaded" event
activate MQ
MQ --> Gateway : Acknowledge
deactivate MQ
Gateway --> Doc : 202 Accepted (Processing)
deactivate Gateway

note over MQ, Worker : Quy trình xử lý bất đồng bộ bắt đầu
MQ -> Worker : Dequeue audio task
activate Worker
Worker -> Worker : Execute Whisper STT inference

alt STT thành công
  Worker -> DB : Save transcription text (status = DONE)
  activate DB
  DB --> Worker : Success
  deactivate DB
  Worker --> MQ : Ack message
else STT lỗi hoặc quá thời gian
  Worker -> DB : Save status = FAILED
  activate DB
  DB --> Worker : Success
  deactivate DB
  Worker --> MQ : Nack, chuyển dead-letter queue sau số lần thử tối đa
end
deactivate Worker

Doc -> Gateway : GET /audio/{id}/status
activate Gateway
Gateway -> DB : Read status
activate DB
DB --> Gateway : DONE (transcription)
deactivate DB
Gateway --> Doc : 200 OK (transcription)
deactivate Gateway
@enduml
```

![Sơ đồ Sequence Diagram xử lý bất đồng bộ](img/sequence_async.png)

Giải thích các điểm mô hình hóa:

- Mũi tên liền (`->`) là lời gọi hoặc thông điệp gửi đi; mũi tên đứt (`-->`) là thông điệp trả về (return message).
- `activate` và `deactivate` thể hiện thời gian một đối tượng đang xử lý; `Gateway` được giải phóng ngay sau khi trả `202 Accepted`, không chờ STT.
- Nhánh `alt ... else` thể hiện hai kết cục (thành công và lỗi); bác sĩ biết kết quả qua truy vấn trạng thái.

## 3. Phân tích độ trễ runtime: đồng bộ (synchronous REST) so với bất đồng bộ (asynchronous queue)

**Giả định minh họa** (không đo thực tế, cần đo lại trên hạ tầng thật): suy luận Whisper cho một tệp ghi âm mất T_stt = 10 giây; web server có thread pool 20 luồng dùng chung cho cả chat tra cứu phác đồ; sau buổi giao ban có một đợt 20 bác sĩ tải tệp gần như cùng lúc; GPU chỉ có một nên chỉ chạy 1 worker STT.

**Cơ chế đồng bộ.** Nếu API giữ kết nối HTTP đến khi STT xong, mỗi yêu cầu giữ một luồng bị chặn (Blocked Thread) trong khoảng T_upload + T_stt ≈ 10 giây. Theo định luật Little, số luồng bị chiếm trung bình L = λ × W; khi 20 yêu cầu đến cùng lúc, cả 20 luồng của pool bị chiếm trong 10 giây. Trong khoảng đó các câu hỏi chat của bác sĩ khác phải xếp hàng chờ luồng trống, làm TTFT vượt ngưỡng của ASR-1 (p95 ≤ 1,5 giây) dù GPU không hề quá tải vì chat. Thời gian phản hồi mà bác sĩ nhìn thấy khi tải tệp bằng đúng độ dài suy luận (khoảng 10 giây trở lên), và nếu vượt timeout của proxy thì tệp bị báo lỗi dù worker vẫn chạy (kết quả mồ côi).

**Cơ chế bất đồng bộ.** Gateway chỉ cần nhận tệp, publish một thông điệp lên hàng đợi và trả `202 Accepted`. Thời gian phản hồi mà bác sĩ nhìn thấy gồm thời gian tải tệp và thời gian enqueue (mức mili-giây đến vài trăm mili-giây, cần đo), không phụ thuộc T_stt. Luồng web được giải phóng ngay nên tính đồng thời (Concurrency) của chat không bị ảnh hưởng. Hàng đợi hấp thụ đợt tải đột biến (Queue buffering) và giúp bảo vệ GPU: worker lấy lần lượt từng thông điệp (prefetch = 1), nên GPU không bị quá tải bởi 20 suy luận cùng lúc.

**Đánh đổi (trade-off).** Độ trễ không biến mất mà chuyển thành Queue latency: với 1 worker và T_stt = 10 giây, tệp thứ k trong đợt 20 tệp hoàn tất sau khoảng k × 10 giây, tệp cuối sau khoảng 200 giây. Vì vậy cần (1) trả trạng thái xử lý (PENDING, DONE, FAILED) và thông báo khi xong, (2) giới hạn kích thước hàng đợi (Bound Queue Sizes) để tránh tồn đọng vô hạn, (3) thêm worker khi dung lượng GPU cho phép, nhớ rằng GPU còn phục vụ LLM (xem Lab 5), và (4) dead-letter queue cho tệp lỗi. Kết luận: cơ chế bất đồng bộ cải thiện thời gian phản hồi cảm nhận (Response time) cho bác sĩ và bảo vệ chất lượng của luồng chat, đổi lại là độ phức tạp vận hành của hàng đợi và độ trễ hoàn tất đến lúc có kết quả.

## 4. Kiểm tra theo rubric

| Tiêu chí | Đáp ứng ở |
| --- | --- |
| Định nghĩa cổng và đầu nối chính xác | Mục 1.1, 1.3, 1.4 |
| Sequence Diagram chính xác (activate, deactivate, return đứt nét) | Mục 2 |
| Giải trình cơ chế bất đồng bộ (Concurrency, Blocked Threads, Queue latency) | Mục 3 |
| Trình bày và Legend | Mục 1.2 |

## 5. Việc cần làm trước khi nộp

- Render hai khối PlantUML, sửa nếu có lỗi cú pháp (cú pháp cổng `portin` và `portout` phụ thuộc phiên bản PlantUML), và lưu ảnh vào `lab3/img/`.
- Đo hoặc thay các số giả định ở mục 3 bằng số của nhóm nếu giảng viên yêu cầu.
