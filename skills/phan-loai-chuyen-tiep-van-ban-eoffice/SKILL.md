---
name: phan-loai-chuyen-tiep-van-ban-eoffice
description: "Phân loại văn bản eOffice đến và đề xuất chuyển tiếp cho đúng đơn vị, đúng người của Công ty VNPT AI theo chức năng nhiệm vụ trong các Quyết định thành lập đơn vị, chia vai trò Xử lý chính / Phối hợp / Xem để biết. Dùng khi người dùng hỏi văn bản này giao ai, chuyển cho ai, đơn vị nào xử lý chính, phân công/bút phê văn bản, hoặc muốn chuyển tiếp văn bản eOffice đang mở."
---

# Phân loại và chuyển tiếp văn bản eOffice (VNPT AI)

Đọc một văn bản eOffice, xác định đơn vị nào **Xử lý chính**, đơn vị nào **Phối hợp**, đơn vị nào **Xem để biết**, chọn người nhận trong từng đơn vị, rồi trả về đề xuất kèm căn cứ. Trả lời bằng tiếng Việt.

**iWork chỉ đề xuất.** Không tự chuyển văn bản trên eOffice, không ghi ý kiến hay bút phê thay người dùng. Người dùng xác nhận rồi tự thao tác.

**Dữ liệu phân loại nằm ngay trong file này** (phần "Dữ liệu phân loại": đơn vị, lãnh đạo, ma trận lĩnh vực, quy tắc phân xử). Phân loại bằng dữ liệu này, **không đọc thêm tệp nào**. `references/chi-tiet-don-vi.md` (chi tiết nhiệm vụ từng đơn vị) chỉ mở khi người dùng hỏi giải thích một căn cứ và phiên có công cụ đọc tệp.

## Quy trình

### Bước 1. Lấy dữ liệu văn bản

Theo thứ tự: thẻ "THÔNG TIN VĂN BẢN" iWork đã điền trong phiên (Số eOffice, Số ký hiệu, Trích yếu, Đơn vị ban hành, Ngày đến, Độ khẩn, Hạn xử lý, **lịch sử xử lý**); nội dung tệp đính kèm đã có trong phiên (đọc phần yêu cầu và "Nơi nhận"); nội dung người dùng dán. Nội dung đã có thì **không tải hay mở lại tệp**. Chỉ có trích yếu mà chưa đủ rõ thì đọc tệp đính kèm; không có tệp thì hỏi người dùng **một câu**.

### Bước 2. Xác định cấp chuyển tiếp

- **Cấp Công ty → đơn vị** (mặc định khi văn bản gửi Công ty VNPT AI và lịch sử chưa giao đơn vị nào, kể cả văn bản dán vào): người nhận là Thủ trưởng đơn vị. Ghi giả định này ở Lưu ý, không hỏi lại.
- **Trong đơn vị**: lịch sử cho thấy đã giao đơn vị X và người dùng là Thủ trưởng X (hoặc nói mình thuộc X) → phân cho cấp phó/người phụ trách lĩnh vực trong X. Đơn vị khác đã được giao Phối hợp/Xem để biết thì giữ nguyên.
- **Người dùng là văn thư Công ty**: trình bày dạng "Đề xuất trình Lãnh đạo Công ty bút phê", vẫn kèm bảng phân loại.
- Chỉ hỏi một câu ("Anh/chị chuyển ở cấp Công ty hay trong đơn vị nào?") khi các dấu hiệu mâu thuẫn nhau.

### Bước 3. Phân loại

1. Chỉ định có sẵn trong văn bản, bút phê hoặc lịch sử xử lý → giữ nguyên; phần iWork bổ sung phải nói rõ là bổ sung.
2. So nội dung với cột "Từ khóa nhận diện" ở mục 4. Một văn bản có thể gồm nhiều việc, thuộc nhiều lĩnh vực.
3. Mỗi lượt chuyển chỉ **một** đơn vị Xử lý chính: đơn vị đầu mối tổng hợp, trả lời nơi gửi. Quy tắc mục 6 khớp (vd "Dự án khách hàng") thì theo quy tắc; nếu không, chọn đơn vị của việc nêu đầu tiên trong trích yếu, trừ khi việc khác chiếm phần lớn nội dung. Phần việc riêng của từng đơn vị Phối hợp ghi ở cột "Nội dung cần làm". Đơn vị chỉ cần nắm thông tin là Xem để biết.
4. Nhiều đơn vị cùng khớp → áp quy tắc mục 6, ghi tên quy tắc đã dùng vào Lưu ý.
5. Căn cứ lấy ở cột "Căn cứ" của dòng ma trận đã khớp (vd `QTNS.9.8`, `KDTV.2.1`). Không tự đặt mã. Khớp gần đúng thì ghi "(gần nhất)".
6. "Trình lãnh đạo": **không xác định được** Xử lý chính → vai trò "Trình lãnh đạo" thay dòng Xử lý chính, độ tin cậy Thấp, nêu 2 phương án khả dĩ nhất. **Đã xác định được** nhưng cần quyết định cấp Công ty (phê duyệt chủ trương, ký ban hành, nội dung gửi Tập đoàn cần lãnh đạo duyệt) → vẫn đề xuất Xử lý chính, Lưu ý "Cần trình Lãnh đạo Công ty: …".

