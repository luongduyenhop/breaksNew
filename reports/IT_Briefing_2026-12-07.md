📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.6bwwhfuenife)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Hai cực tuyển dụng: "Layoff lương cao" vs "Tuyển đông đảo nhưng đổi tiêu chuẩn".** Tin CafeF ghi nhận case dev 160 triệu/tháng bị sa thải, gánh nợ 40 triệu; ngược lại FPT "ngược sóng" tuyển 4.000 nhân sự trong bối cảnh thế giới cắt giảm 300.000. **Diễn biến:** Các tập đoàn lớn (FPT, Viettel, bank) đang chuyển dịch sang mô hình **AI Engineer / AI Agent Engineer / AI Automation Engineer** (theo TECH STORY), yêu cầu hiểu hệ thống + tận dụng AI tạo sản phẩm thực tế, không chỉ "viết code theo ticket".
- **Vai trò dev đang bị định nghĩa lại: Từ "chia task/chia role" sang "nắm nghiệp vụ + cả hệ thống".** Bình luận có `insight_score=12.0` (@khoihuongtram-z6h) trên kênh Tips Javascript nêu rõ: AI đã làm được 95-98% việc code, test (performance, security, e2e, UI/UX). Kỹ năng "đọc hiểu tài liệu >100 dòng", "hiểu business", "làm việc với người" trở thành rào cản vào nghề mới thay vì syntax.
- **Vibe Coding / Tự xây dựng hệ thống AI trên VPS giá rẻ trở thành kỹ năng sống còn.** Hai kênh Hỏi Dân IT & Tôi Đi Code Dạo (điểm liên quan ~58) hướng dẫn toàn bộ quy trình: VPS ($8-10/tháng) + Coolify (deploy) + n8n (workflow) + Hermes Agent (code/tổng hợp tin 24/7 qua Telegram) + WireGuard VPN. Đây là **kỹ năng "Full-cycle AI Engineer" thực chiến** – tự chủ infra, tự động hóa pipeline, không phụ thuộc SaaS đắt đỏ.
- **Cuối ngành / Rời ngành là thực tế đau đớn cho nhóm junior/mid không thích nghi.** Video "No Code | Rời ngành" (Tips Javascript) và các bình luận (`insight_score` 4.5, 2.0) phản ánh: áp lực cao, lương thấp, không phù hợp bản thân, nộp CV hàng tháng không hồi âm. Nhiều người chuyển sang làm tự do (freelance), KCN, hoặc nghề ngôn ngữ – **"đổi môn" không phải "đổi sân"**.

### Trên thế giới (và ý nghĩa với Việt Nam)
- **Bùng nổ AI Agent (50 triệu agent đã đăng ký trên Microsoft) nhưng tỷ lệ thất nghiệp IT chỉ 2.8% (Mỹ, 10/2026).** Video Brandon's Wall Street (relevance 74, expert 1.5) cho thấy: Agent tìm ra lỗi, nhưng **con người vẫn phải ký duyệt rollback**. **Ý nghĩa VN:** Doanh nghiệp VN sẽ triển khai agent nội bộ → Cần người *vận hành, giám sát, thiết kế guardrail cho agent* chứ không chỉ dev feature. Vai trò "Human-in-the-loop" thành vị trí then chốt.
- **Tuyển junior sụt giảm mạnh: Tỷ lệ tuyển entry-level Mỹ giảm 6% đầu 2026, CS grad thất nghiệp 7% (cao hơn trung bình) dù job posting tăng 15%.** Video Stick FinTech (expert 3.0) & Versatile (Should You Hire Juniors) đồng thanh: **Chỉ tuyển junior khi đã có senior mentor, test năng lực dùng AI chứ không test syntax.** **Ý nghĩa VN:** Sinh viên/Vừa ra trường VN cạnh tranh cực khốc. CV phải chứng minh: *Đã build được gì với AI (agent/workflow), hiểu CI/CD/infra cơ bản, đọc hiểu codebase legacy.*
- **Dịch chuyển địa chính trị việc làm: Ấn Độ sa thải 300k (outsourcing bị AI thay thế), Ireland tăng gấp 2-3 lần việc AI/Cyber/Data/Cloud.** Video Ireland Tech Market 2027. **Ý nghĩa VN:** Mô hình outsourcing thuần túy (code theo spec) của nhiều công ty VN đang rủi ro cao. Cần chuyển sang **Product mindset / R&D / AI Application Layer** để bám sát xu hướng Ireland/Global Capability Center.

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

