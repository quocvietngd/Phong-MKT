# Quy mô thị trường dịch vụ chăm sóc mẹ và bé — Nora Care (Hà Nội + TP.HCM)
> Người làm: Sóc Tỉ Mỉ (phan-tich) · Ngày: 2026-12-07 · Trạng thái: bản ước tính lần 1, chờ Giám đốc xem
> Ký hiệu: **[Nguồn n]** = số liệu công khai (danh sách ở mục 7) · **[Giả định]** = tỷ lệ tự đặt, chưa có dữ liệu · **[Nhận định]** = kết luận của Sóc Tỉ Mỉ
> Tính toán bằng Python. Các bước tính và tham số đều ghi trong file này để kiểm tra lại được.

## Kết luận (đọc trước)
1. **Dữ liệu cho thấy:** hai thành phố có khoảng **160–190 nghìn ca sinh/năm**. Hà Nội có 83.908 trẻ sinh năm 2025 [Nguồn 1]. Số của TP.HCM sau sáp nhập chưa chắc chắn, khoảng 75–108 nghìn [Nguồn 3, 4]. Mức chi lý thuyết, nếu mọi gia đình đều mua theo giá Nora (TAM), là **khoảng 7.900 tỷ đồng/năm**. Con số này chỉ là trần, không dùng để lập kế hoạch.
2. **Thị trường Nora thực sự với tới được (SAM) nhỏ hơn rất nhiều:** khoảng **111 tỷ đồng/năm** ở kịch bản cơ sở, dao động **25–300 tỷ** giữa kịch bản thận trọng và lạc quan. Lý do là giá Nora chỉ phù hợp nhóm khoảng 13–15% hộ thu nhập cao, và chỉ một phần trong số đó dùng dịch vụ trả phí.
3. **Phần Nora có thể giành được trong 12 tháng đầu (SOM, 2% của SAM):** khoảng **2,2 tỷ đồng/năm** (~185 triệu/tháng, ~370 khách mới/năm, ~31 khách/tháng). Ngân sách marketing ở mức 25% tương ứng **~46 triệu/tháng**. Thận trọng: 0,25 tỷ/năm. Lạc quan: 12 tỷ/năm.
4. **Dòng có giá trị lớn nhất là bảo mẫu (~44% SAM cơ sở), tiếp theo là mẹ sau sinh (~27%).** Mẹ bầu và bé có giá trị mỗi khách thấp hơn, nhưng là cửa vào và nguồn bán chéo. [Nhận định] Tăng trưởng của Nora phụ thuộc chủ yếu vào hai đòn bẩy: **tỷ lệ chuyển từ buổi lẻ lên liệu trình 10 buổi** và **bán chéo sang bảo mẫu**. Hai chỉ số này được đưa vào bộ KPI ở mục 5.
5. **Mọi tỷ lệ trong phễu đều là giả định.** Kết quả của mô hình phụ thuộc mạnh vào các giả định này. Cần dữ liệu bán hàng thật trong 2–3 tháng đầu để hiệu chỉnh (xem mục 6).

---

## 1. Số liệu công khai đã thu thập

> **Lưu ý về độ tin cậy:** phiên làm việc này **không mở trực tiếp được trang gốc** (các tên miền vnexpress.net, vietnamplus.vn, nso.gov.vn, quanlynhanuoc.vn bị chặn mạng). Mọi số liệu dưới đây lấy từ **trích dẫn trong kết quả tìm kiếm** kèm URL bài gốc. Cần mở lại để đối chiếu trước khi dùng trong tài liệu đối ngoại.

