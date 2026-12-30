📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.fak9q4lpw34t)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Thanh lọc âm thầm & sụt giảm mạnh vị trí Junior/Fresher**: Theo số liệu TopDev/TopCV/ITviec (trích dẫn trong video *Tôm Có Ô*), **gần 58% doanh nghiệp IT nói sẽ giảm tuyển người mới** (dữ liệu 2024-2025). Thị trường chuyển từ "thiếu người" sang "thừa Junior, thiếu Senior chất lượng". Video *Nghịch Lý* xác nhận thực trạng "sinh viên IT mới ra trường gặp nhiều khó khăn khi tìm việc".
- **Cực hóa lương & vai trò**: Báo cáo VnExpress (Google News VN) cho thấy **lương cấp quản lý giảm, nhưng lương người nhiều kinh nghiệm/chuyên sâu tăng**. Vị trí liên quan AI (AI Engineer, MLOps) có lương cao hơn ~1/3 so với dev truyền thống (*Tôm Có Ô*).
- **Tiêu chuẩn tuyển dụng nâng cấp "sinh tồn không AI"**: Các công ty VN bắt đầu áp dụng phỏng vấn live coding **không cho dùng AI** (xu hướng toàn cầu lấn át vào VN), ưu tiên кандидат đọc hiểu code, debug, kiểm chứng output thay vì chỉ "viết code nhanh" (*Khoa Chút*, *Inside Ayan's Mind*).

### Trên thế giới (và ý nghĩa với Việt Nam)
- **Tỷ lệ tuyển Junior sụt tới 4.5% tổng job posting** (Mehu,.data Anthropic/Indeed 2026). **Ý nghĩa VN**: Các công ty Outsource/Body-shopping VN (mô hình tương tự Ấn Độ - *ThinkPratap comment @user-te9yg8nl5h*) sẽ bị ép margin, buộc phải cắt giảm Fresher/Junior hoặc yêu cầu mức độ "senior hóa" ngay từ đầu.
- **Vai trò "Forward Deployed Engineer" (FDE) bùng nổ +1000%** (Mehu). **Ý nghĩa VN**: Đây là cầu nối giữa Kỹ thuật - Khách hàng - Sản phẩm. Dev VN muốn lên lương/bảo toàn việc **bắt buộc** rèn soft skill, hiểu business, triển khai on-prem/cloud cho client, không chỉ ngồi code feature.
- **Hồi phục tuyển dụng chậm, dự báo 2027+ mới bật lại** (Chavdar, Vibe Coding Dad - 20 năm kinh nghiệm). **Ý nghĩa VN**: Không chờ "thị trường tốt lại". Phải chủ động upskill theo hướng "AI-augmented Senior" hoặc "Domain Expert" ngay hôm nay.
- **Phỏng vấn "Dual-mode": Code có AI vs Code không AI** (Mehu, Inside Ayan's Mind). **Ý nghĩa VN**: Các Big Tech VN (FPT, Viettel, VNG, các startup AI) đang/bắt đầu áp dụng. Cần song song luyện 2 kỹ năng: Dùng AI để sản xuất nhanh + Code thuần tay để chứng minh nền tảng.

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

### Kỹ năng cốt lõi (Must-have) — có bằng chứng từ dữ liệu
| Kỹ năng | Tại sao quan trọng (Nguồn/Bình luận) | Mức độ ưu tiên |
| :--- | :--- | :--- |
| **Debugging, đọc code, kiểm chứng output (Control Output Quality)** | **"Junior cần skill control output quality thay vì code tay"** - *Comment @camtuanhuynh5670 (Insight 4.5, video Khoa Chút)*. AI viết code nhanh, dev phải là "người gác cổng" chất lượng. | **CAO NHẤT** |
| **Nền tảng CS/Cấu trúc dữ liệu/Thuật toán (Code không AI)** | Phỏng vấn live coding cấm AI đang thành chuẩn (*Inside Ayan's Mind*, *Mehu*). Khoa Chút (Senior SWE) chỉ định Tháng 1: "Củng cố nền tảng lập trình... không phụ thuộc AI". | **CAO NHẤT** |
| **Hiểu End-to-End Application Development & Business Logic** | "Không chỉ Coding, cần hiểu toàn bộ Application Dev, Business Understanding, Financial Logic, Client Comm" - *Nexora Verse (Expert 3.0)*. FDE role surge chứng minh điều này. | **CAO** |
| **System Design (tùy level)** | Junior: "Tạm thời uplift sau, ưu tiên impl code/output quality" (*@camtuanhuynh5670*). Mid/Sen: "Interview tập trung vào System Design, Problem Solving" (*@camtuanhuynh5670*). | **TRUNG BÌNH → CAO (theo level)** |
| **AI Engineering / RAG / Agent / Prompt Engineering** | Vị trí AI lương cao hơn 1/3 (*Tôm Có Ô*). "AI literacy with no job experience is as good as zero" (*Vibe Coding Dad comment @catharsis222*) → Cần project thực tế dùng AI giải quyết bài toán biz. | **CAO** |
| **Network Security / Infrastructure Hardening** | Sự cố HaloPSA 9.8 RCE (Xem Mục 6). Nhu cầu SecOps, DevSecOps, Incident Response tăng mạnh do mặt tấn công mở rộng. | **CAO (Đặc biệt cho persona bạn)** |

### Công nghệ cụ thể (Stack gợi ý)
- **Backend Core**: **Java/Spring Boot 3.x** (Virtual Threads, GraalVM native) — vẫn là xương sống Enterprise VN.
- **AI Integration**: **Python (FastAPI/LangChain/LlamaIndex)**, Ollama/vLLM để self-host LLM, Vector DB (Qdrant/Milvus/PgVector).
- **Infra/Observability**: **Docker, Kubernetes (CKA level cơ bản), Prometheus/Grafana, OpenTelemetry** — cần thiết cho FDE/Deploy on-prem.
- **Security Tooling**: **Wireshark, Nmap, Burp Suite, Trivy/Grype (Container scanning), Falco (Runtime security)** — phục vụ Network Security path.

> **Phân biệt Hype vs Thực tế**:
> - *Hype*: "Chỉ cần học Prompt Engineering là có việc", "No-code/Low-code thay dev". **Thực tế**: Prompt Eng là kỹ năng phụ, không phải nghề chính (*Vibe Coding Dad comment*).
> - *Thực*: **Forward Deployed Engineer**, **AI-augmented Senior Dev**, **Platform Engineer**, **Security Engineer** là 4 mũi nhọn tuyển dụng thực tế 2026-2027.

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cốt lõi (từ cộng đồng & chuyên gia)
1.  **Từ "Task Executor" → "Output Owner & Verifier"**: Không nhận task -> code xong -> push. Mới: Nhận task -> thiết kế -> dùng AI gen -> **Review chặt chẽ/debug/test** -> chịu trách nghiệm production. (*Khoa Chút, @camtuanhuynh5670*).
2.  **Từ "Code chạy được" → "Hệ thống vận hành ổn định, an toàn, có thể quan sát"**: Ưu tiên logging, tracing, error handling, security hardening ngay từ đầu. Sự cố HaloPSA cho thấy chi phí thiếu quan sát/hardening cực lớn.
3.  **Từ "Chuyên sâu 1 stack" → "T-shape: Sâu Java/Spring + Rộng Python/AI + Nắm Security/Infra"**: Mô hình FDE và "AI-augmented Dev" yêu cầu廣度 (breadth) để tự phục vụ end-to-end.
4.  **Bằng chứng > Bằng cấp/CV**: "Xây dựng bằng chứng năng lực" (Month 3 - *Khoa Chút*). GitHub có project thực tế (có CI/CD, test, docs, deployable) quan trọng hơn điểm GPA.

### Kế hoạch hành động 1 TUẦN cho Dev Java/Spring Boot đang học Python + Network Security
*(Áp dụng nguyên tắc 90 ngày của Khoa Chút & thực trạng thị trường)*

| Buổi | Hoạt động cụ thể | Mục tiêu định hướng |
| :--- | :--- | :--- |
| **Tuần này (Tuần 1/12 - Tháng 1 theo lộ trình)** | **Java Deep Dive (3h/ngày)**: Debug một bug phức tạp trong project cũ *không dùng Copilot*. Viết lại 1 module core dùng Virtual Threads + Structured Concurrency (JEP 453/480). Review code của peer (simulate "Control Output Quality"). | Củng cố "Nền tảng không phụ thuộc AI" - tiêu chí lọc Junior/Mid hiện nay. |
| | **Python & AI (2h/ngày)**: Xây dựng **1 RAG prototype nhỏ** (FastAPI + LangChain + Local LLM qua Ollama + PgVector) giải quyết bài toán nội bộ: *"Truy vấn tài liệu kỹ thuật dự án bằng ngôn ngữ tự nhiên"*. Có Dockerfile, unit test, logging. | Tạo "Bằng chứng" AI Engineering thực tế (không phải tutorial hello-world). Dùng cho Portfolio/GitHub. |
| | **Network Security Lab (2h/ngày - Cuối tuần 4h)**: **Phân tích CVE HaloPSA (Halo2Shell)**. Setup lab: Cài HaloPSA self-hosted (phiên bản lỗi) -> Quét bằng Nuclei/Trivy -> Thử exploit POC (môi trường隔离) -> Viết rule Snort/Suricata/Wazuh detect. Viết báo cáo 1 trang: Root cause, Impact, Mitigation, Detection. | Biến sự cố thực tế thành **project Security portfolio**. Rèn tư duy "Attacker -> Defender". |
| | **Soft Skill / FDE Mindset (30p/ngày)**: Viết 1 bài LinkedIn/Tiếng Việt tóm tắt bài học từ lab HaloPSA hoặc RAG prototype. Tag #Java #Python #Security #VNIT. Comment vào 3 bài post của Tech Lead/HR VN. | Xây dựng Personal Brand "Dev có tư duy bảo mật & AI", thu hút recruiter FDE/Security. |
| **TRÁNH TUYỆT ĐỐI** | - Chỉ đọc tutorial không gõ code. <br> - Học lan man công nghệ mới (Rust, Go, Next.js) khi Java/Python/Security chưa có project thực tế. <br> - Nộp CV hàng loạt không customize JD. <br> - Dùng AI generate CV/Cover letter không kiểm tra. | Tiêu tốn thời gian, không tạo ra "Bằng chứng năng lực". |

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

### 1. @camtuanhuynh5670 (Insight 4.5, 0 votes) — *Video: "2027: Nếu bây giờ tôi là junior IT..." (Khoa Chút)*
> **Nội dung đầy đủ**: *"bản chất của việc học system design là để HIỂU các system mình đã/đang làm, phải biết pros/cons của cách đó mà impl detail cho đúng nói đúng hơn là tùy theo level mà kéo cho đúng max thanh skill system architect, coding implement, control output quality hay soft skill... bla bla với junior thì impl code mới là thứ quan trọng nhất, nhưng đã được AI giải quyết nhanh gọn, nên bây giờ junior cần skill control output quality thay vì code tay, còn system design TẠM THỜI uplift sau, chứ không phải không quan trọng. còn với senior thì sẽ cần skill khác, hầu hết trong buổi interview vị trí senior (thậm chí mid level) cũng sẽ tập trung vào system design, và problem solving, chứ hầu như ít khi hỏi detail..."*
> **Link**: `https://www.youtube.com/watch?v=TaTvXKHtxeM`
> **Tại sao đáng đọc**: **Phân tầng rõ ràng skill theo Level trong kỷ nguyên AI**. Xoá tan tư duy "Junior phải học System Design ngay" (lừa đảo khóa học). Đặt "Control Output Quality" làm kỹ năng sống còn cho Junior/Mid — đây là định hướng học tập hành động nhất trong toàn bộ dữ liệu.

### 2. @user-te9yg8nl5h (Insight 4.5, 6 votes) — *Video: "AI resulting Mass Layoffs..." (ThinkPratap)*
> **Nội dung đầy đủ**: *"Sir do you think the Indian IT employee survives the Indian IT business model in the age of AI. The Indian IT business model was build on cheap labour doing redundant task that American developers didn't want to do and now with AI those services are no longer required. The Indian IT firms like Wipro, TCS and Infosys might survive this by firing people left and right and changing the business model. But the chain of command for Indian IT employees of doing engineering for 4 years, doing 2 years internship for in these companies and than moving on to real careers are now gone so what now for those who want to stay in IT what is the real path left"*
> **Link**: `https://www.youtube.com/watch?v=xpMPwsgJZZQ`
> **Tại sao đáng đọc**: **Cảnh báo trực diện cho mô hình Outsource/Body-shopping tại VN**. VN đang đi theo model Ấn Độ (cheap labor, redundant tasks). AI triệt tiêu chính mô hình này. Bình luận đặt câu hỏi sinh tử: "Con đường thực sự còn lại là gì?" — Buộc dev VN phải định vị lại: lên value chain (Product/FDE/Specialist) hoặc chịu rủi ro bị thay thế.

### 3. @MkVic-w2i (Insight 4.5, 49 votes) — *Video: "AI Layoffs Are Real!" (Inside Ayan's Mind)*
> **Nội dung đầy đủ**: *"After spending two decades in IT, I was recently laid off in Melbourne, partly due to the impact of AI. It has made me reflect on how the industry is changing and how I can secure my next opportunity in Australia. AI is transforming everything, and I’m now also considering starting my own business. I’m trying to figure out where to begin and how to take the first steps."*
> **Link**: `https://www.youtube.com/watch?v=zWS9jjr7VFI`
> **Tại sao đáng đọc**: **Góc nhìn 20 năm kinh nghiệm (Senior/Architect level) bị layoff do AI**. Chứng minh "kinh nghiệm năm" không còn khiên chắn. Người này phải *pivot sang kinh doanh/tự chủ* — minh chứng cho tư duy "Owner/Entrepreneur" mà Vibe Coding Dad & Nexora Verse khuyên.

### 4. @NguyễnThành-w1f8c (Insight 5.0, 2 votes) — *Video: "2027: Nếu bây giờ tôi là junior IT..." (Khoa Chút)*
> **Nội dung đầy đủ**: *"Dạ vậy với em là sinh viên năm 3,em muốn theo java backend thì cần học những gì để có thể intern được ạ"*
> **Link**: `https://www.youtube.com/watch?v=TaTvXKHtxeM`
> **Tại sao đáng đọc**: **Insight_score 5.0 cao nhất tập dữ liệu**. Thể hiện nhu cầu cụ thể, gấp gáp của đối tượng mục tiêu (Sinh viên Java Backend). Video Khoa Chút (Expert 4.5) được thiết kế trả lời chính câu hỏi này qua lộ trình 90 ngày.

### 5. @lmhieu2406 (Insight 2.0, 1 vote) — *Video: "2027: Nếu bây giờ tôi là junior IT..." (Khoa Chút)*
> **Nội dung đầy đủ**: *"Em đang làm bên tự động hoá nên không rõ tình hình thực tế của anh em SWE có thực sự tệ đến vậy không ạ? Em cũng đang có ý định chuyển sang SWE nên đọc mà hơi hoang mang. Trong khi đó, mấy đứa bạn em vẫn làm vlog daily, cảm giác công việc và cuộc sống khá ổn. Không biết nghịch lý này được lý giải thế nào, mong mọi người chia sẻ thêm ạ!"*
> **Link**: `https://www.youtube.com/watch?v=TaTvXKHtxeM`
> **Tại sao đáng đọc**: **Phản ánh "Nghịch lý lọc bong" (Survivorship Bias) trên mạng xã hội**. Những người còn việc, lương ổn (thường Senior/Specialized) vlog vui vẻ. Người mất việc, Fresher, Automation engineer muốn chuyển sang SWE thì "hoang mang". Cảnh báo: **Đừng tin cảm xúc mạng xã hội, hãy tin dữ liệu tuyển dụng & kỹ năng cứng**.

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

| # | Nguồn | Loại / Khu vực | Luận điểm chính & Góc nhìn nổi bật | Lý do chọn |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[Khoa Chút] 2027: Nếu bây giờ tôi là junior IT, 90 ngày tới tôi sẽ làm gì?** | Video **[VN]** `expert_voice: 4.5` | **Lộ trình 90 ngày hành động**: Tháng 1: Nền tảng/Debug/no-AI. Tháng 2: Hackathon/CTF/Pressure. Tháng 3: Portfolio/Bằng chứng. **Góc nhìn**: Senior SWE phân tích bằng dữ liệu Stanford/Anthropic/TopCV. | **Nguồn VN uy tín nhất, có lộ trình cụ thể, expert_voice cao nhất**. Trả lời trực tiếp câu hỏi @NguyễnThành-w1f8c. |
| **2** | **[Tôm Có Ô] AI có lấy mất việc của dân IT Việt Nam? Số liệu 2023–2026 và dự đoán 2027** | Video **[VN]** `relevance: 62.6` | **Số liệu thực tế VN**: 58% firm giảm tuyển fresher, AI roles lương +33%, 4 dự đoán 2027. **Góc nhìn**: Dân số liệu, không cảm xúc, trích nguồn TopDev/TopCV/ITviec/Vieclam24. | **Cập nhật thị trường VN mới nhất (dữ liệu Q1-Q2/2025)**, nền tảng cho mọi quyết định lương/tuyển dụng. |
| **3** | **[mehu] How to Survive the Tech Job Market in 2026 (4.5% Junior Roles & AI Hiring Reality)** | Video **[GLOBAL]** `relevance: 66.9` | **Số liệu cứng**: Junior chỉ 4.5% posting. FDE role +1000%. Dual-mode interview. 4 bước sinh tồn. | **Dữ liệu toàn cầu (Anthropic/Indeed) ảnh hưởng trực tiếp VN**. Chỉ ra vai trò mới (FDE) dev VN có thể nhắm. |
| **4** | **[Vibe Coding Dad] I've Been on Both Sides of Layoffs. 2027 Will Be Worse.** | Video **[GLOBAL]** `relevance: 66.0` | **Góc nhìn 20 năm exp**: 2027 tệ hơn 2026. 3 trend: AI Agents, Specialized Generalist, Human-centric skills. Kỹ năng cược: AI Literacy + Domain + Soft skills. | **Expert voice thực chiến (hired/fired दोनों)**. Cảnh báo thực tế, không hype. Khuyến nghị "Specialized Generalist" phù hợp persona Java+Python+Sec. |
| **5** | **[Nghịch Lý] Làn Sóng Thất Nghiệp Ngành IT: Vì Sao Dân Lập Trình Ngày Càng Khó Kiếm Việc?** | Video **[VN]** `relevance: 71.0` | **Phân tích hệ thống**: AI thay đổi nghề, layoff, Junior/Fresher khổ nhất, "Nghịch lý doanh nghiệp". | **Góc nhìn truyền thông VN**, dễ hiểu, tổng hợp tốt các đau đau market VN. Tốt để chia sẻ cho peer/mentor. |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP

### Sự cố: **HaloPSA Self-Hosted RCE (Halo2Shell) — CVSS 9.8, Active Exploitation**
- **Chi tiết**: Ngày 29/12/2026 (KST), chuỗi exploit công khai **Halo2Shell** (chưa có CVE, đánh giá 9.8 Critical) cho phép **tấn công unauthenticated lấy quyền SYSTEM** trên server self-hosted của HaloPSA (platform PSA cho MSP). HaloPSA đã hạ toàn bộ hosted client ngày 27/12, patch hosted xong 28/12, nhưng **cảnh báo instance self-hosted chưa patch trước 08:00 UTC 28/12 bị khai thác thực tế** (Huntress quan sát từ 3 IP). Blackboard cũng xác nhận outage do breach SSO.
- **Quy mô ảnh hưởng**: Toàn bộ MSP dùng HaloPSA self-hosted (hàng nghìn công ty dịch vụ CNTT quản trị toàn cầu). Tại VN: Các MSP, System Integrator, đội IT nội bộ hosting PSA tự quản đều ở nhóm rủi ro cao.

### BÀI HỌC NGHỀ NGHIỆP & HÀNH ĐỘNG TUẦN NÀY (Cho Dev Java/Spring + Python + NetSec)

| Kỹ năng/Nhu cầu bỗng đắt giá | Hành động cụ thể tuần này |
| :--- | :--- |
| **1. Asset Discovery & Vulnerability Management (Tự động hóa)** | **Viết script Python** dùng `python-nmap` / `httpx` / `nuclei` (template `cves/2026/halopsa-rce.yaml` hoặc tự viết) để **quét toàn bộ subnet nội bộ/tường lửa** tìm HaloPSA self-hosted chưa patch. Output: CSV/JSON -> Import vào Jira/GitLab Issue tự động. |
| **2. Container/Infra Hardening & Runtime Security** | **Lab**: Deploy HaloPSA lỗi trong Docker/K8s local. Cài **Falco** / **Tracee** viết rule detect: `proc.name=halopsa AND proc.cmdline contains "exploit_pattern"`. Hiểu **Runtime Security > Static Scanning** (vì exploit 0-day, không có signature). |
| **3. Incident Response (IR) Playbook cho Supply Chain/PSA** | **Viết 1 trang Runbook (Markdown)**: *Phát hiện PSA bị compromise -> Cách ly network -> Thu thập memory dump (Volatility/Limelight) -> Kiểm tra log SSO/Auth -> Rotate mọi secret/key -> Restore từ backup sạch -> Report CISO/Client*. Đặt trong repo `security-playbooks`. |
| **4. Secure Software Supply Chain (SBOM/Signing)** | Tích hợp **Syft/Grype** vào CI/CD pipeline Java (Maven/Gradle) & Python (pip/poetry) project cá nhân. Ký image bằng **Cosign/Sigstore**. Hiểu: HaloPSA là vendor software — dev cần biết **verify provenance** trước khi deploy. |
| **5. Network Segmentation & Zero Trust Lab** | Dùng **WireGuard/Tailscale** + **Linux nftables/eBPF (Cilium)** chia nhỏ network: `mgmt`, `app`, `db`, `psa`. Chặn lateral movement từ PSA server bị hack. Document config làm portfolio **Network Security Engineer**. |

> **Tóm gọn**: Sự cố này biến **"Network Security/Incident Response/DevSecOps"** từ "nice-to-have" thành **"must-have chứng minh được"** cho dev muốn làm Senior/FDE/Security tại VN. Hãy biến lab HaloPSA này thành **1 project GitHub công khai** (README chi tiết: Recon -> Exploit -> Detect -> Mitigate -> Harden) — đây là "Bằng chứng năng lực" đắt giá nhất Tháng 3 theo lộ trình Khoa Chút.