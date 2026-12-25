# Hướng dẫn custom Odoo cho nhóm sinh viên

Ngày lập: 16/12/2026. Baseline: **Odoo 19.0 self-hosted + PostgreSQL**. Bắt buộc đọc cùng [REQUIREMENTS.md](../REQUIREMENTS.md), [AI_REQUIREMENTS_STANDARD.md](../AI_REQUIREMENTS_STANDARD.md) và CUSTOMIZATION.md của module trước khi code.

## 1. Quy trình nhóm

- SV viết add-on riêng `src/addons/erp_<module>_student`, kế thừa model/view native.
- **Chỉ Leader được push/merge/tag trên repository gốc của đồ án**. SV làm trên fork, PR có FR/MF/RQ, nguồn, diff và kết quả kiểm tra.
- G0 chốt edition, version, dependencies và native/custom/AI. App không có trong kho public được ghi rõ; chỉ thêm dependency khi bản cài thực sự có và có quyền sử dụng.
- Mỗi phân hệ có 7 main flow và 2 task AI tự train. Cài app native rồi chụp màn hình chưa hoàn thành phần custom/AI.
- Nhãn trạng thái nghiệp vụ phải được ánh xạ sang field/action native. Khi cần review mở rộng, dùng field riêng; không tự viết giá trị lạ vào `state` core.

## 2. Khai báo và cấu trúc add-on

```text
src/addons/erp_sales_student/
├── __init__.py
├── __manifest__.py
├── models/__init__.py
├── models/sale_order.py
├── security/                 # Group/ACL/rule cho model hoặc quyền mới
├── views/sale_order_views.xml
├── data/                     # Cron, sequence, job function nếu có
├── demo/                     # Dữ liệu giả với XML ID ổn định
└── tests/__init__.py
```

Ví dụ minh họa thêm ghi chú trên báo giá; các snippet dưới đây chưa được cài vào một Odoo instance:

```python
# __manifest__.py
{
    "name": "ERP Sales Student",
    "version": "19.0.1.0.0",
    "license": "LGPL-3",
    "depends": ["base", "sale_management"],
    "data": ["views/sale_order_views.xml"],
    "demo": [],
    "installable": True,
    "application": False,
}
```

