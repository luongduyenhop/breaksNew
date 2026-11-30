📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.tzyq0n6npau2)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Thị trường phân cực cực mạnh: "Dư người code cơ bản, thiếu người giỏi".** 52% doanh nghiệp VN chọn "giữ người, tối ưu hiệu suất" thay vì tuyển ồ ạt (TopCV 2025–2026). Nghịch lý: công ty cắt giảm headcount fresher/junior làm CRUD cơ bản, nhưng *thiếu hụt* người làm được hệ thống phức tạp, hiểu business, và biết tích hợp AI vào sản phẩm thực tế.
- **AI Engineer là vai trò tăng trưởng nhanh nhất 2026 (LinkedIn)**, nhưng định nghĩa ở VN đang lệch sang "ứng dụng AI" (RAG, Agent, Fine-tuning, Self-host) thay vì research thuần túy. Bài viết của AI Engineer tại corp lớn VN (group ML cơ bản) xác nhận xu hướng: tập trung **tự động hóa giải pháp**, **fine-tuning**, và nghiên cứu **LLM hiểu logic/network weights** + **World Models**.
- **Lương IT vẫn cao nhất thị trường**, nhưng "cửa nhập" (entry-level) bị thu hẹp. Video "Một ngày của lập trình viên" (Soi Kỹ)引用数据 ITviec 2025–2026 cho thấy lương trung vị SeniorBackend ~40-50tr, nhưng Fresher chật vật tìm việc. 84% dev dùng AI, nhưng 66% bực bội vì AI trả lời "gần đúng không hẳn đúng" — kỹ năng *prompt/verify/debug AI output* thành survival skill.

> English reference: "52.2% doanh nghiệp VN chọn 'giữ người, tối ưu hiệu suất' thay vì tuyển ồ ạt... Nghịch lý: thiếu người giỏi, dư người code cơ bản • Kỹ sư AI – nghề tăng trưởng nhanh nhất 2026 (LinkedIn)" — *Chuyện Người Que, "Học IT năm 2026 hết thời?"*

### Trên thế giới (và ý nghĩa với Việt Nam)
- **Hiring Freeze đe dọa Juniors hơn Layoffs.** Nghiên cứu 5.414 firms: adopt AI coding assistant → cắt *technical hiring* 29% (chủ yếu junior roles) (tab tested). Anthropic phỏng vấn 58 công ty: *"We may not be firing, but we're not hiring"*. **Ý nghĩa VN:** Các outsourcing/service-based lớn tại VN (đóng vai trò "hiring hub") sẽ giảm mở vị trí Fresher/Junior. Dev VN phải cạnh tranh gay gắt cho ít slot Junior hơn, hoặc tự tạo giá trị ở cấp độ Mid+.
- **Vai trò Senior/Staff được định nghĩa rõ ràng tách biệt Manager.** Theo góc nhìn **Engineering Manager/Staff Engineer (expert_voice_score 7.5)**: *Senior Engineer owns **how** it gets built, technical risks, growing other engineers through the work. Manager owns **what**, dates, people's careers.* **Ý nghĩa VN:** Ladder Technical (IC track) tại VN đang chuẩn hóa. Không cần lên Manager để tăng lương/quyền lực, nhưng *bắt buộc* nắm ownership kỹ thuật end-to-end.
- **Cửa nhập nghề bị "bơm bót" bởi AI.** Data Cleveland Fed: unemployed workers in AI-exposed jobs mất thời gian dài hơn để tìm việc lại. Stanford/ADP: young workers trong ngành exposed AI gặp thách thức mới. **Ý nghĩa VN:** Fresher học xong bootcamp/base knowledge chỉ đủ làm những việc AI làm được 95-98% (theo comment top insight 12.0). Phải chứng minh được *system thinking* + *business understanding* ngay từ CV/phỏng vấn.
- **Career Ladder vẫn tồn tại nhưng "bậc thang đầu" gãy.** Junior (0-2) -> Mid (2-5) -> Senior (5-8) -> Staff (8-12) -> Principal (12+) (KTM Vijayakumar, expert_voice_score 6.0). Google L3->L8 simulation cho thấy total comp tăng exponentials nhưng risk cao (layoff/reorg). **Ý nghĩa VN:** Mục tiêu 3-5 năm đầu phải पहुँच Mid/Senior thực sự (system design, debugging production, mentoring), không chỉ "có 3 năm kinh nghiệm".

