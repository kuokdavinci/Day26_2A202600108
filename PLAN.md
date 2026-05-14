# PLAN — Hoàn thành codelab “Multi‑Agent với A2A Protocol”

Tài liệu này là checklist chi tiết để bạn hoàn thành toàn bộ nội dung trong `README.md` và `CODELAB.md` (2 giờ).  
Mục tiêu: chạy được các stage 1→5, làm đầy đủ bài tập, hiểu luồng A2A + Registry + LangGraph.

---

## 0) Chuẩn bị (5–10 phút)

### 0.1 Kiểm tra môi trường
- [ ] Python `3.11+`
- [ ] `uv` đã cài
- [ ] Có API key OpenRouter

### 0.2 Cài dependencies và cấu hình env
- [ ] Cài dependencies:
  - `uv sync`
- [ ] Tạo file môi trường:
  - `cp .env.example .env`
- [ ] Mở `.env` và điền:
  - `OPENROUTER_API_KEY=...`
  - (Tuỳ chọn) `OPENROUTER_MODEL=...`
  - (Tuỳ chọn) `REGISTRY_URL=http://localhost:10000`

### 0.3 Sanity check cấu trúc dự án (đọc nhanh)
- [ ] Đọc `README.md` để nắm kiến trúc và luồng request
- [ ] Xem các thư mục chính:
  - `common/` (llm + registry_client + a2a_client)
  - `stages/` (stage 1–4 demo)
  - `registry/`, `customer_agent/`, `law_agent/`, `tax_agent/`, `compliance_agent/` (Stage 5 services)
  - `start_all.sh` (chạy Stage 5)
  - `test_client.py` (E2E client)

---

## 1) Stage 1 — Direct LLM Calling (≈20 phút)

### 1.1 Chạy demo
- [ ] Chạy:
  - `uv run python stages/stage_1_direct_llm/main.py`
- [ ] Xác nhận thấy output trả lời từ LLM.

### 1.2 Đọc và trả lời câu hỏi (tự ghi chú)
- [ ] Mở `common/llm.py` và tìm `get_llm()`:
  - LLM được khởi tạo như thế nào?
- [ ] Mở `stages/stage_1_direct_llm/main.py`:
  - Message gửi đi có cấu trúc gì?
  - Tại sao dùng `SystemMessage` + `HumanMessage`?

### 1.3 Bài tập 1.1 — Thay đổi câu hỏi
- [ ] Trong `stages/stage_1_direct_llm/main.py`:
  - đổi biến `QUESTION` sang 1 câu hỏi pháp lý khác
- [ ] Chạy lại và so sánh kết quả.

### 1.4 Bài tập 1.2 — Thêm temperature control
- [ ] Trong `common/llm.py`:
  - thêm `temperature=0.3` vào phần tạo LLM (theo hướng dẫn trong `CODELAB.md`)
- [ ] Chạy lại Stage 1 và kiểm tra output “ổn định hơn” khi chạy nhiều lần.

---

## 2) Stage 2 — LLM + RAG & Tools (≈30 phút)

### 2.1 Chạy demo
- [ ] Chạy:
  - `uv run python stages/stage_2_rag_tools/main.py`

### 2.2 Phân tích code (tự ghi chú)
- [ ] Mở `stages/stage_2_rag_tools/main.py` và tìm:
  - `@tool` được dùng ở đâu?
  - `LEGAL_KNOWLEDGE` có cấu trúc gì?
  - `.bind_tools()` được gọi như thế nào?

### 2.3 Bài tập 2.1 — Thêm knowledge base entry (luật lao động)
- [ ] Trong `stages/stage_2_rag_tools/main.py`:
  - thêm 1 entry mới vào `LEGAL_KNOWLEDGE` theo snippet trong `CODELAB.md`
- [ ] Chạy lại Stage 2 và hỏi về “sa thải / hợp đồng lao động” để kiểm tra retrieval.

### 2.4 Bài tập 2.2 — Tạo tool mới `check_statute_of_limitations`
- [ ] Trong `stages/stage_2_rag_tools/main.py`:
  - tạo function `@tool def check_statute_of_limitations(case_type: str) -> str: ...`
  - thêm tool này vào danh sách tools
- [ ] Test nhanh:
  - hỏi 1 câu có ý “thời hiệu khởi kiện” hoặc gọi theo cách mà script đang trigger tools.

---

## 3) Stage 3 — Single Agent với ReAct (≈25 phút)

### 3.1 Chạy demo
- [ ] Chạy:
  - `uv run python stages/stage_3_single_agent/main.py`
- [ ] Quan sát agent tự chọn tool và tự loop Think → Act → Observe.

### 3.2 Đọc code và so sánh với Stage 2
- [ ] Mở `stages/stage_3_single_agent/main.py`:
  - tìm `create_react_agent()`
  - xem `agent_executor.invoke()` (vì sao “gọi 1 lần” là xong)

### 3.3 Bài tập 3.1 — Tool tra cứu án lệ `search_case_law`
- [ ] Thêm `@tool def search_case_law(keywords: str) -> str: ...` (theo snippet)
- [ ] Add vào tools list
- [ ] Test:
  - hỏi về “breach of contract” / “negligence” để tool trả về case phù hợp

### 3.4 Bài tập 3.2 — Debug agent reasoning
- [ ] Thêm `verbose=True` vào `create_react_agent(...)`
- [ ] Chạy lại Stage 3 và quan sát log reasoning chi tiết.

---

