---
name: phan-loai-van-ban-vnpt-tap-doan
description: "Phân loại một hoặc nhiều văn bản eOffice đến cấp Tập đoàn VNPT và đề xuất chuyển tiếp cho đúng Ban Cơ quan Tập đoàn, Tổng công ty/Công ty/Trung tâm thành viên hoặc Viễn thông tỉnh/thành phố theo chức năng nhiệm vụ, chia vai trò Xử lý chính / Phối hợp / Xem để biết. Dùng khi văn bản gửi đến Tập đoàn hoặc Cơ quan Tập đoàn và người dùng hỏi văn bản này giao Ban nào, đơn vị nào xử lý chính, chuyển cho ai, phân công/bút phê văn bản, hoặc muốn chuyển tiếp các văn bản eOffice đang mở ở cấp Tập đoàn."
---

# Phân loại và chuyển tiếp văn bản eOffice (Tập đoàn VNPT)

Với từng văn bản gửi đến Tập đoàn: xác định Ban/đơn vị **Xử lý chính**, **Phối hợp**, **Xem để biết**, chọn người nhận, trả đề xuất kèm căn cứ. Trả lời bằng tiếng Việt.

**Dữ liệu phân loại nằm ngay trong file này** (mục 3.3, 4, 6 bên dưới). Phân loại bằng dữ liệu này, **không đọc thêm tệp nào**. Chỉ khi hai mảng cùng khớp mà dữ liệu dưới đây chưa đủ để chọn, và phiên có công cụ đọc tệp, mới đọc `references/ma-tran-day-du.md` (từ khóa và phối hợp đầy đủ của 209 mảng) **một lần**. `references/chi-tiet-don-vi.md` chỉ mở khi người dùng hỏi giải thích một căn cứ.

## Quy tắc bắt buộc

1. Mỗi lần phân loại làm đủ Bước 1–5, kể cả văn bản đã phân loại ở lượt trước. Có bao nhiêu văn bản phân loại đủ bấy nhiêu, không gộp, không bỏ.
2. Một mẫu cố định (Bước 5); trường không có dữ liệu ghi "Không có". Không thêm mục ngoài mẫu.
3. Chỉ tiếng Việt. Không dùng "—"; chỉ giữ "–" trong tên đơn vị (vd "Ban Pháp chế – Thanh tra").
4. Không bịa: mã mảng, mã căn cứ, chức danh, họ tên, hạn xử lý chỉ lấy từ văn bản và dữ liệu ở đây.
5. iWork chỉ đề xuất: không tự chuyển văn bản trên eOffice, không ghi ý kiến hay bút phê thay người dùng.
6. Không tạo tệp khi người dùng chưa yêu cầu (Bước 6).

Phạm vi: chỉ đến cấp Ban Cơ quan Tập đoàn và đơn vị thành viên (kể cả Viễn thông tỉnh); không phân xuống phòng, ban nội bộ của đơn vị thành viên.

## Quy trình

**Bước 1. Dữ liệu văn bản.** Dùng thẻ "THÔNG TIN VĂN BẢN" trong phiên (số ký hiệu, trích yếu, đơn vị ban hành, độ khẩn, hạn xử lý, lịch sử xử lý), nội dung tệp đính kèm đã có trong phiên, hoặc nội dung người dùng dán. Nội dung đã có thì **không tải hay mở lại tệp**. Mỗi số ký hiệu là một văn bản; N là số văn bản. Thiếu dữ liệu thì không dừng để hỏi: vai trò "Trình lãnh đạo", độ tin cậy Thấp, Lưu ý nêu thiếu gì.

**Bước 2. Cấp chuyển tiếp.** Mặc định cấp Tập đoàn → Ban/đơn vị khi lịch sử chưa giao ai; người nhận là lãnh đạo đơn vị; ghi giả định này ở Lưu ý. Lịch sử đã giao Ban X và người dùng thuộc X → phân cho cấp phó/người phụ trách lĩnh vực trong X. Đã giao cho một đơn vị thành viên và cần phân nội bộ → ngoài phạm vi, ghi ở Lưu ý. Người dùng là văn thư → dòng Đề xuất mở đầu "Đề xuất trình Lãnh đạo Tập đoàn bút phê:". Dấu hiệu mâu thuẫn → áp mặc định, ghi ở Lưu ý.

**Bước 3. Phân loại.**
1. Chỉ định có sẵn (văn bản, bút phê, lịch sử) → giữ nguyên; phần iWork bổ sung phải nói rõ.
2. Chọn hạng mục (tiêu đề 4.1–4.8, gom theo 3 khối), rồi chọn mảng trong hạng mục đó theo tên mảng; không khớp rõ thì dò hạng mục khác. Một văn bản có thể thuộc nhiều mảng.
3. **Cấp xử lý**: cần tham mưu hoặc trả lời **nhân danh Tập đoàn** (cơ quan nhà nước, chủ sở hữu, đối tác cấp Tập đoàn) → **Ban chức năng** xử lý chính, đơn vị thành viên thực hiện là Phối hợp. Việc SXKD cụ thể thuộc trọn **một đơn vị thành viên** → đơn vị đó. Việc phát sinh tại **một địa bàn** → Viễn thông tỉnh đúng địa bàn (mã `VT-xxx`).
4. **Một** Xử lý chính mỗi văn bản: đơn vị đầu mối tổng hợp, trả lời nơi gửi. Quy tắc mục 6 khớp thì theo mục 6; nếu không, chọn đơn vị của việc nêu đầu tiên trong trích yếu, trừ khi việc khác chiếm phần lớn nội dung. Mảng ghi nhiều đơn vị theo nghiệp vụ → tách việc theo nghiệp vụ trước.
5. Nhiều đơn vị cùng khớp → áp mục 6, ghi tên quy tắc vào Lưu ý (quy tắc mục 6 là quy ước đề xuất, chưa được nghiệp vụ Tập đoàn xác nhận).
6. Căn cứ lấy ở cuối dòng mảng đã chọn (sau dấu "|") hoặc mã trong mục 6. Không tự đặt mã; khớp gần đúng ghi "(gần nhất)".
7. Hiệu lực: **⚠** → được chọn, độ tin cậy tối đa Trung bình, Lưu ý "Căn cứ <mã> theo nguồn <năm>, chưa xác nhận hiệu lực". **(LS)** → không chọn làm Xử lý chính; dùng đơn vị kế thừa nếu có (nhiệm vụ AI cũ của VNPT-IT → VNPTAI), nếu không thì "Trình lãnh đạo".
8. Việc nhiều tỉnh không tự chọn một tỉnh chủ trì; các tỉnh là Phối hợp. Nhiều đơn vị cùng vai trò, cùng việc ghi chung một dòng; cả 33 tỉnh ghi "Viễn thông 33 tỉnh/thành phố".
9. "Trình lãnh đạo": không xác định được Xử lý chính → thay dòng Xử lý chính, độ tin cậy Thấp, nêu 2 phương án. Đã xác định được nhưng cần quyết định cấp Tập đoàn (HĐTV, Tổng Giám đốc phê duyệt, trả lời cơ quan nhà nước) → vẫn đề xuất Xử lý chính, Lưu ý "Cần trình Lãnh đạo Tập đoàn: …".

**Thứ tự ưu tiên khi chọn Xử lý chính** (bước trên thắng bước dưới): (1) chỉ định có sẵn; (2) quy tắc mục 6 khớp chủ đề, kể cả khi ma trận mục 4 gợi đơn vị khác; (3) cấp xử lý: đã xác định "Ban Cơ quan Tập đoàn" thì Xử lý chính phải là một Ban/Văn phòng ở mục 3.3 (KHDT … CL), đơn vị thành viên chỉ là Phối hợp; (4) ma trận mục 4. Ví dụ: văn bản của cơ quan báo chí đề nghị Tập đoàn phản hồi → TT xử lý chính, đơn vị có dịch vụ bị nêu tên phối hợp cung cấp thông tin; góp ý dự thảo luật, nghị định → PCTT, Ban/đơn vị chuyên môn phối hợp.

