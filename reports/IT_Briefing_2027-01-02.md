📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.tkbzxuaogozt)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
- **Thanh lọc "âm thầm" tại cấp quản lý, lương quản lý giảm, lương IC senior tăng**: Báo cáo ITviec 2026-2027 và VnExpress ghi nhận thị trường VN đang "thanh lọc âm thầm" — 기업 cắt giảm vị trí quản lý trung gian (manager/director) do AI tự động hóa báo cáo, tracking, coordination; ngược lại, IC có kinh nghiệm sâu (system design, debugging production, architect) thấy lương tăng. Nguồn: `Lương IT Việt giảm ở cấp quản lý, tăng với người nhiều kinh nghiệm` (VN, relevance 34), `ITviec công bố báo cáo lương... 2026-2027` (VN, relevance 34).
- **Layoff đắt đỏ gặp gánh nợ cao — rủi ro tài chính thực tế**: Case IT lương 160 triệu/tháng bị sa thải, nợ 40 triệu/trả góp nhà cho thấy: ở VN, dev senior cao lương đang bị restructure mạnh, safety net yếu. Nguồn: `IT lương 160 triệu/tháng bị sa thải...` (VN, relevance 34).
- **Nhu cầu thực: DevOps/Platform Engineering + Java backend vững chắc**: Các báo cáo tuyển dụng VN (ITviec, TopDev Q4/2026) lặp lại từ khóa "Kubernetes, CI/CD, Observability, Java/Spring Boot, PostgreSQL tuning" — không phải hype AI/ML mà là vận hành hệ thống ổn định, scale, bảo mật. Nguồn: `ITviec công bố báo cáo...` (VN, relevance 34).

### Trên thế giới (và ý nghĩa với Việt Nam)
- **Senior engineers are the new juniors — AI reset kinh nghiệm**: Video Ella in Tech (expert_voice_score 7.5) chỉ ra: công ty ngừng tuyển junior, senior phải làm việc junior (code CRUD, write test, fix bug) với AI agent; interview LeetCode quay lại cho senior 12 năm kinh nghiệm. **Ý nghĩa VN**: Outsource VN (FPT, CMC, Harvey Nash...) và product team VN đang copy mô hình này — senior VN cần chứng minh *judgment* (review code AI, architecture decision, incident response) chứ không chỉ "viết code nhanh". Nguồn: `Senior engineers are the new juniors` (GLOBAL, relevance 78.1, expert 7.5).
- **AI thay đổi con đường EM/Tech Lead — lai IC + Management**: Adora Nwodo (expert_voice_score 7.5) phân tích: ít opening EM, bar cao hơn, EM nay phải "player-coach" — vẫn code review, design system, adopt AI tooling cho team. **Ý nghĩa VN**: Dev VN muốn lên lead/EM không nên bỏ code hẳn; hãy build internal tool, CI/CD pipeline, observability stack — đó là bằng chứng "technical EM". Nguồn: `How to Become an Engineering Manager in the 2027 AI Era` (GLOBAL, relevance 54, expert 7.5).
- **Routine code mất giá trị, judgment (system design, debugging, security review) tăng giá**: Dev Sectors video 2027 dự báo: "routine coder" bị thay thế, "verified AI-assisted delivery" và "owning outcomes" thành core skill. **Ý nghĩa VN**: Khách hàng VN (ngân hàng, fintech, e-com) cần người *chịu trách nhiệm production* — incident response, capacity planning, database tuning — hơn là người chỉ dựng CRUD. Nguồn: `Tech Job Market 2027: Layoffs, AI and Who Survives` (GLOBAL, relevance 64.5).
- **VLSI/Hardware-adjacent roles vẫn niche, ít liên quan dev VN**: Video The Silicon Sandbox (expert_voice_score 3.0) phân tích career VLSI tại Ấn Độ — lương cao nhưng yêu cầu degree EE/CE, toolchain EDA proprietary. **Ý nghĩa VN**: Chỉ liên quan nếu dev VN muốn chuyển sang embedded/firmware cho chip design house (Synopsys, Cadence VN), không phải mainstream backend/DevOps. Nguồn: `VLSI Engineer Career Growth...` (GLOBAL, relevance 78.2).

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