### 1.1 Dân số và số trẻ sinh
| Chỉ số | Hà Nội | TP.HCM (sau sáp nhập từ 7/2025, gồm Bình Dương, Bà Rịa–Vũng Tàu cũ) | Nguồn, năm | Độ tin cậy |
|---|---|---|---|---|
| Dân số | ~8,85 triệu (dân số trung bình 2025) | 13.803.797 người (cuối 2025) | [Nguồn 2] Niên giám 2025 qua báo chí; [Nguồn 3] | Trung bình–cao |
| Số trẻ sinh cả năm 2025 | **83.908** | **Chưa có số cả năm cho địa giới mới.** Báo cáo của Chi cục Dân số ngày 03/12/2025 ghi **107.970 trẻ**, kèm lưu ý đây là "dữ liệu nền lõi đô thị/chuyển tiếp", **không đại diện cho toàn Thành phố mới**, và chưa rõ kỳ tính | [Nguồn 1] (số của UBND Hà Nội trong hồ sơ chính sách); [Nguồn 4] | HN: trung bình. HCM: thấp |
| Số trẻ sinh 6 tháng đầu 2026 | 37.629 (giảm 2.873 so với cùng kỳ 2025) | 36.103 (18.676 nam, 17.427 nữ) | [Nguồn 1]; [Nguồn 5] | Trung bình |
| Tổng tỷ suất sinh (con/phụ nữ) | **1,87** (2025) | **1,51** (2025, tăng từ 1,45). Lúc mới sáp nhập (7/2025): 1,43 | [Nguồn 1]; [Nguồn 3, 6] | Trung bình |
| Tham chiếu cả nước | 1,93 theo Điều tra biến động dân số 1/4/2025; 1,66 theo dữ liệu hộ tịch 2025 | | [Nguồn 7] | Trung bình–cao |
| Tuổi trung bình của mẹ khi sinh | **29,6** | **30,0** (cao nhất cả nước). Cả nước: 28,7 | [Nguồn 8] (Báo cáo hộ tịch 2025 qua Đại Đoàn Kết) | Trung bình |

**Số trẻ sinh/năm dùng trong mô hình**
- Hà Nội: **83.908** (năm 2025, số thật). Nếu năm 2026 tiếp tục giảm như nửa đầu năm, quy ra cả năm được khoảng 78.000. Cách quy: nửa đầu 2025 chiếm 48,3% cả năm 2025 (40.502/83.908), lấy 37.629 chia cho 0,483.
- TP.HCM: **90.000 [Giả định]**, tức điểm giữa của khoảng 74.800–108.000. Cận dưới: 36.103 trẻ của nửa đầu 2026 quy ra cả năm theo đúng tỷ lệ mùa vụ của Hà Nội (cách quy này cũng là một giả định). Cận trên: con số 107.970 trong báo cáo 12/2025.
- [Nhận định] Với 13,8 triệu dân, 75 nghìn ca sinh/năm là thấp bất thường. Tỷ suất sinh thô chỉ khoảng 5,4‰, trong khi Hà Nội ~9,5‰. Nhiều khả năng số đếm của địa bàn mới sáp nhập chưa đầy đủ. **Cần lấy Niên giám Thống kê TP.HCM 2025** để chốt số.
- Độ nhạy: nếu TP.HCM là 75 nghìn hoặc 108 nghìn ca thay vì 90 nghìn, SAM của TP.HCM giảm khoảng 17% hoặc tăng khoảng 20%.

### 1.2 Thu nhập và nhóm khá giả
| Chỉ số | Hà Nội | TP.HCM | Nguồn, năm | Độ tin cậy |
|---|---|---|---|---|
| Thu nhập bình quân đầu người/tháng | **8,374 triệu** (cao nhất cả nước) | **8,064 triệu** (thứ 2) | [Nguồn 9] Khảo sát mức sống dân cư 2025, Cục Thống kê công bố 7/2026 | Cao (thống kê chính thức) |
| Nhóm 20% thu nhập cao nhất, bình quân đầu người/tháng | **16,085 triệu** (gấp 4,6 lần nhóm nghèo nhất) | Chưa tìm được | [Nguồn 9] | Cao |
| Tham chiếu cả nước: nhóm 20% cao nhất | 11,8 triệu/người/tháng | | [Nguồn 9] | Cao |
| Tỷ lệ hộ có thu nhập 35–39,9 triệu/tháng | 11% | 15,5% | [Nguồn 10] Q&Me, công bố 2/2025 | **Thấp–trung bình:** khảo sát trực tuyến, mẫu thường nghiêng về nhóm thu nhập cao |
| Tỷ lệ hộ có thu nhập từ 40 triệu/tháng | 1,8% | 5,8% | [Nguồn 10] | như trên |
| Gộp: hộ có thu nhập từ 35 triệu/tháng | **12,8%** | **21,3%** | Tính từ [Nguồn 10] | như trên |
| Hộ có thu nhập trên 30 triệu/tháng (2 thành phố gộp) | ~30% | | [Nguồn 10] | như trên |
| Tự nhận là "trung lưu" | 83% | 92% | [Nguồn 11] Hill ASEAN, chưa rõ năm | **Không dùng:** đây là cảm nhận, không phải thu nhập |