### Kỹ năng cần học (Có nguồn chứng thực)
| Kỹ năng | Tại sao quan trọng | Nguồn / Bằng chứng |
| :--- | :--- | :--- |
| **Thiết kế & Vận hành AI Agent / Multi-agent Workflow** | Agent làm 95% code/test; dev thành "kiến trúc sư prompt + validator + business logic". | @khoihuongtram-z6h (insight 12.0); Hỏi Dân IT (series Claude Code, ComfyUI, n8n); Brandon's Wall Street (50M agents). |
| **Infra/DevOps "Lightweight" cho AI: VPS, Docker/Coolify, n8n, WireGuard, SSL, Reverse Proxy** | Tự host model, agent, workflow 24/7 giá rẻ ($10/tháng), không vendor lock-in, kiểm soát data. | Tôi Đi Code Dạo (relevance 58, full demo); Hỏi Dân IT (series vibe coding). |
| **Python cho AI/Automation/Security (FastAPI, LangChain/LangGraph, Nuclei, Semgrep, Scapy)** | Ngôn ngữ chung cho AI tooling, security scripting, backend agent. Bổ sung hoàn hảo cho Java backend. | Target persona + Hỏi Dân IT (Python/React/GPU); WP Rocket CVE context. |
| **Hiểu Business Logic & System Design (End-to-end)** | Kỹ năng hiếm nhất hiện nay theo senior dev: "Tìm hiểu nghiệp vụ cả hệ thống hình thành qua nhiều năm". | @khoihuongtram-z6h (insight 12.0): "ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ... hơi bị khó". |
| **Network Security & Vulnerability Management (Triage, Patching, Hardening, WAF, Log Analysis)** | CVE-2026-125812 (CVSS 9.8, exploited in wild) trên 5.6M WP sites cho thấy rủi ro supply chain/dependency thực tế. | Lemmy/SecurityWeek (is_major_incident=true, severity 11). |
| **Soft Skill: Giao tiếp, Mentor, Quản lý Stakeholder** | "Kỹ năng làm việc với mọi người xung quanh" – AI không thay thế được. | @khoihuongtram-z6h (insight 12.0). |

