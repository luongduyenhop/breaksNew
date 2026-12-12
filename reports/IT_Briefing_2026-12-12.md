📑 **Google Docs (bản đã chuẩn hóa, dễ đọc):** [Mở Google Docs hôm nay](https://docs.google.com/document/d/10syAjctsVTj-hme3sU3hkQs5aF1ILKv6LWBYt0-7PIs/edit?tab=t.54u8bac2ijdw)

---

# BÁO CÁO ĐỊNH HƯỚNG NGÀNH IT

---

## 1. HƯỚNG ĐI CỦA NGÀNH IT HIỆN NAY

### Tại Việt Nam
* **Thị trường phân hóa khốc liệt, áp lực việc làm gia tăng:** Các câu chuyện về cắt giảm nhân sự, lập trình viên thất nghiệp nhiều tháng và gánh nặng tài chính (điển hình như trường hợp dev lương cao gặp khó khăn trả góp mua nhà trên *CafeF*) phản ánh rõ làn sóng thắt chặt chi tiêu của các doanh nghiệp. Lập trình viên mới ra trường hoặc ít kinh nghiệm đang gặp bế tắc lớn; một bộ phận thậm chí phải chấp nhận làm công việc trái ngành hoặc tại các khu công nghiệp để trang trải sinh hoạt (*kênh Tips Javascript*).
* **Xu hướng "về quê chuyển đổi số" và dịch chuyển khỏi các Big Tech trung tâm:** Thay vì bám trụ cạnh tranh khốc liệt tại TP.HCM hay Hà Nội với các vị trí outsource/gia công đơn thuần, một bộ phận kỹ sư có xu hướng mang chuyên môn về các tỉnh (như Cần Thơ, miền Tây) để số hóa cho các doanh nghiệp vừa và nhỏ, doanh nghiệp nông nghiệp/vật tư (*chia sẻ từ bình luận thực tế của kỹ sư 5 năm kinh nghiệm*). Dù mức lương có thể thấp hơn trung tâm, đây là môi trường thực tế để rèn luyện tư duy sản phẩm và nghiệp vụ toàn diện.
* **Thực hành hóa AI Agent và hạ tầng cá nhân chi phí thấp:** Cộng đồng dev Việt (*Tôi Đi Code Dạo, Hỏi Dân IT*) đang chuyển dịch từ việc dùng chatbot thông thường sang tự dựng hệ thống: kết hợp VPS giá rẻ, Coolify, n8n, Claude Code, Qwen-TTS, Faster-Whisper để tự động hóa quy trình và tạo công cụ tự phục vụ, giảm thiểu tối đa chi phí bản quyền thương mại.

### Trên thế giới (và ý nghĩa với Việt Nam)
* **Khủng hoảng niềm tin trong tuyển dụng do AI (Adversarial Hiring):** Báo cáo nghiên cứu gần 10.000 doanh nghiệp trên *Lemmy* chỉ ra rằng khi ứng viên dùng AI để tối ưu CV hàng loạt, các tín hiệu tuyển dụng qua văn bản bị mất giá trị (*signal erosion*). Các công ty đang siết chặt quy trình bằng cách tăng phỏng vấn trực tiếp, dựa vào mạng lưới giới thiệu (referral) và đánh giá khắt khe kinh nghiệm thực chiến.
  > English reference: "Tracking changes in workers' resumes over time, we find that AI erodes signal in text. For entry-level roles... firms defend against signal erosion by hiring more through traditional channels like recruiters and referrals, relying more on experience and credentials, intensifying interviews..."
  * **Ý nghĩa với dev Việt Nam:** Việc rải CV theo mẫu chau chuốt bằng AI sẽ không còn hiệu quả. Bạn bắt buộc phải xây dựng sản phẩm thật, có repo GitHub rõ ràng, và tận dụng kết nối từ đồng nghiệp/cộng đồng để được giới thiệu nội bộ.
* **Làn sóng hoài nghi về vai trò của IT và sự chuyển đổi sang AI Engineering:** Tại Ấn Độ, khảo sát cho thấy tới 72% nhân sự công nghệ cân nhắc chuyển nghề trước áp lực sa thải và nỗi sợ AI (*Google News / Business Standard*). Cùng lúc, các Big Tech như OpenAI, Anthropic, Meta chuyển hướng phỏng vấn sang đánh giá khả năng tích hợp mô hình, xử lý rủi ro hệ thống và quản lý agent (*Dev.to*).
  * **Ý nghĩa với dev Việt Nam:** Outsource thuần túy gõ code theo task (CRUD) đang mất dần giá trị cạnh tranh; thị trường toàn cầu chỉ trả giá cao cho người biết thiết kế kiến trúc hệ thống, kiểm soát độ chính xác của AI và tối ưu hóa chi phí token/hạ tầng.

---

## 2. NGƯỜI HỌC IT BÂY GIỜ CẦN HỌC GÌ

### Kỹ năng cần học
1. **Phân tích nghiệp vụ sâu (Business Domain Knowledge):** 
   * *Vì sao:* AI hiện tại có thể giải quyết 90–95% việc viết code, test đơn vị, sinh giao diện. Giá trị duy nhất AI chưa tự quyết định được là luồng tiền, quy tắc vận hành doanh nghiệp và những ngoại lệ thực tế (được nhấn mạnh bởi senior trong thảo luận của *Tips Javascript*).
   * *Nguồn gốc:* Thảo luận của tech lead/senior tại video *Tips Javascript* khẳng định: người chỉ biết nhận task chia nhỏ sẽ là nhóm bị đào thải đầu tiên.
2. **Thiết kế, giám sát và vận hành hệ thống (System Architecture & Reliability):**
   * *Vì sao:* Khi code được sinh ra nhanh gấp nhiều lần, gánh nặng chuyển sang khâu review mã nguồn, kiến trúc chịu tải, bảo mật và quan sát hệ thống (Observability/Logging).
   * *Nguồn gốc:* Bình luận của `@ProxyTvr` và bài viết *The New Era of Code Review* trên *Dev.to*.
3. **Workflow Automation & Agent Orchestration:**
   * *Vì sao:* Thay vì làm thủ công, kỹ sư phải biết ghép nối API, dựng webhook, quản lý worker tự động chạy 24/7.
   * *Nguồn gốc:* Video hướng dẫn của *Tôi Đi Code Dạo* và *Hỏi Dân IT*.

### Công nghệ cần học
* **Xu hướng thực chất (Real Trends - Cần đầu tư ngay):**
  * **Hạ tầng triển khai nhẹ:** VPS Linux, Docker, Coolify (nền tảng PaaS mã nguồn mở tự host), n8n (tự động hóa workflow).
  * **Kỹ thuật AI tích hợp:** Sử dụng API của các mô hình nền tảng kết hợp công cụ thực thi cụ thể: Speech-to-Text (`Faster-Whisper`), Text-to-Speech mã nguồn mở (`Kokoro TTS`, `Qwen-TTS`), hiểu cách dùng `Claude Code` / CLI-agent để giải quyết task lập trình thực tế.
  * **Bảo mật hạ tầng và mạng:** Cấu hình VPN an toàn (`WireGuard`), quản trị quyền hệ thống (IAM, SSH key), bảo vệ dịch vụ web trước các lỗi Remote Code Execution (RCE) trên Web Server (như bài học từ lỗ hổng IIS/glibc vừa qua).
* **Xu hướng cần tỉnh táo (Hype / Cân nhắc kỹ lưỡng):**
  * **Chạy đua học Prompt Engineering đơn thuần:** Việc ghi nhớ mẹo viết prompt không còn giá trị bền vững; các công ty cần khả năng viết mã để đóng gói quy trình (Agentic Workflow) hơn là chat thủ công.
  * **Bỏ tiền mua tràn lan các gói wrapper SaaS AI tạo video/ảnh:** Thay vì trả tiền cho các ứng dụng đóng gói sẵn, kỹ sư nên tự học cách gọi API và dựng pipeline xử lý riêng để kiểm soát chi phí token.

---

## 3. TƯ DUY & CÁCH ÁP DỤNG

### Thay đổi tư duy cốt lõi
1. **Từ "thợ gõ code theo task" sang "người giải quyết bài toán nghiệp vụ":** Nếu chỉ nhận ticket JIRA và dịch sang code, công việc của bạn sẽ biến mất. Hãy tìm hiểu xem feature này giúp công ty kiếm tiền ở đâu, tiết kiệm bao nhiêu chi phí, và liên kết thế nào với các phòng ban khác (kế toán, kho, vận hành).
2. **Tư duy Human-in-the-loop (Con người là chốt chặn cuối):** Như bài học kiểm thử ERP với AI trên *Dev.to*, AI có thể hỗ trợ chuẩn bị dữ liệu, nhưng chốt chặn thanh toán, ký duyệt và thẩm định an toàn bắt buộc phải do con người kiểm soát. Hãy trở thành người chịu trách nhiệm và dám ký duyệt kiến trúc.
3. **Thoát khỏi tâm lý "ảo tưởng lương IT":** Ngành phần mềm đang quay về giá trị thực chất. Mức lương cao chỉ dành cho những người giải quyết được vấn đề phức tạp hoặc mang lại hiệu quả kinh tế trực tiếp.

### Áp dụng cụ thể: Lộ trình tuần này cho Dev Java/Spring Boot (đang học Python & Network Security)

* **NÊN LÀM:**
  * **Với Java/Spring Boot:** Không dừng lại ở việc viết CRUD API. Hãy viết một module audit-log hoặc rate-limiting bằng Filter/Interceptor; tìm hiểu cơ chế bảo mật xác thực (OAuth2, Spring Security) và cách phòng thủ các cuộc tấn công nhắm vào tầng Web Application.
  * **Với Python:** Không học cú pháp rỗng. Hãy viết script tự động hóa dùng thư viện `requests` hoặc `httpx` để kiểm tra trạng thái an toàn của server, hoặc gọi thử nghiệm các mô hình AI mã nguồn mở (như Faster-Whisper, Kokoro TTS) phục vụ một pipeline xử lý tài liệu/dữ liệu thực tế.
  * **Với Network Security:** Thực hành thiết lập một mạng ảo an toàn: cấu hình `WireGuard` VPN, dựng tường lửa (ufw/iptables), tắt các port không sử dụng trên VPS, tìm hiểu cơ chế bắt gói tin và phân tích lỗ hổng thực tế (như cơ chế Remote Code Execution).
* **NÊN TRÁNH:**
  * Tránh dùng AI để sinh hàng loạt file code mà bản thân không hiểu rõ luồng chạy và rủi ro bảo mật tiềm ẩn.
  * Tránh học phân tán hàng chục framework mới mà bỏ qua kiến thức nền tảng về networking (TCP/IP, SSL/TLS, reverse proxy Nginx/IIS).

---

## 4. BÌNH LUẬN ĐỊNH HƯỚNG HAY NHẤT

### 1. Góc nhìn của kỹ sư thâm niên về bẫy "chia task" và thực tế AI hiện nay
* **Tác giả:** `@khoihuongtram` (14 votes | `insight_score: 12.0`)
* **Nguồn:** Video *No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?* ([Xem video](https://www.youtube.com/watch?v=gxIKlsOzq70))
* **Trích dẫn:**
  > "Vấn đề là ae làm việc theo kiểu chia task + chia role quen rồi, giờ bảo ae tìm hiểu nghiệp vụ của cả hệ thống thì hơi bị khó, kĩ năng đó hình thành từ nhiều năm đi làm chứ ko phải một sớm 1 chiều, mà ngay cả khi ae muốn tìm hiểu thì cũng chưa chắc có cơ hội. Chuyện AI tự thiết kế, tự chạy test từ performance, security, e2e, uiux,... giờ là chuyên quá dễ dàng rồi, tuy ko đc 100% nhưng nó cũng làm dc 95-98% tùy vào cách ae setup + research. Chuyện lập trình viên ko cần code là chuyện trước mặt rồi, ko phải tương lai nữa, thế nên ae nên tập trung vào việc hiểu bussiness + hệ thống + kĩ năng làm việc với mọi người xung quanh. Với tình trạng mất não ko thể đọc tài liệu quá 100 dòng hiện nay thì thị [trường sẽ đào thải rất nhanh]."
* **Vì sao đáng đọc:** Bình luận chạm đúng tử huyệt của quy trình outsource: lập trình viên bị thu hẹp góc nhìn vào từng ticket nhỏ nên mất khả năng hiểu tổng thể. Đây là lời cảnh tỉnh rõ ràng nhất về việc AI đã thay thế khâu thực thi kỹ thuật cơ bản.

---

### 2. Bài học "rời trung tâm về tỉnh" xây ERP và bài học kinh doanh
* **Tác giả:** `@BảoHuỳnhGia-u7t` (3 votes | `insight_score: 7.0`)
* **Nguồn:** Video *No Code | Rời ngành | Khi không còn lựa chọn, lập trình viên bắt đầu lại từ đâu?* ([Xem video](https://www.youtube.com/watch?v=BuzXFUEiFr4))
* **Trích dẫn:**
  > "em cũng làm trong phần mềm tính ra cũng hơn 5 năm, sau 1 thời gian thì được 1 số vốn nhỏ, đủ để đầu tư và phát triển, thì em có đầu tư và làm F&B, nhưng mà thật sự IT làm kinh tế cũng là 1 dạng thiệt thòi, nên thất bại, nhưng đủ để học được 1 bài học khá lớn, em từ bỏ job lập trình ở sài gòn, về cần thơ, tham gia 1 công ty làm về vật tư nông nghiệp phát triển gần như toàn bộ case erp của họ, thật sự như anh nói về dưới quê (như kiểu smurf rank), những công ty họ cũng đang phải chuyển đổi số, chứ chưa tới mức chuyển đổi quy trình, dù lương thấp, nhưng sẽ học được rất nhiều về kỹ năng của từng phòng ban tiếp xúc, có thể nó không chuẩn chỉ nhưng nó bổ sung rất nhiều cho case kinh doanh thất bại..."
* **Vì sao đáng đọc:** Một lát cắt thực tế về việc mở rộng con đường nghề nghiệp: khi thị trường trung tâm bão hòa, việc mang năng lực kỹ thuật về giải quyết bài toán vận hành tại các địa phương là một lối thoát khả dĩ, giúp lập trình viên học sâu về nghiệp vụ thực tế.

---

### 3. Quy luật mới của thị trường tuyển dụng quốc tế
* **Tác giả:** `@sumitrawat3607` (0 votes | `insight_score: 2.0`)
* **Nguồn:** Video *Is the IT sector dying?* ([Xem video](https://www.youtube.com/watch?v=aMQdUjCbBL4))
* **Trích dẫn:**
  > "It depends heavily on what 'experience' means in your specific case, but the honest answer for the current market is: IT is still worth it, but the rules have changed. Experience alone—especially generalist experience—no longer guarantees a job or a premium salary. The market is splitting sharply between those with AI-adjacent, specialized skills and those with traditional, routine experience."
  * *Tạm dịch:* "Thị trường IT vẫn đáng để theo đuổi, nhưng luật chơi đã thay đổi. Số năm kinh nghiệm đơn thuần — đặc biệt là kinh nghiệm làm các tác vụ chung chung — không còn đảm bảo bạn có việc làm hay mức lương cao. Thị trường đang phân hóa sâu sắc giữa một bên là những người có kỹ năng chuyên môn sâu kết hợp năng lực ứng dụng AI, và một bên là những người chỉ làm việc rập khuôn theo thói quen cũ."
* **Vì sao đáng đọc:** Định nghĩa lại khái niệm "kinh nghiệm": số năm thâm niên không bảo vệ được dev nếu các kỹ năng đó thuộc dạng lặp đi lặp lại.

---

## 5. NGUỒN NÊN XEM / ĐỌC HÔM NAY

1. **[VN] Tips Javascript: "No Code | Không thể nào các lập trình viên kiểu này thực sự mất việc vào năm SAU?"**
   * **Link:** [YouTube Tips Javascript](https://www.youtube.com/watch?v=gxIKlsOzq70)
   * **Tóm tắt:** Phân tích trực diện thực trạng tự động hóa quy trình phần mềm và lý do vì sao dev làm việc theo mô hình cũ (chỉ nhận task, không hiểu toàn cục) sẽ bị đào thải nhanh chóng.
   * **Góc nhìn nổi bật từ cộng đồng:** Bình luận của senior `@khoihuongtram` chỉ rõ AI đã đảm đương được phần lớn khâu test, giao diện, tối ưu code cơ bản; chìa khóa sinh tồn là hiểu business và kiến trúc hệ thống.
   * **Lý do chọn:** Có điểm tiếng nói chuyên gia (`expert_voice_score: 1.5`), nội dung thực chiến và phản ánh sát thị trường Việt Nam.

2. **[Quốc tế] Dev.to: "What OpenAI, Anthropic and Meta actually ask in AI engineering interviews"**
   * **Link:** [Dev.to](https://dev.to/adityajha2005/what-openai-anthropic-and-meta-actually-ask-in-ai-engineering-interviews-3kn7)
   * **Tóm tắt:** Tiết lộ cấu trúc câu hỏi phỏng vấn vị trí AI Engineer tại các tập đoàn hàng đầu thế giới: không chỉ hỏi thuật toán LeetCode mà đi sâu vào kiến trúc LLM, đánh giá mô hình (evals), retrieval, và kiểm soát an toàn hệ thống.
   * **Lý do chọn:** Điểm liên quan cao nhất (`relevance_score: 72.0`), cho thấy tiêu chuẩn tuyển dụng kỹ thuật cao cấp đang định hình lại toàn ngành.

3. **[VN] Hỏi Dân IT: "[FULL] Tự Xây Hệ Thống Tạo Video Bằng AI Với Claude Code Từ A-Z"**
   * **Link:** [YouTube Hỏi Dân IT](https://www.youtube.com/watch?v=WiSSUVjvG8o)
   * **Tóm tắt:** Hướng dẫn kỹ thuật thực chiến cách kết hợp Python, React, Claude Code cùng các thư viện AI mã nguồn mở (Kokoro TTS, Qwen-TTS, Faster-Whisper) để tự dựng pipeline sản phẩm hoàn chỉnh mà không phụ thuộc vào dịch vụ trả phí bên thứ ba.
   * **Lý do chọn:** Giúp lập trình viên Việt Nam chuyển từ người dùng thụ động sang người chủ động xây dựng công cụ (tool builder).

---

## 6. SỰ CỐ CÔNG NGHỆ LỚN & BÀI HỌC NGHỀ NGHIỆP

Trong dữ liệu tuần qua ghi nhận hai sự cố an ninh nghiêm trọng đã bị khai thác trong thực tế:
1. **Lỗ hổng Zero-day kép trên Microsoft IIS (NemesIIS ASP.NET):** Microsoft phải phát hành bản vá khẩn cấp lần thứ hai liên tiếp cho lỗ hổng web server IIS đang bị tấn công thực tế (Active Exploitation). Kẻ tấn công thực hiện kỹ thuật Remote Code Execution (RCE) để chiếm quyền điều khiển server chạy ứng dụng .NET/Windows Server.
2. **Lỗ hổng 26 năm tuổi trong thư viện GNU C (glibc) & Vụ xâm nhập chuỗi cung ứng Australia Post (ảnh hưởng 5 triệu người dùng):** Glibc - thành phần cốt lõi của phần lớn hệ điều hành Linux - bị phát hiện lỗ hổng lâu năm; cùng lúc đó hệ thống bưu chính lớn bị xâm nhập làm rò rỉ dữ liệu quy mô lớn.

### Bài học nghề nghiệp & Định hướng kỹ năng đắt giá
* **Kỹ năng vá lỗi khẩn cấp và rà soát hệ thống (System Patching & Inventory):** Khi lỗ hổng Zero-day xảy ra trên các thành phần hạ tầng (Web Server IIS, thư viện glibc), kỹ sư không thể chờ đợi mà phải biết kiểm kê ngay: dịch vụ nào đang phơi ra ngoài Internet, phiên bản runtime nào đang bị ảnh hưởng, và triển khai bản vá mà không làm sập luồng production.
* **Cơ hội cho kỹ sư Security & DevSecOps:** Các doanh nghiệp đang nhận ra việc ứng dụng AI viết code nhanh hơn cũng đồng nghĩa với việc sản sinh ra nhiều cấu hình lỗi và lỗ hổng bảo mật hơn. Nhu cầu tuyển dụng kỹ sư am hiểu an ninh mạng, rà quét mã độc và bảo vệ hạ tầng máy chủ đang tăng vọt.

### Hành động cụ thể cho dev Java/Spring Boot (đang học Python & Network Security):
* **Kiểm tra và cô lập bề mặt tấn công:** Kiểm tra lại các ứng dụng web bạn đang host: có service nào đang mở port trực tiếp ra Internet mà không qua Reverse Proxy bảo vệ không? Hãy đưa toàn bộ dịch vụ nội bộ vào sau VPN (`WireGuard`).
* **Thực hành với Python:** Viết một script Python đơn giản để tự động quét cổng (port scanner) hoặc kiểm tra header bảo mật (như HSTS, CSP, X-Frame-Options) của các service bạn đang chạy trên máy chủ cá nhân/VPS.
* **Rèn luyện tư duy Defensive Coding trên Spring Boot:** Rà soát lại việc xử lý input dữ liệu, cấu hình upload file, và cập nhật các dependency của Spring framework lên phiên bản an toàn nhất để tránh các lỗi RCE tương tự.