**Quy giá Nora ra mức thu nhập phù hợp** [Nhận định]: gói mũi nhọn Hương Sắc Tái Sinh Cao cấp 10 buổi giá 9 triệu. Với hộ thu nhập 35 triệu/tháng, khoản này bằng khoảng 26% thu nhập một tháng. Như vậy khách mục tiêu thực tế nằm trong **nhóm 20% thu nhập cao nhất**, phần lớn ở nhóm 10–15% trên cùng. Ví dụ: nhóm 20% cao nhất ở Hà Nội có 16,1 triệu/người/tháng. Hộ 3 người thì thu nhập hộ khoảng 48 triệu/tháng [Giả định: quy mô hộ, chưa lấy được số chính thức].

### 1.3 Sinh mổ
| Chỉ số | Giá trị | Nguồn, năm | Độ tin cậy |
|---|---|---|---|
| Tỷ lệ mổ lấy thai cả nước | **37%** (2022). Năm 2005 là 12%. WHO khuyến cáo dưới 15% | [Nguồn 12] Bộ Y tế, qua báo chí | Trung bình |
| Hà Nội / TP.HCM | 31,3% / 29,5% | [Nguồn 12] | **Thấp:** bài báo không ghi năm, nhiều khả năng đã cũ |
| Nhóm giàu nhất / sinh tại cơ sở tư nhân | **44,2% / 48,6%** | [Nguồn 13] Điều tra SDGCW (MICS) 2020–2021, Tổng cục Thống kê và UNICEF | Trung bình–cao, số liệu cả nước |
| Một số bệnh viện | 50–60% | [Nguồn 12] | Thấp |

[Nhận định] Khách mục tiêu của Nora thuộc nhóm thu nhập cao, thường sinh ở bệnh viện tư, nên **có thể 40–50% đã sinh mổ**. Trong kịch bản cơ sở, nhóm này tương ứng **khoảng 2.300–2.900 mẹ sau sinh/năm** trong SAM dòng sau sinh (5.858 mẹ). Đây là nhóm lo nhất về an toàn khi được chăm sóc, nên đúng là nơi lợi thế "có bác sĩ theo sát" của Nora phát huy.

---

## 2. Cách dựng phễu

```
TAM (trần lý thuyết)  = Số ca sinh/năm × Giá trị gói tham chiếu của Nora
SAM (Nora với tới)    = Số ca sinh × % hộ khá giả × % trong vùng phục vụ × % dùng dịch vụ trả phí loại này
SOM (12 tháng đầu)    = SAM × Thị phần Nora giành được
Doanh thu             = Số khách × Giá trị trung bình mỗi khách (AOV)
AOV (mẹ bầu/sau sinh/bé) = % mua liệu trình 10 buổi × giá gói 10 buổi + % chỉ mua lẻ × chi tiêu lẻ (2 buổi niêm yết)
```
- Mỗi ca sinh = 1 mẹ bầu = 1 mẹ sau sinh = 1 trẻ sơ sinh = 1 gia đình có thể cần bảo mẫu. Bốn nhóm **chồng lên cùng một gia đình**. Vì vậy cộng doanh thu bốn dòng thì được, nhưng **không được cộng số người** thành "số khách".
- AOV chỉ tính **giao dịch đầu tiên trong năm**, chưa tính mua lại hay khách chuyển từ dòng này sang dòng khác. Vì vậy SAM và SOM có thể đang hơi thấp so với thực tế.

