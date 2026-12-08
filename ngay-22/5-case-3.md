# 5 · Case study 3 — Turnitin thừa nhận công cụ phát hiện văn bản AI có tỷ lệ nhận nhầm cao hơn trong một số trường hợp (2023)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Turnitin · tính năng phát hiện văn bản do AI viết (AI writing detection), tích hợp trong công cụ kiểm tra đạo văn mà trường học và đại học dùng [1] |
| 2. Thời gian, địa điểm / bối cảnh | Năm 2023: tính đến 14/5/2023 công cụ đã kiểm tra 38,5 triệu bài nộp; đến tháng 6/2023 Turnitin công bố điều chỉnh sau khi phát hiện nhận nhầm [1] · bài báo [1] đăng trên Higher Ed Dive và K-12 Dive, tức bối cảnh là trường phổ thông và đại học · giáo viên dùng để kiểm tra bài nộp của học sinh, sinh viên |
| 3. AI được dùng để làm gì | Đọc bài nộp và báo phần trăm nội dung được cho là do AI viết, kèm đánh dấu các câu nghi do AI viết, để giáo viên xem xét khả năng vi phạm liêm chính học thuật [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra (lỗi sản phẩm được chính công ty thừa nhận).** Turnitin thừa nhận công cụ có tỷ lệ nhận nhầm (false positive) cao hơn "when less than 20% of AI writing is in a document" [1]. Công ty đổi sản phẩm: hiển thị dấu hoa thị khi điểm dưới 20% để báo điểm "less reliable", và nâng số từ tối thiểu để được chấm [1]. Theo nguồn, Turnitin "did not disclose the exact rate of discovered false positives" trong bài công bố này [1] |
| 5. Số liệu có nguồn | **38,5 triệu** bài nộp đã được công cụ kiểm tra, tính đến 14/5/2023 [1] <br> **9,6%** số bài đó bị báo có trên 20% nội dung AI; **3,5%** bị báo có trên 80% nội dung AI [1] <br> Ngưỡng **20%**: dưới mức này, tỷ lệ nhận nhầm cao hơn và điểm sẽ có dấu hoa thị [1] <br> Số từ tối thiểu để được chấm tăng từ **150** lên **300** từ [1] <br> Trước đó Turnitin nêu "**98%** confidence rate" khi phát hiện văn bản AI [1] |
| 6. Nguồn | [1] "Turnitin admits there are some cases of higher false positives in AI writing detection tool" · Higher Ed Dive (Anna Merod) · 07/06/2023 · https://highereddive.com/news/turnitin-false-positives-AI-detector/652356 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Turnitin thừa nhận nhận nhầm nhiều hơn khi bài có dưới 20% nội dung AI, và đã thêm dấu hoa thị, nâng số từ tối thiểu lên 300 [1]; công cụ đã kiểm tra 38,5 triệu bài tính đến 14/5/2023 [1]. <br> **Nhận định của tôi:** với quy mô hàng chục triệu bài, một tỷ lệ nhận nhầm dù nhỏ vẫn có thể là rất nhiều học sinh bị nghi oan; tôi không tính được con số cụ thể vì nguồn không công bố tỷ lệ nhận nhầm chính xác. Việc công cụ được tung ra rồi mới sửa sau vài tuần cho thấy học sinh là người "thử nghiệm" sản phẩm. Con số "98% confidence" có thể khiến giáo viên tin công cụ quá mức. <br> **Chưa có bằng chứng:** (a) tỷ lệ nhận nhầm chính xác: bài [1] nói Turnitin không công bố trong bài viết này; (b) số học sinh thật bị kỷ luật vì kết quả của Turnitin; (c) trong 9,6% bài bị báo trên 20% AI, bao nhiêu bài thật sự do AI viết; (d) cách các trường dùng điểm này trong quy trình kỷ luật. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi giáo viên mở báo cáo Turnitin và thấy một tỷ lệ "AI %" cùng các câu bị đánh dấu trên bài của học sinh, rồi quyết định có nghi ngờ gian lận hay không, nhất là với bài có điểm AI thấp (dưới 20%), là vùng công ty thừa nhận dễ nhận nhầm hơn [1] |
| 2. Stakeholder bị ảnh hưởng | Học sinh, sinh viên nộp bài (người bị chấm, không phải người dùng công cụ); giáo viên, giảng viên (người dùng công cụ); nhà trường, hội đồng kỷ luật; phụ huynh của học sinh K-12; Turnitin |
| 3. Failure mode | **Tin AI quá mức (over reliance):** công cụ được giới thiệu với "98% confidence rate" [1], và công ty phải thêm dấu hoa thị để giáo viên biết điểm "less reliable" [1], cho thấy nguy cơ giáo viên coi điểm là kết luận. <br> Kiểu lỗi gốc là **nhận nhầm (false positive)** của bộ phân loại. Trong 8 kiểu lỗi của slide, đây không khớp hẳn kiểu nào, nên tôi xếp hậu quả của nó vào "tin AI quá mức". Nguồn [1] không có số liệu theo nhóm người nên tôi **không** xếp vào thiên lệch |
| 4. Layer bắt đầu lỗi | **Model:** có căn cứ một phần. Turnitin thừa nhận nhận nhầm nhiều hơn với bài dưới 20% AI và ở các câu đầu, cuối bài, và đổi cách gộp câu ở các vị trí đó [1]. **Giao diện (UX):** có căn cứ một phần. Cách sửa của công ty là thêm dấu hoa thị vào giao diện để báo điểm "less reliable" [1]; việc trước đó giao diện không báo độ không chắc chắn là suy luận của tôi từ cách sửa này |
| 5. Harm xảy ra là gì? | **Học sinh, sinh viên:** bị đánh dấu sai là có nội dung AI (**đã xảy ra**: công ty thừa nhận có nhận nhầm [1], nhưng không công bố số bài); bị cáo buộc gian lận, trừ điểm (**nguy cơ**: nguồn không ghi nhận vụ cụ thể). <br> **Giáo viên:** ra quyết định dựa trên điểm kém tin cậy (**nguy cơ**). <br> **Nhà trường:** khiếu nại, tranh chấp kỷ luật (**nguy cơ**). <br> **Turnitin:** phải điều chỉnh sản phẩm và mất uy tín (**đã xảy ra** [1]) |
| 6. Harm lens | Dignity loss (bị nghi gian lận oan) · Opportunity loss (bị trừ điểm, kỷ luật) · Misinformation (điểm "AI %" trông chính xác nhưng kém tin cậy) |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Công cụ đã được dùng trên **38,5 triệu** bài nộp tính đến 14/5/2023 [1]. Đây là phạm vi **có thể bị ảnh hưởng**, không phải số bài bị nhận nhầm |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale dùng con số 38,5 triệu bài trong [1], nhưng chỉ là phạm vi sử dụng. Probability chưa đánh giá được vì nguồn [1] nói rõ Turnitin "did not disclose the exact rate of discovered false positives". Severity chưa đánh giá được vì nguồn không mô tả hậu quả thực tế với học sinh nào (bị kỷ luật hay không). Frequency chưa đánh giá được vì không có số vụ nhận nhầm theo thời gian |
