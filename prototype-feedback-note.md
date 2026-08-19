# Prototype Feedback Note

**Tester/context:** Tester 3 — bạn hay học online, có thói quen bôi vàng tài liệu.

| Observation | Note |
| :--- | :--- |
| **First action** | Bấm vào Option A đầu tiên, kéo thả thử. Lỡ tay bấm nút xóa, note biến mất, bạn ý giật mình. |
| **Chỗ dừng, do dự hoặc hiểu sai** | Sang Option C, thấy AI tự viết ra cả đoạn dài, bạn ý dừng lại hỏi "nhỡ nó viết sai thì sao, sửa cả đống chắc mệt lắm". |
| **Evidence được đọc hay bỏ qua** | Có nhìn qua phần note nháp nhưng chủ yếu để xem cái flow hoạt động như thế nào, không đọc kỹ nội dung. |
| **Cách tester sửa hoặc lấy lại control** | Thử nhấp vào text để sửa thẳng, nhưng bị lỗi font/mất chữ. Bạn ý cũng không biết bấm vào đâu để "làm lại" nên thôi bỏ qua. |
| **Option được chọn** | C, nhưng muốn nó lai thêm chút tính năng của B |
| **Lý do và trade-off** | Bạn ý nói thẳng: "Option C xịn hơn, nhưng mà AI viết sai thì mình phải ngồi sửa cả đống, mệt lắm". Đề xuất của bạn là: "hay là mình cho nó gom xong, mình xóa bớt mấy cái không cần rồi mới bảo AI viết, vậy đỡ hơn". |
| **Evidence chống lại kỳ vọng của nhóm** | Nhóm tưởng user sẽ tin AI và để AI làm hết, nhưng Tester 3 lại muốn sửa trước khi AI viết, không phải sửa sau. |

## Phân tích (Tách lớp)
* **OBSERVED:** Tester chọn C, khen nhanh và tiện, nhưng lo ngại về việc phải đọc và sửa lại cả đoạn dài nếu AI gom nhầm. Tự đề xuất muốn được lọc highlight trước rồi mới bảo AI tổng hợp.
* **INTERPRETED:** Có thể user không ngại AI làm, nhưng ngại cái cảm giác không kiểm soát được đầu vào — vì sửa kết quả cuối mệt hơn nhiều so với bỏ bớt một vài ý từ đầu.
* **DECIDED — NEXT CHANGE:** Thử kết hợp B và C: AI vẫn tự gom highlight lại, nhưng trước khi viết ra bản note hoàn chỉnh thì cho user xem danh sách và tự bỏ bớt những ý không cần. Xong mới nhấn "Viết note".
* **STILL UNPROVEN:** Chưa biết cái bước "lọc trước khi AI viết" đó có làm user cảm thấy lề mề như Option B không hay vẫn còn cảm giác nhanh.