### 2.1 Giá trị gói tham chiếu (từ `du-an/nora-care/bo-nho/san-pham.md`)
| Nhóm | Gói 10 buổi tham chiếu | Chi tiêu lẻ (2 buổi niêm yết) | Ghi chú |
|---|---|---|---|
| Mẹ bầu | An Thai Dưỡng Sắc Nâng cao 10 buổi = **7,5 triệu** | Cơ bản 2 × 700.000 = 1,4 triệu | Gói phù hợp nhất cho P1 |
| Mẹ sau sinh | Hương Sắc Tái Sinh Cao cấp 10 buổi = **9,0 triệu** | Nâng cao 2 × 1.000.000 = 2,0 triệu | Gói mũi nhọn |
| Trẻ sơ sinh | Ngọc Nhi An Lành Cao cấp 10 buổi = **4,0 triệu** | Cơ bản 2 × 450.000 = 0,9 triệu | |
| Bảo mẫu | Gói 24h = **2,5 triệu/ngày** × số ngày | — | Thận trọng 5 ngày / cơ sở 10 ngày / lạc quan 14 ngày |

---

## 3. Các tỷ lệ giả định và lý do

| Tham số | Thận trọng | Cơ sở | Lạc quan | Lý do |
|---|---|---|---|---|
| Số ca sinh/năm HN / HCM | 83.908 / 90.000 (giữ nguyên ở cả 3 kịch bản) | | | Đây là sai số của dữ liệu, không phải biến kịch bản. Độ nhạy ghi ở mục 1.1 |
| % hộ khá giả, đủ khả năng chi theo giá Nora: **HN** [Giả định] | 8% | 13% | 20% | Cơ sở ≈ tỷ lệ hộ có thu nhập từ 35 triệu/tháng theo Q&Me (12,8%). Lạc quan = nhóm 20% thu nhập cao nhất (Khảo sát mức sống). Thận trọng: chỉ lớp trên cùng, vì khảo sát trực tuyến dễ phóng đại thu nhập |
| % hộ khá giả: **HCM** [Giả định] | 8% | 15% | 21% | Q&Me cho HCM 21,3%. Cơ sở hạ xuống 15% vì địa giới mới gồm cả vùng ven và tỉnh cũ có thu nhập thấp hơn, cộng với lệch mẫu trực tuyến. Lạc quan giữ nguyên số Q&Me |
| % gia đình khá giả nằm trong vùng phục vụ của 2 cơ sở [Giả định] | 80% | 80% | 80% | Nora có 1 cơ sở mỗi thành phố, phục vụ tại nhà. Nhóm khá giả tập trung ở nội đô, nên phần lớn nằm trong bán kính phục vụ. Giữ cố định để không nhân sai số hai lần |
| % dùng dịch vụ trả phí loại này, **mẹ bầu** [Giả định] | 10% | 20% | 30% | Massage bầu chưa phải thói quen phổ biến. Nhiều mẹ e ngại vì sợ ảnh hưởng thai (persona P1). Đây là nhu cầu "muốn có", không cấp bách |
| % dùng dịch vụ, **mẹ sau sinh** [Giả định] | 20% | 30% | 40% | Văn hóa ở cữ mạnh. Thị trường đã có nhiều spa, bệnh viện bán dịch vụ sau sinh (Mama Maia tự nhận 300.000 mẹ, chưa kiểm chứng). Nhu cầu cấp bách hơn thời kỳ bầu |
| % dùng dịch vụ, **trẻ sơ sinh** (tắm, massage bé tại nhà) [Giả định] | 25% | 35% | 45% | Dịch vụ phổ biến, giá thị trường thấp (120–300 nghìn), có nhiều đối thủ. Rào cản thấp nhất trong 4 nhóm |
| % thuê bảo mẫu qua đơn vị có tổ chức, **ngắn hạn sau sinh** [Giả định] | 5% | 10% | 15% | Đa số dựa vào ông bà hoặc giúp việc tháng. Nguồn cung thiếu, cầu tăng ~40%/năm [Nguồn 14]. Giá 2,5 triệu/ngày chỉ hợp lớp trên cùng |
| % mua liệu trình 10 buổi (phần còn lại chỉ mua lẻ) [Giả định] | 30% | 45% | 60% | Nora giảm 14–33% khi mua 10 buổi, có bác sĩ thăm tại nhà. Khách mới thường ngại cam kết (persona P1). **Chưa có dữ liệu bán hàng.** Đây là chỉ số KPI số 2 |
| Số ngày bảo mẫu 24h/khách [Giả định] | 5 | 10 | 14 | Persona P3: cần nhiều nhất trong 2–4 tuần đầu sau sinh |
| Thị phần Nora trong SAM, 12 tháng đầu [Giả định] | 1% | 2% | 4% | Thương hiệu mới, mỗi thành phố 1 cơ sở, cạnh tranh với chuỗi spa, bệnh viện, app. Năng lực nhân sự (bác sĩ, điều dưỡng, bảo mẫu) giới hạn số khách |

