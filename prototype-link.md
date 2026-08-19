# PROTOTYPE LINKS & HƯỚNG DẪN TRẢI NGHIỆM - TRACK 1 (DAY 18)

---

## 1. Thông tin chung
- **Họ và tên:** Nguyễn Thị Việt Vinh
- **Mã học viên (MHV):** 2A202601836
- **Tên nhóm:** BMV
- **Case Study:** Case B — AI Notes: Personal Learning Notes
- **Công cụ thiết kế:** Google Stitch

---

## 2. Link Prototype 3 Solution Options

👉 **Link dự án Prototype (Google Stitch):**  
**[https://stitch.withgoogle.com/projects/7307480955276053071](https://stitch.withgoogle.com/projects/7307480955276053071)**

---

## 3. Tổng quan 3 Options trong Prototype

| Option | Tên giải pháp | Cơ chế Human–AI | Trọng tâm kiểm chứng trong Prototype |
| :---: | :--- | :--- | :--- |
| **Option A** | **User-led Learning Organizer** *(Người học tự tổ chức)* | Không sử dụng AI (User manual) | Người học tự kéo thả, tạo nhóm và sắp xếp 6 dấu vết học tập (T1–T6) mà không cần AI hỗ trợ. |
| **Option B** | **AI Structure Suggester** *(AI gợi ý cấu trúc, User đồng hoàn thiện)* | **AI + Human Co-create** | AI đề xuất cấu trúc phân nhóm (Khái niệm chính, Dữ liệu & mô hình, Cần hiểu thêm), hiển thị **AI Evidence Panel**, trạng thái **Uncertainty (AI chưa chắc)** và cho phép User duyệt/chỉnh sửa. |
| **Option C** *(Phụ trách chính)* | **AI-generated Review Package** *(AI chủ động tạo gói ôn tập)* | **AI initiates $\rightarrow$ Human reviews** | AI tự động tổng hợp toàn bộ dấu vết thành gói ôn tập sau bài học; User chỉ thực hiện bước review và lưu/chỉnh sửa/bỏ qua. |

---

## 4. Kịch bản & Hướng dẫn kiểm thử Prototype

### 4.1. Bối cảnh chung (Shared Context & Content Fixture)
- **Bài học mẫu:** *"Machine Learning cơ bản"* (Progress: 80%).
- **6 Dấu vết học tập đầu vào (T1–T6):**
  1. `T1` [Highlight]: Khái niệm Machine Learning học từ dữ liệu.
  2. `T2` [Personal note]: Phân biệt Training Data và Test Data.
  3. `T3` [Highlight]: Học có giám sát (Supervised Learning) và Classification.
  4. `T4` [Chưa hiểu]: Điểm khác biệt giữa Unsupervised và Supervised Learning.
  5. `T5` [Highlight]: Hiện tượng Overfitting khi huấn luyện mô hình.
  6. `T6` [Question]: Dữ liệu ít thì có dễ bị Overfitting không? Liên quan gì đến Generalization?

### 4.2. Luồng trải nghiệm chính (Screen Flow)
```text
[Screen 1: Common Context] (Bài học ML + 6 learning traces T1–T6)
            ↓
    [Chọn Action Button theo Option A / B / C]
            ↓
[Screen 2: Critical Interaction]
  ├── Option A: Giao diện kéo thả thủ công vào các nhóm
  ├── Option B: Giao diện bản nháp AI (Evidence Panel + Uncertainty state + Edit)
  └── Option C: Giao diện gói ôn tập tự động (Keypoints + Unclear items + Q&A)
            ↓
[Screen 3: User Decision & Recovery]
  ├── Lưu ghi chú / Gói ôn tập
  ├── Chỉnh sửa hoặc từ chối bản nháp (Discard draft)
  └── Quay lại bài học (Bảo toàn dữ liệu gốc)
```