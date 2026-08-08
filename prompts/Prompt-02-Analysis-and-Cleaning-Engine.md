# PROMPT 02 — ASSET ANALYSIS AND APPROVAL-GATED CLEANING ENGINE

> Chỉ gửi prompt này sau khi Prompt 1 compile và các regression test nền tảng pass. Đây là bước 2/3.

## CONTEXT

Asset Cleaner foundation đã tồn tại. Bây giờ hãy bổ sung domain engine để phân tích chất lượng asset, tạo evidence, tính readiness, đề xuất kế hoạch làm sạch và thực thi các operation an toàn khi — và chỉ khi — người dùng đã explicit approve exact plan. Phải giữ nguyên architecture, UI, state machine và regression guard của Prompt 1.

Trước khi sửa, kiểm tra lại file thực tế và báo mapping. Không thay toàn bộ module. Không gộp domain engine vào component. Không phát minh SDK. Phải feature-detect capability trong runtime Google Flow hiện tại.

## PRIMARY GOAL

Xây một engine có thể:

1. Phân tích mỗi asset theo role.
2. Tạo score + confidence + evidence + limitations.
3. Đánh critical regions.
4. Phân loại blocker/warning.
5. Tạo CleaningPlan deterministic và auditable.
6. Yêu cầu explicit approval.
7. Chạy operation được duyệt nếu capability có thật.
8. Tạo derived asset immutable + lineage.
9. Chạy post-edit drift validation.
10. Cho người dùng compare và approve/reject.
11. Tạo AssetReport đúng schema.

## ARCHITECTURE TO ADD

Ưu tiên các module tương đương:

```text
features/asset-cleaner/engine/
  analyzeAsset.ts
  analyzeBatch.ts
  roleProfiles.ts
  qualityScoring.ts
  criticalRegionDetector.ts
  evidenceBuilder.ts
  issueClassifier.ts
  readinessEvaluator.ts
  cleaningPlanner.ts
  operationExecutor.ts
  approvalGuard.ts
  postEditValidator.ts
  driftDetector.ts
  assetReportBuilder.ts
  canonicalJson.ts
  hashUtils.ts
```

Nếu multimodal/model call được dùng, đặt adapter riêng:

```text
providers/
  assetVisionProvider.ts
  assetEditProvider.ts
  providerCapability.ts
```

Component không gọi provider trực tiếp. UI dispatch action → service/orchestrator → provider.

## ANALYSIS PRINCIPLES

### Observation before inference

Mọi finding phải phân biệt:

- direct visual observation;
- metadata measurement;
- user statement;
- reference priority;
- inference;
- unknown.

Không biến inference thành fact. Ví dụ nếu ảnh ám xanh, tool không được xác nhận áo xanh là màu thật; chỉ nói observed color appears blue under current image conditions với confidence/limitation.

### Evidence-linked findings

Finding critical cần evidence:

- source asset ID;
- region bbox normalized;
- description;
- confidence;
- quality clear/partial/poor.

Không lưu chain-of-thought. Evidence chỉ là quan sát ngắn có thể kiểm tra.

### Role-aware thresholds

Không dùng một threshold cho mọi role. Primary product cần strict crop, sharpness, color, edge và visibility. Background reference được phép complex. Style reference không dùng làm product truth. Video reference chỉ đánh giá quality/availability ở T01.

### Unknown is valid

Nếu không đo được, trả UNKNOWN với reason. Không random score, không default 100, không tự fill field.

## QUALITY ANALYSIS IMPLEMENTATION

Triển khai toàn bộ quality dimensions trong catalog. Với mỗi dimension:

- score 0–100 nếu đo được;
- confidence 0–1;
- status PASS/WARN/FAIL/UNKNOWN;
- evidence array;
- limitations;
- analyzer version;
- method type.

Deterministic checks nên chạy local khi có thể: dimensions, file decode, aspect, alpha, basic histogram, clipping estimate, blur estimate, compression signals. Multimodal observation dùng provider nếu runtime hỗ trợ. Không gọi model nhiều lần lặp vô ích; có batching/caching theo hash.

## CRITICAL REGION STRATEGY

T01 không sở hữu Product DNA, nhưng cần tìm vùng có khả năng quan trọng cho việc trích xuất. Tạo generic evidence regions theo role:

### Primary clothing

- upper neckline/collar zone;
- sleeve endpoints;
- front closure/buttons/zip zone;
- waist/hem;
- side silhouette;
- pattern/logo zones nếu thấy rõ;
- pants waistband/crotch/leg hem;
- shoe toe/side/heel nếu role phù hợp.