**Bước 4. Người nhận.** Chưa có họ tên lãnh đạo nào: ghi chức danh kèm "(chưa có dữ liệu người nhận)"; chức danh có `*` thì thêm "(chức danh cần xác minh)". Lưu ý có ý "Bổ sung bảng lãnh đạo của <đơn vị> để chọn người nhận cụ thể."

**Bước 5. Kết quả.** Viết thẳng kết quả theo mẫu, một lần, không câu dẫn, không viết các bước suy luận (Bước 1, Bước 2…) vào câu trả lời. N = 1 thì bỏ dòng `### Văn bản 1/1`.

```markdown
## Đề xuất chuyển tiếp văn bản

Đã phân loại <N> văn bản.

### Văn bản <i>/<N>

- **Văn bản:** Số <số ký hiệu>: <trích yếu>
- **Lĩnh vực nhận diện:** <mã mảng> <tên mảng>; <mã mảng> <tên mảng>
- **Cấp xử lý:** <Ban Cơ quan Tập đoàn | Đơn vị thành viên | Viễn thông địa bàn>
- **Đề xuất:** <Ban/đơn vị> xử lý chính; <Ban/đơn vị> phối hợp.
- **Địa bàn:** <tỉnh/thành phố | Không có>
- **Độ tin cậy:** <Cao | Trung bình | Thấp>

| Vai trò | Đơn vị | Người nhận | Nội dung cần làm | Căn cứ |
|---|---|---|---|---|
| Xử lý chính | <Ban/đơn vị> | <chức danh> (chưa có dữ liệu người nhận) | <việc cụ thể từ văn bản> | <mã> |
| Phối hợp | <Ban/đơn vị> | <chức danh> (chưa có dữ liệu người nhận) | <việc cụ thể từ văn bản> | <mã> |

**Thời hạn:** <dd/mm/yyyy (còn N ngày) | dd/mm/yyyy | Không có>

**Lưu ý:**
- <ý>
```

- Mỗi dòng thông tin một gạch đầu dòng. Cấp xử lý chỉ một trong ba giá trị. Đề xuất nêu Khẩn/Hỏa tốc hoặc hạn còn dưới 2 ngày nếu có.
- Độ tin cậy: Cao khi khớp rõ một mảng hoặc đã có chỉ định; Trung bình khi phân xử chồng lấn, "(gần nhất)" hoặc căn cứ ⚠; Thấp chỉ khi "Trình lãnh đạo".
- Bảng đủ 5 cột: Xử lý chính (hoặc Trình lãnh đạo) trước, rồi Phối hợp, rồi Xem để biết.
- Lưu ý ít nhất một ý; bắt buộc ghi giả định cấp chuyển tiếp, quy tắc mục 6 đã dùng, căn cứ ⚠/(LS), phần iWork bổ sung, dữ liệu còn thiếu.

Cuối câu trả lời là khối `<next_actions>` 1–3 dòng: câu người dùng sẽ gửi tiếp, dưới 80 ký tự, có số ký hiệu; không link, không markdown. Ưu tiên: soạn ý kiến chuyển xử lý → việc với đơn vị Phối hợp hoặc văn bản khẩn → "Xuất báo cáo đề xuất <số ký hiệu> thành file".

**Bước 6. File báo cáo (chỉ khi người dùng yêu cầu).** Khi người dùng yêu cầu file (vd "xuất báo cáo", "tạo file"), không phân loại lại: gọi `export_document` **một lần** với Markdown của kết quả vừa trả (mặc định `html`), tiêu đề "Đề xuất chuyển tiếp văn bản <số ký hiệu>". Không đưa HTML hay CSS vào Markdown, không nhắc đường dẫn file.

## Lưu ý

- Văn bản do Tập đoàn ban hành (ký hiệu `…/QĐ-VNPT-<Ban>`; `TCNL` là tên cũ của Ban Nhân lực): Ban soạn thảo là đầu mối theo dõi, không mặc nhiên là Xử lý chính cho việc phát sinh sau đó.
- Mã dễ nhầm: `RD` là Trung tâm Nghiên cứu Phát triển của Tập đoàn (khác Trung tâm NC&PT công nghệ AI của VNPT AI); `CLSP` là Ban Chiến lược sản phẩm.
- Không suy đoán thông tin cá nhân. Người dùng báo cơ cấu đã đổi thì làm theo thông tin mới nhất và đề nghị cập nhật skill.

# Dữ liệu phân loại

## 3.3. Ban và đơn vị

Mặc định (không ghi lại ở từng dòng): Ban chức năng Cơ quan Tập đoàn, lãnh đạo "Trưởng Ban*", hiệu lực HH (hiện hành). Đơn vị thành viên chưa có chức danh thì ghi "Lãnh đạo <tên đơn vị>". \* chức danh theo thông lệ, cần xác minh. ⚠ nguồn cũ, chưa xác minh. (LS) lịch sử, không chọn làm Xử lý chính.

