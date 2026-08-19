# Three Option Design Sheet

## 1. Shared Design Context

| Hạng mục | Quyết định chung |
| :--- | :--- |
| **Product context** | Nền tảng học trực tuyến hỗ trợ người học ghi nhận và tổ chức các nội dung quan trọng trong quá trình học |
| **Target user** | Học viên thường xuyên học các bài dài, có highlight, ghi chú, câu hỏi hoặc nội dung chưa hiểu |
| **Situation** | Người học vừa hoàn thành hoặc gần hoàn thành một bài học và đã tạo nhiều dấu vết học tập rời rạc |
| **Task** | Biến các highlight, ghi chú, câu hỏi và điểm “Chưa hiểu” thành nội dung dễ hiểu và dễ xem lại |
| **Desired outcome** | Giảm công sức tổ chức và tìm lại thông tin nhưng vẫn giữ được quyền kiểm soát của người học |
| **Content fixture** | Bài học “Machine Learning cơ bản” với cùng 6 learning traces T1–T6 |
| **Platform** | Desktop web |
| **Prototype scope** | Common Context → Critical Interaction → Result/User Decision |
| **Reset path** | Luôn có đường quay về bài học / common context |

---

## 2. Information Architecture chung

```text
BÀI HỌC
│
├── Lesson navigation
│
├── Lesson content
│   ├── Machine Learning
│   ├── Training & Test Data
│   ├── Supervised Learning
│   ├── Unsupervised Learning
│   └── Overfitting
│
└── Learning traces
    ├── Highlight
    ├── Chưa hiểu
    ├── Question
    └── Personal note
         ↓
    OPTION A / B / C
```

---

## 3. Shared Layout

### Common Context Screen

> Cả 3 option nên bắt đầu bằng cùng một màn hình.

```text
┌─────────────────────────────────────────────────────────────────────┐
│ Logo                    Machine Learning cơ bản       Progress 80%  │
├───────────────┬──────────────────────────────┬──────────────────────┤
│ BÀI HỌC       │ NỘI DUNG BÀI HỌC             │ DẤU VẾT HỌC TẬP      │
│               │                              │                      │
│ 1. ML là gì   │ Machine Learning là...       │ 6 mục đã lưu         │
│               │                              │                      │
│ 2. Data       │ [Highlighted content]        │ Highlight            │
│               │                              │ Chưa hiểu            │
│ 3. Supervised │ Training Data là...          │ Câu hỏi              │
│               │                              │ Ghi chú              │
│ 4. Unsuper... │                              │                      │
│               │ [Marked as Chưa hiểu]        │                      │
│ 5. Overfitting│                              │                      │
│               │                              │                      │
│               │                              │ [Action Button]      │
└───────────────┴──────────────────────────────┴──────────────────────┘
```

### Shared components

| Component | Mô tả |
| :--- | :--- |
| **Top navigation** | Tên bài học + tiến độ |
| **Lesson sidebar** | Danh sách các section |
| **Content area** | Nội dung bài học |
| **Learning trace card** | Hiển thị highlight, note, question hoặc “Chưa hiểu” |
| **Source link** | “Xem đoạn gốc” |
| **Primary action** | Thay đổi theo Option A/B/C |
| **Back/reset action** | “Quay lại bài học” |

---

## 4. Option A — User-led Learning Organizer

### Solution mechanism
**User creates / initiates**
Người học tự tổ chức các learning traces.

### Screen flow
```text
COMMON CONTEXT
      ↓
"Tổ chức ghi chú"
      ↓
MANUAL ORGANIZATION
      ↓
RESULT / USER DECISION
```

### Screen A1 — Common Context
- **Primary CTA:** `Tổ chức ghi chú`
- **Mục đích:** Khi click, user chủ động bắt đầu quá trình tổ chức.

### Screen A2 — Critical Interaction
```text
┌─────────────────────────────────────────────────────────────────┐
│ ← Quay lại bài học          Tổ chức ghi chú                     │
├─────────────────────────────┬───────────────────────────────────┤
│ DẤU VẾT CHƯA SẮP XẾP        │ GHI CHÚ CỦA TÔI                  │
│                             │                                   │
│ [T1 Machine Learning...]    │ KHÁI NIỆM CHÍNH                 │
│ [T2 Training/Test Data]     │ ├── T1                          │
│ [T3 Classification...]      │                                 │
│                             │ DỮ LIỆU VÀ ĐÁNH GIÁ              │
│ [T4 Chưa hiểu...]           │ ├── T2                          │
│ [T5 Overfitting...]         │                                 │
│ [T6 Question...]            │ CẦN HIỂU THÊM                   │
│                             │ ├── T4                          │
│                             │ └── T6                          │
│                             │                                 │
│                             │ [+ Tạo nhóm mới]                 │
└─────────────────────────────┴───────────────────────────────────┘
```

