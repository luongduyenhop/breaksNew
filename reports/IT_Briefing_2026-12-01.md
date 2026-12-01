📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.vyfz5i406oio)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Dịch chuyển vai trò: Backend Engineer → AI Engineer / AI Application Engineer.**  
  Video "Vector Databases" (Tips Javascript) định vị rõ: bước nhảy từ "viết code CRUD" sang "thiết kế RAG, chunking, embedding, vector search, điều phối agent" là tiêu chuẩn mới. Bình luận `@duythanh1602` (Backend 5 năm) băn khoăn *chuyển sang AI Engineering hay ở lại BE* cho thấy áp lực thị trường thực: "nộp CV thấy toàn AI nhiều".
- **Tự chủ hạ tầng AI (Self-hosted AI Infra) trở thành kỹ năng "đắt giá".**  
  Video "Dùng 1 con VPS nuôi AI Agent..." (Tôi Đi Code Dạo) demo chạy trọn bộ: Hermes Agent 24/7, Coolify deploy, n8n automation, WireGuard VPN trên 1 VPS $8–10/tháng. Xu hướng **local-first, privacy-first** (data không ra khỏi server) được cộng đồng VN đón nhận nóng (bình luận `@giappham3462` nêu rõ: công ty sẽ cần AI local do bảo mật).
- **Tiêu chí tuyển dụng thay đổi: "Product Ownership" > "Coding Syntax".**  
  Tin OpenAI (Google News VN) khẳng định: *biết viết code chưa đủ, cần người "làm chủ sản phẩm"*. Điều này trùng khớp với video "No Code" (Tips Javascript) và bình luận top `@khoihuongtram-z6h`: **AI làm 95–98% task code**, dev còn lại phải hiểu *business, hệ thống end-to-end, làm việc với người*.
- **Cửa ơ Freshers hẹp lại, yêu cầu "Senior-like" từ ngày đầu.**  
  Series React.js Fresher (Hỏi Dân IT) cho thấy bar: TypeScript bắt buộc, Ant Design Pro, JWT/Refresh Token, VNPAY, Google Login – toàn bộ stack thực chiến doanh nghiệp. Không còn chỗ cho "học xong syntax mới học framework".

### Trên thế giới (và ý nghĩa với Việt Nam)
- **Khủng hoảng Junior là "dự đoán được nhất" – Tim Allen (Principal Engineer 18 năm, People or Code Podcast).**  
  Việc cắt giảm vị trí entry-level là hệ quả tất yếu khi AI làm code junior. **Ý nghĩa VN:** Công ty outsourcing / product VN sẽ thu hẹp(headcount) fresher, yêu cầu portfolios có *tác động thực* (open source, side project phức tạp) chứ không chỉ bài tập lớp.
- **Phân cực chính sách AI trong phỏng vấn: 64% cấm, 80% ứng viên vẫn dùng lén (Lemmy/discussion).**  
  Google, McKinsey quay về on-site; Canva, Meta, Shopify *bắt buộc* dùng Copilot/Claude live. **Ý nghĩa VN:** Dev VN phải chuẩn bị 2 chế độ: (1) Thuần tư duy/giấy bút cho vòng algorithm/system design deep-dive; (2) Thành thạo AI-assisted coding cho vòng live coding/take-home – nhưng **phải biết giải thích mọi dòng code AI sinh ra**.
- **Layoff / "Fake Hiring" lan rộng (Ấn Độ – thị trường outsourcing lớn ảnh hưởng VN).**  
  Video "IT Job Market 2026–27" (LEARNING PARTNER): Candidate clear hết round mà *offer on hold*, thậm chí *fake hiring* (mở JD chỉ để thu data/thăm dò). **Ý nghĩa VN:** Ký offer letter mới yên tâm; đa dạng hóa pipeline (product, outsource, remote global); xây "safety net" skill (security, infra, AI) để không bị giam chặt 1 stack.