- **KHDT** Ban Kế hoạch – Đầu tư (Ban KHĐT, Ban KH-ĐT): cơ chế kinh tế nội bộ, chiến lược phát triển Tập đoàn, kế hoạch SXKD và đầu tư, BSC/OKR, thẩm định đầu tư và phương án kinh doanh, quỹ đất, viễn thông công ích, định mức KTKT, báo cáo giao ban toàn quốc.
- **CLSP** Ban Chiến lược sản phẩm (Ban CLSP): chiến lược và danh mục SPDV, nghiên cứu thị trường theo sản phẩm, đánh giá khả thi, vòng đời sản phẩm, quyền SHTT và dữ liệu danh mục SPDV.
- **PTTT** Ban Phát triển thị trường (Ban PTTT): giám sát kinh doanh cấp Tập đoàn, nghiên cứu thị trường toàn Tập đoàn, xúc tiến thị trường với Chính phủ/Bộ ngành/địa phương/doanh nghiệp lớn, thỏa thuận hợp tác trong nước, tài trợ – an sinh.
- **TT** Ban Truyền thông (Ban TT): truyền thông nội bộ, quan hệ báo chí, khủng hoảng truyền thông, mạng xã hội, quản lý thương hiệu Tập đoàn và SPDV trọng điểm, phát ngôn.
- **CN** Ban Công nghệ (Ban CN): chiến lược/quy hoạch hạ tầng VT-CNTT, lựa chọn và thử nghiệm công nghệ, chỉ tiêu kỹ thuật, chiến lược dữ liệu lớn, chuyển đổi số Tập đoàn, điều hành ATTT, giấy phép chuyên ngành.
- **HTQT** Ban Hợp tác quốc tế (Ban HTQT): hợp tác quốc tế, tổ chức quốc tế, văn phòng đại diện nước ngoài, kinh doanh và đầu tư ra nước ngoài, thủ tục xuất nhập cảnh.
- **NL** Ban Nhân lực (Ban NL, Ban Tổ chức – Nhân lực (TCNL, tên cũ trong ký hiệu QĐ)): mô hình tổ chức, điều lệ, CNNV; cán bộ, quy hoạch; tuyển dụng, đào tạo (chính sách); tiền lương, chính sách lao động, ATVSLĐ, y tế, văn hóa doanh nghiệp.
- **PCTT** Ban Pháp chế – Thanh tra (Ban PC-TT): pháp chế, góp ý văn bản QPPL, thẩm định hợp đồng, SHTT (thủ tục), kiểm tra – giám sát, PCTN, khiếu nại – tố cáo, tranh chấp, pháp lý an ninh mạng và bảo vệ bí mật.
- **VP** Văn phòng Tập đoàn (VPTĐ); Văn phòng Cơ quan Tập đoàn; lãnh đạo: Chánh Văn phòng*: tổng hợp, thư ký, đôn đốc chỉ đạo của Lãnh đạo; lịch công tác, hội nghị; đối ngoại – lễ tân; cơ sở vật chất, kế toán, y tế, quốc phòng, PCCC, văn thư – lưu trữ của Cơ quan Tập đoàn; lịch sử truyền thống.
- **KSNB** Ban Kiểm soát nội bộ (Ban KSNB); Ban giúp việc HĐTV: kiểm soát nội bộ, thẩm định báo cáo trình HĐTV, rủi ro trọng yếu, kiểm toán nội bộ, đầu mối Kiểm soát viên.
- **KTTC** Ban Kế toán – Tài chính (Ban KT-TC); hiệu lực ⚠ CXM (2021): kế toán, thống kê, tài chính, thuế, dòng tiền, vốn, giá thành, BCTC hợp nhất (nguồn 2021).
- **CL** Ban Chất lượng (Ban CL); hiệu lực ⚠ CXM (2021): chất lượng doanh nghiệp, quy trình nghiệp vụ, quản trị rủi ro doanh nghiệp, trải nghiệm khách hàng, giám sát KPI/chất lượng (nguồn 2021).
- **TCCL** Ban Tài chính – Chiến lược (Ban TC-CL); Ban giúp việc HĐTV (nguồn 2015); hiệu lực (LS) 2015: chiến lược tài chính, đầu tư tài chính (nguồn 2015; không chọn làm Xử lý chính).
- **VNPTIT** Công ty Công nghệ thông tin VNPT (VNPT-IT); Công ty trực thuộc; hiệu lực HH (trừ nhiệm vụ AI: LS): giải pháp CNTT và dịch vụ số doanh nghiệp nhóm B, C, Hightech; giải pháp số chuyên ngành (Chính phủ số, y tế, giáo dục, đất đai…); Cloud, IDC; ATTT; chuyển đổi số nội bộ; đối soát – thanh khoản.
- **VNPTNET** Tổng công ty Hạ tầng mạng (VNPT-Net); Tổng công ty: quy hoạch, khai thác, điều hành, bảo dưỡng mạng viễn thông và vệ tinh toàn quốc; cáp biển quốc tế; POP Internet.
- **VNP** Tổng công ty Dịch vụ Viễn thông (VNPT-VinaPhone); Tổng công ty trực thuộc, hạch toán phụ thuộc: điều hành kinh doanh dịch vụ viễn thông và dịch vụ số nhóm A, IoT; chính sách, gói cước; kênh bán toàn quốc; khách hàng doanh nghiệp lớn, Trung ương (dịch vụ VT/nhóm A).
- **MEDIA** Tổng công ty Truyền thông (VNPT-Media); Tổng công ty trực thuộc, hạch toán phụ thuộc: dịch vụ số cá nhân, hộ gia đình, truyền hình; tài chính số, Mobile Money; nội dung, quảng cáo; hạ tầng Big Data/Data Lake Tập đoàn.
- **VNPTI** Công ty Viễn thông quốc tế (VNPT-I); Đơn vị hạch toán phụ thuộc, hoạt động theo hình thức chi nhánh: kinh doanh quốc tế, VINASAT, cache và POP quốc tế, mua bán – hoán đổi dung lượng quốc tế, đại diện vốn nước ngoài.
- **VNPTAI** Công ty VNPT AI (VNPT AI); Chi nhánh Tập đoàn (Công ty trực thuộc); lãnh đạo: Tổng Giám đốc: nghiên cứu, làm chủ, thương mại hóa công nghệ và SPDV AI; hạ tầng AI; nhân lực AI chiến lược.
- **RD** Trung tâm Nghiên cứu Phát triển (Tập đoàn) (TT NCPT Tập đoàn, Trung tâm R&D); Trung tâm trực thuộc; hiệu lực ⚠ CXM (2016): quản lý R&D/KHCN cấp Tập đoàn, chuyển giao công nghệ, Quỹ phát triển KHCN (nguồn 2016).
- **TECH** Công ty cổ phần VNPT Technology (VNPT Technology); Công ty cổ phần (Tập đoàn góp vốn); lãnh đạo: Tổng giám đốc: sản xuất, kinh doanh thiết bị điện tử, viễn thông, CNTT (công ty cổ phần).
- **FOCAL** Công ty TNHH MTV Cáp quang (FOCAL); Công ty TNHH MTV, VNPT sở hữu 100% vốn: sản xuất, kinh doanh cáp quang và phụ kiện (TNHH MTV).
- **BVBD** Bệnh viện Đa khoa Bưu điện (Bệnh viện Bưu điện); Cơ sở y tế trực thuộc; lãnh đạo: Giám đốc*: khám chữa bệnh, y tế dự phòng, bệnh nghề nghiệp, đào tạo và chỉ đạo tuyến y tế VNPT.
- **PTNNL** Trung tâm Phát triển Nguồn nhân lực (Trung tâm Bồi dưỡng nghiệp vụ III (tên trong văn bản gốc), TT BDNV III); Đơn vị kinh tế trực thuộc, hạch toán phụ thuộc; lãnh đạo: Giám đốc*: tổ chức đào tạo, bồi dưỡng người lao động VNPT, đào tạo chứng chỉ, tạo nguồn tuyển dụng.
- **VTT** Viễn thông tỉnh/thành phố (mã mẫu; mã cụ thể `VT-xxx` ở mục 9) (VNPT tỉnh, VNPT <tên tỉnh>); Chi nhánh hạch toán phụ thuộc Tập đoàn, theo địa bàn; lãnh đạo: Giám đốc; hiệu lực HH (33 địa bàn): kinh doanh, lắp đặt, bảo trì, mạng ngoại vi, bảo đảm thông tin và quan hệ chính quyền tại đúng địa bàn tỉnh/thành phố.

## 4. Ma trận mảng công việc

Mỗi dòng: mã mảng, tên mảng [từ khóa nhận diện] → Xử lý chính; PH: phối hợp thường gặp (chỉ gán khi văn bản thực sự liên quan) | căn cứ. VTT = Viễn thông tỉnh của đúng địa bàn.



### Khối 1: Chiến lược, hạ tầng và sản phẩm

#### 4.1. Hạng mục 01: Chiến lược, thị trường và danh mục sản phẩm, dịch vụ (27 mảng)
- A.01 Chiến lược phát triển chung của Tập đoàn → KHDT | KHDT.1.2
- A.02 Kế hoạch sản xuất kinh doanh → KHDT | KHDT.1.3
- A.03 Cơ chế kinh tế và điều phối sản xuất kinh doanh → KHDT | KHDT.1.1
- A.04 Hệ thống BSC, OKR và chỉ số điều hành → KHDT | KHDT.3; NL.5
- A.05 Báo cáo điều hành, kế hoạch, giao ban → KHDT | KHDT.8
- A.06 Giám sát hoạt động kinh doanh cấp Tập đoàn → PTTT | PTTT.1–3
- A.07 Tham mưu về chiến lược, kế hoạch từ Văn phòng Tập đoàn → Ban chủ trì đề án (VP không làm Xử lý chính) | VP.1
- B.01 Nghiên cứu thị trường toàn Tập đoàn → PTTT | PTTT.4
- B.02 Nghiên cứu thị trường theo sản phẩm, dịch vụ → CLSP | CLSP.2
- B.03 Xúc tiến thị trường trong nước → PTTT | PTTT.5
- B.04 Đàm phán, quản lý thỏa thuận kinh doanh trong nước → PTTT | PTTT.6
- B.05 Hoạt động tài trợ, an sinh, quảng bá phục vụ kinh doanh → PTTT | PTTT.6
- D.01 Chiến lược danh mục sản phẩm, dịch vụ → CLSP | CLSP.1; CLSP.5–7
- D.02 Ý tưởng, cơ cấu và điều phối danh mục sản phẩm → CLSP | CLSP.3
- D.03 Đánh giá khả thi và chuẩn hiệu quả dịch vụ → CLSP | CLSP.4
- D.04 Hỗ trợ triển khai chiến lược kinh doanh sản phẩm → CLSP | CLSP.6
- D.05 Giám sát hiệu quả và vòng đời sản phẩm → CLSP | CLSP.7–8
- D.06 Dữ liệu danh mục và quyền sở hữu trí tuệ SPDV → CLSP | CLSP.9; PCTT.2
- D.07 Chất lượng và trải nghiệm khách hàng → CL ⚠ | CL.2, 4, 6 ⚠
- L.01 Hợp tác quốc tế song phương, đa phương → HTQT | HTQT.1
- L.02 Tổ chức quốc tế và văn phòng đại diện nước ngoài → HTQT | HTQT.2
- L.03 Chiến lược, kế hoạch kinh doanh và đầu tư ở nước ngoài → HTQT | HTQT.3
- L.04 Điều phối nguồn lực kinh doanh quốc tế → HTQT | HTQT.4
- L.05 Đàm phán dự án, đề án kinh doanh tại nước ngoài → HTQT | HTQT.5
- L.06 Thủ tục pháp lý và cấp phép dự án đầu tư ra nước ngoài → HTQT | HTQT.6
- L.07 Quản trị rủi ro và báo cáo thị trường quốc tế → HTQT | HTQT.7–8
- L.08 Hỗ trợ thủ tục xuất nhập cảnh công tác → HTQT | HTQT.10