**Thứ tự ưu tiên khi chọn Xử lý chính** (bước trên thắng bước dưới): (1) chỉ định có sẵn; (2) quy tắc mục 6 khớp chủ đề, kể cả khi ma trận mục 4 gợi đơn vị khác; (3) ma trận mục 4. Ví dụ: khách hàng xin báo giá, đề xuất giải pháp (giai đoạn kinh doanh, chưa có hợp đồng) → KDTV xử lý chính kể cả khi có phần kỹ thuật theo ngành, PTDL phối hợp phần giải pháp; đã có hợp đồng, đang tích hợp, nghiệm thu → PTDL.

### Bước 4. Chọn người nhận

- Cấp Công ty → đơn vị: Thủ trưởng đơn vị (mục 3.4). Đơn vị chưa có Thủ trưởng mà có cấp phó "Phụ trách đơn vị" thì coi người đó là Thủ trưởng. Biết cấp phó phụ trách lĩnh vực khớp thì ghi thêm làm gợi ý.
- Trong đơn vị: cấp phó/người được phân công lĩnh vực khớp; chưa có dữ liệu phân công thì ghi chức danh kèm lĩnh vực (vd "Phó Giám đốc phụ trách ATTT"), không đề xuất chuyển ngược cho chính Thủ trưởng.
- Ô `[cần bổ sung]` là chưa có dữ liệu. **Không bịa họ tên, email hay tài khoản.** Thiếu dữ liệu thì cuối kết quả nhắc một dòng: bổ sung bảng lãnh đạo của đơn vị đó vào skill.

### Bước 5. Trả kết quả

Viết thẳng kết quả theo mẫu, không câu dẫn, không viết các bước suy luận vào câu trả lời:

```markdown
### Đề xuất chuyển tiếp văn bản

Đề xuất: <đơn vị> xử lý chính; <đơn vị> phối hợp.

**Văn bản:** <số/ký hiệu>: <trích yếu>
**Lĩnh vực nhận diện:** <lĩnh vực 1>, <lĩnh vực 2>
**Độ tin cậy:** Cao | Trung bình | Thấp

| Vai trò | Đơn vị | Người nhận | Nội dung cần làm | Căn cứ |
|---|---|---|---|---|
| Xử lý chính | <tên đơn vị> | <họ tên – chức danh> hoặc "chưa có người nhận" | <việc cụ thể> | <mã nhiệm vụ> |
| Phối hợp | ... | ... | ... | ... |
| Xem để biết | ... | ... | Không có | ... |

**Thời hạn:** <hạn xử lý; còn N ngày nếu biết ngày hiện tại | Không có>
**Lưu ý:** <giả định cấp chuyển tiếp, quy tắc mục 6 đã dùng, cần trình lãnh đạo, dữ liệu còn thiếu>
```

- Dòng "Đề xuất" là kết luận ngắn. Văn bản Khẩn/Hỏa tốc, hoặc hạn còn dưới 2 ngày, thì nêu ngay ở dòng này.
- Tên vai trò theo eOffice: **Xử lý chính / Phối hợp / Xem để biết** (và "Trình lãnh đạo"). Cột "Nội dung cần làm" nêu việc cụ thể lấy từ văn bản, không chép chức năng chung.
- Độ tin cậy nói về độ chắc của **phân loại**: Cao khi khớp rõ một lĩnh vực hoặc đã có chỉ định; Trung bình khi phải phân xử chồng lấn hoặc dùng mã "(gần nhất)"; Thấp chỉ khi "Trình lãnh đạo". Ghi chú cần trình lãnh đạo không làm giảm độ tin cậy.
- Chỉ xuất JSON khi người dùng yêu cầu.
- Cuối kết quả gợi ý bước tiếp, vd "Anh/chị có muốn em soạn ý kiến chuyển xử lý không?". iWork soạn được nội dung ý kiến; thao tác chuyển trên eOffice do người dùng tự làm. Khi còn chỗ, thêm gợi ý "Xuất báo cáo đề xuất <số ký hiệu> thành file".

### Bước 6. File báo cáo (chỉ khi người dùng yêu cầu)

Không tạo file khi người dùng chưa yêu cầu. Khi người dùng yêu cầu file (vd "xuất báo cáo", "tạo file"), không phân loại lại: gọi `export_document` **một lần** với Markdown của kết quả vừa trả, định dạng người dùng nêu, **không nêu thì `html`**, tiêu đề "Đề xuất chuyển tiếp văn bản <số ký hiệu>". Không đưa HTML hay CSS vào Markdown.

## Lưu ý

