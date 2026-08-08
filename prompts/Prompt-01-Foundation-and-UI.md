# PROMPT 01 — FOUNDATION, UI, STATE AND NON-DESTRUCTIVE BASELINE

> Gửi nguyên văn prompt này cho AI của Google Flow Tool Maker. Đây là bước 1/3. Không gộp với Prompt 2 hoặc Prompt 3.

## CONTEXT

Bạn đang sửa một project Google Flow custom tool để tạo **một tool độc lập** tên **Asset Cleaner**, ID `T01_ASSET_CLEANER`. Tool này là bước đầu của pipeline 9 tool. Nó nhận ảnh/video tham chiếu thô, kiểm tra chất lượng, gán role và tạo nền tảng cho việc chuẩn hóa asset. Tool kế tiếp là Product DNA, nhưng ở bước này KHÔNG tích hợp logic Product DNA, Creative Director, Camera, Motion, Environment, Cinematic, QA Video hoặc Prompt Optimizer.

Project phải hoạt động trong một app duy nhất, code modular, ít duplication, responsive và không làm hỏng tính năng hiện có. Trước khi sửa, hãy tự kiểm tra cây file, component, state, dependency và SDK/capability thực sự có trong runtime. Không được phát minh tên API, model, component hoặc file. Nếu project hiện tại khác cấu trúc dự kiến, hãy map yêu cầu vào cấu trúc đang có và báo rõ mapping trong kết quả.

Quan trọng tuyệt đối: **Tool mặc định chỉ phân tích. Không được tự động tạo ảnh, sửa ảnh, inpaint, outpaint, thay nền, upscale hoặc gọi bất kỳ generation/edit API nào khi người dùng mới upload hoặc bấm Analyze.** Chỉ những bước sau Prompt 2 mới có execution logic, và kể cả lúc đó vẫn phải có explicit approval. Trong Prompt 1, không triển khai auto-edit.

## PRIMARY GOAL

Xây nền tảng production-ready cho T01 gồm:

1. Kiến trúc module độc lập.
2. Upload và quản lý nhiều asset.
3. Gán role rõ ràng.
4. Preview chất lượng cao nhưng tối ưu bộ nhớ.
5. State machine có guards.
6. Non-destructive analysis placeholder có interface chuẩn.
7. Quality report UI.
8. Operation recommendation UI nhưng chưa thực thi edit.
9. Review/approval UX rõ ràng.
10. Export artifact placeholder theo schema.
11. Accessibility, responsive và failure states.
12. Regression guard chống auto-generate.

## NON-GOALS

- Không tạo video.
- Không viết final video prompt.
- Không nhận dạng chi tiết thời trang như nguồn sự thật cuối.
- Không chọn creative style, camera, lens, motion hoặc lighting.
- Không xóa phụ kiện vì cho là thừa.
- Không làm background replacement.
- Không chỉnh pixel trong Prompt 1.
- Không dùng API bên ngoài hoặc thêm dependency nặng nếu không cần.
- Không thay toàn bộ App nếu có thể tích hợp module.
- Không đổi UI theme chung ngoài phạm vi tool.

## MANDATORY DISCOVERY BEFORE CODING

Trước khi viết code:

1. Liệt kê file hiện tại liên quan upload, media, sidebar, state và result panel.
2. Xác định component library có sẵn.
3. Xác định cách runtime đại diện uploaded media: File, Blob, media ID, URL hay object khác.
4. Xác định API analysis/multimodal có thực sự khả dụng hay chưa.
5. Xác định local validation library có sẵn; nếu không có, dùng validator nhẹ tự viết và không kéo dependency không cần thiết.
6. Xác định framework/build system.
7. Xác định storage/quota API nếu có.
8. Chỉ sau discovery mới tạo implementation plan.

Nếu thiếu capability, vẫn xây UI và local state với capability flag `available:false`. Không giả lập success.

## FILE ARCHITECTURE

Ưu tiên tạo module mới tương đương:

