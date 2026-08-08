# 03 — Asset Quality Model

## 1. Các dimension

| ID | Tên | Ý nghĩa | Ràng buộc |
|---|---|---|---|
| resolution | Độ phân giải hữu dụng | Đủ pixel tại vùng sản phẩm quan trọng, không chỉ kích thước canvas tổng. | Không tự phóng đại chi tiết không tồn tại. |
| sharpness | Độ nét | Biên đường may, logo, cổ áo, mép túi và texture có thể quan sát. | Phân biệt motion blur, defocus và nén ảnh. |
| exposure | Phơi sáng | Không cháy sáng, không mất vùng tối, màu sản phẩm còn đọc được. | Không đổi màu để “đẹp hơn”. |
| white_balance | Cân bằng trắng | Màu trung tính hợp lý, không ám màu làm sai sản phẩm. | Chỉ đề xuất cân bằng; không xác nhận màu thật nếu thiếu chuẩn. |
| occlusion | Che khuất | Vùng khóa sản phẩm không bị tay, tóc, vật khác che quá mức. | Không tự xóa phụ kiện có thật. |
| crop_safety | An toàn crop | Không cắt mất cổ, tay áo, gấu áo, cạp quần, giày hoặc silhouette cần thiết. | Không crop chỉ để đẹp nếu làm mất evidence. |
| background_complexity | Độ phức tạp nền | Nền không nhập nhằng với biên sản phẩm và phù hợp role của asset. | Background reference có thể phức tạp nếu đó là ý đồ. |
| compression | Nén và artifact | Không block, ringing, banding, chroma bleed gây sai texture. | Không sharpen quá mức để che artifact. |
| perspective | Phối cảnh | Hình dạng không bị méo do góc quá cực đoan hoặc lens distortion. | Không sửa tỷ lệ cơ thể/sản phẩm tùy tiện. |
| color_readability | Khả năng đọc màu | Màu chính, phụ, pattern và vật liệu phân biệt được. | Không suy đoán mã màu chính xác khi không có chuẩn. |
| logo_readability | Khả năng đọc logo | Logo/nhãn nếu quan trọng phải đủ rõ và đúng hướng. | Không tạo lại chữ/logo bằng tưởng tượng. |
| edge_integrity | Toàn vẹn biên | Biên sản phẩm không hòa nền, răng cưa, mất chi tiết hoặc bị mask lỗi. | Không cắt vào vải/tóc/phụ kiện. |
| pose_suitability | Độ phù hợp tư thế | Tư thế cung cấp evidence đủ cho mục tiêu video. | Tool không biên đạo motion. |
| reference_consistency | Nhất quán tham chiếu | Các ảnh cùng sản phẩm không mâu thuẫn rõ ràng. | Mâu thuẫn phải chuyển review, không tự chọn. |

## 2. Score scale

- 90–100: rất tốt; không cần sửa.
- 75–89: dùng được; có thể có warning hoặc sửa nhẹ.
- 60–74: có rủi ro; cần review và thường phải sửa/tải lại.
- 0–59: không đủ điều kiện cho role quan trọng.

Score không phải trung bình đơn giản. Mỗi role có trọng số khác nhau. Ví dụ `background_complexity` cao không làm background fail nếu object inventory vẫn đọc được; ngược lại `critical_region_cropped` làm primary product fail dù average score cao.

## 3. Critical dimensions theo role

### primary_product

Critical: resolution, sharpness, exposure, color_readability, edge_integrity, crop_safety, occlusion, logo_readability khi logo là immutable.

### secondary_product

Critical: silhouette, color_readability, crop_safety và không bị lẫn với primary product.

### model_reference

Critical: face/identity visibility nếu cần giữ identity, body proportion visibility và không bị biến dạng.

### background

Critical: composition coverage, topology readability, object inventory, perspective và usable framing; nền không cần “đơn giản” nếu đó là reference chính.

### style_reference

Critical: mood/style clarity; không dùng làm source of truth cho product details.

### video_reference

Critical: playback/readability, shot continuity và motion visibility; T01 không phân tích motion semantics sâu.

## 4. Confidence

Mọi score có thể kèm confidence 0–1. Confidence thấp khi:

- chi tiết quá nhỏ;
- ảnh nén;
- lighting gây đổi màu;
- vật bị che;
- nhiều reference mâu thuẫn;
- model chỉ suy luận gián tiếp.

Confidence thấp ở field critical không được tự động normalize thành “đúng”. Nó phải tạo warning/blocker hoặc review.
