# Acceptance Tests

| Test | Given | When | Then |
|---|---|---|---|
| AC-T001 | Upload một ảnh sản phẩm hợp lệ | Người dùng gán primary_product | Tool hiển thị preview, metadata và trạng thái ANALYZED; không tạo ảnh mới. |
| AC-T002 | Chưa bấm xác nhận sửa | Tool đề xuất crop/denoise | Không có lời gọi generation/edit; derived_asset_id vẫn null. |
| AC-T003 | Người dùng bấm Approve selected operations | Operation plan hợp lệ | Tool chỉ thực hiện đúng operations đã chọn, lưu lineage và cho so sánh before/after. |
| AC-T004 | Ảnh có cổ áo bị crop | Phân tích | readiness=NOT_READY và code AC_CRITICAL_REGION_CROPPED. |
| AC-T005 | Ảnh có mũ/phụ kiện thật | Nền rối | Tool không tự xóa mũ/phụ kiện; đánh dấu ambiguous nếu không rõ. |
| AC-T006 | Hai ảnh cùng áo có màu khác nhau | Phân tích batch | Tool tạo AC_REFERENCE_CONFLICT và yêu cầu user chọn reference priority. |
| AC-T007 | Người dùng hủy trong lúc đang sửa | Cancel | Pending job bị vô hiệu, bản gốc còn nguyên, không emit approved report. |
| AC-T008 | Edit output thay neckline | Post-edit validation | Derived asset bị reject; không cho dùng downstream. |
| AC-T009 | Background asset phức tạp nhưng rõ | Role=background | Không đánh fail chỉ vì background_complexity cao; đánh theo khả năng sử dụng. |
| AC-T010 | Logo quá nhỏ để đọc | Phân tích | logo_readability thấp; không tự tái tạo chữ. |
| AC-T011 | Ảnh có metadata thiếu | Phân tích | Tool vẫn xử lý bằng observed properties và warnings, không bịa EXIF. |
| AC-T012 | Schema version không tương thích | Import report | Tool trả NEEDS_MIGRATION, không sửa payload gốc. |
| AC-T013 | Viewport mobile | Mở tool | Upload, review và approve vẫn dùng được; không overflow ngang. |
| AC-T014 | Keyboard only | Đi qua UI | Mọi control có focus, label, trạng thái và shortcut hợp lý. |
| AC-T015 | Operation không được hỗ trợ | Capability registry tắt | UI disable control và nêu lý do, không giả vờ đã sửa. |