```text
features/asset-cleaner/
  AssetCleanerPanel.tsx
  AssetLibrary.tsx
  AssetCard.tsx
  AssetRoleSelector.tsx
  AssetPreviewCanvas.tsx
  QualityReportPanel.tsx
  QualityDimensionRow.tsx
  CriticalRegionOverlay.tsx
  OperationPlanPanel.tsx
  ApprovalFooter.tsx
  assetCleanerTypes.ts
  assetCleanerState.ts
  assetCleanerReducer.ts
  assetCleanerSelectors.ts
  assetCleanerConstants.ts
  assetCleanerValidation.ts
  assetCleanerCapability.ts
  assetCleanerStorage.ts
  assetCleanerUtils.ts
```

Tên file có thể thay đổi theo convention project, nhưng trách nhiệm phải tách. Không nhét toàn bộ logic vào `App.tsx`. `App.tsx` chỉ import/mount module và giữ orchestration cấp cao nếu cần.

## DATA TYPES

Tạo type rõ ràng cho:

- AssetRole;
- MediaType;
- AssetSource;
- AssetRecord;
- AssetMetadata;
- AssetQualityDimension;
- QualityFinding;
- CriticalRegion;
- RecommendedOperation;
- CapabilityRecord;
- AssetCleanerState;
- AssetCleanerAction;
- AssetCleanerStatus;
- ValidationResult;
- ArtifactStatus.

Asset gốc phải immutable về mặt logic. Mọi update metadata tạo object mới; không mutate File/Blob hoặc source media.

## STATE MACHINE

Implement states:

`EMPTY`, `ASSETS_LOADED`, `ROLE_REVIEW`, `ANALYZING`, `ANALYSIS_READY`, `PLAN_REVIEW`, `AWAITING_EDIT_APPROVAL`, `EDITING`, `POST_EDIT_VALIDATION`, `DERIVED_REVIEW`, `REPORT_REVIEW`, `APPROVED`, `HANDED_OFF`, `NOT_READY`, `CANCELLED`, `FAILED`, `SUPERSEDED`.

Trong Prompt 1, states từ `AWAITING_EDIT_APPROVAL` trở đi có thể tồn tại trong type nhưng chưa được phép gọi edit. Guard bắt buộc:

- EMPTY chỉ sang ASSETS_LOADED khi ít nhất một asset valid.
- Analyze chỉ bật khi role validation pass.
- Chỉ một primary_product.
- Mọi thay đổi role/source invalidates analysis cũ.
- Không thể APPROVED khi blocker > 0.
- Không thể HANDED_OFF khi chưa APPROVED.
- Không được tự chuyển sang EDITING.
- Hành động `EXECUTE_EDITS` trong Prompt 1 phải bị reject bằng code `AC_EDIT_NOT_APPROVED` hoặc capability unavailable.

## UPLOAD CONTRACT

Hỗ trợ upload theo capability runtime, tối thiểu ảnh phổ biến. Nếu video reference được hỗ trợ thì nhận video nhưng chỉ đọc metadata/preview ở Prompt 1. Yêu cầu:

- validate media type;
- validate file readable;
- giới hạn size dựa trên runtime, không hard-code số sai; config có default và UI nêu rõ;
- tạo stable asset ID;
- tính source hash khi khả thi;
- tạo object URL và revoke đúng lúc;
- không lưu base64 vào app state nếu không cần;
- chống duplicate bằng hash nhưng không tự xóa duplicate;
- cho replace/remove có confirmation nếu đã có analysis;
- drag-and-drop và file picker;
- keyboard support;
- error per file, không làm batch fail toàn bộ nếu một file lỗi.

## ROLE ASSIGNMENT

Roles bắt buộc theo catalog. UI có suggested role nhưng user-confirmed role là authority. Nếu có nhiều ứng viên primary product, không tự chọn. Hiển thị lỗi `AC_PRIMARY_PRODUCT_AMBIGUOUS`. Nếu role chưa rõ, giữ `unassigned` nội bộ nhưng không export nó như role hợp lệ.

Role card phải hiển thị mô tả ngắn để tránh nhầm background với style reference. Background không bị đánh fail vì “quá phức tạp” nếu chính nó là background reference.

## PREVIEW CANVAS

Tạo canvas/viewer với:

- fit, fill, 1:1;
- zoom 25–400%;
- pan;
- reset;
- metadata overlay optional;
- critical region overlay placeholder;
- no pixel mutation;
- high-resolution rendering có giới hạn;
- thumbnail riêng;
- loading/error/empty states;
- reduced-motion;
- touch gestures nếu component hiện tại hỗ trợ.

Không dùng preview đã resize làm source of truth cho downstream. Lưu reference về original.

## QUALITY REPORT UI

Dùng quality dimensions được liệt kê bên dưới. Trong Prompt 1, tạo mock/local baseline analyzer chỉ cho những check deterministic có thể làm an toàn như kích thước pixel, aspect ratio, file read, alpha presence và metadata. Không giả vờ đã “nhìn hiểu” neckline nếu multimodal analysis chưa được nối.

Mỗi row hiển thị:

- score 0–100 hoặc UNKNOWN;
- confidence;
- PASS/WARN/FAIL/UNKNOWN;
- evidence summary;
- limitations;
- critical badge;
- expandable detail.

Overall score chỉ là summary. Một blocker không được bị average score che lấp.

## OPERATION PLAN UI — DISPLAY ONLY IN PROMPT 1

Tạo data model và UI cho recommended operations. Tuyệt đối không chạy operation. Mỗi operation có:

- type;
- selected=false mặc định, trừ `none`;
- reason;
- expected benefit;
- risk;
- capability availability;
- parameter summary;
- forbidden changes;
- requires approval.

Nút approval có thể hiển thị disabled với helper text “Editing engine will be enabled after domain implementation” trong Prompt 1. Không tạo workaround gọi generation API.

## APP INTEGRATION

- Mount Asset Cleaner ở vị trí hợp lý trong app.
- Giữ nguyên feature cũ.
- Nếu app hiện có MediaAssetSection, tái sử dụng upload primitives nhưng không trộn state không kiểm soát.
- Nếu có asset library chung, adapter hóa thay vì duplicate storage.
- Không rename/remove export công khai mà feature cũ đang dùng.
- Không sửa unrelated CSS.

## ACCESSIBILITY AND RESPONSIVENESS

Thực hiện đầy đủ specification trong pack: labels, focus, keyboard, screen reader, contrast, no color-only state, mobile stacking, sticky action footer không che nội dung, dialog focus trap và error summary.

## LOCAL PERSISTENCE

Nếu project có persistence: lưu metadata/state nhỏ, không lưu raw File vào JSON. Nếu không có: session-only và báo rõ. Không tự upload cloud. Cache analysis phải versioned; thay source hash hoặc analyzer version làm cache invalid.

## OBSERVABILITY

Tạo logger adapter không ghi raw bytes/private URLs. Event tối thiểu:

- asset_added;
- asset_removed;
- role_changed;
- analysis_started;
- analysis_completed;
- analysis_failed;
- operation_plan_viewed;
- export_attempted;
- validation_failed.

Không log nội dung ảnh hoặc token.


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


## FAILURE STATES

Implement error UI cho mọi error trong catalog có liên quan Prompt 1. Mỗi lỗi có code, user-friendly message, technical detail expandable, recoverable flag và action. Không dùng toast duy nhất cho blocker; blocker phải nằm trong report/card và error summary.

## ACCEPTANCE TESTS

Bắt buộc pass ít nhất các test: AC-T001, AC-T002, AC-T004, AC-T005, AC-T006, AC-T009, AC-T010, AC-T011, AC-T013, AC-T014, AC-T015. Đặc biệt viết regression test xác nhận upload/analyze không gọi create/edit API.

## DO NOT

- Không tạo ảnh.
- Không sửa ảnh.
- Không gọi API generation/edit.
- Không tự xóa mũ, túi, dây rút, trang sức, logo hoặc props.
- Không hard-code model name.
- Không claim 100% preservation.
- Không viết fake analyzer trả score cao cố định.
- Không dùng random score.
- Không gắn “READY” nếu check chưa chạy; dùng UNKNOWN.
- Không dùng toàn bộ chat làm state.
- Không overwrite original.
- Không thêm “magic prompt” vào UI.



## DETAILED COMPONENT RESPONSIBILITY CONTRACT

Không chỉ tạo tên file; hãy giữ ranh giới trách nhiệm dưới đây để Tool Maker không dồn mọi thứ vào một component:

### `AssetCleanerPanel`

- Là composition root của feature.
- Nhận project context và capability registry qua props hoặc adapter.
- Không trực tiếp decode image, gọi provider hoặc build JSON artifact.
- Chỉ nối các section, dispatch event và hiển thị state tổng.
- Không giữ duplicate state đã có trong reducer/store.

### `AssetLibrary`

- Quản lý danh sách card, selection và add/remove/replace UX.
- Không tự quyết định role cuối.
- Không tự analyze khi card mount.
- Batch selection phải rõ asset nào đang được tác động.

### `AssetCard`

- Hiển thị thumbnail, role, source/derived, file status, warning và blocker.
- Không render full-resolution image trong list.
- Không gọi `URL.createObjectURL` mỗi render.
- Không có side effect generation.

### `AssetRoleSelector`

- Hiển thị tất cả role hợp lệ và mô tả.
- Phân biệt suggested role với confirmed role.
- Khi đổi role, dispatch action invalidation có reason.
- Nếu user đổi primary product, yêu cầu xác nhận vì downstream report sẽ mất hiệu lực.

### `AssetPreviewCanvas`

- Chỉ hiển thị.
- Overlay critical region theo normalized coordinates.
- Tách viewport transform khỏi source dimensions.
- Không export preview bitmap làm source asset.
- Không có nút “Enhance” ngầm gọi edit; mọi action phải ở Operation Plan.

### `QualityReportPanel`

- Nhận analysis object đã validate.
- Không tự tính score bằng UI logic.
- Sort blocker trước, warning sau, pass cuối.
- Có filter theo severity/dimension.
- Có trạng thái “Not analyzed” khác “Pass”.

### `OperationPlanPanel`

- Chỉ hiển thị plan từ planner.
- Checkbox thay đổi selection trong draft plan, làm plan hash mới.
- Không tự chạy operation khi checkbox thay đổi.
- High-risk/unsupported operation phải disabled.
- Mọi parameter thay đổi làm approval cũ invalid.

### `ApprovalFooter`

- Đọc selector `canAnalyze`, `canApprovePlan`, `canExport`, `canHandoff`.
- Không tự suy luận guards rải rác.
- Nút destructive có wording cụ thể.
- Khi action bị disable, giải thích nguyên nhân gần control.

### Reducer/store

- Reducer pure.
- Provider result phải chứa request ID; stale result bị ignore.
- Không lưu Blob raw trong serializable store nếu architecture không phù hợp; dùng registry/reference.
- Không mutate nested asset object.
- Mọi invalidation phải ghi reason và timestamp.

## FIELD-LEVEL ASSET RECORD CONTRACT

Tạo `AssetRecord` tối thiểu có các nhóm field sau:

### Identity

- `assetId`: stable trong project.
- `sourceVersion`: tăng khi replace content.
- `sourceHash`: nullable nếu runtime không thể tính, nhưng phải có warning.
- `displayName`: sanitized, không dùng làm ID.
- `mediaType`: image/video.
- `mimeType`: observed từ file/runtime.
- `sourceRef`: media ID/path/object registry key, không phải base64.

### Role

- `suggestedRole` nullable.
- `suggestedRoleConfidence` nullable.
- `confirmedRole` nullable cho đến khi user xác nhận nếu ambiguous.
- `roleConfirmedBy`: user/system_rule/import.
- `roleConfirmedAt` nullable.

### Technical metadata

- pixel width/height;
- duration đối với video nếu có;
- orientation;
- file size;
- alpha channel known/unknown;
- color profile known/unknown;
- decode status;
- metadata limitations.

Không bịa EXIF, focal length hoặc color profile nếu runtime không cung cấp.

### Lifecycle

- source status;
- analysis status/version;
- active analysis ID;
- candidate derived IDs;
- selected derived ID nullable;
- warning count;
- blocker count;
- invalidation reason;
- created/updated timestamps.

## ACTION CONTRACT

Định nghĩa action rõ, ví dụ:

- `ADD_ASSETS_REQUESTED`;
- `ASSET_REGISTERED`;
- `ASSET_REJECTED`;
- `ROLE_SUGGESTED`;
- `ROLE_CONFIRMED`;
- `PRIMARY_PRODUCT_CHANGED`;
- `ANALYSIS_REQUESTED`;
- `ANALYSIS_SUCCEEDED`;
- `ANALYSIS_FAILED`;
- `ANALYSIS_CANCELLED`;
- `PLAN_CREATED`;
- `PLAN_SELECTION_CHANGED`;
- `APPROVAL_REQUESTED`;
- `APPROVAL_REJECTED_BY_GUARD`;
- `REPORT_BUILD_REQUESTED`;
- `REPORT_VALIDATED`;
- `REPORT_INVALID`;
- `RESET_ANALYSIS`.

Trong Prompt 1, action edit execution có thể khai báo nhưng handler phải chặn. Không để một generic action như `SET_STATE` bypass state machine.

## SELECTOR CONTRACT

Tạo selector để UI không duplicate logic:

- `selectConfirmedPrimaryProduct`;
- `selectUnassignedAssets`;
- `selectRoleConflicts`;
- `selectCanAnalyze`;
- `selectAnalysisProgress`;
- `selectCriticalBlockers`;
- `selectCanReviewPlan`;
- `selectCanApprovePlan`;
- `selectCanBuildReport`;
- `selectCanExportReport`;
- `selectCanHandoff`;
- `selectStaleArtifacts`;
- `selectCapabilityWarnings`.

Selector phải có tests cho EMPTY, partial batch, conflict và stale analysis.

## UI COPY REQUIREMENTS

Dùng tiếng Việt rõ ràng, tránh hứa quá mức. Ví dụ:

- “Phân tích asset” thay vì “Tối ưu hoàn hảo”.
- “Đề xuất làm sạch” thay vì “Tự động sửa”.
- “Chưa đủ dữ liệu để xác nhận” thay vì tự điền kết luận.
- “Cần ảnh khác” khi chi tiết bị crop.
- “Giữ nguyên ảnh gốc” là lựa chọn hợp lệ.
- “Tool chưa thay đổi file của bạn” phải hiển thị ở analysis-only stage.

Khi tool phát hiện vấn đề, message phải trả lời ba câu: vấn đề gì, tại sao quan trọng, bước an toàn tiếp theo là gì.

## EMPTY, LOADING AND PARTIAL STATES

Thiết kế riêng:

- Empty project: hướng dẫn role và loại asset.
- Uploading: progress per file.
- Decode pending: skeleton preview.
- Partial batch: asset hợp lệ vẫn hiển thị, file lỗi có card lỗi.
- Analysis running: progress và cancel.
- Analysis partial success: không mất kết quả đã hoàn tất.
- Capability unavailable: report local vẫn dùng được.
- No operation needed: hiển thị “Giữ nguyên” thay vì panel trống.
- Report invalid: hiển thị path validation.

## RESPONSIVE BREAKPOINT BEHAVIOR

Không chỉ nói “responsive”. Hãy kiểm tra:

- màn hình rộng: ba cột, preview ưu tiên chiều rộng;
- tablet: asset list dạng drawer hoặc hàng trên, preview/report chia cột;
- mobile: một cột, action footer sticky nhưng không che nội dung;
- modal approval full-screen trên mobile;
- bảng score chuyển thành card rows;
- filename dài truncate có title/accessible name;
- không có horizontal scroll do JSON/code block trong UI;
- touch target đủ lớn;
- safe area inset cho mobile.

## FOUNDATION TEST FIXTURES

Tạo fixture tối thiểu:

1. JPEG hợp lệ 1080×1350.
2. PNG có alpha.
3. File giả extension image nhưng decode fail.
4. Hai asset cùng tên khác nội dung.
5. Hai primary candidates.
6. Background landscape.
7. Video reference nếu runtime cho phép.
8. Asset kích thước rất lớn để test preview memory.
9. Asset thiếu metadata.
10. Asset duplicate hash.

Test foundation không cần “AI nhìn ảnh”; nó kiểm tra upload, role, state và no-side-effect.

## CODE QUALITY RULES