> English reference: "Adopting an AI coding assistant cut technical hiring by 29% (mostly junior roles)... Anthropic's interviews with 58 companies: 'We may not be firing, but we're not hiring'" — *tab tested, "AI Isn't Firing Juniors. It's Not Hiring Them"*
> English reference: "The Senior Engineer owns how it gets built, the technical risks, and growing other engineers through the work. The manager owns what the team works on, the dates, and people's careers." — *Engineer Unstuck, "Senior engineer vs manager: who decides what?"*

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

### Kỹ năng cần học (Hard Skills) — Ưu tiên theo thứ tự tác động career
| Kỹ năng/Công nghệ | Vì sao (Nguồn/Bình luận) | Mức độ ưu tiên |
| :--- | :--- | :--- |
| **AI Engineering ứng dụng (RAG, Agent, Vector DB, Fine-tuning, Self-host)** | Video "Vector Databases" (Tips JS) + Comment @vantran_devopsinfra (insight 2.0) chi tiết pipeline: Chunking -> BGE-m3 Embedding -> Mongo Vector Search -> LLM. AI Engineer tại VN corp nghiên cứu LLM weights & World Models. | **Critical** — Đây là "kỹ năng kháng layoff" №1 hiện nay. |
| **Vibe Coding / AI-assisted Development (Claude Code, Cursor, Git)** | Series "Hỏi Dân IT" xây Voice Clone app từ 0 dùng Vibe Coding. Comment @khoihuongtram (insight 12.0): AI làm 95-98% code/test/security/e2e. Dev phải biết *setup, review, architect* cho AI. | **Critical** — Hiệu suất x3-5x là baseline mới. |
| **System Design & Architecture (End-to-end, Non-functional: Security, Observability, Scaling)** | Comment @khoihuongtram (insight 12.0): "hiểu business + cả hệ thống". Senior Engineer owns "technical risks" (Engineer Unstuck). Video Soi Kỹ: dev 3h debug timezone bug, 37 comment PR, on-call production. | **High** — Điểm phân biệt Mid vs Senior, AI khó thay thế. |
| **Backend Depth (Java/Spring Boot: Performance tuning, Concurrency, Transaction, Gateway, Security)** | Bạn đang có nền tảng này. Video "No Code" (Tips JS) nhấn mạnh dev kiểu cũ "chia task + chia role" sẽ mất việc. Cần dùng Spring Boot làm *backend cho AI App* (API, Auth, Rate limit, Queue). | **High** — Vận dụng ngay thế mạnh hiện có. |
| **Python cho AI/ML (PyTorch, Transformers, FastAPI, LangChain/LangGraph)** | Cần thiết để fine-tune, build custom pipeline, không chỉ gọi API. Facebook AI Engineer: "fine-tuning model", "LLM weights". | **Medium-High** — Bổ sung cho stack Java. |
| **Network Security & Infra (VPS, Docker, WireGuard, Coolify, n8n, SSL, Hardening)** | Video "Tôi Đi Code Dạo": 1 VPS $8 chạy Hermes Agent, Coolify, VPN, n8n. Comment @giappham3462 (insight 2.0): Trend **Local AI/On-premise** do bảo mật. | **Medium** — Kết hợp Network Security bạn đang học. |
| **Frontend React/TypeScript (Ant Design, Pro Components)** | Series "Hỏi Dân IT" React JS Thực chiến: 100% TS, Ant Design Pro, JWT, VNPAY. Vẫn là standard cho fullstack/product engineer tại VN. | **Medium** — Để tự build UI cho AI product/demo. |

