# 02 — User Workflow

## A. Start

1. Người dùng mở tool.
2. Tool hiển thị mục đích: kiểm tra và chuẩn hóa asset, chưa tạo video.
3. Người dùng tải asset.
4. Mỗi asset xuất hiện dưới dạng card có preview, filename, media type, kích thước và role selector.

## B. Role assignment

- Một project cần chính xác một `primary_product` trước khi được phép hoàn tất.
- Có thể có nhiều `secondary_product`, nhưng mỗi asset phải có role độc lập.
- Nếu tool đoán role, nó chỉ điền “suggested role”; người dùng phải xác nhận khi confidence thấp hoặc có nhiều ứng viên.

## C. Analysis

Tool phân tích không phá hủy asset. UI hiển thị:

- score tổng;
- score từng dimension;
- critical regions;
- blockers;
- warnings;
- recommended operations;
- lý do và rủi ro của từng operation.

## D. Review plan

Người dùng có ba lựa chọn chính:

1. **Giữ nguyên** — chấp nhận warning và dùng asset gốc nếu không có blocker.
2. **Duyệt sửa đã chọn** — chỉ chạy operation được tick.
3. **Tải lại** — thay asset khi evidence không thể phục hồi.

Không có nút “Tự động sửa tất cả” mặc định. Nếu có batch action thì phải mở modal liệt kê chính xác asset và operation trước khi xác nhận.

## E. Execute edits

- Tool chụp snapshot plan.
- Tạo approval record.
- Khóa thay đổi UI đối với plan đang chạy.
- Thực hiện từng operation có idempotency key.
- Không chỉnh sửa asset gốc.
- Cho phép cancel an toàn.

## F. Compare and validate

- Hiển thị before/after với zoom và sync pan.
- Chạy drift detection cho silhouette, color, logo/text, accessory inventory và critical regions.
- Nếu drift blocker: reject derived asset, quay lại original, giải thích lỗi.
- Người dùng có thể Approve derived asset hoặc Reject.

## G. Export

Tool tạo `AssetReport` ở một trong ba readiness:

- `READY`;
- `READY_WITH_WARNINGS`;
- `NOT_READY`.

Chỉ `READY` và `READY_WITH_WARNINGS` không có blocker mới được gửi sang T02. `READY_WITH_WARNINGS` phải kèm warning và user acknowledgement.