Các label là observational, không khẳng định style. Ví dụ label `neckline_region`, không điền `v_neck` ở T01.

### Accessories

- complete object silhouette;
- straps/handles;
- closure;
- branding;
- contact/occlusion with body.

### Background

- floor/ground plane;
- horizon/perspective cues;
- major fixed objects;
- central subject placement zone;
- signage/text;
- foreground occluders.

Nếu detector không chắc, tạo region confidence thấp và review. Không tự crop dựa trên region suy đoán thấp.

## ISSUE CLASSIFICATION

Map findings sang error code. Blocker logic phải deterministic. Ví dụ:

- critical region visibility=`cropped` → AC_CRITICAL_REGION_CROPPED;
- role unresolved ở primary candidate → AC_ROLE_UNRESOLVED hoặc AC_PRIMARY_PRODUCT_AMBIGUOUS;
- color confidence thấp cho primary product → AC_COLOR_UNRELIABLE review;
- references conflict → AC_REFERENCE_CONFLICT;
- logo quá nhỏ → warning/blocker tùy requirement, không recreate.

Một issue có severity, message, region, evidence, recoverability và recovery actions.

## READINESS EVALUATION

Implement rule engine, không chỉ weighted average.

Pseudo-code:

```text
if no confirmed primary product -> NOT_READY
if any blocker on selected critical asset -> NOT_READY
if selected derived asset is not approved -> NOT_READY
if critical unknown requires user input -> NOT_READY or AWAITING_REVIEW
if only acknowledged noncritical warnings -> READY_WITH_WARNINGS
if all required checks pass -> READY
```

Overall score có thể tính weighted role profile, nhưng không override gate.

## CLEANING PLAN

Tạo plan từ issues và capabilities. Plan phải:

- reference exact source hash;
- có operation IDs;
- selected=false mặc định;
- giải thích why;
- expected benefit;
- risk;
- exact parameters;
- capability required;
- forbidden transformations;
- post-edit validation checks;
- plan hash canonical.

Không đề xuất operation không thể sửa evidence mất. Nếu neckline bị crop, operation chính là `request_reupload`, không outpaint. Nếu logo không đọc được, không reconstruct.

## OPERATION EXECUTION POLICY

### Approval guard bắt buộc

Trước mọi edit call, verify:

1. state=`AWAITING_EDIT_APPROVAL`;
2. user action=`explicit_user_click`;
3. approval record ACTIVE;
4. asset hash khớp;
5. plan hash khớp;
6. selected operation IDs khớp;
7. capability available;
8. không có operation high-risk bị cấm;
9. job chưa cancel;
10. idempotency key chưa consumed.

Fail bất kỳ guard → không gọi provider.

### Deterministic operations

Ưu tiên local/deterministic nếu runtime hỗ trợ: crop, straighten, conservative exposure, denoise, sharpen, mask. Parameters phải giới hạn an toàn và lưu lại. Không dùng filter quá mạnh làm texture giả.

### Generative editing

Asset Cleaner v1 mặc định không thực hiện inpaint/outpaint/reconstruction. Nếu runtime chỉ cung cấp generative edit cho một operation tưởng deterministic, UI phải nói rõ đó là generative và yêu cầu cảnh báo/approval riêng; nếu không thể bảo đảm scope thì capability false.

### Original immutability

Không overwrite source. Derived asset có ID/version/media ref riêng. Có lineage và approval ID.

## POST-EDIT VALIDATION

So sánh original với derived theo vùng và toàn cục. Tối thiểu check:

- dimensions/aspect expected;
- silhouette drift;
- neckline/collar region drift;
- sleeve/hem drift;
- button/zip/drawstring inventory drift;
- logo/text drift;
- pattern density/placement drift;
- base color drift;
- accessory inventory drift;
- face/model identity drift nếu relevant;
- background object drift ngoài operation scope;
- new hallucinated object;
- edge/mask artifact.

Không cần claim pixel-perfect. Dùng tolerance theo operation. Critical drift count > 0 → derived REJECTED. UI hiển thị finding và quay về plan review; không auto-run lại.

## BEFORE/AFTER REVIEW

Người dùng phải review candidate trước khi chọn. UI:

- side by side/split;
- synchronized zoom/pan;
- toggle critical overlays;
- show exact operations;
- show drift findings;
- Approve derived asset;
- Reject and return;
- Keep original;
- không preselect Approve.