#### 4.2. Hạng mục 02: Phát triển công nghệ, sản phẩm và năng lực hạ tầng (40 mảng)
- F.01 Chiến lược, quy hoạch và tài nguyên công nghệ → CN | CN.1
- F.02 Nghiên cứu lựa chọn và thử nghiệm công nghệ → CN | CN.2–3
- F.03 Chỉ tiêu chất lượng kỹ thuật hạ tầng → CN | CN.4
- F.04 Chiến lược dữ liệu lớn → CN | CN.5
- F.05 Quản trị dữ liệu, prototype và ứng dụng dữ liệu (lịch sử 2023) → CN (chỉ trong phạm vi CN.5 mới) | CN.5 (gần nhất); CN.5 cũ (LS)
- F.06 Chuyển đổi số và hệ thống CNTT nội bộ → CN | CN.6
- F.07 An ninh, an toàn thông tin kỹ thuật → CN | CN.7
- F.08 Giấy phép chuyên ngành về mạng, hạ tầng và công nghệ → CN | CN.8
- P.01 Nghiên cứu, làm chủ công nghệ lõi trí tuệ nhân tạo → VNPTAI | VNPTAI.2
- P.02 Công bố khoa học, sáng chế và nghiên cứu AI → VNPTAI | VNPTAI.4
- P.03 Hệ sinh thái nghiên cứu, chuyển giao và đối tác AI → VNPTAI | VNPTAI.3, 9
- P.04 Định hướng R&D và quản lý KHCN cấp Tập đoàn → RD ⚠ | RD.1–2 ⚠
- P.05 Quản lý chuyển giao công nghệ và sở hữu trí tuệ R&D → RD ⚠ | RD.3–4 ⚠
- P.06 Quản lý nhiệm vụ Quỹ phát triển khoa học và công nghệ → RD ⚠ | RD.7 ⚠
- P.07 Nghiên cứu và ứng dụng công nghệ mới trong SXKD → RD ⚠ | RD.8 ⚠
- P.08 Phát triển và sản xuất thiết bị VT-CNTT, điện tử → TECH | TECH.2
- P.09 Nghiên cứu sản phẩm mẫu và PoC trước khi chuyển giao nhiệm vụ AI (lịch sử) → VNPTAI (phần AI); phần khác: Trình lãnh đạo | VNPTAI.1; VNPTIT (LS)
- P.10 Phát triển, tiếp nhận công nghệ cho giải pháp số chuyên ngành → VNPTIT | VNPTIT.3.8
- P.11 Quản lý sáng kiến và chất lượng nghiên cứu cấp VNPT-IT → VNPTIT | VNPTIT.7.3
- S.01 Nền tảng dịch vụ số cá nhân, hộ gia đình và truyền hình → MEDIA | MEDIA.1
- S.02 Dịch vụ tài chính số, thanh toán và Mobile Money → MEDIA | MEDIA.2
- S.03 Nội dung số, truyền thông, quảng cáo, xuất bản → MEDIA | MEDIA.3
- S.04 Hệ sinh thái sản phẩm SaaS cho thị trường Mass → VNPTIT | VNPTIT.2.2
- S.05 Tư vấn thiết kế giải pháp CNTT tích hợp ngoài nhóm chuyên ngành → VNPTIT | VNPTIT.2.3
- S.06 Giải pháp Chính phủ số → VNPTIT | VNPTIT.3.1
- S.07 Giải pháp Hành chính số → VNPTIT | VNPTIT.3.2
- S.08 Giải pháp Y tế số → VNPTIT | VNPTIT.3.3
- S.09 Giải pháp Giáo dục số → VNPTIT | VNPTIT.3.4
- S.10 Giải pháp Đất đai và Tài nguyên môi trường → VNPTIT | VNPTIT.3.5
- S.11 Giải pháp Dữ liệu số Đa ngành → VNPTIT | VNPTIT.3.6
- S.12 Hệ sinh thái nông nghiệp số → VNPTIT | VNPTIT.3.7
- S.13 Nền tảng, giải pháp, SPDV AI cho ngành và khách hàng → VNPTAI | VNPTAI.8
- S.14 Giải pháp chuyển đổi số nội bộ Tập đoàn → VNPTIT | VNPTIT.6
- X.01 Sản xuất và kinh doanh cáp quang, phụ kiện → FOCAL | FOCAL.3
- X.02 Kinh doanh vật tư, thiết bị viễn thông và sản phẩm liên quan → FOCAL | FOCAL.4
- X.03 Quản trị vốn và quyền chủ sở hữu tại FOCAL → FOCAL | FOCAL.2
- X.04 Công nghệ công nghiệp và thiết bị thông tin → TECH | TECH.2–6
- X.05 Quản trị theo mô hình công ty cổ phần → TECH | TECH.7
- X.06 Bệnh viện quản lý dự án và nguồn lực → BVBD | BVBD.7
- X.07 Quản lý, sử dụng tài sản, nguồn lực và đầu tư ở đơn vị hạch toán phụ thuộc → Đơn vị chủ quản tài sản (MEDIA / VNP / VNPTI / VTT) | MEDIA.8; VNP.8; VNPTI.8; VTT.10

### Khối 2: Vận hành

