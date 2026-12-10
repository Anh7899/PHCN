# PHCN Hô hấp v4.2.6 — Bảng truy xuất nguồn và quy tắc

**Quy ước trạng thái:** “Nguồn gốc/issuer-hosted” = tài liệu do tổ chức phát hành lưu trữ; “nghiên cứu gốc” = bài báo gốc; “bản đăng lại” = trang thứ ba đăng lại văn bản; “thực hành triển khai” = lựa chọn/hiển thị của ứng dụng, không phải khuyến cáo độc lập.

| Phiếu / quy tắc | Nguồn, phiên bản | Loại nguồn | Quy tắc/đầu ra được chi phối | Trạng thái và giới hạn |
|---|---|---|---|---|
| NEWS2 | Royal College of Physicians, NEWS2 charts and escalation guidance | Tổ chức phát hành / nguồn chính | 7 thông số, SpO₂ Scale 1/2, oxy bổ sung, ngưỡng tổng và điểm thành phần 3 | Cần dùng chart và bảng escalation chính thức; Scale 2 chỉ dùng theo chỉ định. Không dùng NEWS2 thay đánh giá cấp cứu. |
| GCS | Glasgow Coma Scale, Assessment Aid và FAQ | Chủ sở hữu/nguồn chính thức | E/V/M, điểm từng thành phần, NT, không cộng tổng khi có NT | Không có diễn giải tổng khi có thành phần NT; ghi lý do NT là lựa chọn triển khai. |
| BMI | WHO BMI classification; WHO Expert Consultation 2004; WHO WPRO, The Asia-Pacific perspective (2000); GLIM 2019 | WHO issuer-hosted / đồng thuận chuyên môn | Phân loại người lớn; ngưỡng hành động châu Á; sụt cân không chủ ý >5%/6 tháng như tiêu chí hình thái GLIM | Không áp dụng phân loại người lớn cho <18 tuổi. Không dùng BMI đơn độc chẩn đoán suy dinh dưỡng; GLIM cần thêm tiêu chí nguyên nhân. |
| mMRC | QĐ 2131/QĐ-BYT 2026, Phụ lục 3 | **Bản đăng lại** tại Thư Viện Pháp Luật; bản ký gốc chưa xác minh | Mô tả 5 mức 0–4 và ngưỡng ≥2 | Không tuyên bố đây là bản gốc có chữ ký của Bộ Y tế. Cần đối chiếu bản ban hành chính thức trước áp dụng. |
| CAT | CAT official Vietnamese questionnaire (CATestonline); QĐ 2131/QĐ-BYT 2026, Phụ lục 2 | Phiếu chính thức của chủ sở hữu; văn bản Bộ Y tế qua bản đăng lại | 8 mục, mỗi mục 0–5, tổng 0–40; mô tả mức ảnh hưởng và ngưỡng CAT ≥10 cho ABE | CAT có bản quyền/điều khoản sử dụng. Dải mô tả ảnh hưởng và ngưỡng ABE không đồng nhất; ứng dụng hiển thị tách biệt. Cần kiểm tra quyền số hóa. |
| GOLD ABE | GOLD 2026 Report, Figure 2.13 và nội dung đi kèm | Issuer-hosted, tổ chức phát hành | Nhóm E theo đợt cấp; tiêu chí triệu chứng A/B | GOLD 2026 figure áp dụng theo bối cảnh nêu trong tài liệu; khi CAT và mMRC bất đồng, ứng dụng không tự tạo quy tắc ưu tiên. QĐ 2131 được dẫn riêng dưới dạng bản đăng lại. |
| ACT | ATS ACT overview; công cụ ACT 5-item | Trang tổ chức chuyên môn; quyền công cụ cần xác minh với chủ sở hữu | 5 câu, hồi cứu 4 tuần, tổng 5–25, người bệnh hen từ 12 tuổi | Chưa xác minh được bản tiếng Việt được cấp phép và quyền tái tạo toàn bộ lựa chọn trong ứng dụng. Dùng bản hợp lệ do cơ sở cung cấp. |
| Borg CR10 | QĐ 2131/QĐ-BYT 2026, Phụ lục 8 | **Bản đăng lại**; chưa xác minh bản ký gốc | Mức khó thở/mỏi chân, điểm và neo mô tả | Các màu/khuôn mặt chỉ là hỗ trợ thị giác, không phải neo điểm chuẩn hóa. |
| VAS | EUSEM, Acute Pain Guideline (2020) | Tài liệu tổ chức chuyên môn | VAS giấy 100 mm; cách ghi vị trí số hóa | Thanh trượt web chỉ chuẩn hóa vị trí 0–100; chiều dài vật lý phụ thuộc thiết bị, không được gọi là đường 100 mm trên màn hình. |
| Borg RPE 6–20 | British Heart Foundation, Borg RPE Scale | Tổ chức y tế / bản hướng dẫn | Điểm 6–20, các neo lời nói và mức trung gian | Khác Borg CR10; không trộn hai thang. |
| 6MWT protocol | ERS/ATS Technical Standard, 2014, DOI 10.1183/09031936.00150314 | Tuyên bố kỹ thuật tổ chức chuyên môn | Quy trình test, đo lường, tiêu chí dừng và cách diễn giải | Các số đo theo phút là ghi nhận thủ công, không thay thế monitor liên tục. |
| 6MWD equation | Jenkins et al. 2009, PMID 19925174 | Nghiên cứu gốc | Phương trình dự đoán theo giới, tuổi, chiều cao và BMI/nhân trắc | Chỉ áp dụng trong phạm vi tuổi và quần thể nghiên cứu; không ngoại suy sang quần thể Việt Nam khi chưa thẩm định. |
| 6MWD equation | Enright & Sherrill 1998, PMID 9817683 | Nghiên cứu gốc | Phương trình nam/nữ | Mẫu người khỏe mạnh 40–80 tuổi; không coi là chuẩn Việt Nam. |
| 6MWD local equation | QĐ 2131/QĐ-BYT 2026, Phụ lục 8 | **Bản đăng lại**; chưa xác minh bản ký gốc | Hệ số được ứng dụng đối chiếu với Jenkins et al. 2009 | Mối liên hệ hệ số cần đối chiếu trực tiếp bản gốc có chữ ký và bài báo Jenkins trước khi phê duyệt lâm sàng. |
| FIM | FIM instrument / license owner | Nguồn cấp phép cần cơ sở cung cấp | 13 mục vận động /91; 5 mục nhận thức /35; tổng /126 | Ứng dụng chỉ hỗ trợ nhập điểm; chưa tái tạo phiếu gốc. Chưa có nguồn/giấy phép cụ thể trong hồ sơ được cung cấp. |
| Barthel | China NHC, WS/T 431—2023, Table 1 / Appendix A | Tài liệu tiêu chuẩn do cơ quan y tế Trung Quốc phát hành | 10 hoạt động, tổng /100 và phân mức theo phiên bản này | Đây là tiêu chuẩn Trung Quốc, không phải hướng dẫn Bộ Y tế Việt Nam. Không trộn tiêu chí của phiên bản Barthel khác. |
| MRC Sum Score | UKRI/MRC muscle scale; tài liệu ICU-acquired weakness (review) | Nguồn cơ quan nghiên cứu và tổng quan | 6 động tác hai bên, mỗi bên 0–5, tổng /60; ngưỡng <48/60 trong ICU | Không tự áp ngưỡng <48 ngoài bối cảnh ICU. Chênh lệch hai bên được mô tả, không tự cảnh báo theo ngưỡng ≥3. |
| Chest expansion | Chưa có nguồn gốc/đối tượng/quy trình cụ thể được xác minh | Ghi nhận theo quy trình cơ sở | Chu vi hít vào/thở ra tại mốc giải phẫu; đơn vị cm | Không tự áp ngưỡng <2,5 cm; cơ sở cần cung cấp quy trình đo chuẩn. |
| MIP/MEP/PCF | ERS Statement on Respiratory Muscle Testing (2019); CHEST neuromuscular weakness guidance | Tuyên bố chuyên môn / hướng dẫn chuyên khoa | Đơn vị cmH₂O và L/phút; phương pháp đo; PCF thresholds in NMD | Ghi rõ tư thế, dụng cụ, số lần thử. Ngưỡng PCF <270/<160 chỉ diễn giải trong bối cảnh bệnh thần kinh–cơ; không áp dụng cho mọi COPD. |
| Inhaler technique | QĐ 2131/QĐ-BYT 2026, mục 2.3.2/chương 4; hướng dẫn của nhà sản xuất theo model | **Bản đăng lại** và hướng dẫn thiết bị cụ thể | Nguyên tắc pMDI/SMI hít chậm sâu; DPI hít mạnh sâu; checklist quan sát | Chỉ dẫn từng bước phụ thuộc đúng thuốc/model; checklist ứng dụng không phải thang điểm chuẩn hóa. |
| Nutrition/psychology | Không có thang chuẩn hóa được triển khai | Thực hành ghi nhận tại cơ sở | Ghi nhận triệu chứng, mục tiêu, dấu hiệu cần đánh giá thêm | Không trình bày như NRS-2002, MUST, MNA hoặc HADS; không tự tính điểm. |

