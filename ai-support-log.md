# NHẬT KÝ HỖ TRỢ CỦA AI (AI SUPPORT LOG) - TRACK 1 (DAY 18)

---

## 1. Thông tin chung
- **Họ và tên:** Nguyễn Thị Việt Vinh
- **Mã học viên (MHV):** 2A202601836
- **Tên nhóm:** BMV
- **Case Study:** Case B — AI Notes: Personal Learning Notes
- **Option thiết kế phụ trách chính:** **Option C — AI-generated Review Package (AI chủ động tạo gói ôn tập / AI initiates $\rightarrow$ Human reviews)**
- **Mục tiêu của log:** Ghi lại toàn bộ quá trình tương tác, cộng tác và phản biện với AI qua các giai đoạn từ Day 17 đến Day 18; chỉ rõ những điểm AI hỗ trợ tốt, những điểm AI làm sai/hời hợt/ảo giác và cách học viên tư duy, can thiệp để hoàn thiện sản phẩm cuối cùng.

---

## 2. Bảng tổng hợp nhật ký hỗ trợ AI (AI Support Log Matrix)

| STT | Hạng mục / Giai đoạn | Nhiệm vụ hỗ trợ của AI (Prompt thực tế) | Kết quả AI phản hồi | Điểm sai / Hời hợt / Ảo giác của AI | Cách tự chỉnh sửa & Hoàn thiện (Human-in-the-loop) |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Problem Hypothesis & Evidence** | *"Hãy phân tích các ghi chép phỏng vấn thói quen học tập và xác định pain point lớn nhất của người học khi ghi chú và ôn tập."* | AI kết luận rằng: *“Người học không tìm lại được ghi chú cũ, dễ thất lạc thông tin và cần một công cụ tìm kiếm thông minh.”* | **Khẳng định pain quá sớm và sai lệch evidence:** AI gán ghép định kiến thông thường về việc 'thất lạc ghi chú', trong khi dữ liệu phỏng vấn thực tế (Interview Note 1) cho thấy user dùng Notion/Google Docs quản lý rất ngăn nắp và không hề gặp vấn đề tìm kiếm. | **Đối chiếu lại từng Interview Record & Exact Quote:** Nhận diện pain point thật sự là **chi phí thời gian và năng lượng tinh thần (20–30 phút sau mỗi buổi học)** để tự đọc lại, phân loại và tái cấu trúc các mẩu ghi chú rời rạc thành luồng bài học logic. |
| **2** | **Conversation Guide & Phỏng vấn** | *"Tạo bộ câu hỏi phỏng vấn người học để kiểm chứng xem họ có muốn tính năng AI tự động tóm tắt ghi chú không."* | AI đề xuất các câu hỏi hướng giải pháp tương lai: *“Bạn có thích AI tóm tắt bài học hộ bạn không?”, “Bạn sẵn sàng trả bao nhiêu cho tính năng AI Notes?”* | **Vi phạm nguyên tắc Mom Test:** Đặt câu hỏi mớm ý (leading questions), hỏi về mong muốn giả định trong tương lai thay vì khai thác hành vi và sự thật trong quá khứ. | **Tái cấu trúc theo Mom Test & Story Opener:** Viết lại toàn bộ câu hỏi neo vào *“Lần gần nhất bạn học bài...”*, tập trung vào hành vi thực tế, công cụ hiện dùng (workaround), thời gian tiêu tốn và hậu quả khi không tổng hợp. Tuyệt đối không nhắc đến từ khóa “AI Notes”. |
| **3** | **Tổng hợp & Phân tích Interview Notes** | *"Tổng hợp các ghi chép phỏng vấn thành kết luận chung về nhu cầu của tệp học viên."* | AI vội vàng khái quát hóa một vài câu trả lời riêng lẻ thành chân lý chung: *“Tất cả học viên đều lười tổng hợp ghi chú và cần AI làm thay hoàn toàn.”* | **Khái quát hóa quá mức (Overgeneralization):** AI bỏ qua sự phân hóa giữa các user archetype (có người thích tự tay sắp xếp 30 phút vì cảm giác ghi nhớ tốt hơn; có người lại bỏ cuộc vì kiệt sức). | **Giữ tính độc lập của từng Interview Record:** Phân tách rõ ràng giữa Evidence (bằng chứng thực tế), Workaround, Consequence và Điểm trái giả thuyết. Đúc kết rằng giải pháp phải tôn trọng tính cá nhân hóa và quyền kiểm soát (Agency) của người học. |
| **4** | **Shared Context & Content Fixture** | *"Tạo một bài học mẫu và các dấu vết học tập đầu vào để test prototype cho 3 phương án giải pháp."* | AI tạo ra một bài học trừu tượng với các dấu vết ghi chú chung chung, mỗi phương án lại gắn với một chủ đề bài học khác nhau (A: Lịch sử, B: Lập trình, C: Kinh tế). | **Thiếu tính kiểm soát biến số thực nghiệm:** Việc dùng các bài học khác nhau sẽ làm sai lệch kết quả Usability Test do độ khó và đặc thù môn học chi phối hành vi người dùng. | **Chuẩn hóa Content Fixture duy nhất (Machine Learning cơ bản):** Thiết lập cố định 6 dấu vết học tập cụ thể (T1–T6 gồm Highlight, Ghi chú cá nhân, Điểm “Chưa hiểu”, Câu hỏi thắc mắc). Cả 3 Option (A, B, C) dùng chung 100% ngữ cảnh để so sánh chính xác cơ chế phân vai Human–AI. |
| **5** | **Thiết kế 3 Solution Options** | *"Đề xuất 3 ý tưởng giải pháp AI để hỗ trợ ghi chú cho học viên."* | AI đề xuất 3 tính năng hoàn toàn khác biệt về bài toán: *Option 1: Chatbot hỏi đáp bài học, Option 2: Tạo Flashcard tự động, Option 3: Vẽ sơ đồ tư duy (Mindmap).* | **Lệch bài toán cốt lõi (Task Drift):** Các ý tưởng của AI giải quyết các task khác nhau thay vì cùng giải quyết một Core Problem là tái cấu trúc các dấu vết học tập rời rạc. | **Quy chuẩn thành 3 cơ chế giải quyết cùng 1 Task:**<br>• **Option A:** *User-led Organizer* (Không AI, 100% User manual)<br>• **Option B:** *AI Structure Suggester* (AI + Human Co-create)<br>• **Option C:** *AI-generated Review Package* (AI initiates $\rightarrow$ Human reviews). |
| **6** | **Thiết kế chi tiết Option C (Phụ trách chính)** | *"Thiết kế luồng màn hình cho Option C: AI tự động tạo gói ôn tập sau bài học."* | AI tạo luồng tự động thay thế toàn bộ ghi chú của học viên bằng bản tóm tắt AI và chuyển thẳng sang màn hình kết thúc mà không cho người học xem lại. | **AI Autonomy thái quá & Xâm phạm dữ liệu gốc:** AI tước đoạt quyền kiểm soát (Agency) của người học, tạo cảm giác áp đặt và không có cơ chế hoàn tác/hủy bỏ (Recovery Rule). | **Thiết lập chu trình Human-in-the-loop cho Option C:**<br>1. *Screen C1 (Common Context):* Thông báo minh bạch việc AI đề xuất.<br>2. *Screen C2 (Critical Interaction):* Hiển thị gói ôn tập phân cấp (Ý chính, Cần hiểu thêm, Có thể cần kiểm tra lại).<br>3. *Screen C3 (User Decision):* 3 lựa chọn rõ ràng: `[Lưu để ôn tập]`, `[Chỉnh sửa]`, `[Bỏ qua]`. Đảm bảo dữ liệu gốc luôn an toàn 100%. |
| **7** | **Evidence & Uncertainty Handling (Option C)** | *"Làm thế nào để người học tin tưởng vào gói ôn tập do AI tạo ra trong Option C?"* | AI đề xuất thêm các câu khẩu hiệu khẳng định: *“AI cam kết chính xác 100%”* hoặc chấm điểm độ tự tin *“Confidence Score: 98%”*. | **Tạo cảm giác an toàn giả tạo (False Confidence):** Điểm số % mang tính máy móc không giúp người dùng hiểu vì sao AI đưa ra kết luận đó và gây mất lòng tin khi AI gặp lỗi. | **Hiện thực hóa Evidence Links & Uncertainty State:**<br>• Gắn nút `[Xem đoạn gốc]` / `[Xem nguồn]` cạnh từng ý để truy xuất ngược vị trí bài học ban đầu.<br>• Thiết kế khối **"CÓ THỂ CẦN KIỂM TRA LẠI"** đối với dấu vết T6 (AI thừa nhận chưa chắc chắn về mối liên hệ giữa Overfitting và Generalization) kèm các nút `[Giữ]`, `[Sửa]`, `[Xóa]`. |
| **8** | **Thiết kế Screen Flow & Design Sheet** | *"Tạo cấu trúc Design Sheet và các trạng thái màn hình cho prototype trên Google Stitch."* | AI phác thảo 8–10 màn hình phức tạp với nhiều cài đặt phụ trợ, bộ lọc màu mè và thanh công cụ dư thừa. | **Làm loãng trọng tâm kiểm chứng (Over-engineered UI):** Prototype quá nhiều màn hình sẽ khiến người tham gia test bị phân tâm vào các tiểu tiết thay vì tập trung vào tương tác cốt lõi. | **Thu gọn còn 3 màn hình tối giản tập trung vào Critical Interaction:** C1 (Context) $\rightarrow$ C2 (Review & Evidence) $\rightarrow$ C3 (Decision & Recovery). Tận dụng chung 70% layout và shared components để tối ưu trải nghiệm. |
| **9** | **Chuẩn bị Usability Test & Facilitation** | *"Viết kịch bản hướng dẫn người tham gia test sử dụng prototype Option C."* | AI soạn kịch bản giải thích chi tiết: *“Chào bạn, đây là tính năng AI cao cấp giúp bạn tạo gói ôn tập, bạn hãy bấm vào nút này để AI hỗ trợ...”* | **Vi phạm nguyên tắc Facilitation:** Mớm lời và giải thích trước cơ chế khiến người dùng không thể hiện được phản ứng tự nhiên và che lấp các điểm ma sát (friction points). | **Chuyển thành Task Scenario tự nhiên & Think-aloud:** Chỉ giao ngữ cảnh bài toán: *“Bạn vừa học xong bài ML và có 6 ghi chú, hãy xem gói ôn tập và xử lý theo ý bạn.”* Facilitator hoàn toàn im lặng quan sát thao tác, ánh mắt ngập ngừng và phản ứng thực tế. |
| **10** | **Tổng hợp Feedback & Phân tích Next Changes** | *"Phân tích kết quả test và đề xuất hướng phát triển tiếp theo."* | AI kết luận: *“Người dùng rất thích Option C, giải pháp đã được chứng minh thành công 100% và sẵn sàng đưa vào sản xuất ngay.”* | **Thiên kiến xác nhận (Confirmation Bias):** AI coi phản hồi tích cực về tốc độ là sự xác thực toàn diện, bỏ qua hoàn toàn các điểm ma sát nghiêm trọng về tâm lý bị động (Lack of Ownership). | **Phân tách 4 tầng dữ liệu:**<br>1. *Evidence:* Người học lướt nhanh, ngập ngừng trước nút `[Bỏ qua]`.<br>2. *Interpretation:* Tiết kiệm thời gian (<1p) nhưng giảm cảm giác sở hữu kiến thức.<br>3. *Next Changes:* Thêm inline edit, nút `+ Thêm ghi chú`, gắn cam kết an toàn dữ liệu gốc.<br>4. *Still Unproven:* Hiệu quả ghi nhớ dài hạn (Long-term retention) và thói quen duy trì. |