> Kịch bản thận trọng và lạc quan đặt **tất cả** tỷ lệ ở mức thấp hoặc cao cùng lúc, nên khoảng cách giữa chúng rất rộng. Thực tế ít khi mọi yếu tố cùng xấu hoặc cùng tốt. Hai kịch bản này nên được đọc là **sàn và trần**, còn kế hoạch nên dựa trên kịch bản cơ sở.

---

## 4. Kết quả phễu (HN + HCM gộp, đơn vị: người/năm, tỷ đồng/năm)

| Nhóm | Kịch bản | AOV (triệu) | TAM người | TAM (tỷ) | SAM người | SAM (tỷ) | SOM người | SOM (tỷ) |
|---|---|---|---|---|---|---|---|---|
| **Mẹ bầu** | Thận trọng | 3,23 | 173.908 | 1.304 | 1.113 | 3,6 | 11 | 0,04 |
| | Cơ sở | 4,14 | 173.908 | 1.304 | 3.905 | 16,2 | 78 | 0,32 |
| | Lạc quan | 5,06 | 173.908 | 1.304 | 8.564 | 43,3 | 343 | 1,73 |
| **Mẹ sau sinh** | Thận trọng | 4,10 | 173.908 | 1.565 | 2.226 | 9,1 | 22 | 0,09 |
| | Cơ sở | 5,15 | 173.908 | 1.565 | 5.858 | 30,2 | 117 | 0,60 |
| | Lạc quan | 6,20 | 173.908 | 1.565 | 11.418 | 70,8 | 457 | 2,83 |
| **Trẻ sơ sinh** | Thận trọng | 1,83 | 173.908 | 696 | 2.783 | 5,1 | 28 | 0,05 |
| | Cơ sở | 2,29 | 173.908 | 696 | 6.834 | 15,7 | 137 | 0,31 |
| | Lạc quan | 2,76 | 173.908 | 696 | 12.845 | 35,5 | 514 | 1,42 |
| **Bảo mẫu** | Thận trọng | 12,5 | 173.908 | 4.348 | 557 | 7,0 | 6 | 0,07 |
| | Cơ sở | 25,0 | 173.908 | 4.348 | 1.953 | 48,8 | 39 | 0,98 |
| | Lạc quan | 35,0 | 173.908 | 4.348 | 4.282 | 149,9 | 171 | 5,99 |
| **Tổng doanh thu** | Thận trọng | | | **7.913** | | **24,8** | ~67 lượt mua | **0,25** |
| | Cơ sở | | | **7.913** | | **110,9** | ~371 lượt mua | **2,22** |
| | Lạc quan | | | **7.913** | | **299,4** | ~1.484 lượt mua | **11,98** |

Cách tính TAM: số ca sinh × gói tham chiếu (bảo mẫu tính 10 ngày 24h). Đây là trần lý thuyết, không dùng để lập kế hoạch.

**Theo thành phố (doanh thu, tỷ đồng/năm)**
| Thành phố | SAM thận trọng | SAM cơ sở | SAM lạc quan | SOM cơ sở |
|---|---|---|---|---|
| Hà Nội | 12,0 | 49,5 | 140,8 | 0,99 |
| TP.HCM | 12,8 | 61,3 | 158,6 | 1,23 |

**Các phép tính để kiểm tra lại (kịch bản cơ sở)**
- Số gia đình khá giả trong vùng phục vụ: HN 83.908 × 13% × 80% = 8.726. HCM 90.000 × 15% × 80% = 10.800. **Tổng ≈ 19.500 gia đình/năm.**
- Mỗi 1% thị phần SAM ≈ **1,1 tỷ đồng/năm**.
- SOM cơ sở 2,22 tỷ/năm ≈ **185 triệu/tháng**, tương ứng khoảng 2.250 buổi hoặc ngày dịch vụ/năm (~190/tháng). Ngân sách marketing 25% ≈ **46 triệu/tháng**.

