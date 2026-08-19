# Track1_Day18_2A202601836_NguyenThiVietVinh#
---
## 1. Thông tin cá nhân và nhóm

### 1.1. Thông tin chung
| Mục | Thông tin chi tiết |
| :--- | :--- |
| **Họ và tên** | Nguyễn Thị Việt Vinh |
| **Mã học viên (MHV)** | 2A202601836 |
| **Tên nhóm** | BMV |
| **Case Study đã chọn** |AI Notes|

### 1.2. Danh sách thành viên nhóm
| STT | Mã học viên (MHV) | Họ và tên | Vai trò / Nhiệm vụ chính |
| :-: | :--- | :--- | :--- |
| 1 | 2A202601290 | Hoàng Thị Trà My | Thành viên |
| 2 | 2A202601836 | Nguyễn Thị Việt Vinh | Thành viên |
| 3 | 2A202601832| Hồ Thanh Bình | Thành viên |

> **Bối cảnh cập nhật từ Day 17:** Sau vòng phỏng vấn kiểm chứng ban đầu, nhóm nhận thấy học viên không gặp khó khăn ở việc lưu trữ hay tìm lại ghi chú, mà rào cản lớn nhất là **chi phí thời gian và công sức (20–30 phút/buổi học)** để tự đọc lại, cấu trúc và sắp xếp các mẩu ghi chú rời rạc thành một luồng bài học (learning flow) logic nhằm phục vụ việc ôn tập.

| Thành phần | Nội dung chi tiết giả thuyết vấn đề |
| :--- | :--- |
| **Target User (Đối tượng mục tiêu)** | Học viên thường xuyên học các môn/khóa học có lượng kiến thức lớn, nhiều khái niệm trừu tượng; có thói quen chủ động ghi chép lại các điểm khó hiểu, điểm then chốt trong khi học và muốn ôn tập lại sau đó. |
| **Core Problem (Vấn đề cốt lõi)** | Người học tốn từ **20–30 phút sau mỗi buổi học** để tự biên tập, phân loại và tổ chức lại các ghi chú thô/rời rạc thành cấu trúc phân cấp (hierarchy/outline) logic. Quá trình thủ công này gây tốn nhiều năng lượng tinh thần (mental effort), dễ dẫn đến việc trì hoãn ôn tập. |
| **Current Alternatives (Workaround hiện tại)** | Sử dụng Notion/Google Docs: vừa nghe giảng vừa ghi chép nhanh (bullet points), sau buổi học đọc lại toàn bộ bài giảng và kéo thả, tạo heading, gom nhóm lại bằng tay. |
| **Value Proposition (Đề xuất giá trị)** | Giảm thiểu thời gian và công sức tái cấu trúc ghi chú (từ 20–30 phút xuống còn vài thao tác duyệt nhanh), chuyển đổi ghi chú thô thành cấu trúc logic rõ ràng theo ý người học, trong khi vẫn duy trì sự chủ động và khả năng kiểm soát tối đa của người học (**Human-in-the-loop**). |
| **Key Assumptions to Validate (Giả định then chốt cần kiểm chứng qua Prototype)** | 1. Người học sẵn sàng để AI gợi ý cấu trúc nếu họ vẫn giữ toàn quyền chỉnh sửa/duyệt nội dung.<br>2. Cấu trúc do AI đề xuất có đủ sát với luồng tư duy và mức độ hiểu bài của người học hay không.<br>3. Mức độ can thiệp của AI thế nào là tối ưu để người học không cảm thấy bị mất quyền kiểm soát hoặc mất đi cơ hội tự ghi nhớ bài học qua việc sắp xếp. |

---

## 3. Three Solution Options (Ba phương án giải pháp)

### 3.1. Mô tả chi tiết 3 Options

