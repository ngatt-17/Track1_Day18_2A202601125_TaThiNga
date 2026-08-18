# 4. Chặng 2 — Chọn ba Solution Options · 20 phút

## 1. Mở lại Solution Parking Lot
Đọc lại các hướng đã park ở Day 17. Không cần nghĩ thêm một quota ý tưởng mới. Chỉ bổ sung một hướng khi pool hiện tại:
* toàn là cùng một cơ chế;
* chỉ thay UI hoặc wording;
* không có hướng user-led/no-inference hoặc human escalation khi context cần;
* không tạo được ba options cùng giải một task.

Nhóm quyết định bổ sung hướng "user-led/no-inference" để làm mốc đối chứng, và đẩy dần mức độ can thiệp của AI lên để tạo ra phổ 3 option hoàn chỉnh.

## 2. Chọn ba cách giải
Ba options cùng xuất phát từ một Hypothesis Problem nhưng đại diện cho ba solution hypotheses khác nhau.

Những thứ phải giữ nguyên

| Thành phần | Quyết định chung cho A/B/C |
| :--- | :--- |
| Target user | Học viên đang cày mấy môn học dài, nhiều lý thuyết khó nhằn. |
| Situation | Khi vừa học xong một bài, trên hệ thống đang lưu tầm 5-6 cái highlight nằm rải rác. |
| Task | Phải gom đống highlight đó lại thành một bản note gọn gàng, có cấu trúc để chuẩn bị ôn thi. |
| Desired outcome | Có ngay bản tóm tắt ngon lành mà không phải mất 30-45 phút hì hục copy/paste. |
| Content/data fixture | Giả định bài đang học là "Quy trình thiết kế UX" (có highlight về Research, Wireframe, Testing...). |

Những thứ được phép khác

| Thành phần | Option A (User-led Organized Notes) | Option B (AI-assisted Note Organizer) | Option C (AI-generated Personal Notes) |
| :--- | :--- | :--- | :--- |
| Solution mechanism | User tự tập hợp và tổ chức note vào không gian chung bằng tag/nhóm. AI không suy luận hay tạo chữ. | Learner thả nội dung vào, AI phân loại, gom nhóm và đề xuất cấu trúc. | AI tự động lấy toàn bộ highlight/note để đẻ ra bản note có cấu trúc hoàn chỉnh. |
| User làm gì? | Tự tạo folder/tag, tự kéo highlight vào các nhóm tương ứng. | Chọn những highlight quan trọng đẩy cho AI, sau đó review lại kết quả. | Bấm nút khởi tạo. Ngồi chờ và review lại bản cuối cùng. |
| AI làm gì? | Không làm gì cả (No-inference). Chỉ là tool quản lý note bình thường. | Đọc các ý user đã chọn, phân loại chúng vào các mục và đề xuất cấu trúc bài. | Tự động quét sạch dữ liệu, tự suy luận cấu trúc và kết nối các ý lại. |
| Trigger | User chủ động tạo Tag/Nhóm mới. | User chọn xong highlight và ấn nút "Nhờ AI sắp xếp". | Nút bấm "Tạo AI Notes" bự chà bá ở cuối bài học. |
| Trade-off chính | Cực an toàn, không sợ AI bịa sai, nhưng tốn công sức làm bằng tay (không khác gì làm thủ công). | Tốn xíu công chọn lọc đầu vào, nhưng đảm bảo bản note đi đúng trọng tâm của user. | Siêu nhanh gọn lẹ, nhưng AI dễ tự biên tự diễn, gom sai nhóm hoặc rớt ý quan trọng. |

Distance check
Hoàn thành ba câu mà không nhắc màu, layout hoặc wording:
A khác B vì ở A, không có bóng dáng AI nhúng tay vào nội dung (no-inference), user phải tự làm hết; còn ở B, AI nhảy vào giúp tổ chức cấu trúc.
B khác C vì ở B, user là người kiểm soát đầu vào (chọn cái nào AI mới được lấy); còn C thì AI tự động quét sạch đầu vào và tự quyết định mọi thứ.
A khác C vì hai thái cực đối lập 100%: A là con người cày cuốc thủ công, còn C là ủy quyền toàn bộ cho máy móc sinh sát.
