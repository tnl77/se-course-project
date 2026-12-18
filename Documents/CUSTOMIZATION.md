# Documents — Kế hoạch custom Odoo và khai báo bắt buộc

Đọc [yêu cầu](REQUIREMENTS.md) và [hướng dẫn chung](../CUSTOMIZATION_GUIDE.md) trước khi làm. Bản kế hoạch này mô tả phần cần hiện thực, chưa phải khai báo app đã cài.

## 1. Native, custom và edition

| Thành phần | Phạm vi |
| --- | --- |
| Add-on nhóm | `erp_documents_student` trong `custom_addons/` |
| Public dependencies đã đối chiếu 19.0 | base, mail |
| Chứng từ/model native hoặc đề xuất mới | ir.attachment; app Documents nếu có hoặc erp.document.folder/version mới |
| Phần có sẵn cần dùng | Đọc/tạo và chuyển trạng thái bằng ORM/action native có quyền; xác minh chức năng cụ thể trên edition cài. |
| Phần custom | Field/view/review/proposal/snapshot/job/validation còn thiếu so với RQ; không ghi đè chứng từ chuẩn bằng bảng song song. |
| Phần AI | Hai task DOC-AI-01/02 do SV train, model server nội bộ và review có nguồn. |

documents không có trong kho public đã kiểm tra. Không coi access_token/public attachment là ACL nội bộ; chốt storage, phiên bản và retention trước code.

## 2. Manifest và cấu trúc

Manifest khởi điểm cho phương án có model AI/review mới, cần tạo các file thật và đối chiếu dependencies trước install:

```python
{'name': 'ERP Documents Student', 'version': '19.0.1.0.0', 'license': 'LGPL-3', 'depends': ['base', 'mail'], 'data': ['security/groups.xml', 'security/ir.model.access.csv', 'security/rules.xml', 'views/student_views.xml'], 'demo': ['demo/student_demo.xml'], 'installable': True}
```

Thứ tự group → ACL → rules → views phải đúng reference XML ID. Với extension chỉ thêm field vào model native, dùng ACL/rule native; không thêm ACL rộng vào model cũ cho tiện. Import models/tests trong init; `demo` chỉ dữ liệu giả có XML ID ổn định.

## 3. Khai báo trước code

- FR/MF/RQ/AC và nguồn cụ thể cho hành vi; policy G0 còn thiếu phải chốt.
- Model native, field/state thực tế, external XML ID và điểm `_inherit`/view inheritance; xem developer mode/source đúng 19.0, không đoán ID từ tên màn hình.
- Model mới `erp.documents.ai.proposal/run` là gợi ý tên của đồ án, không phải model vendor đã có.
- Group riêng `erp_documents_student.group_student`, ACL và record rules cho model mới; ma trận effective groups của native app, quyền owner/company và attachment/export/RPC.
- Field input/output có kiểu, currency/timezone, related/compute/dependencies; constraint ở server, không chỉ onchange hoặc readonly UI.
- Snapshot bất biến, business key, expected version và xử lý conflict; thao tác native cần gọi, rollback và side effect.
- Job function/channel/runner, timeout/retry, actor/company, dữ liệu hết hiệu lực và chống lặp; network allowlist/local model.
- Demo/test data, TransactionCase/HttpCase, install/upgrade và chuyển đổi dữ liệu cũ; không dùng uninstall như rollback dữ liệu.

## 4. Hai task AI phải train

| Task | Input/nhãn phải chốt | Phần học bắt buộc | Output và tích hợp |
| --- | --- | --- | --- |
| DOC-AI-01: Phân loại tài liệu và đề xuất vị trí trong cây thư mục | Text/layout của phiên bản file, taxonomy loại tài liệu và cây thư mục được phép quản lý; nhãn: Loại tài liệu và folder đích được người quản trị xác nhận; có unknown và phân quyền đích. | Fine-tune hierarchical classifier cho loại/folder; tách taxonomy mới và ngưỡng reject. | Loại, folder candidate IDs, confidence, source spans và unknown reason; proposal gắn record/version, người dùng review. |
| DOC-AI-02: Trích metadata có schema theo loại tài liệu | PDF/DOCX/Markdown phiên bản đã parse, page/token offsets, schema đã duyệt theo loại; nhãn: Field/value/span do người gán; tối thiểu ba schema với trường bắt buộc, lặp và thiếu. | Fine-tune span/layout extractor hoặc schema-conditioned decoder; normalize theo loại trường. | JSON typed fields, provenance page/span, confidence và lỗi schema; proposal gắn record/version, người dùng review. |

Áp dụng toàn bộ chuẩn AI: data/split hợp pháp chống leakage, hai baseline, hai ablation, metric/slices/CI và 30 ca tích hợp/task. Prompt/model nền nguyên trạng không đạt. Không gọi API bên thứ ba qua native AI field/provider/automation để thay phần phải tự train.

## 5. Bằng chứng để Leader review

- Ma trận 7 flows và AC tương ứng; tách native đã kiểm chứng với custom mới.
- Cài mới và upgrade trên Odoo/PostgreSQL test, manifest/import/XML ID hợp lệ.
- Ordinary user đúng group; user khác module, hai user cùng module, hai company; cả RPC/export/download/job và thu hồi quyền.
- Hai request cùng business key, source đổi version giữa job, model down/timeout, transaction rollback và queue delivery lặp.
- Model artifacts/train logs/heldout evaluation; chạy offline và kiểm tra redirect/fallback/telemetry.
- PR từ fork, các file/chức năng đang thiếu ghi rõ; chỉ Leader tích hợp.