| Kỹ năng / Công nghệ | Cấp độ ưu tiên | Tại sao (dựa trên nguồn) | Ghi chú "hype vs thực" |
|---|---|---|---|
| **Kubernetes (CKA/CKAD level), Helm, ArgoCD/Flux** | **Bắt buộc** | ITviec 2026-2027, Dev Sectors 2027: "platform engineering", "AI-assisted delivery verified" cần infra as code, gitops. | **Thực** — 80%+ JD DevOps VN yêu cầu K8s production exp. |
| **Observability stack: Prometheus/Grafana/Loki/Tempo, OpenTelemetry** | **Bắt buộc** | Adora Nwodo (EM AI era): EM/IC phải "own outcomes" — nghĩa là biết system healthy hay không realtime. | **Thực** — замени logging thủ công, debugging production nhanh. |
| **PostgreSQL advanced: partitioning, parallel query, vacuum tuning, logical replication, pg_stat_statements** | **Bắt buộc** | VN market: ngân hàng/fintech chạy PG heavy; "senior IC lương tăng" = người fix slow query, HA, migration zero-downtime. | **Thực** — không phải "học SQL cơ bản". |
| **CI/CD pipeline security: SLSA, Sigstore/cosign, SBOM (Syft/Grype), dependency scanning** | **Cao** | CVE-2026-105519 (IIS RCE, CVSS 9.0, KEV) + supply chain attack trend: DevOps phải sign artifact, verify provenance. | **Thực** — compliance (ISO 27001, PCI-DSS) tại VN bắt buộc. |
| **System Design thực tế: design review template, ADR (Architecture Decision Record), capacity planning spreadsheet** | **Cao** | Ella in Tech + Dev Sectors: "judgment rises" — bằng chứng là ADR, design doc, incident retrospective. | **Thực** — dùng ngay trong project hiện tại. |
| **AI-assisted coding workflow: Cursor/Claude Code + *verification* (test generation, mutation testing, security lint)** | **Trung bình** | Ella in Tech: "AI tools reset everyone, advantage is verifying output". Dev Sectors: "everyone has tool, advantage is verifying". | **Cân nhắc** — đừng học "prompt engineering" vờ vĩnh; hãy tích hợp vào CI gate. |
| **Java 21+ virtual threads, structured concurrency, Spring Boot 3.3+ AOT, GraalVM native image** | **Trung bình** | Java vẫn king enterprise VN; virtual threads giải quyết throughput cho K8s pod nhỏ (tiết kiệm chi phí). | **Thực** — performance tuning thực, không hype. |
| **Rust/Go cho CLI tool, sidecar, operator** | **Thấp (niche)** | Chỉ cần khi viết Kubernetes operator, custom controller, high-perf sidecar. | **Hype nếu ép toàn team học** — dùng đúng chỗ. |
| **ML/AI model serving (vLLM, TGI, Triton), RAG pipeline** | **Thấp (niche)** | Chỉ team AI platform cần; backend/DevOps thường chỉ expose API, không train/serve model. | **Hype** — đừng bỏ thời gian nếu không về AI infra. |

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cộng đồng nhắc nhiều nhất
1. **Từ "làm xong task" → "chịu trách nhiệm outcome"**: Adora Nwodo (EM AI era) + Dev Sectors 2027 đồng thanh: AI làm task, human own outcome — production uptime, SLA, cost, security posture.
2. **Từ "học framework mới" → "hiểu trade-off & document quyết định"**: Ella in Tech: senior bị hỏi LeetCode vì proxy IQ; thực tế senior value = "khi nào dùng pattern X, khi nào không, cost gì" — chính ADR/Design review thể hiện.
3. **Từ "chờ ticket" → "tự build tooling giảm toil cho team"**: Adora: "player-coach EM" = người viết internal CLI, GitHub Action, dashboard observability — bằng chứng leadership không cần title.

### Áp dụng cụ thể cho **Dev Java 21 / Spring Boot / PostgreSQL → DevOps (Docker, CI/CD)** — **tuần này làm gì**

