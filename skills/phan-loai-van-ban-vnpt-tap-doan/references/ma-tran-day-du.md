# Ma trận đầy đủ 209 mảng (từ khóa nhận diện, phối hợp thường gặp)

Đọc khi hai mảng cùng khớp mà chỉ mục trong SKILL.md chưa đủ để chọn.

## 4. Ma trận phân loại theo 3 khối, 8 hạng mục (lĩnh vực → vai trò)

> **Chuẩn phân cấp** theo "Tổng quan công việc, chức năng và nhiệm vụ hệ thống Tập đoàn VNPT" ver4: **Khối hoạt động → Hạng mục công việc (01–08) → Mảng công việc** (mã `A.01` … `Y.12`, 209 mảng). Phân loại theo thứ tự: chọn hạng mục ở bảng 4.0, rồi so khớp cột "Từ khóa nhận diện" của các mảng trong hạng mục đó (một văn bản có thể thuộc nhiều mảng, nhiều hạng mục). Mã mảng giữ nguyên như bản cũ; chữ cái đầu mã không còn là tên nhóm. Cột "Phối hợp thường gặp" là gợi ý, chỉ gán khi nội dung văn bản thực sự liên quan. "VTT" = Viễn thông tỉnh/thành phố của đúng địa bàn phát sinh việc.

### 4.0. Khung phân loại tổng thể

| Khối hoạt động | Hạng mục công việc | Phạm vi bao quát | Số mảng | Mã mảng |
|---|---|---|---|---|
| Khối 1: Chiến lược, hạ tầng và sản phẩm | 01. Chiến lược, thị trường và danh mục sản phẩm, dịch vụ | Xây dựng định hướng phát triển, kế hoạch SXKD; nghiên cứu thị trường trong và ngoài nước; chiến lược danh mục sản phẩm và hoạt động hợp tác, đầu tư quốc tế. | 27 | A.01–A.07; B.01–B.05; D.01–D.07; L.01–L.08 |
| Khối 1: Chiến lược, hạ tầng và sản phẩm | 02. Phát triển công nghệ, sản phẩm và năng lực hạ tầng | Nghiên cứu, làm chủ và chuyển giao công nghệ; phát triển sản phẩm, nền tảng số, dịch vụ số; quy hoạch công nghệ, sản xuất và các năng lực kỹ thuật. | 40 | F.01–F.08; P.01–P.11; S.01–S.14; X.01–X.07 |
| Khối 2: Vận hành | 03. Kinh doanh, thương hiệu và quan hệ khách hàng | Truyền thông, phát triển thị trường, marketing, kênh bán, chính sách thương mại, chăm sóc khách hàng và hoạt động SXKD địa bàn. | 30 | C.01–C.06; O.01–O.12; V.01–V.12 |
| Khối 2: Vận hành | 04. Cung cấp, vận hành và bảo đảm dịch vụ | Kết nối, quản lý hạ tầng mạng, Cloud/IDC, an toàn thông tin; triển khai dự án, hỗ trợ kỹ thuật và bảo đảm dịch vụ. | 31 | Q.01–Q.10; R.01–R.11; T.01–T.10 |
| Khối 2: Vận hành | 05. Đối soát, thanh toán và nghiệp vụ viễn thông quốc tế | Đối soát, thanh khoản, thanh toán, lưu lượng, kinh doanh kết nối quốc tế và nhiệm vụ quản trị nghiệp vụ liên quan. | 7 | U.01–U.07 |
| Khối 3: Quản trị doanh nghiệp | 06. Tài chính, đầu tư và quản lý tài sản | Kế hoạch đầu tư, dự án, mua sắm, thẩm định; kế toán, tài chính, vốn, tài sản, thanh quyết toán và giám sát hiệu quả. | 19 | E.01–E.10; H.01–H.09 |
| Khối 3: Quản trị doanh nghiệp | 07. Tổ chức, nhân lực, đào tạo và dịch vụ hỗ trợ | Tổ chức bộ máy, nhân lực, lao động; đào tạo, tuyển dụng, y tế, chăm sóc sức khỏe và công tác phục vụ được giao. | 24 | I.01–I.11; W.01–W.13 |
| Khối 3: Quản trị doanh nghiệp | 08. Điều hành, chất lượng, kiểm soát và tuân thủ | Tổng hợp điều hành, Văn phòng, quản trị chất lượng, quy trình, rủi ro, pháp chế, thanh tra, kiểm toán và phối hợp đơn vị. | 31 | G.01–G.04; J.01–J.08; K.01–K.05; M.01–M.09; N.01–N.03; Y.11–Y.12 |

### Khối 1: Chiến lược, hạ tầng và sản phẩm