## ASSET REPORT BUILDER

Build `AssetReport` theo schema Pack 1/Pack 2. Không export unapproved candidate. `operations` ghi operation thực tế, không recommendation chưa chạy. `derived_asset_id` null nếu dùng original. Include warnings và blockers. Status flow: PROPOSED → VALIDATED → AWAITING_REVIEW → APPROVED hoặc REJECTED/INVALIDATED.

## CANONICAL JSON AND HASH

Tạo stable serialization: sort object keys, preserve array order where semantic, normalize number/string rules. Hash artifact sau validation. Không hash temporary signed URL nếu nó thay đổi; hash logical content/IDs theo policy.

## BATCH BEHAVIOR

- Analyze asset độc lập nhưng readiness project dựa trên toàn bộ selected assets.
- Một asset fail không làm mất report của asset khác.
- Progress per asset.
- Concurrency có giới hạn.
- Cancel batch không làm mất completed valid analyses.
- Duplicate source hash có thể reuse analysis version, nhưng role-specific score phải recompute nếu role khác.

## PROVIDER ADAPTER

Provider interface cần:

```ts
interface AssetVisionProvider {
  capabilities(): CapabilityRecord;
  analyze(input: VisionAnalysisInput, signal?: AbortSignal): Promise<VisionAnalysisResult>;
}

interface AssetEditProvider {
  capabilities(): CapabilityRecord;
  execute(plan: ApprovedOperationPlan, signal?: AbortSignal): Promise<DerivedMediaResult>;
}
```

Đây là interface khái niệm. Hãy map vào codebase hiện tại. Không hard-code `Flow.generate.image()` hoặc model name nếu không xác nhận SDK thực tế. Nếu project đã có API hợp lệ, dùng adapter và giữ call ở một nơi.

## PROMPTING FOR VISION PROVIDER

Nếu cần prompt cho vision model, prompt phải yêu cầu structured observational JSON, không creative rewrite. Không yêu cầu hidden reasoning. Nó phải:

- identify visible quality problems;
- return evidence regions;
- use unknown;
- not infer missing garment details;
- not decide accessories are unwanted;
- not suggest changing design;
- preserve role context;
- output schema-conforming data.

Local validator luôn chạy sau model output. Invalid output retry tối đa một lần với schema repair; sau đó fail rõ, không loop vô hạn.

## PROMPTING FOR EDIT PROVIDER

Chỉ tạo edit instruction từ approved operation plan. Instruction phải scope hẹp, ví dụ “reduce sensor noise while preserving exact garment structure, text, pattern, colors and accessories; do not add/remove objects.” Không nối Creative/Camera/Motion prompt. Không cho model tự chọn operation khác. Output phải qua drift validation.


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


## TEST REQUIREMENTS

Pass toàn bộ test Prompt 1 và thêm AC-T003, AC-T007, AC-T008, AC-T012. Viết tests cho approval stale, plan hash mismatch, idempotency, cancel, derived drift, provider unavailable, invalid structured output và batch partial failure.

## DO NOT

- Không auto-approve.
- Không auto-edit sau Analyze.
- Không edit khi plan thay đổi.
- Không retry edit vô hạn.
- Không inpaint chi tiết bị crop.
- Không recreate logo/text.
- Không xóa accessory ambiguous.
- Không overwrite original.
- Không trust model JSON nếu chưa validate.
- Không dùng average score để pass blocker.
- Không để component gọi provider trực tiếp.
- Không trộn Prompt 2 với Product DNA.



## ROLE PROFILE DETAILS

Tạo cấu hình role profile thay vì if/else rải rác. Mỗi profile nên định nghĩa:

- required dimensions;
- critical dimensions;
- weights;
- minimum score;
- confidence minimum;
- required generic regions;
- allowed warnings;
- blocker mapping;
- allowed/recommended operations;
- operation parameter limits;
- whether user acknowledgement can override warning;
- whether reupload is mandatory.

### Primary product profile

Strict nhất. Không cho confidence thấp ở crop safety, occlusion hoặc edge integrity đi thẳng READY. Nếu product có text/logo nhìn thấy nhưng không đủ đọc, ghi rõ limitation. Tool không quyết định logo bắt buộc giữ hay không; nhưng phải bảo toàn mọi text/logo quan sát được.

### Secondary product profile

Có thể threshold nhẹ hơn nhưng không được phép biến mất/merge vào primary. Nếu asset phụ chỉ có một góc, report phải nêu scope evidence giới hạn.

