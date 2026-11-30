<div align="center">

# 🧠 Graph4Life

### Lesson Studio — biến bài giảng thành bản đồ tri thức sống

**Slide / Video ⇄ Knowledge Graph ⇄ Grounded Quiz ⇄ Adaptive Learning**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Tests](https://img.shields.io/badge/tests-24%20passed-brightgreen)](#-kiểm-thử--đánh-giá)
[![Status](https://img.shields.io/badge/status-working%20prototype-orange)](#-trạng-thái-dự-án)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[🎬 Xem demo](#-demo) · [🚀 Chạy thử](#-quick-start) · [🧩 Kiến trúc](#-kiến-trúc-hệ-thống) · [📊 Kết quả](#-kiểm-thử--đánh-giá) · [📄 AI Spec](spec.md)

</div>

---

## 🎬 Demo

<p align="center">
  <img src="docs/demo-preview.gif" alt="Graph4Life — Video đồng bộ với Knowledge Graph theo thời gian thực" width="900" />
</p>

<p align="center">
  <b>Video bài giảng chạy tới đâu → concept tương ứng trên Knowledge Graph sáng tới đó.</b><br/>
  Click một node trên graph → video tự seek về đúng timestamp chứa kiến thức đó.
</p>

▶️ **[Xem video demo đầy đủ (49 giây, có tiếng)](docs/demo.mp4)**

> Bản nén nhẹ dùng cho README nằm ở [`docs/demo.mp4`](docs/demo.mp4), ảnh động preview ở [`docs/demo-preview.gif`](docs/demo-preview.gif). File `video.mp4` gốc (~58 MB) chỉ giữ ở máy local và không commit lên Git.

---

## 🎯 Bài toán

Tài liệu học tập được trình bày **tuyến tính** theo slide hoặc timeline video. Hệ quả:

| Phía giảng viên | Phía học viên |
|---|---|
| Mất công xác định concept chính, quan hệ giữa chúng và nguồn gốc từng kiến thức | Không thấy mối liên hệ giữa các kiến thức |
| Soạn quiz thủ công, khó đảm bảo bám sát tài liệu | Làm sai quiz nhưng không biết mình hổng kiến thức nền nào |
| Khó kiểm chứng nội dung AI sinh ra có đúng nguồn | Khó tìm lại đúng slide / đoạn video cần ôn |

**Graph4Life giải quyết cả ba pain này bằng một semantic layer trung tâm: Knowledge Graph.**

Khảo sát ban đầu của nhóm: **8/9 học viên** gặp khó khăn khi xác định quan hệ giữa kiến thức; **7/8 câu trả lời hợp lệ** chọn *“khó kiểm chứng đáp án/kiến thức xuất phát từ nguồn nào”* là pain nổi bật; **2/2 giảng viên** được phỏng vấn xác nhận nhu cầu. Chi tiết: [`spec.md` §1](spec.md).

---

## ✨ Tính năng chính

| Tính năng | Mô tả |
|---|---|
| 📥 **Đa nguồn đầu vào** | Upload `.pdf` / `.pptx` / `.docx`, dán link tài liệu, hoặc link YouTube. Video được bóc transcript kèm timestamp. |
| 🧩 **Concept & Relationship Extraction** | Trích xuất khái niệm học thuật, chuẩn hoá/khử trùng lặp, xây quan hệ `prerequisite_of`, `part_of`, `leads_to`, `contrast`. |
| 🔄 **Đồng bộ hai chiều Video ⇄ Graph** | Video/slide chạy → node đang học được highlight. Click node → viewer nhảy đúng slide/timestamp. |
| 🔍 **Source Grounding** | Mỗi concept và quiz giữ citation về đúng slide, page hoặc `start_time`/`end_time` của video. |
| 🧠 **Grounded Quiz 3 nhánh** | `GENERATE_QUIZ` khi đủ evidence · `DISAMBIGUATE` khi mơ hồ · `REFUSE_UNGROUNDED` khi tài liệu không hỗ trợ. Không bịa kiến thức ngoài nguồn. |
| 🛡️ **Deterministic Validator** | Kiểm tra citation, distractor, đáp án đúng và grounding trước khi trả quiz về UI. |
| 👩‍🏫 **Lecturer Review** | Giảng viên Approve / Edit / Reject nội dung AI trước khi publish (human-in-the-loop). |
| 📈 **Adaptive Learning** | Quiz → Concept Mastery → phát hiện concept yếu → BFS tìm prerequisite → gợi ý đúng slide/timestamp cần ôn. |

**Nguyên tắc cốt lõi:**

> AI biết mình đang dạy kiến thức nào, kiến thức đó đến từ đâu, và học viên đang thiếu phần nào.

---

## 🧩 Kiến trúc hệ thống

```mermaid
flowchart LR
    A["PDF / PPTX / DOCX\nYouTube / Slide link"] --> B["Ingestion\n& Chunking"]
    B --> C["Concept\nExtraction"]
    C --> D["Normalize\n& Deduplicate"]
    D --> E["Relationship\nExtraction"]
    E --> F[("Knowledge\nGraph")]
    B --> G["Source\nGrounding"]
    F --> G
    G --> H{"Quiz\nDecision"}
    H -->|đủ evidence| I["GENERATE_QUIZ\n+ citation"]
    H -->|evidence mơ hồ| J["DISAMBIGUATE"]
    H -->|không có evidence| K["REFUSE_UNGROUNDED"]
    F <--> L["Slide / Video\n⇄ Graph"]
    I --> M["Lecturer Review\nApprove / Edit / Reject"]
    I --> N["Concept\nMastery"]
    N --> O["Prerequisite\nRecommendation"]
    O --> L
```

### Luồng end-to-end

```text
Tài liệu bài giảng
      ↓
Structured Chunks  (slide / page / timestamp)
      ↓
Concept Extraction → Normalization → Relationship Extraction
      ↓
Knowledge Graph  ──────────────┐
      ↓                        │
Source Mapping                 │
      ↓                        │
Slide / Video ⇄ Graph  ←───────┘
      ↓
Grounded Quiz (GENERATE / DISAMBIGUATE / REFUSE)
      ↓
Lecturer Review → Publish
      ↓
Student Answer → Concept Mastery → Weak Prerequisite
      ↓
Recommended Slide / Timestamp
```

---

## 🛠️ Tech stack

| Lớp | Công nghệ |
|---|---|
| **Backend** | Python 3.12 · FastAPI · Pydantic · Uvicorn |
| **AI / Graph** | Gemini API · prompt + grounded generation · deterministic validation · JSON Knowledge Graph |
| **Ingestion** | `pypdf` · `python-pptx` · `python-docx` · `youtube-transcript-api` · `faster-whisper` (ASR local, optional) |
| **Frontend** | HTML/CSS/JavaScript thuần · SVG Knowledge Graph · YouTube IFrame API · PDF viewer |
| **Testing** | `pytest` · synthetic Golden Set 26 cases · backend/E2E evaluation scripts |

---

## 🚀 Quick start

### 1. Cài đặt

```powershell
git clone https://github.com/lovelypoet/Graph4Life.git
cd Graph4Life

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Cấu hình API key

```powershell
Copy-Item .env.example .env
# Mở .env và điền GEMINI_API_KEY
```

```dotenv
GEMINI_API_KEY=your_key_here
QUIZ_LLM_PROVIDER=gemini
QUIZ_MODEL=gemini-3.6-flash
QUIZ_EVIDENCE_TOP_K=3
QUIZ_EVIDENCE_MAX_CHARS=6000
QUIZ_LLM_TIMEOUT_SECONDS=30
```

### 3. Chạy backend

```powershell
uvicorn main:app --reload --port 8000
```

- API: <http://127.0.0.1:8000>
- Swagger UI: <http://127.0.0.1:8000/docs>
- Annotation tool: <http://127.0.0.1:8000/annotation>

### 4. Chạy frontend

```powershell
# Terminal khác, tại thư mục gốc repo
python -m http.server 5500
```

Mở một trong hai giao diện:

| Trang | URL | Nội dung |
|---|---|---|
| **Lesson Studio** | <http://localhost:5500/fe/index.html> | Video/Slide ⇄ Knowledge Graph, quiz, mastery |
| **Guided demo** | <http://localhost:5500/index.html> | Luồng demo có hướng dẫn từng bước |

> Frontend gọi backend tại `http://127.0.0.1:8000`. Nếu chưa cấu hình Gemini key, giao diện vẫn chạy với dữ liệu mock; quiz generation sẽ trả về quyết định an toàn thay vì bịa nội dung.

### 5. Chạy test

```powershell
pytest -q
python -m evals.run_eval          # AI evaluation trên synthetic Golden Set
python -m eval.run_backend_eval   # Backend evaluation
```

---

## 📁 Cấu trúc repo

```text
Graph4Life/
├── ai/                     # Pipeline AI: extraction, graph, grounding, quiz
│   ├── extraction/         # Concept + relationship extraction, normalization
│   ├── graph/              # Graph builder, source mapper, validator
│   ├── grounding/          # Evidence retrieval & verification
│   ├── quiz/               # Grounded quiz, decision policy, LLM providers
│   └── schemas/            # Chunk / concept / graph schemas
├── adaptive_learning/      # Backend: ingestion, storage, API, mastery, BFS
├── fe/                     # Lesson Studio UI (Video ⇄ Graph)
├── index.html              # Guided demo flow
├── main.py                 # FastAPI entry point
├── annotation_api.py       # Annotation API cho human review
├── tests/                  # 24 pytest software tests
├── evals/                  # AI evaluation framework + báo cáo
├── eval/                   # Golden set, backend / E2E / slide evaluation
├── validation/             # Ingestion, quiz, AI & user validation logs
├── scripts/                # Ingestion, annotation pack, demo scripts
├── docs/                   # Video demo + preview GIF
├── spec.md                 # AI Spec: user, impact, thiết kế, rủi ro, quality bar
├── BE.md                   # Danh sách & contract API backend
├── TEST_CASE_REPORT.md     # Báo cáo test case
├── LICENSE                 # MIT License
└── requirements.txt
```

---

## 🔌 API tiêu biểu

| Method | Endpoint | Chức năng |
|---|---|---|
| `POST` | `/adaptive/lessons/video` | Nạp bài giảng từ link video (YouTube → transcript + timestamp) |
| `POST` | `/adaptive/lessons/slide` | Nạp bài giảng từ link slide/tài liệu |
| `POST` | `/adaptive/upload` | Upload `.pdf` / `.pptx` / `.docx` |
| `GET` | `/adaptive/lessons/{lesson_id}` | Chi tiết lesson, slides, transcript, concepts |
| `GET` | `/adaptive/knowledge-graph/{lesson_id}` | Nodes + edges để vẽ graph |
| `GET` | `/adaptive/concepts/by-slide/{n}` | Concept gắn với slide N |
| `GET` | `/adaptive/concepts/by-time/{seconds}` | Concept tại giây video tương ứng |
| `POST` | `/api/quiz/generate` | Sinh grounded quiz từ concept + evidence |
| `POST` | `/adaptive/quiz/answer` | Ghi nhận attempt, cập nhật mastery |
| `GET` | `/adaptive/recommendation/{student_id}` | Gợi ý prerequisite + source cần ôn |

Chi tiết request/response: [`BE.md`](BE.md) và Swagger `/docs`.

---

## 📊 Kiểm thử & đánh giá

### Software tests

```text
24/24 pytest passed
```

### AI evaluation — synthetic Golden Set (26 cases)

| Metric | Kết quả |
|---|---:|
| Concept F1 | **1.000** |
| Relationship F1 | **1.000** |
| Decision accuracy (GENERATE / DISAMBIGUATE / REFUSE) | **1.000** |
| False `GENERATE_QUIZ` | **0** |
| False refusal | **0** |
| Citation accuracy | **0.692** |
| Unsupported claim rate | **0.308** |
| Publishable quizzes | **10** |
| Critical unsupported-grounded failures | **0 trong các quiz được trả về** (5 ứng viên bị validator giữ lại) |

> ⚠️ **Đọc kết quả một cách trung thực:** đây là kết quả trên **26 case synthetic**, chưa có human-labeled real case. Concept/Relation/Decision đạt cao trên tập synthetic, nhưng **Citation Accuracy 0.692 < quality bar 90%** → kết luận tổng thể vẫn là **INCONCLUSIVE**, chưa đủ điều kiện coi là production-ready. Nhóm ưu tiên chặn critical failure (không generate khi thiếu evidence) hơn là làm đẹp con số.

Báo cáo đầy đủ: [`evals/reports/final_summary.md`](evals/reports/final_summary.md) · [`validation/README.md`](validation/README.md) · [`TEST_CASE_REPORT.md`](TEST_CASE_REPORT.md).

### Quality bar đã chốt trước khi chạy baseline

> MVP đạt khi **≥80% case** trong Golden Set đúng expected behavior, **Citation Accuracy ≥90%**, và **không có critical case** nào tạo nội dung được tuyên bố grounded khi source hoàn toàn không hỗ trợ.

---

## 🎥 Cách để README hiển thị video demo

README của GitHub **không render `<iframe>` YouTube** và cũng **không phát video `.mp4` từ đường dẫn tương đối trong repo**. Có 3 cách đã dùng / có thể dùng:

### ✅ Cách 1 — GIF preview đã commit (đang dùng)

README hiện nhúng trực tiếp ảnh động:

```markdown
![Demo](docs/demo-preview.gif)
```

GIF nằm trong repo nên **tự động phát trên GitHub, không cần upload ở đâu khác**. Đây là cách ổn định nhất để “khoe” demo ngay đầu README.

### ✅ Cách 2 — Upload video lên GitHub attachment (khuyên dùng cho video đầy đủ)

GitHub hỗ trợ phát video khi video được upload dưới dạng **attachment của Issue / Pull Request / Discussion**:

1. Tạo một **Issue mới** trong repo (có thể để private rồi đóng lại).
2. Kéo–thả file `video.mp4` (hoặc `docs/demo.mp4`) vào ô soạn comment.
3. Chờ GitHub upload xong, copy URL dạng:
   `https://github.com/user-attachments/assets/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
4. Dán URL đó vào README. Có 2 cách:

```markdown
<!-- Cách A: dán URL trần trên một dòng riêng — GitHub tự render video player -->
https://github.com/user-attachments/assets/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

```html
<!-- Cách B: dùng thẻ video để kiểm soát kích thước -->
<video src="https://github.com/user-attachments/assets/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" controls muted playsinline width="100%"></video>
```

> Mẹo: dùng `controls muted playsinline` để video không tự phát tiếng và chạy được trên mobile.

### ✅ Cách 3 — YouTube + ảnh thumbnail dẫn link

Nếu muốn video dài, chất lượng cao và có thể tua:

1. Upload video lên YouTube (unlisted cũng được).
2. Lấy ảnh thumbnail: `https://img.youtube.com/vi/<VIDEO_ID>/maxresdefault.jpg`
3. Chèn ảnh có link trong README:

```markdown
[![Xem demo Graph4Life](https://img.youtube.com/vi/<VIDEO_ID>/maxresdefault.jpg)](https://www.youtube.com/watch?v=<VIDEO_ID>)
```

Người xem bấm vào ảnh sẽ mở YouTube. Cách này **nhẹ repo**, không giới hạn dung lượng, nhưng không phát trực tiếp trong README.

> 📌 **Lưu ý dung lượng:** file `video.mp4` gốc nặng ~58 MB. Không nên commit trực tiếp file này lên Git (GitHub cảnh báo >50 MB, chặn >100 MB). Repo đã có bản nén `docs/demo.mp4` (~1.3 MB) và GIF preview (~0.5 MB).

---

## 📌 Trạng thái dự án

| Hạng mục | Trạng thái |
|---|---|
| Ingestion PDF / PPTX / DOCX / YouTube + timestamp | ✅ Working |
| Concept extraction, normalization, relationship extraction | ✅ Working |
| Knowledge Graph + source grounding | ✅ Working |
| Grounded Quiz + 3-way decision + deterministic validator | ✅ Working |
| Video ⇄ Graph synchronization (highlight + click-to-seek) | ✅ Working |
| Quiz → Concept Mastery → prerequisite recommendation | ✅ Working (MVP loop) |
| 24 software tests | ✅ Passing |
| AI evaluation trên synthetic Golden Set | ✅ Đã chạy, kết quả trung thực ở trên |
| Human-labeled real evaluation | ⏳ Đang chuẩn bị annotation |
| Lecturer Review UI hoàn chỉnh | 🚧 MVP, đang hoàn thiện |
| Production-scale deployment | ❌ Ngoài phạm vi MVP |

---

## 👥 Đội ngũ

**Lớp 3A · Phòng E402 · Batch 04**

| Thành viên | Mã học viên | Vai trò | Phụ trách |
|---|---|---|---|
| **Nguyễn Đức Anh** | 2A202602508 | Leader · AI & Knowledge Graph | Concept/Relationship Extraction, Knowledge Graph, Source Grounding, Grounded Quiz, prompt, Golden Set, AI Evaluation |
| **Nguyễn Như Tài** | 2A202602976 | Backend & Data | Ingestion, chunking, source metadata, storage, API, graph persistence, concept ↔ slide/timestamp mapping |
| **Lò Văn Long** | 2A202602541 | Frontend | Lesson Studio UI, Slide/Video Viewer, Graph visualization, đồng bộ hai chiều, citation, quiz & lecturer review UI |
| **Nguyễn Công Vinh** | 2A202602519 | Fullstack · Adaptive Learning | Tích hợp FE–BE, concept mastery, prerequisite recommendation, integration/E2E testing |

---

## 📚 Tài liệu

- [`spec.md`](spec.md) — AI Spec đầy đủ: user & job, impact, thiết kế, 4 lớp rủi ro, quality bar, changelog.
- [`BE.md`](BE.md) — Phạm vi backend và danh sách API.
- [`TEST_CASE_REPORT.md`](TEST_CASE_REPORT.md) — Báo cáo test case.
- [`evals/`](evals/README.md) — Framework đánh giá AI và các báo cáo baseline / iteration.
- [`validation/`](validation/README.md) — Nhật ký validation ingestion, quiz và người dùng.
- [`postman_collection.json`](postman_collection.json) — Bộ request mẫu cho API.

---

## 📄 License

Dự án được phát hành dưới giấy phép **MIT License**. Xem [`LICENSE`](LICENSE).

<div align="center">

**Graph4Life — học đúng chỗ đang hổng, hiểu đúng nguồn kiến thức.**

⭐ Nếu thấy dự án thú vị, hãy để lại một ngôi sao!

</div>
