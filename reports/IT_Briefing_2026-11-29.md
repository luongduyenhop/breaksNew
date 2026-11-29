📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.5obs6ii63tbe)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Dịch chuyển từ "Viết code/Chia task" sang "Hiểu Business + Kiến trúc hệ thống + Điều phối AI"**: Đây là tín hiệu mạnh nhất từ cộng đồng VN. Bình luận có `insight_score` cao nhất (12.0) khẳng định: AI đã làm được 95-98% việc thiết kế, test (performance, security, e2e, UI/UX), viết code. Lập trình viên không còn là người "gõ code" mà phải là người **hiểu nghiệp vụ'end-to-end', nắm kiến trúc toàn hệ thống và có kỹ năng làm việc với con người (soft skills)**. Việc "mài kỹ thuật thuần túy" không còn đủ.  
  > *Nguồn: Video "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc..." (Tips Javascript) – Bình luận @khoihuongtram-z6h (insight 12.0).*

- **Kỹ năng "Vận hành AI tại chỗ (Self-hosted AI Ops)" đang thành trend thực tế**: Không chỉ gọi API, dev VN đang quan tâm dựng hạ tầng riêng: VPS rẻ ($8-10/tháng) chạy Coolify (deploy 1-click), n8n (automation), AI Agent 24/7 (Hermes), VPN riêng (WireGuard). Đây là kỹ năng **DevOps/Platform Engineering nhẹ** kết hợp **AI Engineering** – rất ăn điểm cho CV.  
  > *Nguồn: Video "Dùng 1 con VPS nuôi AI Agent, VPN, n8n..." (Tôi Đi Code Dạo).*

- **Chuyển型 AI Engineer: Yêu cầu thực tế là RAG + Vector DB + Local LLM**: Các dev 5 năm kinh nghiệmBackend đang băn khoăn có nên chuyển sang AI Engineer. Câu trả lời từ cộng đồng: **Có, nhưng phải làm được RAG production** (Chunking, Embedding BGE-m3, Vector Search Mongo/PGVector, Rerank, Local LLM Qwen/Llama). Không chỉ "học prompt".  
  > *Nguồn: Video "Vector Databases..." (Tips Javascript) – Bình luận @duythanh1602 (insight 3.5), @vantran_devopsinfra (insight 2.0), @giappham3462 (insight 2.0).*

- **Thị trường lương & tuyển dụng: Dữ liệu thực tế 2025-2026**: Median salary Junior ~15-20tr, Mid ~30-45tr, Senior ~55-80tr/tháng (ITviec). 84% dev dùng AI, nhưng 66% bực mình vì AI "gần đúng mà sai". **Kỹ năng "Review/Sửa code AI" (Validation) quan trọng hơn "Viết prompt"**.  
  > *Nguồn: Video "Một ngày của lập trình viên" (Soi Kỹ) – Trích dữ liệu StackOverflow Survey 2025 & ITviec Salary Report.*

- **Sa thải lan rộng từ tập đoàn lớn (SAP/EU) tác động tâm lý VN**: Tin SAP có thể sa thải 10.000 người (VnExpress) làm dấy lên lo ngại "Job security" – tuy thị trường VN chưa bị tác động trực tiếp, nhưng **xu hướng "giảm headcount, tăng năng suất/người qua AI" đã về đến**.  
  > *Nguồn: Bài báo "Hãng phần mềm lớn nhất châu Âu có thể sa thải 10.000 người" (Google News VN).*

