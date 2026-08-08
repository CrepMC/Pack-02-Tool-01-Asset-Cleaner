# PROMPT 03 — PRODUCTION HARDENING, HANDOFF, TESTING AND RELEASE

> Chỉ gửi prompt này sau khi Prompt 1 và Prompt 2 compile, test và thao tác approval-gated hoạt động đúng. Đây là bước 3/3.

## CONTEXT

T01 Asset Cleaner đã có UI, state machine, analysis engine, cleaning plan, explicit approval, derived asset và post-edit validation. Bây giờ cần harden thành tool độc lập có thể dùng lâu dài và liên kết với T02 Product DNA bằng artifact contract, không shared memory. Không mở rộng domain sang creative/video generation.

## PRIMARY GOAL

Hoàn thiện:

1. Schema validation đầy đủ.
2. Semantic/cross-state validation.
3. Error recovery và bounded retries.
4. Capability/version registry.
5. Handoff envelope T01→T02.
6. Audit/lineage.
7. Performance, cache và cancellation.
8. Security/privacy.
9. Accessibility/responsive polish.
10. Unit/integration/e2e/regression tests.
11. Export/import/report UX.
12. Release diagnostics và documentation trong app.

## PRE-HARDENING AUDIT

Trước sửa, chạy build/typecheck/lint/test hiện tại. Ghi baseline. Kiểm tra:

- component nào quá lớn;
- duplicate rules;
- provider call nằm sai layer;
- state transition không guard;
- stale closure/race condition;
- object URL leak;
- cache không version;
- JSON export thiếu validation;
- error swallowed;
- retry loop;
- mobile overflow;
- approval có thể bypass;
- derived asset có thể handoff khi chưa approved.

Sửa theo mức tối thiểu cần thiết; không refactor unrelated code.

## SCHEMA VALIDATION

Đưa các schema Pack 2 vào project hoặc mô hình tương đương. Validate:

- AssetCleanerConfig;
- AssetAnalysis;
- CleaningPlan;
- ApprovalRecord;
- DerivedAsset;
- AssetReport;
- HandoffEnvelope.

Validation chạy:

1. ngay khi import cached artifact;
2. sau provider output;
3. trước state commit quan trọng;
4. trước export;
5. trước handoff.

Error phải trả JSON path. Không silently drop field lạ. `additionalProperties=false` cho contract chính. Nếu runtime structured output hỗ trợ schema, vẫn phải local validate.

## SEMANTIC VALIDATORS

Implement validators độc lập:

- exactlyOnePrimaryProduct;
- allSelectedAssetsExist;
- sourceHashMatches;
- planHashMatchesApproval;
- approvalActiveAndUnconsumed;
- noBlockersForApproved;
- derivedLineageComplete;
- derivedValidationPass;
- readinessConsistentWithIssues;
- operationSupported;
- noForbiddenHighRiskOperation;
- roleMediaCompatibility;
- cacheVersionCompatible;
- handoffTargetCorrect.

Mỗi validator trả code, path, severity, message và suggested action.

## HANDOFF ENVELOPE

Tạo chức năng “Send to Product DNA” chỉ bật khi report APPROVED. Envelope:

```json
{
  "envelope_version": "1.0.0",
  "message_id": "msg_uuid",
  "project_id": "project_uuid",
  "run_id": "run_uuid",
  "source_tool": "T01_ASSET_CLEANER",
  "target_tool": "T02_PRODUCT_DNA",
  "created_at": "ISO-8601",
  "artifact_type": "AssetReport",
  "artifact_id": "art_uuid",
  "artifact_version": "1.0.0",
  "schema_version": "1.0.0",
  "input_artifact_ids": [],
  "payload": {},
  "warnings": [],
  "unresolved": [],
  "lineage": {"parent_run_ids": [], "supersedes": null},
  "integrity": {"canonical_json_sha256": "..."}
}
```

Không truyền chat transcript. Không truyền hidden reasoning. Không truyền raw base64 hoặc temporary token. Nếu T02 connector không tồn tại trong runtime, cho export/copy JSON rõ ràng; không claim đã gửi.

## ACKNOWLEDGEMENT

Nếu có inter-tool connection, xử lý ACK:

- ACCEPTED;
- REJECTED;
- NEEDS_MIGRATION;
- NEEDS_HUMAN_REVIEW.

REJECTED không làm mất report. Hiển thị reason. Revision request phải chỉ path và expected action.

## IMPORT/EXPORT

Export options:

- AssetReport JSON;
- Handoff envelope JSON;
- human-readable Markdown summary;
- optional operation audit JSON.

Import:

- validate schema/version;
- never trust status blindly;
- verify integrity if hash present;
- map media refs only khi accessible;
- incompatible major → NEEDS_MIGRATION;
- không tự migrate breaking semantics;
- import không gọi edit/generation.

## VERSIONING

Tạo constants:

- TOOL_VERSION;
- ASSET_REPORT_SCHEMA_VERSION;
- ANALYZER_VERSION;
- OPERATION_ENGINE_VERSION;
- HANDOFF_VERSION.

Cache key gồm source hash + role + analyzer version + profile. Approval key gồm plan hash + source hash. Version change invalidates đúng phần, không xóa mọi thứ tùy tiện.

## CAPABILITY REGISTRY

Runtime registry phải hiển thị trong diagnostics. Không hard-code model. Có trạng thái:

- available;
- unavailable;
- available_with_limit;
- experimental;
- requires_user_approval.

Changelog/capability thay đổi không được làm tool crash. Analysis local vẫn hoạt động nếu edit provider unavailable.

## RETRY AND RECOVERY

- Analysis transient retry tối đa 2 lần với exponential backoff và jitter.
- Structured output repair tối đa 1 lần.
- Edit execution không tự retry nếu có khả năng tạo duplicate; chỉ retry khi provider xác nhận idempotency hoặc user bấm retry.
- Timeout có AbortSignal.
- Cancel ưu tiên hơn retry.
- Circuit breaker tạm dừng provider sau lỗi liên tiếp.
- Không loop Analyze→Edit→Analyze tự động.
- Mỗi failure hiển thị next action.

## CONCURRENCY AND RACE SAFETY

- Mỗi run/asset có request ID.
- Ignore stale result nếu asset hash/role/version đã đổi.
- Abort old analysis khi replace asset.
- Prevent double-click approval.
- Idempotency key cho edit.
- Derived result từ cancelled run không commit.
- Batch result merge theo asset ID/version, không theo array index.

## PERFORMANCE

- Worker/off-main-thread cho hash/image metrics nếu phù hợp.
- Thumbnail pipeline.
- Lazy decode.
- Progressive result.
- Concurrency limit configurable.
- Memoized selectors.
- Không serialize raw pixels.
- Cleanup Blob/ObjectURL.
- Avoid full app re-render khi progress một asset thay đổi.
- Virtualize asset list nếu nhiều asset.

Không tối ưu bằng cách hạ chất lượng source silently. Preview có thể resize nhưng original vẫn giữ.

## SECURITY AND PRIVACY

- redact secret/private URL khỏi log/export;
- no external network except approved runtime providers;
- no face identification;
- no sensitive trait inference;
- no EXIF location use by default;
- explicit delete/reset semantics;
- derived asset labeled edited;
- content moderation/errors xử lý rõ;
- no raw prompt/asset in telemetry unless user consent and platform policy permit.

## ACCESSIBILITY HARDENING

Test bằng keyboard và screen reader semantics. Dialog approval có focus trap, Escape hành xử an toàn, primary action không destructive. Progress announce có throttle. Error summary link tới asset/section. Compare control có accessible alternative mô tả textual findings.

## UX HARDENING

- Unsaved/invalidation warning khi replace asset.
- Stale analysis badge.
- Capability unavailable explanation.
- Approval modal liệt kê exact operations.
- No hidden automatic selections.
- Readiness badge giải thích gate.
- “Send to Product DNA” hiển thị artifact version và selected assets.
- User có thể xem report trước khi gửi.
- Không dùng misleading “Perfect” hoặc “100% preserved”.

## TEST SUITE

### Unit

- score/gate rules;
- critical blocker precedence;
- canonical serialization;
- hashes;
- schema validation;
- state transitions;
- approval guards;
- operation capability mapping;
- cache keys;
- stale result rejection.

### Integration

- upload→role→analyze→report;
- upload→analyze→plan→approve→edit→validate→derived review→report;
- cancel analysis;
- cancel edit;
- provider unavailable;
- invalid model JSON;
- reference conflict;
- handoff accepted/rejected/migration.

### E2E/manual

- desktop/tablet/mobile;
- keyboard-only;
- batch upload;
- corrupt/oversized file;
- cropped critical region;
- real accessory near background;
- logo unreadable;
- background complex;
- stale approval;
- network timeout;
- export/import.

### Regression

Pass toàn bộ acceptance matrix dưới đây.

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

## RELEASE DIAGNOSTICS

Thêm diagnostics panel hoặc developer view không lộ secret:

- tool version;
- schema versions;
- capability registry;
- cache counts;
- current state;
- blocker count;
- pending request IDs;
- last error codes;
- provider status;
- export validation status.