- TypeScript strict nếu project hỗ trợ.
- Không `any` tràn lan; nếu SDK bắt buộc any, bọc ở adapter boundary.
- Không magic strings rải rác; enum/constants tập trung.
- Không giant switch không test; transition table hoặc reducer rõ.
- Không silent catch.
- Không update state sau unmount/cancel.
- Không dependency cycle.
- Không import provider vào presentational component.
- Không duplicate schema type thủ công nếu project có generator; nếu không, document sync rule.
- Comment giải thích “why”, không lặp code.

## PROMPT 1 COMPLETION CHECK

Trước khi tuyên bố hoàn tất, tự rà:

- Có thể upload asset mà không có bất kỳ edit call nào không?
- Có thể gán đúng một primary product không?
- Có thể phát hiện role conflict không?
- Có thể xem preview 1:1 và overlay placeholder không?
- UNKNOWN có hiển thị khác PASS không?
- Có thể cancel analysis placeholder không?
- Thay role có invalidate analysis không?
- Mobile có dùng được không?
- Keyboard có đi hết flow không?
- Error có code và recovery không?
- Feature cũ còn compile không?

Nếu một câu trả lời là không, chưa được kết luận Prompt 1 pass.




## FOUNDATION EDGE-CASE CATALOG

Hãy xử lý riêng các edge case sau thay vì để chúng rơi vào generic error:

1. Ảnh portrait có rotation metadata nhưng decoded width/height ngược: preview phải đúng orientation, source metadata vẫn lưu rõ.
2. PNG trong suốt: checkerboard preview; transparency không bị coi là missing background nếu role primary product.
3. HEIC/WebP hoặc format tùy runtime: feature-detect; unsupported thì nêu rõ, không đổi extension giả.
4. Filename trùng: ID dựa trên content/run, không overwrite card.
5. Asset duplicate: cảnh báo và cho giữ cả hai vì role hoặc crop có thể khác.
6. Batch upload có một file lỗi: các file còn lại tiếp tục.
7. Background quá rộng: preview fit; không tự crop thành portrait.
8. Asset rất nhỏ nhưng canvas được upscale trước đó: đo useful detail, không chỉ dimensions.
9. Ảnh có watermark: ghi observation; không tự xóa watermark.
10. Ảnh có text/signage nền: không tự coi là logo sản phẩm hoặc vật thừa.
11. Người mẫu cầm sản phẩm phụ: role có thể cần user xác nhận; không tách/xóa tự động.
12. Một ảnh chứa nhiều sản phẩm: tạo ambiguity review, không tự chọn dựa trên kích thước.
13. Browser mất quyền đọc file sau reload: báo media ref unavailable, giữ metadata/report draft nhưng không pretend preview available.
14. Object URL cũ sau replace: revoke và không dùng cho analysis mới.
15. Import state cũ thiếu field: migration hoặc invalid, không fill ngẫu nhiên.

## FOUNDATION DEFINITION OF ACCEPTABLE MOCKS

Trong Prompt 1, mock chỉ được dùng để kiểm thử UI/state và phải được gắn nhãn development fixture. Không được hiển thị mock score như phân tích thật trong production. Nếu vision provider chưa nối, quality row phải UNKNOWN hoặc deterministic-only. Không dùng `setTimeout` trả “AI analysis complete” giả trong production path.

## FOUNDATION DOCUMENTATION REQUIREMENT

Tạo README ngắn trong feature nêu:

- mục đích;
- file responsibilities;
- state diagram;
- cách thêm role profile;
- cách thêm capability;
- quy tắc no-auto-edit;
- cách chạy tests;
- integration points;
- known limitations.

README không thay thế code comments/test, nhưng giúp AI/tool maker sau này không phá ranh giới.


## FINAL RESPONSE FORMAT

Sau khi hoàn tất, trả lời đúng cấu trúc:

1. `DISCOVERY`: runtime/framework/capability thực sự tìm thấy.
2. `FILES CREATED`.
3. `FILES MODIFIED`.
4. `STATE MACHINE IMPLEMENTED`.
5. `CAPABILITIES ENABLED/DISABLED`.
6. `TESTS RUN` với kết quả.
7. `REGRESSION: NO AUTO IMAGE GENERATION` PASS/FAIL.
8. `KNOWN LIMITATIONS`.
9. `MANUAL CHECKS REQUIRED`.

Không chỉ nói “done”. Không che lỗi compile/test.