[Nhận định]
- Ở kịch bản cơ sở, **bảo mẫu chiếm 44% SAM** dù chỉ 10% gia đình khá giả dùng. Lý do là đơn giá theo ngày cao. Điều này mâu thuẫn với nền tảng chiến lược, nơi bảo mẫu là dòng bán chéo chứ không phải mũi nhọn. Đây là thông tin để Cú Thông Thái cân nhắc, không phải đề xuất đổi chiến lược. Rủi ro của dòng này là nguồn cung nhân sự.
- **Mẹ sau sinh có giá trị mỗi khách cao nhất trong ba dòng chăm sóc (5,15 triệu)** và là cửa mở sang bé và bảo mẫu. Số liệu ủng hộ việc chọn dòng này làm mũi nhọn.
- Nếu doanh thu thực tế tháng đầu vượt xa 185 triệu, các giả định thâm nhập hoặc thị phần đang quá thấp. Khi đó cần hiệu chỉnh lại mô hình bằng số thật.

---

## 5. Bộ KPI khởi đầu đề xuất (chờ Giám đốc duyệt)

Nguyên tắc: mỗi KPI gắn với một tham số của mô hình, để số thật dùng được ngay cho việc hiệu chỉnh mục 3.

| # | Chỉ số | Công thức | Mục tiêu đề xuất (12 tháng đầu) | Nguồn dữ liệu | Tần suất |
|---|---|---|---|---|---|
| 1 | Doanh thu và số khách mới trả tiền, theo dòng (bầu, sau sinh, bé, bảo mẫu) và thành phố | Tổng doanh thu đã thu; số khách lần đầu thanh toán | ≥ **185 triệu/tháng** và ≥ **31 khách mới/tháng** (SOM cơ sở). Sàn cảnh báo: < 60 triệu/tháng | Sổ bán hàng/CRM | Tuần, tổng hợp tháng |
| 2 | **Tỷ lệ chuyển từ buổi lẻ lên liệu trình ≥10 buổi** | Số khách mua gói ≥10 buổi trong 30 ngày kể từ buổi lẻ đầu ÷ số khách có buổi lẻ đầu | ≥ **45%** (sàn 30%) | CRM: ngày buổi đầu, ngày mua gói | Tháng (theo nhóm khách bắt đầu cùng tháng) |
| 3 | **Tỷ lệ bán chéo mẹ → bé** | Số khách mẹ (bầu hoặc sau sinh) mua thêm Ngọc Nhi An Lành trong 90 ngày ÷ số khách mẹ | ≥ **30%** [Giả định, chưa có tham chiếu] | CRM, gắn mã gia đình | Tháng |
| 4 | **Tỷ lệ bán chéo sang bảo mẫu** | Số gia đình đã dùng dịch vụ mẹ hoặc bé rồi thuê bảo mẫu trong 120 ngày ÷ số gia đình đó | ≥ **10%** [Giả định] | CRM | Tháng |
| 5 | Tỷ lệ chuyển tiếp bầu → sau sinh | Số khách bầu mua dịch vụ sau sinh trong 60 ngày sau ngày dự sinh ÷ số khách bầu đã đến ngày dự sinh | ≥ **40%** [Giả định] | CRM: trường "ngày dự sinh" | Tháng |
| 6 | **CAC theo kênh và CAC chung** | Chi phí marketing (quảng cáo + nội dung + KOL) ÷ số khách mới trả tiền | CAC chung ≤ **25% × doanh thu 90 ngày đầu của mỗi khách mới**. Với AOV cơ sở ~6 triệu/khách thì trần **~1,5 triệu**. Trần theo gói đầu tiên: sau sinh Cao cấp 10 buổi 2,25 triệu; bầu Nâng cao 10 buổi 1,875 triệu; bé Cao cấp 10 buổi 1,0 triệu; bảo mẫu 24h × 10 ngày 6,25 triệu; khách chỉ mua 1 buổi lẻ 112–300 nghìn | Trình quản lý quảng cáo + CRM (UTM) | Tuần |
| 7 | Tỷ lệ chi marketing trên doanh thu (MER) | Tổng chi marketing tháng ÷ doanh thu tháng | ≤ **25%** (theo quyết định ngân sách) | Kế toán + sổ bán hàng | Tháng |
| 8 | Tỷ lệ chuyển từ liên hệ sang khách trả tiền | Số khách trả tiền ÷ số liên hệ đủ thông tin (inbox, hotline, form) | **Đo mức nền 4 tuần đầu**, sau đó đặt mục tiêu. Chưa có dữ liệu nên chưa đặt số | Inbox Facebook/Zalo, tổng đài, form web | Tuần |

