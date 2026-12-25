# Bộ yêu cầu Odoo cho 24 phân hệ

Bản chuyển thể ngày 16/12/2026 từ bộ ERP.Core. Baseline custom Odoo 19.0. Có **168 main flow, 48 task AI, 120 RQ-CORE và 480 RQ-AI**; mỗi module có 4 file Markdown riêng.

**Bắt buộc đọc:** [custom Odoo](Documents/CUSTOMIZATION_GUIDE.md), [chuẩn AI](AI_REQUIREMENTS_STANDARD.md), [nguồn](REFERENCE_SOURCES.md), [hiện trạng](IMPLEMENTATION_AUDIT.md). Chỉ Leader tích hợp repo gốc.

| Module | Native/public dependencies | Hai chức năng AI | Bộ tài liệu |
| --- | --- | --- | --- |
| Accounting | account | Xếp hạng phương án đối soát ngân hàng; Dự báo dòng tiền theo đơn vị và kịch bản | [Mở bộ](Accounting/README.md) |
| Knowledge | base, mail | Tìm tri thức theo câu hỏi có phiên bản và quyền; Tạo đề xuất bài tri thức từ hồ sơ đã giải quyết | [Mở bộ](Knowledge/README.md) |
| Sign | base, mail | Trích điều khoản và thông tin quan trọng trước ký; Đánh dấu sai khác điều khoản so với playbook đã duyệt | [Mở bộ](Sign/README.md) |
| CRM | crm | Chấm xác suất chuyển đổi lead theo snapshot; Phát hiện lead/khách trùng có sai khác thông tin | [Mở bộ](CRM/README.md) |
| Studio | base, web | Chuyển mô tả tùy biến thành schema/DSL an toàn; Gợi ý giá trị trường có kiểu từ ngữ cảnh hồ sơ | [Mở bộ](Studio/README.md) |
| Subscriptions | base, mail, sale_management | Dự đoán nguy cơ không gia hạn theo cửa sổ; Xếp hạng gói nâng cấp phù hợp lịch sử sử dụng | [Mở bộ](Subscriptions/README.md) |
| AI | base, mail | Rerank bằng model học trên truy vấn–đoạn chứng cứ ERP; Kiểm chứng claim–nguồn và quyết định từ chối trả lời | [Mở bộ](AI/README.md) |
| POS | point_of_sale | Gợi ý bổ sung giỏ hàng tại quầy; Tóm tắt sản phẩm có ràng buộc số liệu tại quầy | [Mở bộ](POS/README.md) |
| Discuss | mail | Tóm tắt luồng thảo luận có trích dẫn tin nhắn; Trích hành động, người nhận và thời hạn từ hội thoại | [Mở bộ](Discuss/README.md) |
| Documents | base, mail | Phân loại tài liệu và đề xuất vị trí trong cây thư mục; Trích metadata có schema theo loại tài liệu | [Mở bộ](Documents/README.md) |
| Project | project | Đề xuất phân rã WBS có cấu trúc và truy vết phạm vi; Nhận diện rủi ro tiến độ từ snapshot dự án | [Mở bộ](Project/README.md) |
| Timesheets | hr_timesheet, project | Gợi ý công việc cho bản ghi giờ nháp; Sinh mô tả công việc khách hàng từ log có nguồn | [Mở bộ](Timesheets/README.md) |
| Invoicing | account | Trích xuất hóa đơn nhiều mẫu và nhiều dòng; Dự đoán chậm thanh toán theo hóa đơn | [Mở bộ](Invoicing/README.md) |
| Planning | base, mail, resource | Ước lượng thời lượng công việc trước khi xếp lịch; Xếp hạng nguồn lực hợp lệ cho công việc | [Mở bộ](Planning/README.md) |
| Helpdesk | base, mail | Phân loại ticket đa nhãn và đề nghị hàng đợi; Truy xuất lời giải/tài liệu phù hợp ticket | [Mở bộ](Helpdesk/README.md) |
| Ecommerce | website_sale | Tìm sản phẩm theo ý nghĩa và điều kiện mua; Gợi ý sản phẩm cá nhân hóa theo phiên/khách | [Mở bộ](Ecommerce/README.md) |
| Website | website | Tìm nội dung website theo ý nghĩa và trạng thái công bố; Soạn nội dung trang theo brief và nguồn được duyệt | [Mở bộ](Website/README.md) |
| EmailMarketing | mass_mailing | Gợi ý khung giờ gửi từ lịch sử tương tác; Soạn email cá nhân hóa có ràng buộc nguồn và consent | [Mở bộ](EmailMarketing/README.md) |
| Purchase | purchase, purchase_stock | Dự báo trễ giao theo dòng đơn mua; Ghép dòng hóa đơn với dòng PO/phiếu nhận | [Mở bộ](Purchase/README.md) |
| Inventory | stock | Dự báo nhu cầu đa SKU/kho có khoảng bất định; Phát hiện bất thường luân chuyển và điều chỉnh tồn | [Mở bộ](Inventory/README.md) |
| Manufacturing | mrp | Phát hiện lỗi ngoại quan từ ảnh kiểm tra thành phẩm; Dự báo thời lượng công đoạn và ảnh hưởng chi phí | [Mở bộ](Manufacturing/README.md) |
| Sales | sale_management, sale_stock | Dự báo doanh thu theo pipeline và kỳ; Gợi ý bán kèm theo ngữ cảnh báo giá | [Mở bộ](Sales/README.md) |
| Employees | hr, hr_holidays, hr_skills | Trích và chuẩn hóa kỹ năng từ hồ sơ có consent; Gợi ý đào tạo theo kỹ năng còn thiếu | [Mở bộ](Employees/README.md) |
| Dashboard | spreadsheet_dashboard | Dự báo KPI có phân cấp và khoảng tin cậy; Phát hiện và giải thích bất thường KPI | [Mở bộ](Dashboard/README.md) |

Nguồn nghiệp vụ 18.0 được giữ với giới hạn đã nêu; điểm mở rộng/code syntax đối chiếu 19.0. Không tự đặt approval, thuế, SLA hoặc điều kiện pháp lý khi chưa có dẫn chứng/chốt G0.

Nhóm dùng native models/actions qua inheritance, bổ sung phần custom còn thiếu và tự train hai model. Apps ngoài repo public phải xác minh edition hoặc chọn phương án tự xây. Không gọi AI API bên thứ ba.