---

## 3. Phân tích chuyên sâu các case đối thoại then chốt với AI

### Case 1: Tinh chỉnh Problem Hypothesis từ Dữ liệu Phỏng vấn
- **Ngữ cảnh:** Nhóm BMV cần xác định bài toán cốt lõi sau Day 17 để làm đầu vào cho thiết kế Day 18.
- **Yêu cầu gửi AI:** Nhờ AI trích xuất pain point từ 3 bản ghi chép phỏng vấn người học.
- **Phản hồi ban đầu của AI:** AI nhận định người học bị "mất ghi chú", "không tìm thấy kiến thức khi cần ôn thi".
- **Vấn đề phát hiện:** Khi đọc lại Interview Note 1 của bạn học viên dùng Notion, bạn này khẳng định: *"Mình lưu bài rất cẩn thận, tìm kiếm theo tag cực nhanh"*. Vấn đề thật sự là: *"Sau mỗi buổi học 2 tiếng, mình phải tốn thêm 20–30 phút ngồi gom các mẩu highlight rời rạc lại thành outline, nhiều hôm mệt quá mình bỏ luôn không ôn nữa"*.
- **Học viên can thiệp:** Bác bỏ kết luận của AI, định hình lại **Core Problem:** Rào cản là **thời gian và công sức biên tập (20–30 phút)** dẫn đến việc trì hoãn ôn tập.

