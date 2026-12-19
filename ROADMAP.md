# Lộ Trình 16 Tuần Tự Học AI Engineering (Thực Chiến & Hệ Thống)

> **Mục tiêu:** Chuyển dịch từ kỹ sư kết cấu gỗ sang **AI Engineer** tập trung vào xây dựng ứng dụng thực tế (RAG, Evaluation, Tool Calling, Agents & Monitoring).
> **Thời lượng:** 90 phút Deep Work mỗi sáng (`07:30 – 09:00`), ưu tiên năng lượng đỉnh điểm buổi sáng cho AI trước khi xử lý công việc kỹ thuật thường ngày.

---

## 1. Hệ Sinh Thái Tài Liệu

* **Trục chính (Lý thuyết & Tư duy kiến trúc):** Sách *Kỹ thuật AI: Xây dựng ứng dụng với mô hình nền* (*AI Engineering: Building Applications with Foundation Models* – Chip Huyen).
* **Trục chính (Thực hành & Đóng gói sản phẩm):** **`DataTalksClub/llm-zoomcamp`** (học *self-paced* theo cấu trúc tuần, tự đặt deadline vào Chủ nhật).
* **Tài liệu bổ trợ (Tra cứu nền móng khi bị kẹt):** **`rohitg00/ai-engineering-from-scratch`** (chỉ kéo đúng bài liên quan đến attention, embeddings, RAG, MCP khi cần hiểu sâu bản chất — tránh sa đà code lại toán từ đầu).

---

## 2. Nhịp Học 90 Phút Mỗi Sáng (`07:30 – 09:00`)

Áp dụng công thức **45 – 5 – 40** để vừa nắm bản chất vừa ra được code mỗi ngày:

* **07:30 – 08:15 (45 phút) — Nạp lý thuyết & Kiến trúc:** Đọc sách *Kỹ thuật AI* hoặc xem ghi chú bài giảng LLM Zoomcamp. Tập trung trả lời câu hỏi *"Trade-off ở đây là gì? Khi nào dùng cách A thay vì cách B?"*.
* **08:15 – 08:20 (5 phút) — Nghỉ ngắn:** Đứng dậy, uống nước, không lướt điện thoại.
* **08:20 – 09:00 (40 phút) — Thực hành Zoomcamp:** Mở VS Code, gõ code, chạy thử nghiệm và sửa lỗi. *(Ưu tiên chạy local với Python/Docker và API thực tế, tránh sa lầy vào cấu hình Cloud rườm rà).*

---

## 3. Lộ Trình Chi Tiết 16 Tuần

### Giai Đoạn 1: Nền Tảng, API & Tư Duy Đánh Giá (Tuần 1 – 3)
*Mục tiêu: Gọi LLM bài bản bằng Python, ép định dạng đầu ra chuẩn (Structured Outputs) và xây được bộ Rubric/Evaluation đo lường chất lượng mô hình.*

* **Tuần 1: Thiết lập môi trường & LLM API**
  * [ ] Cấu hình môi trường Python (`venv`/`uv`), quản lý `.env`, gọi API (Gemini/OpenAI).
  * [ ] Hiểu sâu về tokens, `temperature`, system prompt, streaming.
  * [ ] *Zoomcamp:* Hoàn thành **Module 1 (Intro & Setup)**.
* **Tuần 2: Structured Outputs & Prompt Engineering**
  * [ ] Sử dụng Pydantic / JSON Schema để ép LLM trả về dữ liệu có cấu trúc.
  * [ ] Áp dụng Few-shot, Chain-of-Thought, phân tách ngữ cảnh rõ ràng.
  * [ ] *Bài tập:* Viết script đọc 1 đoạn văn bản kỹ thuật và trích xuất ra JSON các thông số cần thiết.
* **Tuần 3: Evaluation & Xây dựng Rubric**
  * [ ] *Zoomcamp:* Kéo **Module 4 (Evaluation)** lên học sớm.
  * [ ] Xây dựng tập test case chuẩn, dùng kỹ thuật *LLM-as-a-judge* để chấm điểm tự động và phát hiện ảo giác (hallucination).
  * [ ] **Đầu ra Giai đoạn 1:** Script bóc tách thông số kỹ thuật + Bộ Rubric chấm điểm độ chính xác của LLM.

---

### Giai Đoạn 2: RAG & Vector Search (Tuần 4 – 7)
*Mục tiêu: Dạy AI đọc và tra cứu chính xác trên tài liệu riêng (PDF tiêu chuẩn kỹ thuật, ghi chú, bảng thông số gỗ) kèm trích dẫn nguồn.*

* **Tuần 4: Open-Source LLMs & Docker**
  * [ ] *Zoomcamp:* **Module 2 (Open-source LLMs / Docker)** — chạy mô hình cục bộ (Ollama/vLLM cơ bản) để hiểu giới hạn phần cứng và chi phí.
  * [ ] So sánh chất lượng & độ trễ giữa mô hình API và mô hình local.
* **Tuần 5: Chunking & Embeddings**
  * [ ] Đọc và làm sạch dữ liệu từ PDF/Markdown (xử lý bảng biểu, tiêu đề, lỗi font cơ bản).
  * [ ] Chiến lược chia nhỏ văn bản (chunk size, overlap) và tạo embedding.
  * [ ] *Bổ trợ (nếu cần):* Xem bài về Embeddings trong *AI Engineering from Scratch* (Phase 11).
* **Tuần 6: Vector Database & Hybrid Search**
  * [ ] *Zoomcamp:* **Module 3 (Vector Search)** với Qdrant / Elasticsearch chạy local.
  * [ ] Kết hợp tìm kiếm từ khóa (BM25) + tìm kiếm ngữ nghĩa (Vector Search).
