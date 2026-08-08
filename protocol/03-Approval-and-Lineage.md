# Approval and Lineage Protocol

Approval record phải chứa user action, plan hash và exact operation parameters. Derived asset phải trỏ về source asset, approval ID và operation result. Một approval không được tái sử dụng khi source hash, plan hoặc capability/model thay đổi.

Post-edit validation tạo `drift_findings`. Nếu critical drift tồn tại, derived asset status=`REJECTED` và không được chọn cho handoff.