### Trên thế giới (và ý nghĩa với Việt Nam)
- **AI không sa thải Junior – AI ngưng TUYỂN Junior**: Nghiên cứu 5.414 firms cho thấy áp dụng AI coding assistant **cắt giảm 29% tuyển dụng kỹ thuật (chủ yếu Junior)**. Người thất nghiệp ở ngành chịu tác động AI mất thời gian lâu hơn để tìm việc lại.  
  > **Ý nghĩa VN:** Fresher/Junior VN cạnh tranh cực khốc. Phải chứng minh năng lực **"Senior-level output nhờ AI"** (kiến trúc, review, business logic) ngay từ CV/phỏng vấn.  
  > *Nguồn: Video "AI Isn't Firing Juniors. It's Not Hiring Them" (tab tested).*
  > *English reference: "a new study of 5,414 firms where adopting an AI coding assistant cut technical hiring by 29% (mostly junior roles)... unemployed workers in AI-exposed jobs take longer to get hired."*

- **Giá trị Senior/Expert không giảm – điều kiện là "Cập nhật liên tục"**: Podcast "IT Career After 40" (Technical Suneja) và "Career Advice for Senior Engineers" (Sid The IT Guy – *expert_voice_score 6.0*) khẳng định: 40+ vẫn làm tốt nếu có **chuyên sâu miền (domain), kiến trúc, quản trị stakeholder**. Tech lead cũ khuyên: *"Thời này qua thôi, bám trụ đi, lương ngành IT vẫn cao, nhưng phải update bản thân nhiều hơn"*.  
  > **Ý nghĩa VN:** Không bao giờ quá muộn để chuyên sâu (Security, AI, Domain). Đừng hoang mang layoff, hãy đầu tư "vùng vững chắc" của mình.  
  > *Nguồn: Video "IT Career After 40..." & "Career Advice for Senior Engineers" & Bình luận @iuNgocDuong (insight 1.0).*

- **An ninh mạng: Chuỗi sự cố thực tế (CVE, Phishing, Supply Chain) làm tăng nhu cầu Security Engineer**: Drupal RCE (CVE-2026-136716), Phishing GoodGuys (mạo danh Google/Okta), Infostealer qua Chrome Extension, 1Password breach, Mitel/Juniper KEV. **Kỹ năng: Vulnerability Management, Secure Code Review, Incident Response, Hardening, Zero Trust/VPN** đang "đắt" bất ngờ.  
  > **Ý nghĩa VN:** Dev Java/Spring Boot biết Network Security là "hàng hiếm". Công ty Outsource/Product VN đều cần người build secure-by-default.  
  > *Nguồn: Video "Drupal Site Takeover Exploited..." (The Kernel Panic Brief) – `is_major_incident=true, severity=9.0`.*

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

### Kỹ năng cần học (Có nguồn dẫn chứng)

| Kỹ năng | Vì sao quan trọng | Nguồn/Bình luận chứng thực |
| :--- | :--- | :--- |
| **Thiết kế & Triển khai RAG Production** (Chunking strategy, Embedding BGE-m3, Vector DB: PGVector/Mongo/Weaviate, Reranker, Evaluation) | Chuyển từ Dev -> AI Engineer bắt buộc có skill này; 기업 cần giải pháp AI nội bộ (data privacy). | @vantran_devopsinfra (insight 2.0): quy trình RAG sinh viên; @giappham3462 (insight 2.0): Local AI agent + Vector DB cho codebase. |
| **AI Agent Orchestration & Infra tự quản (Self-hosted)** (Docker/Coolify, VPS Linux, n8n, WireGuard VPN, Ollama/OpenWebUI/Hermes) | Giảm chi phí API, bảo mật data, thể hiện tư duy "Platform/DevOps" – rất吃香 cho vị trí Senior/Tech Lead. | Video "Dùng 1 con VPS nuôi AI Agent..." (Tôi Đi Code Dạo); @giappham3462 lo ngại bảo mật API kéo ra ngoài. |
| **System Design & Business Domain Modeling** | AI làm code/task; Dev phải định nghĩa *cái gì* cần làm, *tại sao*, *tương tác thế nào* với hệ thống lớn. | @khoihuongtram-z6h (insight 12.0): "tập trung vào việc hiểu business + hệ thống + kỹ năng làm việc với mọi người". |
| **Secure Coding & Vulnerability Management (Java/Spring Boot focus)** | Chuỗi CVE/KEV thực tế (Drupal, Mitel, Juniper, Chrome Ext). Dev biết vá lỗi, review code an toàn, config WAF/Filter là "vàng". | Video "Drupal Site Takeover..." (Kernel Panic Brief – Major Incident); Persona Java/Spring Boot. |
| **Vibe Coding / AI-Assisted Dev Workflow** (Cursor/Claude Code/GitHub Copilot + Git discipline, Context management, Prompt engineering for architecture) | 84% dev dùng AI; 66% phiền "gần đúng". Ai kiểm soát được AI (review, refactor, test) thì nhanh gấp 3-5 lần. | Video series "Hỏi Dân IT" (Claude Code, Vibe Coding); Soi Kỹ (StackOverflow 2025 data). |
| **Soft Skills: Stakeholder Communication, Technical Writing, Mentoring** | Vai trò dev chuyển sang "Technical Leader/Translator" giữa Business & AI. | @khoihuongtram-z6h (insight 12.0): "kỹ năng làm việc với mọi người xung quanh"; Sid The IT Guy (Expert 6.0). |