- **Tuổi 40+ vẫn sống tốt nếu chuyển sang Architect / Lead / Business-facing role.**  
  Video "IT Career After 40" (Technical Suneja) + bình luận `@peeyushpatidar9512`: 3 anh chị 45+ trong gia đình vẫn "aram se job" (làm việc nhàn nhã). **Ý nghĩa VN:** Không sợ tuổi, sợ *nghỉ cập nhật*. Senior VN cần định vị: *Giải quyết vấn đề kinh doanh* chứ không chỉ *viết code nhanh*.

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

| Kỹ năng / Công nghệ | Trạng thái | Vì sao & Nguồn dẫn chứng |
| :--- | :--- | :--- |
| **RAG & Vector Database (pgvector, Qdrant, MongoDB Vector Search, BGE-m3 embedding)** | **Xu hướng thật (Core)** | Video "Vector Databases" (Tips JS) + bình luận `@vantran_devopsinfra` chia sẻ pipeline production: *chunk → embed BGE-m3 → Mongo Vector Search → top-K → LLM (Qwen2.5-3B)*. Đây là xương sống mọi AI Agent hiện nay. |
| **AI Agent Orchestration: n8n, LangGraph, CrewAI, Function Calling** | **Xu hướng thật (Core)** | Video VPS AI Agent (Toi Di Code Dao) demo **n8n thay thế Zapier/Make** trên VPS riêng; Hermes Agent tự code, browse, slide 24/7. Kỹ năng "nối các tool LLM thành workflow tự động" thay vì "prompt đơn lẻ". |
| **Self-hosted Inference & Infra: Ollama, vLLM, Docker, Coolify, Linux/VPS Admin, WireGuard** | **Xu hướng thật (Hỗ trợ mạnh)** | Cùng video VPS: chạy model cục bộ (Qwen3-TTS, Hermes) + deploy 1-click Coolify + VPN riêng. **Bảo mật & Chi phí** là 2 driver – phù hợp bối cảnh VN nhạy cảm chi phí & data sovereignty. |
| **Product Thinking / Business Analysis / System Design (End-to-end)** | **Xu hướng thật (Soft skill cứng)** | Bình luận `@khoihuongtram-z6h` (insight 12): *"AE nên tập trung vào việc hiểu business + hệ thống + kỹ năng làm việc với mọi người"*. OpenAI tuyển dụng: *"Khả năng làm chủ sản phẩm"*. |
| **Python (FastAPI, LangChain, LlamaIndex, PyTorch basics) + TypeScript/React (Fullstack AI App)** | **Xu hướng thật (Stack bắt buộc)** | Mọi demo AI Agent/Voice Clone (Hỏi Dân IT) đều dùng Python backend + TS/React frontend. Video Fresher React (Hỏi Dân IT) khẳng định TS + Ant Design Pro là chuẩn doanh nghiệp. |
| **Network Security / Linux Hardening / Pen-testing basics** | **Xu hướng thật (Niche đắt giá)** | Triển khai VPS production (AI Agent, VPN, DB) *bắt buộc* biết hardening, firewall, SSL, monitoring. Kết hợp background Java/Spring Boot + Security = **DevSecOps / AI Infra Engineer** – hiếm, được trả cao. |
| **"Vibe Coding" mù mờ (chỉ chat prompt, không review code, không hiểu arch)** | **HYPE / Cạm bẫy** | Bình luận `@khoihuongtram-z6h`: *"Mất não ko thể đọc tài liệu quá 100 dòng"*. Dùng AI để *tăng tốc* chứ không phải *thay thế tư duy*. Phỏng vấn bắt giải thích code → fail ngay. |

---

## 3. TƯ DUY & CÁCH ÁP DỤNG
*(Dành cho dev nền **Java/Spring Boot** đang học thêm **Python & Network Security**)*

### Thay đổi tư duy cốt lõi
1.  **Từ "Task Executor" → "Problem Owner"**:  
    Đừng hỏi "Task này làm sao?", hãy hỏi "Vấn đề kinh doanh là gì? Giải pháp tối thiểu gì? Rủi ro bảo mật/performance ở đâu?". (Nguồn: `@khoihuongtram-z6h`, OpenAI hiring criteria).
