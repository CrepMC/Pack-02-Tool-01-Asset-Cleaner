# 12 — Known Limits and Non-Claims

Asset Cleaner không thể khôi phục chắc chắn chi tiết chưa từng xuất hiện trong pixel nguồn. Upscaling/sharpening không biến ảnh thiếu evidence thành nguồn sự thật. Color inference không đáng tin nếu ánh sáng, màn hình, compression hoặc white balance không được kiểm soát. Background cleanup có thể làm hỏng biên vải/tóc/phụ kiện; do đó phải review. Tool không tuyên bố “giữ nguyên 100%” nếu không có phép đo phù hợp; thay vào đó báo confidence và limitations.

Các capability của Google Flow và model có thể thay đổi. Tool phải dùng capability registry và feature detection thay vì tên model hard-code. Nếu một API không tồn tại, AI Tool Maker phải giữ phần analysis hoạt động và đánh dấu operation unavailable.