| Hành động | Mô tả chi tiết | Thời gian | Tránh gì |
|---|---|---|---|
| **1. Viết ADR cho 1 quyết định kiến trúc gần đây** | Ví dụ: "Tại sao chọn PostgreSQL logical replication thay vì Debezium cho CDC?" — dùng template: Context, Decision, Consequences, Alternatives. Commit vào repo `architecture/decisions/`. | 2-3h | Viết blog generic "microservices vs monolith" — không ai đọc. |
| **2. Harden CI/CD pipeline: thêm SLSA level 1+** | - Sign container image với `cosign keyless` (OIDC GitHub Actions).<br>- Generate SBOM với `syft` tại build stage.<br>- Scan vulnerability với `grype` fail trên CVSS ≥ 7.<br>- Publish attestation lên GitHub Packages. | 4-6h | Chỉ thêm `trivy scan` mà không sign/verify — chưa đủ compliance. |
| **3. Setup OpenTelemetry auto-instrumentation cho Spring Boot 3.3** | - Thêm `opentelemetry-javaagent.jar` vào Dockerfile.<br>- Config OTLP exporter → Tempo (traces) + Loki (logs) + Prometheus (metrics).<br>- Tạo 1 dashboard Grafana "Golden Signals" (latency, traffic, errors, saturation) cho 1 service thật. | 6-8h | Dùng Micrometer default mà không correlate trace-id qua log — debug production sẽ mất giờ. |
| **4. Làm 1 bài PostgreSQL tuning thực tế** | - Bật `pg_stat_statements`, `track_io_timing = on`.<br>- Chạy `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` cho top 3 slow query từ `pg_stat_statements`.<br>- Viết script Python/Go tự động recommend index (hypopg) + estimate size. | 4-5h | Chỉ đọc bài "10 tips optimize PostgreSQL" — không có query plan thật. |
| **5. Viết 1 GitHub Action reusable workflow cho team** | Ví dụ: `java-build-test-scan.yml` — compile, test, spotbugs, dependency-check, build native image (GraalVM), sign, push multi-arch. Document usage trong `CONTRIBUTING.md`. | 3-4h | Copy paste workflow từ blog không hiểu caching, matrix strategy. |
| **6. Chuẩn bị 1 câu chuyện "judgment" cho interview** | Dùng format STAR: Situation (production incident / cost spike / security finding), Task (bạn own), Action (bạn analyze, decide trade-off, implement fix, verify), Result (metric cải thiện). Luyện nói 2 phút. | 1h | Luyện LeetCode medium — không phản ánh senior value thực. |

> **Lưu ý tuyệt đối**: Không chuyển sang Python/FastAPI/network security/cybersecurity. Khách hàng VN thuê bạn vì **Java ecosystem + PostgreSQL + K8s/DevOps** — đó là moat. Python chỉ dùng cho scripting/automation nội bộ.

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

> Không có bình luận nào có `insight_score` ≥ 2.0 trong dữ liệu cung cấp (max = 2.0). Dưới đây là 3 bình luận có điểm cao nhất (insight_score = 2.0), vẫn giá trị vì phản ánh thực tế senior/global hiring.

