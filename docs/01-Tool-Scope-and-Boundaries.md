# 01 — Tool Scope and Boundaries

## 1. Trách nhiệm duy nhất

Asset Cleaner biến một tập asset thô thành một tập asset được đánh giá, có role rõ ràng, có evidence, có kế hoạch sửa nếu cần và có `AssetReport` đủ điều kiện cho T02. Tool không viết video prompt hoàn chỉnh và không có quyền quyết định nội dung quảng cáo.

## 2. In scope

- nhận ảnh/video tham chiếu;
- gán hoặc xác nhận role;
- đọc metadata kỹ thuật có sẵn;
- đo chất lượng nhìn thấy;
- xác định critical region bị crop/che/nhòe;
- đánh giá khả năng dùng cho video generation;
- đề xuất operation an toàn;
- thực thi operation chỉ khi được duyệt;
- so sánh before/after;
- post-edit validation;
- export `AssetReport` và handoff envelope.

## 3. Out of scope

- nhận dạng Product DNA cuối cùng;
- chọn sản phẩm chính dựa trên suy đoán khi người dùng chưa xác nhận;
- quyết định phong cách, target audience hoặc CTA;
- chọn lens/camera path;
- biên đạo tay/chân;
- chọn background replacement theo mỹ thuật;
- color grading điện ảnh;
- tạo video;
- QA video cuối;
- tối ưu prompt generation.

## 4. Vai trò asset

| Role | Mô tả |
|---|---|
| primary_product | Sản phẩm chính; ưu tiên cao nhất; phải đủ rõ để T02 trích xuất Product DNA. |
| secondary_product | Sản phẩm phụ/companion; không được lấn sản phẩm chính. |
| model_reference | Nhân vật/người mẫu; dùng để giữ identity và tỷ lệ nhìn thấy. |
| background | Không gian/bối cảnh; không dùng làm nguồn sự thật về outfit. |
| style_reference | Tham chiếu mỹ thuật; chỉ ảnh hưởng mood, không ghi đè sản phẩm. |
| video_reference | Tham chiếu hành vi hoặc nhịp; Asset Cleaner chỉ đánh giá chất lượng và khả năng dùng. |

## 5. Quy tắc sở hữu

- T01 sở hữu `AssetReport`.
- T02 sở hữu `ProductDNA`.
- T01 có thể nêu “vùng cổ áo không rõ”, nhưng không được kết luận “cổ V” nếu evidence không đủ.
- T01 có thể đề xuất “request_reupload”, nhưng không được inpaint để làm rõ chi tiết bị mất.
- T01 không được tự đánh giá mũ, túi, dây rút hoặc trang sức là vật thể thừa.

## 6. Definition of Done

Một run hoàn tất khi:

1. Mỗi asset có ID, role và source reference.
2. Tất cả quality dimensions bắt buộc đã được đo hoặc đánh dấu `unknown` kèm lý do.
3. Blocker được liệt kê bằng error code.
4. Mọi derived asset đều có approval record và lineage.
5. Readiness được tính theo rule, không theo cảm tính.
6. JSON pass schema và semantic validation.
7. User review checkpoint đã hoàn tất nếu có edit hoặc conflict.
8. Handoff sang T02 chỉ chứa artifact, không chứa toàn bộ chat.
