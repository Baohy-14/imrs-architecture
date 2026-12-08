# IMRS Architecture – Hồ sơ kiến trúc Intelligent Medical Record System

> **Sinh viên thực hiện:** Nguyễn Đức Bảo Hy | **MSSV:** 29211147543

Repository thực hành môn CMU-SE 403 – Kiến trúc và Thiết kế Phần mềm (tích hợp AI/ML), Lab 1 đến Lab 7. Sản phẩm của Lab 4, 5, 6 được tổng hợp thành SAD theo arc42 ở Lab 7.

## Cấu trúc

| Đường dẫn | Nội dung |
| --- | --- |
| `context-pack.md` | Gói ngữ cảnh một trang dùng để prompt AI |
| `AI_LOG.md` | Nhật ký sử dụng AI Lab 4–7 và bài phản tư |
| `lab1/LAB1_REPORT.md` | Ràng buộc và 3 kịch bản ASR |
| `lab2/LAB2_DIAGRAMS.md` | Layered View, Class Diagram, Data Model (có bản Word `LAB2_DIAGRAMS.docx`) |
| `lab3/LAB3_DYNAMIC.md` | C&C View, Sequence Diagram, phân tích độ trễ |
| `lab4/LAB4_RAG_DESIGN.md` | Drivers, so sánh phương án, sơ đồ RAG |
| `lab5/LAB5_C4_SERVING.md` và `lab5/capacity-estimation.xlsx` | Chiến thuật, C4, serving, bảng tính năng lực |
| `lab6/LAB6_EVALUATION_REPORT.md` | Đánh giá ATAM rút gọn cho CAAN |
| `adr/` | ADR-0001 đến ADR-0005 |
| `docs/SAD.md` | Hồ sơ kiến trúc theo arc42, ma trận truy vết, Executive Summary, LLMOps |
| `.github/workflows/docs-check.yml`, `.markdownlint.jsonc` | Kiểm tra tài liệu tự động |

## Việc cần làm trước khi nộp

Các phần dưới đây AI không thể làm thay vì cần dữ liệu thật, công cụ bên ngoài hoặc người khác tham gia.

- Điền họ tên, MSSV, lớp; đọc lại từng tài liệu và viết lại bằng lời của bạn, đánh dấu chỗ đã sửa bằng chú thích `<!-- SV sửa: ... -->` trong SAD.
- Hoàn thiện `AI_LOG.md`: điền các ô [SV điền]; bổ sung hệ quả tiêu cực do bạn tự phân tích trong ADR; chạy lại prompt trên một công cụ AI thứ hai để kiểm chứng chéo.
- Render mã PlantUML (Lab 2, 3, 5) bằng máy chủ PlantUML hoặc kroki.io và lưu ảnh; dán các khối Mermaid vào mermaid.live để kiểm tra.
- Tự tính tay lại ít nhất hai dòng của bảng tính Lab 5 và, nếu có thể, đo lại thời gian xử lý lô.
- Lab 6: thực hiện buổi đánh giá nhóm (vai Kiến trúc sư, Đánh giá viên, Đại diện stakeholder), điền bảng so sánh nhóm và AI ở mục 5 và viết phản tư từ trải nghiệm thực.
- Lab 7: đẩy repository lên GitHub, tạo một ADR thiếu mục Consequences trên nhánh mới để thấy workflow báo lỗi, sửa để workflow xanh, chụp ảnh cả hai trạng thái; trao đổi repository với một nhóm khác và thực hiện peer review qua Pull Request (tối thiểu 5 bình luận có giá trị); viết thêm bản Executive Summary cho đối tượng kỹ thuật và so sánh hai phiên bản.
- Rà soát các dấu [CẦN BỔ SUNG: ...] còn lại trong `docs/SAD.md` và bổ sung hoặc giải thích.

## Dữ liệu và bảo mật

Không đưa dữ liệu bệnh nhân thật, mã nguồn hay tài liệu nội bộ có bản quyền vào công cụ AI công cộng; chỉ dùng dữ liệu giả lập (xem ràng buộc PII ở Lab 1).