### Công nghệ: Xu hướng thật vs Hype
| Công nghệ | Đánh giá | Lý do |
| :--- | :--- | :--- |
| **n8n / Coolify / Claude Code / ComfyUI / FastAPI** | **Xu hướng THẬT (High Leverage)** | Được demo end-to-end trên 2 kênh VN lớn (Hỏi Dân IT, Tôi Đi Code Dạo) với chi phí gần 0, tái sử dụng cao. |
| **RAG / Fine-tuning LLM cục bộ** | **Cần chọn lọc (Hype nếu làm sai chỗ)** | Chỉ cần khi data riêng tư, latency thấp, chi phí token cao. Ưu tiên RAG + Agent routing trước. |
| **Kubernetes / K8s Operator** | **Quá nặng cho dev đơn lẻ/team nhỏ** | Coolify/Docker Compose trên VPS đơn giản hơn, đủ dùng cho AI agent workload. Chỉ học khi scale enterprise. |
| **Next.js / React / TypeScript** | **Cần biết (Frontend cho Admin/Internal Tool)** | Hỏi Dân IT dùng React cho UI quản lý agent/video. Không cần sâu niveau Frontend Senior. |

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cốt lõi (Từ cộng đồng senior VN/Global)
1.  **Từ "Task Executor" → "Problem Owner / System Thinker".** Đừng chờ ticket Jira. Hiểu *tại sao* feature đó tồn tại, *luồng data* chạy ra sao, *rủi ro* ở đâu. (Nguồn: @khoihuongtram-z6h insight 12.0).
2.  **Từ "Code bằng tay" → "Orchestrate AI + Verify Output".** Kỹ năng mới: Viết prompt hệ thống (system prompt), thiết kế eval/benchmark cho agent, review code AI như review PR của junior. (Nguồn: Brandon's Wall Street; Versatile "test how they use AI").
3.  **Từ "Specialist hẹp" → "T-shaped: Deep Java/Spring + Broad Python/AI/Infra/Sec".** Java Spring Boot vẫn là xương sống enterprise VN. Python/AI/Infra/Sec là "cánh tay thứ 2" để build tool, automate, audit security – **điểm khác biệt để không bị thay thế**.
4.  **Tư duy "Owner chi phí & Bảo mật"**: Tự host VPS, tự monitor log, tự vá CVE (như case WP Rocket) thay vì xin xỏ DevOps/Sec team.

### Kế hoạch hành động TUẦN NÀY (Cho Dev Java/Spring Boot đang học Python + Network Security)
| Thứ | Hành động cụ thể (Actionable) | Mục tiêu | Tránh gì |
| :--- | :--- | :--- | :--- |
| **2-3** | **Deploy 1 VPS ($5-10/tháng). Cài Coolify + n8n + WireGuard VPN.** Deploy 1 FastAPI service đơn giản: *Input: CVE ID → Output: Chi tiết CVE + Check version local (mock) → Gửi Telegram.* | Bắt tay ngay quy trình "Vibe Coding/Infra as Code" như Tôi Đi Code Dạo/Hỏi Dân IT. | Mua course, xem video mà không `git push` lên VPS. |
| **4** | **Phân tích CVE-2026-125812 (WP Rocket RCE).** Đọc advisory, diff patch. Viết 1 **Nuclei template** hoặc **Semgrep rule** detect pattern `LazyLoad`/`Self-host Google Fonts` config nguy hiểm. Chạy scan trên 1 site WP test local. | Biến knowledge security thành *tool tự động hóa* (Python/Go/YAML). Đây là portfolio weighty. | Chỉ đọc tin "WP hack", không hiểu root cause, không viết rule detect. |
| **5** | **Refactor 1 module Java Spring Boot hiện tại (hoặc project side) bằng cách dùng AI Agent (Claude Code/Cursor/Cline) full cycle:** Viết spec → Sinh code + Unit test + Integration test (Testcontainers) → Review chặt chẽ → Merge. Viết ghi chú: *Prompt dùng, chỗ AI sai, cách fix.* | Thực hành tư duy "Orchestrate & Verify". Tạo evidence cho CV: "Giảm 40% dev time cho module X nhờ Agent workflow". | Copy-paste code AI không hiểu, không test, không review security flaw (SQLi, Path Traversal). |
| **6-7** | **Viết 1 bài blog/note công khai (GitHub Pages/Dev.to/Viblo):** "Tự build AI Agent giám sát CVE trên VPS $10/tháng với n8n + Python + Nuclei". Chia sẻ lên nhóm dev VN. | Xây dựng *Personal Brand* "Dev biết AI + Infra + Sec". Thu hút referral/internal transfer. | Giữ knowledge riêng, không document, không share. |

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

### 1. @khoihuongtram-z6h — **Insight Score: 12.0** (Cao nhất toàn bộ dataset)
> **Video:** "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?" (Tips Javascript) — [Link](https://www.youtube.com/watch?v=gxIKlsOzq70)
> **Votes:** 14
> **Nội dung đầy đủ:**
> "Vấn đề là ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó, kĩ năng đó hình thành từ nhiều năm đi làm chứ ko phải một sớm 1 chiều, mà ngay cả khi ae muốn tìm hiểu thì cũng chưa chắc có cơ hội. Chuyện AI tự thiết kế, tự chạy test từ performance,security,e2e, uiux,... giờ là chuyên quá dễ dàng rồi, tùy ko đc 100% nhưng nó cũng làm dc 95-98% tùy vào cách ae setup + research. Chuyện lập trình viên ko cần code là chuyện trước mặt rồi, ko phải tương lại nữa, thế nên ae nên tập trung vào việc hiểu bussiness + hệ thống + kĩ năng làm việc với mọi người xung quanh. Với tình trạng mất não ko thể đọc tài liệu quá 100 dòng hiện nay thì thị"
> **Tại sao đáng đọc:** Đây là **manifesto của dev senior VN hiện nay**. Nó gạch bỏ hư cấu "AI chỉ hỗ trợ", xác lập thực tế: AI đã làm 95-98% technical execution. Rào cản vào nghề/đứng vững là **Business Acumen + Systems Thinking + Deep Focus + Human Skills**. Người đọc hãy in câu này ra dán trước mặt.

### 2. @thediamondleaf5111 — **Insight Score: 4.5**
> **Video:** "No Code | Rời ngành | Khi không còn lựa chọn..." (Tips Javascript) — [Link](https://www.youtube.com/watch?v=BuzXFUEiFr4)
> **Votes:** 13
> **Nội dung đầy đủ:**
> "Em mãi mới xin được 1 công việc IT trong 1 nhà máy lớn. Nhưng nó áp lực quá, và cũng không liên quan tới DEV ý. Nhưng bây giờ không có kinh nghiệm thì không thể nào xin được việc khác. Mặc dù em cũng đã nhận thấy bản thân mình không phù hợp với ngành này mà với ngành ngôn ngữ hơn. Bây giờ ngày nào đi tới chỗ làm cũng như 1 cực hình vậy."
> **Tại sao đáng đọc:** Góc nhìn **thực tế khắc nghiệt của Junior/Vừa ra trường VN**: Việc làm có (nhà máy, outsourcing) nhưng *sai bản chất* (không dev, áp lực cao, không lên skill). Cảnh báo: **Chọn job đầu đời (first job) sai = "scarring effect" 10 năm** (theo Stick FinTech). Phải chọn môi trường có mentor, có codebase thật, có tiếp xúc business.

### 3. @NguyênNguyễnVăn-m6e3o — **Insight Score: 4.5**
> **Video:** "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc..." (Tips Javascript) — [Link](https://www.youtube.com/watch?v=gxIKlsOzq70)
> **Votes:** 4
> **Nội dung đầy đủ:**
> "E nói thật chứ có kinh nghiệm kĩ thuật, năng lực,... Ở đâu cũng sống đc, chứ tại sao cứ phải suy nghĩ phải lm cho tư bản mới đc, như e làm tự do tháng đều đều trung bình cũng hơn 25 củ vừa lm vừa chơi, chưa kể sống ở nhà nông thôn nên chi phí sống vẫn dư giả chán, thấy nhiều người thất bại chỉ biết lắc đầu cười, ko phải cười họ thất bại, mà cười họ ko biết mình thất bại ở đâu rồi lấy cái lý do nào đó để tự nhủ cho cái thất bại của mình😅"
> **Tại sao đáng đọc:** Góc nhìn **Freelance/Remote/Rural Living** – một lối thoát thực tế cho dev VN bị kẹt lương/thuê. Nhấn mạnh: **Năng lực kỹ thuật thực (build được sản phẩm, tự tìm client) > Bằng cấp/Title công ty**. Phù hợp với kỹ năng "Vibe Coding + Self-hosted AI" ở phần 2.

### 4. @nguyennhatminh1875 — **Insight Score: 2.0**
> **Video:** "No Code | Rời ngành..." (Tips Javascript) — [Link](https://www.youtube.com/watch?v=BuzXFUEiFr4)
> **Votes:** 3
> **Nội dung đầy đủ:**
> "Rất đồng tình với quan điểm này. Thị trường IT giờ bão hòa và áp lực hơn xưa nhiều, sắp tới AI còn thay thế thêm nhiều đầu việc nữa. Nếu thấy không còn phù hợp thì mạnh dạn rẽ hướng hoặc đổi ngành khác là quyết định dũng cảm và thực tế, không việc gì phải tự ti hay xấu hổ."
> **Tại sao đáng đọc:** Xác nhận **xu hướng chung**: AI thay thế "đầu việc" (task-based roles). Quyết định "rời ngành" hoặc "chuyển sang AI Engineer/Tech Lead/Product" phải sớm, dựa trên nhận thức thực tế, không phải cảm xúc.

### 5. @hoidanit (Host Hỏi Dân IT) — **Insight Score: 2.0** (Nhiều bình luận)
> **Video:** Series "Tự Xây Hệ Thống Tạo Video Bằng AI Với Claude Code", "Đưa Kịch Bản Cho AI..." — [Link 1](https://www.youtube.com/watch?v=WiSSUVjvG8o), [Link 2](https://www.youtube.com/watch?v=rQ_0YkabIn4)
> **Nội dung đại diện:** "Thay vì đi tìm công cụ AI làm video, tại sao không tự xây dựng một công cụ của riêng mình? 👉 Vibe Coding từ số 0 dành cho người mới bắt đầu... Tự tin Code bằng AI với Git - Làm chủ mã nguồn khi lập trình cùng AI".
> **Tại sao đáng đọc:** **Người xây dựng chương trình đào tạo thực chiến nhất VN hiện nay** cho "Vibe Coding/AI Agent Engineering". Cam kết: *Code cùng AI nhưng LẬM CHỦ mã nguồn (Git), tự build infra, không phụ thuộc platform*. Đây là lối đi chính xác cho target persona.

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

| Ưu tiên | Nguồn | Loại / Khu vực | Luận điểm chính / Góc nhìn nổi bật | Lý do chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Tips Javascript: "Không thể những lập trình viên kiểu này mất việc..."** | [VN] Video (Relevance 53.5, Expert 1.5) | **Bình luận @khoihuongtram-z6h (Insight 12.0) là "Kim chỉ nam"**: AI làm 95-98% code/test. Dev phải chuyển sang hiểu Business + Hệ thống + Soft skills. | Điểm insight cao nhất toàn dataset. Nói thẳng vérité của senior dev VN. Bắt buộc đọc. |
| **2** | **Brandon's Wall Street: "50 Million AI Agents. 2.8% IT Unemployment."** | [Quốc tế] Video (Relevance 74, Expert 1.5) | 50M agents đã deploy (MS), 150k layoff 2026, nhưng unemployment 2.8%. **Agent finds problem, Human signs off.** Entry-level bị nén nhất. | Bối cảnh macro toàn cầu chính xác nhất. Giải thích tại sao VN (outsourcing) đau hơn:失去了 "sign off" role. |
| **3** | **Tôi Đi Code Dạo: "Dùng 1 con VPS nuôi AI Agent, VPN, n8n..."** | [VN] Video (Relevance 58.0) | **Hướng dẫn thủ công end-to-end**: VPS $8-10 → Coolify → n8n → Hermes Agent (Telegram) → WireGuard VPN. Chi phí = 2 ly trà sữa. | **Bài lab thực chiến** áp dụng ngay cho phần 3 (Tuần này). Tiết kiệm hàng trăm $ SaaS/tháng. |
| **4** | **Hỏi Dân IT: "[FULL] Tự Xây Hệ Thống Tạo Video Bằng AI Với Claude Code Từ A-Z"** | [VN] Video (Relevance 58.5) | Series "Vibe Coding từ 0": Python/React/Gpu → TTS → Voice Clone → STT → ComfyUI → Pipeline tự động. **Code cùng AI nhưng làm chủ Git.** | Hệ thống hóa kỹ năng "AI Application Engineer" full-stack. Phù hợp dev Java muốn mở rộng Python/AI. |
| **5** | **Stick FinTech: "Why Computer Science Grads Can't Get Hired"** | [Quốc tế] Video (Relevance 50.4, Expert 3.0) | CS Grad unemployment 7% > avg. Hiring up 15% nhưng chỉ cho Senior. **"Scarring effect" 10 năm** nếu first job sai. Junior hiring frozen. | **Cảnh báo dữ liệu cứng** cho sinh viên/Junior VN. Xác thực lý do phải "Senior-lite" từ ngày đầu. |
| **6** | **Lemmy/SecurityWeek: "Critical WordPress WP Rocket Vulnerability Exploited..."** | [Quốc tế] Article (Major Incident, Severity 11) | CVE-2026-125812, CVSS 9.8, RCE unauthenticated. 5.6M sites. Trigger qua feature LazyLoad/Google Fonts (default off nhưng bật phổ biến). **Exploited in wild days after patch.** | **Case study security thực tế** cho phần 6. Bài học: Supply chain risk, config hardening, triage speed. |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP

### Sự cố: **Critical WordPress WP Rocket RCE (CVE-2026-125812)**
- **Chi tiết kỹ thuật:** Plugin WP Rocket (>5.6 triệu site). Lỗi validation URL trong feature *LazyLoad for CSS background images* & *Self-host Google Fonts* (mặc định tắt nhưng thường bật). Attacker gửi crafted report → Site tải code attacker lưu thành file PHP → **Unauthenticated RCE (CVSS 9.8)**.
- **Trạng thái:** **Exploited in the wild** (khai thác thực tế) chỉ vài ngày sau patch. CVE năm 2026 → Rất mới, weaponized nhanh.
- **Quy mô:** 5.6M+ sites tiềm năng. Tác động: Full server takeover, supply chain attack qua shared hosting.

### BÀI HỌC NGHỀ NGHIỆP & HÀNH ĐỘNG TUẦN NÀY (Cho Dev Java/Spring + Python/NetSec)

| Lĩnh vực | Bài học & Kỹ năng bỗng đắt giá | Hành động cụ thể tuần này |
| :--- | :--- | :--- |
| **Vulnerability Management & Triage** | **Triage nhanh CVE Critical:** Khả năng đọc advisory, hiểu root cause (validation bypass), xác định surface attack (config features), check asset inventory "chúng ta có WP Rocket không?" trong 30 phút. | **Viết script Python (FastAPI CLI):** Input: Danh sách domain/server → Check `wp-content/plugins/wp-rocket/` version → So sánh với patched version (3.24.2+) → Output JSON/Telegram alert. Deploy lên VPS n8n schedule chạy hàng ngày. |
| **Hardening & Defense-in-Depth** | **Config Hardening > Patching:** Patch có thể chậm (staging, approval). Hardening ngay: Disable features không dùng (LazyLoad CSS BG, Self-host Fonts) qua `wp-config.php` hoặc `functions.php`; WAF rule block malicious payload pattern; Disable PHP execution in `/wp-content/uploads/`, `/wp-content/cache/`. | **Thực hành trên local WP (Docker):** 1. Cài WP Rocket vuln version. 2. Reproduce RCE (safe env). 3. Apply 3 hardening measures trên. 4. Verify exploit fail. **Ghi chép thành runbook Markdown** commit lên GitHub. |
| **Detection Engineering (Blue Team)** | **Viết Signature/Rule phát hiện exploitation:** Pattern: `POST /wp-json/wp-rocket/v1/...` với parameter `url` chứa `php://` hoặc external domain lạ. Log analysis: 404/200 trên endpoint API lạ, tạo file `.php` trong cache. | **Viết 1 Nuclei Template (`yaml`)** detect CVE-2026-125812 exploitation attempt. **Viết 1 Semgrep Rule** quét codebase PHP/WP project tìm pattern `wp_remote_get`/`file_put_contents` không validate URL. Chạy scan trên repo thật. |
| **Secure SDLC / DevSecOps** | **Dependency/Plugin Risk Management:** WP Rocket là premium plugin (không ở public repo). Cần quy trình: Inventory tất cả plugin/theme (free/premium) → Monitor vendor security mailing list / RSS → Auto-scan SBOM (Software Bill of Materials) cho WP site. | **Tích hợp vào n8n workflow:** RSS feed `wp-rocket.me/changelog` / `patchstack.com` → Parse version & security tag → So sánh với inventory local → Alert Telegram nếu có patch security. |
| **Career Positioning** | **Profile "Full-Stack Security-Aware Engineer":** Java Spring Boot (Backend Enterprise) + Python (Security Tooling/Automation) + Infra (VPS/Docker) + AI Agent (Auto-triage). **Rất hiếm, rất đắt.** | **Cập nhật CV/LinkedIn/GitHub:** Thêm project **"WP Rocket CVE-2026-125812 Automated Triage & Hardening Toolkit"** (Python + Nuclei + Semgrep + n8n + Runbook). Tag: `#VulnManagement` `#DevSecOps` `#Python` `#Automation`. |

> **English reference:**
> > "CVE-2026-125812 (CVSS score of 9.8)... exists because... the plugin did not sufficiently validate reported URLs during page optimization. An attacker could exploit the bug via a crafted report to cause the target site to download attacker-controlled content and save it as a PHP file... exploited in the wild days after patching." — *SecurityWeek / Lemmy (programming.dev)*

> **English reference:**
> > "Short answer: Yes, but fewer, later, and differently. Don't make a junior your first engineer, pair every junior with a senior who can teach, and test how they use AI, not whether they've memorized syntax." — *Versatile (Should You Still Hire Junior Developers?)*