### Model reference profile

Không đánh giá vẻ đẹp, cơ thể lý tưởng hoặc đặc điểm nhạy cảm. Chỉ đánh identity visibility, pose coverage, crop, blur, lighting và khả năng dùng làm reference. Không “chỉnh đẹp” mặt/cơ thể.

### Background profile

Đo usable composition, perspective cues, foreground occluder và signage. Không penalize decor chỉ vì nhiều chi tiết. Không blur background ở T01; đó là quyết định cinematic sau này.

### Style reference profile

Chỉ cần style cues rõ. Không extract product constraints từ nó. Nếu chứa người/sản phẩm khác, ghi warning tránh downstream nhầm source priority.

### Video reference profile

Đọc duration, resolution, decode, compression, stability visibility và representative frame availability. Không biên đạo lại hoặc chọn motion ở T01.

## DETERMINISTIC METRIC GUIDANCE

Nếu codebase cho phép xử lý pixel local, có thể dùng metric nhẹ nhưng phải document limitation:

- resolution: pixel count và pixels trong vùng crop;
- exposure: tỷ lệ pixel gần black/white clipping;
- sharpness: edge energy/Laplacian variance tương đối, không dùng threshold tuyệt đối cho mọi ảnh;
- compression: blockiness/ringing heuristic;
- alpha: transparency fraction;
- aspect: target compatibility chỉ là warning, không crop tự động;
- color cast: neutral candidate heuristic, không xác định màu thật;
- duplicate: cryptographic hash hoặc content hash;
- orientation: metadata + decoded dimensions.

Không cần tự viết computer vision nặng nếu runtime không phù hợp. Nhưng nếu dùng heuristic, trả `method=automated_check` và confidence, không nói như visual truth.

## MULTIMODAL ANALYSIS REQUEST CONTRACT

Nếu provider có thể xem ảnh, request phải chứa:

- asset ID và role;
- low-risk task description;
- generic region vocabulary;
- quality dimension list;
- explicit unknown policy;
- prohibition on design changes;
- prohibition on deciding accessories unwanted;
- structured schema;
- evidence coordinates normalized;
- response language for messages;
- no chain-of-thought request.

Model response phải được normalize nhưng không thay semantic. Nếu model trả field ngoài schema, reject hoặc strip only according to explicit validation policy; preferred là reject with one schema-repair retry.

## REFERENCE CONFLICT ANALYSIS

Khi nhiều asset cùng được cho là một sản phẩm:

1. Không tự merge identity.
2. So sánh observed color, silhouette, closures, pattern, logo, accessories và scale.
3. Tạo conflict item với asset IDs và evidence regions.
4. Phân biệt conflict có thể do lighting/perspective với conflict cấu trúc.
5. Yêu cầu user chọn priority hoặc xác nhận đây là biến thể khác.
6. Không cho T02 nhận một identity lock mâu thuẫn.

Ví dụ: một ảnh áo cổ trơn, ảnh khác trông như có cổ bẻ. T01 không chọn kiểu cổ; nó báo critical evidence conflict và yêu cầu reference priority hoặc ảnh rõ hơn.

## CLEANING PLANNER DECISION TABLE

### Crop

Chỉ đề xuất khi:

- excess canvas hoặc framing lệch;
- crop mới không chạm critical region;
- target role được lợi;
- có thể lưu crop box và reversible plan.

Không đề xuất khi source đã crop critical region; crop không thể phục hồi.

### Straighten

Chỉ cho angle nhỏ, không làm biến dạng silhouette. Nếu perspective cực đoan, request reupload hoặc warning.

### Exposure balance

Chỉ khi clipping chưa phá hủy detail. Parameter có giới hạn. Không đổi mood cinematic; chỉ tăng readability.

### White balance

Chỉ khi confidence đủ và có neutral cue. Nếu color là critical nhưng không có chuẩn, request alternate reference.

### Denoise

Conservative. Không làm mất texture/pattern/stitching. Post-edit check bắt buộc.

### Sharpen

Conservative. Không tạo halo, chữ giả hoặc đường may giả. Không dùng để “khôi phục” logo không đọc được.

### Background cleanup

Chỉ cleanup artifact/nhiễu rõ thuộc nền và không chạm product/accessory. Mask phải review. Không remove props/signage của background reference.

### Mask

Mask generation không đồng nghĩa replacement. Biên mềm/hard tùy material; vùng uncertain giữ unknown hoặc require review.

