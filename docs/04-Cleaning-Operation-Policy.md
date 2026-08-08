# 04 — Cleaning Operation Policy

## 1. Operation catalog

| Operation | Ý nghĩa |
|---|---|
| none | Giữ nguyên byte/asset hoặc chỉ tạo preview. |
| crop | Crop có bảo toàn critical regions và lưu crop box. |
| straighten | Chỉnh nghiêng nhẹ; không biến đổi phối cảnh mạnh. |
| exposure_balance | Cân vùng sáng/tối cục bộ hoặc toàn cục trong ngưỡng. |
| white_balance | Giảm ám màu khi có đủ bằng chứng. |
| background_cleanup | Làm sạch nhiễu nền mà không xóa vật thuộc sản phẩm. |
| denoise | Giảm nhiễu có kiểm soát; bảo toàn texture. |
| sharpen | Tăng độ nét nhẹ; không sinh đường may/logo giả. |
| mask | Tạo mask tách chủ thể; không tự thay nền nếu chưa duyệt. |
| perspective_correction | Sửa méo nhẹ khi có thể xác định hình học. |
| request_reupload | Yêu cầu ảnh khác khi sửa không thể khôi phục evidence. |

## 2. Safe vs generative

### Deterministic / low-risk

- crop;
- straighten;
- metadata-safe resize;
- exposure balance trong ngưỡng;
- mild denoise;
- mild sharpen;
- mask generation không thay pixel nguồn.

### Potentially generative / high-risk

- inpainting;
- outpainting;
- reconstruction;
- logo/text recreation;
- removing objects touching the product;
- changing background while preserving fine edges;
- super-resolution that invents texture.

High-risk operations mặc định bị cấm trong Asset Cleaner v1. Nếu môi trường hỗ trợ và dự án muốn bật sau này, cần capability flag, UI cảnh báo, approval riêng và post-edit validation nghiêm ngặt. Tool Maker không được tự bật vì “kết quả đẹp hơn”.

## 3. Product preservation

Mọi edit phải bảo toàn:

- silhouette;
- neckline/collar;
- sleeve length và shape;
- buttons, zippers, drawstrings;
- pockets;
- seams/stitching có thể quan sát;
- logo/text;
- pattern density và placement;
- base color và secondary colors;
- phụ kiện hiện hữu;
- relative scale;
- pose/identity nếu đó là model reference.

## 4. Không xóa vật thể mơ hồ

Nếu một vật thể có thể là accessory hoặc phần của sản phẩm, operation phải dừng với `AC_BACKGROUND_OBJECT_AMBIGUOUS`. Ví dụ mũ cói, dây rút, thắt lưng, túi, vòng tay hoặc props gần người mẫu không được tự xóa.

## 5. Approval semantics

Approval phải gắn với:

- asset version;
- exact operations;
- exact parameters;
- timestamp;
- user action;
- capability/model identifier;
- plan hash.

Thay đổi bất kỳ operation/parameter nào làm approval cũ hết hiệu lực.
