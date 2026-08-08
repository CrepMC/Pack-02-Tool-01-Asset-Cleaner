# 06 — State Machine

## States

`EMPTY` → `ASSETS_LOADED` → `ROLE_REVIEW` → `ANALYZING` → `ANALYSIS_READY` → `PLAN_REVIEW` → `AWAITING_EDIT_APPROVAL` → `EDITING` → `POST_EDIT_VALIDATION` → `DERIVED_REVIEW` → `REPORT_REVIEW` → `APPROVED` → `HANDED_OFF`.

Alternative terminal states: `NOT_READY`, `CANCELLED`, `FAILED`, `SUPERSEDED`.

## Hard guards

- `EDITING` chỉ từ `AWAITING_EDIT_APPROVAL` với approval token hợp lệ.
- `APPROVED` không thể đạt nếu blocker > 0.
- `HANDED_OFF` chỉ từ `APPROVED`.
- Thay asset hoặc role sau analysis làm analysis cũ `INVALIDATED`.
- Thay operation plan sau approval làm approval cũ `INVALIDATED`.
- Derived asset fail post-edit không thể vào `DERIVED_REVIEW` như candidate hợp lệ.

## Cancellation

Cancel không xóa original assets. Nó:

1. đánh dấu pending job cancelled;
2. bỏ pending plan;
3. giữ audit log;
4. quay về state gần nhất có dữ liệu hợp lệ;
5. không tự retry.

## Reset

Reset run phải có confirmation và nêu rõ những gì bị xóa khỏi state cục bộ. Không xóa asset nguồn khỏi library/workspace nếu người dùng chỉ reset analysis.