- **User actions:**
  - Kéo thả item.
  - Tạo nhóm.
  - Đổi tên nhóm.
  - Xóa item khỏi nhóm.
  - Xem nội dung gốc.
- **Critical test:** User có biết cách tổ chức các dấu vết mà không cần được hướng dẫn không?

### Screen A3 — Result
```text
┌─────────────────────────────────────────────┐
│ Ghi chú đã được tổ chức                     │
│                                             │
│ Khái niệm chính                             │
│ • Machine Learning                          │
│                                             │
│ Dữ liệu và đánh giá                         │
│ • Training Data / Test Data                 │
│                                             │
│ Cần hiểu thêm                               │
│ • Unsupervised Learning                     │
│ • Overfitting                               │
│                                             │
│ [Tiếp tục chỉnh sửa]                        │
│ [Lưu ghi chú]                               │
│ [Quay lại bài học]                          │
└─────────────────────────────────────────────┘
```

---

## 5. Option B — AI Structure Suggester

### Solution mechanism
**User + AI co-create**
AI tạo bản nháp. User quyết định kết quả cuối cùng.

### Screen flow
```text
COMMON CONTEXT
      ↓
"Tạo bản nháp ghi chú"
      ↓
AI STRUCTURE PROPOSAL + USER REVIEW
      ↓
RESULT / ACCEPT / EDIT / REJECT
```

### Screen B1 — Common Context
- **Primary CTA:** `Tạo bản nháp ghi chú`
- **Expectation text:**
  > AI sẽ sử dụng các nội dung bạn đã highlight, đánh dấu “Chưa hiểu”, câu hỏi và ghi chú để đề xuất cách tổ chức. Bạn có thể chỉnh sửa trước khi lưu.

### Screen B2 — Critical Interaction
```text
┌─────────────────────────────────────────────────────────────────┐
│ ← Quay lại bài học       Bản nháp AI                            │
├──────────────────────────────┬──────────────────────────────────┤
│ AI DỰA TRÊN                  │ BẢN NHÁP GHI CHÚ                 │
│                              │                                  │
│ ✓ T1 Highlight              │ KHÁI NIỆM CHÍNH                  │
│ ✓ T2 Personal note          │ ├── Machine Learning             │
│ ✓ T3 Highlight              │                                  │
│ ✓ T4 Chưa hiểu              │ DỮ LIỆU VÀ MÔ HÌNH               │
│ ✓ T5 Highlight              │ ├── Training Data                │
│ ✓ T6 Question               │                                  │
│                              │ CẦN HIỂU THÊM                    │
│                              │ ├── Unsupervised Learning        │
│                              │                                  │
│                              │ AI CHƯA CHẮC                     │
│                              │ T6 có thể thuộc:                 │
│                              │ ○ Overfitting                    │
│                              │ ○ Khả năng tổng quát hóa         │
│                              │                                  │
│                              │ [Chỉnh sửa] [Xem đoạn gốc]       │
└──────────────────────────────┴──────────────────────────────────┘
```

- **Critical components:**
  - **AI Evidence Panel:** Cho user biết AI đã dùng:
    - Highlight.
    - Note.
    - Question.
    - “Chưa hiểu”.
  - **Uncertainty State:** Ví dụ: *“AI chưa chắc về cách phân loại nội dung này.”*
    - User có thể: Chọn category, Chuyển category, Giữ nguyên, Xóa khỏi bản nháp.

### Screen B3 — User Decision
```text
┌───────────────────────────────────────────────┐
│ Bản ghi chú đã sẵn sàng                       │
│                                               │
│ Bạn đã chỉnh sửa 2 đề xuất của AI             │
│                                               │
│ [Tiếp tục chỉnh sửa]                          │
│ [Lưu ghi chú]                                 │
│ [Bỏ bản nháp]                                 │
│                                               │
│ ← Quay lại bài học                            │
└───────────────────────────────────────────────┘
```

