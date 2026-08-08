# 09 — Handoff to Product DNA

## Payload tối thiểu

- AssetReport approved;
- danh sách selected asset IDs;
- original/derived lineage;
- role;
- quality and confidence;
- critical region evidence;
- warnings;
- unresolved questions;
- user acknowledgements.

## Không truyền

- toàn bộ conversation;
- speculative product attributes;
- creative direction;
- camera/motion/cinematic choices;
- hidden reasoning;
- unapproved derived assets.

## Consumer behavior

T02 phải validate schema và compatibility. T02 không sửa payload gốc. Nếu vùng critical vẫn không đủ evidence, T02 gửi revision request về T01 hoặc yêu cầu human review.

## Versioning

AssetReport v1.x tương thích khi field mới optional. Breaking changes tăng major version. T01 phải giữ capability đọc ít nhất major version hiện tại; migration không được âm thầm thay đổi meaning.
