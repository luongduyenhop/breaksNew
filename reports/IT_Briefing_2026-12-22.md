📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.ilb4h81m42me)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Thị trường "thanh lọc âm thầm", cung cầu lệch pha mạnh theo chiều chuyên sâu:** Theo video phân tích thị trường 2027 (Gia Huy Code), tin tuyển dụng IT phần mềm giảm ~18% năm 2026, tin cho người dưới 1 năm kinh nghiệm giảm 26%, lương fresher lùi về 8–14 triệu. Ngược lại, **An ninh mạng thiếu 644.000 người** (cần 700k, chỉ có 56k), tin tuyển **AI Developer tăng 84.7%**. Chỗ ngồi không mất mà đang bị "dời sang bàn khác" — từ code thuần sang các vai trò yêu cầu kiến thức hệ thống, bảo mật, dữ liệu.
- **Kỹ sư hạ tầng/hệ thống (System/Infra Engineer) được cộng đồng VN đánh giá là "vua già vẫn là vua" cho sự ổn định:** Bình luận có `insight_score` cao nhất (8.5) trên video này khẳng định: *"Lập trình thì cung quá nhiều dẫn đến ai có chuyên môn và kỹ năng bình thường ko nổi trội dễ bị thay thế. Chuyên ngành it mà mình thấy công việc luôn ổn định chỉ có kỹ sư kiến trúc hạ tầng hệ thống-quản trị hệ thống"*.
- **Kiểm thử (QA) tách nhánh rõ rệt:** Thủ công (Manual) rơi hạng C, Tự động hóa (Automation) + Performance/Security testing lên hạng A/B. Yêu cầu QA phải đọc hiểu code, viết script, hiểu CI/CD, không chỉ "click chuột".

### Trên thế giới (và ý nghĩa với Việt Nam)
- **AI không xóa việc làm Senior, mà xóa "cầu thang" Junior:** Video "Will AI Replace Engineers? The Survival Map for 2027" (Circle with Saif) chỉ ra Zone 1 (The Shrinking Coast): task AI làm tốt → tin junior co lại. Zone 3 (The Highlands): Senior + AI-fluent đang驱动 rebound. **Ý nghĩa VN:** Công ty VN (outsourcing/product) đang cắt budget fresher, yêu cầu ngay từ đầu: "biết dùng AI để ship feature nhanh, hiểu system design cơ bản".
- **Vai trò Engineer bị định nghĩa lại: "Biết code chưa đủ, cần làm chủ sản phẩm" (OpenAI hiring criteria):** Tin GenK.vn (region=VN) tóm gọn tiêu chí OpenAI: ưu tiên *product ownership*, *taste*, *judgment* hơn thuật toán. **Áp dụng VN:** GCC (Global Capability Center) và sản phẩm nội địa (VNG, FPT, Momo...) đang tuyển "Product Engineer" — dev hiểu business, tự định nghĩa task, không chờ ticket Jira.
- **Staff/Principal không phải leo thang, mà thay đổi "câu hỏi":** Video "Senior Software Engineer Is NOT a Promotion" (Andre Barrett, `expert_voice_score=7.5`) nhấn mạnh: Mid-level trả lời câu hỏi tốt; Senior kiểm tra *đâu là câu hỏi đúng* (should we build this? what breaks? who needs to know?). **Ý nghĩa VN:** Đừng tập leo title, hãy tập *scope of influence* — review design doc của team khác, chủ động gỡ bottleneck cross-team.
- **Mô hình "pyramid" dịch vụ IT ( Ấn Độ) đang sụp đổ do AI:** Video Arthiq Lab chỉ ra AI làm phẳng mô hình: ít fresher → ít mid-level sau 3-5 năm → K-shaped split lương (top 30-60L vs 14-26L). **Cảnh báo VN:** Mô hình outsourcing VN tương tự Indien; dev ở tầng dưới (chỉ làm ticket, không tự động hóa, không hiểu domain) sẽ bị kẹt lương dài hạn.

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