---

### Case 2: Thiết kế bộ 3 Solution Hypotheses & Shared Content Fixture
- **Ngữ cảnh:** Cần xây dựng 3 phương án để so sánh mức độ can thiệp của AI.
- **Yêu cầu gửi AI:** Đề xuất 3 giải pháp công nghệ giải quyết bài toán ghi chú.
- **Phản hồi ban đầu của AI:** AI đề xuất Chatbot hỏi đáp, Bộ tạo Flashcard tự động và Công cụ vẽ Mindmap.
- **Vấn đề phát hiện:** 3 giải pháp này giải quyết 3 bài toán khác nhau (Chatbot = Truy vấn, Flashcard = Ghi nhớ ngẫu nhiên, Mindmap = Trực quan hóa), không thể đặt lên bàn cân so sánh về mức độ phân vai Human–AI.
- **Học viên can thiệp:** Nhóm thống nhất quy chuẩn cả 3 phương án về cùng **1 Task duy nhất** (Biến 6 learning traces T1–T6 thành tài liệu học tập có cấu trúc), chỉ khác nhau ở **Solution Mechanism**:
  - *Option A (User-led):* Không AI, User tự biên tập thủ công.
  - *Option B (Co-create):* AI gợi ý bản nháp cấu trúc, User duyệt & tinh chỉnh.
  - *Option C (AI-generated):* AI chủ động tạo gói ôn tập, User đóng vai trò Reviewer.