**Điều kiện để đo được** (kế hoạch đo lường tối thiểu):
- CRM, kể cả Google Sheet, cần có các trường: mã gia đình, nguồn khách (UTM hoặc kênh), thành phố, nhóm (bầu/sau sinh/bé/bảo mẫu), **ngày dự sinh hoặc ngày sinh của bé**, gói đã mua, ngày mua, số tiền.
- Quy ước UTM: `utm_source` = facebook / tiktok / instagram / threads / google. `utm_medium` = paid / organic / kol. `utm_campaign` = `YYYYMM-dong-muc-tieu`, ví dụ `202701-sausinh-hero10`.
- Sự kiện chuyển đổi trên web: bấm gọi hotline, gửi form đặt lịch, bấm Zalo/Messenger. Cần cài GA4, Meta Pixel và TikTok Pixel trên noracare.vn (chưa kiểm tra hiện trạng).

---

## 6. Hạn chế và việc cần làm để chốt số
1. **Số ca sinh của TP.HCM theo địa giới mới:** lấy Niên giám Thống kê TP.HCM 2025 hoặc số đăng ký khai sinh cả năm từ Sở Tư pháp/Cục Thống kê.
2. **Phân bố thu nhập hộ của TP.HCM** theo nhóm 20% (Khảo sát mức sống 2025): chưa tìm được. Số của Q&Me cần được xác nhận bằng nguồn chính thức.
3. **Tỷ lệ thâm nhập dịch vụ (dòng "% dùng dịch vụ"):** hoàn toàn chưa có dữ liệu. Đề xuất cách thu thập: khảo sát nhanh 100–200 mẹ trong nhóm Facebook mẹ bỉm ở HN/HCM, kết hợp hỏi trong 10–15 cuộc phỏng vấn persona mà Cú Thông Thái đã đề xuất.
4. **Tỷ lệ sinh mổ của HN/HCM** theo năm gần nhất: chưa có số đáng tin. Có thể lấy từ báo cáo năm của Bộ Y tế hoặc bệnh viện Phụ sản Hà Nội, Từ Dũ.
5. Mở lại các trang gốc ở mục 7. Phiên này bị chặn mạng tới một số tên miền.

---

