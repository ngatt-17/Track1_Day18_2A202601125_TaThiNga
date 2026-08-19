# Group Feedback Synthesis

| Nội dung | Feedback 1 (Tester 1) | Feedback 2 (Tester 2) | Feedback 3 (Tester 3) | Pattern hoặc khác biệt |
| :--- | :--- | :--- | :--- | :--- |
| **First action** | Bấm vào Option A trước, thử kéo thả thủ công. | Bấm thẳng vào Option C vì "muốn có sẵn tổng hợp luôn". | Đi qua lần lượt từ A, B rồi sang C, chủ yếu tự đo đố xem tính năng đầu tiên làm gì. | Cả ba không ai đọc hướng dẫn, cứ tự bấm thử trước. |
| **Breakdown chính** | Kéo từng cái mất công, muốn có nút "gom hết vào" cho nhanh. | Ghét Option A vì "tốn thời gian text note lại rồi", và chê B "bắt xác nhận nhiều quá như làm quiz". | Kìm ở Option C: "AI viết thì mình phải ngồi sửa cả đống nếu nó sai, mệt lắm". | User lười thì ghét các bước thủ công và trung gian, nhưng lại sợ AI viết hộ sai rồi phải sửa. |
| **Cách lấy lại control** | Thoải mái kéo thả và xóa trong Option A. | Tin AI 100%, không cần confirm gì thêm. | Muốn tự lọc highlight đầu vào trước, rồi mới bảo AI viết. | Khi sai, cả ba đều thích sửa ngay chỗ đó, không ai muốn làm lại từ đầu. |
| **Option được chọn** | A — "tự sắp xếp bằng tay cho nó minh bạch" | C — "muốn có sẵn tổng hợp luôn, chứ không phải đi ngồi gán lại từng cái" | C nhưng muốn lai với B: lọc xồng rồi mới cho AI viết | Mỗi người chọn khác nhau tuỳ mức độ lười và muốn kiểm soát đến đâu. |
| **Trade-off** | Chấp nhận tốn công để yên tâm. | Bỏ qua hết, để AI làm xong rồi xem. | Chấp nhận thêm 1 bước lọc nhẹ để đổi lấy bản note đúng hơn. | Kiểm soát nhiều thì tốn công, buông hết cho AI thì sợ sai. |

## Kết luận nhóm
* **Hướng đi tiếp theo:** Nhóm quyết định kết hợp ưu điểm của B và C. AI sẽ tự động gom tất cả highlight vào (để người dùng không phải kéo thả thủ công), nhưng sẽ dừng lại một nhịp để người dùng quét qua danh sách, xóa bớt những ý không cần thiết trước khi nhấn nút "Viết note". Việc chỉnh sửa nội dung sau đó sẽ thực hiện trực tiếp trên văn bản chứ không dùng nút "Regenerate" toàn bộ.
* **Tại sao nhóm chốt như vậy:** Ý tưởng này đến từ feedback của Tester 3 ("tự sửa input trước khi AI viết"). Nó giải quyết được nỗi lo AI "viết linh tinh" mà vẫn đảm bảo tiêu chí nhanh gọn của Tester 2 (không bắt user confirm từng bước rườm rà như Option B cũ).
* **Rủi ro còn tồn đọng:** Vẫn chưa chắc chắn liệu bước "lọc ý" này có khiến người dùng cảm thấy bị phiền hay chậm giống như đang làm quiz hay không. Cần phải prototype lại luồng UI này và test kỹ để đảm bảo độ mượt mà.