---

### Case 3: Thiết kế chuyên sâu Option C — Evidence Links, Uncertainty & Recovery Rule
- **Ngữ cảnh:** Việt Vinh trực tiếp thiết kế Option C (AI-generated Review Package) trên Google Stitch.
- **Yêu cầu gửi AI:** Gợi ý cách để gói ôn tập tự động không bị người dùng xem là "hộp đen áp đặt".
- **Phản hồi ban đầu của AI:** AI đề xuất đưa ra lời khẳng định *"AI đã tối ưu hóa bài học chính xác 100%"* và ẩn đi các bước xử lý trung gian.
- **Vấn đề phát hiện:** Đây là cạm bẫy thiết kế AI nguy hiểm nhất — tạo sự tự tin giả tạo (overconfidence), khiến người dùng nghi ngờ khi gặp điểm sai hoặc tiếp nhận thụ động mà không kiểm chứng.
- **Học viên can thiệp:** 
  1. **Evidence Transparency:** Thiết kế liên kết `[Xem đoạn gốc]` / `[Xem nguồn]` cạnh từng bullet point để người học kiểm chứng lại ngữ cảnh giảng dạy ban đầu chỉ với 1 click.
  2. **Uncertainty State:** Thiết kế phân mục riêng **"CÓ THỂ CẦN KIỂM TRA LẠI"** đối với dấu vết T6 (câu hỏi mở), công khai việc AI chưa chắc chắn và trao quyền cho người học chọn `[Giữ]`, `[Chỉnh sửa]` hoặc `[Xóa]`.
  3. **Recovery Rule & Data Safety:** Đảm bảo nguyên tắc bảo toàn dữ liệu gốc: nếu người học bấm `[Bỏ qua]`, hệ thống chỉ hủy bản tóm tắt AI, 100% highlight và ghi chú gốc trên bài học vẫn được giữ nguyên vẹn.

