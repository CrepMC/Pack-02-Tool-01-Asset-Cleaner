# Asset Cleaner Handoff Protocol

Envelope theo Pack 1 với:

- source_tool: `T01_ASSET_CLEANER`;
- target_tool: `T02_PRODUCT_DNA`;
- artifact_type: `AssetReport`;
- payload: AssetReport v1.0.0;
- integrity: SHA-256 của canonical JSON.

Acknowledgement: ACCEPTED, REJECTED, NEEDS_MIGRATION hoặc NEEDS_HUMAN_REVIEW.

Consumer không được sửa payload. Mọi yêu cầu bổ sung evidence phải tạo revision request với JSON path, code và expected action.