2.  **Từ "Code Writer" → "AI Orchestrator & Verifier"**:  
    Dùng AI sinh boilerplate, test, doc, migration code Java→Python. **Bạn chịu trách nhiệm correctness, security, latency, cost.** (Nguồn: Video VPS AI Agent, Lemmy interview policy).
3.  **Từ "Monolith Specialist" → "Distributed Systems Thinker"**:  
    Spring Boot monolith → Microservices → **RAG Pipeline (Vector DB + LLM + Orchestrator + Monitoring)**. Hiểu *data flow, failure mode, scaling bottleneck* của hệ thống AI mới. (Nguồn: `@vantran_devopsinfra` pipeline RAG).

### Kế hoạch hành động **tuần này** (7 ngày)
| Ngày | Fokus (2–3h/ngày) | Deliverable cụ thể | Tránh |
| :--- | :--- | :--- | :--- |
| **Thứ 2–3** | **Python + RAG Core** | Viết **FastAPI service**: Nhận file PDF → Chunk (LangChain) → Embed (BGE-m3 via `sentence-transformers`) → Lưu **Qdrant/pgvector** → Truy vấn top-K → Gọi LLM local (Ollama Qwen2.5) trả lời. Test với tài liệu Spring Boot reference. | Copy-paste code tutorial không hiểu chunk size, overlap, retrieval metric. |
| **Thứ 4–5** | **Network Security & Linux Hardening** | Thuê 1 VPS $5 (DigitalOcean/Vultr/Hostinger). Cài **Docker, UFW (chỉ mở 22, 80, 443), Fail2Ban, CrowdSec**. Deploy service Thứ 2/3 lên đó qua **Coolify** (1-click). Cấu hình **WireGuard VPN** truy cập private. Quét lỗ hổng bằng `nmap`, `lynis`. | Dùng mật khẩu yếu, mở port 6333 (Qdrant) ra public, bỏ qua log auth. |
| **Thứ 6** | **n8n Automation & Agent Loop** | Trên VPS đó, cài **n8n (Docker)**. Tạo workflow: *Webhook (GitHub push) → Build Docker image → Deploy Coolify → Health-check → Notify Telegram*. Thử thêm node **HTTP Request gọi RAG API** vừa build → Agent tự total-test. | Chỉ kéo thả UI n8n mà không hiểu JSON data flow giữa các node. |
| **Thứ 7–CN** | **System Design & Portfolio** | Viết **README + Architecture Diagram (Mermaid/Excalidraw)** cho hệ thống trên: *Java Legacy → Python RAG API → Vector DB → n8n CI/CD → VPS Hardened*. Đăng LinkedIn/GitHub, tag #AIEngineering #DevSecOps #VietnamTech. | Ngồi xem video tiếp theo mà không output cái gì có thể show recruiter. |

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

1.  **`@khoihuongtram-z6h`** (Votes: 14, **Insight: 12.0**) – Video *"No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc..."* (Tips Javascript)  
    > **Trích dẫn:** "Vấn đề là ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó, kĩ năng đó hình thành từ nhiều năm đi làm chứ ko phải một sớm 1 chiều... Chuyện AI tự thiết kế, tự chạy test từ performance,security,e2e, uiux,... giờ là chuyên quá dễ dàng rồi, tuy ko đc 100% nhưng nó cũng làm dc 95-98% tùy vào cách ae setup + research. Chuyện lập trình viên ko cần code là chuyện trước mặt rồi, ko phải tương lại nữa, thế nên ae nên tập trung vào việc hiểu bussiness + hệ thống + kĩ năng làm việc với mọi người xung quanh. Với tình trạng mất não ko thể đọc tài liệu quá 100 dòng hiện nay thì thị..."  
    > **Tại sao đọc:** Góc nhìn **thực chiến nhất** về "Post-Coding Era": AI đã làm 95-98% việc *technical execution*; giá trị người là *business context, system thinking, human collaboration*. Cảnh báo "mất não đọc tài liệu > 100 dòng" – đau nhưng thật.
    > **Link:** `https://www.youtube.com/watch?v=gxIKlsOzq70`