#### 4.1. Hạng mục 01: Chiến lược, thị trường và danh mục sản phẩm, dịch vụ (27 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| A.01 | Chiến lược phát triển chung của Tập đoàn | chiến lược phát triển Tập đoàn, tầm nhìn, định hướng phát triển, giám sát thực hiện chiến lược | KHDT | Các Ban; VP (góp ý) | KHDT.1.2 |
| A.02 | Kế hoạch sản xuất kinh doanh | kế hoạch SXKD, kế hoạch năm, giao kế hoạch, giao chỉ tiêu, kế hoạch trung hạn/dài hạn, đánh giá kết quả SXKD | KHDT | Các đơn vị thành viên; KTTC | KHDT.1.3 |
| A.03 | Cơ chế kinh tế và điều phối sản xuất kinh doanh | cơ chế kinh tế nội bộ, điều phối SXKD giữa các đơn vị, trình cơ quan nhà nước phê duyệt chính sách, kế hoạch | KHDT | KTTC; đơn vị liên quan | KHDT.1.1 |
| A.04 | Hệ thống BSC, OKR và chỉ số điều hành | BSC, OKR, chỉ số điều hành, phân rã chỉ tiêu, nguyên tắc phối hợp địa bàn, đánh giá phối hợp | KHDT | NL (giao việc, đánh giá NLĐ); CL ⚠ | KHDT.3; NL.5 |
| A.05 | Báo cáo điều hành, kế hoạch, giao ban | báo cáo kế hoạch SXKD tháng/quý/năm, báo cáo đầu tư, giao ban toàn quốc, báo cáo cơ quan nhà nước về kế hoạch | KHDT | Các đơn vị (số liệu); VP | KHDT.8 |
| A.06 | Giám sát hoạt động kinh doanh cấp Tập đoàn | giám sát kinh doanh, chương trình kinh doanh trọng điểm, giám sát chính sách kinh doanh tại đơn vị, khuyến nghị sau giám sát | PTTT | Đơn vị được giám sát | PTTT.1–3 |
| A.07 | Tham mưu về chiến lược, kế hoạch từ Văn phòng Tập đoàn | góp ý hồ sơ, đề án trình Lãnh đạo Tập đoàn | Ban chủ trì đề án (VP không làm Xử lý chính) | VP | VP.1 |
| B.01 | Nghiên cứu thị trường toàn Tập đoàn | nghiên cứu thị trường, khảo sát thị trường, thị phần, báo cáo thị trường viễn thông/dịch vụ số | PTTT | CLSP | PTTT.4 |
| B.02 | Nghiên cứu thị trường theo sản phẩm, dịch vụ | nghiên cứu thị trường sản phẩm, khảo sát nhu cầu một dịch vụ cụ thể | CLSP | PTTT; đơn vị kinh doanh SPDV | CLSP.2 |
| B.03 | Xúc tiến thị trường trong nước | xúc tiến với Chính phủ, Bộ ngành, UBND tỉnh, doanh nghiệp lớn; làm việc với địa phương về hợp tác | PTTT | VNP, VNPTIT, VTT | PTTT.5 |
| B.04 | Đàm phán, quản lý thỏa thuận kinh doanh trong nước | thỏa thuận hợp tác, hợp tác toàn diện với tỉnh/Bộ, đề án hợp tác liên kết, theo dõi sau ký | PTTT | PCTT (thẩm định); đơn vị được giao | PTTT.6 |
| B.05 | Hoạt động tài trợ, an sinh, quảng bá phục vụ kinh doanh | tài trợ, an sinh xã hội, từ thiện, ủng hộ, quảng bá sản phẩm phục vụ kinh doanh | PTTT | TT | PTTT.6 |
| D.01 | Chiến lược danh mục sản phẩm, dịch vụ | chiến lược danh mục sản phẩm, kế hoạch phát triển SPDV, điều chỉnh chiến lược sản phẩm | CLSP | Đơn vị chủ quản SPDV | CLSP.1; CLSP.5–7 |
| D.02 | Ý tưởng, cơ cấu và điều phối danh mục sản phẩm | ý tưởng sản phẩm mới, cấu trúc danh mục, điều phối SPDV chéo giữa đơn vị, sản phẩm trùng lặp | CLSP | Đơn vị liên quan | CLSP.3 |
| D.03 | Đánh giá khả thi và chuẩn hiệu quả dịch vụ | đánh giá khả thi SPDV, tiêu chuẩn hiệu quả dịch vụ, chính sách hỗ trợ dịch vụ | CLSP | CN (khả thi kỹ thuật); KHDT | CLSP.4 |
| D.04 | Hỗ trợ triển khai chiến lược kinh doanh sản phẩm | hỗ trợ đơn vị triển khai chiến lược sản phẩm, kế hoạch kinh doanh sản phẩm tại đơn vị | CLSP | Đơn vị kinh doanh | CLSP.6 |
| D.05 | Giám sát hiệu quả và vòng đời sản phẩm | hiệu quả sản phẩm, vòng đời sản phẩm, ngừng cung cấp dịch vụ, dừng sản phẩm | CLSP | Đơn vị chủ quản SPDV | CLSP.7–8 |
| D.06 | Dữ liệu danh mục và quyền sở hữu trí tuệ SPDV | dữ liệu danh mục SPDV, quyền SHTT của sản phẩm, bản quyền phần mềm sản phẩm | CLSP | PCTT (thủ tục đăng ký) | CLSP.9; PCTT.2 |
| D.07 | Chất lượng và trải nghiệm khách hàng | trải nghiệm khách hàng, chỉ số CX, bản đồ hành trình khách hàng, hệ thống quản lý chất lượng | CL ⚠ | VNP, VNPTIT (đơn vị cung cấp) | CL.2, 4, 6 ⚠ |
| L.01 | Hợp tác quốc tế song phương, đa phương | hợp tác quốc tế, song phương, đa phương, MOU với đối tác nước ngoài | HTQT | VP (đón đoàn) | HTQT.1 |
| L.02 | Tổ chức quốc tế và văn phòng đại diện nước ngoài | ITU, APT, tổ chức quốc tế, hội viên quốc tế, văn phòng đại diện Tập đoàn ở nước ngoài | HTQT | CN (nội dung kỹ thuật) | HTQT.2 |
| L.03 | Chiến lược, kế hoạch kinh doanh và đầu tư ở nước ngoài | thị trường nước ngoài, đầu tư ra nước ngoài, chiến lược quốc tế | HTQT | KHDT; VNPTI | HTQT.3 |
| L.04 | Điều phối nguồn lực kinh doanh quốc tế | điều phối hoạt động kinh doanh, đầu tư tại nước ngoài | HTQT | VNPTI | HTQT.4 |
| L.05 | Đàm phán dự án, đề án kinh doanh tại nước ngoài | đề án kinh doanh nước ngoài, đàm phán đối tác/nhà khai thác nước ngoài | HTQT | KHDT (thẩm định); PCTT | HTQT.5 |
| L.06 | Thủ tục pháp lý và cấp phép dự án đầu tư ra nước ngoài | giấy chứng nhận đầu tư ra nước ngoài, cấp phép dự án nước ngoài, đơn vị có vốn góp ở nước ngoài | HTQT | PCTT; KHDT | HTQT.6 |
| L.07 | Quản trị rủi ro và báo cáo thị trường quốc tế | rủi ro thị trường quốc tế, báo cáo hợp tác, kinh doanh, đầu tư quốc tế | HTQT |: | HTQT.7–8 |
| L.08 | Hỗ trợ thủ tục xuất nhập cảnh công tác | hộ chiếu công vụ, visa, xuất nhập cảnh, cử đi công tác nước ngoài | HTQT | VP; NL | HTQT.10 |

