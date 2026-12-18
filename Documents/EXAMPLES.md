# Documents — Bài mẫu chuyển thể sang Odoo

Đích bài mẫu: **Kiểm tra cây thư mục trước đề nghị di chuyển**. Truy vết 5 luồng nền và các hợp đồng RQ-CORE trong [yêu cầu](REQUIREMENTS.md).

Đây là hướng dẫn/data mẫu, chưa có add-on Odoo chạy trong workspace. Dùng model/view/action native đã chốt ở CUSTOMIZATION.md; các JSON sau là fixture logic, không phải payload đáng tin từ client hoặc dataset đủ train AI.

## 1. Tạo nháp và kiểm tra hợp lệ

```json
{
  "folders": [
    {
      "id": "root",
      "parent_id": null
    },
    {
      "id": "research",
      "parent_id": "root"
    },
    {
      "id": "papers",
      "parent_id": "research"
    }
  ]
}
```

- Map dữ liệu vào field/currency/UoM/quan hệ của bản cài; lấy giá/tồn/quyền/consent từ server khi làm thật.
- Tạo ordinary user A/B, group và company test; snapshot/version và trace FR/MF.
- Thực hiện action có kiểm tra quyền server và validator phù hợp; giữ transaction, không tự commit hoặc viết state core.
- Nếu dùng queue_job, job/snapshot cùng transaction; rollback không để job mồ côi. Kết quả đề nghị khác trạng thái chứng từ thật.

## 2. Ngoại lệ có dữ kiện cụ thể

```json
{
  "folders": [
    {
      "id": "root",
      "parent_id": "papers"
    },
    {
      "id": "papers",
      "parent_id": "root"
    }
  ]
}
```

Thiết kế expected issues từ invariant RQ-CORE. Không chỉ hiển thị lỗi: assert record/state/tổng/quan hệ không bị thay sai khi action thất bại. Không dùng check fixture này để tuyên bố model AI đã train.

## 3. Version, quyền và đồng thời

1. Lưu snapshot v1 từ dữ liệu ngoại lệ.
2. Tạo yêu cầu kiểm tra, sửa thành v2 hợp lệ; kết quả cho v1 phải expired/rejected.
3. Chạy v2, giữ liên kết input/model/source version và quyền hiện hành.
4. User B cùng group không đọc được bản của A nếu policy owner-only; kiểm cả export/attachment/RPC và company khác.
5. Gọi action trực tiếp bằng RPC và gửi lại cùng business key; không tạo chứng từ/charge/job effect trùng.
6. Thu hồi group/nguồn khi job đang xử lý, test lại trước công bố; không `sudo()` để bỏ qua.

## 4. Phần AI và giới hạn

- DOC-AI-01: Phân loại tài liệu và đề xuất vị trí trong cây thư mục.
- DOC-AI-02: Trích metadata có schema theo loại tài liệu.

Xem input/target/model/metric ở REQUIREMENTS.md mục 13 và CUSTOMIZATION.md. Baseline/validator, snippet inheritance, XML demo và prompt không thay checkpoint đã học. Chức năng AI chạy nội bộ; không dùng provider bên thứ ba.

documents không có trong kho public đã kiểm tra. Không coi access_token/public attachment là ACL nội bộ; chốt storage, phiên bản và retention trước code.

Nộp tests được import đúng, kết quả install/upgrade và model evaluation thực. Không lấy kết quả chạy của ERP.Core gốc làm bằng chứng Odoo đã hoạt động.