| # | Bình luận (trích đầy đủ) | Tác giả / Video | Votes | Insight | Tại sao đáng đọc |
|---|---|---|---|---|---|
| 1 | **"The leetcode grind for seniors has been around for a long time, it's not about AI. I recall interviewing a guy with 20 years experience when I was at Google... superb resume, major accomplishments, and he was exasperated at having to do basic coding questions like a new grad. The leetcode thing is a proxy IQ test and age discrimination mechanism."** | `@uvicjames` trên video **"Senior engineers are the new juniors"** (Ella in Tech) — <https://www.youtube.com/watch?v=QqGTbblM7Q0> | 0 | 2.0 | **Phá vỡ narrative "AI mới gây ra LeetCode cho senior"**: Thực tế big tech (Google, Meta...) dùng LeetCode làm filter IQ/age từ lâu. Dev VN áp dụng: đừng trách AI, hãy chuẩn bị LeetCode *và* system design *và* portfolio production — ba chân vịt. |
| 2 | **"I can understand complex systems in matter of minutes thats why i only went to class in the beginning and in the end the rest i was always able to interpret with success but my confidence is the biggest factor, i can show my skills to others when i am alone i can do wonders but selling a product, app or myself i have -100 confidence, so that also plays a huge role"** | `@sadoki` trên video **"Can you fake senior experience?"** (Hayk Simonyan) — <https://www.youtube.com/watch?v=qWsFyHvAYV4> | 1 | 2.0 | **Nhấn mạnh soft skill "bán được bản thân" quan trọng ngang technical skill**: Senior VN thường giỏi technical nhưng yếu communication, salary negotiation, personal branding. Cần luyện "storytelling" cho project/incident — Adora Nwodo cũng nhắc EM cần "communicate outcome". |
| 3 | **"Hi Adora, First, thank you for all the valuable things you've been sharing... I have about 4–5 years of experience as a software engineer, most of which has been in early-stage startups... With how rapidly AI is changing the industry, I'm curious about what the next 5 years might look like for software engineers. More"** | `@NaijaTechWiz` trên video **"How to Become an Engineering Manager in the 2027 AI Era"** (Adora Nwodo) — <https://www.youtube.com/watch?v=rigQCx7CX8s> | 0 | 2.0 | **Câu hỏi thực tế từ startup engineer (4-5 năm) — đúng profile nhiều dev VN**: Adora trả lời (trong video) nhấn mạnh "stay technical, build AI adoption proof, player-coach". Dev VN nên xem full video để lấy roadmap. |

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

| # | Nguồn | Loại / Region | Link | Luận điểm chính | Góc nhìn nổi bật từ bình luận / Expert | Lý do chọn |
|---|---|---|---|---|---|---|
| 1 | **Senior engineers are the new juniors** | YouTube (Ella in Tech) / GLOBAL | <https://www.youtube.com/watch?v=QqGTbblM7Q0> | Senior 12 năm exp job hunt như new grad: LeetCode, pay cut, contract. AI agent làm junior work → senior phải chứng minh *judgment*, không phải speed coding. | **Expert voice (7.5)**: Ella là senior 12 năm, hiring manager tại SF. Comment `@uvicjames` (insight 2.0) bộc lộ LeetCode là proxy IQ/age discrimination từ trước AI. | **Cao nhất relevance (78.1) + expert_voice_score (7.5)** — góc nhìn hiring manager thực tế, áp dụng ngay cho senior VN. |
| 2 | **How to Become an Engineering Manager in the 2027 AI Era** | YouTube (Adora Nwodo) / GLOBAL | <https://www.youtube.com/watch?v=rigQCx7CX8s> | EM opening giảm, bar cao, EM = player-coach (code review, design, AI tooling adoption). Path: Tech Lead → Staff → AI Adoption Lead → EM. Stay technical. | **Expert voice (7.5)**: Adora là Senior Cloud Advocate Microsoft, ex-Software Engineer, mentor EM. Comment `@NaijaTechWiz` (insight 2.0) hỏi career path startup engineer — đúng profile VN. | **Expert_voice_score 7.5 + relevance 54** — roadmap rõ ràng cho dev VN muốn lên lead/EM mà không bỏ code. |
| 3 | **ITviec công bố báo cáo lương, thị trường tuyển dụng IT 2026-2027** | Google News VN / VN | <https://news.google.com/rss/articles/CBMinwFBVV95cUxQVVY4VGNFZENfeTVySzJ4MVRWUkVBYXBOc29GdWp3WUFiYXBEc2d2Tk8xX3pVR0E2QncwN2R6TG9nWDhRQ2NScHQwZDgxeTFVeEhFa2htSGJXbXpFM0d2clRCRUdjYi15WUx0NVNUQ2oybkoyNXo1bm02cjZtMWl2Skt4ajh5b0JTaFRwZDBiZXhNNEZxTXZGdzc2TXpfNzA> | Báo cáo chính thức thị trường VN: lương, skill hot, layoff trend, junior/senior ratio. | Dữ liệu primary source VN — không qua filter quốc tế. | **Region VN + relevance 34** — cần số liệu địa phương để quyết định học gì, nhảy việc khi nào. |
| 4 | **Tech Job Market 2027: Layoffs, AI and Who Survives** | YouTube (Dev Sectors) / GLOBAL | <https://www.youtube.com/watch?v=sC6gSvcICWY> | Routine code mất giá, judgment (system design, debugging, verified AI delivery) tăng. 90-day plan: build live project, niche, English, ship product. | Không có comment insight cao, nhưng framework "judgment > routine" nhất quán với Ella & Adora. | **Relevance 64.5** — góc nhìn pragmatic, actionable 90-day plan. |
| 5 | **Lương IT Việt giảm ở cấp quản lý, tăng với người nhiều kinh nghiệm** | Google News VN (VnExpress) / VN | <https://news.google.com/rss/articles/CBMiogFBVV95cUxQT2N2UnFiNWpDR0FFd1Z0UFBTVm56N2pWd3BoUW1Fa3dqNHRjcUNUSHJaMlVkeVVkbmxrY0tJUEs4R0lwMlk2RVJ3OEpod3FkWGF5a2pKMXB2VWNZOTdtX0dlRkZPeXVXY1dLaXB2a01OOHpUOFdtV2E0YWNDQWR5SFgzLXo1X21HdzJxbjVVUjd3VGFzN2ZFSVNpZ2dZQkZiWGc> | Xác nhận trend: middle management bị thu hẹp, IC senior (architect, principal engineer) lương tăng. | Dữ liệu VnExpress survey lớn, uy tín. | **Region VN + relevance 34** — bằng chứng số cho quyết định: đi deep IC thay vì vội lên manager. |

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP

