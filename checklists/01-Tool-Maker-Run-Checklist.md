# Tool Maker Run Checklist

- [ ] Gửi đúng Prompt 1 trước.
- [ ] Tool Maker không xóa code/tính năng ngoài scope.
- [ ] Không hard-code API không tồn tại.
- [ ] UI analysis hoạt động khi edit capability unavailable.
- [ ] Không có generation/edit call trước explicit approval.
- [ ] Asset gốc immutable.
- [ ] State machine guards tồn tại.
- [ ] Schema validator chạy trước export.
- [ ] Mobile và keyboard flow kiểm tra được.
- [ ] Gửi Prompt 2 chỉ sau khi Prompt 1 pass.
- [ ] Gửi Prompt 3 chỉ sau khi Prompt 2 pass.