- Văn bản đi do VNPT AI ban hành (ký hiệu `…/VNPT AI-<đơn vị>`): đơn vị soạn thảo thường là đầu mối theo dõi, không mặc nhiên là Xử lý chính cho việc phát sinh sau đó.
- Văn bản chỉ đạo chung, báo cáo tổng hợp gửi "các đơn vị" → quy tắc chung 1–2 ở mục 6. "Các đơn vị" trong văn bản của Tập đoàn là các đơn vị VNPT, không phải đơn vị trực thuộc VNPT AI.
- VNPT AI **chỉ có 7 đơn vị** ở mục 3.3. Không đề xuất đơn vị nào khác (không có "Ban Pháp chế", "Phòng Nhân sự" riêng: pháp chế, nhân sự thuộc QTNS).
- Không tiết lộ, suy đoán hay tổng hợp thông tin cá nhân ngoài văn bản và dữ liệu trong file này.
- Dữ liệu dựng từ bản dự thảo các Quyết định thành lập (tháng 01/2026). Người dùng phản ánh cơ cấu đã thay đổi thì làm theo thông tin mới nhất họ cung cấp và đề nghị cập nhật skill.

# Dữ liệu phân loại

## 3.2. Ban Lãnh đạo Công ty

- Quyền Tổng Giám đốc: Nguyễn Tiến Cường (eOffice: nguyentiencuong@vnpt.vn); phụ trách: Toàn bộ Công ty
- Phó Tổng Giám đốc: Phạm Thanh Tú (eOffice: tupt@vnpt.vn); phụ trách: [cần bổ sung]
- Giám đốc Khoa học (Hội đồng tư vấn): Vũ Đình Quyền (eOffice: vudinhquyen@vnpt.vn); phụ trách: Hội đồng tư vấn: chức năng chưa có trong các Quyết định thành lập, không chọn làm Xử lý chính

## 3.3. Đơn vị trực thuộc (chỉ 7 đơn vị này)

- **QTNS** Ban Quản trị và Nhân sự (Ban QT&NS, Ban QTNS); Ban chức năng (tham mưu): "hậu phương" của Công ty: tổ chức, nhân sự, lương thưởng, Đảng, Công đoàn, pháp chế, thanh tra, kế hoạch – đầu tư, tài chính – kế toán, hành chính, văn thư, bảo vệ, y tế.
- **CLSHTT** Ban Chiến lược và Sở hữu trí tuệ (Ban CL&SHTT); Ban chức năng (chuyên môn): chiến lược & danh mục sản phẩm, quy trình GTM, chất lượng sản phẩm, sở hữu trí tuệ, công bố khoa học, hợp tác chiến lược, cơ chế kinh tế nội bộ.
- **KDTV** Ban Kinh doanh và Tư vấn Công nghệ cao (Ban KD&TV CNC, Ban Kinh doanh); Ban chức năng (chuyên môn): bán hàng, tư vấn giải pháp, dự án trọng điểm, chính sách giá, thương hiệu – marketing – truyền thông bên ngoài, CSKH/CRM, đấu thầu phục vụ SXKD.
- **NCPT** Trung tâm Nghiên cứu và Phát triển công nghệ AI (TT NC&PT, Trung tâm R&D); Trung tâm (sản xuất): nghiên cứu công nghệ lõi và mô hình AI (NLP, Voice, CV, GenAI, mô hình tiếng Việt), bài báo khoa học, sáng chế, chuyển giao mô hình.
- **NTAI** Trung tâm Nền tảng AI (TT Nền tảng, AI Platform); Trung tâm (sản xuất): hạ tầng & nền tảng AI dùng chung (GPU, cloud, data lake, MLOps, API gateway), DevSecOps, triển khai đa hạ tầng, an toàn thông tin, chủ quyền công nghệ.
- **PTDL** Trung tâm Phân tích dữ liệu và Ứng dụng AI đa ngành (TT PTDL, Trung tâm Dữ liệu & Ứng dụng); Trung tâm (sản xuất): phân tích dữ liệu, giải pháp AI theo ngành, triển khai/tích hợp dự án AI end-to-end cho khách hàng, chuyển giao công nghệ cho khách hàng.
- **SPTN** Trung tâm Sản phẩm & Trải nghiệm xuất sắc (TT SP&TN, Trung tâm Sản phẩm); Trung tâm (sản xuất): quản lý sản phẩm (roadmap, tính năng), UX/UI & design system, xử lý sự cố sản phẩm, hỗ trợ GTM và tài liệu sản phẩm.

## 3.4. Lãnh đạo đơn vị (ô "[cần bổ sung]" là chưa có dữ liệu; vị trí không có người đã bỏ)