#### 4.2. Hạng mục 02: Phát triển công nghệ, sản phẩm và năng lực hạ tầng (40 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| F.01 | Chiến lược, quy hoạch và tài nguyên công nghệ | quy hoạch hạ tầng VT/CNTT, chiến lược hạ tầng, phân bổ tài nguyên mạng, kho số | CN | VNPTNET | CN.1 |
| F.02 | Nghiên cứu lựa chọn và thử nghiệm công nghệ | lựa chọn công nghệ, thử nghiệm công nghệ mới, 5G, nguyên tắc tổ chức mạng, đánh giá hiệu quả công nghệ | CN | VNPTNET; RD ⚠ | CN.2–3 |
| F.03 | Chỉ tiêu chất lượng kỹ thuật hạ tầng | chỉ tiêu kỹ thuật, chất lượng hạ tầng, tiêu chuẩn kết nối, đo kiểm | CN | VNPTNET | CN.4 |
| F.04 | Chiến lược dữ liệu lớn | dữ liệu lớn, big data, chiến lược dữ liệu Tập đoàn | CN | MEDIA (hạ tầng Data Lake) | CN.5 |
| F.05 | Quản trị dữ liệu, prototype và ứng dụng dữ liệu (lịch sử 2023) | data governance, tiêu chuẩn dữ liệu, kiến trúc dữ liệu, an toàn dữ liệu | CN (chỉ trong phạm vi CN.5 mới) | MEDIA | CN.5 (gần nhất); CN.5 cũ (LS) |
| F.06 | Chuyển đổi số và hệ thống CNTT nội bộ | chuyển đổi số, khung chuyển đổi số, mức độ trưởng thành số, tự động hóa, điều hành trên dữ liệu | CN | VNPTIT, MEDIA (xây dựng hệ thống) | CN.6 |
| F.07 | An ninh, an toàn thông tin kỹ thuật | an toàn thông tin mạng, an ninh mạng, chỉ đạo ATTT toàn Tập đoàn, giám sát ATTT | CN | VNPTIT (vận hành); PCTT (pháp lý) | CN.7 |
| F.08 | Giấy phép chuyên ngành về mạng, hạ tầng và công nghệ | giấy phép viễn thông, gia hạn giấy phép, tần số, kết nối, thủ tục với Bộ quản lý chuyên ngành | CN | PCTT | CN.8 |
| P.01 | Nghiên cứu, làm chủ công nghệ lõi trí tuệ nhân tạo | NLP, xử lý tiếng nói, thị giác máy tính, GenAI, mô hình ngôn ngữ lớn, mô hình tiếng Việt, dữ liệu huấn luyện | VNPTAI | RD ⚠ | VNPTAI.2 |
| P.02 | Công bố khoa học, sáng chế và nghiên cứu AI | bài báo AI, sáng chế AI, hội nghị khoa học AI | VNPTAI | PCTT (thủ tục SHTT) | VNPTAI.4 |
| P.03 | Hệ sinh thái nghiên cứu, chuyển giao và đối tác AI | hợp tác nghiên cứu AI, chuyển giao công nghệ AI, viện, trường, hãng công nghệ | VNPTAI | HTQT (đối tác nước ngoài) | VNPTAI.3, 9 |
| P.04 | Định hướng R&D và quản lý KHCN cấp Tập đoàn | khoa học công nghệ, đề tài KH&CN cấp Tập đoàn, quy chế KHCN, định hướng nghiên cứu | RD ⚠ | CN | RD.1–2 ⚠ |
| P.05 | Quản lý chuyển giao công nghệ và sở hữu trí tuệ R&D | định giá công nghệ, thẩm định công nghệ, chuyển giao công nghệ, sáng kiến R&D | RD ⚠ | PCTT | RD.3–4 ⚠ |
| P.06 | Quản lý nhiệm vụ Quỹ phát triển khoa học và công nghệ | Quỹ phát triển KHCN, kinh phí đề tài, xác lập quyền kết quả KHCN | RD ⚠ | KTTC | RD.7 ⚠ |
| P.07 | Nghiên cứu và ứng dụng công nghệ mới trong SXKD | nghiên cứu ứng dụng kỹ thuật VT/CNTT, thí nghiệm, đề tài kỹ thuật | RD ⚠ | CN | RD.8 ⚠ |
| P.08 | Phát triển và sản xuất thiết bị VT-CNTT, điện tử | thiết bị đầu cuối, modem, ONT, sản xuất thiết bị điện tử, thiết bị IoT | TECH | VNPTNET | TECH.2 |
| P.09 | Nghiên cứu sản phẩm mẫu và PoC trước khi chuyển giao nhiệm vụ AI (lịch sử) | PoC AI, sản phẩm mẫu AI, prototype Big Data/Blockchain/Cloud | VNPTAI (phần AI); phần khác: Trình lãnh đạo |: | VNPTAI.1; VNPTIT (LS) |
| P.10 | Phát triển, tiếp nhận công nghệ cho giải pháp số chuyên ngành | đóng gói phần mềm chuyên ngành, tiếp nhận chuyển giao sản phẩm mẫu, tích hợp giải pháp | VNPTIT |: | VNPTIT.3.8 |
| P.11 | Quản lý sáng kiến và chất lượng nghiên cứu cấp VNPT-IT | sáng kiến, cải tiến, đề tài kỹ thuật nội bộ VNPT-IT | VNPTIT |: | VNPTIT.7.3 |
| S.01 | Nền tảng dịch vụ số cá nhân, hộ gia đình và truyền hình | nền tảng truyền hình, nội dung truyền hình, dịch vụ số gia đình | MEDIA |: | MEDIA.1 |
| S.02 | Dịch vụ tài chính số, thanh toán và Mobile Money | Mobile Money, ví điện tử, trung gian thanh toán, tài chính số | MEDIA | PCTT (pháp lý) | MEDIA.2 |
| S.03 | Nội dung số, truyền thông, quảng cáo, xuất bản | quảng cáo, xuất bản, sản xuất nội dung số, dịch vụ truyền thông | MEDIA | TT | MEDIA.3 |
| S.04 | Hệ sinh thái sản phẩm SaaS cho thị trường Mass | SaaS, IT outsourcing, BPO | VNPTIT | VNP | VNPTIT.2.2 |
| S.05 | Tư vấn thiết kế giải pháp CNTT tích hợp ngoài nhóm chuyên ngành | pre-sales, tích hợp hệ thống, giải pháp trên nền tảng hãng công nghệ | VNPTIT |: | VNPTIT.2.3 |
| S.06 | Giải pháp Chính phủ số | chính phủ số, chính phủ điện tử, cổng dịch vụ công, trung tâm điều hành thông minh | VNPTIT | VTT | VNPTIT.3.1 |
| S.07 | Giải pháp Hành chính số | hành chính số, một cửa điện tử, quản lý văn bản điều hành | VNPTIT | VTT | VNPTIT.3.2 |
| S.08 | Giải pháp Y tế số | y tế số, phần mềm bệnh viện, bệnh án điện tử, hồ sơ sức khỏe điện tử | VNPTIT | VTT | VNPTIT.3.3 |
| S.09 | Giải pháp Giáo dục số | giáo dục số, quản lý trường học, sổ liên lạc điện tử, học bạ số | VNPTIT | VTT | VNPTIT.3.4 |
| S.10 | Giải pháp Đất đai và Tài nguyên môi trường | đất đai, cơ sở dữ liệu đất đai, GIS, tài nguyên môi trường, số hóa hồ sơ địa chính | VNPTIT | VTT | VNPTIT.3.5 |
| S.11 | Giải pháp Dữ liệu số Đa ngành | giải pháp dữ liệu, cơ sở dữ liệu chuyên ngành, kho dữ liệu | VNPTIT | MEDIA | VNPTIT.3.6 |
| S.12 | Hệ sinh thái nông nghiệp số | chiến lược, kiến trúc hệ sinh thái nông nghiệp số | VNPTIT |: | VNPTIT.3.7 |
| S.13 | Nền tảng, giải pháp, SPDV AI cho ngành và khách hàng | AI trong giáo dục, y tế, giao thông, chính phủ điện tử, tài chính – ngân hàng | VNPTAI | VNPTIT (giải pháp ngành) | VNPTAI.8 |
| S.14 | Giải pháp chuyển đổi số nội bộ Tập đoàn | phần mềm nội bộ, hệ thống quản trị nội bộ, kiến trúc tham chiếu CNTT nội bộ | VNPTIT | CN | VNPTIT.6 |
| X.01 | Sản xuất và kinh doanh cáp quang, phụ kiện | sản xuất cáp quang, phụ kiện cáp quang | FOCAL |: | FOCAL.3 |
| X.02 | Kinh doanh vật tư, thiết bị viễn thông và sản phẩm liên quan | mua bán vật tư thiết bị ngành viễn thông | FOCAL |: | FOCAL.4 |
| X.03 | Quản trị vốn và quyền chủ sở hữu tại FOCAL | vốn FOCAL, công ty con, công ty liên kết của FOCAL | FOCAL | KHDT; KTTC ⚠; KSNB (Kiểm soát viên) | FOCAL.2 |
| X.04 | Công nghệ công nghiệp và thiết bị thông tin | thiết bị điện tử, sản xuất công nghiệp, lắp đặt hệ thống kỹ thuật | TECH |: | TECH.2–6 |
| X.05 | Quản trị theo mô hình công ty cổ phần | đại hội đồng cổ đông, HĐQT, cổ đông, điều lệ VNPT Technology | TECH | KHDT (người đại diện vốn) | TECH.7 |
| X.06 | Bệnh viện quản lý dự án và nguồn lực | dự án đầu tư bệnh viện, kế hoạch SXKD bệnh viện | BVBD | KHDT | BVBD.7 |
| X.07 | Quản lý, sử dụng tài sản, nguồn lực và đầu tư ở đơn vị hạch toán phụ thuộc | vốn, tài sản, nhà trạm của đơn vị hạch toán phụ thuộc | Đơn vị chủ quản tài sản (MEDIA / VNP / VNPTI / VTT) | KHDT; KTTC ⚠ | MEDIA.8; VNP.8; VNPTI.8; VTT.10 |

### Khối 2: Vận hành