## Các nguồn được trích dẫn trong ứng dụng

- QĐ 2131/QĐ-BYT 2026 (bản đăng lại): https://thuvienphapluat.vn/van-ban/The-thao-Y-te/Quyet-dinh-2131-QD-BYT-2026-Tai-lieu-Huong-dan-chan-doan-benh-phoi-tac-nghen-man-tinh-715206.aspx
- Bản lưu trực tuyến khác: https://qlcl.net/van-ban/2131qd-byt
- GOLD 2026: https://goldcopd.org/wp-content/uploads/2025/12/GOLD-REPORT-2026-v1.3-8Dec2025_WMV.pdf
- CAT Vietnamese: https://www.catestonline.org/content/dam/global/catestonline/questionnaires/Vietnamese_CAT_combined.pdf
- NEWS2: https://www.rcp.ac.uk/resources/national-early-warning-score-news-2/
- GCS: https://www.glasgowcomascale.org/
- ERS/ATS 6MWT: https://doi.org/10.1183/09031936.00150314
- Jenkins et al.: https://pubmed.ncbi.nlm.nih.gov/19925174/
- Enright & Sherrill: https://pubmed.ncbi.nlm.nih.gov/9817683/
- Barthel WS/T 431—2023: https://www.nhc.gov.cn/wjw/pjl/202309/7e933e1560ef4b5c970db5facb74db63/files/1739783480846_74444.pdf
- ACT: https://www.thoracic.org/members/assemblies/assemblies/srn/questionaires/act.php
- MRC muscle scale: https://www.ukri.org/councils/mrc/facilities-and-resources/find-an-mrc-facility-or-resource/mrc-muscle-scale/
- ERS respiratory muscle testing: https://publications.ersnet.org/lookup/pmid/30956204
- CHEST neuromuscular airway clearance: https://journal.chestnet.org/article/S0012-3692(15)52406-0/fulltext
- VAS: https://eusem.org/images/EUSEM_EPI_GUIDELINES_MARCH_2020.pdf
- Borg RPE: https://www.bhf.org.uk/-/media/files/information-and-support/cardiac-rehab/rpescale.pdf
- WHO BMI: https://apps.who.int/nutrition/landscape/help.aspx?helpid=420
- WHO Expert Consultation: https://pubmed.ncbi.nlm.nih.gov/14726171/
- GLIM: https://pmc.ncbi.nlm.nih.gov/articles/PMC6438340/

**Quan trọng:** Bảng này mô tả nguồn được dùng/được dẫn trong mã và các giới hạn nhận biết được. Đây không phải xác nhận mọi ngưỡng đã được thẩm định độc lập trên quần thể Việt Nam. Những mục ghi “chưa xác minh” cần người phụ trách chuyên môn cung cấp bản gốc hoặc quy trình của cơ sở trước khi triển khai lâm sàng.
