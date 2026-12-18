# Odoo — Hiện trạng và phạm vi bàn giao

Ngày 16/12/2026. Đã chuyển thể đủ 24 bộ (96 file Markdown theo module), giữ 168 MF, 48 task AI, 120 RQ-CORE và 480 RQ-AI. Có hướng dẫn kỹ thuật/AI/nguồn chung, mapping public add-on và app ngoài kho public.

Chưa cài Odoo instance hoặc custom add-on; chưa tạo database/users Odoo; chưa train hai model/module. Kết quả test của ứng dụng ERP.Core gốc không được nhận làm kết quả Odoo. Các snippet Python/XML chỉ được kiểm tra cú pháp, không xác nhận API/runtime hoàn chỉnh.

G0 phải xác nhận version/edition/module cài/model/field/state/XML ID và policy. Với app ngoài Community public, xác nhận add-on khả dụng hoặc phạm vi tự xây trước khi code. `hr_contract` không có trong inventory public 19.0 đã đọc, trong khi source HR có `hr.version`; group 19.0 có `privilege_id`.

Nguồn metadata/hash nằm tại [platform_manifest](sources/platform_manifest.json) và [nguồn nghiệp vụ](sources/source_manifest.json). [Báo cáo kiểm tra tài liệu](sources/validation.json) ghi phạm vi kiểm tra cấu trúc/links/syntax; không chứng nhận runtime/model quality.