#### 4.3. Hạng mục 03: Kinh doanh, thương hiệu và quan hệ khách hàng (30 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| C.01 | Truyền thông nội bộ Tập đoàn | truyền thông nội bộ, bản tin nội bộ, kênh nội bộ, dư luận người lao động, khủng hoảng nội bộ | TT | NL (văn hóa doanh nghiệp) | TT.1 |
| C.02 | Quan hệ báo chí, truyền hình và khủng hoảng truyền thông | báo chí, truyền hình, phóng viên, phỏng vấn, khủng hoảng truyền thông, tin bài tiêu cực | TT | Đơn vị bị nêu tên | TT.2 |
| C.03 | Truyền thông, quảng bá hình ảnh thương hiệu | chương trình truyền thông ra xã hội, quảng bá hình ảnh Tập đoàn, chiến dịch truyền thông | TT | PTTT; đơn vị chủ quản SPDV | TT.3 |
| C.04 | Truyền thông Tập đoàn trên mạng xã hội | mạng xã hội, Facebook, YouTube, TikTok, fanpage Tập đoàn | TT |: | TT.4 |
| C.05 | Quản lý thương hiệu Tập đoàn và sản phẩm trọng điểm | thương hiệu VNPT, nhận diện thương hiệu, logo, thương hiệu SPDV chiến lược/trọng điểm | TT | PCTT (đăng ký nhãn hiệu); VNP (nhận diện SPDV viễn thông) | TT.5 |
| C.06 | Công tác phát ngôn và bài phát biểu có báo chí | người phát ngôn, phát ngôn báo chí, họp báo, bài phát biểu Lãnh đạo | TT | VP (lịch Lãnh đạo) | TT.6 |
| O.01 | Điều hành kinh doanh dịch vụ viễn thông và dịch vụ số nhóm A toàn quốc | kinh doanh di động, cố định, băng rộng, dịch vụ số nhóm A, IoT, kênh bán, điểm bán | VNP | VTT | VNP.1, 3 |
| O.02 | Chính sách, gói cước và quy trình nghiệp vụ kinh doanh | gói cước, giá cước, khuyến mại dịch vụ viễn thông, tính cước, thu cước, quy trình bán hàng | VNP | CLSP | VNP.2 |
| O.03 | Tập khách hàng doanh nghiệp lớn, trung ương của dịch vụ VT/nhóm A | khách hàng doanh nghiệp lớn, khối Trung ương, dịch vụ viễn thông cho Bộ ngành | VNP | PTTT | VNP.5 |
| O.04 | Kinh doanh các sản phẩm dựa trên nền tảng dữ liệu Tập đoàn | kinh doanh dữ liệu, sản phẩm dữ liệu, tài nguyên dữ liệu Tập đoàn | VNP | MEDIA; CN | VNP.4 |
| O.05 | Kinh doanh toàn trình dịch vụ số doanh nghiệp nhóm B, C và Hightech | giải pháp CNTT doanh nghiệp, dự án GOV, SOE, dịch vụ số doanh nghiệp, Hightech | VNPTIT | VTT; PTTT | VNPTIT.1.1 |
| O.06 | Mô hình kinh doanh SaaS/Mass theo chuỗi sản phẩm | sản phẩm SaaS đại trà, sản phẩm số nhóm A cho thị trường Mass | VNPTIT (phát triển sản phẩm) | VNP (kinh doanh, cung cấp) | VNPTIT.2.1; VNP.7 |
| O.07 | Điều hành, kinh doanh hệ sinh thái an toàn thông tin | dịch vụ ATTT, bán dịch vụ bảo mật, kênh bán ATTT | VNPTIT | VTT | VNPTIT.5.4 |
| O.08 | Điều hành, kinh doanh hệ sinh thái điện toán đám mây | VNPT Cloud, bán dịch vụ đám mây, chương trình bán hàng Cloud | VNPTIT | VTT; VNP | VNPTIT.4.6 |
| O.09 | Điều hành, kinh doanh hệ sinh thái nông nghiệp số | nông nghiệp số, truy xuất nguồn gốc, kinh doanh SPDV nông nghiệp số | VNPTIT | VTT | VNPTIT.3.7 |
| O.10 | Phát triển và kinh doanh dịch vụ số cá nhân, hộ gia đình | truyền hình, dịch vụ số cá nhân, hộ gia đình, ví điện tử, Mobile Money | MEDIA | VNP | MEDIA.1 |
| O.11 | Kinh doanh, xúc tiến và chăm sóc khách hàng quốc tế | khách hàng quốc tế, kinh doanh ngoài lãnh thổ Việt Nam, CSKH quốc tế | VNPTI | HTQT | VNPTI.1 |
| O.12 | Kinh doanh các sản phẩm, dịch vụ AI | sản phẩm AI, giải pháp AI, trợ lý ảo, chatbot, eKYC, nhận dạng giọng nói, kinh doanh AI | VNPTAI | VTT (kênh bán địa bàn) | VNPTAI.5 |
| V.01 | Tổ chức kinh doanh SPDV viễn thông và CNTT địa bàn | kinh doanh tại tỉnh, doanh thu địa bàn, bán hàng tại tỉnh | VTT | VNP; VNPTIT | VTT.1 |
| V.02 | Kinh doanh quảng cáo, cho thuê tài sản và hạ tầng sẵn có | cho thuê văn phòng, cho thuê nhà trạm, cột, quảng cáo tại tỉnh | VTT | KHDT (quỹ đất) | VTT.2 |
| V.03 | Kinh doanh, xuất nhập khẩu, phân phối vật tư/thiết bị | mua bán vật tư, thiết bị tại tỉnh | VTT |: | VTT.3 |
| V.04 | Quản lý, sửa chữa và cung cấp mạng ngoại vi địa bàn | mạng ngoại vi, hạ tầng nhà trạm, bảo dưỡng mạng ngoại vi | VTT | VNPTNET | VTT.4 |
| V.05 | Lắp đặt và bảo đảm dịch vụ khách hàng địa bàn | khảo sát, thiết kế, lắp đặt công trình VT/CNTT tại tỉnh, hậu mãi | VTT |: | VTT.6 |
| V.06 | Phục vụ thông tin Đảng, Chính phủ và địa phương | bảo đảm thông tin, phục vụ sự kiện chính trị, bầu cử, phòng chống thiên tai | VTT | VNPTNET | VTT.8 |
| V.07 | Quan hệ với chính quyền và cơ quan nhà nước địa phương | UBND tỉnh, Sở, chính quyền địa phương, an ninh hạ tầng tại tỉnh | VTT | PTTT (hợp tác cấp tỉnh) | VTT.9 |
| V.08 | Hạch toán phụ thuộc, sử dụng tài sản và nguồn lực | tài sản, đất đai của Viễn thông tỉnh, vốn phân cấp | VTT | KTTC ⚠; KHDT | VTT.10 |
| V.09 | Quyền tổ chức và sử dụng lao động tại địa bàn | lao động, tiền lương, cán bộ Viễn thông tỉnh | VTT | NL | VTT.11 |
| V.10 | Tài chính kế toán và quản lý vốn địa bàn | tài chính kế toán Viễn thông tỉnh, doanh thu, chi phí | VTT | KTTC ⚠ | VTT.12 |
| V.11 | Quan hệ phối hợp kinh doanh với các đơn vị trong Tập đoàn | phối hợp với VNPT-Net, VNPT-IT, VNPT-VinaPhone, VNPT-Media, VNPT-I tại tỉnh | VTT | Đơn vị đối tác | VTT.13 |
| V.12 | Cơ chế kiểm tra, giám sát, báo cáo địa bàn | báo cáo của Viễn thông tỉnh, kiểm tra tại tỉnh, bảo mật hồ sơ | VTT |: | VTT.14 |

