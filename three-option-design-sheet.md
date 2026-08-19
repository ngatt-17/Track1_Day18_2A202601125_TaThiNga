# Three-Option Design Sheet
*(Tổng hợp từ kết quả làm việc nhóm Chặng 1, 2, 3)*

## 1. Hypothesis Problem (Chặng 1)
Khi học xong các bài dài và nhiều kiến thức khó, học viên gặp khó khăn trong việc lưu trữ, tìm lại và hệ thống hóa kiến thức để ôn thi vì đống ghi chú nằm rải rác ở nhiều nơi, không có cấu trúc và tốn quá nhiều thời gian (30-45 phút) để gom lại, dẫn đến họ nản lòng, trì hoãn ôn tập, bỏ xó đống note và cuối cùng phải đi mượn vở bạn học vẹt sát giờ thi.

**Evidence ban đầu hỗ trợ giả thuyết:**
Cái note phỏng vấn của Nam và Nga khớp nhau như in. Tụi mình thấy rõ một cái vòng lặp thực tế: note lung tung -> tốn thời gian gom -> làm biếng ôn / đọc lại không hiểu -> nản bỏ xó -> mượn bài bạn.

**Điều vẫn chưa được chứng minh:**
Nếu có công cụ AI giúp dọn dẹp cái rào cản "tốn thời gian gom note", liệu người học có thực sự chủ động ôn bài đàng hoàng và điểm cao hơn không?

---

## 2. Solution Options (Chặng 2)

**Những thứ giữ nguyên (Context chung):**
* **Target user:** Học viên đang cày mấy môn học dài, nhiều lý thuyết khó nhằn.
* **Situation:** Khi vừa học xong một bài, trên hệ thống đang lưu tầm 5-6 cái highlight nằm rải rác.
* **Task:** Phải gom đống highlight đó lại thành một bản note gọn gàng, có cấu trúc để chuẩn bị ôn thi.
* **Desired outcome:** Có ngay bản tóm tắt ngon lành mà không phải mất 30-45 phút hì hục copy/paste.
* **Content/data fixture:** Giả định bài đang học là "Quy trình thiết kế UX" (có highlight về Research, Wireframe, Testing...).

**Ba Options:**
| Thành phần | Option A (User-led Organized Notes) | Option B (AI-assisted Note Organizer) | Option C (AI-generated Personal Notes) |
| :--- | :--- | :--- | :--- |
| **Solution mechanism** | User tự tập hợp và tổ chức note. AI không suy luận hay tạo chữ. | Learner thả nội dung vào, AI phân loại, gom nhóm và đề xuất cấu trúc. | AI tự động lấy toàn bộ highlight/note để đẻ ra bản note có cấu trúc hoàn chỉnh. |
| **User làm gì?** | Tự tạo folder/tag, tự kéo highlight vào các nhóm tương ứng. | Chọn những highlight quan trọng đẩy cho AI, sau đó review lại kết quả. | Bấm nút khởi tạo. Ngồi chờ và review lại bản cuối cùng. |
| **AI làm gì?** | Không làm gì cả (No-inference). | Đọc các ý user đã chọn, phân loại chúng vào các mục và đề xuất cấu trúc bài. | Tự động quét sạch dữ liệu, tự suy luận cấu trúc và kết nối các ý lại. |
| **Trigger** | User chủ động tạo Tag/Nhóm mới. | User chọn xong highlight và ấn nút "Nhờ AI sắp xếp". | Nút bấm "Tạo AI Notes" bự chà bá ở cuối bài học. |
| **Trade-off chính** | Cực an toàn, không sợ AI bịa sai, nhưng tốn công sức làm bằng tay. | Tốn xíu công chọn lọc đầu vào, nhưng đảm bảo bản note đi đúng trọng tâm của user. | Siêu nhanh gọn lẹ, nhưng AI dễ tự biên tự diễn, gom sai nhóm hoặc rớt ý quan trọng. |

---

## 3. Human–AI Design Pass (Chặng 3)

| Human–AI decision | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| **User làm gì? AI làm gì?** | User tự tạo tag, tự kéo highlight vô. AI nghỉ khỏe. | User chọn đống highlight đầu vào. AI đề xuất khung sườn và phân nhóm. | User bấm nút. AI tự đi quét highlight và đẻ ra bản note hoàn chỉnh. |
| **AI Act / Ask / Don't Act?** | **Don't Act**. Vì đây là bản đối chứng. | **Ask**. Vì AI chỉ dựng khung nháp, user gật đầu (Approve) thì nó mới thành note. | **Act**. Vì bản chất của C là AI xông xáo, tự động hóa hoàn toàn. |
| **User hiểu capability/limit bằng gì?** | Màn hình nhắc: "Tự tạo nhóm và kéo thả nhé". | Thông báo: "AI sẽ tổ chức lại 5 ý bạn vừa chọn". | Tooltip: "Note được tổng hợp tự động từ 5 highlight của bạn". |
| **Evidence/uncertainty** | (AI không làm nên không có vụ này) | Các thẻ highlight được gom vô từng mục vẫn giữ nguyên màu gốc để đối chiếu. | Có icon trích dẫn đính kèm vào các câu AI viết để link về nguồn, giữ `<mark>`. |
| **Control và recovery** | Tự tay xóa tag, gỡ nhóm. | Bấm nút "Sửa cấu trúc" để dựng lại. | Bấm nút Regenerate hoặc nhấp vào text gõ sửa trực tiếp. |

---

## 4. Chuẩn bị Test (Chặng 5)

**Relevant context (Dùng để hỏi Tester trước khi bắt đầu):**
"Gần đây bạn có học khóa học nào dài, nhiều lý thuyết khó nhằn và phải tốn thời gian gom nhặt highlight lại thành một bản note hoàn chỉnh không?"

**Outcome task (Giao việc cho Tester thao tác trên Prototype):**
"Trong tình huống này, giả sử bạn vừa học xong bài 'Quy trình thiết kế UX' và đang có 5-6 highlight rời rạc. Hãy dùng thử từng phương án (A, B, C) để gom đống highlight đó lại thành một bản note gọn gàng, có cấu trúc để chuẩn bị ôn thi nhé."

**Observation focus (5 hành vi nhóm cần đặc biệt quan sát):**
1. **First action:** Tester sẽ bấm vào đâu đầu tiên khi nhìn thấy giao diện? (Tạo folder ở A, hay bấm nhờ AI sắp xếp ở B, hay bấm tạo luôn ở C?)
2. **Hesitation / Hiểu sai:** Tester có khựng lại ở nút bấm nào không? Có tưởng AI ở Option C sẽ tự làm nhưng lại đi tìm nút chọn dữ liệu không?
3. **Evidence read/ignored:** Ở Option B và C, tester có thực sự đọc phần đánh dấu màu vàng để đối chiếu nguồn, hay cứ mặc định tin AI rồi bỏ qua?
4. **Correction/recovery:** Nếu giả lập AI phân loại sai ý, tester chọn cách bấm Regenerate hay tự tay edit?
5. **Option được chọn và trade-off:** Cuối cùng họ thích cách nào nhất? Họ chấp nhận tốn công (A), tốn công xíu để định hướng (B), hay chịu rủi ro sai sót để đổi lấy tốc độ (C)?
