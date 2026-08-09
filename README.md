# Pack 02 — Tool 01: Asset Cleaner

- **Tool ID:** `T01_ASSET_CLEANER`
- **Pack version:** `1.0.0`
- **Release date:** `2026-08-04`
- **Owned artifact:** `AssetReport`
- **Accepted inputs:** raw image/video assets, user role assignments, cleaning preferences, capability registry
- **Checkpoint:** conditional user review; **mandatory approval before any asset-changing operation**
- **Next consumer:** `T02_PRODUCT_DNA`

## Mục đích

Pack này cung cấp ba prompt hoàn chỉnh để yêu cầu AI của Google Flow Tool Maker tạo một tool độc lập chuyên kiểm tra, chuẩn hóa và lập báo cáo chất lượng asset trước khi bất kỳ tool nào phân tích sản phẩm hoặc tạo video. Tool không quyết định creative, camera, motion, environment look hay cinematic look.

Điểm khóa quan trọng nhất: **analysis-first, edit-only-after-explicit-approval**. Tool không được tự gọi chức năng tạo/chỉnh sửa ảnh chỉ vì phát hiện chất lượng kém. Khi chưa có xác nhận, nó chỉ được đo, đánh dấu, đề xuất và yêu cầu tải lại.

## Cách dùng ba prompt

1. Gửi nguyên văn [prompts/Prompt-01-Foundation-and-UI.md](prompts/Prompt-01-Foundation-and-UI.md) cho Google Flow Tool Maker.
2. Kiểm tra các acceptance test của Prompt 1.
3. Gửi [`Prompt-02-Analysis-and-Cleaning-Engine.md`](./prompts/Prompt-02-Analysis-and-Cleaning-Engine.md) để bổ sung domain engine.
4. Kiểm tra output JSON và quy tắc không tự sửa ảnh.
5. Gửi [`Prompt-03-Production-Hardening-and-Handoff.md`](./prompts/Prompt-03-Production-Hardening-and-Handoff.md) để hoàn thiện validation, integration, tests và hardening.

Không gộp ba prompt thành một tin nhắn. Không gửi Prompt 2 trước khi Prompt 1 hoạt động ổn định. Không gửi Prompt 3 khi schema hoặc state machine ở Prompt 2 còn lỗi.

## Cấu trúc pack

- [`prompts/`](./prompts/): ba prompt Tool Maker siêu chi tiết.
- [`docs/`](./docs/): specification theo domain.
- [`schemas/`](./schemas/): JSON Schema 2020-12.
- [`protocol/`](./protocol/): handoff và capability policy.
- [`examples/`](./examples/): use case và sample data.
- [`checklists/`](./checklists/): kiểm tra build, review và release.
- [`tests/`](./tests/): test matrix và fixtures.
- [`diagrams/`](./diagrams/): sơ đồ Mermaid.
- [`references/`](./references/): baseline dự án và nguồn chính thức.

## Nguyên tắc bất biến

1. Asset gốc là immutable.
2. Derived asset phải có lineage về asset gốc và operation list được duyệt.
3. Không xóa phụ kiện/vật thể chỉ vì AI cho rằng “thừa”.
4. Không tạo lại logo, chữ, pattern, đường may, cổ áo hoặc silhouette bằng suy đoán.
5. Không tự sinh ảnh trong giai đoạn analysis.
6. Không phát hành AssetReport `APPROVED` khi còn blocker.
7. Không truyền lịch sử chat hoặc shared memory sang Tool 2; chỉ truyền artifact hợp lệ.
8. Không phụ thuộc tên model cố định; đọc capability registry của môi trường hiện tại.
9. Khi SDK không hỗ trợ một operation, phải disable và báo rõ, không mô phỏng thành công.
10. Mọi thao tác có thể thay đổi asset cần checkpoint người dùng.

## Liên hệ với Pack 1

Pack này triển khai trách nhiệm T01 của kiến trúc: kiểm tra ảnh đầu vào, phát hiện crop/blur/che khuất/nền rối/ánh sáng không đều, đề xuất hoặc thực hiện chuẩn hóa khi được phép, rồi phát hành `AssetReport`. Product identity cuối cùng thuộc T02; T01 chỉ tạo evidence đủ rõ và không được tự xác định các thuộc tính thời trang mơ hồ như nguồn sự thật.