#### 4.3. Hạng mục 03: Kinh doanh, thương hiệu và quan hệ khách hàng (30 mảng)
- C.01 Truyền thông nội bộ Tập đoàn → TT | TT.1
- C.02 Quan hệ báo chí, truyền hình và khủng hoảng truyền thông → TT | TT.2
- C.03 Truyền thông, quảng bá hình ảnh thương hiệu → TT | TT.3
- C.04 Truyền thông Tập đoàn trên mạng xã hội → TT | TT.4
- C.05 Quản lý thương hiệu Tập đoàn và sản phẩm trọng điểm → TT | TT.5
- C.06 Công tác phát ngôn và bài phát biểu có báo chí → TT | TT.6
- O.01 Điều hành kinh doanh dịch vụ viễn thông và dịch vụ số nhóm A toàn quốc → VNP | VNP.1, 3
- O.02 Chính sách, gói cước và quy trình nghiệp vụ kinh doanh → VNP | VNP.2
- O.03 Tập khách hàng doanh nghiệp lớn, trung ương của dịch vụ VT/nhóm A → VNP | VNP.5
- O.04 Kinh doanh các sản phẩm dựa trên nền tảng dữ liệu Tập đoàn → VNP | VNP.4
- O.05 Kinh doanh toàn trình dịch vụ số doanh nghiệp nhóm B, C và Hightech → VNPTIT | VNPTIT.1.1
- O.06 Mô hình kinh doanh SaaS/Mass theo chuỗi sản phẩm → VNPTIT (phát triển sản phẩm) | VNPTIT.2.1; VNP.7
- O.07 Điều hành, kinh doanh hệ sinh thái an toàn thông tin → VNPTIT | VNPTIT.5.4
- O.08 Điều hành, kinh doanh hệ sinh thái điện toán đám mây → VNPTIT | VNPTIT.4.6
- O.09 Điều hành, kinh doanh hệ sinh thái nông nghiệp số → VNPTIT | VNPTIT.3.7
- O.10 Phát triển và kinh doanh dịch vụ số cá nhân, hộ gia đình → MEDIA | MEDIA.1
- O.11 Kinh doanh, xúc tiến và chăm sóc khách hàng quốc tế → VNPTI | VNPTI.1
- O.12 Kinh doanh các sản phẩm, dịch vụ AI → VNPTAI | VNPTAI.5
- V.01 Tổ chức kinh doanh SPDV viễn thông và CNTT địa bàn → VTT | VTT.1
- V.02 Kinh doanh quảng cáo, cho thuê tài sản và hạ tầng sẵn có → VTT | VTT.2
- V.03 Kinh doanh, xuất nhập khẩu, phân phối vật tư/thiết bị → VTT | VTT.3
- V.04 Quản lý, sửa chữa và cung cấp mạng ngoại vi địa bàn → VTT | VTT.4
- V.05 Lắp đặt và bảo đảm dịch vụ khách hàng địa bàn → VTT | VTT.6
- V.06 Phục vụ thông tin Đảng, Chính phủ và địa phương → VTT | VTT.8
- V.07 Quan hệ với chính quyền và cơ quan nhà nước địa phương → VTT | VTT.9
- V.08 Hạch toán phụ thuộc, sử dụng tài sản và nguồn lực → VTT | VTT.10
- V.09 Quyền tổ chức và sử dụng lao động tại địa bàn → VTT | VTT.11
- V.10 Tài chính kế toán và quản lý vốn địa bàn → VTT | VTT.12
- V.11 Quan hệ phối hợp kinh doanh với các đơn vị trong Tập đoàn → VTT | VTT.13
- V.12 Cơ chế kiểm tra, giám sát, báo cáo địa bàn → VTT | VTT.14

#### 4.4. Hạng mục 04: Cung cấp, vận hành và bảo đảm dịch vụ (31 mảng)
- Q.01 Quy hoạch, phát triển mạng lưới và hạ tầng viễn thông → VNPTNET | VNPTNET.1
- Q.02 Quản lý, khai thác, điều hành mạng viễn thông toàn quốc → VNPTNET | VNPTNET.2
- Q.03 Phát triển, xây dựng, tối ưu, bảo dưỡng hệ thống mạng → VNPTNET | VNPTNET.3
- Q.04 Quản lý nguồn lực mạng và cung cấp hạ tầng kết nối → VNPTNET | VNPTNET.4
- Q.05 Dịch vụ dung lượng và kết nối qua cáp biển quốc tế → VNPTNET | VNPTNET.5
- Q.06 POP Internet quốc tế của VNPT → VNPTNET | VNPTNET.6
- Q.07 Kết nối quốc tế và POP của VNPT-I → VNPTI | VNPTI.4
- Q.08 Kinh doanh dịch vụ vệ tinh VINASAT → VNPTI | VNPTI.2; VNPTNET.2
- Q.09 Phát triển hạ tầng, mạng ngoại vi tại địa bàn → VTT | VTT.4
- Q.10 Vận hành hệ thống truyền dẫn và IPCC trên cơ sở hợp đồng nội bộ → VTT | VTT.5; VNPTNET.4
- R.01 Quản trị vận hành cơ sở vật chất trung tâm dữ liệu IDC → VNPTIT | VNPTIT.4.1
- R.02 Chiến lược, kiến trúc và chính sách hệ sinh thái Cloud → VNPTIT | VNPTIT.4.2
- R.03 Thiết kế, vận hành và tối ưu hạ tầng Cloud → VNPTIT | VNPTIT.4.3
- R.04 Nghiệp vụ tính cước, tài khoản và thanh toán dịch vụ Cloud → VNPTIT | VNPTIT.4.4
- R.05 Dịch vụ bảo mật và hỗ trợ kỹ thuật Cloud → VNPTIT | VNPTIT.4.5
- R.06 Hạ tầng dữ liệu lớn, Data Lake theo chức năng VNPT-Media → MEDIA | MEDIA.6
- R.07 Chiến lược, quy hoạch và tư vấn kiến trúc ATTT → VNPTIT | VNPTIT.5.1
- R.08 Vận hành giám sát ATTT và ứng cứu sự cố → VNPTIT | VNPTIT.5.2
- R.09 Nghiên cứu, tích hợp và cung cấp giải pháp ATTT khách hàng → VNPTIT | VNPTIT.5.3
- R.10 Quản trị dữ liệu, chuyển đổi số của VNPT-Media → MEDIA | MEDIA.5
- R.11 Hạ tầng AI và bảo mật giải pháp AI → VNPTAI | VNPTAI.10
- T.01 Tư vấn chuyển đổi số cho Chính phủ/Bộ/ngành/DN lớn → VNPTIT | VNPTIT.1.2
- T.02 Kinh doanh và triển khai dự án giải pháp CNTT quy mô lớn → VNPTIT | VNPTIT.1.3
- T.03 Hướng dẫn và hỗ trợ kinh doanh dự án ở địa bàn → VNPTIT | VNPTIT.1.4
- T.04 CRM và chăm sóc khách hàng dự án giải pháp → VNPTIT | VNPTIT.1.5
- T.05 Hỗ trợ kỹ thuật trước bán và sau bán cho giải pháp số → VNPTIT | VNPTIT.3.9
- T.06 Tổ chức quản lý, đấu thầu, triển khai dự án đầu tư VNPT-IT → VNPTIT | VNPTIT.7.1
- T.07 Triển khai giải pháp AI và hỗ trợ vận hành khách hàng → VNPTAI | VNPTAI.8
- T.08 Cung cấp dịch vụ viễn thông, lắp đặt và bảo trì tại địa bàn → VTT | VTT.6
- T.09 Đảm bảo chất lượng dịch vụ viễn thông tại địa bàn → VTT | VTT.7
- T.10 Quản lý chất lượng sản phẩm CNTT và SLA/OLA → VNPTIT | VNPTIT.7.2

#### 4.5. Hạng mục 05: Đối soát, thanh toán và nghiệp vụ viễn thông quốc tế (7 mảng)
- U.01 Đối soát cước và lưu lượng viễn thông với doanh nghiệp khác → VNPTIT | VNPTIT.8.1
- U.02 Đối soát và thông báo dữ liệu với đối tác dịch vụ → VNPTIT | VNPTIT.8.2
- U.03 Thanh toán tập trung, thanh toán nội bộ → VNPTIT | VNPTIT.8.3
- U.04 Hệ thống CNTT phục vụ đối soát, thanh khoản → VNPTIT | VNPTIT.8.4
- U.05 Cache quốc tế và hợp tác nhà khai thác → VNPTI | VNPTI.3
- U.06 Giao dịch mua, bán và hoán đổi lưu lượng quốc tế → VNPTI | VNPTI.5
- U.07 Đại diện vốn và văn phòng nước ngoài của VNPT-I → VNPTI | VNPTI.6–7

### Khối 3: Quản trị doanh nghiệp