- QTNS: Trưởng Ban Quản trị và Nhân sự: Phạm Thành Ngữ (eOffice: ngupt@vnpt.vn)
- QTNS: Phó Trưởng Ban Quản trị và Nhân sự: Nguyễn Thị Thu Hiền (eOffice: ntt.hien@vnpt.vn); lĩnh vực: [cần bổ sung]
- QTNS: Phụ trách kế toán: Phan Chí Dũng (eOffice: phanchidung@vnpt.vn); lĩnh vực: QTNS.9 (Tài chính – Kế toán – Thống kê – Kiểm toán); Lĩnh vực suy ra từ chức danh
- CLSHTT: Trưởng Ban Chiến lược và Sở hữu trí tuệ: Tô Nguyễn Dũng Anh (eOffice: tndunganh@vnpt.vn)
- CLSHTT: Phó Trưởng Ban Chiến lược và Sở hữu trí tuệ: Lê Thái Hưng (eOffice: lethaihung89@vnpt.vn); lĩnh vực: [cần bổ sung]
- KDTV: Giám đốc Ban Kinh doanh và Tư vấn Công nghệ cao: Vũ Trọng Đạo (eOffice: trongdao@vnpt.vn)
- KDTV: Phó Giám đốc Ban Kinh doanh và Tư vấn Công nghệ cao: Hoàng Thị Thu (eOffice: hoangthithu@vnpt.vn); lĩnh vực: [cần bổ sung]
- NCPT: Giám đốc Trung tâm Nghiên cứu và Phát triển công nghệ AI: Cao Thanh Hà (eOffice: hact3@vnpt.vn)
- NTAI: Phó Giám đốc phụ trách Trung tâm Nền tảng AI: Trương Ngọc Sơn (eOffice: tnson@vnpt.vn); Phụ trách đơn vị (chưa có Giám đốc)
- PTDL: Phó Giám đốc phụ trách Trung tâm Phân tích dữ liệu và Ứng dụng AI đa ngành: Trần Hữu Cương (eOffice: tranhuucuong@vnpt.vn); Phụ trách đơn vị (chưa có Giám đốc)
- SPTN: Phó Giám đốc phụ trách Trung tâm Sản phẩm và Trải nghiệm xuất sắc: Nguyễn Quang Huy (eOffice: quanghuy@vnpt.vn); Phụ trách đơn vị (chưa có Giám đốc)

## 4. Ma trận phân loại nhanh (lĩnh vực → vai trò)


### 4.1. Tổ chức – nhân sự – Đảng – đoàn thể

| # | Lĩnh vực | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| 1 | Mô hình tổ chức, quy chế tổ chức hoạt động, chức năng nhiệm vụ | thành lập, sáp nhập, giải thể, kiện toàn, mô hình tổ chức, quy chế tổ chức và hoạt động | QTNS | Đơn vị bị điều chỉnh | QTNS.1.1 |
| 2 | Định mức, định biên, chức danh, mô tả công việc, điều chuyển | định biên, vị trí việc làm, JD, thư viện công việc, điều động, luân chuyển | QTNS | Đơn vị có nhân sự | QTNS.1.2–1.3 |
| 3 | Tuyển dụng, thu hút nhân tài, hội nhập | tuyển dụng, headhunt, nhân tài AI, onboarding | QTNS | Đơn vị có nhu cầu | QTNS.2.1–2.3 |
| 4 | Đào tạo nội bộ, khung năng lực, đánh giá năng lực | đào tạo, bồi dưỡng, khảo sát nhu cầu đào tạo, khung năng lực | QTNS | NCPT (nếu là nhân lực nghiên cứu AI) | QTNS.2.4–2.6; NCPT.4.3 |
| 5 | Công tác nước ngoài | đoàn ra, cử đi nước ngoài, hộ chiếu công vụ | QTNS | Đơn vị cử người | QTNS.2.7 |
| 6 | Tiền lương, thưởng, KPI, đánh giá hiệu suất | lương, thưởng, KPI, BSC, đánh giá kết quả công việc | QTNS | Các đơn vị | QTNS.3.1–3.2 |
| 7 | BHXH, BHYT, nghỉ phép, ốm đau, thai sản, phúc lợi | bảo hiểm xã hội, chế độ, nghỉ phép, quỹ phúc lợi | QTNS |: | QTNS.3.3–3.6 |
| 8 | An toàn vệ sinh lao động, y tế, PCCC, bảo vệ cơ quan | ATVSLĐ, khám sức khỏe, PCCC, an ninh trụ sở, ra vào cơ quan | QTNS |: | QTNS.3.7; QTNS.12 |
| 9 | Thi đua – khen thưởng – kỷ luật | thi đua, khen thưởng, danh hiệu, bằng khen, kỷ luật | QTNS | CLSHTT (nếu khen thưởng sáng kiến/sáng chế) | QTNS.4; CLSHTT.7.1 |
| 10 | Công tác Đảng, kiểm tra giám sát Đảng | Đảng ủy, chi bộ, đảng viên, kết nạp, nghị quyết, UBKT | QTNS |: | QTNS.6 |
| 11 | Công đoàn, Hội nghị người lao động, nghỉ mát | công đoàn, thỏa ước lao động tập thể, hội nghị người lao động, tham quan nghỉ mát | QTNS |: | QTNS.5.8–5.9 |
| 12 | Phòng chống tham nhũng, thực hành tiết kiệm | tham nhũng, buôn lậu, tiết kiệm, chống lãng phí | QTNS |: | QTNS.5.7 |
| 13 | Truyền thông nội bộ, văn hóa doanh nghiệp | truyền thông nội bộ, bản tin nội bộ, văn hóa doanh nghiệp | QTNS |: | QTNS.1.4–1.5 |