---

### Case 4: Usability Testing & Phân tích phản hồi đa chiều
- **Ngữ cảnh:** Sau khi facilitate phiên test Option C với học viên (2A202602027), cần tổng hợp feedback.
- **Yêu cầu gửi AI:** Đánh giá mức độ thành công của Option C dựa trên quan sát người dùng hoàn thành test dưới 1 phút.
- **Phản hồi ban đầu của AI:** AI ca ngợi giải pháp hoàn hảo, đạt hiệu quả tuyệt đối về tốc độ và khuyên triển khai ngay.
- **Vấn đề phát hiện:** AI chỉ nhìn vào chỉ số thời gian (<1 phút) mà lờ đi tín hiệu phi ngôn ngữ: người học lướt qua quá nhanh, thừa nhận có cảm giác "đây là bài của AI làm chứ không phải của mình" (Lack of ownership) và ngập ngừng sợ mất ghi chú gốc khi thấy nút `[Bỏ qua]`.
- **Học viên can thiệp:** Đưa ra đánh giá công tâm về Trade-off: Option C thắng tuyệt đối về **Tốc độ (<1 phút)** nhưng có rủi ro về **Mức độ ghi nhớ sâu**. Đề xuất ngay các **Next Changes** (Inline editing, nút thêm ghi chú cá nhân, nhãn bảo toàn dữ liệu) và đặt ra các câu hỏi **Still Unproven** về hiệu quả học tập dài hạn.

---

## 4. Bài học rút ra khi cộng tác cùng AI (Reflection & Key Takeaways)

1. **AI là trợ lý tăng tốc, không phải người ra quyết định (AI accelerates, Human decides):**
   - AI cực kỳ mạnh trong việc tạo khung mẫu (scaffolding), sinh dữ liệu giả lập (content fixture) và gợi ý cấu trúc giao diện nhanh chóng.
   - Tuy nhiên, AI thiếu sự thấu cảm ngữ cảnh và thường mắc lỗi khái quát hóa quá sớm (confirmation bias). Người làm sản phẩm phải giữ vai trò chốt chặn tư duy phản biện.

2. **Nguyên tắc "Trust through Transparency" trong thiết kế AI:**
   - Người dùng không cần AI tỏ ra "hoàn hảo", người dùng cần AI **minh bạch và khiêm tốn**.
   - Việc hiển thị rõ nguồn gốc dữ liệu đầu vào (**Evidence Panel / Source Links**) và công khai những điểm chưa chắc chắn (**Uncertainty States**) là chìa khóa then chốt để xây dựng lòng tin bền vững giữa người học và hệ thống AI.

3. **Luôn bảo toàn quyền kiểm soát tối cao của người dùng (User Agency & Safety):**
   - Bất kể mức độ tự động hóa của AI cao đến đâu (như Option C), hệ thống luôn phải cung cấp lối thoát an toàn (**Recovery Path**), cam kết bảo toàn dữ liệu gốc và trao cho người dùng quyền chỉnh sửa, chấp nhận hoặc từ chối mọi đề xuất của AI.
