# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude (Claude Code, trong VS Code). Claude có công cụ tìm kiếm web và đọc trang web, nên tự mở nguồn để trích con số.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề | Claude đọc README, RUBRIC, docs trong repo và tóm tắt các việc phải làm | Đọc bản tóm tắt, chọn ngành Giáo dục / AI tutor | Bản tóm tắt dựa trên file trong repo, không có thông tin từ ngoài |
| Tìm case | Claude tìm kiếm web và gợi ý 4 hướng: thuật toán điểm A-level của Ofqual 2020, nghiên cứu Stanford về GPT detector, Turnitin AI detection, Proctorio ở VU Amsterdam | Chọn làm Ofqual (case 1), Stanford (case 2), Turnitin (case 3) | Claude đọc kết quả tìm kiếm về Proctorio, thấy phán quyết cuối (10/2023) kết luận trường **không** phân biệt đối xử và gần như không có con số, nên bỏ case này |
| Industry Risk Snapshot | Claude viết bản nháp 4 dòng | Đọc lại bản nháp | Câu "QĐ 33/2026 xếp giáo dục vào lĩnh vực rủi ro cao" lấy từ [docs/03](../docs/03-industry-snapshot.md) của repo (dẫn slide trang 34), không phải từ AI tự nghĩ ra |
| Case 1 (Ofqual) | Claude mở bài Tes (13/08/2020) và trang GOV.UK (17/08/2020), trích con số, viết nháp Brief Case và Harm Map | Yêu cầu Claude viết, đọc lại bản nháp | Sửa một con số: lúc gợi ý case, Claude nói "3,3% bị hạ 2 bậc" (lấy từ kết quả tìm kiếm); khi đọc bài Tes, con số đúng là "3,5% bị hạ từ 2 bậc trở lên", nên bài dùng 3,5%. Bài The Next Web không mở được (lỗi 403) nên không dùng. Ý "học sinh trường khó khăn bị hạ nhiều hơn" không có trong 2 nguồn đã đọc nên chỉ ghi ở phần "Chưa có bằng chứng" |
| Case 2 (Stanford GPT detector) | Claude đọc toàn văn bài báo trên PMC (*Patterns*, 10/07/2023), trích con số, viết nháp | Yêu cầu Claude viết, đọc lại bản nháp | Sửa: lúc gợi ý, Claude dùng phân số "18/91" và "89/91" lấy từ kết quả tìm kiếm; bài báo chỉ ghi phần trăm (19,8% và 97,8%), nên bài chỉ dùng phần trăm. Con số 61,3% (Claude từng ghi là "61,22%" khi tìm kiếm) được xác nhận đúng là 61,3% trong bài báo |
| Case 3 (Turnitin) | Claude đọc bài Higher Ed Dive (07/06/2023), trích con số, viết nháp | Yêu cầu Claude viết, đọc lại bản nháp | Hai bài blog của Turnitin chặn truy cập tự động (lỗi 403), nên **bỏ** các con số "4% nhận nhầm ở mức câu" và "dưới 1% ở mức bài" mà Claude từng gợi ý từ kết quả tìm kiếm. Probability vì vậy ghi "Chưa đủ dữ liệu để đánh giá" |