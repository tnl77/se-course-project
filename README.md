# Odoo — Bộ tài liệu sinh viên custom ERP

[Đi vào mục lục 24 phân hệ](REQUIREMENTS.md). Mỗi `Odoo/<Module>/` có `README.md`, `REQUIREMENTS.md`, `CUSTOMIZATION.md`, `EXAMPLES.md`.

- Giữ 7 main flow/module và đủ 2 task AI tự build, nguồn, dữ liệu/nhãn, baseline/ablation/metric và AC.
- Hướng dẫn custom bằng Odoo model/view inheritance, manifest, groups/ACL/record rules, company, ORM, queue và test.
- Baseline kỹ thuật 19.0; public add-on names và các điểm groups/HR đã đối chiếu source. Apps ngoài kho Community phải chốt edition/phương án riêng.
- Chỉ Leader push/merge/tag repo gốc của đồ án; sinh viên làm trên fork.
- Module AI và các model của đề bài chạy nội bộ; cấm API bên thứ ba theo chuẩn LOCAL.

**Hiện tại là bộ tài liệu, chưa phải Odoo instance/add-on đã cài.** Tài khoản demo ở ERP.Core cổng 8080 thuộc ứng dụng gốc; không phải `res.users` của một database Odoo. Nhóm Odoo tạo demo users/groups riêng theo CUSTOMIZATION_GUIDE và EXAMPLES.

Đọc [hướng dẫn custom](Documents/CUSTOMIZATION_GUIDE.md), [chuẩn AI](AI_REQUIREMENTS_STANDARD.md), [nguồn](REFERENCE_SOURCES.md), [hiện trạng](IMPLEMENTATION_AUDIT.md) và [mẫu PR](PULL_REQUEST_TEMPLATE.md) trước khi làm.

## Môi trường chạy Odoo

Mã add-on đặt trong `src/addons/`; Compose, cấu hình và template môi trường nằm trong `src/`. Tạo `.env` từ `.env.example` và `config/odoo.conf` từ `config/odoo.conf.example` trong `src/` khi thiết lập lần đầu, sau đó điền thông tin PostgreSQL và mật khẩu quản trị cục bộ.

Chạy từ thư mục `src/`:

```powershell
docker compose up -d
```

PostgreSQL cần chạy riêng và có thể truy cập theo cấu hình `.env`. Không commit `.env`, `config/odoo.conf` hoặc dữ liệu trong `backups/`.