* **Tuần 7: Reranking & Đánh giá hệ thống RAG**
  * [ ] Áp dụng Reranker để đẩy kết quả liên quan nhất lên đầu.
  * [ ] Đưa bộ test case ở Tuần 3 vào chấm điểm **retrieval** (Hit rate, MRR) và **generation**.
  * [ ] **Đầu ra Giai đoạn 2:** Hệ thống RAG tra cứu tài liệu PDF kỹ thuật chạy local, bắt buộc trả về số trang/mục trích dẫn.

---

### Giai Đoạn 3: Agents, Tool Calling & Monitoring (Tuần 8 – 11)
*Mục tiêu: Nâng cấp từ hỏi-đáp thành trợ lý biết tự gọi công cụ tính toán/tra cứu và có hệ thống theo dõi chất lượng khi vận hành.*

* **Tuần 8: Function Calling / Tool Use**
  * [ ] Thiết kế schema cho các tool Python (tính toán thông số, đọc/ghi file, tra cứu dữ liệu ngoài).
  * [ ] Xử lý lỗi khi mô hình truyền sai tham số (retry, validation).
* **Tuần 9: Agent Loop & MCP (Model Context Protocol)**
  * [ ] *Zoomcamp:* **Module 6 (Agents / Tool Use)**.
  * [ ] Hiểu luồng suy luận đa bước (ReAct / workflow graph) và quản lý bộ nhớ hội thoại.
  * [ ] *Bổ trợ:* Xem Phase 13 (*AI Engineering from Scratch*) để tự xây thử 1 MCP server đơn giản.
* **Tuần 10: Monitoring & Observability**
  * [ ] *Zoomcamp:* **Module 5 (Monitoring)** — ghi log request, latency, chi phí token và phản hồi người dùng.
  * [ ] Dùng dashboard (Grafana hoặc công cụ nhẹ tương đương) để phát hiện câu hỏi khó/trả lời sai.
* **Tuần 11: Guardrails, Chi phí & Độ trễ**
  * [ ] Thêm lớp kiểm tra đầu vào/đầu ra (chống prompt injection, lọc câu trả lời vượt phạm vi).
  * [ ] Áp dụng caching và phân tầng mô hình (model routing) để giảm chi phí API.
  * [ ] **Đầu ra Giai đoạn 3:** Trợ lý AI có khả năng gọi hàm Python xử lý số liệu, có log theo dõi chi phí và độ chính xác.

---

### Giai Đoạn 4: Capstone Project & Đóng Gói Portfolio (Tuần 12 – 16)
*Mục tiêu: Hoàn thiện 1 sản phẩm End-to-End có thể trình diễn trên GitHub và dùng để ứng tuyển vị trí AI / Automation Engineer.*

* **Tuần 12: Chọn đề tài & Thiết kế kiến trúc**
  * [ ] Xác định bài toán thực tế (ưu tiên gắn với tài liệu PDF kỹ thuật, tra cứu tiêu chuẩn hoặc tự động hóa quy trình).
  * [ ] Vẽ sơ đồ luồng dữ liệu: *Ingestion → Retrieval → Tool Calling → Eval → Monitoring*.
* **Tuần 13: Xây dựng MVP (Core Pipeline)**
  * [ ] Hoàn thiện backend (FastAPI/Python), pipeline nạp dữ liệu và luồng trả lời cốt lõi.
  * [ ] Đóng gói bằng Docker Compose để ai cũng có thể chạy lại bằng 1 lệnh.
* **Tuần 14: Evaluation & Edge-case Testing**
  * [ ] Chạy kiểm thử tối thiểu 20–30 câu hỏi thực tế (bao gồm cả câu hỏi bẫy / không có trong tài liệu).
  * [ ] Tối ưu lại chunking, prompt hoặc hybrid search dựa trên kết quả đo lường.
* **Tuần 15: Giao diện & Tài liệu hóa**
  * [ ] Dựng UI tối giản (Streamlit / Gradio / web đơn giản) để dễ demo.
  * [ ] Viết `README.md` chuẩn chỉnh: mô tả vấn đề, kiến trúc, hướng dẫn chạy, **kết quả bảng điểm Eval** và ảnh chụp dashboard.
* **Tuần 16: Tự nghiệm thu theo chuẩn Peer-Review**
  * [ ] Rà soát toàn bộ dự án theo barem chấm chéo của **LLM Zoomcamp** (khả năng tái lập, chất lượng README, RAG/Eval/Monitoring đầy đủ).
  * [ ] Đẩy mã nguồn sạch lên GitHub và tổng kết những bài học lớn nhất.
  * [ ] **Đầu ra cuối khóa:** 1 End-to-End AI Project hoàn chỉnh làm portfolio.

---

## 4. Nguyên Tắc Giữ Đà (Chống "Gãy" Ở Tuần 4–5)

1. **Thay dataset mẫu bằng dữ liệu bạn hiểu rõ:** Trong các bài RAG & Eval của Zoomcamp, ưu tiên dùng file PDF tiêu chuẩn kỹ thuật hoặc ghi chú cá nhân của bạn thay cho dữ liệu FAQ mẫu — bạn nắm rõ đáp án nên sẽ phát hiện AI bịa thông tin rất nhanh.
2. **Tự đặt deadline vào Chủ nhật:** Mỗi tuần chỉ cần chốt gọn 1 gạch đầu dòng thực hành. Tuần nào bận việc thì dời sang tuần sau, tuyệt đối không dồn 2 module vào 1 tuần.
3. **Không học lan man:** Gặp khái niệm khó trong Zoomcamp hay sách *Kỹ thuật AI*, chỉ mở đúng 1–2 bài liên quan trong *AI Engineering from Scratch* đọc trong 15–20 phút rồi quay lại code chính ngay.