#### 4.6. Hạng mục 06: Tài chính, đầu tư và quản lý tài sản (19 mảng)
- E.01 Kế hoạch đầu tư, mua sắm và vốn → KHDT | KHDT.1.4
- E.02 Thẩm định thủ tục và dự án đầu tư → KHDT | KHDT.2
- E.03 Thẩm định phương án kinh doanh và đặt hàng sản phẩm số → KHDT | KHDT.2
- E.04 Quản lý vốn góp và danh mục vốn đầu tư → KHDT (phương án đầu tư) | KHDT.1.4; KTTC.4–5 ⚠
- E.05 Giám sát và đánh giá hiệu quả đầu tư → KHDT (hiệu quả đầu tư) | KHDT.1.4; KTTC.4 ⚠
- E.06 Quản lý tài sản đất đai và mặt bằng làm việc → KHDT (cấp Tập đoàn) | KHDT.4; VP.5
- E.07 Chương trình viễn thông công ích → KHDT | KHDT.5; KTTC.4 ⚠
- E.08 Định mức kinh tế kỹ thuật → KHDT | KHDT.6
- E.09 Tái cơ cấu và hiệu quả danh mục đầu tư tài chính → Trình lãnh đạo | TCCL.2.4–2.9 (LS); KHDT.1.4 (gần nhất)
- E.10 Phối hợp giám sát, đánh giá hiệu quả chương trình, dự án đầu tư → KHDT | KHDT.1.4; CL.8 ⚠
- H.01 Kế toán, thống kê và quản lý tài chính → KTTC ⚠ | KTTC.1 ⚠
- H.02 Cơ chế tài chính, hóa đơn, thuế và quyết toán → KTTC ⚠ | KTTC.2 ⚠
- H.03 Điều hành dòng tiền và nguồn lực tài chính → KTTC ⚠ | KTTC.1 ⚠
- H.04 Quản lý vốn và vốn góp của Tập đoàn → KTTC ⚠ | KTTC.4–5 ⚠
- H.05 Kế toán giá thành và quản trị rủi ro tài chính → KTTC ⚠ | KTTC.6–7 ⚠
- H.06 Báo cáo tài chính, quyết toán và báo cáo thống kê → KTTC ⚠ | KTTC.8 ⚠; KSNB.2
- H.07 Kế toán, tài chính khối Cơ quan Tập đoàn → VP | VP.4
- H.08 Chiến lược tài chính và đầu tư tài chính (lịch sử) → Trình lãnh đạo | TCCL.2.1–2.9 (LS)
- H.09 Hướng dẫn tổ chức bộ máy kế toán trong Tập đoàn → KTTC ⚠ | KTTC.3 ⚠

#### 4.7. Hạng mục 07: Tổ chức, nhân lực, đào tạo và dịch vụ hỗ trợ (24 mảng)
- I.01 Chiến lược tổ chức và phát triển nhân lực → NL | NL.1
- I.02 Mô hình tổ chức, điều lệ, chức năng nhiệm vụ → NL | NL.2
- I.03 Quản lý và quy hoạch cán bộ → NL | NL.3
- I.04 Tuyển dụng, đào tạo và phát triển năng lực → NL (chính sách, giám sát) | NL.4; PTNNL.1, 6
- I.05 Tổ chức lao động, vị trí việc làm và đánh giá nhân sự → NL | NL.5
- I.06 Tiền lương, chính sách lao động và phúc lợi → NL | NL.6
- I.07 An toàn vệ sinh lao động và y tế người lao động → NL | NL.6
- I.08 Văn hóa doanh nghiệp → NL | NL.6
- I.09 Tổ chức nhân sự và chính sách tại Cơ quan Tập đoàn → NL | NL.7
- I.10 Đánh giá hiệu quả tổ chức và chính sách nhân lực → NL | NL.8
- I.11 Thi đua, khen thưởng và sáng kiến (lịch sử) → Trình lãnh đạo | CL.7 (LS); NL.6 (gần nhất)
- W.01 Khám chữa bệnh, cấp cứu và chăm sóc sức khỏe → BVBD | BVBD.1
- W.02 Y tế dự phòng, y học lao động và bệnh nghề nghiệp → BVBD | BVBD.2
- W.03 Nghiên cứu khoa học và hợp tác y tế → BVBD | BVBD.4
- W.04 Đào tạo, thực hành và hỗ trợ tuyến dưới → BVBD | BVBD.3
- W.05 Quản lý nhà thuốc, vật tư y tế và hợp tác bệnh viện → BVBD | BVBD.5
- W.06 Tổ chức tuyển dụng và tạo nguồn tuyển dụng cho VNPT → PTNNL | PTNNL.6
- W.07 Đào tạo và phát triển nhân lực AI chiến lược → VNPTAI | VNPTAI.7
- W.08 Đào tạo, bồi dưỡng nghiệp vụ và phát triển năng lực nhân sự VNPT → PTNNL | PTNNL.1
- W.09 Đào tạo ngắn hạn, chứng chỉ và dịch vụ đào tạo cho thị trường → PTNNL | PTNNL.2
- W.10 Phát triển nội dung, hình thức và kế hoạch đào tạo → PTNNL | PTNNL.3
- W.11 Nghiên cứu khoa học và đổi mới công nghệ hỗ trợ đào tạo → PTNNL | PTNNL.4
- W.12 Tổ chức hợp đồng, chất lượng và phối hợp triển khai đào tạo → PTNNL | PTNNL.5
- W.13 Quản trị nguồn lực, tài chính, tài sản và đầu tư phục vụ đào tạo → PTNNL | PTNNL.7

#### 4.8. Hạng mục 08: Điều hành, chất lượng, kiểm soát và tuân thủ (31 mảng)
- G.01 Chính sách và hệ thống quản lý chất lượng doanh nghiệp → CL ⚠ | CL.1–2 ⚠
- G.02 Quy trình nghiệp vụ và cải tiến quy trình → CL ⚠ | CL.5 ⚠
- G.03 Quản trị rủi ro doanh nghiệp → CL ⚠ | CL.3 ⚠
- G.04 Giám sát chất lượng và hiệu quả hoạt động → CL ⚠ | CL.6 ⚠
- J.01 Công tác pháp chế, pháp luật và góp ý văn bản → PCTT | PCTT.2
- J.02 Thẩm định pháp lý văn bản, thỏa thuận và hợp đồng → PCTT | PCTT.2
- J.03 Cơ chế xác lập, bảo vệ và đăng ký quyền sở hữu trí tuệ → PCTT | PCTT.2; CLSP.9
- J.04 Kiểm tra, giám sát tuân thủ và thực hiện kết luận → PCTT | PCTT.3
- J.05 Phòng chống tham nhũng, tiết kiệm, chống lãng phí → PCTT | PCTT.4
- J.06 Tiếp dân, đơn thư, khiếu nại, tố cáo → PCTT | PCTT.5
- J.07 Tranh chấp và bảo vệ quyền lợi hợp pháp → PCTT | PCTT.6
- J.08 Nghiệp vụ pháp lý về an ninh mạng và bảo vệ bí mật → PCTT | PCTT.7
- K.01 Kiểm soát nội bộ và giám sát thực hiện quyền quản lý → KSNB | KSNB.1
- K.02 Thẩm định báo cáo trình Hội đồng thành viên → KSNB | KSNB.2
- K.03 Quản trị rủi ro theo chức năng Hội đồng thành viên → KSNB | KSNB.3
- K.04 Kiểm toán nội bộ → KSNB | KSNB.4
- K.05 Đầu mối nghiệp vụ đối với Kiểm soát viên → KSNB | KSNB.5–6
- M.01 Tổng hợp, giám sát các chỉ đạo của lãnh đạo → VP | VP.2
- M.02 Lịch làm việc, hội nghị và chương trình công tác lãnh đạo → VP | VP.2
- M.03 Báo cáo tổng hợp và đôn đốc nhiệm vụ → VP | VP.2
- M.04 Đối ngoại, đón tiếp đoàn khách cấp cao → VP | VP.3
- M.05 Cơ sở vật chất và điều kiện làm việc Cơ quan Tập đoàn → VP | VP.5
- M.06 Lễ tân, khánh tiết, hậu cần, phương tiện và y tế → VP | VP.6
- M.07 Quốc phòng, an ninh cơ sở và phòng cháy chữa cháy → VP | VP.7
- M.08 Văn thư, con dấu và lưu trữ → VP | VP.8
- M.09 Lịch sử và truyền thống doanh nghiệp → VP | VP.9
- N.01 Rủi ro chuyên môn tại từng Ban → Ban phụ trách lĩnh vực | KHDT.7; CLSP.10; PTTT.7; TT.7; CN.9; HTQT.7; NL.9; PCTT.8; KTTC.7 ⚠
- N.02 Quy định, quy trình phối hợp theo chuyên môn → Ban phụ trách lĩnh vực | KHDT.9; CLSP.12; PTTT.9; TT.9; CN.11; HTQT.9; NL.11; PCTT.10; KTTC.9 ⚠; CL.10 ⚠; VP.11
- N.03 Báo cáo quản trị định kỳ, đột xuất theo từng lĩnh vực → Ban phụ trách lĩnh vực (không suy ra thẩm quyền báo cáo toàn Tập đoàn) | KHDT.8; CLSP.11; PTTT.8; TT.8; CN.10; HTQT.8; NL.10; PCTT.9; VP.10; KTTC.8 ⚠; CL.9 ⚠
- Y.11 Báo cáo và quan hệ quản lý của Viễn thông tỉnh/thành phố → VTT | VTT.14
- Y.12 Trách nhiệm phối hợp R&D và quản trị tài sản nghiên cứu → RD ⚠ | RD.6, 9 ⚠