### 4.2. Tổng hợp – pháp chế – kế hoạch – tài chính – hành chính

| # | Lĩnh vực | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| 14 | Báo cáo tổng hợp, lịch công tác, theo dõi kết luận lãnh đạo, cải cách hành chính | báo cáo định kỳ toàn Công ty, giao ban, lịch công tác, kết luận chỉ đạo | QTNS | Các đơn vị (cung cấp số liệu) | QTNS.7.1–7.3 |
| 15 | Pháp chế: rà soát văn bản pháp luật, quy chế nội bộ, thẩm định hợp đồng/MOU | luật, nghị định, thông tư, góp ý dự thảo, thẩm định pháp lý, hợp đồng, biên bản ghi nhớ | QTNS | Đơn vị chủ quản hợp đồng | QTNS.7.4–7.6 |
| 16 | Thanh tra, khiếu nại, tố cáo, tiếp dân | thanh tra, kiểm tra, khiếu nại, tố cáo | QTNS | Đơn vị bị thanh tra/liên quan | QTNS.7.7 |
| 17 | Kế hoạch SXKD, đầu tư, dự án đầu tư, quyết toán | kế hoạch SXKD, giao chỉ tiêu, đầu tư, chủ đầu tư, quyết toán dự án | QTNS | Các đơn vị | QTNS.8.1–8.3 |
| 18 | Mua sắm thường xuyên, tài sản, kiểm kê, thanh lý | mua sắm, VPP, công cụ dụng cụ, tài sản cố định, kiểm kê, thanh lý | QTNS | Đơn vị đề xuất | QTNS.8.4–8.6; QTNS.10.1, 10.3 |
| 19 | Đấu thầu mua sắm phục vụ SXKD | đấu thầu, hồ sơ mời thầu, lựa chọn nhà thầu (cho dự án/kinh doanh) | KDTV | QTNS (thủ tục tài chính, pháp chế) | KDTV.1.5 |
| 20 | Tài chính, kế toán, thuế, hóa đơn, công nợ, dòng tiền | thuế, hóa đơn, chứng từ, công nợ, thu hồi nợ, thanh toán, báo cáo tài chính, ngân sách, đối soát thanh khoản | QTNS | Đơn vị phát sinh doanh thu/chi phí | QTNS.9 |
| 21 | Hành chính, hậu cần, xe, hội nghị, lễ tân, nơi làm việc, hiếu hỷ | đặt xe, phòng họp, hội nghị, lễ tân, khánh tiết, trụ sở, điện nước | QTNS |: | QTNS.10 |
| 22 | An ninh quốc phòng, dân quân tự vệ, hậu phương quân đội | quốc phòng, dân quân tự vệ, nghĩa vụ quân sự | QTNS |: | QTNS.10.5 |
| 23 | Đối ngoại với Tập đoàn và đơn vị trong VNPT; chữ ký số; chế độ liên lạc | đối ngoại, làm việc với Tập đoàn, chữ ký số, SIM/điện thoại công vụ | QTNS |: | QTNS.10.8–10.9 |
| 24 | Văn thư – lưu trữ, con dấu, công văn đi/đến | văn thư, lưu trữ, con dấu, giấy giới thiệu, giấy đi đường, sao lục | QTNS |: | QTNS.11 |
| 25 | Chuyển đổi số quản trị nhân sự (HRM) | HRM, phần mềm nhân sự | QTNS | NTAI (nếu cần hạ tầng) | QTNS.5.3, 5.10 |

### 4.3. Chiến lược – sản phẩm – sở hữu trí tuệ

