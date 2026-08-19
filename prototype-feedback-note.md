# Prototype Feedback Note - Individual Facilitation Session

## 1. Thông tin phiên kiểm thử (Test Session Info)
- **Người thực hiện Facilitate:** Nguyễn Thị Việt Vinh (MHV: 2A202601836)
- **Option phụ trách chính:** Option C — AI-generated Review Package
- **Đối tượng người dùng tham gia test:** Học viên thường xuyên tham gia các khóa học chuyên sâu trực tuyến, có thói quen vừa học vừa highlight và ghi chú điểm khó hiểu. (2A202602027)
- **Dữ liệu bài test (Content Fixture):** Bài học *“Machine Learning cơ bản”* gồm 6 learning traces mẫu:
  - `T1` [Highlight]: Định nghĩa Machine Learning học từ dữ liệu.
  - `T2` [Personal note]: Training Data dùng để train, Test Data để test đánh giá.
  - `T3` [Highlight]: Phân loại học có giám sát (Supervised Learning) và bài toán Classification.
  - `T4` [Chưa hiểu]: Chưa rõ sự khác nhau giữa Unsupervised và Supervised Learning.
  - `T5` [Highlight]: Hiện tượng Overfitting khi mô hình nhớ vẹt dữ liệu train.
  - `T6` [Question]: Dữ liệu huấn luyện ít thì có dễ bị Overfitting không? Liên quan gì đến Generalization?

---

## 2. Nhiệm vụ kiểm thử (Test Task Scenario)
> *"Bạn vừa hoàn thành bài học Machine Learning và đã tạo 6 dấu vết học tập (highlight, câu hỏi, điểm chưa hiểu, ghi chú). Hệ thống sẽ tự động nhận diện và đề xuất một gói ôn tập. Hãy xem lại gói ôn tập do AI tạo, kiểm tra tính chính xác và quyết định lưu, chỉnh sửa hoặc bỏ qua gói ôn tập này."*

---

## 3. Nhật ký quan sát hành vi thực tế (Observation Notes)

### 3.1. Hành vi tại màn hình Common Context / Hoàn thành bài học (Screen C1)
- Sau khi hoàn thành bài học, người học thấy màn hình thông báo của hệ thống: *"Bạn đã tạo 6 dấu vết trong khi học. Hệ thống có thể tổng hợp các nội dung này thành một gói ôn tập để bạn xem lại. Kết quả được tạo từ các nội dung bạn đã đánh dấu và có thể cần bạn kiểm tra lại."*
- Người học đọc thông điệp giải thích nguồn gốc dữ liệu và bấm nút **`[Xem bản tổng hợp]`** một cách tò mò và thuận tiện.

### 3.2. Hành vi tại màn hình Critical Interaction (Screen C2 - Gói ôn tập do AI tạo)
- **Rà soát cấu trúc tổng hợp:** Người học dành khoảng 40 giây đọc lướt qua 3 phân mục do AI tạo: *Ý CHÍNH CẦN NHỚ* (tổng hợp T1, T2, T3), *CẦN HIỂU THÊM* (tổng hợp T4, T5) và *CÓ THỂ CẦN KIỂM TRA LẠI* (T6).
- **Đánh giá cao việc tách riêng điểm "Chưa hiểu":** Người học tỏ ra rất hài lòng khi thấy mục *CẦN HIỂU THÊM* làm nổi bật ngay khái niệm *Unsupervised Learning* và nguyên nhân *Overfitting* mà họ từng đánh dấu trong khi học, giúp định hình ngay trọng tâm cần ôn lại.
- **Phản ứng với trạng thái Uncertainty (AI Chưa chắc):**
  - Tại mục **"CÓ THỂ CẦN KIỂM TRA LẠI: Câu hỏi về Training Data có thể liên quan đến Overfitting hoặc khả năng generalize"** (từ T6), người học dừng lại đọc kỹ và nhận xét: *"Hệ thống biết tự cảnh báo phần chưa chắc chắn thế này làm mình thấy an tâm hơn hẳn, không sợ AI tự ý suy diễn sai"*.
  - Người học bấm nút `[Xem nguồn]` để trỏ về đoạn bài học gốc nhằm đối chiếu, sau đó quay lại bấm `[Chỉnh sửa]` để ghi chú ngắn gọn hơn.
- **Tương tác với liên kết nguồn (Evidence Link):** Người học bấm thử nút `[Xem đoạn gốc]`, giao diện tự động trỏ về đúng vị trí bài học ban đầu giúp người học nhanh chóng đối chiếu lại bối cảnh giảng dạy.
- **Thao tác tinh chỉnh nhanh:** Người học bấm thử nút `[Chỉnh sửa]` để bổ sung thêm một ý giải thích ngắn vào thẻ ghi chú và bấm `[Xóa]` một ý phụ không cần thiết.

### 3.3. Hành vi tại màn hình User Decision (Screen C3)
- Người học tiếp cận màn hình quyết định cuối cùng với 3 lựa chọn: `[Lưu để ôn tập]`, `[Chỉnh sửa trước khi lưu]`, `[Bỏ qua]`.
- Sau khi đã rà soát và tinh chỉnh nhanh ở màn hình C2, người học cảm thấy tin tưởng vào kết quả và tự tin bấm **`[Lưu để ôn tập]`**.

---

## 4. Điểm ma sát & Khó khăn của người dùng (Friction Points)
1. **Cảm giác bị động ban đầu & Giảm tính sở hữu (Lack of Ownership):** Do AI tự động tạo sẵn toàn bộ tài liệu, người học ban đầu có cảm giác đây là sản phẩm của "máy móc" chứ không phải do chính mình đúc kết, dẫn đến tâm lý đọc lướt qua nhanh thay vì suy ngẫm sâu như khi tự tay sắp xếp.
2. **Lo lắng về an toàn dữ liệu gốc (Raw Data Safety):** Người học ngập ngừng trước nút `[Bỏ qua]` vì băn khoăn liệu thao tác này có xóa mất các highlight và ghi chú gốc ban đầu trên bài học hay không (cần hiển thị thông điệp cam kết bảo toàn dữ liệu gốc).
3. **Độ súc tích của nội dung:** Một số đoạn trích xuất trong mục "Ý chính cần nhớ" còn hơi dài dòng (bê nguyên câu highlight), người học mong muốn AI cô đọng hơn thành các từ khóa / gạch đầu dòng ngắn gọn.

---

## 5. Điểm ngạc nhiên & Phản hồi tích cực (Eureka Moments)
- **Tốc độ và sự tiện lợi vượt trội:** Toàn bộ quá trình từ lúc nhận thông báo đến khi có một gói ôn tập hoàn chỉnh chỉ mất chưa đầy 1 phút (so với 20–30 phút tự biên tập thủ công), giải quyết triệt để rào cản lười ôn tập sau giờ học.
- **Trạng thái Uncertainty tạo dựng lòng tin vững chắc:** Cơ chế công khai những điểm AI chưa chắc chắn biến AI thành một "trợ lý đề xuất khiêm tốn", giúp người học giải tỏa định kiến "AI hộp đen" và hoàn toàn tin tưởng vào hệ thống.
- **Khả năng truy xuất ngược tức thì (Traceability):** Nút `[Xem đoạn gốc]` giúp giải quyết dứt điểm nỗi sợ "mất ngữ cảnh", cho phép người học kiểm chứng thông tin chỉ với một cú click.