### Request reupload

Operation hợp lệ và thường là lựa chọn đúng cho blocker không phục hồi: crop, severe blur, blocked detail, conflicting references, corrupt file.

## PARAMETER VALIDATION

Mỗi operation có schema parameter. Ví dụ:

- crop: normalized x/y/w/h, minimum retained critical margin;
- straighten: angle trong limit;
- exposure: EV adjustment trong limit;
- denoise: strength 0–1 với max profile;
- sharpen: amount/radius/threshold limit;
- mask: feather, edge confidence threshold;
- perspective correction: corner mapping và max distortion;
- request reupload: reason code và requested view.

Không cho arbitrary free-text parameter đi thẳng executor. Free-text explanation tách khỏi machine parameters.

## APPROVAL MODAL CONTENT

Modal phải liệt kê:

- asset preview và source version;
- exact operation names;
- exact parameters dễ hiểu;
- tổng risk;
- những thứ tool được phép đổi;
- những thứ tool bị cấm đổi;
- capability/provider type;
- cảnh báo nếu operation generative;
- estimated output type;
- checkbox acknowledgement chỉ khi risk cao;
- nút “Duyệt và thực hiện đúng các thao tác trên”;
- nút “Quay lại chỉnh kế hoạch”.

Không dùng dark pattern, prechecked risky action hoặc countdown.

## EXECUTION ORCHESTRATOR

Orchestrator cần pseudo-flow:

```text
receive execute request
load current source record
load current plan
load active approval
run guards
create idempotency key
mark job pending
for each approved operation in deterministic order:
  verify cancellation
  verify capability
  execute scoped operation
  record result and parameters
run post-edit validation
if critical drift: reject candidate
else create candidate and require human review
consume approval
emit audit event
```

Nếu operation thứ hai fail sau operation thứ nhất, không commit partial output như approved asset. Có thể giữ diagnostic candidate nhưng status phải FAILED/REJECTED và user được biết.

## OPERATION ORDER

Định nghĩa order ổn định để tránh khác biệt:

1. orientation/straighten;
2. perspective correction nếu approved;
3. crop;
4. exposure/white balance;
5. denoise;
6. sharpen;
7. mask/background cleanup.

Không áp dụng order này mù quáng; planner có thể loại operation xung đột. Hash plan phải phản ánh order.

## DRIFT DETECTION DETAILS

Tạo finding theo category:

- `STRUCTURE_DRIFT`;
- `COLOR_DRIFT`;
- `TEXT_LOGO_DRIFT`;
- `PATTERN_DRIFT`;
- `ACCESSORY_DRIFT`;
- `IDENTITY_DRIFT`;
- `BACKGROUND_DRIFT`;
- `EDGE_ARTIFACT`;
- `NEW_OBJECT`;
- `MISSING_OBJECT`.

Mỗi finding có original region, derived region, confidence, severity, operation scope và explanation. Nếu detector uncertain ở critical area, bắt human review thay vì auto-pass.

### Hard failures

- neckline/collar shape changed;
- button/zip/drawstring count/placement changed rõ;
- logo/text altered;
- accessory added/removed;
- silhouette materially changed;
- product base color shifted ngoài tolerance;
- face/body altered ngoài approved scope;
- hallucinated object;
- mask cuts product.

### Warnings

- slight exposure difference expected;
- mild texture smoothing;
- edge confidence medium;
- compression difference;
- crop margin close to limit.

## REPORT STATUS TRANSITIONS

- PROPOSED: builder tạo nhưng chưa validate.
- VALIDATED: schema + semantic pass.
- AWAITING_REVIEW: warning/derived candidate cần user review.
- APPROVED: user review complete, no blocker.
- REJECTED: user rejects or critical drift.
- SUPERSEDED: report mới thay thế.
- INVALIDATED: source/role/plan changed.

Không cho UI set status trực tiếp; dùng service transition có guard.

## END-TO-END SCENARIOS TO IMPLEMENT

### Scenario A — Clean asset

Upload → role confirm → analyze → no operation → report review → approve → READY.

### Scenario B — Fixable exposure/noise

Upload → analyze → plan exposure+denoise → user approves → execute → drift pass → user approves derived → report READY.

### Scenario C — Cropped critical detail

Upload → analyze → blocker → request reupload → NOT_READY. Không outpaint.

### Scenario D — Ambiguous accessory

Upload → analyze → ambiguous object → background cleanup excludes region hoặc blocks operation → user review.

### Scenario E — Provider unavailable

