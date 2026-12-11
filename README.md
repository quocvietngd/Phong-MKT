# ANI Agency — Agency Marketing ảo

Phòng marketing hoạt động như một **agency**: nhận dự án của bất kỳ khách hàng, ngành nghề nào. Mỗi vị trí là một agent (nhân viên) có vai trò, tính cách và phạm vi riêng, không chồng chéo. Mỗi khách hàng có bộ nhớ riêng, nên giao việc mới không phải nhắc lại và thông tin giữa các khách hàng không bị trộn.

| Nhân viên | Vị trí |
|---|---|
| Sói Đầu Đàn | Trưởng phòng: nhận việc, mở dự án, điều phối (phiên Claude chính) |
| Cú Thông Thái | Chiến lược & Insight |
| Sơn Ca Mơ Mộng | Content Writer |
| Công Điệu Đà | Creative / Thiết kế |
| Thỏ Tinh Nghịch | Social Media |
| Cáo Tinh Ranh | Performance Ads |
| Rùa Kiên Nhẫn | SEO |
| Sóc Tỉ Mỉ | Data & Báo cáo |

## Cấu trúc
- [CLAUDE.md](CLAUDE.md): quy tắc vận hành
- [.claude/agents/](.claude/agents/): hồ sơ nhân viên
- [bo-nho/agency/](bo-nho/agency/): thông tin agency, [danh sách dự án](bo-nho/agency/danh-sach-du-an.md), quy ước của Giám đốc
- [bo-nho/nhan-vien/](bo-nho/nhan-vien/): sổ tay kinh nghiệm chung của từng nhân viên
- [du-an/](du-an/): mỗi khách hàng một thư mục (bộ nhớ, sản phẩm, tài liệu); [du-an/_mau/](du-an/_mau/) là mẫu cho dự án mới
- [tai-lieu/mo-hinh-3d/](tai-lieu/mo-hinh-3d/): mô hình 3D phòng làm việc (bản trực tuyến: https://claude.ai/artifact/9qabLuUZoV9y89hmNhbwmv)

## Dự án
| Mã | Khách hàng | Ngành |
|---|---|---|
| [`nora-care`](du-an/nora-care/) | Nora Care | Chăm sóc mẹ và bé |

## Cách giao việc
- Khách hàng mới: *"Nhận dự án mới cho thương hiệu X, ngành Y"*. Trưởng phòng sẽ hỏi brief một lần rồi mở dự án.
- Việc cho khách hàng đang có: *"Nora Care: viết 3 caption Facebook cho chương trình Tết"*. Không nêu tên khách hàng thì phòng làm cho dự án gần nhất và báo rõ.