### CVE-2026-105519: Actively Exploited Microsoft IIS Zero-Day RCE
- **Chi tiết**: CVE-2026-105519, CVSS 9.0 (Critical), **KEV (Known Exploited Vulnerabilities) listed**, đang bị khai thác thực tế (in the wild). Ảnh hưởng Microsoft IIS — web server phổ biến trong enterprise Windows environment. Nguồn: `Google News · Major security incidents` (is_major_incident=true, incident_severity=9.0).
- **Quy mô ảnh hưởng**: Mọi server IIS chưa vá (Windows Server 2016/2019/2022) — bao gồm legacy .NET Framework app, on-prem VN (ngân hàng, chính phủ, manufacturing còn chạy IIS).

### BÀI HỌC NGHỀ NGHIỆP CHO DEV JAVA/SPRING BOOT/POSTGRESQL → DEVOPS

| Kỹ năng bỗng đắt giá | Hành động cụ thể tuần này |
|---|---|
| **Asset inventory & vulnerability scanning tự động** | - Cài **Trivy** / **Grype** scan container image *và* filesystem host (VM IIS).<br>- Tự động hóa: GitHub Action / GitLab CI chạy daily scan tất cả image + host (qua SSH/WinRM), post finding lên Jira/Slack. |
| **Emergency patching / rollback procedure** | - Viết **runbook** (Markdown + script) cho IIS zero-day: 1) identify affected host (Ansible/PS script query registry), 2) test patch staging, 3) deploy với canary, 4) verify health (Golden Signals), 5) rollback plan.<br>- Thực hành **fire drill** 30 phút trên staging. |
| **Supply chain hardening (SLSA, SBOM, signing)** | - IIS app thường deploy qua ZIP/MSI — bắt đầu **sign artifact** (cosign keyless cho container, Authenticode cho Windows binary).<br>- Generate **SBOM (Syft)** cho mọi build, publish lên internal registry. |
| **Runtime threat detection (Falco / Tetragon / Windows ETW)** | - Deploy **Falco** trên K8s node (nếu chạy container Windows) hoặc **Sysmon + Elastic Agent** trên VM IIS.<br>- Rule: detect `w3wp.exe` spawn `cmd.exe` / `powershell.exe` / network connection lạ → alert realtime. |
| **Communication & ownership (soft skill then hard)** | - Viết **incident retrospective template** (blameless): timeline, root cause (CVE), detection gap, mitigation, action item (owner, deadline).<br>- Gửi stakeholder (PM, Security, Infra) — thể hiện "own outcome" như Adora/Dev Sectors khuyên. |

> **Không đề xuất**: Học Python/Network Security/Cybersecurity chuyên sâu. Dev Java/DevOps VN cần **vận hành an toàn backend Java + container + VM Windows** — các skill trên dùng ngay trong stack hiện tại (Docker, CI/CD, Ansible, Prometheus/Grafana, PowerShell/Bash).