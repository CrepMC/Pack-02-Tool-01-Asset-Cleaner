# 05 — UI Specification

## 1. Layout

Desktop: ba vùng chính.

- Trái: Asset Library và role assignment.
- Giữa: preview/compare canvas.
- Phải: Quality Report, Operation Plan và action controls.

Mobile/tablet: xếp dọc theo thứ tự Asset → Preview → Report → Actions. Không được ẩn blocker hoặc approval text trong tooltip.

## 2. Main sections

### Header

- tên project/run;
- trạng thái tool;
- capability badge;
- nút reset run;
- nút export report khi hợp lệ.

### Asset cards

- preview;
- asset ID rút gọn;
- role selector;
- original/derived badge;
- score;
- blocker count;
- menu remove/replace.

### Preview canvas

- zoom 25–400%;
- fit/fill/1:1;
- overlay critical regions;
- toggle mask;
- before/after split;
- keyboard navigation;
- không tự chỉnh ảnh khi người dùng thao tác xem.

### Quality report

- dimension rows;
- score, confidence, evidence;
- warning/blocker;
- expandable explanation;
- không dùng một màu duy nhất để truyền trạng thái.

### Operation plan

Mỗi operation có checkbox, mô tả, estimated risk, expected benefit, parameter summary và “why”. Mặc định không chọn high-risk operation.

### Approval footer

Nút chính phải đổi theo state:

- Analyze assets;
- Review recommendations;
- Approve selected operations;
- Cancel operation;
- Review derived asset;
- Approve report;
- Send to Product DNA.

Không dùng nhãn chung chung như “Continue” tại checkpoint quan trọng.

## 3. Accessibility

- semantic labels;
- focus visible;
- keyboard operable;
- alt text cho asset;
- screen-reader text cho score và severity;
- contrast đạt chuẩn;
- reduced motion;
- error summary ở đầu form và liên kết tới field lỗi.