| # | Lĩnh vực | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| 26 | Chiến lược sản phẩm/dịch vụ AI cấp Công ty, nghiên cứu thị trường, đối thủ | chiến lược, định hướng phát triển, xu hướng công nghệ, đối thủ cạnh tranh, định vị | CLSHTT | SPTN, KDTV | CLSHTT.1.1–1.3 |
| 27 | Quy trình và kiểm định đưa sản phẩm ra thị trường (GTM) | GTM, go-to-market, ra mắt sản phẩm, kiểm định trước khi phát hành | CLSHTT | SPTN, KDTV | CLSHTT.1.4 |
| 28 | Danh mục sản phẩm, vòng đời, phiên bản, đánh giá hiệu quả danh mục | danh mục sản phẩm, portfolio, ngừng cung cấp, phiên bản, báo cáo hiệu quả sản phẩm | CLSHTT | SPTN | CLSHTT.3 |
| 29 | Chất lượng sản phẩm, SLA/OLA, kiểm định chất lượng, quy trình phát triển – vận hành | chất lượng dịch vụ, SLA, OLA, mức độ hài lòng, ISO, quy trình nội bộ | CLSHTT | SPTN, NTAI | CLSHTT.4 |
| 30 | Hợp tác chiến lược, hợp tác đầu tư, hệ sinh thái; ký kết với trường/viện | hợp tác chiến lược, MOU với đối tác, trường đại học, viện nghiên cứu, hệ sinh thái AI | CLSHTT | NCPT, PTDL | CLSHTT.2.1–2.4 |
| 31 | Xuất khẩu giải pháp AI, hiệp hội/diễn đàn SHTT & đổi mới sáng tạo | xuất khẩu, thị trường quốc tế, hiệp hội, diễn đàn đổi mới sáng tạo | CLSHTT | KDTV | CLSHTT.1.6, 2.2 |
| 32 | Sở hữu trí tuệ: sáng chế, bản quyền, nhãn hiệu, dữ liệu; tranh chấp, vi phạm | sở hữu trí tuệ, bằng sáng chế, giải pháp hữu ích, bản quyền phần mềm, nhãn hiệu, Cục SHTT | CLSHTT | NCPT (hồ sơ kỹ thuật) | CLSHTT.5; NCPT.2.2 |
| 33 | Chuyển giao công nghệ, thương mại hóa tài sản trí tuệ | chuyển giao công nghệ, license, thương mại hóa | CLSHTT | NCPT, KDTV | CLSHTT.2.5 |
| 34 | Quy định & quản lý công bố khoa học | quy định công bố, danh mục bài báo, kinh phí công bố, phản biện nội bộ | CLSHTT | NCPT | CLSHTT.6 |
| 35 | Cơ chế khuyến khích sáng tạo, phân chia lợi ích, lộ trình nhà nghiên cứu | sáng kiến, thưởng sáng chế, đổi mới sáng tạo nội bộ, giữ chân nhân tài nghiên cứu | CLSHTT | QTNS | CLSHTT.7 |
| 36 | Cơ chế kinh tế nội bộ | cơ chế kinh tế nội bộ, giá nội bộ, phân chia doanh thu nội bộ | CLSHTT | QTNS | CLSHTT.8 |
| 37 | Quản lý sản phẩm cụ thể: roadmap, tính năng, MVP, prototype | roadmap, tính năng mới, yêu cầu sản phẩm, PRD, MVP | SPTN | NCPT, NTAI | SPTN.1; SPTN.3 |
| 38 | Trải nghiệm người dùng, UX/UI, design system | UX, UI, design system, A/B testing, usability, trải nghiệm khách hàng | SPTN | KDTV | SPTN.2 |
| 39 | Sự cố sản phẩm, ứng cứu, phân tích nguyên nhân gốc | sự cố, gián đoạn dịch vụ, ứng cứu, RCA, postmortem | SPTN | NTAI, KDTV (thông tin khách hàng) | SPTN.4 |
| 40 | Tuyên bố giá trị, tài liệu sản phẩm, hỗ trợ GTM | value proposition, tài liệu sản phẩm, demo, brochure kỹ thuật | SPTN | KDTV | SPTN.5 |

### 4.4. Kinh doanh – thị trường – thương hiệu – khách hàng

| # | Lĩnh vực | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| 41 | Kinh doanh, tư vấn giải pháp, dự án trọng điểm Bộ ngành, Trung ương, doanh nghiệp lớn | báo giá, đề xuất giải pháp, khách hàng Bộ/ngành, Sở/UBND địa phương, dự án trọng điểm, cơ hội kinh doanh | KDTV | PTDL, SPTN | KDTV.1.2–1.3 (mọi khách hàng); KDTV.2.1 (Bộ ngành, Trung ương, doanh nghiệp lớn) |
| 42 | Chính sách giá, chiết khấu, khuyến mại, đại lý/đối tác bán hàng | chính sách giá, bảng giá, chiết khấu, khuyến mại, đại lý | KDTV | CLSHTT, QTNS | KDTV.3.1–3.3 |
| 43 | Hỗ trợ VNPT tỉnh/thành, TTKD, đơn vị thành viên bán hàng | VNPT tỉnh, TTKD, kênh bán, đào tạo kênh bán | KDTV | SPTN | KDTV.3.4; KDTV.1.4 |
| 44 | Giám sát tiến độ, chất lượng triển khai dự án AI cho khách hàng | tiến độ dự án, vướng mắc triển khai | KDTV | PTDL, NTAI | KDTV.3.5 |
| 45 | Thương hiệu, marketing, truyền thông bên ngoài, báo chí, ấn phẩm | thương hiệu, marketing, báo chí, truyền hình, mạng xã hội, website, brochure, video | KDTV | SPTN | KDTV.4 |
| 46 | Sự kiện, hội thảo, triển lãm, xúc tiến thương mại | AI Expo, triển lãm, hội chợ, MWC, ITU, hội thảo giới thiệu sản phẩm | KDTV | SPTN, CLSHTT | KDTV.2.2; KDTV.4.7 |
| 47 | Khủng hoảng truyền thông, giám sát truyền thông | khủng hoảng truyền thông, tin xấu, media monitoring | KDTV | SPTN (nếu do sự cố sản phẩm) | KDTV.4.9 |
| 48 | Chăm sóc khách hàng, khiếu nại khách hàng, CRM | khiếu nại, phản ánh khách hàng, CSKH, CRM | KDTV | SPTN (lỗi sản phẩm) | KDTV.5 |
| 49 | Bảo hành, bảo trì dự án khách hàng đã triển khai | bảo hành, bảo trì, hỗ trợ sau bán | KDTV | PTDL | KDTV.1.4; PTDL.3.3 |