### Công nghệ cần học (Phân biệt Xu hướng thật vs Hype)

| Công nghệ | Đánh giá | Lý do |
| :--- | :--- | :--- |
| **Vector Databases (PGVector, Weaviate, Qdrant, Mongo Atlas Vector Search)** | **XU HƯỚNG THẬT** | Core của RAG/AI Agent. Mọi bài toán AI nội bộ đều cần. |
| **Local LLMs (Qwen2.5/3, Llama 3.1/3.2, BGE-m3 embedding)** | **XU HƯỚNG THẬT** | Yêu cầu data sovereignty, cost control. @giappham3462, @vantran_devopsinfra đều dùng. |
| **n8n / Windmill / Temporal (Workflow Orchestration)** | **XU HƯỚNG THẬT** | Thay Zapier/Make, self-host, code-first. Dùng cho AI Agent automation. Video Tôi Đi Code Dạo demo rõ. |
| **Coolify / Portainer / Dokploy (Self-hosted PaaS)** | **XU HƯỚNG THẬT** | Kỹ năng "Deploy 1-click trên VPS riêng" giúp dev tự chủ infra, giảm phụ thuộc DevOps team. |
| **Rust/Go cho High-perf AI Infra** | **XU HƯỚNG THẬT (Niche)** | Cần cho hạ tầng inference, embedding service. Nếu chỉ làm App level thì Python/TS đủ. |
| **LangChain / LlamaIndex (Framework heavy)** | **CẨN TRỌNG / HYPE GIẢM** | Nhiều dev than phiền phức tạp, debug khó. Xu hướng chuyển sang **code thô (raw Python/TS) + Lightweight lib (instructor, pydantic-ai)** hoặc **Graph-based (LangGraph)**. |
| **No-code/Low-code AI Builder (Dify, Flowise, Coze)** | **HYPE / CHO POC** | Nhanh cho demo, nhưng khó customize, debug, scale production. Dev senior ít khi dùng làm main stack. |

---

## 3. TƯ DUY & CÁCH ÁP DỤNG (CHO DEV JAVA/SPRING BOOT ĐANG HỌC PYTHON + NETWORK SECURITY)

### Thay đổi tư duy cốt lõi
1.  **Từ "Task Executor" → "System Owner"**: Đừng hỏi "Ticket này code gì?". Hãy hỏi: "Feature này giải quyết vấn đề business gì? Tác động lên module nào? Rủi ro bảo mật ở đâu? Làm sao test tự động?".
2.  **AI là "Junior Dev siêu nhanh nhưng hay ảo觉"**: Bạn là **Senior Reviewer/Architect**. Viết prompt như viết spec chi tiết (Context, Constraint, Expected Output, Test cases). Luôn verify output.
3.  **Security không phải "feature thêm sau" – là "Default"**: Mỗi dòng code Spring Boot/Python đều tự hỏi: "Input validation?", "SQLi/Path Traversal?", "AuthZ/AuthN đúng?", "Log đủ cho audit?". CVE-2026-136716 (Drupal) là bài học: Deserialization/RCE xuất hiện ở chỗ ít ngờ nhất.
4.  **Portfolio > Certificate**: Một project **Spring Boot + Python (AI/RAG) + Deploy tự động (Coolify/VPS) + VPN/WireGuard + Có test bảo mật (OWASP ZAP/SAST)** nói lên уровень bạn hơn 10 chứng chỉ.