Có nút copy diagnostics text đã redact.

## DOCUMENTATION IN APP

Thêm “How this tool works” ngắn:

1. Upload và assign roles.
2. Analyze without changing files.
3. Review findings.
4. Approve selected cleaning only when needed.
5. Compare and approve derived asset.
6. Export/send AssetReport.

Nêu rõ tool không tự tạo video và không tự sửa ảnh.


## DOMAIN CONSTANTS TO IMPLEMENT

### Asset roles

| Role | Mô tả |
|---|---|
| primary_product | Sản phẩm chính; ưu tiên cao nhất; phải đủ rõ để T02 trích xuất Product DNA. |
| secondary_product | Sản phẩm phụ/companion; không được lấn sản phẩm chính. |
| model_reference | Nhân vật/người mẫu; dùng để giữ identity và tỷ lệ nhìn thấy. |
| background | Không gian/bối cảnh; không dùng làm nguồn sự thật về outfit. |
| style_reference | Tham chiếu mỹ thuật; chỉ ảnh hưởng mood, không ghi đè sản phẩm. |
| video_reference | Tham chiếu hành vi hoặc nhịp; Asset Cleaner chỉ đánh giá chất lượng và khả năng dùng. |

### Quality dimensions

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

### Allowed operation vocabulary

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

### Error catalog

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


## ACCEPTANCE GATES FOR RELEASE

Release chỉ pass khi:

- build/typecheck/lint pass;
- schema tests pass;
- no-auto-edit regression pass;
- approval bypass test pass;
- original immutability pass;
- accessory ambiguity test pass;
- critical crop gate pass;
- stale result/race tests pass;
- handoff validation pass;
- mobile/keyboard manual checks pass;
- known limitations documented.

Nếu một gate fail, báo fail, không tuyên bố production-ready.

## DO NOT

- Không thêm tool thứ hai vào cùng app logic.
- Không tự generate video.
- Không đổi Product DNA.
- Không auto-fix tất cả.
- Không retry edit mù.
- Không log raw media.
- Không export invalid JSON.
- Không gửi unapproved report.
- Không sửa payload tại consumer.
- Không hard-code model/version thiếu discovery.
- Không delete original khi reset derived.
- Không bỏ qua race/cancel.
- Không nói “đã hoàn hảo” nếu còn limitation.



## PRODUCTION FILE RESPONSIBILITY REVIEW

Sau hardening, file responsibilities nên rõ:

- schema files: contract, không chứa UI.
- validators: pure, deterministic, unit-testable.
- state machine/reducer: transitions và invalidation.
- services/orchestrator: async workflow.
- provider adapters: SDK boundary.
- storage: media refs/cache lifecycle.
- canonical JSON/hash: integrity.
- report/handoff builders: artifact creation.
- diagnostics: redacted state.
- components: presentation và user action.

Nếu một component vượt kích thước hợp lý hoặc chứa provider+schema+UI, tách nó. Không refactor chỉ vì style preference; tách theo risk và testability.

## ARTIFACT COMPATIBILITY MATRIX

Tạo bảng/code cho:

- Tool 1.0.x đọc AssetReport 1.0.x: supported.
- Tool 1.1.x đọc AssetReport 1.0.x: supported nếu optional fields.
- Tool 2.x đọc AssetReport 1.x: migration required nếu breaking.
- Unknown future minor: validate known fields, không silently accept semantics mới nếu enum unknown.
- Unknown major: NEEDS_MIGRATION.

Import artifact không được tự đánh status APPROVED chỉ vì JSON nói vậy; phải verify schema, integrity, source refs và local policy.

## CANONICALIZATION RULES

Document chính xác:

- UTF-8;
- object keys sorted lexicographically;
- arrays giữ semantic order;
- timestamps ISO-8601 UTC;
- không include undefined;
- null khác missing;
- number normalized không exponential nếu serializer policy yêu cầu;
- temporary URLs excluded/replaced by stable refs;
- hash lowercase hex SHA-256 nếu runtime hỗ trợ;
- nếu crypto unavailable, integrity status UNKNOWN và handoff phải cảnh báo, không fake hash.

## AUDIT EVENT MODEL

Event tối thiểu:

```text
run_created
asset_registered
asset_replaced
role_confirmed
analysis_requested
analysis_provider_called
analysis_validated
plan_created
plan_changed
approval_created
approval_invalidated
edit_requested
edit_provider_called
edit_cancelled
edit_completed
post_edit_validation_failed
candidate_approved
candidate_rejected
report_built
report_validated
report_approved
handoff_attempted
handoff_acknowledged
export_created
```