## 6. Vùng chồng lấn và quy tắc phân xử


- **Chiến lược**: Chiến lược phát triển **tổng thể Tập đoàn** → KHDT. Chiến lược **SPDV, danh mục** → CLSP. Chiến lược **hạ tầng, công nghệ, dữ liệu lớn** → CN. Chiến lược **thị trường nước ngoài, đầu tư ra nước ngoài** → HTQT. VP chỉ góp ý (Phối hợp), không làm Xử lý chính. TCCL không chọn
- **Báo cáo tổng hợp**: Báo cáo **kế hoạch/kết quả SXKD, đầu tư** theo kỳ, giao ban toàn quốc, báo cáo cơ quan nhà nước về kế hoạch → KHDT. **Đôn đốc thực hiện chỉ đạo**, báo cáo công việc tuần/tháng, báo cáo phục vụ Lãnh đạo dự họp → VP. Báo cáo **chuyên đề** → Ban phụ trách lĩnh vực
- **Nghiên cứu thị trường**: Toàn Tập đoàn, phục vụ phát triển thị trường chung → PTTT. Theo **một SPDV cụ thể** → CLSP, PTTT phối hợp
- **Giám sát kinh doanh, hiệu quả**: **Chương trình, chính sách kinh doanh** tại đơn vị → PTTT. **Hiệu quả SXKD tổng thể** theo kế hoạch → KHDT. **Hiệu quả từng SPDV** → CLSP. KPI địa bàn, chất lượng bán hàng → CL ⚠ (nếu CL chưa xác nhận hiệu lực → PTTT, "(gần nhất)")
- **Truyền thông, thương hiệu**: Thương hiệu Tập đoàn và SPDV trọng điểm, báo chí, khủng hoảng, phát ngôn → TT. Tài trợ, an sinh, quảng bá phục vụ kinh doanh → PTTT. **Kinh doanh** dịch vụ quảng cáo, nội dung → MEDIA. Thương hiệu riêng của đơn vị (vd VNPT AI) → đơn vị đó, TT Phối hợp
- **Sở hữu trí tuệ**: **Thủ tục đăng ký, bảo hộ, tranh chấp** → PCTT. Quản lý SHTT **gắn SPDV trong danh mục** → CLSP. Sáng chế, hồ sơ kỹ thuật **của đơn vị** → đơn vị chủ sở hữu, PCTT Phối hợp thủ tục
- **An toàn thông tin**: **Chỉ đạo, điều hành ATTT toàn Tập đoàn** → CN. **Làm việc với Bộ Công an**, cơ quan hữu quan; lộ lọt bí mật; khủng bố; trộm cước → PCTT. **Sự cố, giám sát kỹ thuật, ứng cứu** → VNPTIT. Hệ thống **của đơn vị** → đơn vị đó, CN Phối hợp. Kinh doanh SPDV ATTT → VNPTIT
- **Dữ liệu lớn**: **Chiến lược** dữ liệu lớn → CN. **Hạ tầng** Big Data/Data Lake → MEDIA. **Kinh doanh** sản phẩm dữ liệu Tập đoàn → VNP. **Giải pháp dữ liệu** cho khách hàng → VNPTIT. Chi tiết Data Governance cũ của CN là (LS)
- **Chuyển đổi số nội bộ**: **Chủ trương, khung, kế hoạch** chuyển đổi số → CN. **Xây dựng, triển khai hệ thống** → đơn vị được văn bản giao (VNPTIT hoặc MEDIA); chưa rõ → CN Xử lý chính, VNPTIT và MEDIA Phối hợp
- **Cloud và AI**: Hạ tầng, dịch vụ **Cloud chung** (kể cả AIaaS trên Cloud VNPT) → VNPTIT, VNPTAI Phối hợp phần mô hình. **Hạ tầng tính toán AI, nền tảng AI chuyên dụng** → VNPTAI. **Mọi nhiệm vụ AI** (nghiên cứu, PoC, sản phẩm) → VNPTAI, không giao VNPT-IT
- **Khách hàng doanh nghiệp lớn, Trung ương**: Theo **loại sản phẩm**: dịch vụ viễn thông, số nhóm A → VNP; giải pháp CNTT nhóm B, C, Hightech, dự án GOV/SOE → VNPTIT; SPDV AI → VNPTAI. **Điều phối nguồn lực tiếp cận** Chính phủ, Bộ ngành ở cấp Tập đoàn → PTTT
- **Hỗ trợ Viễn thông tỉnh bán hàng**: Giải pháp B/C → VNPTIT. Dịch vụ VT, số nhóm A, kênh bán → VNP. Thực hiện bán tại địa bàn → VTT Phối hợp
- **POP, cáp biển, dung lượng quốc tế**: **Hạ tầng, vận hành** cáp biển, POP Internet → VNPTNET. **Giao dịch thương mại** với nhà khai thác (cache, mua bán, hoán đổi dung lượng, thiết lập POP theo thỏa thuận) → VNPTI. Tài liệu nguồn yêu cầu **đối chiếu phân giao từng dự án**; không rõ → Trình lãnh đạo, nêu cả hai phương án
- **Hợp tác quốc tế, đối ngoại**: **Nội dung hợp tác**, tổ chức quốc tế → HTQT. **Hậu cần đón tiếp**, chuyến công tác của Lãnh đạo, lễ tân → VP, HTQT Phối hợp
- **Xuất nhập cảnh**: Thủ tục cho CBCNV khối Cơ quan và nhân sự diện Tập đoàn quản lý → HTQT, VP Phối hợp
- **Đầu tư, vốn góp**: **Phương án** góp, tăng giảm vốn; kế hoạch đầu tư → KHDT. **Kế toán vốn**, quyết toán → KTTC. **Đầu tư ra nước ngoài**: đề án, đàm phán, thủ tục → HTQT; thẩm định → KHDT. Giao dịch thuộc thẩm quyền HĐTV cần giám sát → KSNB Phối hợp. Tài liệu nguồn ghi "không hợp nhất thành một chủ trì" → tách theo nghiệp vụ
- **Thẩm định**: Thủ tục đầu tư, phương án kinh doanh → KHDT. **Pháp lý** văn bản, hợp đồng → PCTT. **Báo cáo trình HĐTV** (BCTC, xếp loại DN, quỹ lương) → KSNB
- **Kiểm tra, giám sát, kiểm toán**: Theo yêu cầu **HĐTV**, kiểm toán nội bộ → KSNB. **Thanh tra, kiểm tra tuân thủ pháp luật**, thực hiện kết luận của cơ quan nhà nước, bản án → PCTT. **Đôn đốc** thực hiện chỉ đạo nội bộ của HĐTV/Tổng Giám đốc → VP
- **Quản trị rủi ro**: **Khung, thường trực** quản trị rủi ro doanh nghiệp → CL ⚠. **Thẩm định rủi ro trọng yếu cho HĐTV** → KSNB. Rủi ro **trong một lĩnh vực** → Ban phụ trách lĩnh vực
- **Chất lượng**: **Chỉ tiêu kỹ thuật hạ tầng** → CN. **Chất lượng mạng, dịch vụ viễn thông toàn quốc** → VNPTNET. **SLA/OLA sản phẩm CNTT** → VNPTIT. Chất lượng **tại một địa bàn** → VTT. **Tiêu chuẩn hiệu quả dịch vụ** trong danh mục → CLSP. Hệ thống quản lý chất lượng doanh nghiệp → CL ⚠
- **Đào tạo, tuyển dụng**: **Chính sách, chương trình, giám sát** đào tạo và tuyển dụng → NL. **Tổ chức lớp, tạo nguồn tuyển dụng** → PTNNL. Nhân lực AI → VNPTAI. Đào tạo cán bộ y tế → BVBD
- **Y tế, ATVSLĐ**: **Chính sách**, mạng lưới y tế, ATVSLĐ toàn Tập đoàn → NL. **Y tế Cơ quan Tập đoàn** → VP. **Khám chữa bệnh**, y tế dự phòng, bệnh nghề nghiệp → BVBD
- **Nhà đất, mặt bằng**: Quỹ đất **cấp Tập đoàn** → KHDT. Nhà đất **khối Cơ quan** được giao → VP. Tài sản, đất đai **tại địa bàn** → VTT, KHDT Phối hợp
- **Kế toán, tài chính**: **Toàn Tập đoàn** → KTTC ⚠. **Riêng Cơ quan Tập đoàn** → VP
- **Thi đua khen thưởng, sáng kiến**: Cấp Tập đoàn → Trình lãnh đạo (nguồn đánh dấu lịch sử), phương án: CL ⚠ hoặc NL "(gần nhất)". Sáng kiến **trong một đơn vị** → đơn vị đó
- **Quy trình nghiệp vụ**: Quy trình **của một lĩnh vực** → Ban phụ trách lĩnh vực. Quy trình **liên lĩnh vực**, chuẩn hóa toàn Tập đoàn → CL ⚠; nếu CL chưa xác nhận hiệu lực → Trình lãnh đạo
- **Viễn thông công ích**: **Chương trình, nghĩa vụ** công ích → KHDT. **Thanh quyết toán kinh phí** → KTTC ⚠. Thực hiện tại địa bàn → VTT Phối hợp
- **Hạ tầng tại địa bàn**: Việc **trong một tỉnh** (mạng ngoại vi, truyền dẫn nội tỉnh, lắp đặt) → VTT. **Liên tỉnh, toàn quốc**, điều phối hợp đồng nội bộ → VNPTNET, VTT Phối hợp