### Phân biệt Xu hướng thật vs Hype
- **Thật (Real):** **RAG/Vector Search** (production-ready, comment @vantran_devopsinfra đã làm sinh viên), **AI Agents/Workflow Automation (n8n, Coolify)** (video Tôi Đi Code Dạo demo chạy ổn định), **Local LLMs/On-premise AI** (bảo mật dữ liệu, comment @giappham3462, trend Enterprise VN).
- **Hype/Cần cẩn trọng:** "No-code thay thế dev hoàn toàn" (AI làm 95% code nhưng 5% architecture/decision quyết định sống chết — comment @khoihuongtram), "Prompt Engineering là nghề riêng" (kỹ năng cơ bản cho mọi dev, không phải job title), "Fine-tuning nền tảng từ 0" (quá tốn kém, 99% VN chỉ cần RAG + Prompt + Few-shot + LoRA nhỏ).

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cốt lõi (từ cộng đồng & chuyên gia)
1.  **Từ "Task Executor" → "Business + System Owner"**: Comment @khoihuongtram (insight 12.0) đau lòng: *"ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó... ae nên tập trung vào việc hiểu business + hệ thống + kĩ năng làm việc với mọi người"*. **Senior Engineer owns *how* & *technical risks*** (Engineer Unstuck).
2.  **Từ "Code thủ công" → "Architect & Reviewer cho AI"**: Vibe Coding không phải "lười code", mà là **dẫn dắt AI** (context, spec, test, verify). Comment @khoihuongtram: *"AI tự thiết kế, tự chạy test... 95-98% tùy cách setup + research"*.
3.  **Từ "Đợi công ty train" → "Tự build Portfolio/Product thực tế"**: Video "Học IT 2026": *"Muốn trụ lại: làm dự án thật, biết dùng AI, giỏi sâu một mảng."* Facebook AI Engineer: tự nghiên cứu LLM weights, World Models.
4.  **Từ "Sợ AI thay thế" → "Dùng AI làm đòn bẩy (Leverage)"**: Lead cũ khuyên @iuNgocDuong (insight 1.0): *"thời này rồi nó cũng qua thôi, bám trụ đi em... ngành mình lương vẫn cao... cơ mà phải update bản thân nhiều hơn để không bị đào thải"*.
5.  **Tư duy "Anti-fragile"**: Có thể Freelance/Remote/Indie hacker (Comment @NguyênNguyễnVăn insight 4.5: *"làm tự do tháng đều đều trung bình cũng hơn 25 củ"*). Không gắn bó duy nhất vào 1 employer.