## 7. Nguồn
1. Hà Nội: 83.908 trẻ sinh năm 2025; TFR 1,87; 37.629 trẻ trong 6 tháng đầu 2026 (UBND Hà Nội, hồ sơ chính sách hỗ trợ sinh con). VietnamPlus: https://www.vietnamplus.vn/ha-noi-tu-112027-phu-nu-sinh-du-hai-con-truoc-35-tuoi-duoc-ho-tro-4-trieu-dong-post1145083.vnp ; Đại Đoàn Kết: https://daidoanket.vn/ha-noi-de-xuat-ho-tro-4-trieu-dong-cho-phu-nu-sinh-du-2-con-truoc-35-tuoi.html ; LSVN: https://lsvn.vn/ha-noi-de-xuat-ho-tro-4-trieu-dong-voi-phu-nu-sinh-du-hai-con-truoc-35-tuoi-a178936.html
2. Dân số Hà Nội 2025 ~8,85 triệu (Niên giám 2025 qua báo chí). VietnamNet: https://vietnamnet.vn/thanh-pho-nao-co-mat-do-dan-so-cao-nhat-ca-nuoc-2536381.html
3. TP.HCM: 13.803.797 dân cuối 2025; TFR 1,51. Sức khỏe & Đời sống: https://suckhoedoisong.vn/tphcm-co-gan-138-trieu-dan-nhung-van-doi-mat-tinh-trang-muc-sinh-thap-keo-dai-169260710130059467.htm ; Dân trí: https://dantri.com.vn/suc-khoe/tphcm-tim-loi-giai-cho-muc-sinh-thap-va-gia-hoa-dan-so-20260709144440610.htm
4. TP.HCM: 107.970 trẻ sinh (báo cáo Chi cục Dân số 03/12/2025, dữ liệu lõi đô thị/chuyển tiếp). Tạp chí Quản lý Nhà nước: https://www.quanlynhanuoc.vn/?p=67162
5. TP.HCM: 36.103 trẻ trong 6 tháng đầu 2026. VietnamPlus: https://www.vietnamplus.vn/muc-sinh-thap-keo-dai-thanh-pho-ho-chi-minh-tim-cach-giu-dan-so-vang-post1123235.vnp
6. TP.HCM: TFR 2025 là 1,51 (năm trước 1,45); lúc sáp nhập 1,43. VnExpress: https://vnexpress.net/muc-sinh-tai-tp-hcm-tang-4998887.html ; Tuổi Trẻ: https://tuoitre.vn/sau-sap-nhap-muc-sinh-cua-34-tinh-thanh-pho-the-nao-2025070308490999.htm
7. Cả nước: TFR 1,93 (Điều tra biến động dân số 1/4/2025) và 1,66 (hộ tịch 2025). VnExpress: https://vnexpress.net/muc-sinh-viet-nam-giam-sau-5147073.html ; Cục Thống kê: https://www.nso.gov.vn/du-lieu-va-so-lieu-thong-ke/2026/08/ket-qua-chu-yeu-dieu-tra-bien-dong-dan-so-va-ke-hoach-hoa-gia-dinh-thoi-diem-01-4-2025/
8. Tuổi trung bình của mẹ khi sinh năm 2025: cả nước 28,7; TP.HCM 30; Hà Nội 29,6 (Báo cáo quốc gia về hộ tịch 2025). Đại Đoàn Kết: https://daidoanket.vn/muc-sinh-giam-sau-thach-thuc-duy-tri-nguon-nhan-luc.html ; bản tóm tắt của Cục Thống kê: https://www.nso.gov.vn/wp-content/uploads/2026/11/Thong-tin-tom-tat_ho-tich.pdf
9. Khảo sát mức sống dân cư 2025 (công bố 7/2026): HN 8,374 triệu, HCM 8,064 triệu/người/tháng; nhóm 20% cao nhất HN 16,085 triệu; cả nước 11,8 triệu. CafeF: https://cafef.vn/tinh-nao-co-thu-nhap-binh-quan-dau-nguoi-cao-nhat-ca-nuoc-188260730155322866.chn ; Thông cáo báo chí của Cục Thống kê: https://www.nso.gov.vn/wp-content/uploads/2026/07/Thong-cao-bao-chi-ksms2025.pdf
10. Q&Me (2/2025), thu nhập hộ gia đình. PLO: https://plo.vn/hon-15-ho-gia-dinh-tai-tphcm-co-thu-nhap-tu-35-399-trieu-dongthang-post836305.html ; Vietstock: https://vietstock.vn/2025/02/hon-15-ho-gia-dinh-tai-tphcm-co-thu-nhap-tu-35-399-trieu-dongthang-4265-1275651.htm
11. Hill ASEAN, tự nhận trung lưu (không dùng trong mô hình). https://tintuconline.com.vn/thi-truong/96-nguoi-viet-tu-nhan-minh-thuoc-tang-lop-trung-luu-n-261415.html
12. Tỷ lệ mổ lấy thai cả nước 37% năm 2022 (Bộ Y tế); HN 31,3%, HCM 29,5% (không rõ năm). Tuổi Trẻ: https://tuoitre.vn/sinh-thuong.html ; VnExpress: https://vnexpress.net/ty-le-de-mo-tang-cao-4132039.html
13. Điều tra SDGCW 2020–2021 (MICS6), Tổng cục Thống kê và UNICEF: sinh mổ ở nhóm giàu nhất 44,2%, ở cơ sở tư nhân 48,6%. https://www.unicef.org/vietnam/media/9581/file/Báo cáo chính - MICS 6.pdf ; https://www.nso.gov.vn/wp-content/uploads/2021/12/SDGCW_Reproductive-healthHIV_VIE.pdf
14. Cầu giúp việc theo giờ tăng ~40%/năm từ 2022 (đã có trong nền tảng chiến lược). VnBusiness: https://vnbusiness.vn/an-sinh/khung-hoang-nguon-cung-giup-viec-gia-dinh-tai-do-thi-cau-vuot-cung-gia-thue-tang-manh-1111384.html