Mỗi event có event ID, run ID, asset ID nullable, timestamp, tool version, status, error code nullable và redacted metadata. Không log prompt/image raw.

## ERROR RECOVERY DETAIL

### Corrupt file

Card giữ vị trí và message; user có thể replace. Không retry decode vô hạn.

### Vision provider timeout

Retry bounded. Kết quả local còn. UI nêu remote dimensions UNKNOWN.

### Structured output invalid

Một repair request chỉ chứa schema error và original response reference nội bộ; không request chain-of-thought. Fail sau lần repair.

### Edit provider timeout

Không auto-resubmit nếu không có idempotency guarantee. Mark unknown completion nếu provider status không rõ và yêu cầu user kiểm tra/retry có chủ ý.

### Storage quota

Không xóa asset cũ âm thầm. Cho user chọn cleanup/export report.

### Handoff unavailable

Giữ APPROVED report, cho download/copy envelope. Nút không được ghi “Đã gửi”.

### Integrity mismatch

Reject import/handoff; không normalize rồi hash lại để che mismatch.

## CACHE POLICY DETAIL

Cache analysis key:

```text
sha256(source bytes or stable media content id)
+ confirmed role
+ analysis profile
+ analyzer version
+ relevant capability version
```

Không đưa UI language vào key nếu chỉ message được localize sau. Nếu provider output chứa localized message lẫn semantic, document key accordingly.

Cache derived operation không dùng như edit retry trừ khi exact source hash, plan hash, provider version và operation engine version khớp. User approval vẫn cần nếu run mới và policy yêu cầu.

## ABORT/CANCEL SEMANTICS

- Cancel analysis: abort requests, mark cancelled, preserve previous valid analysis nếu có.
- Cancel edit trước provider call: no call, approval cancelled hoặc vẫn active theo explicit policy; ưu tiên invalid để tránh accidental later run.
- Cancel edit sau call: abort nếu provider hỗ trợ; result đến muộn không commit.
- Cancel batch: completed results stay; pending cancel.
- Reset project: separate from cancel; confirmation.

Test late result arriving after source replacement.

## CIRCUIT BREAKER

Provider circuit breaker có:

- failure threshold;
- cooldown;
- half-open probe;
- user-visible status;
- manual retry;
- không block local analysis/export.

Không tự chuyển sang provider khác không được khai báo, vì có thể thay privacy/cost/quality.

## COST/QUOTA TRANSPARENCY

Nếu runtime cung cấp cost/credit/quota:

- hiển thị trước operation có chi phí;
- không chạy analysis nhiều lần do re-render;
- cache hợp lệ;
- batch confirmation nếu nhiều calls;
- quota error rõ;
- không hứa miễn phí.

Nếu runtime không cung cấp cost, không bịa estimate.

## RELEASE TEST DATA POLICY

Fixtures không chứa dữ liệu cá nhân thật nếu không cần. Dùng synthetic/local placeholders. Không commit private signed URLs. Large media test có thể dùng generated buffer/local fixture description thay vì binary nặng trong source repo.

## ACCESSIBILITY TEST CASES

- Tab order từ upload đến export.
- Screen reader đọc asset name, role, score, severity.
- Dialog approval focus trap và focus return.
- Error summary focus khi submit fail.
- Overlay critical region có textual equivalent.
- Compare slider có keyboard arrows và labels.
- Progress không announce mỗi frame.
- Disabled action có accessible reason.
- Color-blind users vẫn phân biệt PASS/WARN/FAIL bằng icon/text.

## MOBILE TEST CASES

- Upload từ photo library.
- 320px width không overflow.
- Sticky footer không che last issue.
- Full-screen approval modal scroll được.
- Zoom/pan không chặn scroll toàn trang ngoài canvas.
- Long Vietnamese text wrap.
- Safe area bottom.
- Batch asset cards usable.

## HANDOFF SAMPLE VALIDATION

Tạo fixture hợp lệ và invalid:

1. Valid READY report.
2. READY_WITH_WARNINGS + acknowledgement.
3. NOT_READY nhưng cố handoff → reject.
4. APPROVED status nhưng blocker tồn tại → semantic fail.
5. Hash mismatch → reject.
6. Unknown major schema → NEEDS_MIGRATION.
7. Missing selected media ref → NEEDS_HUMAN_REVIEW.
8. Derived asset unapproved → reject.

## RELEASE REPORT REQUIREMENTS

Tool Maker phải tạo báo cáo cuối không phóng đại. Báo:

- exact tests đã chạy;
- exact tests chưa chạy;
- capability thực tế;
- disabled feature;
- manual browser/device checks;
- schema version;
- build hash nếu có;
- known race/storage/model limitations;
- migration notes;
- rollback path.