### Kế hoạch hành động TUẦN NÀY (Cho Dev Java/Spring Boot + Python/Network Security)
| Ngày | Hành động cụ thể | Mục tiêu định hướng |
| :--- | :--- | :--- |
| **Thứ 2-3** | **Setup VPS Lab ($5-10/tháng - DigitalOcean/Hetzner/Hostinger).** Cài **Coolify** (1-click deploy), **WireGuard VPN**, **n8n**. Deploy 1 **Spring Boot API** (JWT, Swagger) + 1 **Python/FastAPI service** (gọi LLM local qua Ollama/Oobabooga). | Thực hành **Network Security** (Firewall, Fail2Ban, SSL Let's Encrypt, VPN), **Infra as Code**, **Polyglot Backend** (Java + Python). |
| **Thứ 4** | **Build RAG Pipeline tối giản:** Ingest 1 PDF (CV/Spec) -> Chunk -> Embedding (BGE-m3/Qwen3-Embedding) -> Lưu **PostgreSQL + pgvector** (hoặc MongoDB Atlas free) -> Query -> LLM (Qwen2.5-7B-Instruct local hoặc API). Viết test case eval retrieval quality. | Nắm vững **AI Engineering core loop** (Video Vector DB, comment @vantran_devopsinfra). Hiểu *chunking strategy, embedding model choice, reranking*. |
| **Thứ 5** | **Tích hợp n8n Workflow:** Tự động hóa: "Mỗi sáng 7h -> Crawl tin tức IT VN (RSS) -> Tóm tắt bằng LLM local -> Gửi Telegram/Email". Thử replace Zapier/Make. | Học **Agent/Workflow Automation** (Video Tôi Đi Code Dạo). Hiểu *stateful vs stateless, error handling, retry logic*. |
| **Thứ 6** | **Vibe Coding Session (2h):** Dùng **Claude Code / Cursor** để *tạo mới* 1 feature cho project Thứ 2-3 (vd: Admin Dashboard React/TS + Ant Design Pro quản lý RAG docs, hoặc Voice Clone API wrapper Qwen3-TTS). Yêu cầu: Viết SPEC -> Gen code -> Review -> Fix bug -> Write test. | Thực hành **AI-assisted Dev workflow** (Series Hỏi Dân IT). Rèn kỹ năng *Prompt engineering, Context management, Verification*. |
| **Thứ 7-Chủ Nhật** | **Review & Write:** Viết 1 bài LinkedIn/Blog tóm tắt: "Tự build AI Backend Stack trên VPS $10: Spring Boot + Python RAG + n8n + Local LLM". Đính kèm link GitHub (public repo). Cập nhật CV: Highlight *System Design, AI Integration, Infra, Security*. | **Personal Branding & Portfolio**. Chứng minh tư duy "Owner" + "Builder". Sẵn sàng cho phỏng vấn Mid/Senior/AI Engineer. |

### 🚫 TRÁNH TUẦN NÀY
- Chỉ đọc tutorial không chạy code (AI code giúp, bạn phải *chạy, debug, deploy*).
- Học lý thuyết ML thuần (Backprop, Gradient Descent) — trừ khi muốn làm Research. Ưu tiên **Applied AI**.
- Nộp CV hàng loạt không customize. Tập trung 3-5 công ty sản phẩm (Product-based) hoặc AI-first, tailor CV theo *project vừa build*.

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT (Top Insight Score)

### 1. @khoihuongtram-z6h — **Insight Score: 12.0** (Cao nhất toàn bộ dataset)
> **Video:** "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?" (Tips Javascript) — [Link](https://www.youtube.com/watch?v=gxIKlsOzq70)
> **Votes:** 14
> **Nội dung đầy đủ:**
> "Vấn đề là ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó, kĩ năng đó hình thành từ nhiều năm đi làm chứ ko phải một sớm 1 chiều, mà ngay cả khi ae muốn tìm hiểu thì cũng chưa chắc có cơ hội. Chuyện AI tự thiết kế, tự chạy test từ performance,security,e2e, uiux,... giờ là chuyên quá dễ dàng rồi, tuy ko đc 100% nhưng nó cũng làm dc 95-98% tùy vào cách ae setup + research. Chuyện lập trình viên ko cần code là chuyện trước mặt rồi, ko phải tương lai nữa, thế nên ae nên tập trung vào việc hiểu bussiness + hệ thống + kĩ năng làm việc với mọi người xung quanh. Với tình trạng mất não ko thể đọc tài liệu quá 100 dòng hiện nay thì thị"
> **Tại sao đọc:** Đây là **manifesto của dev survival 2025-2026**. Tóm gọn: AI đã thay thế 95-98% *coding/testing implementation*. Giá trị còn lại 100% nằm ở *Business Understanding + System Architecture + Human Collaboration*. Cảnh báo "mất não không đọc được >100 dòng" là thực trạng attention span cần khắc phục.

### 2. @NguyênNguyễnVăn-m6e3o — **Insight Score: 4.5**
> **Video:** "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?" (Tips Javascript) — [Link](https://www.youtube.com/watch?v=gxIKlsOzq70)
> **Votes:** 4
> **Nội dung đầy đủ:**
> "E nói thật chứ có kinh nghiệm kĩ thuật, năng lực,... Ở đâu cũng sống đc, chứ tại sao cứ phải suy nghĩ phải lm cho tư bản mới đc, như e làm tự do tháng đều đều trung bình cũng hơn 25 củ vưà lm vừa chơi, chưa kể sống ở nhà nông thôn nên chi phí sống vẫn dư giả chán, thấy nhiều người thất bại chỉ biết lắc đầu cười, ko phải cười họ thất bại, mà cười họ ko biết mình thất bại ở đâu rồi lấy cái lý do nào đó để tự nhủ cho cái thất bại của mình😅"
> **Tại sao đọc:** Góc nhìn **Financial Independence / Anti-fragile career**. Nhấn mạnh *kỹ thuật giỏi = tự do chọn lựa* (Freelance, Remote, Indie). Cảnh báo về "victim mindset" — đổ lỗi thị trường/AI thay vì tự nhận thấu điểm yếu mình.

### 3. @duythanh1602 — **Insight Score: 3.5**
> **Video:** "Vector Databases - Video này để hiểu sự nâng cấp từ Kỹ sư lập trình đến Kỹ sư AI" (Tips Javascript) — [Link](https://www.youtube.com/watch?v=kRXoK02KJow)
> **Votes:** 1
> **Nội dung đầy đủ:**
> "Đại ca ơi, giờ backend 5 năm kinh nghiệm có nên chuyển hướng sang AI engineering ko hay tập trung ôn tiếp BE vậy, vì em nộp thử CV thì thấy toàn AI nhiều"
> **Tại sao đọc:** **Câu hỏi điển hình của Senior Backend (5 yrs) tại VN hiện nay.** Market signal: "nộp CV thấy toàn AI". Cần phân tích: Không phải *chuyển nghề* (drop BE), mà *mở rộng* (BE + AI Integration). Backend solíd là foundation cho AI System (API, Queue, Auth, Observability).

### 4. @vantran_devopsinfra — **Insight Score: 2.0**
> **Video:** "Vector Databases..." (Tips Javascript) — [Link](https://www.youtube.com/watch?v=kRXoK02KJow)
> **Votes:** 9
> **Nội dung đầy đủ:**
> "Xưa em từng làm dự án sinh viên, nôm na là tự build 1 con AI để có thể trả lời 1 số chủ đề cụ thể trong 1 file tài liệu lớn, lúc đó em có suy nghĩ không thể đưa cho AI 1 file lớn như vậy và rồi chỉ để hỏi 1 số chủ đề trong đó, vì vậy cần 1 giải pháp tối ưu đó là RAG. Trước tiên cắt tài liệu thành các Chunks, dùng 1 model BGE (BGE-m3) để embedding các Chunks tài liệu, rồi đẩy vào Mongo Vector Search, sau đó embedding câu hỏi và truy vấn trong MongoDB Vector Search để lấy top K số Chunks liên quan, và rồi đẩy câu hỏi text kèm top K Chunks text vào LLM (Qwen2.5-3B) để trả lời. Cảm ơn video của anh làm em nhớ lại kỉ niệm sinh viên. Điểm thú vị đó là tìm ra điểm chưa tối ưu và tìm cách để tối ưu"
> **Tại sao đọc:** **Case study RAG production-grade từ thực tế sinh viên.** Chi tiết công nghệ: Chunking -> BGE-m3 -> Mongo Vector Search -> Top-K -> Qwen2.5-3B. Nhấn mạnh *tối ưu hóa* (optimization) — tư duy Engineer.

### 5. @giappham3462 — **Insight Score: 2.0**
> **Video:** "Vector Databases..." (Tips Javascript) — [Link](https://www.youtube.com/watch?v=kRXoK02KJow)
> **Votes:** 1
> **Nội dung đầy đủ:**
> "em có suy nghĩ như này:Giờ các AI aigent nhiều,toàn kéo API,tức là vấn đề bảo mật lộ ra ngoài á.Rồi sẽ có 1 lúc,các công ty sẽ cần những AI local,và code chay.Vì thế em nảy ra 1 ý tưởng,train AI local,theo phong các code của em,.. hiện tại,trên lý thuyết,em cũng nghĩ đến phương vector databases kết hợp chunking,để nó hiểu code em đang code là gì,để nó gợi ý tiếp theo,hoặc nó gen ra code,mà em mô tả cho nó (đương nhiên em sẽ viết skill,cho llm hiểu được ạ)"
> **Tại sao đọc:** **Dự đoán trend "Local AI / On-premise AI" cho Enterprise** — cực kỳ liên quan VN (bảo mật dữ liệu, compliance). Kết hợp Vector DB + Codebase Understanding + Local LLM. Đây là hướng *niche cao lương* cho dev có background Security/Infra.

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY (Ưu tiên Expert Voice & VN Context)

| # | Nguồn | Loại / Khu vực | Luận điểm chính & Góc nhìn nổi bật | Lý do chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[VN] "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?"** (Tips Javascript) | **Video + Comment Section** | **Expert Voice (1.5) + Top Insight Comments (12.0, 4.5).** Luận điểm: AI đã làm 95-98% code/test. Dev phải chuyển sang *Business + System + Soft Skills*. Comment @khoihuongtram là "bài thi đua" tư duy survival. | **BẮT BUỘC XEM.** Tóm gọn toàn bộ bức tranh thị trường VN & mindset shift. |
| **2** | **[VN] "Vector Databases - Video này để hiểu sự nâng cấp từ Kỹ sư lập trình đến Kỹ sư AI"** (Tips Javascript) | **Video + Comment Section** | **Expert Voice (1.5) + High Insight Comments (3.5, 2.0, 2.0).** Góc nhìn: Backend 5yrs -> AI Eng path (comment @duythanh1602). Case study RAG chi tiết (BGE-m3, Mongo Vector, Qwen). Trend Local AI Security (@giappham3462). | **Technical Roadmap cụ thể** cho Java Dev muốn sang AI. |
| **3** | **[GLOBAL] "AI Isn't Firing Juniors. It's Not Hiring Them"** (tab tested) | **Video (Research Summary)** | **Data-driven (5.414 firms, Cleveland Fed, Anthropic).** Luận điểm: AI không sa thải hàng loạt, mà *đóng băng tuyển dụng Junior* (-29% hiring). "We may not be firing, but we're not hiring". Juniors mất việc lâu hơn. | **Realität check** về cửa nhập nghề. Giải thích tại sao Fresher VN khổ sở. |
| **4** | **[GLOBAL] "Senior engineer vs manager: who decides what?"** (Engineer Unstuck) | **Short Video (Expert Voice 7.5)** | **Engineering Manager/Staff Engineer perspective.** Định nghĩa rõ: Senior owns *How, Technical Risk, Growing Engineers*. Manager owns *What, Dates, Careers*. | **Chuẩn hóa Career Ladder (IC Track)**. Biết mình đang đứng đâu, cần gì để lên Staff/Principal. |
| **5** | **[VN] "Học IT năm 2026 hết thời? 😭 Sự thật thị trường việc làm IT"** (Chuyện Người Que) | **Short Video (Data-heavy)** | **Số liệu VN/US:** 22k layoff US/Jan2026, ML +59%, SW -49%. VN: 52% retain/optimize. "Thiếu người giỏi, dư người code cơ bản". AI Engineer top growth. | **Cập nhật số liệu thị trường VN mới nhất** (TopCV, LinkedIn, Indeed). Cơ sở cho salary negotiation & job search. |
| **6** | **[GLOBAL] "IT Career After 40 | Layoffs, AI & Job Security"** (Technical Suneja) | **Podcast (Relevance 87 - Cao nhất)** | **Omkar Srivastava (15 yrs exp).** Hành trình: Tier-3 College -> Accenture -> Gov Exam -> Struggle -> Success. Long-term perspective: Skills > Tools, Adaptability > Stack. | **Huyền thoại "Longevity"**. Nhìn 20 năm career, không chỉ 2 năm trend. |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP
*(Mục này bị bỏ qua vì không có mục dữ liệu nào có `is_major_incident = true`)*)