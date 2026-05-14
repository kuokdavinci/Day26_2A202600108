# BÁO CÁO THỰC HÀNH DAY 26 - TRACK 03: MULTI-AGENT SYSTEMS & A2A PROTOCOL

**Tên:** Lê Trung Anh Quốc 
**MSSV:** 2A202600108 

---

## 1. MỤC TIÊU VÀ TỔNG QUAN HỆ THỐNG

Bài lab hướng dẫn quy trình phát triển và nâng cấp kiến trúc từ các lời gọi LLM đơn giản đến một hệ sinh thái đa tác tử phân tán hoàn chỉnh sử dụng giao thức A2A (Agent-to-Agent).

### Các mô hình kiến trúc được kiểm chứng:
1. **Stage 1 (Direct LLM):** Gọi trực tiếp LLM không có công cụ hay bộ nhớ.
2. **Stage 2 (RAG & Tools):** Cung cấp cơ sở tri thức (Knowledge Base) và các hàm công cụ cụ thể (Function Calling).
3. **Stage 3 (Single Agent ReAct):** Đóng gói LLM thành một tác tử tự trị (Autonomous Agent) hoạt động theo chu trình `Think → Act → Observe`.
4. **Stage 4 (Multi-Agent In-Process):** Tách biệt các vùng miền chuyên môn (Pháp lý, Thuế, Tuân thủ, Quyền riêng tư) thành các sub-agent chạy đồng thời trong cùng một tiến trình (Shared memory).
5. **Stage 5 (Distributed A2A System):** Triển khai phân tán các tác tử thành các microservices độc lập giao tiếp qua HTTP/JSON-RPC với cơ chế tự động khám phá dịch vụ (Service Discovery).

---

## 2. KẾT QUẢ THỰC THI & NGHIỆM THU CHI TIẾT

### Stage 1: Direct LLM Calling
- **Vấn đề giải quyết:** Trả lời các câu hỏi pháp lý doanh nghiệp cơ bản.
- **Tùy chỉnh & Khắc phục:** Đã điều chỉnh `temperature=0.3` để tăng tính logic và thiết lập `max_tokens=200` nhằm tối ưu hóa chi phí, giải quyết triệt để lỗi `402 Payment Required` do giới hạn credit trên OpenRouter.
- **Kết quả nghiệm thu:** LLM đưa ra các cảnh báo chung về rủi ro sa thải và hợp đồng nhưng thiếu trích dẫn điều khoản luật cụ thể.

### Stage 2: LLM + RAG & Tools
- **Bổ sung tri thức:** Thêm mục kiến thức `labor_law` (Luật Lao động Việt Nam 2019) vào hệ thống tri thức pháp lý.
- **Tạo Tool mới:** Xây dựng `@tool check_statute_of_limitations` để tính toán thời hiệu khởi kiện cho các vụ án hợp đồng, bồi thường thiệt hại ngoài hợp đồng (tort) và tài sản.
- **Cải tiến RAG:** Tối ưu hóa hàm khớp từ khóa (keyword matching) hỗ trợ xử lý mượt mà cả từ khóa cụm từ tiếng Việt và tiếng Anh.
- **Kết quả nghiệm thu:** LLM gọi chính xác công cụ tính thời hiệu và trích dẫn chuẩn xác các quy định pháp lý từ Knowledge Base.

### Stage 3: Single Agent ReAct Pattern
- **Tích hợp mới:** Bổ sung công cụ tra cứu án lệ `@tool search_case_law` (cung cấp các án lệ nổi tiếng như *Hadley v. Baxendale*, *Donoghue v. Stevenson*).
- **Cơ chế hoạt động:** Kích hoạt chế độ `debug=True` để giám sát chu trình suy luận. LLM tự động chia nhỏ câu hỏi phức tạp, gọi tool tra cứu án lệ, tính toán mức phạt và tổng hợp kết quả.
- **Kết quả nghiệm thu:** Câu trả lời thể hiện tư duy đa bước rõ ràng, giải quyết triệt để các góc khuất pháp lý.

### Stage 4: Multi-Agent In-Process
- **Mở rộng Sub-agent:** Tạo mới tác tử chuyên gia `privacy_agent` xử lý chuyên sâu về quy định GDPR và quyền riêng tư dữ liệu.
- **Định tuyến thông minh (Conditional Routing):** Tinh chỉnh hàm routing chỉ điều phối tác vụ tới các chuyên gia (Thuế, Tuân thủ, Privacy) khi phát hiện từ khóa trong câu hỏi.
- **Đồng bộ hóa & Trực quan hóa:** Các chuyên gia thực thi song song qua LangGraph Send API. Đã kết xuất đồ thị hoạt động thành công ra file ảnh `stage_4_graph.png`.

