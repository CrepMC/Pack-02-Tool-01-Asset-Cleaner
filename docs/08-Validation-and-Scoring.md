# 08 — Validation and Scoring

## Structural validation

- JSON parse;
- schema version;
- required fields;
- enum values;
- ID uniqueness;
- additionalProperties=false đối với contract chính.

## Semantic validation

- có chính xác một primary product;
- role phù hợp media type;
- score trong 0–100;
- confidence trong 0–1;
- critical region bbox nằm trong 0–1;
- operation parameters hợp lệ;
- approval plan hash khớp;
- derived asset lineage tồn tại;
- blocker và readiness nhất quán.

## Readiness algorithm

1. Nếu thiếu primary product → NOT_READY.
2. Nếu blocker trên asset critical → NOT_READY.
3. Nếu derived asset được chọn nhưng chưa approved → NOT_READY.
4. Nếu warning critical chưa acknowledgement → READY_WITH_WARNINGS nhưng không handoff.
5. Nếu mọi critical dimension đạt threshold và không warning đáng kể → READY.
6. Nếu chỉ có warning noncritical đã acknowledgement → READY_WITH_WARNINGS.

## Overall score

Overall score chỉ phục vụ UI. Gate quyết định bằng rule. Không cho average score che lấp một blocker. Ví dụ score 95 nhưng neckline bị crop vẫn NOT_READY.