### Kế hoạch hành động TUẦN NÀY (Cụ thể, có thể làm ngay)

| Thứ | Hành động cụ thể | Mục tiêu học tập | Output dự kiến |
| :--- | :--- | :--- | :--- |
| **Thứ 2-3** | **Xây dựng Mini RAG System**: Spring Boot API (Document Upload, Query) → Python Service (FastAPI) xử lý Chunking, Embedding (BGE-m3), Lưu PGVector, Retrieval + Rerank → Trả lời bằng Local LLM (Qwen2.5 7B qua Ollama). | Kết hợp Java (Enterprise) + Python (AI) + Vector DB. Hiểu luồng data end-to-end. | Repo GitHub: `spring-rag-demo`. README mô tả kiến trúc, chunking strategy, eval metric (recall@k). |
| **Thứ 4** | **Triển khai lên VPS (DigitalOcean/Hetzner/Hostinger)**: Cài Docker, Coolify. Deploy 2 service + PGVector + Ollama. Cấu hình Domain + SSL (Let's Encrypt). Cài **WireGuard VPN** (wg-easy) để truy cập internal service an toàn. | Thực hành Self-hosted AI Ops + Network Security (VPN, Firewall UFW, Fail2Ban). | VPS chạy ổn định 24/7. Truy cập API chỉ qua VPN. Ghi chép lại các lệnh hardening. |
| **Thứ 5** | **Tự động hóa bằng n8n (self-host trên cùng VPS)**: Workflow: **Cron hàng ngày** → Pull CVE feed (NVD API) → Lọc CVE liên quan Spring Boot / Python libs / Docker base image → Gửi alert Telegram/Slack kèm link fix/upgrade. | Học Workflow Automation + Threat Intelligence tự động. Kỹ năng "Security Engineer thực chiến". | n8n workflow export (JSON). Demo chạy thử. |
| **Thứ 6** | **Vibe Coding với Cursor/Claude Code**: Viết một feature mới cho project Thứ 2 (ví dụ: "Thêm xác thực JWT + Rate Limiting + Audit Log cho Spring Boot"). Yêu cầu AI sinh code + Unit Test + Integration Test (Testcontainers). Review chặt: Spotbugs, OWASP Dependency Check. | Làm chủ quy trình "Spec → AI Gen → Review → Test → Harden". Biến AI thành đòn bẩy, không phải mũi neo. | Commit history sạch, coverage > 80%, báo cáo SAST/SCA sạch. |
| **Thứ 7-Chủ Nhật** | **Deep-dive CVE-2026-136716 (Drupal RCE)**: Đọc advisory, PoC (nếu an toàn). Viết một **Spring Boot Filter/Interceptor** hoặc **Aspect** để chặn các pattern deserialization nguy hiểm (giống vectơ tấn công Drupal). Viết blog note 500 từ: "Mitigating Deserialization RCE in Spring Boot". | Biến sự cố lớn thành kiến thức cá nhân + Personal Branding. | Blog post (Markdown trên GitHub Pages/Dev.to) + Code sample `SecurityFilter.java`. |

### Những việc TRÁNH TUẦN NÀY
- ❌ Học lướt framework AI mới (LangChain v0.3, LlamaIndex mới) – **sâu hơn rộng**.
- ❌ Đăng ký khóa học dài hạn (3-6 tháng) – **học bằng làm project 1 tuần x 4 tuần hiệu quả hơn**.
- ❌ Chỉ code Python脚本 riêng lẻ – **phải tích hợp vào hệ thống Java/Spring Boot có thật**.
- ❌ Bỏ qua Network/Infra – **Dev biết dựng VPS, VPN, Firewall, CI/CD là "Full-cycle Engineer" hiếm gặp**.

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT (TOP INSIGHT SCORE)

### 1. @khoihuongtram-z6h — **Insight Score: 12.0** (Cao nhất toàn bộ dữ liệu)
> **Nguồn:** Video *"No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?"* (Tips Javascript) – [Link](https://www.youtube.com/watch?v=gxIKlsOzq70) | Votes: 14
>
> **Nội dung đầy đủ:**
> "Vấn đề là ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó, kĩ năng đó hình thành từ nhiều năm đi làm chứ ko phải một sớm 1 chiều, mà ngay cả khi ae muốn tìm hiểu thì cũng chưa chắc có cơ hội. Chuyện AI tự thiết kế, tự chạy test từ performance,security,e2e, uiux,... giờ là chuyên quá dễ dàng rồi, tuy ko đc 100% nhưng nó cũng làm dc 95-98% tùy vào cách ae setup + research. Chuyện lập trình viên ko cần code là chuyện trước mặt rồi, ko phải tương lại nữa, thế nên ae nên tập trung vào việc hiểu bussiness + hệ thống + kĩ năng làm việc với mọi người xung quanh. Với tình trạng mất não ko thể đọc tài liệu quá 100 dòng hiện nay thì thị"
>
> **Tại sao đáng đọc:** Đây là **manifesto của dev VN hiện nay**. Nó bác bỏ hype "AI thay dev" – thực tế là **AI thay "việc gõ code/test", dev phải làm "việc hiểu business/kiến trúc/người"**. Gợi ý hành động cụ thể: Đừng học thêm framework, hãy xin tham gia.requirement grooming, architecture review, cross-team sync.

### 2. @duythanh1602 — **Insight Score: 3.5**
> **Nguồn:** Video *"Vector Databases - Video này để hiểu sự nâng cấp từ Kỹ sư lập trình đến Kỹ sư AI"* (Tips Javascript) – [Link](https://www.youtube.com/watch?v=kRXoK02KJow) | Votes: 1
>
> **Nội dung đầy đủ:**
> "Đại ca ơi, giờ backend 5 năm kinh nghiệm có nên chuyển hướng sang AI engineering ko hay tập trung ôn tiếp BE vậy, vì em nộp thử CV thì thấy toàn AI nhiều"
>
> **Tại sao đáng đọc:** Tâm lý thực tế của **Senior Backend (5 năm) đang đứng ngã rẽ**. Thị trường tuyển dụng (CV "toàn AI") đang ép buộc chuyển đổi. Câu trả lời từ cộng đồng (các comment khác) thống nhất: **Chuyển, nhưng phải làm được RAG/Vector DB production**, không chỉ đổi title.

### 3. @vantran_devopsinfra — **Insight Score: 2.0**
> **Nguồn:** Video *"Vector Databases..."* (Tips Javascript) – [Link](https://www.youtube.com/watch?v=kRXoK02KJow) | Votes: 9
>
> **Nội dung đầy đủ:**
> "Xưa em từng làm dự án sinh viên, nôm na là tự build 1 con AI để có thể trả lời 1 số chủ đề cụ thể trong 1 file tài liệu lớn, lúc đó em có suy nghĩ không thể đưa cho AI 1 file lớn như vậy và rồi chỉ để hỏi 1 số chủ đề trong đó, vì vậy cần 1 giải pháp tối ưu đó là RAG. Trước tiên cắt tài liệu thành các Chunks, dùng 1 model BGE (BGE-m3) để embedding các Chunks tài liệu, rồi đẩy vào Mongo Vector Search, sau đó embedding câu hỏi và truy vấn trong MongoDB Vector Search để lấy top K số Chunks liên quan, và rồi đẩy câu hỏi text kèm top K Chunks text vào LLM (Qwen2.5-3B) để trả lời. Cảm ơn video của anh làm em nhớ lại kỉ niệm sinh viên. Điểm thú vị đó là tìm ra điểm chưa tối ưu và tìm cách để tối ưu"
>
> **Tại sao đáng đọc:** **Case study RAG production-ready nhất trong dữ liệu**. Nêu rõ stack: **BGE-m3 → Mongo Vector Search → Qwen2.5-3B**. Điểm mấu chốt: "tìm ra điểm chưa tối ưu và tìm cách để tối ưu" – đây chính là tư duy Engineer (eval, rerank, chunking strategy).

### 4. @giappham3462 — **Insight Score: 2.0**
> **Nguồn:** Video *"Vector Databases..."* (Tips Javascript) – [Link](https://www.youtube.com/watch?v=kRXoK02KJow) | Votes: 1
>
> **Nội dung đầy đủ:**
> "em có suy nghĩ như này:Giờ các AI aigent nhiều,toàn kéo API,tức là vấn đề bảo mật lộ ra ngoài á.Rồi sẽ có 1 lúc,các công ty sẽ cần những AI local,và code chay.Vì thế em nảy ra 1 ý tưởng,train AI local,theo phong các code của em,.. hiện tại,trên lý thuyết,em cũng nghĩ đến phương vector databases kết hợp chunking,để nó hiểu code em đang code là gì,để nó gợi ý tiếp theo,hoặc nó gen ra code,mà em mô tả cho nó (đương nhiên em sẽ viết skill,cho llm hiểu được ạ)"
>
> **Tại sao đáng đọc:** **Tư duy Security + Local-First AI**. Nhận thấy rủi ro dữ liệu khi dùng API public → Đề xuất giải pháp: **Local AI Agent + Vector DB index codebase**. Đây chính là hướng "AI Engineer an ninh mạng" – cực kỳ phù hợp với Persona Java/Spring Boot + Network Security của bạn.

### 5. @NguyênNguyễnVăn-m6e3o — **Insight Score: 4.5**
> **Nguồn:** Video *"No Code..."* (Tips Javascript) – [Link](https://www.youtube.com/watch?v=gxIKlsOzq70) | Votes: 4
>
> **Nội dung đầy đủ:**
> "E nói thật chứ có kinh nghiệm kĩ thuật, năng lực,... Ở đâu cũng sống đc, chứ tại sao cứ phải suy nghĩ phải lm cho tư bản mới đc, như e làm tự do tháng đều đều trung bình cũng hơn 25 củ vưà lm vừa chơi, chưa kể sống ở nhà nông thôn nên chi phí sống vẫn dư giả chán, thấy nhiều người thất bại chỉ biết lắc đầu cười, ko phải cười họ thất bại, mà cười họ ko biết mình thất bại ở đâu rồi lấy cái lý do nào đó để tự nhủ cho cái thất bại của mình😅"
>
> **Tại sao đáng đọc:** **Góc nhìn "Anti-fragile"**. Kỹ năng cứng (Java, Python, Security, AI) cho phép **Remote/Freelance/Global hiring** – thoát khỏi phụ thuộc một công ty, một thị trường VN. Mindset: "Năng lực là tài sản, công ty chỉ là khách hàng".

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY (ƯU TIÊN EXPERT VOICE & INSIGHT)

| # | Nguồn (Region) | Tiêu đề & Link | Luận điểm chính / Góc nhìn nổi bật | Lý do chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[VN] Tips Javascript** (Expert 1.5) | **["No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?"](https://www.youtube.com/watch?v=gxIKlsOzq70)** | **AI đã làm 95-98% code/test/design.** Dev phải pivot sang: Hiểu Business + Kiến trúc Hệ thống + Soft Skills. Bình luận @khoihuongtram-z6h (Insight 12.0) là "Kim chỉ nam". | **Cao nhất Insight Score**. Định nghĩa rõ ràng "Dev mới" tại VN. |
| **2** | **[VN] Tips Javascript** (Expert 1.5) | **["Vector Databases - Video này để hiểu sự nâng cấp từ Kỹ sư lập trình đến Kỹ sư AI"](https://www.youtube.com/watch?v=kRXoK02KJow)** | Hướng dẫn kỹ thuật sâu: Vector DB là cầu nối Dev → AI Engineer. Stack thực tế: BGE-m3, Mongo/PGVector, Qwen/Llama Local. | Comment chất lượng cao (@vantran_devopsinfra, @giappham3462) cho **roadmap kỹ thuật cụ thể**. |
| **3** | **[GLOBAL] tab tested** | **["AI Isn't Firing Juniors. It's Not Hiring Them"](https://www.youtube.com/watch?v=iYc-Ut7e_zs)** | Dữ liệu thực: AI coding assistant cắt giảm **29% tuyển dụng Junior**. Thất nghiệp ngành AI-exposed kéo dài hơn. | **Reality check** bằng số liệu (Challenger, Cleveland Fed, 5414 firms). Bắt buộc xem để hiểu thị trường Fresher/Junior. |
| **4** | **[VN] Tôi Đi Code Dạo** | **["Dùng 1 con VPS nuôi AI Agent, VPN, n8n và vài chục app giá siêu rẻ"](https://www.youtube.com/watch?v=DUCK708P1E0)** | Hướng dẫn thủ công: 1 VPS $8-10/tháng chạy trọn bộ: Hermes Agent, Coolify, WireGuard VPN, n8n. Kỹ năng **Self-hosted AI Ops**. | **Real-world project** áp dụng ngay cho Persona (Java/Spring Boot + Python + NetSec). Tiết kiệm chi phí, tăng tự chủ. |
| **5** | **[GLOBAL] Sid The IT Guy** (Expert 6.0) | **["Career Advice for Senior Engineers"](https://www.youtube.com/watch?v=wLzLFvB4wVw)** | Góc nhìn **Engineering Manager/Staff Engineer** (10+ năm): Career capital, Leverage, Strategic visibility, Technical strategy. | **Expert Voice Score cao nhất (6.0)**. Lời khuyên cấp cao cho dev 3-5+ năm muốn lên Lead/Staff. |
| **6** | **[VN] Soi Kỹ** | **["Một ngày của lập trình viên | Soi Kỹ"](https://www.youtube.com/watch?v=j7GFc0PDQ20)** | Mô phỏng thực tế: 84% dùng AI, 66% bực mình "gần đúng". Lương median 2025-2026 (ITviec). Tăng ca, on-call, context switching. | **Dữ liệu thực tế VN** (Lương, AI usage, Daily routine). Giúp set expectation đúng. |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP

> **Cơ sở dữ liệu:** Video *"Drupal Site Takeover Exploited as Phishing Campaigns Target Google and Okta"* (The Kernel Panic Brief) – `is_major_incident=true`, `incident_severity=9.0`, `region=GLOBAL`.

### Tóm tắt sự cố (2-3 dòng)
- **CVE-2026-136716 (Drupal Core):** Critical RCE (Remote Code Execution) đang bị **khai thác thực tế (Active Exploitation)** cho phép Site Takeover. Drupal đã cảnh báo khẩn.
- **Chiến dịch Phishing "GoodGuys":** Mạo danh chuyên gia/brand lớn (Google, Okta) qua lời mời phỏng vấn/webinar giả → Cướp thông tin đăng nhập Enterprise (Google Workspace, Okta SSO).
- **Malware Remus Infostealer:** Tản phát qua **Chrome Extension giả mạo Google Sheets tool** → Đọc email Gmail, bypass 2FA.
- **Supply Chain/Infra Breaches:** 1Password (backend access, vault an toàn), Mitel/Juniper/Vates/Danfoss (10 KEV mới thêm vào CISA KEV catalog).

### Bài học nghề nghiệp & Hành động TUẦN NÀY (Cho Persona Java/Spring Boot + Python + NetSec)

| Kỹ năng/Nhu cầu bỗng thành "đắt giá" | Hành động cụ thể tuần này |
| :--- | :--- |
| **1. Vulnerability Management & Emergency Patching** (Quản trị lỗ hổng & Vá khẩn) | **Thứ 4-5:** Viết script Python (`cve_monitor.py`) chạy trên VPS (từ Mục 3): Pull NVD CVE API → Lọc `CVSS >= 9.0` + `KEV=true` + Keywords: `Spring`, `Apache Tomcat`, `Log4j`, `Jackson`, `Drupal`, `Chrome Extension` → Push alert Telegram kèm link advisory & upgrade version. **Kết hợp n8n workflow tự động hóa**. |
| **2. Secure Code Review & Deserialization Hardening** (Review code an toàn & Chống Deserialization RCE) | **Thứ 7:** Phân tích CVE-2026-136716 (Drupal Gadget Chain). Viết **Spring Boot `SecurityFilter` / `ObjectMapper` config** chặn: `enableDefaultTyping` (Jackson), `readValue` untrusted input, các class nguy hiểm (`TemplatesImpl`, `JndiLookup`). Viết Unit Test cho filter. **Đây là skill "AppSec Engineer" thực tế**. |
| **3. Browser/Extension Security & Zero Trust Access** (An ninh trình duyệt & Truy cập Zero Trust) | **Thứ 3-4:** Cấu hình **WireGuard VPN (wg-easy)** trên VPS (Mục 3) để **chỉ cho phép truy cập Admin Panel / Internal API qua VPN**. Test chặn truy cập trực tiếp public IP. Viết ghi chú: "Mitigating Phishing/Infostealer risk via Network Segmentation". |
| **4. Incident Response (IR) Playbook Writing** (Viết Playbook ứng phó sự cố) | **Chủ Nhật:** Soạn 1 trang **IR Playbook: "Compromised Dev Machine / Stolen Session Cookie"**. Bao gồm: Detect (SIEM/Log anomaly) → Contain (Revoke token, Force MFA reset, Block IP) → Eradicate (Malware scan, Extension audit) → Recover (Rotate secrets, Rebuild env) → Lessons Learned. Đưa vào Portfolio. |
| **5. Supply Chain Security (SBOM/SCA)** (An ninh chuỗi cung ứng) | **Thứ 6:** Chạy **OWASP Dependency Check / CycloneDX SBOM** cho project Spring Boot (Mục 3). Fix các CVE `HIGH/CRITICAL` trong thư viện phụ thuộc. Cấu hình `dependency-check` trong CI/CD (GitHub Actions/GitLab CI). |

### Chuyển biến nhu cầu nhân lực Security
- **Từ "Security Team riêng" → "DevSecOps / Secure-by-default Engineer"**: Công ty không thuê thêm đội Security lớn; họ cần **Backend Dev (Java/Spring Boot) tự viết code an toàn, tự config SAST/DAST/SCA vào pipeline, tự vá khẩn CVE/KEV**.
- **Network Security + Cloud/Infra Security hội tụ**: Kỹ năng **VPN, Firewall, Zero Trust, VPS Hardening, Container Security** (Docker/Coolify) giờ là **bắt buộc** cho Senior/Lead, không còn là "việc của team Ops".

> **Tóm gọn:** Tuần này hãy biến mình thành **Dev có tư duy Security Engineer**: Code Java an toàn (chống RCE/Deserialization), dựng Infra tự chủ (VPS/VPN/Coolify), tự động hóa Intel lỗ hổng (Python/n8n), và viết playbook IR. Đó là profile "khó thay thế" nhất hiện nay.