| Kỹ năng / Công nghệ | Phân loại | Tại sao (nguồn/bình luận) | Mức độ ưu tiên |
|---|---|---|---|
| **Linux System Admin / Networking cơ bản (IP, DNS, Firewall, Load Balancer)** | Cứng (Hard skill) | Bình luận top video Gia Huy Code: "kiến trúc hạ tầng hệ thống-quản trị hệ thống" là chỗ ngồi ổn định nhất. DevOps/Cloud yêu cầu nền tảng này. | ⭐⭐⭐⭐⭐ |
| **Python + AI/ML cơ bản (RAG, Agent, Vector DB, Prompt Engineering)** | Cứng | Tin tuyển AI Dev tăng 84.7% (VN 2026). OpenAI tuyển người "hiểu sản phẩm + dùng AI". Video Circle with Saif: 40% skills set thay đổi. | ⭐⭐⭐⭐⭐ |
| **Security mindset: OWASP Top 10, Threat Modeling, Secure Code Review** | Cứng + Tư duy | An ninh mạng thiếu 644k người (VN). QA Automation/Security testing hạng A. Dev biết tự review lỗi bảo mật trước khi commit giá trị x10. | ⭐⭐⭐⭐ |
| **System Design & Distributed Systems (CAP, Consensus, Message Queue, Observability)** | Cứng | Staff/Principal rubric (ProdRescue): Scope, Judgment, Influence quyết định level. Video Java Roadmap: Principal = Architectural knowledge + Technical Leadership. | ⭐⭐⭐⭐ |
| **Product Thinking / Business Domain Modeling** | Mềm (Soft skill) | OpenAI hiring: "product ownership". Andre Barrett: Senior kiểm tra "should we build this?". GCC VN tuyển Product Engineer. | ⭐⭐⭐⭐ |
| **Technical Writing & Communication (RFC, ADR, Runbook)** | Mềm | Staff Behavioral Rubric: Communication, Reflection là 2/6 signal quyết định down-level. Dev Việt thường yếu chỗ này. | ⭐⭐⭐ |
| **CI/CD, GitOps, Infrastructure as Code (Terraform, ArgoCD)** | Cứng | QA Automation hạng A yêu cầu CI/CD. Infra Engineer quản trị hạ tầng bằng code. | ⭐⭐⭐ |

> **Lưu ý phân biệt Hype vs Thật:**
> - **Hype:** "Prompt Engineering" như một job title riêng, "No-code AI agent builder" cho non-tech.
> - **Thật:** *AI-assisted development* (Cursor, Copilot, Aider) + *hiểu bản chất model* (context window, RAG, tool calling) để embed vào sản phẩm thật. Video Anthropic/Dev.to: AI agent teams thay đổi R&D quy trình — dev phải biết *orchestrate* agent, không chỉ chat.

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cốt lõi (từ cộng đồng & chuyên gia)
1. **Từ "Làm xong ticket" → "Giải quyết vấn đề business với chi phí hệ thống tối thiểu"**
   - Andre Barrett (Senior/Staff): *"Doing more tickets won't get you there. Changing which tickets exist does."*
   - Hành động: Mỗi sprint, chọn 1 ticket để *hủy* hoặc *gộp* bằng cách tự động hóa/ refactor/ nói "no" với stakeholder có lý do dữ liệu.

2. **Từ "Học framework mới" → "Học nguyên lý không đổi dưới framework"**
   - Java Roadmap (Sandeep Kumar): Principal Engineer = Distributed Systems + Architecture + Leadership, không phải Spring Boot version mới.
   - Hành động: Tuần này đọc 1 paper/blog về *consensus algorithm* (Raft) hoặc *observability pillars* (logs/metrics/traces) thay vì tutorial framework.

3. **Từ "Đi một mình" → "Leverage: Viết doc để team khác dùng, build tool cho team tự phục vụ"**
   - Staff Rubric (ProdRescue): *Influence* & *Scope* quyết định level. Down-level vì chỉ làm tốt task mình.
   - Hành động: Viết 1 ADR (Architecture Decision Record) cho quyết định kiến trúc gần đây, share để team review.

4. **Security by default, không phải security later**
   - Thiếu 644k security nhân lực VN → Dev biết threat modeling là "unfair advantage".
   - Hành động: Trước khi commit PR, tự hỏi: "Input này có bị inject không? AuthZ check ở đâu? Log có leak PII không?"

---

### Áp dụng CỤ THỂ cho Dev Java/Spring Boot đang học Python + Network Security
**Tuần này (7 ngày) làm gì:**