- **Recovery rule:**
  - Nếu user chọn *Bỏ bản nháp*:
  ```text
  AI draft bị loại bỏ
          ↓
  Highlight / Note / Question gốc vẫn giữ nguyên
          ↓
  Quay về Common Context
  ```

---

## 6. Option C — AI-generated Review Package

### Solution mechanism
**AI creates / initiates → User reviews**
AI chủ động tạo nội dung để ôn tập.

### Screen flow
```text
COMMON CONTEXT
      ↓
BÀI HỌC HOÀN THÀNH
      ↓
AI REVIEW PACKAGE
      ↓
SAVE / EDIT / DISMISS
```

### Screen C1 — Common Context
Sau khi user hoàn thành bài học:
```text
┌──────────────────────────────────────────────┐
│ Hoàn thành bài học                           │
│                                              │
│ Bạn đã tạo 6 dấu vết trong khi học.          │
│                                              │
│ Hệ thống có thể tổng hợp các nội dung này    │
│ thành một gói ôn tập để bạn xem lại.         │
│                                              │
│ Kết quả được tạo từ các nội dung bạn đã      │
│ đánh dấu và có thể cần bạn kiểm tra lại.     │
│                                              │
│ [Xem bản tổng hợp]                           │
│ [Quay lại bài học]                           │
└──────────────────────────────────────────────┘
```

### Screen C2 — Critical Interaction
```text
┌────────────────────────────────────────────────┐
│ ← Quay lại bài học      Gói ôn tập             │
├────────────────────────────────────────────────┤
│ Ý CHÍNH CẦN NHỚ                                │
│                                                │
│ • Machine Learning học từ dữ liệu              │
│ • Training Data dùng để huấn luyện             │
│ • Test Data dùng để đánh giá                   │
│                                                │
│ [Xem đoạn gốc]                                 │
│                                                │
│ CẦN HIỂU THÊM                                  │
│                                                │
│ ! Unsupervised Learning                        │
│ ! Vì sao xảy ra Overfitting?                   │
│                                                │
│ CÓ THỂ CẦN KIỂM TRA LẠI                        │
│                                                │
│ Câu hỏi về Training Data có thể liên quan      │
│ đến Overfitting hoặc khả năng generalize.      │
│                                                │
│ [Giữ] [Chỉnh sửa] [Xóa] [Xem nguồn]           │
└────────────────────────────────────────────────┘
```

### Screen C3 — User Decision
```text
┌──────────────────────────────────────────────┐
│ Bạn muốn làm gì với gói ôn tập này?          │
│                                              │
│ [Lưu để ôn tập]                              │
│ [Chỉnh sửa trước khi lưu]                    │
│ [Bỏ qua]                                     │
│                                              │
│ ← Quay lại bài học                           │
└──────────────────────────────────────────────┘
```

---

## 7. Design System chung

### Color usage
Không cần xây dựng một visual identity phức tạp. Chỉ cần các semantic states:

| State | Ý nghĩa |
| :--- | :--- |
| **Default** | Nội dung bài học |
| **Highlight** | Nội dung quan trọng |
| **Question** | Câu hỏi của user |
| **Unclear** | Nội dung “Chưa hiểu” |
| **AI suggestion** | Nội dung do AI đề xuất |
| **Uncertainty** | AI chưa chắc |
| **Source** | Liên kết về nội dung gốc |

### Component inventory

```text
SHARED COMPONENTS

Navigation
├── Top bar
├── Lesson sidebar
└── Back / Reset action

Learning content
├── Lesson section
├── Highlight
├── Note
├── Question
└── Chưa hiểu marker

Interaction
├── Primary button
├── Secondary button
├── Card
├── Source link
├── Edit action
└── Dismiss action

AI-specific
├── AI draft card
├── Evidence/source indicator
└── Uncertainty indicator
```

---

## 8. Interaction Comparison

```text
OPTION A

Learning traces
        ↓
User manually organizes
        ↓
Structured note
```

```text
OPTION B

Learning traces
        ↓
AI proposes structure
        ↓
User reviews and edits
        ↓
Structured note
```

```text
OPTION C

Learning traces
        ↓
AI creates review package
        ↓
User reviews
        ↓
Save / Edit / Dismiss
```
