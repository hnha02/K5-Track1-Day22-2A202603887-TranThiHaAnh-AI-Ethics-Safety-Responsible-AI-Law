# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Bàn Tròn Tròn
- Thành viên và ngành: Trần Thị Hà Anh — Giáo dục / AI tutor; Phùng Thị Nhài — Y tế / symptom checker / health assistant; Hoàng Minh Diệp — HR / tuyển dụng

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Giáo dục / AI tutor (Trần Thị Hà Anh) | **Cao.** AI chấm hoặc điều chỉnh điểm và gắn cờ gian lận, tức là quyết định chứ không chỉ gợi ý; ảnh hưởng trực tiếp tới tốt nghiệp và vào đại học; người bị ảnh hưởng phần lớn chưa thành niên và khó phản đối | Opportunity loss · Dignity loss · Mất lòng tin vào thể chế (case Ofqual A-level 2020) | **Giả thuyết:** Model (mô hình chuẩn hóa thống kê) và Safety system / quy trình (không có người xem lại các trường hợp bị hạ điểm trước khi công bố) | Giáo viên và hội đồng thi xem lại điểm bị AI hạ **trước khi công bố**; giảng viên và hội đồng kỷ luật xem cảnh báo gian lận **trước khi** lập biên bản, cho học sinh giải trình; có kênh phúc khảo do người xử lý |
| Y tế / symptom checker / health assistant (Phùng Thị Nhài) | **Cao.** Ảnh hưởng tới sức khỏe và tính mạng, khó đảo ngược; bệnh nhân không biết và không phản đối được kết quả của thuật toán | Injury (nguy cơ) · Misinformation · Financial loss (case Epic Sepsis Model) | Model: **có căn cứ một phần**; Safety system (ngưỡng cảnh báo): **giả thuyết** | Bác sĩ xem mọi cảnh báo của AI **trước khi ra y lệnh**, có quyền gạt và ghi lý do; hội đồng kiểm định model **định kỳ**; symptom checker chuyển sang người **ngay khi** gặp dấu hiệu nguy hiểm |
| HR / tuyển dụng (Hoàng Minh Diệp) | **Cao.** Ở bước sàng lọc đầu, hồ sơ bị AI loại thường không ai đọc lại nên trên thực tế AI quyết định ai đi tiếp; chạm tới việc làm, thu nhập, quyền không bị phân biệt đối xử; ứng viên khó phản đối | Opportunity loss · Dignity loss (case Mobley v. Workday) | **Giả thuyết:** Model và dữ liệu huấn luyện; quy trình phía doanh nghiệp (hồ sơ bị AI loại mà không ai đọc lại) | Recruiter đọc lại hồ sơ bị AI loại (mẫu ngẫu nhiên và toàn bộ ca sát ngưỡng) **trước khi** gửi thư từ chối và chốt danh sách phỏng vấn, có quyền gạt và ghi lý do; HR cùng pháp chế kiểm tra tỷ lệ đậu/rớt theo giới và tuổi **mỗi quý**; ứng viên được báo có AI tham gia và có kênh yêu cầu người xem lại |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả 3 ngành đều tự chấm **Cao**. **Y tế** high stakes nhất, vì sai sót có thể gây tổn hại sức khỏe hoặc tử vong và không đảo ngược được. Giáo dục và HR gây mất cơ hội, nghiêm trọng nhưng vẫn còn cách sửa (phúc khảo, đảo ngược điểm, khiếu nại, kiện) | Epic Sepsis Model (Nhài — Y tế): model bỏ sót 67% ca sepsis; Ofqual A-level 2020 (Hà Anh — Giáo dục): điểm bị hạ nhưng đảo ngược được sau 4 ngày; Mobley v. Workday (Diệp — HR): vẫn còn đường kiện |
| Harm nào hay lặp lại? | **Opportunity loss** và **dignity loss** lặp lại ở 2 trên 3 ngành (Giáo dục, HR). Ở cả 3 case, người chịu hại chính là **người không dùng công cụ** (học sinh, bệnh nhân, ứng viên) và họ thường không biết AI đã tham gia quyết định | Ofqual A-level 2020 (Hà Anh — Giáo dục); Mobley v. Workday (Diệp — HR); Epic Sepsis Model (Nhài — Y tế): bệnh nhân là người chịu hại |
| Layer nào hay bắt đầu lỗi? | **Model** xuất hiện ở cả 3 case nhưng chỉ có căn cứ một phần ở case Y tế; ở Giáo dục và HR là giả thuyết. **Safety system / quy trình** (thiếu người xem lại, ngưỡng cảnh báo) cũng xuất hiện ở cả 3 case, đều là **giả thuyết**. Vì phần lớn là giả thuyết, kết luận của bàn cũng chỉ là giả thuyết: lỗi thường bắt đầu từ model, nhưng tác hại xảy ra được là do quy trình không có chốt chặn con người | Epic Sepsis Model (Nhài — Y tế): model có căn cứ một phần, ngưỡng cảnh báo là giả thuyết; Ofqual A-level 2020 (Hà Anh — Giáo dục): giả thuyết; Mobley v. Workday (Diệp — HR): giả thuyết |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Y tế** cần chặt nhất: bác sĩ xem mọi cảnh báo trước khi ra y lệnh, và model phải được kiểm định độc lập định kỳ. Pattern chung của cả 3 ngành: chốt chặn con người phải đặt **trước hành động khó đảo ngược** (ra y lệnh, công bố điểm, gửi thư từ chối). HR còn cần kiểm tra theo nhóm, vì một công cụ dùng chung có thể loại cùng một nhóm ứng viên ở nhiều công ty | Epic Sepsis Model (Nhài — Y tế); Ofqual A-level 2020 (Hà Anh — Giáo dục): điểm sai công bố 13/8, đến 17/8 mới đảo ngược; Mobley v. Workday (Diệp — HR): công cụ dùng chung ở nhiều công ty |