**Quy tắc chung khi vẫn còn mơ hồ**
1. Văn bản yêu cầu **báo cáo tổng hợp chung toàn Tập đoàn**: báo cáo kế hoạch/kết quả SXKD, đầu tư → KHDT (KHDT.8); báo cáo tình hình thực hiện chỉ đạo, công việc tuần/tháng → VP (VP.2); các Ban, đơn vị phối hợp cung cấp số liệu. Báo cáo **chuyên đề** (pháp chế, ATTT, thương hiệu, nhân lực…) thì Ban phụ trách lĩnh vực đó xử lý chính, không áp quy tắc này.
2. Văn bản **chỉ đạo chung "các đơn vị"** (của Bộ ngành gửi Tập đoàn, hoặc Lãnh đạo Tập đoàn ban hành) → Ban phụ trách lĩnh vực của nội dung chỉ đạo xử lý chính (đầu mối đôn đốc, tổng hợp); các đơn vị phải thực hiện là Phối hợp; đơn vị chỉ cần nắm thông tin là Xem để biết. "Các đơn vị" trong văn bản của Tập đoàn gồm các Ban Cơ quan Tập đoàn và đơn vị thành viên; không tự mở rộng tới phòng, ban nội bộ của đơn vị thành viên.
3. Văn bản về **quy trình nội bộ** của một lĩnh vực → Ban phụ trách lĩnh vực đó xử lý chính (N.02); quy trình nghiệp vụ liên lĩnh vực → xem dòng "Quy trình nghiệp vụ" ở bảng trên.
4. Việc **nhiều địa bàn**: mỗi Viễn thông tỉnh liên quan là Phối hợp cho phần việc tại địa bàn mình; Xử lý chính là đơn vị điều phối được văn bản chỉ định, nếu không có → đơn vị chuyên ngành phụ trách theo chức năng (VNPTNET, VNPTIT, VNP…). Không tự suy ra một Viễn thông tỉnh chủ trì.
5. Căn cứ duy nhất khớp là **(LS)** → Trình lãnh đạo. Căn cứ **⚠** → được chọn, độ tin cậy tối đa Trung bình, ghi lưu ý.
6. Văn bản cần phân tiếp **trong nội bộ một đơn vị thành viên** → ngoài phạm vi tài liệu; dừng ở cấp đơn vị đó và ghi ở phần Lưu ý.
7. Không xác định được → vai trò "Trình lãnh đạo", độ tin cậy "Thấp", nêu 2 phương án khả dĩ nhất.

### Mã Viễn thông tỉnh/thành phố

VT-AGG Viễn thông An Giang; VT-BNH Viễn thông Bắc Ninh; VT-CBG Viễn thông Cao Bằng; VT-CMU Viễn thông Cà Mau; VT-CTO Viễn thông Cần Thơ; VT-DBN Viễn thông Điện Biên; VT-DLC Viễn thông Đắk Lắk; VT-DNG Viễn thông Đà Nẵng; VT-DNI Viễn thông Đồng Nai; VT-DTP Viễn thông Đồng Tháp; VT-GLI Viễn thông Gia Lai; VT-HCM Viễn thông Thành phố Hồ Chí Minh; VT-HNI Viễn thông Hà Nội; VT-HPG Viễn thông Hải Phòng; VT-HTH Viễn thông Hà Tĩnh; VT-HUE Viễn thông Huế; VT-HYN Viễn thông Hưng Yên; VT-KHA Viễn thông Khánh Hòa; VT-LCI Viễn thông Lào Cai; VT-LCU Viễn thông Lai Châu; VT-LDG Viễn thông Lâm Đồng; VT-NAN Viễn thông Nghệ An; VT-NBH Viễn thông Ninh Bình; VT-PTO Viễn thông Phú Thọ; VT-QNH Viễn thông Quảng Ninh; VT-QNI Viễn thông Quảng Ngãi; VT-QTI Viễn thông Quảng Trị; VT-SLA Viễn thông Sơn La; VT-THA Viễn thông Thanh Hóa; VT-TNH Viễn thông Tây Ninh; VT-TNN Viễn thông Thái Nguyên; VT-TQG Viễn thông Tuyên Quang; VT-VLG Viễn thông Vĩnh Long. Viễn thông Lạng Sơn chưa có quy chế nguồn.