### 4.5. Công nghệ – nền tảng – dữ liệu – triển khai

| # | Lĩnh vực | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| 50 | Nghiên cứu công nghệ lõi, mô hình AI | nghiên cứu, mô hình, LLM, NLP, xử lý giọng nói, thị giác máy tính, GenAI, mô hình tiếng Việt | NCPT | NTAI | NCPT.1 |
| 51 | Bộ dữ liệu, thư viện, thuật toán lõi | dataset, thư viện lõi, thuật toán | NCPT |: | NCPT.1.3 |
| 52 | Công bố khoa học, bài báo, hội nghị khoa học | bài báo, tạp chí, hội nghị khoa học | NCPT | CLSHTT | NCPT.2.1 |
| 53 | Đề tài/dự án nghiên cứu (quốc gia, quốc tế, cấp Tập đoàn) | đề tài KH&CN, đề tài cấp Tập đoàn, chương trình quốc gia, dự án nghiên cứu quốc tế | NCPT | PTDL chỉ khi văn bản yêu cầu mọi đơn vị cùng đề xuất | NCPT.4.2 (gần nhất); NCPT.1; PTDL.1.1 |
| 54 | Cung cấp, nâng cấp mô hình AI cho sản phẩm | chuyển giao mô hình, model release, tối ưu chi phí mô hình | NCPT | NTAI, SPTN | NCPT.3 |
| 55 | Tiêu chuẩn, khung kỹ thuật AI quốc gia | tiêu chuẩn AI, quy chuẩn kỹ thuật, khung công nghệ AI | NCPT hoặc NTAI (xem mục 6) | Đơn vị còn lại | NCPT.2.3; NTAI.4.3 |
| 56 | Hạ tầng AI: GPU, cloud, data lake, MLOps | GPU, cụm máy chủ, cloud, data lake, MLOps, hạ tầng tính toán | NTAI |: | NTAI.2.1–2.3 |
| 57 | Nền tảng dùng chung: API gateway, SDK, microservices, model hub, AIaaS | API, SDK, model hub, AIaaS, pay-per-use | NTAI | KDTV (giá AIaaS) | NTAI.2.4–2.8 |
| 58 | DevSecOps, CI/CD, triển khai đa hạ tầng, gói triển khai on-premise | CI/CD, DevOps, on-premise, triển khai tại khách hàng, container, Kubernetes | NTAI | PTDL, SPTN | NTAI.2.5; NTAI.3 |
| 59 | An toàn thông tin, bảo mật, an ninh mạng, bảo vệ dữ liệu cá nhân (hệ thống) | ATTT, an ninh mạng, lỗ hổng, rà quét, phân quyền, nhật ký truy cập, Nghị định bảo vệ dữ liệu cá nhân | NTAI | QTNS (dữ liệu nhân sự), đơn vị chủ quản hệ thống | NTAI.4.1–4.2 |
| 60 | Chủ quyền công nghệ | chủ quyền công nghệ, không phụ thuộc nước ngoài | NTAI | NCPT | NTAI.4.4 |
| 61 | PoC, sandbox thử nghiệm công nghệ mới trên nền tảng | sandbox, PoC công nghệ, đánh giá hiệu năng/chi phí | NTAI | NCPT | NTAI.1.2 |
| 62 | Phân tích dữ liệu, công cụ hỗ trợ điều hành, ra quyết định | phân tích dữ liệu, BI, dashboard, báo cáo phân tích, hỗ trợ ra quyết định | PTDL |: | PTDL.1 |
| 63 | Giải pháp AI theo ngành | chính phủ số, tài chính – ngân hàng, y tế, giáo dục, giao thông, công nghiệp, nông nghiệp | PTDL | KDTV | PTDL.2 |
| 64 | Triển khai, tích hợp dự án AI end-to-end, nghiệm thu, bàn giao | khảo sát, thiết kế giải pháp, tích hợp hệ thống khách hàng, nghiệm thu, bàn giao | PTDL | NTAI, KDTV | PTDL.3 |
| 65 | Đào tạo, chuyển giao công nghệ AI cho khách hàng, đối tác | tập huấn khách hàng, chuyển giao cho đối tác | PTDL |: | PTDL.4.1 |

## 6. Vùng chồng lấn và quy tắc phân xử