| Ngày | Focus | Task cụ thể (2-3h/ngày) | Tránh gì |
|---|---|---|---|
| 2 | **Linux/Network Foundation** | Lab: Viết script Python (scapy/socket) scan port, parse DNS, sniff HTTP header trên VM Ubuntu. Hiểu TCP handshake, TLS SNI. | Chỉ đọc lý thuyết, không bật Wireshark/terminal. |
| 3 | **AI-assisted Coding** | Dùng Cursor/Copilot: Refactor 1 Spring service cũ → thêm structured logging (OpenTelemetry), viết test contract (Pact). Review code AI sinh: tìm bug logic, không chỉ syntax. | Copy-paste code AI mà không hiểu side-effect (transaction boundary, N+1 query). |
| 4 | **Security Practice** | Chạy OWASP ZAP/Dependency-Check trên project Spring Boot. Sửa 3 finding cao nhất (thường là: outdated lib, missing CSP header, SQLi tiềm ẩn qua JPA). Viết runbook "Cách update lib an toàn". | Bỏ qua finding "Low" — attacker chain các low thành critical. |
| 5 | **System Design Mini** | Vẽ diagram (Mermaid/Excalidraw) cho module bạn own: data flow, failure mode, retry/timeout/circuit breaker config. Viết 1 trang ADR cho config resilience. | Vẽ diagram "đẹp" mà không ghi *trade-off* (consistency vs latency). |
| 6 | **Product Thinking** | Ngồi 30' với PO/BA: hỏi "Feature X này giải quyếtmetric nào? Nếu không làm thì sao?". Viết 1 RFC nhẹ đề xuất gộp/hủy 1 task low-impact. | Nhận requirement mà không challenge. |
| 7 | **Communication/Portfolio** | Đăng 1 bài LinkedIn/Dev.to: "Cách tôi dùng Python + eBPF (hoặc scapy) detect anomalous traffic trong Spring Boot app" — kể *vấn đề, cách debug, lesson learned*. | Chỉ post certificate/badge. Không có narrative. |
| 8 | **Review & Plan** | Ôn lại: Skill nào còn gap lớn nhất? (VD: Kubernetes networking, eBPF, RAG evaluation). Lập kế hoạch 4 tuần tới. | Không có metric tiến độ (VD: "học Kubernetes" → "deploy HA cluster kind, config CNI Calico, debug CoreDNS fail"). |

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