### Stage 5: Distributed A2A System
- **Triển khai Microservices:** Hệ thống khởi chạy 5 dịch vụ độc lập:
  - `Registry Service` (Port 10000)
  - `Customer Agent` (Port 10100)
  - `Law Agent` (Port 10101)
  - `Tax Agent` (Port 10102)
  - `Compliance Agent` (Port 10103)
- **Traceability:** Quan sát dòng chảy log qua mã `trace_id` đồng nhất, chứng minh các tác tử truyền thông điệp và ngữ cảnh (context) một cách chính xác trong mạng lưới phân tán.
- **Thử nghiệm chịu lỗi (Fault Tolerance):** Khi thực hiện ngắt kết nối (kill process) dịch vụ `Tax Agent`, `Law Agent` bắt thành công ngoại lệ `ConnectError`, không làm sập hệ thống và tiếp tục hoàn tất quy trình với các tác tử còn hoạt động.

---

## 3. CÁC PHÁT HIỆN & BÀI HỌC KINH NGHIỆM (TROUBLESHOOTING)

Trong quá trình triển khai, tôi đã phát hiện và xử lý thành công các điểm nghẽn kỹ thuật sau:

1. **Quản lý Token & Ngân sách OpenRouter (Lỗi 402):**
   - *Nguyên nhân:* Khi sử dụng các model cao cấp (như Claude 3.5 Sonnet) mà không khai báo `max_tokens`, hệ thống mặc định yêu cầu cấp phát bộ đệm token cực lớn (64,000 tokens), dẫn đến việc OpenRouter từ chối phục vụ nếu tài khoản người dùng không đủ số dư.
   - *Giải pháp:* Giới hạn chặt chẽ `max_tokens=200` tại `common/llm.py`, đảm bảo mọi request đều nằm trong khả năng thanh toán hiện tại mà vẫn đảm bảo độ chi tiết của câu trả lời.

2. **Xung đột Môi trường Thực thi Shell Script:**
   - *Nguyên nhân:* Tập lệnh khởi động gốc `./start_all.sh` sử dụng lệnh `python -m ...` gọi trực tiếp Python của hệ điều hành, dẫn đến lỗi `ModuleNotFoundError: No module named 'uvicorn'` do các thư viện được cài đặt trong môi trường ảo `.venv`.
   - *Giải pháp:* Chỉnh sửa toàn bộ các lệnh trong `start_all.sh` thành `.venv/bin/python -m ...`. Điều này đảm bảo tính đóng gói (encapsulation) tuyệt đối, giúp bất kỳ ai khởi chạy tập lệnh cũng không gặp lỗi môi trường.

3. **Cơ chế Chịu lỗi của Hệ thống Phân tán:**
   - *Phát hiện:* Việc sử dụng giao thức A2A với cơ chế Service Registry tách bạch việc gọi hàm trực tiếp thành các bản tin mạng (Network Messaging). Nhờ đó, khi một node thất bại, bộ điều phối có thể linh hoạt chuyển hướng hoặc bỏ qua mà không làm gián đoạn trải nghiệm người dùng cuối.

---

## 4. SO SÁNH KIẾN TRÚC: IN-PROCESS VS. DISTRIBUTED A2A

| Tiêu chí | Stage 4 (In-Process Multi-Agent) | Stage 5 (Distributed A2A System) |
| :--- | :--- | :--- |
| **Mô hình bộ nhớ** | Bộ nhớ chia sẻ (Shared memory / Dict) | Phân tán (Truyền thông điệp JSON-RPC) |
| **Giao thức kết nối** | Lời gọi hàm trực tiếp trong bộ nhớ | Mạng HTTP / REST / Webhooks |
| **Khả năng mở rộng** | Giới hạn trong tài nguyên của 1 máy chủ | Mở rộng ngang (Horizontal scaling) dễ dàng |
| **Độ phức tạp triển khai**| Thấp (Chạy 1 lệnh Python duy nhất) | Cao (Yêu cầu quản lý Port, Registry, Service Discovery) |
| **Khả năng chịu lỗi** | Thấp (1 Agent lỗi có thể sập cả process) | Cao (Cách ly lỗi ở mức Process/Container) |

---

## 5. KẾT LUẬN & KHUYẾN NGHỊ

Hệ thống đã chứng minh được tính ưu việt của kiến trúc **Distributed Multi-Agent** trong việc xử lý các bài toán nghiệp vụ phức tạp liên ngành (Pháp lý - Thuế - Kế toán - Bảo mật). Toàn bộ các mục tiêu đề ra trong bài Lab đã được giải quyết một cách xuất sắc.

**Khuyến nghị cho các bước phát triển tiếp theo:**
- Tích hợp thêm các giao thức bảo mật (mã hóa thông điệp A2A) giữa các tác tử.
- Xây dựng cơ chế hàng đợi (Message Queue như RabbitMQ/Kafka) thay thế cho HTTP đồng bộ nhằm tăng cường khả năng chịu tải đỉnh điểm.