#### 4.4. Hạng mục 04: Cung cấp, vận hành và bảo đảm dịch vụ (31 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| Q.01 | Quy hoạch, phát triển mạng lưới và hạ tầng viễn thông | kế hoạch phát triển mạng, triển khai quy hoạch mạng, phân bổ tài nguyên mạng (thực hiện) | VNPTNET | CN (chiến lược); VTT | VNPTNET.1 |
| Q.02 | Quản lý, khai thác, điều hành mạng viễn thông toàn quốc | điều hành mạng, sự cố mạng diện rộng, mất liên lạc, thông tin vệ tinh, chất lượng mạng viễn thông | VNPTNET | VTT | VNPTNET.2 |
| Q.03 | Phát triển, xây dựng, tối ưu, bảo dưỡng hệ thống mạng | xây dựng trạm, tối ưu mạng, bảo dưỡng, sửa chữa mạng lưới | VNPTNET | VTT | VNPTNET.3 |
| Q.04 | Quản lý nguồn lực mạng và cung cấp hạ tầng kết nối | cung cấp kênh truyền, dung lượng, hạ tầng mạng cho dịch vụ và khách hàng | VNPTNET | VNP; VNPTIT | VNPTNET.4 |
| Q.05 | Dịch vụ dung lượng và kết nối qua cáp biển quốc tế | cáp biển, thuê/cho thuê dung lượng cáp, hoán đổi quyền sử dụng cáp, sự cố cáp biển | VNPTNET | VNPTI; HTQT | VNPTNET.5 |
| Q.06 | POP Internet quốc tế của VNPT | POP Internet ở nước ngoài, mở rộng điểm kết nối quốc tế, vận hành POP | VNPTNET | VNPTI | VNPTNET.6 |
| Q.07 | Kết nối quốc tế và POP của VNPT-I | thiết lập POP quốc tế, thỏa thuận nhà khai thác, giao dịch dung lượng | VNPTI | VNPTNET | VNPTI.4 |
| Q.08 | Kinh doanh dịch vụ vệ tinh VINASAT | VINASAT, dịch vụ vệ tinh, thuê bộ phát đáp | VNPTI | VNPTNET (khai thác kỹ thuật) | VNPTI.2; VNPTNET.2 |
| Q.09 | Phát triển hạ tầng, mạng ngoại vi tại địa bàn | mạng ngoại vi, cột, cống bể, di dời tuyến cáp, nhà trạm, mạng truy nhập tại tỉnh | VTT | VNPTNET | VTT.4 |
| Q.10 | Vận hành hệ thống truyền dẫn và IPCC trên cơ sở hợp đồng nội bộ | truyền dẫn nội tỉnh, truyền tải thu gom, chuyển mạch cố định nội tỉnh, IPCC, hợp đồng nội bộ với VNPT-Net | VTT | VNPTNET (điều phối, hợp đồng) | VTT.5; VNPTNET.4 |
| R.01 | Quản trị vận hành cơ sở vật chất trung tâm dữ liệu IDC | IDC, trung tâm dữ liệu, nhà trạm IDC, hạ tầng phụ trợ | VNPTIT | KHDT (đầu tư) | VNPTIT.4.1 |
| R.02 | Chiến lược, kiến trúc và chính sách hệ sinh thái Cloud | chiến lược cloud, kiến trúc cloud, chính sách tài nguyên cloud | VNPTIT | CN | VNPTIT.4.2 |
| R.03 | Thiết kế, vận hành và tối ưu hạ tầng Cloud | cloud server, storage, DR, DBaaS, AIaaS, tối ưu tài nguyên cloud | VNPTIT | VNPTAI (AIaaS) | VNPTIT.4.3 |
| R.04 | Nghiệp vụ tính cước, tài khoản và thanh toán dịch vụ Cloud | tính cước cloud, pay-as-you-go, subscription, tài khoản cloud | VNPTIT |: | VNPTIT.4.4 |
| R.05 | Dịch vụ bảo mật và hỗ trợ kỹ thuật Cloud | sự cố cloud, hỗ trợ L1/L2/L3, migration, MSP, reseller | VNPTIT |: | VNPTIT.4.5 |
| R.06 | Hạ tầng dữ liệu lớn, Data Lake theo chức năng VNPT-Media | data lake, hạ tầng big data Tập đoàn, vận hành hạ tầng dữ liệu | MEDIA | CN (chiến lược) | MEDIA.6 |
| R.07 | Chiến lược, quy hoạch và tư vấn kiến trúc ATTT | kiến trúc ATTT, tư vấn bảo mật nội bộ Tập đoàn, mô hình tổ chức bảo mật | VNPTIT | CN | VNPTIT.5.1 |
| R.08 | Vận hành giám sát ATTT và ứng cứu sự cố | sự cố ATTT, tấn công mạng, mã độc, ứng cứu sự cố, cảnh báo lỗ hổng, SOC | VNPTIT | CN; PCTT (nếu có cơ quan công an) | VNPTIT.5.2 |
| R.09 | Nghiên cứu, tích hợp và cung cấp giải pháp ATTT khách hàng | giải pháp bảo mật cho khách hàng, tích hợp hệ thống bảo mật, hỗ trợ 24/7 | VNPTIT |: | VNPTIT.5.3 |
| R.10 | Quản trị dữ liệu, chuyển đổi số của VNPT-Media | hệ thống CNTT chuyển đổi số nội bộ do VNPT-Media phát triển, sản phẩm dựa trên dữ liệu | MEDIA | CN | MEDIA.5 |
| R.11 | Hạ tầng AI và bảo mật giải pháp AI | GPU, hạ tầng tính toán AI, bảo mật mô hình AI, ATTT SPDV AI | VNPTAI | CN | VNPTAI.10 |
| T.01 | Tư vấn chuyển đổi số cho Chính phủ/Bộ/ngành/DN lớn | tư vấn chuyển đổi số, kiến trúc tổng thể, đề án chuyển đổi số của Bộ ngành | VNPTIT | PTTT; VTT | VNPTIT.1.2 |
| T.02 | Kinh doanh và triển khai dự án giải pháp CNTT quy mô lớn | dự án CNTT trọng điểm, dự án tích hợp khối Trung ương | VNPTIT | PTTT | VNPTIT.1.3 |
| T.03 | Hướng dẫn và hỗ trợ kinh doanh dự án ở địa bàn | hỗ trợ VNPT tỉnh bán giải pháp B/C, tiến độ dự án địa phương | VNPTIT | VTT | VNPTIT.1.4 |
| T.04 | CRM và chăm sóc khách hàng dự án giải pháp | khiếu nại dự án giải pháp, hậu mãi, CRM | VNPTIT | VTT | VNPTIT.1.5 |
| T.05 | Hỗ trợ kỹ thuật trước bán và sau bán cho giải pháp số | hồ sơ kỹ thuật, khảo sát yêu cầu, pre-sales, hỗ trợ kỹ thuật chuyên sâu | VNPTIT | VTT | VNPTIT.3.9 |
| T.06 | Tổ chức quản lý, đấu thầu, triển khai dự án đầu tư VNPT-IT | đấu thầu của VNPT-IT, nghiệm thu, thanh quyết toán dự án VNPT-IT | VNPTIT | KHDT | VNPTIT.7.1 |
| T.07 | Triển khai giải pháp AI và hỗ trợ vận hành khách hàng | triển khai AI, tích hợp AI, đào tạo người dùng AI, bảo trì AI | VNPTAI | VTT | VNPTAI.8 |
| T.08 | Cung cấp dịch vụ viễn thông, lắp đặt và bảo trì tại địa bàn | lắp đặt, sửa chữa, hỗ trợ kỹ thuật khách hàng tại tỉnh, mất kết nối thuê bao | VTT | VNP | VTT.6 |
| T.09 | Đảm bảo chất lượng dịch vụ viễn thông tại địa bàn | chất lượng mạng tại tỉnh, cam kết chất lượng với khách hàng địa phương | VTT | VNPTNET | VTT.7 |
| T.10 | Quản lý chất lượng sản phẩm CNTT và SLA/OLA | SLA, OLA, NPS, kiểm định phần mềm | VNPTIT | CL ⚠ | VNPTIT.7.2 |