## 4) Stage 4 — Multi‑Agent In‑Process (≈30 phút)

> Lưu ý: Trong `CODELAB.md` đang ghi đường dẫn `stages/stage_4_milti_agent/main.py` (có thể là typo “milti”).  
> Nếu chạy lỗi “file not found”, hãy:
> - [ ] `ls stages/` để xác định đúng tên thư mục Stage 4
> - [ ] dùng đúng path thực tế để chạy

### 4.1 Chạy demo Stage 4
- [ ] Chạy (theo `CODELAB.md`):
  - `uv run python stages/stage_4_milti_agent/main.py`
- [ ] Nếu lỗi path, sửa lại theo tên thư mục thật trong `stages/`.

### 4.2 Phân tích kiến trúc StateGraph
- [ ] Mở file `main.py` của Stage 4 và tìm:
  - `class State(TypedDict)` (shared state)
  - các agent functions: `law_agent`, `tax_agent`, `compliance_agent`
  - `Send()` (dispatch parallel)
  - `graph.add_node()`, `graph.add_edge()` (định nghĩa graph)

### 4.3 Bước vẽ graph
- [ ] Thêm đoạn vẽ graph (như hướng dẫn) vào cuối file Stage 4:
  - `graph.get_graph().draw_mermaid_png()`
- [ ] Chạy lại để xem output graph (nếu môi trường hỗ trợ hiển thị).

### 4.4 Bài tập 4.1 — Thêm `privacy_agent`
- [ ] Tạo function `privacy_agent(state: State) -> dict` theo snippet trong `CODELAB.md`
- [ ] Cập nhật `State` để có field mới (ví dụ `privacy_analysis`)
- [ ] `graph.add_node("privacy_agent", privacy_agent)`
- [ ] Kết nối để kết quả được gộp ở `aggregate_results`
- [ ] Chạy lại và test với câu hỏi có yếu tố “privacy/GDPR/dữ liệu”.

### 4.5 Bài tập 4.2 — Conditional routing
- [ ] Sửa `check_routing(state: State) -> list[Send]` theo snippet:
  - chỉ gửi `privacy_agent` khi có keyword `data/privacy/gdpr/dữ liệu`
- [ ] Test 2 case:
  - câu hỏi không có keyword privacy → không gọi `privacy_agent`
  - câu hỏi có keyword privacy → có gọi `privacy_agent`

---

## 5) Stage 5 — Distributed A2A System (≈15 phút)

### 5.1 Chạy toàn bộ hệ thống
- [ ] Chạy:
  - `./start_all.sh`
- [ ] Chờ ~10 giây để services lên hết.

### 5.2 Test E2E
- [ ] Trong terminal khác:
  - `uv run python test_client.py`
- [ ] Xác nhận client nhận được câu trả lời tổng hợp từ hệ thống.

### 5.3 Quan sát logs 5 service
- [ ] Mở 5 tabs và theo dõi (tuỳ cách `start_all.sh` chạy, bạn có thể tail logs hoặc chạy từng service riêng):
  - Registry `:10000`
  - Customer Agent `:10100`
  - Law Agent `:10101`
  - Tax Agent `:10102`
  - Compliance Agent `:10103`

### 5.4 Bài tập 5.1 — Trace request flow
- [ ] Tìm `trace_id` trong logs
- [ ] Theo dõi trace đi qua các agent theo thứ tự
- [ ] Vẽ sequence diagram (tự vẽ vào note hoặc thêm vào file ghi chú riêng).

### 5.5 Bài tập 5.2 — Test dynamic discovery (mô phỏng agent chết)
- [ ] Dừng Tax Agent (Ctrl+C ở process tương ứng)
- [ ] Chạy lại:
  - `uv run python test_client.py`
- [ ] Ghi nhận:
  - hệ thống báo lỗi gì?
  - phần tổng hợp có degrade thế nào khi thiếu tax?

### 5.6 Bài tập 5.3 — Modify agent behavior
- [ ] Sửa `tax_agent/graph.py`:
  - thay system prompt để agent trả lời ngắn gọn hơn
- [ ] Restart Tax Agent
- [ ] Chạy lại `uv run python test_client.py` để xác nhận hành vi mới.

---

## 6) Tổng kết & mở rộng (≈10 phút)

### 6.1 Tự trả lời câu hỏi ôn tập (ghi note)
- [ ] Khi nào dùng single agent thay vì multi-agent?
- [ ] Ưu điểm A2A so với REST/gRPC “thông thường”?
- [ ] Prevent infinite delegation loops làm sao?
- [ ] Vì sao cần Registry? hardcode URL có vấn đề gì?

### 6.2 Challenge (tự học — chọn 1–2 mục)
- [ ] Memory / conversation history
- [ ] Authentication cho A2A endpoints
- [ ] Retry logic + exponential backoff khi agent fail
- [ ] Monitoring/observability (LangSmith/Prometheus)

---

## 7) Checklist nộp bài / tự đánh giá (kết thúc)
- [ ] Chạy được Stage 1, 2, 3, 4 scripts
- [ ] Hoàn thành bài tập 1.1, 1.2
- [ ] Hoàn thành bài tập 2.1, 2.2
- [ ] Hoàn thành bài tập 3.1, 3.2
- [ ] Hoàn thành bài tập 4.1, 4.2
- [ ] Chạy được Stage 5 (`./start_all.sh` + `test_client.py`)
- [ ] Có ghi chú: trace_id flow + sequence diagram
- [ ] Giải thích được dynamic discovery và parallel delegation

