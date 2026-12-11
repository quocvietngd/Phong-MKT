# Sổ tay dự án Nora Care của Sóc Tỉ Mỉ — Data & Báo cáo
> Chỉ Sóc Tỉ Mỉ ghi vào tệp này (Sói Đầu Đàn ghi thêm phản hồi của Giám đốc). Đọc trước mỗi nhiệm vụ.

## Phản hồi từ Giám đốc (luôn áp dụng)
(chưa có)

## Điều đã học / cách làm hiệu quả
- **Nguồn số liệu dân số/thu nhập:** Cục Thống kê (nso.gov.vn): Khảo sát mức sống dân cư (công bố ~tháng 7 năm sau), Điều tra biến động dân số 1/4 (công bố ~tháng 8 năm sau), Báo cáo hộ tịch (~tháng 11). Số trẻ sinh theo thành phố thường chỉ xuất hiện qua báo chí trích Chi cục Dân số/UBND.
- **Bẫy dữ liệu TP.HCM:** từ 1/7/2025 TP.HCM gộp Bình Dương + Bà Rịa–Vũng Tàu (13,8 triệu dân). Số trẻ sinh/TFR trước và sau sáp nhập không so sánh được. Số sinh 2025 theo địa giới mới chưa có (2 con số 74,8k quy năm và 107.970 lệch nhau lớn).
- **Q&Me** (khảo sát online) cho tỷ lệ hộ thu nhập cao nghiêng lên. Ưu tiên nhóm ngũ phân vị của Khảo sát mức sống khi có.
- **Mạng của phiên làm việc:** WebFetch/curl tới vnexpress.net, vietnamplus.vn, nso.gov.vn, quanlynhanuoc.vn bị chặn (ENOTFOUND). Chỉ dùng được trích dẫn từ WebSearch. Phải ghi rõ độ tin cậy.
- **Mô hình phễu:** script mẫu dạng TAM = sinh × gói tham chiếu; SAM = sinh × %khá giả × %vùng phục vụ × %thâm nhập; SOM = SAM × thị phần; AOV = %mua 10 buổi × gói 10 + phần còn lại × 2 buổi lẻ. Giữ số sinh và vùng phục vụ cố định giữa kịch bản để tránh nhân sai số.

## Phát hiện quan trọng
- 2026-12-07: SAM cơ sở ~111 tỷ/năm; SOM 12 tháng ~2,2 tỷ (~185tr/tháng → ngân sách MKT 25% ≈ 46tr/tháng). Bảo mẫu là dòng lớn nhất theo giá trị (~44% SAM). Mọi tỷ lệ thâm nhập là [Giả định]: hiệu chỉnh ngay khi có số bán hàng.

## Việc đang dở
- Chờ Giám đốc duyệt bộ 8 KPI đề xuất (kpi-va-so-lieu.md). Sau 2–3 tháng có số bán hàng: hiệu chỉnh mô hình quy mô thị trường (tỷ lệ 10 buổi, thâm nhập, thị phần).
- Cần chốt số trẻ sinh TP.HCM 2025 (Niên giám TP.HCM) và mở lại các trang nguồn bị chặn.

## Lịch sử công việc
| Ngày | Việc | File |
|---|---|---|
| 2026-12-07 | Ước tính quy mô thị trường mẹ & bé HN+HCM (TAM/SAM/SOM, 3 kịch bản) + 8 KPI đề xuất | du-an/nora-care/cong-viec/phan-tich/2026-12-07-quy-mo-thi-truong-me-va-be.md |
