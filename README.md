# Bài tập Lab Day 18: Prototype & A/B/C Test

## 1. Thông tin cá nhân và nhóm
* **Mã học viên (MHV):** 2A202601125
* **Họ và tên:** Tạ Thị Nga
* **Tên nhóm:** Vươn lên chính mình
* **Thành viên:** Tạ Thị Nga (2A202601125), Trần Hoài Nam (2A202601751), Vũ Huy Hoàng (2A202601057)
* **Case đã chọn:** Case B — AI Notes

## 2. Hypothesis Problem
Khi học xong các bài dài và nhiều kiến thức khó, học viên gặp khó khăn trong việc lưu trữ, tìm lại và hệ thống hóa kiến thức để ôn thi vì đống ghi chú nằm rải rác ở nhiều nơi, không có cấu trúc và tốn quá nhiều thời gian (30-45 phút) để gom lại, dẫn đến họ nản lòng, trì hoãn ôn tập, bỏ xó đống note và cuối cùng phải đi mượn vở bạn học vẹt sát giờ thi.

## 3. Three Solution Options
* **Option A (User-led):** User tự tập hợp và tổ chức note vào không gian chung bằng tag/nhóm. AI không suy luận hay tạo chữ (No-inference).
* **Option B (AI-assisted):** Learner thả nội dung vào, AI phân loại, gom nhóm và đề xuất cấu trúc. User kiểm soát đầu vào và duyệt đầu ra.
* **Option C (AI-generated):** AI tự động lấy toàn bộ highlight/note để đẻ ra bản note có cấu trúc hoàn chỉnh. User bấm nút và ngồi chờ kết quả.
* **Link Prototype:** [prototype-link.md](./prototype-link.md)

## 4. Đóng góp của em trong nhóm
* **Phụ trách Option:** Chịu trách nhiệm thiết kế, code UI và logic cho Option C (AI-generated Personal Notes).
* **Đóng góp chung:** Cùng nhóm thảo luận Chặng 1, 2, 3 (chốt Hypothesis Problem, lên ý tưởng 3 options và lập bảng Human-AI Decision Table). Xây dựng layout chung (Common Context) để cả nhóm dùng chung.
* **Facilitation và Feedback:** Trực tiếp tiến hành phiên test A/B/C với bạn Linh (người dùng thử). Tổng hợp, viết tài liệu Prototype Feedback Note và Group Feedback Synthesis sau khi có kết quả từ các bạn Nam, Hoàng.

## 5. Prototype Feedback
*(Đã hoàn thiện sau Chặng 6)*
* **Observation từ phiên facilitate:** Tester 3 có thói quen dùng highlight, ban đầu thấy Option C rất xịn vì tự động hoàn toàn. Nhưng khi nghĩ đến rủi ro "nhỡ AI viết sai", tester không muốn chờ AI viết xong mới đi sửa, mà đề xuất "tự sửa xóa bên này" (chỉnh sửa list highlight) trước khi cho AI viết ra bản cuối.
* **Ba-feedback synthesis:** Khác biệt lớn giữa 3 tester: Tester 1 thích tự kéo thả (Option A) để minh bạch, Tester 2 siêu lười nên chọn Option C vô điều kiện, còn Tester 3 thích Option C nhưng lại muốn có thêm bước kiểm duyệt đầu vào (của Option B) để an tâm. Điểm chung là user luôn giằng xé giữa "tốc độ" và "quyền kiểm soát".
* **Next Change:** Nhóm quyết định kết hợp Option B và C. Mặc định AI sẽ tự động tạo danh sách các note (tiết kiệm công sức chọn lọc), sau đó hiển thị để user "tự sửa xóa bên này" (xóa hoặc tinh chỉnh nhanh dàn ý). Khi user xác nhận, AI mới đẻ ra văn bản cuối cùng.
* **Still Unproven:** Chưa rõ nếu bắt người dùng "sửa xóa bên này" (dù AI đã làm sẵn) thì thao tác đó có gây cảm giác "rườm rà như làm quiz" giống như phản hồi của Tester 2 về Option B hay không. Cần test lại UI để đảm bảo sự nhẹ nhàng.

## 6. AI Support Log
*(Tham khảo file [ai-support-log.md](./ai-support-log.md) để xem chi tiết)*
* **AI đã giúp gì:** Review hộ xem 3 Options đã đủ khác biệt chưa (Chặng 2), dựng form HTML/CSS với animation loading giả lập cho Option C (Chặng 4).
* **Có điểm nào sai/hời hợt:** Toàn xúi để AI tự làm hết mọi thứ, vẽ vời thêm tính năng râu ria không đúng trọng tâm Task, bỏ qua mất tiêu cái luồng lùi (Recovery) cho user.
* **Em đã tự sửa thế nào:** Tự chốt lại bảng Human-AI Design, tự thêm mấy nút "Sửa thủ công" và luồng highlight `<mark>` để chứng minh nguồn dữ liệu (Evidence) cho user.
