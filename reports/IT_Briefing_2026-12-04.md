📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.je3le1wmx8tp)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

---

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Thị trường Freshers/Junior đang "đóng băng" thực tế:** Không chỉ layoff, mà các công ty non-tech (nhà máy, nội bộ enterprise) tuyển "IT Helpdesk/Internal IT" với lương thấp, áp lực cao, **không có lộ trình dev**. Người mới ra trường bị mắc bẫy "kinh nghiệm không liên quan dev" → không thể nhảy sang dev được ([Video 1, Comment @thediamondleaf5111](https://www.youtube.com/watch?v=BuzXFUEiFr4), insight 4.5).
- **Mô hình "Chuyên môn hẹp" (Specialist) đang chết, thay bằng "Kỹ năng chữ M" (M-shaped):** Người biết rộng (Code, Test, DevOps, FE, BA, System Design) + 1-2 깊 sâu sẽ sống sót khi AI thay thế 95-98% việc code tay. Người chỉ biết code feature theo ticket bị đào thải đầu tiên ([Video 1, Comment @VangBong1Thoi](https://www.youtube.com/watch?v=BuzXFUEiFr4), insight 4.5; [Video 6, Comment @khoihuongtram-z6h](https://www.youtube.com/watch?v=gxIKlsOzq70), insight 12.0).
- **Freelance/Remote/Tự doanh nhẹ (Indie hacking) trở thành lối thoát chính:** Nhiều dev 5-10 năm kinh nghiệm chọn rời công ty làm tự do, thu nhập ổn định (>25 triệu/tháng), chủ động thời gian, không lo layoff ([Video 6, Comment @NguyênNguyễnVăn-m6e3o](https://www.youtube.com/watch?v=gxIKlsOzq70), insight 4.5).
- **AI không còn là "công cụ hỗ trợ" mà là "hạ tầng vận hành":** Xu hướng **Vibe Coding / Agent Orchestration** (Claude Code, n8n, Coolify, Hermes Agent trên VPS rẻ) đang được các senior dẫn dắt ([Video 2, 4, 11 - Kênh Hỏi Dân IT, Tôi Đi Code Dạo]).

### Trên thế giới (Và ý nghĩa với Dev Việt Nam)
- **Cúp bậc thang Junior đã gãy:** Dữ liệu Stanford/WEF/BLS cho thấy tuyển dụng entry-level giảm 25%, payroll junior giảm 19%, trong khi Senior Systems Engineer vẫn thiếu hụt ([Video 7](https://www.youtube.com/watch?v=AO4h5UGDjJg), [Video 9](https://www.youtube.com/watch?v=0Q52zcM6T-4)). **Ý nghĩa VN:** Outsource/Offshore VN vive bằng bậc Junior -> Sụp đổ đầu tiên. Dev VN **bắt buộc** phải đạt trình độ "System Builder" (hiểu kiến trúc, infra, business) ngay từ sớm.
- **Big Tech đốt tiền GPU ($300B/năm) thay cho tiền lương người:** Việc làm dịch từ "viết code" sang "vận hành/hạ tầng/quản trị AI Agent". **Ý nghĩa VN:** Kỹ năng **Python + Network Security + Linux/Cloud + AI Ops** (triển khai, monitor, bảo mật Agent) đắt giá hơn thuần Spring Boot CRUD.
- **Zoho (đại biểu đào tạo Junior chất lượng cao) tạm dừng tuyển sinh dev:** Tín hiệu rõ ràng: ROI đào tạo người mới viết code đã âm ([Video 8](https://www.youtube.com/watch?v=t-Ke0OzRfqg)). **Ý nghĩa VN:** Các bootcamp/đại học VN vẫn dạy curriculum cũ (Java CRUD, SQL cơ bản) -> Sinh ra lực lượng thừa thãi.

> English reference: *"Entry-level hiring dropped 25%... Silicon Valley has traded human operating expenses for silicon and power infrastructure... developers can pivot from syntax writers to system builders."* — [Video 9: Tech Layoffs vs AI Boom](https://www.youtube.com/watch?v=0Q52zcM6T-4)

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

### Kỹ năng cứng (Hard Skills) — Ưu tiên theo thứ tự đòn bẩy
| Kỹ năng | Tại sao quan trọng (Từ dữ liệu) | Cách bắt đầu tuần này |
| :--- | :--- | :--- |
| **AI Agent Orchestration / Vibe Coding** (Claude Code, n8n, LangGraph, Multi-agent) | Senior(dev) đang tự build pipeline tự động hoá từ A-Z (code, deploy, monitor, gen content) thay vì thuê người ([Video 2, 4, 11](https://www.youtube.com/watch?v=WiSSUVjvG8o)). | Clone repo Hermes Agent/Coolify lên VPS $5-10/tháng. Chạy thử 1 agent tự total hòm mail/slack -> tóm tắt -> tạo task Jira. |
| **System Design & Business Domain Understanding** | "Lập trình viên không cần code là hiện tại... tập trung hiểu business + hệ thống + làm việc với người" ([Video 6, Comment @khoihuongtram-z6h](https://www.youtube.com/watch?v=gxIKlsOzq70), insight 12.0). | Chọn 1 module tại công ty hiện tại (hoặc project opensource), vẽ sơ đồ luồng dữ liệu, dependency, business rule. Viết doc "Tại sao module này tồn tại?". |
| **Infra/DevOps Thực chiến** (Linux, Docker, VPS, Coolify, WireGuard, CI/CD, Networking) | "1 VPS nuôi AI Agent, VPN, n8n, vài chục app" — Kỹ năng tự vận hành hạ tầng là tiền đề để chạy AI Agent 24/7 không tốn kèo Cloud lớn ([Video 4](https://www.youtube.com/watch?v=DUCK708P1E0)). | Mua 1 VPS Hostinger/DigitalOcean ($4-8). Cài Coolify. Deploy 1 app Spring Boot + Postgres + Redis + SSL auto. Cấu hình WireGuard VPN. |
| **Python cho AI/Automation/Security** | Thư viện AI (Whisper, Kokoro, Qwen, LangChain, AutoGen), Security tool (Nmap, Burp, Scapy) đều là Python. | Viết script Python dùng `faster-whisper` transcribe file meeting -> GPT tóm tắt -> push Notion. Học `scapy`/`paramiko` cho network automation. |
| **Communication / Soft Skills / Quản trị Stakeholder** | "Kĩ năng làm việc với mọi người xung quanh" là rào cản AI không vượt được ([Video 6, Comment @khoihuongtram-z6h](https://www.youtube.com/watch?v=gxIKlsOzq70)). | Viết bài blog/Kiến thức chia sẻ nội bộ 1 tuần/1 lần. Tham gia review code chủ động hỏi "Tác động business gì?" thay vì "Syntax sai chỗ nào". |

### Công nghệ cần học — Phân biệt Xu hướng thật vs Hype
| Nhóm | Xu hướng thật (Bắt buộc) | Chỉ Hype / Ổn định (Học nếu dư sức) |
| :--- | :--- | :--- |
| **Backend Core** | **Java/Spring Boot** (Enterprise VN vẫn mạnh), **Go** (Infra/AI Serving), **Python** (AI/Scripting) | Node.js (Startups), .NET (Niche Enterprise) |
| **AI/GenAI** | **RAG, Agentic Workflow (LangGraph, n8n), Fine-tuning/LoRA nhỏ, ComfyUI/Stable Diffusion API**, Voice AI (TTS/STT/Clone) | Training LLM từ 0 (quá tốn GPU), Prompt engineering đơn lẻ (đã cũ). |
| **Infra/Cloud** | **Linux Sysadmin, Docker/Compose, Coolify/Portainer (Self-host), Networking (VPN, DNS, Load Balancer), Observability (Grafana, Loki, Tempo)** | Kubernetes (K8s) production scale (chỉ cần khi scale > 100 svc), Serverless (Vendor lock-in). |
| **Frontend** | **React + TypeScript + Ant Design/ShadcnUI** (Chuẩn Enterprise VN) | Vue/Svelte/Solid (Ít JD VN), Next.js (Chỉ cần khi làm SEO/SSR). |

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cốt lõi (Từ cộng đồng Senior)
1.  **Từ "Task Executor" → "Problem Owner / System Builder":** Đừng chờ lead chia task. Hỏi: *Feature này giải quyết bài toán business gì? Rủi ro kỹ thuật nào? Làm sao đo lường thành công?* ([Video 6, Comment @khoihuongtram-z6h](https://www.youtube.com/watch?v=gxIKlsOzq70)).
2.  **Từ "Specialist" → "M-Shaped Generalist":** Học rộng (Infra, AI, Biz, FE, BE, Sec) để AI không thay thế được "sự kết nối" của bạn. Chuyên sâu 1-2 mảng để có thước đo chất lượng ([Video 1, Comment @VangBong1Thoi](https://www.youtube.com/watch?v=BuzXFUEiFr4)).
3.  **Từ "Dùng tool AI" → "Xây dựng Tool/Agent AI":** Không chỉ `gh copilot` viết code. Hãy dùng `Claude Code`/`Cursor`/`Aider` viết **script tự động hoá quy trình của chính bạn** (Deploy, Test, Gen Doc, Scan Sec, Sync Data) ([Video 2, 4, 11]).
4.  **An toàn tài chính = Tự do nghề nghiệp:** Rào cản lớn nhất để rời toxic job/lấy rủi ro chuyển sang AI/Startup là **không có dự phòng 6-12 tháng chi phí sống** ([Video 5, Comment @tuetran9212](https://www.youtube.com/watch?v=-p7OD5yHPrY), insight 2.0). Hãy build side income (Freelance, Digital product, Teaching) *khi còn việc*.

### Kế hoạch hành động tuần này (Cho Dev Java/Spring Boot + Đang học Python/Network Security)
| Thứ | Hành động cụ thể (Time-boxing 1-2h/ngày) | Mục tiêu |
| :--- | :--- | :--- |
| **Tu 2** | **Infra Lab:** Thuê 1 VPS $5 (Hostinger/Vultr). Cài **Coolify** (Docker). Deploy **Spring Boot App** (có sẵn GitHub) + **Postgres** + **Redis** + **SSL Let's Encrypt** tự động. Cấu hình **WireGuard VPN** truy cập DB nội bộ an toàn. | Biết vận hành Production-like environment tự chủ. |
| **Tu 3** | **Python + Network Sec:** Viết script Python (`scapy`/`nmap` lib) **quét port/service** subnet VPS -> Output JSON -> Gửi Telegram Bot. Tìm hiểu `fail2ban`/`ufw` hardening trên VPS đó. | Kết hợp Python + Network Security thực chiến. |
| **Tu 4** | **AI Agent Orchestration:** Cài **n8n** trên Coolify. Tạo Workflow: *Webhook (GitHub Push) -> Clone Code -> Build Docker -> Deploy Coolify -> Test Healthcheck -> Notify Telegram*. So sánh với Jenkins/GitLab CI. | Hiểu "Agent/Workflow" thay thế CI/CD truyền thống cho project nhỏ/vừa. |
| **Tu 5** | **Business Context:** Chọn 1 module phức tạp nhất ở công ty hiện tại. Vẽ **Sequence Diagram + ERD** (dùng Mermaid/PlantUML). Viết README: *Luồng nghiệp vụ, Luồng exception, Điểm nghẽn tiềm ẩn, Kế hoạch scale*. Gửi Lead review xin feedback. | Thực hành "Hiểu Business + Hệ thống" — kỹ năng không thể replace. |
| **Tu 6** | **Side Income Research:** Liệt kê 3 kỹ năng mình có thể bán ngay trên Upwork/VietnamWorks/TopCV: *Spring Boot API, VPS Setup/Automation, Python Scripting, Technical Writing*. Đăng profile, nhận 1-2 job nhỏ test market. | Xây dựng "đệm tài chính" & portfolio thực chiến. |
| **Tu 7/CN** | **Review & Systematize:** Ghi nhật ký: *Đã làm gì? Gặp lỗi gì? Fix như nào? Tốn bao nhiêu tiền/GPU/RAM?* Commit hết lên GitHub private repo + README chi tiết. Đọc lại [Video 10: Ready for Senior? 3 Steps](https://www.youtube.com/watch?v=lHyUOkFCj74) tự chấm điểm Impact/Ownership. | Xây tư duy "System Builder" & Portfolio bằng chứng. |

### ❌ TRÁNH TUẦN NÀY
- ❌ Học lý thuyết Kubernetes/CKA (chưa có cluster thật để practice).
- ❌ Đăng ký khóa học "Prompt Engineering" đắt tiền (miễn phí trên YouTube/GitHub đã đủ).
- ❌ Apply JD "Senior Java" yêu cầu 5 năm exp nếu mới 2-3 năm (mất thời gian, bị ghost).
- ❌ Lo lắng "AI lấy việc" mà không chạy thử 1 Agent thực tế trên máy mình.

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

### 1. @khoihuongtram-z6h — **Insight Score: 12.0** (Cao nhất toàn bộ dataset)
> **Video:** [No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?](https://www.youtube.com/watch?v=gxIKlsOzq70) (Tips Javascript)
> **Votes:** 14
> **Nội dung đầy đủ:**
> "Vấn đề là ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó, kĩ năng đó hình thành từ nhiều năm đi làm chứ ko phải một sớm 1 chiều, mà ngay cả khi ae muốn tìm hiểu thì cũng chưa chắc có cơ hội. Chuyện AI tự thiết kế, tự chạy test từ performance,security,e2e, uiux,... giờ là chuyên quá dễ dàng rồi, tuy ko đc 100% nhưng nó cũng làm dc 95-98% tùy vào cách ae setup + research. Chuyện lập trình viên ko cần code là chuyện trước mặt rồi, ko phải tương lại nữa, thế nên ae nên tập trung vào việc hiểu bussiness + hệ thống + kĩ năng làm việc với mọi người xung quanh. Với tình trạng mất não ko thể đọc tài liệu quá 100 dòng hiện nay thì thị"
> **Tại sao đáng đọc:** Đây là **góc nhìn "từ trong lò" thực tế nhất**: AI đã làm 95-98% việc kỹ thuật (code, test, design), rào cản lớn nhất của dev VN là **lười đọc tài liệu/lười hiểu business** và kẹt trong tư duy "làm taskassigned". Comment đâm thẳng vào nỗi đau: *Kỹ năng hệ thống/nghiệp vụ hình thành qua năm tháng, không học 1 sớm 1 chiều được.*

### 2. @VangBong1Thoi — **Insight Score: 4.5**
> **Video:** [No Code | Rời ngành | Khi không còn lựa chọn...](https://www.youtube.com/watch?v=BuzXFUEiFr4) (Tips Javascript)
> **Votes:** 6
> **Nội dung đầy đủ:**
> "Khoảng 10 năm trước, khi còn làm bên hệ thống, tôi tự luyện học theo mô hình chữ M, cái gì cũng biết, từ code, testing, system design, DevOps, frontend GUI, thậm chí bao luôn cả BA cho khách khi họ đòi yêu cầu... đồng nghiệp lúc đó cứ chê tôi là ko chuyên nghiệp, thiếu kiến thức thật sâu về sản phẩm. Rồi AI ập tới, giờ bọn họ thất nghiệp, nhảy công ty hoặc chuyển ngành hết vì các dự án cắt giảm tùm lum, ko đủ sức và kiến thức để nhảy vị trí trống của dự án khác. Trong khi đó, công ty có thể nhét tôi vào đủ các loại project, chỗ nào thiếu và cần người phụ gánh 1 thời gian kêu tôi update profile CV lại gửi"
> **Tại sao đáng đọc:** **Bằng chứng sống cho mô hình "M-shaped" (Rộng + Sâu).** Người từng bị chê "không chuyên nghiệp" bây giờ thành "người gánh vác" khi chuyên môn hẹp bị AI thay thế. Chứng minh: **Sự thích ứng (Adaptability) > Chuyên môn cố định (Fixed Expertise).**

### 3. @thediamondleaf5111 — **Insight Score: 4.5**
> **Video:** [No Code | Rời ngành...](https://www.youtube.com/watch?v=BuzXFUEiFr4)
> **Votes:** 13
> **Nội dung đầy đủ:**
> "Em mãi mới xin được 1 công việc IT trong 1 nhà máy lớn. Nhưng nó áp lực quá, và cũng không liên quan tới DEV ý. Nhưng bây giờ không có kinh nghiệm thì không thể nào xin được việc khác. Mặc dù em cũng đã nhận thấy bản thân mình không phù hợp với ngành này mà với ngành ngôn ngữ hơn. Bây giờ ngày nào đi tới chỗ làm cũng như 1 cực hình vậy."
> **Tại sao đáng đọc:** **Cảnh báo "Bẫy Factory IT/Internal IT" cho Freshers.** Nhà máy/Enterprise non-tech tuyển IT Helpdesk/Internal IT với lương ổn nhưng **0 kinh nghiệm dev, 0 멘토, áp lực vận hành cao**. Người mới bị kẹt: Không đủ exp để nhảy sang dev, không thích làm internal IT -> Kiệt sức. Phải chọn công ty *có sản phẩm phần mềm* hoặc *outsource dev* từ đầu.

### 4. @NguyênNguyễnVăn-m6e3o — **Insight Score: 4.5**
> **Video:** [No Code | Không thể nào các lập trình viên kiểu này...](https://www.youtube.com/watch?v=gxIKlsOzq70)
> **Votes:** 4
> **Nội dung đầy đủ:**
> "E nói thật chứ có kinh nghiệm kĩ thuật, năng lực,... Ở đâu cũng sống đc, chứ tại sao cứ phải suy nghĩ phải lm cho tư bản mới đc, như e làm tự do tháng đều đều trung bình cũng hơn 25 củ vưà lm vừa chơi, chưa kể sống ở nhà nông thôn nên chi phí sống vẫn dư giả chán, thấy nhiều người thất bại chỉ biết lắc đầu cười, ko phải cười họ thất bại, mà cười họ ko biết mình thất bại ở đâu rồi lấy cái lý do nào đó để tự nhủ cho cái thất bại của mình😅"
> **Tại sao đáng đọc:** **Thực tế thị trường Freelance/Remote VN.** Dev senior có kỹ năng M-shaped + Portfolio + Soft skill có thể kiếm >25tr/tháng, ở nơi muốn, không lo layoff. Phá vỡ niềm tin "Phải làm cho tư bản (công ty) mới có lương". Yêu cầu: **Tự chủ, Tự tìm khách, Quản trị tài chính.**

### 5. @tuetran9212 — **Insight Score: 2.0** (Đại diện tâm lý đại đa số)
> **Video:** [28 Tuổi, Mình Quyết Định Nghỉ Việc...](https://www.youtube.com/watch?v=-p7OD5yHPrY) (Zombie Tập Lớn)
> **Votes:** 12
> **Nội dung đầy đủ:**
> "Mình 27t, cùng ngành và có cùng suy nghĩ với bạn. Nhưng mình khác ở chỗ là mình không/chưa dám nghỉ việc. Nỗi lo lớn nhất là lỡ công việc sau đó của mình thu nhập thấp hơn công việc cũ thì sao, hay tệ hơn là lỡ đâu mình thất nghiệp luôn thì sao. Mình nghĩ rào cản tài chính là rào cản lớn nhất tới hạnh phúc của đa phần mọi người trên đời này."
> **Tại sao đáng đọc:** **Rào cản tâm lý/số liệu thực tế.** Dù thấy rõ xu hướng (AI, Burnout), đa số dev **không dám hành động vì thiếu "Runway" tài chính**. Xác nhận lại mục 3: *Xây dựng side income & emergency fund là điều kiện tiên quyết để tự do lựa chọn đường đi.*

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

| # | Nguồn | Loại / Khu vực | Luận điểm chính / Góc nhìn nổi bật | Lý do chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[Video 1] No Code \| Rời ngành \| Khi không còn lựa chọn...** <br>🔗 [YouTube (Tips Javascript)](https://www.youtube.com/watch?v=BuzXFUEiFr4) | **[VN] Career Survival** | "Rời công ty là đổi sân, rời ngành là đổi môn". Phân biệt rõ: Dev rời ngành mang theo được **Kỹ năng hệ thống, Tư duy logic, Khả năng tự học, Network**. Khuyên **KHÔNG** chọn nghề dễ (bán hàng, shipper) mà chọn nghề "tay trái" (Sales kỹ thuật, PM, BA, Teacher, Freelance dev) — nơi kỹ năng cũ vẫn đòn bẩy. | **Relevance 67 (Cao nhất).** Góc nhìn người đi trước (Anonystick - Senior Backend), thực tế, không uplifting sáo rỗng. Comment section giàu insight (Top 1, 2, 3). |
| **2** | **[Video 6] No Code \| Không thể nào các lập trình viên kiểu này thực sự mất việc...** <br>🔗 [YouTube (Tips Javascript)](https://www.youtube.com/watch?v=gxIKlsOzq70) | **[VN] Hiring Market / AI Impact** | **Expert Voice Score: 1.5.** Khẳng định: "Lập trình viên không cần code là hiện tại". Yêu cầu cốt lõi: **Hiểu Business + Hệ thống + Soft Skills**. AI làm 95-98% code/test/design. | Comment **@khoihuongtram-z6h (Insight 12.0)** là "Kim chỉ nam" cho dev VN năm 2025-2026. Video ngắn, gọn, đanh thép. |
| **3** | **[Video 4] Dùng 1 con VPS nuôi AI Agent, VPN, n8n và vài chục app...** <br>🔗 [YouTube (Tôi Đi Code Dạo)](https://www.youtube.com/watch?v=DUCK708P1E0) | **[VN] AI Ops / Infra Thực chiến** | Demo full stack **Self-hosted AI Infra** trên 1 VPS $8-10/tháng: Hermes Agent (Code/Research 24/7), Coolify (Deploy unlimited), n8n (Automation), WireGuard (VPN). Cách làm "Vibe Coding" sản xuất hóa. | **Tác giả: Hoàng (Senior/Lead, 10+ năm exp, chủ blog Toidicodedao).** Hướng dẫn *làm ngay*, không lý thuyết. Kỹ năng này = "Bảo hiểm nghề nghiệp" khi AI thay thế code tay. |
| **4** | **[Video 9] Tech Layoffs vs AI Boom: The New Job Market Reality** <br>🔗 [YouTube (Uptime & Fallout)](https://www.youtube.com/watch?v=0Q52zcM6T-4) | **[GLOBAL] Macro Data** | Dữ liệu cứng: **570k+ layoffs**, **$300B AI CapEx**, **Junior hiring -25%**, **Two-tier pay** (Senior AI-native cao gấp đôi). "Missing Rung": Bậc thang Junior đã gãy. Dev phải nhảy thẳng sang **System Builder**. | **Nguồn dữ liệu: Layoffs.fyi, Indeed, SignalFire, Stanford.** Bắt buộc xem để hiểu bối cảnh đại cục: VN (Outsource) sẽ chịu tác động mạnh hơn Silicon Valley. |
| **5** | **[Video 10] Ready for Senior? Check your work in 3 steps** <br>🔗 [YouTube (Engineer Unstuck \| Mansour Manci)](https://www.youtube.com/watch?v=lHyUOkFCj74) | **[GLOBAL] Career Framework** | **Expert Voice Score: 3.0 (Engineering Manager/Staff Eng).** Framework tự đánh giá Senior: 1. Rank Impact (Business value), 2. Score Ownership (Bạn làm phần nào?), 3. Close Gap (Kế hoạch lấp đầy). | **Chuẩn mực quốc tế cho "System Builder".** Áp dụng ngay cho dev VN: Đừng hỏi "Làm sao lên Senior?", hãy hỏi "Impact của tôi là gì? Tôi own gì?". |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP
*(Mục này bị bỏ qua vì dữ liệu đầu vào **không có mục nào** với `is_major_incident = true`. Tất cả `incident_severity` > 0 đều là tin tức/CVE thông thường, không phải sự cố cấp cao đã qua cổng nghiêm trọng như KEV/Exploited in wild/CVSS Critical có exploit public.)*