2.  **`@duythanh1602`** (Votes: 1, **Insight: 3.5**) – Video *"Vector Databases..."* (Tips Javascript)  
    > **Trích dẫn:** "Đại ca ơi, giờ backend 5 năm kinh nghiệm có nên chuyển hướng sang AI engineering ko hay tập trung ôn tiếp BE vậy, vì em nộp thử CV thì thấy toàn AI nhiều"  
    > **Tại sao đọc:** Tiếng nói của **Senior Backend (5 năm)** đang đau đầu trước *market signal* "toàn AI". Xác nhận xu hướng tuyển dụng VN đã dịch sang AI Engineering ngay cả cho role BE truyền thống.
    > **Link:** `https://www.youtube.com/watch?v=kRXoK02KJow`

3.  **`@vantran_devopsinfra`** (Votes: 9, **Insight: 2.0**) – Video *"Vector Databases..."* (Tips Javascript)  
    > **Trích dẫn:** "Xưa em từng làm dự án sinh viên... tự build 1 con AI để có thể trả lời 1 số chủ đề cụ thể trong 1 file tài liệu lớn... cần 1 giải pháp tối ưu đó là RAG. Trước tiên cắt tài liệu thành các Chunks, dùng 1 model BGE (BGE-m3) để embedding các Chunks tài liệu, rồi đẩy vào Mongo Vector Search, sau đó embedding câu hỏi và truy vấn trong MongoDB Vector Search để lấy top K số Chunks liên quan, và rồi đẩy câu hỏi text kèm top K Chunks text vào LLM (Qwen2.5-3B) để trả lời."  
    > **Tại sao đọc:** **Blueprint production-ready** của RAG: *Chunking strategy → Embedding model (BGE-m3) → Vector DB (Mongo) → Rerank/Top-K → Small LLM (Qwen2.5-3B)*. Có thể copy y hệt cho project tuần này.
    > **Link:** `https://www.youtube.com/watch?v=kRXoK02KJow`

4.  **`@giappham3462`** (Votes: 1, **Insight: 2.0**) – Video *"Vector Databases..."* (Tips Javascript)  
    > **Trích dẫn:** "em có suy nghĩ như này: Giờ các AI aigent nhiều, toàn kéo API, tức là vấn đề bảo mật lộ ra ngoài á. Rồi sẽ có 1 lúc, các công ty sẽ cần những AI local, và code chay. Vì thế em nảy ra 1 ý tưởng, train AI local, theo phong các code của em... hiện tại, trên lý thuyết, em cũng nghĩ đến phương vector databases kết hợp chunking, để nó hiểu code em đang code là gì, để nó gợi ý tiếp theo, hoặc nó gen ra code, mà em mô tả cho nó."  
    > **Tại sao đọc:** Đưa ra **thuyết minh cực mạnh cho Local AI / On-premise AI** – trend bảo mật dữ liệu & source code. Gợi ý use-case: *Codebase-aware Local Copilot* (RAG trên codebase private). Hợp lý cho dev Security.
    > **Link:** `https://www.youtube.com/watch?v=kRXoK02KJow`

5.  **`@AYadav-k8g`** (Votes: 0, **Insight: 2.0**) – Video *"IT Job Market 2026–27..."* (LEARNING PARTNER)  
    > **Trích dẫn:** "Sir, I need your help and honest advice. I'm a B.Tech EEE graduate. Over the past year, I've been learning Java Backend Development, including Core Java, OOPs, Collections, JDBC, Spring Boot, Spring Security, Hibernate, JPA, REST APIs, MySQL, JWT and basic Microservices... But unfortunately, I still haven't been able to get a job. There's been a career gap as well, and now I'm struggling to remember many of the concepts I've learned. I'm honestly confused about whether I should continue giving more time to Java Development or shift back to my core EEE field."  
    > **Tại sao đọc:** **Case study điển hình "Tutorial Hell + Gap + Quên lý thuyết"**. Stack Java/Spring Boot đầy đủ nhưng *không có project thực, không có narrative, gap làm CV die*. Bài học: **Học xong phải build ngay, deploy ngay, viết bài ngay** – đừng để "quên concept".
    > **Link:** `https://www.youtube.com/watch?v=G-o4kbS8XxY`

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