#### 🔹 Option A: User-led Learning Organizer — Người học tự tổ chức ghi chú
- **Mô tả ngắn:** Sau khi học, học viên có thể xem lại các dấu vết đã tạo trong quá trình học như highlight, phần đánh dấu “Chưa hiểu”, câu hỏi và ghi chú ngắn. Hệ thống cung cấp một không gian để người học chủ động gom nhóm, sắp xếp và tổ chức các nội dung này thành một cấu trúc ghi chú phù hợp với cách họ hiểu bài.
- **Cơ chế Human–AI:** Không sử dụng AI. Người học là người trực tiếp quyết định cách phân loại, sắp xếp và cấu trúc kiến thức. Hệ thống chỉ hỗ trợ thao tác tổ chức và giữ liên kết với nội dung gốc.
- **Giả định giải pháp cần kiểm chứng:** Một công cụ tổ chức tốt hơn có thể giúp giảm khó khăn trong việc tổng hợp các dấu vết học tập mà không cần AI.
- **Critical interaction cần test:** Người học có thể tự hiểu cách bắt đầu tổ chức các highlight, câu hỏi và ghi chú rời rạc hay không; và quá trình này có dễ hơn cách họ đang sử dụng hiện tại hay không.
- **Link Prototype:** [Xem Prototype Option A (Stitch)](https://stitch.withgoogle.com/projects/7307480955276053071)

#### 🔹 Option B: AI Structure Suggester — AI đề xuất cấu trúc, người học cùng hoàn thiện
- **Mô tả ngắn:** Sau khi người học hoàn thành bài học, hệ thống sử dụng các dấu vết đã tạo như highlight, phần “Chưa hiểu”, câu hỏi và ghi chú để tạo một bản nháp ghi chú có cấu trúc. AI đề xuất cách gom nhóm các nội dung thành những phần như Khái niệm chính, Điểm cần hiểu thêm, Câu hỏi cần trả lời và Nội dung cần ôn tập. Người học có thể xem lại bản nháp, kiểm tra nội dung gốc mà AI đã dựa vào, chỉnh sửa, chuyển nội dung sang nhóm khác hoặc từ chối đề xuất trước khi lưu.
- **Cơ chế Human–AI:** AI + Human co-create.
  - **AI:** Phân nhóm, liên kết và đề xuất cấu trúc ghi chú.
  - **Human:** Kiểm tra, chỉnh sửa, chấp nhận hoặc từ chối kết quả.
  - *AI chỉ tạo bản nháp, không tự động ghi đè hoặc thay thế dấu vết học tập gốc.*
- **Evidence và uncertainty:** Mỗi phần được AI tổ chức có thể được truy ngược về highlight, câu hỏi hoặc ghi chú ban đầu. Nếu AI không chắc về cách phân loại, hệ thống thể hiện trạng thái như: *“AI chưa chắc về cách phân loại nội dung này.”*
- **Giả định giải pháp cần kiểm chứng:** AI có thể giảm phần công sức mang tính cơ học của việc tổng hợp ghi chú, trong khi người học vẫn giữ được quyền kiểm soát và giá trị của quá trình tự tổ chức kiến thức.
- **Critical interaction cần test:** Người học có hiểu AI đã dựa vào dữ liệu nào không, có phát hiện được khi AI sắp xếp sai không, và có thể chỉnh sửa kết quả mà không phải làm lại từ đầu không.
- **Link Prototype:** [Xem Prototype Option B (Stitch)](https://stitch.withgoogle.com/projects/7307480955276053071)

#### 🔹 Option C: AI-generated Review Package — AI chủ động tạo gói ôn tập
- **Mô tả ngắn:** Sau khi bài học kết thúc, hệ thống chủ động tổng hợp các dấu vết học tập của người dùng thành một gói ôn tập. Gói này có thể bao gồm: Các ý chính cần nhớ, Những nội dung người học đã đánh dấu “Chưa hiểu”, Các câu hỏi cần quay lại tìm hiểu, Những nội dung nên ôn tập. Người học chủ yếu thực hiện bước review và quyết định giữ, chỉnh sửa hoặc bỏ qua kết quả.
- **Cơ chế Human–AI:** AI creates / initiates, Human reviews.
  - **AI:** Chủ động tổng hợp và tạo bản review từ các dấu vết học tập.
  - **Human:** Kiểm tra, chỉnh sửa, giữ hoặc từ chối kết quả.
  - *Nếu người học bỏ qua kết quả AI, các highlight và ghi chú gốc vẫn được giữ nguyên.*
- **Evidence và uncertainty:** Các nội dung trong gói ôn tập có thể liên kết về đoạn bài học hoặc dấu vết gốc. Những phần AI không chắc được đánh dấu để người học kiểm tra lại.
- **Giả định giải pháp cần kiểm chứng:** Người học sẵn sàng để hệ thống chủ động tạo tài liệu ôn tập và cảm thấy việc review kết quả nhanh hơn, có giá trị hơn so với việc tự tổng hợp.
- **Critical interaction cần test:** Người học có hiểu vì sao hệ thống tạo gói ôn tập này không, có tin tưởng kết quả không, và có cảm thấy AI hỗ trợ hữu ích hay can thiệp quá nhiều vào quá trình học không.
- **Link Prototype:** [Xem Prototype Option C (Stitch)](https://stitch.withgoogle.com/projects/7307480955276053071)

---

### 3.2. Bảng so sánh 3 Solution Options

| Tiêu chí | Option A — User-led Organizer | Option B — AI Structure Suggester | Option C — AI-generated Review Package |
| :--- | :--- | :--- | :--- |
| **Trọng tâm giải quyết** | Giúp người học tự tổ chức các dấu vết học tập rời rạc | Giảm công sức tổ chức bằng bản nháp cấu trúc do AI đề xuất | Giảm tối đa công sức tổng hợp bằng gói ôn tập do AI chủ động tạo |
| **Solution mechanism** | User tự gom nhóm và sắp xếp | AI đề xuất cấu trúc, user review và chỉnh sửa | AI chủ động tổng hợp, user review kết quả |
| **Mức độ can thiệp của AI** | Không sử dụng AI | Trung bình | Cao hơn |
| **Thao tác chính của User** | Chọn, phân nhóm, sắp xếp và chỉnh sửa | Kiểm tra, chỉnh sửa, chấp nhận hoặc từ chối bản nháp | Review, chỉnh sửa, lưu hoặc bỏ qua gói ôn tập |
| **AI làm gì?** | Không thực hiện suy luận | Phân nhóm và đề xuất cấu trúc | Tổng hợp và tạo nội dung ôn tập |
| **Trigger** | User chủ động bắt đầu tổ chức | User yêu cầu tạo bản nháp sau khi học | Hệ thống chủ động tạo sau khi bài học kết thúc |
| **Quyền kiểm soát** | Toàn bộ thuộc về user | User quyết định kết quả cuối cùng | User có thể giữ, sửa hoặc bỏ toàn bộ kết quả |
| **Trade-off chính** | Kiểm soát cao nhưng vẫn tốn thời gian | Cân bằng giữa giảm công sức và giữ agency | Ít công sức hơn nhưng có nguy cơ AI làm mất ngữ cảnh hoặc không phù hợp với cách học cá nhân |
| **Giả định then chốt cần kiểm chứng** | Một công cụ tổ chức tốt hơn có đủ giải quyết pain mà không cần AI không? | AI có giảm công sức nhưng vẫn giữ được giá trị của quá trình tự tổ chức kiến thức không? | User có muốn AI chủ động tạo tài liệu ôn tập thay cho bước tự tổng hợp không? |

---

## 4. Đóng góp của tôi trong nhóm

| Hạng mục | Chi tiết phần việc đóng góp của bản thân |
| :--- | :--- |
| **Option thiết kế phụ trách chính** | Đảm nhận xây dựng và phát triển **Option C – AI-generated Review Package (AI chủ động tạo gói ôn tập / AI creates - Human reviews)**. Thiết kế luồng trải nghiệm từ khi người học kết thúc bài học, hệ thống chủ động tổng hợp các dấu vết học tập rời rạc (highlight, điểm “Chưa hiểu”, câu hỏi và ghi chú) thành một Gói ôn tập hoàn chỉnh (Ý chính cần nhớ, Cần hiểu thêm, Có thể cần kiểm tra lại). Người học đóng vai trò kiểm duyệt (Reviewer) để quyết định giữ, chỉnh sửa, lưu hoặc từ chối kết quả. Phối hợp chặt chẽ với nhóm để đảm bảo cả 3 Option (A, B, C) sử dụng chung Shared Context, Task và Content Fixture. |
| **Shared Context & Content Fixture** | Cùng nhóm xây dựng và chuẩn hóa bộ nội dung học tập mẫu về *"Machine Learning cơ bản"* với 6 dấu vết học tập đầu vào (T1–T6 gồm Highlight, Ghi chú cá nhân, Điểm “Chưa hiểu”, Câu hỏi thắc mắc). Đảm bảo cả 3 option đều xuất phát từ cùng một trạng thái dữ liệu để việc so sánh giữa các phương án chỉ tập trung vào cơ chế phân vai Human–AI và mức độ can thiệp của hệ thống. |
| **Human–AI Decisions** | Thiết kế cơ chế phân vai **AI initiates $\rightarrow$ Human reviews**. Đặt ra nguyên tắc cốt lõi: AI chỉ chủ động tổng hợp và đề xuất gói ôn tập chứ không tự động áp đặt hay ghi đè lên dữ liệu bài học; người học luôn nắm quyền kiểm soát tối cao qua chu trình **Review – Edit – Save – Dismiss**. Thiết lập rõ ràng **Recovery Rule**: nếu người học chọn *Bỏ qua (Dismiss)*, toàn bộ các highlight, ghi chú và câu hỏi gốc trên bài học vẫn được bảo toàn 100% độc lập. |
| **Evidence & Uncertainty** | Thiết kế giải pháp minh bạch bằng chứng (**Evidence links**): mỗi mục trong gói ôn tập đều gắn liên kết `[Xem đoạn gốc]` / `[Xem nguồn]` để người học truy xuất ngược về đúng vị trí bài học ban đầu. Xây dựng khu vực thể hiện trạng thái không chắc chắn (**Uncertainty State** - mục *"Có thể cần kiểm tra lại"*) đối với các dấu vết chưa rõ ràng (như câu hỏi T6) kèm các nút thao tác nhanh `[Giữ]`, `[Chỉnh sửa]`, `[Xóa]` để người học tự quyết định. |
| **Prototype & Critical Interaction** | Trực tiếp hiện thực hóa Critical Interaction của Option C trên Google Stitch: Màn hình hoàn thành bài học (C1) $\rightarrow$ Giao diện gói ôn tập do AI chủ động tạo với đầy đủ Evidence và Uncertainty (C2) $\rightarrow$ Màn hình quyết định của người học (C3: Lưu để ôn tập / Chỉnh sửa / Bỏ qua). Tối ưu hóa các điểm chạm giúp người học không bị cảm giác "máy móc áp đặt" mà luôn thấy mình làm chủ nội dung học. |
| **Chuẩn bị Test** | Xây dựng kịch bản kiểm thử (Test Scenario) và các chỉ số quan sát cho Option C: Đánh giá xem người học có hiểu vì sao hệ thống tự động tạo gói ôn tập không, mức độ tin tưởng vào nội dung tổng hợp (thông qua Evidence và Uncertainty), và liệu người học cảm thấy AI giúp tiết kiệm thời gian hay đang can thiệp quá sâu làm mất quyền kiểm soát (Agency). |
| **Facilitation & Observation** | Trực tiếp chủ trì (Facilitate) phiên kiểm thử người dùng đối với Option C. Hướng dẫn người tham gia thực hiện bài test theo phương pháp think-aloud tự nhiên, không giải thích trước cơ chế AI; tập trung quan sát các phản ứng tâm lý, điểm ngập ngừng khi duyệt gói ôn tập và thao tác tại các nút quyết định (`[Lưu để ôn tập]`, `[Chỉnh sửa]`, `[Bỏ qua]`). |
| **Tổng hợp Feedback & Đóng góp chung** | Chuẩn hóa toàn bộ ghi chép kiểm thử thành evidence-based notes cho Option C. Phân tích chuyên sâu trade-off của giải pháp: tốc độ nhanh vượt trội (<1 phút) giúp giải quyết triệt để rào cản tốn 20–30 phút sau bài học, nhưng cần giải quyết điểm ma sát về cảm giác thụ động (lack of ownership) bằng các công cụ tinh chỉnh trực quan. Cùng nhóm xây dựng bảng tổng hợp 3 options, đề xuất Next Changes và xác định các giả định cần kiểm chứng dài hạn (Still Unproven). |

---

## 5. Prototype Feedback

### 5.1. Observation từ phiên bạn Facilitate (Option C — AI-generated Review Package)

- **Bối cảnh & Dữ liệu kiểm thử:**
  - Sử dụng chung Content Fixture: Bài học *"Machine Learning cơ bản"* với 6 dấu vết học tập đầu vào (T1–T6 gồm Highlight T1, T3, T5; Ghi chú cá nhân T2; Đánh dấu "Chưa hiểu" T4; Câu hỏi thắc mắc T6).
  - Nhiệm vụ của người học (Test Task): Hoàn thành bài học, tiếp nhận thông báo gợi ý gói ôn tập tự động từ hệ thống, thực hiện rà soát các nội dung do AI tổng hợp (kiểm tra tính chính xác qua nguồn trích dẫn và phần AI chưa chắc chắn) và đưa ra quyết định lưu, chỉnh sửa hoặc bỏ qua.
- **Hành vi thực tế của người dùng:**
  - **Màn hình C1 (Common Context / Hoàn thành bài học):** 
    - Sau khi hoàn thành bài học, người học nhìn thấy thông báo hệ thống đã tự động nhận diện 6 dấu vết đã tạo và đề xuất tổng hợp thành gói ôn tập kèm dòng thông điệp minh bạch (*"Kết quả được tạo từ các nội dung bạn đã đánh dấu và có thể cần bạn kiểm tra lại"*).
    - Người học đọc lướt thông điệp và bấm nút `[Xem bản tổng hợp]` một cách thuận tiện mà không gặp bất kỳ trở ngại nào.
  - **Màn hình C2 (Critical Interaction — Gói ôn tập do AI tạo):**
    - **Rà soát cấu trúc tổng hợp:** Người học dành khoảng 40 giây đọc lướt qua 3 phân mục do AI tạo: *Ý CHÍNH CẦN NHỚ* (tổng hợp T1, T2, T3), *CẦN HIỂU THÊM* (tổng hợp T4, T5) và *CÓ THỂ CẦN KIỂM TRA LẠI* (T6).
    - **Đánh giá cao việc tách riêng điểm "Chưa hiểu":** Người học tỏ ra rất hài lòng khi thấy mục *CẦN HIỂU THÊM* làm nổi bật ngay khái niệm *Unsupervised Learning* và nguyên nhân *Overfitting* mà họ từng đánh dấu trong khi học, giúp định hình ngay trọng tâm cần ôn lại.
    - **Phản ứng với trạng thái Uncertainty (AI Chưa chắc):** Tại mục *CÓ THỂ CẦN KIỂM TRA LẠI* đối với T6 (*"Câu hỏi về Training Data có thể liên quan đến Overfitting hoặc khả năng generalize"*), người học dừng lại đọc kỹ và nhận xét: *"Hệ thống biết tự cảnh báo phần chưa chắc chắn thế này làm mình thấy an tâm hơn hẳn, không sợ AI tự ý suy diễn sai"*.
    - **Tương tác với liên kết nguồn (Evidence Link):** Người học bấm thử nút `[Xem đoạn gốc]` / `[Xem nguồn]`, giao diện tự động trỏ về đúng vị trí bài học ban đầu giúp người học nhanh chóng đối chiếu lại bối cảnh giảng dạy.
    - **Thao tác tinh chỉnh nhanh:** Người học bấm thử nút `[Chỉnh sửa]` để bổ sung thêm một ý giải thích ngắn vào thẻ ghi chú và bấm `[Xóa]` một ý phụ không cần thiết.
  - **Màn hình C3 (User Decision & Recovery):**
    - Người học tiếp cận màn hình quyết định cuối cùng với 3 lựa chọn: `[Lưu để ôn tập]`, `[Chỉnh sửa trước khi lưu]`, `[Bỏ qua]`.
    - Sau khi đã rà soát và tinh chỉnh nhanh ở màn hình C2, người học cảm thấy tin tưởng vào kết quả và tự tin bấm `[Lưu để ôn tập]`.
- **Điểm ma sát (Friction points):**
  - **Cảm giác bị động ban đầu & Giảm tính sở hữu (Lack of Ownership):** Do AI tự động tạo sẵn toàn bộ tài liệu, người học ban đầu có cảm giác đây là sản phẩm của "máy móc" chứ không phải do chính mình đúc kết, dẫn đến tâm lý đọc lướt qua nhanh thay vì suy ngẫm sâu như khi tự tay sắp xếp.
  - **Lo lắng về an toàn dữ liệu gốc (Raw Data Safety):** Người học ngập ngừng trước nút `[Bỏ qua]` vì băn khoăn liệu thao tác này có xóa mất các highlight và ghi chú gốc ban đầu trên bài học hay không (cần hiển thị thông điệp cam kết bảo toàn dữ liệu gốc).
  - **Độ súc tích của nội dung:** Một số đoạn trích xuất trong mục "Ý chính cần nhớ" còn hơi dài dòng (bê nguyên câu highlight), người học mong muốn AI cô đọng hơn thành các từ khóa / gạch đầu dòng ngắn gọn.
- **Điểm ngạc nhiên / Eureka moments:**
  - **Tốc độ và sự tiện lợi vượt trội:** Toàn bộ quá trình từ lúc nhận thông báo đến khi có một gói ôn tập hoàn chỉnh chỉ mất chưa đầy 1 phút (so với 20–30 phút tự biên tập thủ công), giải quyết triệt để rào cản lười ôn tập sau giờ học.
  - **Trạng thái Uncertainty tạo dựng lòng tin vững chắc:** Cơ chế công khai những điểm AI chưa chắc chắn biến AI thành một "trợ lý đề xuất khiêm tốn", giúp người học giải tỏa định kiến "AI hộp đen" và hoàn toàn tin tưởng vào hệ thống.
  - **Khả năng truy xuất ngược tức thì (Traceability):** Nút `[Xem đoạn gốc]` giúp giải quyết dứt điểm nỗi sợ "mất ngữ cảnh", cho phép người học kiểm chứng thông tin chỉ với một cú click.

---

### 5.2. BA-Feedback Synthesis (Tổng hợp phản hồi toàn nhóm)

| STT | Vấn đề / Phản hồi quan sát được | Mức độ ảnh hưởng | Xuất hiện ở Option | Phân tích nguyên nhân & Insight người dùng |
| :-: | :--- | :-: | :-: | :--- |
| **1** | **Tốn nhiều thời gian và quá tải nhận thức khi tự phân loại từ đầu:** Người học cảm thấy mệt mỏi khi phải tự tạo nhóm, đổi tên nhóm và kéo thả từng item thủ công khi có nhiều ghi chú. | Cao | **Option A** *(User-led Organizer)* | Không có AI hỗ trợ nên người học vẫn phải đọc lại toàn bộ ghi chú từ đầu, không giải quyết được pain point tốn 20–30 phút sau mỗi buổi học. |
| **2** | **Cần cảm giác an tâm tuyệt đối về việc bảo toàn dữ liệu gốc:** Người học băn khoăn liệu việc lưu hoặc bỏ bản nháp AI có làm thay đổi/mất các highlight, note, question gốc ban đầu hay không. | Trung bình | **Option B** *(AI Structure Suggester)* | Cần hiển thị rõ ràng Recovery Rule: *"Highlight / Note / Question gốc luôn được giữ nguyên khi bỏ bản nháp AI"*. |
| **3** | **Mong muốn thao tác tinh chỉnh trực quan hơn (Drag & Drop):** Trên bản nháp AI, người học muốn kéo thả trực tiếp các mục giữa các nhóm thay vì phải mở pop-up chỉnh sửa. | Trung bình | **Option B** *(AI Structure Suggester)* | Bản nháp AI đã giảm phần lớn công sức cấu trúc, nhưng người học vẫn cần thao tác tinh chỉnh vị trí theo luồng tư duy một cách nhanh nhất. |
| **4** | **Cảm giác bị động và mất quyền kiểm soát (Lack of Agency):** Khi AI tự động tổng hợp toàn bộ thành gói ôn tập sau bài học, người học cảm thấy thụ động, ít ghi nhớ kiến thức do không tham gia vào quá trình sắp xếp. | Cao | **Option C** *(AI-generated Review Package)* | Mức độ can thiệp của AI quá cao, tước đi cơ hội tự xử lý thông tin của người học, khiến tài liệu ôn tập mang cảm giác "của máy" chứ không phải của mình. |
| **5** | **Nguy cơ sai lệch ngữ cảnh khi AI tự động hóa hoàn toàn:** Một số câu hỏi chưa hiểu bị AI gộp chung vào phần kiến thức đã nắm mà không có cơ chế cảnh báo rõ ràng. | Cao | **Option C** *(AI-generated Review Package)* | Thiếu bảng đối chiếu nguồn (Evidence) và trạng thái không chắc chắn (Uncertainty) khiến người học nghi ngờ độ chính xác của nội dung ôn tập. |

---

### 5.3. Next Change (Những thay đổi cần thực hiện tiếp theo)

1. **Bổ sung tương tác Kéo - Thả trực quan (Direct Drag & Drop) cho Option B:** Cho phép người học kéo thả các thẻ ghi chú tự do giữa các nhóm (*Khái niệm chính*, *Dữ liệu và mô hình*, *Cần hiểu thêm*) và thêm nhóm mới ngay trên màn hình B2.
2. **Minh bạch hóa Recovery Rule & Data Safety:** Đặt thông báo rõ ràng bên cạnh nút `Bỏ bản nháp`: *"Dấu vết học tập gốc trên bài học luôn được bảo toàn độc lập"*.
3. **Cải tiến AI Summarization (Tối ưu độ ngắn gọn):** Cho phép AI trích xuất các ý chính dạng từ khóa/bullet points ngắn gọn thay vì bê nguyên câu văn highlight dài dòng.
4. **Tích hợp tính năng ôn tập mở rộng (Kết hợp thế mạnh Option B & C):** Sau khi người học đã duyệt và lưu bản ghi chú ở Screen B3, bổ sung nút *"Tạo nhanh Flashcard ôn tập từ nhóm Cần hiểu thêm"*.

---

### 5.4. Still Unproven (Những điều vẫn chưa được kiểm chứng)

1. **Hiệu quả ghi nhớ dài hạn (Long-term Knowledge Retention):** Liệu việc AI đề xuất cấu trúc sẵn (giúp giảm thời gian từ 20–30 phút xuống còn 3–5 phút) có làm giảm độ sâu xử lý thông tin và khả năng ghi nhớ kiến thức so với việc người học tự tay sắp xếp thủ công (Option A) hay không?
2. **Khả năng thích ứng với nhiều định dạng môn học:** Cơ chế nhận diện và phân nhóm của AI có duy trì độ chính xác cao trên các môn học kỹ thuật, toán học hoặc lập trình (chứa nhiều công thức/code) tương đương các môn lý thuyết hay không?
3. **Tính bền vững của thói quen (Habit Formation):** Liệu người học có duy trì thói quen kích hoạt và duyệt bản nháp AI sau mỗi buổi học liên tục trong suốt 3–4 tuần hay không?

---

## 6. AI Support Log (Nhật ký sử dụng AI)

Xem ai-support-log.md