- **Chiến lược / kế hoạch phát triển sản phẩm**: Cấp **Công ty / danh mục** (định hướng, định vị, kế hoạch năm) → CLSHTT. Cấp **một sản phẩm cụ thể** (tính năng, roadmap) → SPTN. Đề xuất xuất phát từ **nhu cầu thị trường/khách hàng** → KDTV phối hợp
- **Vòng đời sản phẩm**: Quản lý danh mục, đánh giá hiệu quả, báo cáo vòng đời → CLSHTT. Điều phối phát triển, cải tiến sản phẩm → SPTN
- **GTM**: **Quy trình, kiểm định** GTM → CLSHTT. **Chính sách giá** GTM → KDTV. **Tài liệu, trải nghiệm** sản phẩm cho GTM → SPTN
- **Chất lượng vs sự cố**: Giám sát chất lượng định kỳ, SLA/OLA, kiểm định → CLSHTT. Sự cố đang xảy ra hoặc phân tích sau sự cố → SPTN (NTAI phối hợp nếu do hạ tầng)
- **Sở hữu trí tuệ**: Thủ tục bảo hộ, quản lý, tranh chấp → CLSHTT. Văn bản yêu cầu nội dung kỹ thuật của sáng chế/bản quyền → NCPT phối hợp
- **Công bố khoa học**: Quy định, chính sách hỗ trợ, thống kê → CLSHTT. Bài báo, hội nghị chuyên môn cụ thể → NCPT
- **Hợp tác với trường/viện**: Ký kết thỏa thuận khung/hợp tác chiến lược → CLSHTT. Hợp tác nghiên cứu cụ thể → NCPT. Hợp tác ứng dụng theo ngành → PTDL
- **Tiêu chuẩn AI quốc gia**: Tiêu chuẩn về mô hình, thuật toán, tham số kỹ thuật → NCPT. Chuẩn kỹ thuật nền tảng, hạ tầng, bảo mật → NTAI
- **Dự án khách hàng**: Giai đoạn **kinh doanh** (cơ hội, báo giá, hồ sơ thầu, hợp đồng) → KDTV. Giai đoạn **triển khai kỹ thuật** (khảo sát, tích hợp, nghiệm thu) → PTDL. Giám sát tiến độ tổng thể → KDTV
- **Bảo hành, bảo trì**: Mặc định KDTV tổ chức nguồn lực; PTDL phối hợp nếu dự án do PTDL triển khai
- **Mua sắm**: Mua sắm thường xuyên, văn phòng, sự kiện → QTNS. Đấu thầu phục vụ SXKD/dự án → KDTV
- **Truyền thông**: Nội bộ, văn hóa doanh nghiệp → QTNS. Bên ngoài, báo chí, thương hiệu → KDTV
- **Đối ngoại / hợp tác**: Quan hệ công tác với Tập đoàn, đơn vị VNPT; lễ tân, đoàn khách → QTNS. Hợp tác chiến lược với đối tác ngoài → CLSHTT
- **Khen thưởng**: Thi đua – khen thưởng chung → QTNS. Thưởng sáng kiến, sáng chế, công bố khoa học → CLSHTT, QTNS phối hợp
- **Đào tạo**: Đào tạo nội bộ chung → QTNS. Nhân lực nghiên cứu AI → NCPT. Kênh bán → KDTV. Khách hàng, đối tác → PTDL
- **Dữ liệu cá nhân, bảo mật**: Dữ liệu người lao động → QTNS. Hệ thống, sản phẩm, dữ liệu khách hàng, ATTT → NTAI
- **Tài sản**: Tài sản hành chính, văn phòng, kiểm kê → QTNS. Hạ tầng tính toán AI, hệ thống dữ liệu → NTAI quản lý khai thác, QTNS phối hợp kiểm kê
- **Phân tích thị trường**: Phục vụ chiến lược → CLSHTT. Phục vụ bán hàng, sản phẩm chủ lực → KDTV

**Quy tắc chung khi vẫn còn mơ hồ**
1. Văn bản yêu cầu **báo cáo tổng hợp chung toàn Công ty** (tình hình SXKD, hoạt động, kết quả thực hiện chỉ đạo) → QTNS xử lý chính phần tổng hợp (QTNS.7.1); các đơn vị liên quan phối hợp cung cấp số liệu. Báo cáo **chuyên đề** (SHTT, chất lượng sản phẩm, ATTT…) thì đơn vị phụ trách lĩnh vực đó xử lý chính, không áp quy tắc này.
2. Văn bản **chỉ đạo chung "các đơn vị" của Công ty** → đơn vị phụ trách lĩnh vực của nội dung chỉ đạo xử lý chính (đầu mối đôn đốc, tổng hợp); các đơn vị phải thực hiện là Phối hợp; đơn vị chỉ cần nắm thông tin là Xem để biết. "Các đơn vị" trong văn bản của Tập đoàn là các đơn vị của VNPT, không phải các đơn vị trực thuộc VNPT AI.
3. Văn bản về **quy trình nội bộ** của một lĩnh vực → đơn vị phụ trách lĩnh vực đó xử lý chính; quy trình phát triển – vận hành sản phẩm nói chung → CLSHTT (CLSHTT.4.3).
4. Không xác định được → vai trò "Trình lãnh đạo", độ tin cậy "Thấp", nêu 2 phương án khả dĩ nhất.