#### 4.5. Hạng mục 05: Đối soát, thanh toán và nghiệp vụ viễn thông quốc tế (7 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| U.01 | Đối soát cước và lưu lượng viễn thông với doanh nghiệp khác | đối soát cước, cước kết nối, cước phân chia, sản lượng kết nối, doanh nghiệp viễn thông khác | VNPTIT | KTTC | VNPTIT.8.1 |
| U.02 | Đối soát và thông báo dữ liệu với đối tác dịch vụ | đối soát đối tác, doanh thu chi phí phối hợp kinh doanh, doanh thu nội bộ | VNPTIT | KTTC | VNPTIT.8.2 |
| U.03 | Thanh toán tập trung, thanh toán nội bộ | thanh toán nội bộ VNPT, thanh toán tập trung | VNPTIT | KTTC | VNPTIT.8.3 |
| U.04 | Hệ thống CNTT phục vụ đối soát, thanh khoản | hệ thống đối soát, phần mềm đối soát | VNPTIT |: | VNPTIT.8.4 |
| U.05 | Cache quốc tế và hợp tác nhà khai thác | cache quốc tế, mở rộng hệ thống cache | VNPTI | VNPTNET | VNPTI.3 |
| U.06 | Giao dịch mua, bán và hoán đổi lưu lượng quốc tế | mua bán dung lượng quốc tế, hoán đổi lưu lượng, nhà khai thác quốc tế | VNPTI | VNPTNET | VNPTI.5 |
| U.07 | Đại diện vốn và văn phòng nước ngoài của VNPT-I | đại diện vốn đầu tư nước ngoài, văn phòng đại diện VNPT-I | VNPTI | HTQT; KHDT | VNPTI.6–7 |

### Khối 3: Quản trị doanh nghiệp

#### 4.6. Hạng mục 06: Tài chính, đầu tư và quản lý tài sản (19 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| E.01 | Kế hoạch đầu tư, mua sắm và vốn | kế hoạch đầu tư, kế hoạch vốn, mua sắm tập trung, danh mục đầu tư năm | KHDT | KTTC; đơn vị đề xuất | KHDT.1.4 |
| E.02 | Thẩm định thủ tục và dự án đầu tư | thẩm định dự án, chủ trương đầu tư, báo cáo nghiên cứu khả thi, kế hoạch mua sắm, dự án kiến trúc, dự án đầu tư ra nước ngoài | KHDT | PCTT (pháp lý); HTQT (dự án nước ngoài) | KHDT.2 |
| E.03 | Thẩm định phương án kinh doanh và đặt hàng sản phẩm số | phương án kinh doanh SPDV, đặt hàng sản phẩm số, giá trị phát triển sản phẩm | KHDT | CLSP | KHDT.2 |
| E.04 | Quản lý vốn góp và danh mục vốn đầu tư | góp vốn, thoái vốn, tăng giảm vốn góp, chuyển nhượng vốn, người đại diện vốn | KHDT (phương án đầu tư) | KTTC ⚠ (kế toán, vốn): tách theo nghiệp vụ | KHDT.1.4; KTTC.4–5 ⚠ |
| E.05 | Giám sát và đánh giá hiệu quả đầu tư | hiệu quả đầu tư, giám sát đầu tư, quyết toán vốn đầu tư XDCB | KHDT (hiệu quả đầu tư) | KTTC ⚠ (quyết toán) | KHDT.1.4; KTTC.4 ⚠ |
| E.06 | Quản lý tài sản đất đai và mặt bằng làm việc | quỹ đất, nhà đất, kiến trúc, sắp xếp lại nhà đất, mặt bằng làm việc | KHDT (cấp Tập đoàn) | VP (khối Cơ quan); VTT (địa bàn) | KHDT.4; VP.5 |
| E.07 | Chương trình viễn thông công ích | viễn thông công ích, phổ cập dịch vụ, Quỹ dịch vụ viễn thông công ích, vùng sâu vùng xa | KHDT | KTTC (thanh quyết toán kinh phí); VTT; VNPTI | KHDT.5; KTTC.4 ⚠ |
| E.08 | Định mức kinh tế kỹ thuật | định mức kinh tế kỹ thuật, đơn giá, định mức | KHDT | CN | KHDT.6 |
| E.09 | Tái cơ cấu và hiệu quả danh mục đầu tư tài chính | đầu tư tài chính, tái cơ cấu danh mục đầu tư, cơ chế quản trị đầu tư tài chính | Trình lãnh đạo | KHDT, KTTC (gần nhất) | TCCL.2.4–2.9 (LS); KHDT.1.4 (gần nhất) |
| E.10 | Phối hợp giám sát, đánh giá hiệu quả chương trình, dự án đầu tư | đánh giá hiệu quả chương trình đầu tư, giám sát dự án đầu tư | KHDT | CL ⚠ | KHDT.1.4; CL.8 ⚠ |
| H.01 | Kế toán, thống kê và quản lý tài chính | kế toán, thống kê, tài chính doanh nghiệp, hướng dẫn nghiệp vụ kế toán | KTTC ⚠ | Đơn vị | KTTC.1 ⚠ |
| H.02 | Cơ chế tài chính, hóa đơn, thuế và quyết toán | thuế, hóa đơn, chứng từ, quy chế tài chính, tạm ứng, thanh quyết toán vốn đầu tư | KTTC ⚠ |: | KTTC.2 ⚠ |
| H.03 | Điều hành dòng tiền và nguồn lực tài chính | dòng tiền, cân đối nguồn vốn, vay vốn, điều hành tiền | KTTC ⚠ | KHDT | KTTC.1 ⚠ |
| H.04 | Quản lý vốn và vốn góp của Tập đoàn | vốn chủ sở hữu, vốn tại công ty 100% vốn, kế toán vốn góp | KTTC ⚠ | KHDT | KTTC.4–5 ⚠ |
| H.05 | Kế toán giá thành và quản trị rủi ro tài chính | kế toán giá thành, giá thành nội bộ, rủi ro tài chính | KTTC ⚠ | KHDT (cơ chế kinh tế) | KTTC.6–7 ⚠ |
| H.06 | Báo cáo tài chính, quyết toán và báo cáo thống kê | báo cáo tài chính, BCTC hợp nhất, quyết toán năm, phân tích tài chính, lưu trữ chứng từ | KTTC ⚠ | KSNB (thẩm định) | KTTC.8 ⚠; KSNB.2 |
| H.07 | Kế toán, tài chính khối Cơ quan Tập đoàn | tài chính Cơ quan Tập đoàn, kinh phí Cơ quan, tài sản Cơ quan | VP | KTTC | VP.4 |
| H.08 | Chiến lược tài chính và đầu tư tài chính (lịch sử) | chiến lược tài chính, mục tiêu tài chính dài hạn, hợp đồng đầu tư tài chính | Trình lãnh đạo | KHDT, KTTC (gần nhất) | TCCL.2.1–2.9 (LS) |
| H.09 | Hướng dẫn tổ chức bộ máy kế toán trong Tập đoàn | tổ chức bộ máy kế toán, kế toán trưởng đơn vị | KTTC ⚠ | NL | KTTC.3 ⚠ |

