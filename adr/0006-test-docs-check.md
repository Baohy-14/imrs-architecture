# ADR-0006: Kiểm thử workflow Docs Quality Check

## Status

Accepted (2026-12-08)

## Context

Tạo ADR mẫu trên nhánh `test/adr-missing-consequences` để kiểm chứng bước kiểm tra cấu trúc ADR trong `.github/workflows/docs-check.yml`.

## Decision

Bổ sung đầy đủ 4 mục bắt buộc (`Status`, `Context`, `Decision`, `Consequences`) sau khi đã xác nhận workflow báo lỗi ở commit thiếu mục hệ quả.

## Consequences

Tích cực: chứng minh quy trình Docs-as-code tự động phát hiện thiếu sót cấu trúc ADR trên Pull Request trước khi gộp vào `main`.

Tiêu cực và rủi ro: bước kiểm tra bằng `grep -q` chỉ tìm chuỗi ký tự mà không kiểm tra neo đầu dòng (`^## Consequences`), nên nếu văn bản trong phần thân có nhắc đúng chuỗi này thì kiểm tra có thể bỏ lọt; cần nâng cấp lên `grep -qE "^## "` nếu muốn chặt chẽ hơn.
