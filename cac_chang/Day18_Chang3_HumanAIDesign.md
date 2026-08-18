# 5. Chặng 3 — Human–AI Design pass · 30 phút

Chỉ review critical interaction cần test. Không thiết kế toàn bộ product và không thêm một màn hình cho mỗi tiêu chí.

## 1. Bốn quyết định thiết kế

**Expectation (Kỳ vọng)**
* Trước khi AI hoạt động, user có hiểu AI sắp làm gì không?
Với Option A, user tự làm nên họ hiểu rõ 100%. Với Option B, có nút "Nhờ AI sắp xếp" nên user biết AI sẽ vô phụ gom nhóm. Với Option C, nút "Tạo AI Notes tự động" nói lên tất cả, bấm vô là AI cân hết.
* Capability và limit nào cần nói rõ?
Cần hiện cái dòng nho nhỏ để báo cho user biết: "AI chỉ xào nấu lại từ những dòng bạn đã highlight thôi nhé, nếu bạn highlight thiếu ý thì AI cũng không tự chế thêm nội dung mới đâu".

**Role and Agency (Vai trò và Quyền lực)**
* User làm phần nào? AI làm phần nào?
Option A: User gánh tạ 100%. Option B: User rắc thính (chọn highlight), AI cắn câu (gom nhóm, lên khung). Option C: AI làm từ A-Z, user ngồi coi rồi duyệt.
* AI Act, Ask hay Don't Act tại critical moment?
Option A là Don't Act (AI ngủ). Option B là Ask (AI đề xuất cấu trúc, hỏi ý kiến user). Option C là Act (AI tự động làm rẹt rẹt luôn).
* Nếu AI sai, user mất gì và sai có dễ phát hiện không?
Mất công phải ngồi đọc và sửa lại. Rất dễ phát hiện vì tụi mình sẽ code cho bản note giữ nguyên các ý chính của highlight, nếu AI ghép nhầm định nghĩa vào phần ví dụ là nhìn vô thấy cấn liền.

**Evidence and Uncertainty (Bằng chứng và Độ không chắc chắn)**
* User cần biết AI dựa vào tín hiệu hoặc dữ liệu nào?
Trong văn bản AI sinh ra, những chỗ nào lấy ý từ highlight sẽ được giữ nguyên màu bôi vàng (hoặc có icon trích dẫn), để user lướt qua là biết "À đoạn này nó lấy từ cái highlight số 1".
* Nếu AI không chắc, hệ thống thể hiện ra sao?
Cảnh báo nhẹ: "Có 2 dòng highlight hơi cụt lủn chưa rõ ngữ cảnh, tui chưa phân loại được, bạn muốn tự nhét vô nhóm nào?".

**Control and Recovery (Kiểm soát và Phục hồi)**
* User preview, edit, reject, stop, undo hoặc dismiss ở đâu?
Option A: User tự xóa thư mục. Option B: Bấm "Reject" cái đề xuất của AI và tự kéo tay. Option C: Có nút "Regenerate" bắt AI làm lại từ đầu, hoặc click vô text để tự cào phím sửa.
* Sau khi AI sai, user tiếp tục task ban đầu bằng đường nào?
Thì dẹp AI qua một bên, tự lấy bàn phím gõ tay và kéo thả như một ứng dụng note truyền thống (Option A) thôi =))

## 2. Human–AI Decision Table

| Human–AI decision | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| User làm gì? AI làm gì? | User tự tạo tag, tự kéo highlight vô. AI nghỉ khỏe. | User chọn đống highlight đầu vào. AI đề xuất khung sườn và phân nhóm. | User bấm nút. AI tự đi quét highlight và đẻ ra bản note hoàn chỉnh. |
| AI Act / Ask / Don't Act? Vì sao? | **Don't Act**. Vì đây là bản đối chứng, không có AI để xem user có than mệt không. | **Ask**. Vì AI chỉ dựng khung nháp, user gật đầu (Approve) thì nó mới thành note. | **Act**. Vì bản chất của C là AI xông xáo, muốn tự động hóa hoàn toàn. |
| User hiểu capability/limit bằng gì? | Màn hình nhắc: "Tự tạo nhóm và kéo thả nhé". | Thông báo: "AI sẽ tổ chức lại 5 ý bạn vừa chọn". | Tooltip chà bá: "Note được tổng hợp tự động từ 5 highlight của bạn". |
| Evidence/uncertainty được thể hiện thế nào? | (AI không làm nên không có vụ này) | Các thẻ highlight được gom vô từng mục vẫn giữ nguyên màu gốc để đối chiếu. | Có icon trích dẫn [1], [2] đính kèm vào các câu AI viết để link về nguồn. |
| User kiểm soát và recovery thế nào? | Tự tay xóa tag, gỡ nhóm. | Bấm nút "Sửa cấu trúc" để đạp đổ cái khung AI vừa dựng, tự dựng lại. | Bấm nút Regenerate (làm lại) hoặc nhấp vào text gõ sửa trực tiếp. |
| Feedback and data check — khi liên quan | (Không áp dụng) | Nút "Báo cáo phân loại sai". | Nút Thích/Không thích (Thumb up/down) dưới bản note. |