#### 4.7. Hạng mục 07: Tổ chức, nhân lực, đào tạo và dịch vụ hỗ trợ (24 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| I.01 | Chiến lược tổ chức và phát triển nhân lực | chiến lược nhân lực, kế hoạch phát triển tổ chức | NL |: | NL.1 |
| I.02 | Mô hình tổ chức, điều lệ, chức năng nhiệm vụ | mô hình tổ chức, điều lệ, quy chế tổ chức và hoạt động, chức năng nhiệm vụ, thành lập, sáp nhập, giải thể đơn vị | NL | Đơn vị bị điều chỉnh; PCTT | NL.2 |
| I.03 | Quản lý và quy hoạch cán bộ | quy hoạch cán bộ, bổ nhiệm, cán bộ cấp chiến lược, chuyên gia đầu ngành, hồ sơ nhân sự diện Tập đoàn quản lý | NL |: | NL.3 |
| I.04 | Tuyển dụng, đào tạo và phát triển năng lực | tuyển dụng, đào tạo, bồi dưỡng, phát triển năng lực | NL (chính sách, giám sát) | PTNNL (tổ chức đào tạo, tạo nguồn tuyển dụng) | NL.4; PTNNL.1, 6 |
| I.05 | Tổ chức lao động, vị trí việc làm và đánh giá nhân sự | chức danh, vị trí việc làm, năng suất lao động, định mức lao động, giao việc và đánh giá kết quả | NL | KHDT (BSC/OKR) | NL.5 |
| I.06 | Tiền lương, chính sách lao động và phúc lợi | tiền lương, thưởng, thù lao, chế độ chính sách, quan hệ lao động, Công đoàn Bưu điện Việt Nam, pháp luật lao động | NL | KTTC | NL.6 |
| I.07 | An toàn vệ sinh lao động và y tế người lao động | an toàn vệ sinh lao động, khám sức khỏe định kỳ, mạng lưới y tế, bảo hiểm y tế | NL | BVBD; VP (Cơ quan) | NL.6 |
| I.08 | Văn hóa doanh nghiệp | văn hóa doanh nghiệp, bộ quy tắc ứng xử | NL | TT | NL.6 |
| I.09 | Tổ chức nhân sự và chính sách tại Cơ quan Tập đoàn | nhân sự Cơ quan Tập đoàn, tiền lương Cơ quan, chính sách xã hội Cơ quan | NL | VP | NL.7 |
| I.10 | Đánh giá hiệu quả tổ chức và chính sách nhân lực | đánh giá hiệu quả mô hình tổ chức, đánh giá cơ chế tạo động lực | NL |: | NL.8 |
| I.11 | Thi đua, khen thưởng và sáng kiến (lịch sử) | thi đua, khen thưởng, danh hiệu, bằng khen, phong trào thi đua, sáng kiến | Trình lãnh đạo | CL ⚠, NL (gần nhất) | CL.7 (LS); NL.6 (gần nhất) |
| W.01 | Khám chữa bệnh, cấp cứu và chăm sóc sức khỏe | khám chữa bệnh, cấp cứu, khám sức khỏe, điều trị | BVBD | NL | BVBD.1 |
| W.02 | Y tế dự phòng, y học lao động và bệnh nghề nghiệp | phòng chống dịch, bệnh nghề nghiệp, quan trắc môi trường lao động | BVBD | NL | BVBD.2 |
| W.03 | Nghiên cứu khoa học và hợp tác y tế | nghiên cứu y học, hội thảo y khoa | BVBD |: | BVBD.4 |
| W.04 | Đào tạo, thực hành và hỗ trợ tuyến dưới | đào tạo cán bộ y tế, chỉ đạo tuyến, y tế cơ sở VNPT | BVBD | NL | BVBD.3 |
| W.05 | Quản lý nhà thuốc, vật tư y tế và hợp tác bệnh viện | nhà thuốc, vật tư y tế, liên doanh liên kết khám chữa bệnh | BVBD | KHDT (đầu tư) | BVBD.5 |
| W.06 | Tổ chức tuyển dụng và tạo nguồn tuyển dụng cho VNPT | tổ chức thi tuyển, tạo nguồn tuyển dụng cho Tập đoàn | PTNNL | NL | PTNNL.6 |
| W.07 | Đào tạo và phát triển nhân lực AI chiến lược | đào tạo nhân lực AI, trung tâm nhân lực AI | VNPTAI | NL; PTNNL | VNPTAI.7 |
| W.08 | Đào tạo, bồi dưỡng nghiệp vụ và phát triển năng lực nhân sự VNPT | lớp bồi dưỡng, đào tạo nghiệp vụ, khóa học cho người lao động VNPT | PTNNL | NL | PTNNL.1 |
| W.09 | Đào tạo ngắn hạn, chứng chỉ và dịch vụ đào tạo cho thị trường | chứng chỉ, đào tạo ngắn hạn cho tổ chức, cá nhân bên ngoài | PTNNL |: | PTNNL.2 |
| W.10 | Phát triển nội dung, hình thức và kế hoạch đào tạo | chương trình đào tạo, giáo trình, kế hoạch đào tạo dài/trung/ngắn hạn | PTNNL | NL | PTNNL.3 |
| W.11 | Nghiên cứu khoa học và đổi mới công nghệ hỗ trợ đào tạo | công nghệ đào tạo, học trực tuyến, trang thiết bị học tập | PTNNL |: | PTNNL.4 |
| W.12 | Tổ chức hợp đồng, chất lượng và phối hợp triển khai đào tạo | hợp đồng đào tạo, kinh phí đào tạo tập trung | PTNNL | NL; KTTC ⚠ | PTNNL.5 |
| W.13 | Quản trị nguồn lực, tài chính, tài sản và đầu tư phục vụ đào tạo | tài chính, tài sản, đầu tư của Trung tâm đào tạo | PTNNL | KTTC ⚠ | PTNNL.7 |

#### 4.8. Hạng mục 08: Điều hành, chất lượng, kiểm soát và tuân thủ (31 mảng)