Import `models` trong init gốc, import `sale_order` trong init models. File chưa import/khai báo manifest không tự nạp. Nếu thêm model mới, nạp group trước ACL/rule/view tham chiếu nó. [Nguồn manifest](https://www.odoo.com/documentation/19.0/developer/reference/backend/module.html).

## 3. Kế thừa model và view

```python
from odoo import api, fields, models
from odoo.exceptions import ValidationError


class SaleOrder(models.Model):
    _inherit = "sale.order"

    erp_student_note = fields.Char(string="Ghi chú thực hành", copy=False)

    @api.constrains("erp_student_note")
    def _check_erp_student_note(self):
        for order in self:
            if order.erp_student_note and len(order.erp_student_note) > 200:
                raise ValidationError("Ghi chú thực hành tối đa 200 ký tự.")
```

```xml
<odoo>
    <record id="sale_order_form_student_note" model="ir.ui.view">
        <field name="name">sale.order.form.student.note</field>
        <field name="model">sale.order</field>
        <field name="inherit_id" ref="sale.view_order_form"/>
        <field name="arch" type="xml">
            <xpath expr="//sheet" position="inside">
                <group string="Thực hành">
                    <field name="erp_student_note"/>
                </group>
            </xpath>
        </field>
    </record>
</odoo>
```

Model và view ID trên đã đối chiếu source 19.0. Giữ ACL/rule native khi chỉ thêm field; không tạo ACL rộng để cho chạy. Override action phải giữ contract và gọi `super()` đúng một lần. Không dùng `write({"state": "posted"})` thay quy trình ghi sổ.

Compute dùng `@api.depends`; invariant phía server dùng constraint/service. `onchange`, readonly/invisible và menu chỉ hỗ trợ UI. Khi field không xuất hiện trong create/write, kiểm tra thêm ở action tương ứng, không dựa duy nhất vào decorator. [Nguồn inheritance](https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101/12_inheritance.html).

Dùng XML của đúng phiên bản; không chép `attrs/states` hoặc `<tree>` từ bản cũ khi chưa đối chiếu 19.0.

## 4. Quyền và khác biệt phiên bản

ACL cấp quyền model và cộng dồn giữa các group. Record rule giới hạn bản ghi; không có rule áp dụng có thể vẫn truy cập được nếu ACL cho phép. Group rules có thể mở rộng nhau, global rules kết hợp theo giao. Public method có thể bị gọi qua RPC nên phải kiểm tra quyền/trạng thái ở server. [Nguồn security](https://www.odoo.com/documentation/19.0/developer/reference/backend/security.html).

Test bằng ordinary user, user khác module, hai user cùng module, hai company và user vừa mất group; bao phủ CRUD/RPC/export/attachment/job. Không dùng `sudo()` để làm test pass. Model học tập mới cần group, ACL tối thiểu và rule owner/company. Với native app phải kiểm tra effective permissions gồm implied groups/dependencies.

**Đã đối chiếu source 19.0:** `res.groups` dùng `privilege_id`; không gắn `category_id` trực tiếp theo snippet cũ. Nhân sự public có `hr.version`; không tự thêm `hr_contract` từ tài liệu 18.0 vào depends.

## 5. Transaction, snapshot và queue

- Để ORM quản lý transaction request/job; không tự `env.cr.commit()` giữa action để lưu tạm.
- Idempotency có business key và constraint DB; check-before-create chưa đủ. Đối chiếu `models.Constraint` của 19.0 khi khai báo.
- Lưu input/version/hash/actor trong snapshot có quyền; sửa nguồn khiến đề nghị cũ hết hiệu lực. Lịch sử không ghi đè.
- Không parse tài liệu/gọi model dài trong onchange, compute hoặc RPC chờ kết quả.
- Có thể dùng **OCA queue_job nhánh 19.0** đã đối chiếu, với dependency/job function/channel/runner/retry rõ ràng. Job được lưu trong transaction Odoo, rollback phải hủy enqueue; không bê dispatch sau commit của framework khác sang.
- `identity_key` hỗ trợ dedup, không thay constraint nghiệp vụ hoặc đối soát hiệu ứng ngoài DB. Job kiểm tra lại user/company/nguồn trước khi công bố.
- `ir.cron` dành cho tác vụ chia lô phù hợp, có ngân sách và tiến độ; một cron bị LLM block lâu chưa phải queue hoàn chỉnh.

[OCA queue_job](https://github.com/OCA/queue/tree/19.0/queue_job), [Scheduled Actions](https://www.odoo.com/documentation/19.0/developer/reference/backend/actions.html).

Tiền theo field/currency/rounding của Odoo và policy đã chốt, không cố định 2 số lẻ mọi currency. Thời gian theo quy ước Odoo và timezone người dùng; test DST/qua ngày/business calendar.

## 6. AI tự build và không gọi API bên thứ ba

Áp dụng [chuẩn AI](../AI_REQUIREMENTS_STANDARD.md): dataset/nhãn/split, train/fine-tune tham số, checkpoint, hai baseline, hai ablation, metric/slices/CI, model card và tích hợp.

Nguồn tham khảo có thể dùng cloud, nhưng target chỉ dùng model nhóm tự vận hành, gồm Qwen 2.5/embedding/rerank/OCR/verifier/judge. Không bật provider/server action/AI field tự gọi dịch vụ ngoài. Adapter Odoo chỉ gọi service nội bộ đã allowlist, validate schema/output và lưu proposal có người duyệt. Chạy offline và nộp deny-egress/trace theo LOCAL-01..03; boolean config không chứng minh đã chặn mạng.

## 7. Demo, test và upgrade

Demo có XML ID ổn định trong `demo/`, được khai báo manifest. Tạo user/group/company riêng, mật khẩu bàn giao ngoài Git; không hard-code admin/password trong XML public.

Viết `TransactionCase` cho model/constraint/permission và `HttpCase` cho web/RPC phù hợp; import test trong `tests/__init__.py`. Dùng `with_user()` và company đúng thay vì mọi assertion bằng superuser. [Nguồn testing](https://www.odoo.com/documentation/19.0/developer/reference/backend/testing.html).

Trên database test riêng sau khi chuẩn bị đúng bản Odoo, addons_path và dependencies:

```bash
./odoo-bin -d odoo_student_test -i erp_sales_student --test-enable --stop-after-init
./odoo-bin -d odoo_student_test -u erp_sales_student --test-enable --stop-after-init
```

Test install mới/upgrade, dữ liệu cũ, queue, quyền và rollback. Không uninstall app để ẩn tính năng; dùng feature flag/group và giữ kế hoạch bảo toàn dữ liệu.

## 8. PR và nghiệm thu

Nộp mapping native/custom/AI, FR/MF/RQ/AC, edition/nguồn, manifest/dependencies/import, model/view/XML ID, effective groups/ACL/rules/company, demo, queue, migration, tests, model artifacts và runbook. Leader review rồi tích hợp theo [mẫu PR](../PULL_REQUEST_TEMPLATE.md).

Các snippet được kiểm tra cú pháp; chưa có bằng chứng cài add-on hoặc test trong Odoo instance. Xem IMPLEMENTATION_AUDIT.md để biết trạng thái thực tế.