| # | Bình luận (trích đầy đủ) | Tác giả / Votes / Insight | Nguồn (Link) | Tại sao đáng đọc |
|---|---|---|---|---|
| 1 | **"Lập trình thì cung quá nhiều dẫn đến ai có chuyên môn và kỹ năng bình thường ko nổi trội dễ bị thay thế. Chuyên ngành it mà mình thấy công việc luôn ổn định chỉ có kỹ sư kiến trúc hạ tầng hệ thống-quản trị hệ thống"** | @QuangVinh71192 / 1 vote / **8.5** | [Video: Xếp hạng chuyên ngành IT 2027](https://www.youtube.com/watch?v=MT8sREUTijw) | **Góc nhìn "bộ lọc thực tế" từ người trong nghề VN:** Khẳng định supply-demand thực: dev thuần dư thừa, infra/security khan hiếm. Trùng khớp 100% với số liệu video (An ninh mạng thiếu 644k). |
| 2 | **"Thiếu Robotics rồi, hệ thống IoT ứng dụng vào Robotics đó"** | @忍者だよう / 0 vote / **2.5** | [Video: Xếp hạng chuyên ngành IT 2027](https://www.youtube.com/watch?v=MT8sREUTijw) | **Nhắc nhở盲点 (blind spot) của video:** Video ranking bỏ qua Robotics/Embedded AI — mảng đang bùng nổ tại VN (VinFast, FPT, các startup robotics). Dev Java/Spring Boot muốn pivot sang embedded AI có đường đi rõ: ROS2 + Python + RTOS. |
| 3 | *(Không có bình luận insight_score ≥ 2 khác trong dataset)* | | | Dataset này thiên về video tổng hợp, thiếu thảo luận cộng đồng sâu (Reddit/TopDev/Techy). Khuyến nghị tự truy xuất: **TopDev Blog > "Lương IT 2024" comments**, **Reddit r/vietnamdev**, **TechYellow/Techy group** để lấy insight thực tế hơn. |

> English reference (Comment 1): > "Programming supply is too high -> anyone with average skills gets replaced. The only stable IT niche I see is System Architecture / System Administration." — @QuangVinh71192

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

| # | Nguồn | Loại / Region | Luận điểm chính | Góc nhìn nổi bật từ bình luận/chuyên gia | Lý do chọn |
|---|---|---|---|---|---|
| 1 | **[Xếp hạng các chuyên ngành IT nên theo trong năm 2027](https://www.youtube.com/watch?v=MT8sREUTijw)** (Gia Huy Code) | Video / **VN** | Ranking 7 ngành bằng data VN 2026: SW dev giảm 18%, fresher -26%, lương 8-14M; Cybersecurity thiếu 644k; AI Dev +84.7%. QA tách Manual (C) vs Auto (A). | Comment @QuangVinh71192 (insight 8.5): Infra/System Admin là "vua ổn định". Video có `expert_voice_score=1.5` (creator là dev kinh nghiệm). | **Nguồn VN duy nhất có data tuyển dụng thực + ranking minh bạch.** Cân bằng hype AI bằng số liệu thị trường nội địa. |
| 2 | **[Will AI Replace Engineers? The Survival Map for 2027 (Data)](https://www.youtube.com/watch?v=mQyHYKKPDBg)** (Circle with Saif) | Video / Global | 4 Zone map từ Indeed/Stanford/StackOverflow/METR/WEF: Zone 1 (Shrinking Coast - entry level), Zone 3 (Highlands - Senior+AI fluent rebound), Zone 4 (New Land - AI Engineering, Agents). 5 practical moves. | Không có comment trong dataset, nhưng video 자체가 `expert_voice_score=0` (data-driven, không opinion). Trích dẫn METR study: 84% dùng AI, 46% không tin. | **Cung cấp "bản đồ" toàn cảnh toàn cầu** để dev VN định vị: Đừng ở Zone 1, hãy leo Zone 3/4. 5 moves actionable: (1) AI fluency, (2) System design, (3) Domain depth, (4) Agent orchestration, (5) Communication. |
| 3 | **[Senior Software Engineer Is NOT a Promotion](https://www.youtube.com/watch?v=DPZbH48Yp8U)** (Andre Barrett) | Video / Global | Senior ≠ Mid-level + speed. Senior = khác job: check "right question", system risk, stakeholder alignment. "Doing more tickets won't get you there. Changing which tickets exist does." | `expert_voice_score=7.5` — Tác giả là Staff/Principal Engineer, nói từ góc độ hiring committee. | **Thay đổi mindset cốt lõi cho dev 3-5 năm kinh nghiệm VN.** Áp dụng ngay: tuần này hãy *hủy/gộp* 1 ticket thay vì làm 5 ticket. |
| 4 | **[OpenAI tiết lộ tiêu chí tuyển dụng: Biết viết code chưa đủ](https://news.google.com/rss/articles/CBMi_AFBVV95cUxQV09kMFg1TGZ4bENKT0E4TjV4d295MkpqRTh1bWluQWRJanQtQ3ZkaFJHZG1Jb3NRMVRIWDBmUFhEVzctN2Jfdy1KblJaTGdudnVWc2tJb05RcUpTSTFjdDRzTF9KQXdUOXNMcUkzWmMtM3lZR3NiTnlCa2xYbktqWFluM09tZFMza3laYXhvNXp6bHhUWFlKUGIyMjllQ1A4V3hLalVBX1JGZ3B2T1JmSVhtNkRFOUlQeHVTRE9uQWNqZ05hMkZtUFNDWlFoUTBRTjNXQklVUkZUYW9ESGlDU3IxaTByR2VJN2hYZ2k0TnBxVkpUZWRoUHYzOTk?oc=5)** (GenK.vn) | Article / **VN** | OpenAI tuyển: Product ownership, Taste, Judgment > Algorithm. "Cần người làm chủ sản phẩm". | Tin VN dịch từ nguồn gốc, `expert_voice_score=0` nhưng nội dung từ hiring bar của top AI lab. | **Tín hiệu mạnh nhất cho GCC/Product company VN:** Dev Java/Spring Boot muốn vào GCC (Google, Meta, Shopify VN...) hoặc unicorn nội địa phải chứng minh *product sense*, không chỉ LeetCode. |
| 5 | **[Why Strong Engineers Get Down-Leveled to Senior (Staff Behavioral Rubric)](https://www.youtube.com/watch?v=9Y_smMqDctU)** (ProdRescue Studios) | Video / Global | 6 rubric signals: Scope, Judgment, Influence, Outcome, Reflection, Communication. Simulation 600 loops: Unstructured STAR → 0% Staff, 53% down-level. 8-Part Leadership Framework → 98% Staff. | `expert_voice_score=3.0` — Hệ thống phỏng vấn Staff chuẩn Big Tech. | **Hướng dẫn cụ thể "làm gì để lên Staff"** thay vì "học gì". Dev VN target Staff/Principal (lương 150M+) phải tập *viết RFC, lead cross-team, mentor* — không chỉ code giỏi. |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP
*Không có mục dữ liệu nào với `is_major_incident = true` trong batch này. Bỏ qua mục 6.*