Upload → local checks → remote checks UNKNOWN → operations unavailable → report with warnings/blocker depending role. Không fake result.

### Scenario F — Stale approval

User approves plan, rồi replaces asset → approval invalid; click execute must fail before provider call.

### Scenario G — Drift after edit

Edit output changes collar → post-edit FAIL → candidate rejected → original remains selected.

## TEST ASSERTIONS AT PROVIDER BOUNDARY

Spy/mock provider để xác nhận:

- zero calls on upload;
- zero edit calls on Analyze;
- one edit call on valid explicit approval;
- zero calls on stale approval;
- zero calls on unsupported operation;
- abort signal on cancel;
- no second edit call from re-render;
- exact operation payload matches approved plan;
- model name not hard-coded outside adapter/config;
- invalid provider JSON never reaches store as valid analysis.

## PROMPT 2 COMPLETION CHECK

Không pass nếu:

- derived asset không có lineage;
- approval có thể bypass;
- critical crop được “sửa” bằng hallucination;
- accessory ambiguous bị xóa;
- model JSON không validate;
- report dùng recommendation thay operation thực tế;
- edit retry có thể tạo duplicate;
- original bị overwrite;
- no-auto-edit regression fail.




## ANALYSIS CALIBRATION AND HUMAN REVIEW

Không đặt threshold chỉ dựa trên một vài fixture. Tạo config profile và cho phép điều chỉnh có kiểm soát. Khi thay threshold, analyzer version hoặc config version phải đổi để cache không tái sử dụng sai. Hiển thị score như công cụ hỗ trợ quyết định, không như chân lý tuyệt đối.

Human review bắt buộc khi:

- confidence critical dưới ngưỡng;
- reference conflict cấu trúc;
- accessory/background boundary ambiguous;
- generative provider được dùng;
- post-edit drift detector WARN ở vùng critical;
- color reliability thấp nhưng màu quan trọng;
- logo/text có thể đã thay đổi;
- segmentation mask confidence thấp ở biên sản phẩm;
- source có nhiều biến thể sản phẩm.

## ANALYSIS EXPLANATION STYLE

Mỗi finding cần câu ngắn, kiểm chứng được. Ví dụ tốt: “Mép cổ áo bị cắt bởi biên trên của ảnh; không thể xác định đầy đủ hình dạng.” Ví dụ xấu: “AI nghĩ cổ áo không đẹp nên cần sửa.” Không dùng cảm nhận thẩm mỹ làm quality blocker trừ khi user profile yêu cầu và thuộc domain khác.

## CONSERVATIVE FALLBACKS

Khi không chắc:

- preserve original;
- mark unknown;
- request review/reupload;
- disable unsupported edit;
- keep ambiguous object;
- export warning;
- avoid downstream handoff nếu critical.

Không dùng fallback “thử generate xem sao”. Asset Cleaner tồn tại để giảm thử ngẫu nhiên trước generation.

## REPORT EXPLANATION FOR DOWNSTREAM

AssetReport cần đủ cho T02 biết asset nào đáng tin, nhưng không đưa kết luận Product DNA. Ví dụ: cung cấp region `neckline_region` clear với bbox và confidence, không cung cấp `neckline_type=v-neck`. T02 mới quan sát và khóa thuộc tính sau review.

## OPERATION AUDIT EXAMPLE

Mỗi operation result nên ghi:

```json
{
  "operation_id": "op_denoise_01",
  "type": "denoise",
  "parameters": {"strength": 0.18},
  "provider": "runtime_capability_id",
  "started_at": "...",
  "completed_at": "...",
  "status": "SUCCEEDED",
  "input_ref": "asset_original_01",
  "output_ref": "candidate_stage_01",
  "warnings": []
}
```

Không ghi prompt bí mật hoặc raw response không cần thiết vào artifact người dùng.


## FINAL RESPONSE FORMAT

1. `EXISTING FOUNDATION VERIFIED`.
2. `FILES CREATED/MODIFIED`.
3. `ANALYZERS IMPLEMENTED` và method/capability.
4. `APPROVAL GUARD` với exact guard list.
5. `EDIT OPERATIONS ENABLED/DISABLED`.
6. `POST-EDIT VALIDATION`.
7. `SCHEMAS AND VALIDATION`.
8. `TEST RESULTS`.
9. `REGRESSION: ANALYZE DOES NOT EDIT` PASS/FAIL.
10. `LIMITATIONS AND MANUAL CHECKS`.