| # | Nguồn | Loại / Vùng | Luận điểm chính & Góc nhìn nổi bật | Lý do chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[VN] "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc..."** (Tips Javascript) | Video (Anonystick) | **AI thay 95-98% coding task** → Dev phải chuyển sang *Business + System + People skills*. Bình luận `@khoihuongtram-z6h` (Insight 12) là "bí kíp" tư duy sống sót. | **Cao nhất insight_score** trong dataset. Tóm gọn toàn bộ chuyển dịch tư duy cần thiết cho dev VN. |
| **2** | **[VN] "Vector Databases - Video này để hiểu sự nâng cấp từ Kỹ sư lập trình đến Kỹ sư AI"** (Tips Javascript) | Video (Anonystick) | Hướng dẫn **chuyển BE → AI Engineer** qua RAG/Vector DB. Bình luận `@vantran_devopsinfra` cho pipeline production (BGE-m3, Mongo Vector, Qwen2.5); `@giappham3462` nêu trend **Local AI for Security**. | **expert_voice_score 1.5** + bình luận kỹ thuật sâu, actionable. Là "sách giáo khoa" transition BE→AI tại VN. |
| **3** | **[Quốc tế] "The Most Predictable Crisis in Tech - Tim Allen"** (People or Code Podcast) | Video (Principal Engineer 18 yrs) | **Junior crisis là tất yếu** do AI. Juniors phải đứng ra bằng *open source contributions chất lượng*, không phải LeetCode. Cloud có thể reverse về on-prem (liên quan VPS/Infra trend). | **expert_voice_score 3.0** – Góc nhìn *architecture level* từ người xây career ladder. Dự báo macro ảnh hưởng hiring VN. |
| **4** | **[Quốc tế] "How to Get a Junior Developer Job (From an Engineering Manager)"** (Bugs And Metal) | Video (Eng Manager, 60+ engineers) | Quản lý tuyển dụng thấy: **Portfolio > Degree > Bootcamp**. Cần *show impact* (open source, side project giải quyết vấn đề thật). Gap year giải thích được nếu có project liên tục. | **expert_voice_score 6.0** – Góc nhìn *người ký offer*. Áp dụng trực tiếp cho fresher/junior VN. |
| **5** | **[VN] "Dùng 1 con VPS nuôi AI Agent, VPN, n8n và vài chục app giá siêu rẻ"** (Tôi Đi Code Dạo) | Video (Hiệp Nguyễn) | **Infra thực chiến**: 1 VPS $8 chạy Hermes Agent 24/7, Coolify, n8n, WireGuard, Local LLM. Demo *vibe coding* thực tế (code, browse, slide). | **Relevance 59** + **Tính ứng dụng ngay lập tức**. Bài lab tuần này (Mục 3) dựa trên video này. |
| **6** | **[VN] "OpenAI tiết lộ tiêu chí tuyển dụng trong kỷ nguyên AI..."** (Google News VN / GenK) | Article | **Biết code không đủ** → Cần **Product Ownership** (hiểu user, trade-off, end-to-end delivery). | Tin chính thống, xác nhận trend "Product Engineer" mà OpenAI – đỉnh cao AI – đang tuyển. |

> **English reference (Tim Allen - People or Code):** "Why cutting junior roles now is the most predictable crisis in tech... Juniors can stand out from the AI slop with thoughtful open source contributions."  
> **English reference (Engineering Manager - Bugs And Metal):** "I've managed over 60 engineers and interviewed and hired many more... what actually gets you hired: university, internships, graduate schemes, coding bootcamps, portfolios and open source."  
> **English reference (OpenAI Hiring Criteria):** "Knowing how to code is not enough; the company needs people with the ability to own the product."