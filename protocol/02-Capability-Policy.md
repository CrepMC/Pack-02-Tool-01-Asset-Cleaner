# Capability Policy

Tool Maker phải tạo registry runtime thay vì giả định SDK.

```json
{
  "analysis": {"available": true, "provider": "current_runtime"},
  "deterministic_crop": {"available": true},
  "denoise": {"available": false, "reason": "not exposed by current tool runtime"},
  "generative_edit": {"available": true, "requires_explicit_approval": true},
  "structured_output": {"available": true, "schema_validation": "local"}
}
```

Nếu capability false:

- disable UI;
- không gọi API giả;
- không báo success;
- vẫn cho export analysis/report;
- nêu manual alternative nếu phù hợp.
