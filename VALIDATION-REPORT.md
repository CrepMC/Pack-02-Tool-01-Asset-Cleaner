# Validation Report

| Artifact / Check | Status | Detail |
|---|---|---|
| schemas/approval-record.schema.json | PASS | JSON parsed; Draft 2020-12 schema valid |
| schemas/asset-analysis.schema.json | PASS | JSON parsed; Draft 2020-12 schema valid |
| schemas/asset-cleaner-config.schema.json | PASS | JSON parsed; Draft 2020-12 schema valid |
| schemas/asset-report.schema.json | PASS | JSON parsed; Draft 2020-12 schema valid |
| schemas/cleaning-plan.schema.json | PASS | JSON parsed; Draft 2020-12 schema valid |
| schemas/derived-asset.schema.json | PASS | JSON parsed; Draft 2020-12 schema valid |
| examples/data/sample-asset-analysis.json | PASS | JSON parsed |
| examples/data/sample-asset-report.json | PASS | JSON parsed |
| pack.json | PASS | JSON parsed |
| examples/data/sample-asset-analysis.json ⇢ schemas/asset-analysis.schema.json | PASS | Sample conforms to schema |
| examples/data/sample-asset-report.json ⇢ schemas/asset-report.schema.json | PASS | Sample conforms to schema |
| [prompts/Prompt-01-Foundation-and-UI.md](prompts/Prompt-01-Foundation-and-UI.md) | PASS | {"word_count": 3942, "chars": 25900, "length_gt_20000_chars": true, "word_count_gt_3500": true, "has_context": true, "has_do_not": true, "has_final_format": true, "explicit_approval_guard": true} |
| [prompts/Prompt-02-Analysis-and-Cleaning-Engine.md](prompts/Prompt-02-Analysis-and-Cleaning-Engine.md) | PASS | {"word_count": 4279, "chars": 29473, "length_gt_20000_chars": true, "word_count_gt_3500": true, "has_context": true, "has_do_not": true, "has_final_format": true, "explicit_approval_guard": true} |
| [prompts/Prompt-03-Production-Hardening-and-Handoff.md](prompts/Prompt-03-Production-Hardening-and-Handoff.md) | PASS | {"word_count": 3912, "chars": 27092, "length_gt_20000_chars": true, "word_count_gt_3500": true, "has_context": true, "has_do_not": true, "has_final_format": true, "explicit_approval_guard": true} |
| [`README.md`](./README.md) | PASS | Required file exists |
| pack.json | PASS | Required file exists |
| [`MANIFEST.md`](./MANIFEST.md) | PASS | Required file exists |
| [prompts/Prompt-01-Foundation-and-UI.md](prompts/Prompt-01-Foundation-and-UI.md) | PASS | Required file exists |
| [prompts/Prompt-02-Analysis-and-Cleaning-Engine.md](prompts/Prompt-02-Analysis-and-Cleaning-Engine.md) | PASS | Required file exists |
| [prompts/Prompt-03-Production-Hardening-and-Handoff.md](prompts/Prompt-03-Production-Hardening-and-Handoff.md) | PASS | Required file exists |
| schemas/asset-report.schema.json | PASS | Required file exists |
| [`tests/ACCEPTANCE-TESTS.md`](./tests/ACCEPTANCE-TESTS.md) | PASS | Required file exists |

## Summary

- Failed checks: 0
- Prompt count: 3
- Prompt words: `{[`Prompt-01-Foundation-and-UI.md`](./prompts/Prompt-01-Foundation-and-UI.md): 3942, [`Prompt-02-Analysis-and-Cleaning-Engine.md`](./prompts/Prompt-02-Analysis-and-Cleaning-Engine.md): 4279, [`Prompt-03-Production-Hardening-and-Handoff.md`](./prompts/Prompt-03-Production-Hardening-and-Handoff.md): 3912}`
- Approximate Markdown word count: 17889
- JSON Schemas checked with Draft 2020-12 validator.