Nếu chỉ chạy typecheck mà chưa E2E, không được ghi “all tests pass”.

## ROLLBACK PLAN

- Feature flag để tắt edit engine và giữ analysis-only.
- Provider adapter có thể disable độc lập.
- Schema/report export vẫn hoạt động.
- Không rollback bằng cách xóa asset/report người dùng.
- Versioned migration có thể quay lại đọc artifact cũ.
- Document file changes để restore.

## FINAL SELF-AUDIT QUESTIONS

Trước release, trả lời bằng evidence:

1. Có đường nào gọi edit mà không có explicit user click không?
2. Có đường nào APPROVED khi blocker tồn tại không?
3. Có đường nào handoff unapproved derived asset không?
4. Có stale async result commit được không?
5. Có object URL leak không?
6. Có raw asset/prompt trong log không?
7. Có hard-coded model/API thiếu discovery không?
8. Có accessory ambiguous bị xóa không?
9. Có critical crop được hallucinate không?
10. Có import invalid hash được chấp nhận không?
11. Có mobile/keyboard blocker không?
12. Có retry loop hoặc double charge risk không?

Nếu chưa chứng minh được, release gate tương ứng phải FAIL hoặc MANUAL REVIEW, không tự PASS.




## PRODUCTION QUALITY BUDGETS

Đặt budgets cấu hình thay vì hard-code rải rác:

- maximum concurrent analyses;
- maximum bounded retries;
- analysis timeout;
- edit timeout;
- thumbnail dimension;
- cache entry count/TTL;
- maximum diagnostics events retained;
- maximum unresolved warnings before review;
- maximum asset count per run theo runtime;
- maximum JSON artifact size không gồm media bytes.

Khi vượt budget, degrade rõ ràng: queue, paginate, evict cache hoặc yêu cầu chia batch. Không silently skip asset.

## LOCALIZATION AND STABLE MACHINE CODES

Machine codes/schema keys dùng tiếng Anh ổn định; UI message có thể tiếng Việt. Không dùng translated label làm enum hoặc hash. Export có thể chứa `message_vi` và optional `message_en`, nhưng logic dựa trên code.

## SUPPORTABILITY

Mỗi lỗi production cần đủ diagnostics để người dùng báo lại mà không gửi ảnh riêng tư:

- error code;
- tool/schema/analyzer version;
- state;
- capability status;
- redacted request ID;
- timestamp;
- whether retry is safe;
- suggested recovery.

Nút copy diagnostics phải loại filename nhạy cảm, URL, token và raw provider response.

## RELEASE ARTIFACTS

Ngoài code, Tool Maker phải cập nhật hoặc tạo:

- feature README;
- schema version file;
- error code catalog;
- test report;
- known limitations;
- migration note;
- manual QA checklist;
- change summary;
- rollback instructions.

Không cần tạo tài liệu hàng trăm trang trong app, nhưng repository phải đủ để tool tiếp theo hiểu contract.

## FINAL PRODUCTION INVARIANTS

Các invariant sau phải được assertion/test:

1. Original asset never overwritten.
2. Analysis never edits.
3. Edit requires active exact approval.
4. Stale approval never executes.
5. Critical drift never auto-approves.
6. Blocker prevents approved handoff.
7. Unsupported capability never reports success.
8. Ambiguous accessory is preserved.
9. Missing evidence is never hallucinated.
10. Handoff contains artifact, not conversation memory.
11. Invalid schema never exports as valid.
12. Late async result never replaces newer state.
13. Cancelled operation never commits.
14. Retry is bounded.
15. Logs contain no raw private media.

Nếu implementation không thể đảm bảo một invariant do hạn chế runtime, feature liên quan phải disable và limitation phải hiển thị; không bỏ assertion rồi tiếp tục.


## FINAL RESPONSE FORMAT

1. `PRE-HARDENING BASELINE`.
2. `FILES CREATED`.
3. `FILES MODIFIED`.
4. `SCHEMAS/VALIDATORS`.
5. `HANDOFF IMPLEMENTATION`.
6. `RETRY/CANCEL/RACE SAFETY`.
7. `PERFORMANCE AND STORAGE`.
8. `SECURITY/PRIVACY`.
9. `ACCESSIBILITY`.
10. `TEST RESULTS` từng suite.
11. `RELEASE GATES` PASS/FAIL.
12. `KNOWN LIMITATIONS`.
13. `MANUAL STEPS`.

Không trả lời chung chung. Nếu không chạy được test nào, nói rõ test đó chưa chạy và lý do.