| # | Mảng công việc | Từ khóa nhận diện | Xử lý chính | Phối hợp thường gặp | Căn cứ |
|---|---|---|---|---|---|
| G.01 | Chính sách và hệ thống quản lý chất lượng doanh nghiệp | chính sách chất lượng, hệ thống quản lý chất lượng, ISO, mô hình quản lý chất lượng | CL ⚠ | Đơn vị liên quan | CL.1–2 ⚠ |
| G.02 | Quy trình nghiệp vụ và cải tiến quy trình | quy trình nghiệp vụ, chuẩn hóa quy trình, cải tiến quy trình, loại bỏ quy trình kém hiệu quả | CL ⚠ | Ban chủ quản lĩnh vực | CL.5 ⚠ |
| G.03 | Quản trị rủi ro doanh nghiệp | quản trị rủi ro doanh nghiệp, khung quản trị rủi ro, hồ sơ rủi ro | CL ⚠ | KSNB; các Ban (rủi ro lĩnh vực) | CL.3 ⚠ |
| G.04 | Giám sát chất lượng và hiệu quả hoạt động | KPI địa bàn, giám sát chất lượng bán hàng, chăm sóc khách hàng, chất lượng dịch vụ | CL ⚠ | KHDT (BSC); PTTT | CL.6 ⚠ |
| J.01 | Công tác pháp chế, pháp luật và góp ý văn bản | luật, nghị định, thông tư, góp ý dự thảo văn bản QPPL, phổ biến pháp luật, tư vấn pháp lý | PCTT | Ban chuyên môn liên quan | PCTT.2 |
| J.02 | Thẩm định pháp lý văn bản, thỏa thuận và hợp đồng | thẩm định hợp đồng, thỏa thuận, biên bản ghi nhớ, rà soát quy định nội bộ, chồng chéo quy định | PCTT | Đơn vị chủ quản hợp đồng | PCTT.2 |
| J.03 | Cơ chế xác lập, bảo vệ và đăng ký quyền sở hữu trí tuệ | sở hữu trí tuệ, đăng ký nhãn hiệu, sáng chế, bản quyền, Cục Sở hữu trí tuệ | PCTT | CLSP (SHTT của SPDV); đơn vị chủ sở hữu | PCTT.2; CLSP.9 |
| J.04 | Kiểm tra, giám sát tuân thủ và thực hiện kết luận | kế hoạch kiểm tra, thanh tra, kết luận thanh tra, bản án, thi hành án, cơ quan bảo vệ pháp luật | PCTT | Đơn vị bị kiểm tra | PCTT.3 |
| J.05 | Phòng chống tham nhũng, tiết kiệm, chống lãng phí | phòng chống tham nhũng, thực hành tiết kiệm, chống lãng phí, kê khai tài sản | PCTT |: | PCTT.4 |
| J.06 | Tiếp dân, đơn thư, khiếu nại, tố cáo | đơn thư, khiếu nại, tố cáo, phản ánh, kiến nghị, tiếp công dân | PCTT | Đơn vị liên quan | PCTT.5 |
| J.07 | Tranh chấp và bảo vệ quyền lợi hợp pháp | tranh chấp, vụ án, khởi kiện, tòa án, trọng tài | PCTT | Đơn vị liên quan | PCTT.6 |
| J.08 | Nghiệp vụ pháp lý về an ninh mạng và bảo vệ bí mật | Bộ Công an, lộ lọt thông tin, bí mật nhà nước, bí mật doanh nghiệp, phòng chống khủng bố, trộm cước, gian lận cước | PCTT | CN; VNPTIT | PCTT.7 |
| K.01 | Kiểm soát nội bộ và giám sát thực hiện quyền quản lý | kiểm soát nội bộ, giám sát chấp hành điều lệ, nghị quyết HĐTV, giao dịch thuộc thẩm quyền HĐTV | KSNB |: | KSNB.1 |
| K.02 | Thẩm định báo cáo trình Hội đồng thành viên | xếp loại doanh nghiệp, thẩm định BCTC, giám sát tài chính, quỹ lương chức danh quản lý | KSNB | KTTC; NL | KSNB.2 |
| K.03 | Quản trị rủi ro theo chức năng Hội đồng thành viên | rủi ro trọng yếu, chiến lược quản lý rủi ro, cảnh báo rủi ro cho HĐTV | KSNB | CL ⚠ | KSNB.3 |
| K.04 | Kiểm toán nội bộ | kiểm toán nội bộ, kế hoạch kiểm toán, kiểm toán độc lập | KSNB | KTTC | KSNB.4 |
| K.05 | Đầu mối nghiệp vụ đối với Kiểm soát viên | Kiểm soát viên, Ban kiểm soát, công ty TNHH một thành viên do Tập đoàn nắm 100% vốn | KSNB |: | KSNB.5–6 |
| M.01 | Tổng hợp, giám sát các chỉ đạo của lãnh đạo | kết luận, chỉ đạo của HĐTV/Tổng Giám đốc, đôn đốc, theo dõi thực hiện nghị quyết, chỉ thị | VP | Đơn vị được giao | VP.2 |
| M.02 | Lịch làm việc, hội nghị và chương trình công tác lãnh đạo | lịch công tác, chương trình công tác, hội nghị, sự kiện của Tập đoàn, giấy mời Lãnh đạo | VP | Ban chủ trì nội dung | VP.2 |
| M.03 | Báo cáo tổng hợp và đôn đốc nhiệm vụ | báo cáo tuần/tháng, báo cáo hoạt động phục vụ Lãnh đạo dự họp, đôn đốc nhiệm vụ đơn vị | VP | Các Ban, đơn vị | VP.2 |
| M.04 | Đối ngoại, đón tiếp đoàn khách cấp cao | đón đoàn cấp cao nước ngoài, chuyến công tác nước ngoài của Lãnh đạo, sự kiện chuyên ngành | VP | HTQT | VP.3 |
| M.05 | Cơ sở vật chất và điều kiện làm việc Cơ quan Tập đoàn | tòa nhà VNPT, mặt bằng làm việc, điện nước, sửa chữa, bảo trì, thiết bị văn phòng Cơ quan | VP |: | VP.5 |
| M.06 | Lễ tân, khánh tiết, hậu cần, phương tiện và y tế | lễ tân, khánh tiết, phòng họp, xe, hậu cần đoàn công tác, y tế Cơ quan | VP |: | VP.6 |
| M.07 | Quốc phòng, an ninh cơ sở và phòng cháy chữa cháy | quốc phòng, quân sự, dân quân tự vệ, PCCC, cứu nạn cứu hộ, an ninh trật tự cơ quan | VP |: | VP.7 |
| M.08 | Văn thư, con dấu và lưu trữ | văn thư, con dấu, lưu trữ, nộp lưu, Lưu trữ Lịch sử Nhà nước, kiểm tra nghiệp vụ văn thư | VP |: | VP.8 |
| M.09 | Lịch sử và truyền thống doanh nghiệp | Bảo tàng Bưu điện, phòng truyền thống, di tích, Bà mẹ Việt Nam anh hùng, tìm kiếm liệt sĩ, ngày truyền thống | VP | TT | VP.9 |
| N.01 | Rủi ro chuyên môn tại từng Ban | quản trị rủi ro trong lĩnh vực chuyên môn | Ban phụ trách lĩnh vực | CL ⚠; KSNB | KHDT.7; CLSP.10; PTTT.7; TT.7; CN.9; HTQT.7; NL.9; PCTT.8; KTTC.7 ⚠ |
| N.02 | Quy định, quy trình phối hợp theo chuyên môn | quy chế quản lý, quy trình phối hợp theo lĩnh vực, cung cấp thông tin cho Ban chủ trì | Ban phụ trách lĩnh vực | Các Ban liên quan | KHDT.9; CLSP.12; PTTT.9; TT.9; CN.11; HTQT.9; NL.11; PCTT.10; KTTC.9 ⚠; CL.10 ⚠; VP.11 |
| N.03 | Báo cáo quản trị định kỳ, đột xuất theo từng lĩnh vực | báo cáo chuyên đề, báo cáo quản trị lĩnh vực | Ban phụ trách lĩnh vực (không suy ra thẩm quyền báo cáo toàn Tập đoàn) |: | KHDT.8; CLSP.11; PTTT.8; TT.8; CN.10; HTQT.8; NL.10; PCTT.9; VP.10; KTTC.8 ⚠; CL.9 ⚠ |
| Y.11 | Báo cáo và quan hệ quản lý của Viễn thông tỉnh/thành phố | quyền nghĩa vụ Giám đốc Viễn thông tỉnh, quan hệ quản lý, bảo mật tài liệu tại tỉnh | VTT | NL; KTTC ⚠ | VTT.14 |
| Y.12 | Trách nhiệm phối hợp R&D và quản trị tài sản nghiên cứu | phòng Lab, cơ sở dữ liệu KHCN, tài sản nghiên cứu | RD ⚠ |: | RD.6, 9 ⚠ |
