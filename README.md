# 🤖 AI20K-089 — AI Trợ Lý Học Tích Hợp & Tự Động Hóa Với AI (No-Code)

> **Chương trình:** Gen AI Engineer — VinUni × Vingroup (AI20K Cohort 2)
> **Team:** 49
> **Mã đề:** AI20K-089
> **Lĩnh vực:** AI Literacy — AI Automation Learning
> **Tech Stack (định hướng):** LLM + Code (n8n, API integration, RAG)

---

## 📋 Mục Lục

- [Thông Tin Team](#thông-tin-team)
- [Bài Toán & Đề Tài](#bài-toán--đề-tài)
- [Lý Do Chọn Đề Tài](#lý-do-chọn-đề-tài)
- [Nghiên Cứu Thị Trường](#nghiên-cứu-thị-trường)
- [Định Hướng Sản Phẩm](#định-hướng-sản-phẩm)
- [Nhật Ký Tiến Độ](#nhật-ký-tiến-độ)

---

## 👥 Thông Tin Team

| | |
|---|---|
| **Team** | 49 |
| **Chương trình** | AI20K Build Phase — Cohort 2 |
| **Đề tài** | AI20K-089 |

---

## 📌 Bài Toán & Đề Tài

**Tên đề tài:** AI Trợ Lý Học Cách Tích Hợp & Tự Động Hóa Với AI (No-Code)

**Bài toán gốc (từ ngân hàng đề):**

Doanh nghiệp — đặc biệt SME — đang gặp một nghịch lý: AI automation tools ngày càng phổ biến và rẻ (n8n, Make, Zapier, Larkbase), nhưng đội ngũ không tự triển khai được vì thiếu kiến thức kỹ thuật. Thuê developer thì đắt, học qua video rời rạc thì không có lộ trình có cấu trúc, không thực hành được ngay trên use case của doanh nghiệp mình.

**Hướng giải quyết:** Xây dựng web app dạy tích hợp và tự động hóa bằng AI theo phương pháp no-code / low-code — có lộ trình cá nhân hóa theo ngành nghề, thực hành ngay trên use case thực tế của người dùng, phản hồi tức thì từ AI tutor.

**Yêu cầu sản phẩm tối thiểu:**
- Web app hoàn chỉnh, deployed online (có URL truy cập)
- Đăng nhập & phân quyền cơ bản
- Giao diện UI/UX hoàn chỉnh
- Quản lý user
- *(Không chấp nhận: demo notebook, script CLI, prototype localhost)*

---

## 🎯 Lý Do Chọn Đề Tài

### Quy trình lọc

Team rà soát toàn bộ 250 đề tài thuộc 10 nhóm lĩnh vực của chương trình AI20K Cohort 2. Tiêu chí đánh giá gồm 3 yếu tố:

1. **Tính thực chiến** — Bài toán có tồn tại trong thực tế không?
2. **Khả năng ứng dụng cho doanh nghiệp** — Giải pháp có tạo ra giá trị kinh tế đo lường được không?
3. **Lợi thế của team** — Team có đủ domain knowledge để xây sản phẩm có chiều sâu không?

8/10 nhóm bị loại sớm do đòi hỏi domain knowledge chuyên biệt team không có (y tế, bảo mật, robotics, BĐS, vận tải...). **Nhóm AI Literacy (081–091)** được chọn tiếp tục vì đây là lĩnh vực team đang trực tiếp hoạt động — tư vấn AI automation và đào tạo chủ doanh nghiệp.

Trong nhóm AI Literacy, team rút ngắn xuống **3 phương án ứng cử viên** trước khi ra quyết định cuối:

---

### Phương Án 1 — AI20K-084
**AI Trợ Lý Đánh Giá & Phát Triển Năng Lực AI Của Nhân Viên**
*[AI Literacy — Competency Assessment] · Tech: LLM + ML*

**Lý do cân nhắc:**
- Phù hợp với mảng đào tạo doanh nghiệp của team — đo năng lực AI là bước đầu tiên của mọi chương trình upskilling
- Dễ B2B: HR/L&D của công ty 50–500 nhân viên là buyer rõ ràng, có budget đào tạo theo năm
- Tính năng assessment có thể được tái sử dụng làm onboarding cho các sản phẩm khác

**Hạn chế:**
- Cần thêm ML để cá nhân hóa lộ trình phát triển sau đánh giá — phức tạp hơn dự kiến cho MVP
- Sales cycle dài: HR phải xin phê duyệt ngân sách, mất 1–3 tháng để chốt hợp đồng
- Thiếu tính "wow" khi demo — kết quả là bảng điểm, khó trực quan hóa giá trị ngay lập tức

---

### Phương Án 2 — AI20K-086
**AI Trợ Lý Khám Phá Ứng Dụng AI Theo Đặc Thù Công Việc**
*[AI Literacy — Use Case Discovery] · Tech: LLM + RAG*

**Lý do cân nhắc:**
- Đây gần như là productize dịch vụ tư vấn của team — map AI use case vào từng ngành/vị trí là việc team làm hàng ngày cho khách
- Có thể làm công cụ freemium để thu hút lead cho dịch vụ tư vấn sau này
- Tech stack đơn giản (LLM + RAG), MVP nhanh, dễ iterate

**Hạn chế:**
- Dễ bị copy: barrier to entry thấp, một prompt tốt trên ChatGPT làm được 70% giá trị
- Monetization khó: người dùng dùng một lần rồi thôi, không có lý do quay lại → retention thấp
- Không có "learning loop" — người dùng nhận gợi ý xong nhưng không được hỗ trợ triển khai thực tế

---

### Phương Án 3 — AI20K-089 ✅ *(Được chọn)*
**AI Trợ Lý Học Cách Tích Hợp & Tự Động Hóa Với AI (No-Code)**
*[AI Literacy — AI Automation Learning] · Tech: LLM + Code*

**Lý do cân nhắc:**
- Giao thoa trực tiếp giữa kỹ thuật (LLM, API, workflow) và nghiệp vụ (dạy học, automation)
- Team có đủ nội dung thật: case studies, workflow n8n/Larkbase đã triển khai cho khách hàng thực
- Thị trường validate rõ: Udemy "n8n AI Automation" có 55,000+ students, bestseller (xem phần Nghiên Cứu Thị Trường)
- Nhiều segment buyer với willingness to pay khác nhau: chủ SME, freelancer consultant, ops executive

**Lý do vượt trội hơn 2 phương án còn lại:**
- Không chỉ gợi ý (như 086) mà dạy và cho thực hành ngay — retention cao hơn
- Không chỉ đánh giá (như 084) mà dẫn người dùng từ zero đến kết quả thật
- Khi demo: người xem thấy ngay một automation workflow chạy được — giá trị trực quan, thuyết phục

---

### Quyết Định Chọn AI20K-089

**AI Literacy (nhóm 081–091) — đề tài AI20K-089** là lựa chọn cuối vì team có thể trình bày bài bảo vệ với **demo thật, số liệu thật, case study thật** từ kinh nghiệm thực chiến — không phải giả định. Đó là lợi thế cạnh tranh không ai trong lớp có được.

---

## 📊 Nghiên Cứu Thị Trường

*Thực hiện: 31/05/2026 | Nguồn: Web research có dẫn chứng*

### Thị trường No-Code AI Platform toàn cầu

| Chỉ số | Số liệu |
|---|---|
| Giá trị thị trường 2024 | $4.28–6.56 tỷ USD |
| Dự báo 2033–2034 | $44–75 tỷ USD |
| CAGR | 30–38%/năm |
| SME chiếm | 43–60% market share |

> Nguồn: Straits Research, Grand View Research, Fortune Business Insights (2025)

### Thị trường Việt Nam

| Chỉ số | Số liệu |
|---|---|
| Doanh nghiệp VN đã dùng AI tools | 65% SME |
| Muốn đào tạo AI nhưng không biết bắt đầu | **62%** |
| Dự định tăng đầu tư AI trong 2 năm tới | 67% |
| Nhưng có nhân sự đủ năng lực triển khai | chỉ 15% |
| Thị trường AI VN 2024 | $0.75 tỷ USD |
| Dự báo 2033 | $2.81 tỷ USD |

> Nguồn: vista.gov.vn, AWS Vietnam Research 2025, Vietnam Report

**Insight:** 62% muốn nhưng 85% không có người làm — đây là khoảng trống sản phẩm rõ ràng.

### Validation từ thị trường khóa học (proof of demand)

| Sản phẩm tương tự | Quy mô |
|---|---|
| Udemy "n8n AI Automation" (no-code) | **55,000+ students**, bestseller |
| "Master n8n AI Agents: Build & Sell" | 14,453 students, bestseller |
| n8n valuation (Series C, 10/2025) | **$2.5 tỷ USD**, ARR $40M |
| Zapier ARR | $400M |

> Nguồn: medium.com/javarevisited, digitalapplied.com, parseur.com (2025–2026)

### Phân tích Buyer — Ai sẵn sàng chi tiền?

#### 🔴 Buyer chính — Chủ SME 5–50 nhân viên
- **Vấn đề:** Nhiều quy trình lặp lại, không có đội kỹ thuật, không biết bắt đầu từ đâu
- **Quyền lực:** Tự quyết định ngân sách, không cần committee approval
- **Willingness to pay:** $50–200/tháng (SaaS) hoặc 5–15 triệu VND/gói nhóm
- **Benchmark toàn cầu:** SME chi **$1,091/learner/năm** cho training — cao hơn cả doanh nghiệp lớn ($468)

#### 🟠 Buyer dễ convert — Freelancer / AI automation consultant
- **Vấn đề:** Muốn build AI automation service để bán, cần học có hệ thống
- **Quyền lực:** Bỏ tiền túi, ROI từ 1 client đầu là đủ hoàn vốn
- **Willingness to pay:** $100–500 one-time hoặc $20–50/tháng

#### 🟡 Buyer volume — Ops/Marketing executive
- **Vấn đề:** Không muốn bị tụt lại so với đồng nghiệp hoặc đối thủ
- **Willingness to pay:** $15–50 one-time (Udemy pricing psychology)

#### ⚪ Buyer scale-up — L&D Corporate
- **Ticket size:** $2,000–10,000/batch (nhóm 10–30 người)
- **Thách thức:** Sales cycle dài, cần social proof trước
- **Timeline:** Phù hợp giai đoạn scale sau khi sản phẩm có track record

> Nguồn: learnexperts.ai, trainingorchestra.com, techclass.com (2025–2026)

---

## 🛠 Định Hướng Sản Phẩm

> ⚠️ *Phần này sẽ được cập nhật chi tiết sau khi team hoàn thành bước phân tích yêu cầu và thiết kế MVP.*

### Tên sản phẩm dự kiến
*(Chưa đặt tên chính thức)*

### Core Value Proposition
Người dùng không cần biết code — chỉ cần mô tả vấn đề trong công việc, sản phẩm sẽ hướng dẫn từng bước để xây dựng automation workflow phù hợp, thực hành ngay, kết quả dùng được luôn.

### Tính năng MVP (dự kiến)

| # | Tính năng | Mô tả |
|---|---|---|
| 1 | Onboarding theo ngành | Người dùng chọn ngành/vai trò → nhận lộ trình học phù hợp |
| 2 | Thư viện use case | Bộ sưu tập workflow mẫu theo nhóm bài toán (CSKH, báo cáo, nội dung, HR) |
| 3 | AI tutor tương tác | Giải thích từng bước, trả lời câu hỏi trong ngữ cảnh bài học đang học |
| 4 | Sandbox thực hành | Môi trường thử nghiệm workflow không cần cài đặt gì thêm |
| 5 | Theo dõi tiến độ | Dashboard cá nhân, milestone hoàn thành, gợi ý bài học tiếp theo |

### Tech Stack định hướng
- **Backend / AI:** LLM (OpenAI/Claude API), RAG, FastAPI
- **Frontend:** Web app (React hoặc tương đương)
- **Automation engine tham khảo:** n8n (self-hosted), Larkbase API
- **Deployment:** Cloud (có public URL)

---

## 📅 Nhật Ký Tiến Độ

### Sprint 0 — Khởi động & Chọn đề (31/05/2026)

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| Rà soát 250 đề tài ngân hàng đề | ✅ Hoàn thành | 10 nhóm lĩnh vực |
| Phân tích lợi thế team so với đề tài | ✅ Hoàn thành | Chọn nhóm AI Literacy |
| Quyết định đề tài: AI20K-089 | ✅ Hoàn thành | |
| Nghiên cứu thị trường (buyer, market size) | ✅ Hoàn thành | Có dẫn chứng, xem phần trên |
| Khởi tạo GitHub repo | ✅ Hoàn thành | |

### Sprint 1 — Phân Tích Yêu Cầu & Thiết Kế

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| Phỏng vấn 3–5 potential user | 🔲 Chưa bắt đầu | |
| Xác định user story đầy đủ | 🔲 Chưa bắt đầu | |
| Wireframe / mockup MVP | 🔲 Chưa bắt đầu | |
| Thiết kế kiến trúc hệ thống | 🔲 Chưa bắt đầu | |
| Phân công task trong team | 🔲 Chưa bắt đầu | |

### Sprint 2 — Build MVP *(Coming soon)*
### Sprint 3 — Test & Deploy *(Coming soon)*
### Sprint 4 — Demo & Submit *(Coming soon)*

---

## 📁 Cấu Trúc Repo *(Cập nhật theo tiến độ)*

```
/
├── README.md               ← Nhật ký dự án (file này)
├── docs/
│   ├── market-research.md  ← Nghiên cứu thị trường chi tiết
│   ├── user-stories.md     ← User stories & requirements
│   └── system-design.md    ← Kiến trúc hệ thống
├── src/                    ← Source code (sẽ thêm sau)
└── demo/                   ← Screenshots, video demo
```

---

*Repo này được dùng như nhật ký làm việc của team. Mọi quyết định quan trọng, thay đổi hướng đi, và kết quả nghiên cứu đều được ghi lại tại đây.*
