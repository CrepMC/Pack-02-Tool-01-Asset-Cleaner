# 07 — Error Catalog

| Code | Severity | Điều kiện | Recovery |
|---|---|---|---|
| AC_ASSET_MISSING | BLOCKER | Không có asset bắt buộc. | Yêu cầu tải asset. |
| AC_UNSUPPORTED_MEDIA | BLOCKER | Định dạng hoặc media type không hỗ trợ. | Nêu định dạng chấp nhận; không tự chuyển đổi âm thầm. |
| AC_FILE_CORRUPT | BLOCKER | Không đọc được file. | Yêu cầu tải lại. |
| AC_ROLE_UNRESOLVED | BLOCKER | Không xác định được vai trò asset quan trọng. | Yêu cầu người dùng chọn role. |
| AC_PRIMARY_PRODUCT_AMBIGUOUS | BLOCKER | Có nhiều ứng viên sản phẩm chính. | Bắt buộc người dùng chọn. |
| AC_CRITICAL_REGION_BLOCKED | BLOCKER | Vùng quan trọng bị che khuất. | Yêu cầu ảnh khác; không inpaint giả. |
| AC_CRITICAL_REGION_CROPPED | BLOCKER | Chi tiết khóa bị crop. | Yêu cầu ảnh khác hoặc xác nhận giới hạn. |
| AC_RESOLUTION_TOO_LOW | BLOCKER | Độ phân giải vùng sản phẩm không đủ. | Yêu cầu nguồn tốt hơn; upscale chỉ là preview và phải ghi chú. |
| AC_COLOR_UNRELIABLE | REVIEW | Ánh sáng/white balance khiến màu không đáng tin. | Đánh dấu unknown hoặc yêu cầu ảnh chuẩn màu. |
| AC_REFERENCE_CONFLICT | BLOCKER | Nhiều ảnh tham chiếu mâu thuẫn. | Hiển thị xung đột, yêu cầu xác nhận priority. |
| AC_EDIT_NOT_APPROVED | BLOCKER | Có lệnh sửa nhưng chưa được duyệt. | Dừng trước generation/edit call. |
| AC_EDIT_OUTPUT_DRIFT | BLOCKER | Asset sửa đổi làm biến dạng sản phẩm. | Hủy derived asset, quay lại bản gốc. |
| AC_BACKGROUND_OBJECT_AMBIGUOUS | REVIEW | Không rõ vật thể thuộc sản phẩm hay nền. | Không xóa; yêu cầu xác nhận. |
| AC_SCHEMA_INVALID | BLOCKER | Artifact không pass JSON Schema. | Không export; hiển thị path lỗi. |
| AC_CAPABILITY_UNAVAILABLE | BLOCKER | SDK/model hiện tại không hỗ trợ thao tác. | Giữ analysis report, tắt nút sửa tương ứng. |
| AC_OPERATION_TIMEOUT | RETRYABLE | Thao tác quá thời gian. | Retry có giới hạn, không lặp vô hạn. |
| AC_STORAGE_QUOTA | BLOCKER | Không đủ quota/storage. | Cho phép export report; hướng dẫn giải phóng tài nguyên. |
| AC_USER_CANCELLED | INFO | Người dùng hủy. | Xóa pending operation, giữ asset gốc. |

## Error response format

```json
{
  "code": "AC_CRITICAL_REGION_CROPPED",
  "severity": "BLOCKER",
  "asset_id": "asset_...",
  "path": "$.assets[0].quality.crop_safety",
  "message_vi": "Ảnh đã cắt mất vùng quan trọng của sản phẩm.",
  "technical_detail": "bottom_hem not observable",
  "recoverable": true,
  "recovery_actions": ["replace_asset", "acknowledge_limited_scope"]
}
```

User-facing message phải cụ thể, không đổ lỗi cho người dùng và không tuyên bố đã sửa khi operation thất bại.
