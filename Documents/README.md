# Odoo / Documents — Tài liệu

Baseline Odoo 19.0, tài liệu ngày 16/12/2026. Add-on custom: `erp_documents_student`.

1. [REQUIREMENTS.md](REQUIREMENTS.md): 7 main flow, 5 RQ-CORE, 20 RQ-AI và AC.
2. [CUSTOMIZATION.md](CUSTOMIZATION.md): native/custom/model/data/security/queue/tests và phần phải khai báo.
3. [EXAMPLES.md](EXAMPLES.md): bài mẫu cần hiện thực theo native Odoo, dữ kiện hợp lệ/ngoại lệ.
4. [Hướng dẫn custom chung](../CUSTOMIZATION_GUIDE.md), [chuẩn AI](../AI_REQUIREMENTS_STANDARD.md), [nguồn](../REFERENCE_SOURCES.md).

**Đích native/dự kiến:** ir.attachment; app Documents nếu có hoặc erp.document.folder/version mới. **Dependencies public:** base, mail.

documents không có trong kho public đã kiểm tra. Không coi access_token/public attachment là ACL nội bộ; chốt storage, phiên bản và retention trước code.

Hai task: **DOC-AI-01** Phân loại tài liệu và đề xuất vị trí trong cây thư mục; **DOC-AI-02** Trích metadata có schema theo loại tài liệu. Mỗi task phải có phần học, checkpoint, baseline, ablation và đánh giá riêng; source vendor không cho phép gọi API cloud.

Tài liệu chưa phải add-on đã cài. Trước code phải chốt edition/models/field/state/XML ID thực tế; Leader duyệt kế hoạch và chỉ Leader merge repo gốc.
