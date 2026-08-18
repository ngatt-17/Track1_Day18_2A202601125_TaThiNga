# AI Support Log

**AI đã giúp tôi ở đâu?**
Trong các chặng 1 đến 4 của bài Lab, mình dùng AI (Gemini) để review lại xem 3 Option tụi mình nghĩ ra đã đủ "Distance" (độ khác biệt) theo yêu cầu của Chặng 2 chưa. Ở Chặng 4, mình nhờ AI viết giùm cái khung HTML/CSS chia 2 cột và làm mấy cái animation loading giả lập cho Option C để tiết kiệm thời gian code giao diện, tập trung vào logic tương tác.

**AI sai, hời hợt hoặc làm các options giống nhau ở đâu?**
Lúc chốt bảng Human-AI Design ở Chặng 3, AI hay gom chung các cơ chế lại, lúc nào cũng gợi ý cho AI tự động làm hết (Act) mà bỏ quên mức độ Ask hoặc Don't Act. Thêm nữa, AI hay vẽ ra mấy tính năng thừa thãi (như tự làm mindmap, tự dịch) chứ không bám sát cái Task ban đầu là gom nhóm highlight.

**Tôi đã tự sửa hoặc quyết định lại điều gì?**
Mình đã gạt bỏ mấy gợi ý rườm rà của AI để tự chốt lại luồng phân chia quyền lực giữa người và máy. Ở code prototype Option C, mình tự thiết kế thêm đường lùi (Control/Recovery) là nút "Sửa thủ công" và "Làm lại", đồng thời giữ nguyên highlight màu vàng `<mark>` để user biết dữ liệu được lấy từ đâu (Evidence), thay vì để AI tự chế lời văn vô căn cứ.
