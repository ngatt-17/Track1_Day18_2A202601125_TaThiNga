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

## 4. Đóng góp của tôi trong nhóm
* **Phụ trách Option:** Chịu trách nhiệm thiết kế, code UI và logic cho Option C (AI-generated Personal Notes).
* **Đóng góp chung:** Cùng nhóm thảo luận Chặng 1, 2, 3 (chốt Hypothesis Problem, lên ý tưởng 3 options và lập bảng Human-AI Decision Table). Xây dựng layout chung (Common Context) để nhóm tái sử dụng.
* *(Mai điền tiếp: Facilitation, observation hoặc tổng hợp feedback sau khi test).*

## 5. Prototype Feedback
*(Đang cập nhật - Sẽ điền sau khi thực hiện test ở Chặng 5 và 6)*
* **Observation từ phiên facilitate:** Đang cập nhật
* **Ba-feedback synthesis:** Đang cập nhật
* **Next Change:** Đang cập nhật
* **Still Unproven:** Đang cập nhật

## 6. AI Support Log
*(Tham khảo file [ai-support-log.md](./ai-support-log.md) để xem chi tiết)*
* **AI đã giúp gì:** Review độ khác biệt của 3 Options (Chặng 2), dựng khung HTML/CSS và animation giả lập cho prototype Option C (Chặng 4).
* **Có điểm nào sai/hời hợt:** Hay gợi ý cơ chế giống nhau (toàn tự động hóa hoàn toàn), vẽ vời thêm tính năng thừa không đúng trọng tâm Task, bỏ quên cơ chế Control/Recovery.
* **Bạn đã tự sửa thế nào:** Tự chốt lại bảng Human-AI Design, tự thêm nút "Sửa thủ công" (Recovery) và luồng hiển thị highlight `<mark>` để minh bạch hóa nguồn dữ liệu (Evidence) trong code prototype.
