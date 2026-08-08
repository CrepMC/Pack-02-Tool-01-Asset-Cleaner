# 10 — Performance and Storage

## Performance goals

- preview ngay sau upload;
- analysis có progress theo asset;
- batch không khóa toàn UI;
- không giữ full-resolution pixels trong state React lâu hơn cần thiết;
- revoke object URL khi asset bị remove;
- cancel job có hiệu lực;
- lazy load thumbnails;
- debounce expensive recomputation;
- cache analysis theo asset hash + analysis version;
- không cache approval cho plan khác.

## Storage

- original asset immutable;
- derived asset có version;
- report có checksum;
- temporary preview có TTL;
- không ghi base64 khổng lồ vào JSON artifact;
- reference file bằng media ID/path do môi trường cung cấp;
- cleanup orphan derived assets theo policy.

## Prompt/code budget

Tool Maker phải ưu tiên modular files và schema thay vì nhét mọi logic vào `App.tsx`. Không copy cùng rule vào nhiều component. Shared constants và validators phải nằm trong module riêng.
