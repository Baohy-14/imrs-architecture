# ADR-0006: Kiểm thử workflow Docs Quality Check (cố ý thiếu mục hệ quả)

## Status

Proposed (2026-12-08)

## Context

Tạo ADR mẫu trên nhánh `test/adr-missing-consequences` để kiểm chứng bước kiểm tra cấu trúc ADR trong `.github/workflows/docs-check.yml`.

## Decision

Tạm thời bỏ qua mục hệ quả ở commit này để quan sát GitHub Actions báo lỗi (màu đỏ), sau đó mới bổ sung đầy đủ để workflow chuyển sang trạng thái thành công (màu xanh).
