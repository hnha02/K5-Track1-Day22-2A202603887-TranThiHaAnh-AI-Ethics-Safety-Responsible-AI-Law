# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

> **Ghi chú: làm một mình.** Tôi vắng Bài tập 2 nên tự làm phần A (dòng ngành của mình) và phần B chỉ từ 3 case của mình, theo quy tắc "Vắng Bài tập 2" ở [RUBRIC](../RUBRIC.md). Vì chỉ có một ngành, phần B so sánh **giữa các case trong ngành giáo dục**, không so sánh giữa các ngành.

- Bàn số: Không có (làm một mình)
- Thành viên và ngành: Trần Thị Hà Anh — Giáo dục / AI tutor

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Giáo dục / AI tutor (Trần Thị Hà Anh) | **Cao.** AI chấm hoặc điều chỉnh điểm và gắn cờ gian lận, ảnh hưởng trực tiếp tới việc tốt nghiệp và vào đại học; người bị ảnh hưởng phần lớn chưa thành niên và khó phản đối kết quả (Snapshot dòng 2) | Opportunity loss · Dignity loss (case 1 Ofqual; lặp lại ở case 2 và 3) | Case 1: Model và Safety system / quy trình (**giả thuyết**). Case 2: Model (có căn cứ một phần) và UX (**giả thuyết**). Case 3: Model (có căn cứ một phần) và UX (có căn cứ: Turnitin sửa giao diện bằng dấu hoa thị) | Bắt buộc: giáo viên và hội đồng thi xem lại điểm bị AI hạ **trước khi công bố**; giảng viên và hội đồng kỷ luật xem xét cảnh báo gian lận **trước khi** lập biên bản, cho học sinh giải trình; có kênh phúc khảo do người xử lý (Snapshot dòng 4) |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | (Làm một mình, chỉ có một ngành.) Trong giáo dục, **AI quyết định thẳng** (thay điểm, công bố ngay) có mức high stakes cao hơn **AI chỉ đưa tín hiệu** cho giáo viên (điểm "AI %"). Ofqual ảnh hưởng tới 39,1% số điểm A-level và phải đảo ngược toàn bộ; công cụ phát hiện AI vẫn có giáo viên đứng giữa, dù người đó có thể tin công cụ quá mức | Thuật toán điểm A-level Ofqual 2020 (Hà Anh — Giáo dục); Turnitin AI detection 2023 (Hà Anh — Giáo dục) |
| Harm nào hay lặp lại? | **Opportunity loss** và **dignity loss** xuất hiện ở cả 3 case: học sinh bị đánh giá thấp hơn năng lực thật hoặc bị nghi gian lận oan. Người chịu hại luôn là **người học, không phải người dùng công cụ** | Ofqual 2020 (Hà Anh — Giáo dục); nghiên cứu GPT detector của Stanford 2023 (Hà Anh — Giáo dục); Turnitin 2023 (Hà Anh — Giáo dục) |
| Layer nào hay bắt đầu lỗi? | **Model** xuất hiện ở cả 3 case, nhưng chỉ có căn cứ một phần ở case 2 và 3; ở case 1 là giả thuyết. **UX** (không báo độ không chắc chắn) có căn cứ ở case 3, giả thuyết ở case 2. Kết luận này phần lớn là **giả thuyết**, vì các nguồn hiếm khi công bố kiến trúc hệ thống | Stanford GPT detector (perplexity, Hà Anh — Giáo dục); Turnitin thêm dấu hoa thị (Hà Anh — Giáo dục); Ofqual (giả thuyết, Hà Anh — Giáo dục) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | (Làm một mình.) Trong giáo dục, cần chặt nhất ở bước **trước khi công bố điểm hoặc trước khi kết luận gian lận**: sai ở đây thì khó sửa, vì học sinh có thể mất suất đại học hoặc mang tiếng trước khi được phúc khảo. Không được dùng điểm phát hiện AI làm bằng chứng duy nhất | Ofqual 2020: điểm sai được công bố 13/8 và đến 17/8 mới đảo ngược (Hà Anh — Giáo dục); Stanford: tác giả khuyên không dùng GPT detector trong đánh giá (Hà Anh — Giáo dục) |
