# 📘 Hướng Dẫn Chi Tiết Quy Trình Hoạt Động Của 29 Marketing Skills

> Tài liệu mô tả chính xác cách hoạt động, luồng quy trình, và mối liên kết giữa tất cả các skill trong bộ Marketing Skills của Antigravity.

---

## Mục Lục

| # | Nhóm | Skills |
|---|-------|--------|
| I | 🧠 Nền Tảng & Chiến Lược | product-marketing-context, content-strategy, marketing-ideas, marketing-psychology, pricing-strategy |
| II | ✍️ Sáng Tạo Nội Dung | copywriting, copy-editing, ad-creative, cold-email, social-content |
| III | 📧 Email & Tự Động Hóa | email-sequence |
| IV | 🔍 SEO & Tìm Kiếm | seo-audit, ai-seo, schema-markup, programmatic-seo |
| V | 📊 Đo Lường & Thử Nghiệm | analytics-tracking, ab-test-setup |
| VI | 💰 Quảng Cáo Trả Phí | paid-ads |
| VII | 🎯 Tối Ưu Chuyển Đổi (CRO) | page-cro, form-cro, popup-cro, signup-flow-cro, onboarding-cro, paywall-upgrade-cro |
| VIII | 🔄 Giữ Chân & Tăng Trưởng | churn-prevention, referral-program, launch-strategy |
| IX | 🛠️ Công Cụ & So Sánh | free-tool-strategy, competitor-alternatives |

---

## Quy Trình Chung Của Mọi Skill

Tất cả 29 skill đều tuân theo một luồng xử lý chung gồm 5 bước:

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  1. Kiểm Tra │ →  │  2. Thu Thập  │ →  │  3. Phân Tích │ →  │  4. Thực Thi  │ →  │  5. Đầu Ra   │
│  Bối Cảnh    │    │  Thông Tin    │    │  & Framework  │    │  & Áp Dụng   │    │  & Liên Kết  │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

1. **Kiểm tra bối cảnh**: Đọc file `product-marketing-context.md` nếu tồn tại
2. **Thu thập thông tin**: Hỏi các câu hỏi chuyên biệt cho từng skill
3. **Phân tích & Framework**: Áp dụng framework/mô hình phân tích tương ứng
4. **Thực thi & Áp dụng**: Tạo output cụ thể (copy, kế hoạch, audit, v.v.)
5. **Đầu ra & Liên kết**: Xuất kết quả theo format chuẩn, gợi ý skill liên quan

---

## I. 🧠 Nhóm Nền Tảng & Chiến Lược

### 1. product-marketing-context
**Mục đích**: Tạo tài liệu nền tảng marketing sản phẩm mà TẤT CẢ skill khác tham chiếu.

**Quy trình**:
```
Thu thập thông tin sản phẩm → Phỏng vấn có cấu trúc → Tạo file context → Lưu vào .claude/product-marketing-context.md
```

- **Input**: Thông tin sản phẩm, đối tượng khách hàng, positioning, USP, đối thủ
- **Output**: File `.claude/product-marketing-context.md` — nguồn tham chiếu duy nhất
- **Vai trò đặc biệt**: Đây là **skill nền tảng** — mọi skill khác đều kiểm tra file này trước khi bắt đầu. Nếu đã có, skill sẽ dùng thông tin sẵn có thay vì hỏi lại.

---

### 2. content-strategy
**Mục đích**: Lên kế hoạch nội dung tổng thể — quyết định viết gì, cho ai, và ở đâu.

**Quy trình**:
```
Hiểu mục tiêu kinh doanh → Phân tích đối tượng → Nghiên cứu từ khóa/chủ đề
→ Xây dựng topic clusters → Phân loại nội dung (Searchable/Shareable)
→ Lập lịch xuất bản → Đo lường hiệu quả
```

- **Framework chính**: Phân loại nội dung thành **Searchable** (SEO, long-tail) và **Shareable** (viral, social)
- **Output**: Kế hoạch nội dung với danh sách chủ đề, ưu tiên, lịch xuất bản
- **Liên kết**: → `copywriting` (viết bài), → `seo-audit` (kiểm tra SEO), → `programmatic-seo` (nội dung quy mô lớn)

---

### 3. marketing-ideas
**Mục đích**: Thư viện 139 ý tưởng marketing đã được chứng minh, phân loại theo ngân sách/giai đoạn/mục tiêu.

**Quy trình**:
```
Hiểu giai đoạn & mục tiêu doanh nghiệp → Lọc ý tưởng phù hợp (theo stage/budget/timeline)
→ Gợi ý 3-5 ý tưởng phù hợp nhất → Hướng dẫn triển khai từng ý tưởng
```

- **Phân loại**: Content & SEO (#1-10), Competitor (#11-13), Free Tools (#14-22), Paid Ads (#23-34), Social (#35-44), Email (#45-53), Partnerships (#54-64), Events (#65-72), PR (#73-76), Launches (#77-86), Product-Led (#87-96), v.v.
- **Output**: Cho mỗi ý tưởng: tên, lý do phù hợp, cách bắt đầu, kết quả kỳ vọng, nguồn lực cần thiết
- **Liên kết**: → `programmatic-seo`, → `competitor-alternatives`, → `email-sequence`, → `free-tool-strategy`, → `referral-program`

---

### 4. marketing-psychology
**Mục đích**: Áp dụng 70+ mô hình tâm lý học và hành vi vào marketing.

**Quy trình**:
```
Xác định thách thức marketing → Chọn mô hình tâm lý phù hợp
→ Giải thích nguyên lý → Đề xuất ứng dụng cụ thể → Hướng dẫn triển khai có đạo đức
```

- **5 nhóm mô hình**: (1) Tư duy chiến lược (First Principles, Pareto, Inversion...), (2) Hiểu hành vi người mua (Loss Aversion, Anchoring, Social Proof...), (3) Thuyết phục (Reciprocity, Scarcity, Authority...), (4) Tâm lý giá (Charm Pricing, Decoy Effect, Rule of 100...), (5) Thiết kế & tăng trưởng (AIDA, BJ Fogg, Flywheel...)
- **Output**: Bảng tra cứu nhanh theo thách thức (low conversions → Hick's Law; price objections → Anchoring; building trust → Social Proof...)
- **Liên kết**: → `page-cro`, → `copywriting`, → `popup-cro`, → `pricing-strategy`, → `ab-test-setup`

---

### 5. pricing-strategy
**Mục đích**: Thiết kế chiến lược giá, cấu trúc gói, và nghiên cứu willingness-to-pay.

**Quy trình**:
```
Phân tích bối cảnh kinh doanh → Xác định Value Metric (đơn vị tính giá)
→ Nghiên cứu giá (Van Westendorp/MaxDiff) → Thiết kế Good-Better-Best tiers
→ Tâm lý giá (Anchoring, Decoy) → Tối ưu pricing page → A/B test giá
```

- **Framework**: 3 trục giá: Packaging (gói gì) × Pricing Metric (tính theo gì) × Price Point (bao nhiêu)
- **Output**: Cấu trúc gói dịch vụ, bảng giá, chiến lược tăng giá
- **Liên kết**: → `churn-prevention`, → `page-cro`, → `copywriting`, → `marketing-psychology`

---

## II. ✍️ Nhóm Sáng Tạo Nội Dung

### 6. copywriting
**Mục đích**: Viết marketing copy cho mọi loại trang — homepage, landing page, pricing, feature, about page.

**Quy trình**:
```
Hiểu người đọc & mục tiêu → Xác định thông điệp & value proposition
→ Viết theo cấu trúc trang (Hero → Problem → Solution → Social Proof → CTA)
→ Áp dụng nguyên tắc viết (clarity, specificity, voice)
→ Copy review & iteration
```

- **Nguyên tắc**: Clarity > Cleverness, Benefits > Features, Specific > Vague, Active > Passive
- **Output**: Full page copy theo từng section, headlines, CTAs, microcopy
- **Liên kết**: → `copy-editing` (chỉnh sửa sau khi viết), → `page-cro` (tối ưu trang), → `email-sequence` (email copy)

---

### 7. copy-editing
**Mục đích**: Chỉnh sửa và cải thiện copy marketing hiện có qua 7 lượt duyệt có hệ thống.

**Quy trình (Seven Sweeps Framework)**:
```
Sweep 1: Clarity (rõ ràng không?)
  → Sweep 2: Voice & Tone (giọng điệu nhất quán?)
    → Sweep 3: So What (người đọc có quan tâm?)
      → Sweep 4: Prove It (có bằng chứng?)
        → Sweep 5: Specificity (đủ cụ thể?)
          → Sweep 6: Heightened Emotion (có cảm xúc?)
            → Sweep 7: Zero Risk (đã loại bỏ rào cản?)
```

- **Đặc biệt**: Sau mỗi sweep, quay lại kiểm tra các sweep trước để đảm bảo không tạo vấn đề mới
- **Output**: Copy đã chỉnh sửa với giải thích từng thay đổi
- **Liên kết**: → `copywriting` (viết mới), → `page-cro` (tối ưu trang)

---

### 8. ad-creative
**Mục đích**: Tạo và tối ưu nội dung quảng cáo quy mô lớn cho mọi nền tảng.

**Quy trình — 2 chế độ**:

**Chế độ 1: Tạo mới**
```
Xác định nền tảng & format → Thu thập value prop & audience
→ Định nghĩa 3-5 góc tiếp cận (angles) → Tạo variations cho mỗi góc
→ Validate character limits → Tổ chức theo format upload
```

**Chế độ 2: Tối ưu từ dữ liệu**
```
Thu thập performance data → Phân tích winners (chủ đề, cấu trúc, từ ngữ)
→ Phân tích losers → Tạo variations mới (doubles down winning + test new angles)
→ Ghi log iteration
```

- **Character limits**: Google Ads (headline 30 ký tự, description 90), Meta (headline 40, primary text 125), LinkedIn (headline 70, intro 150), TikTok (80), Twitter/X (280)
- **Output**: Theo góc tiếp cận với đếm ký tự; hoặc CSV cho upload hàng loạt
- **Liên kết**: → `paid-ads` (chiến lược campaign), → `copywriting` (landing page), → `ab-test-setup` (test creative)

---

### 9. cold-email
**Mục đích**: Viết cold email B2B và chuỗi follow-up có tỷ lệ reply cao.

**Quy trình**:
```
Hiểu đối tượng (role, company, why them) → Xác định mục tiêu (meeting, reply, intro)
→ Chọn framework phù hợp → Viết email chính (personalized, peer-level)
→ Viết subject line (ngắn, tự nhiên) → Thiết kế follow-up sequence (3-5 emails)
→ Quality check (đọc thành tiếng)
```

- **Nguyên tắc**: Viết như đồng nghiệp, không phải vendor. Mỗi câu phải xứng đáng tồn tại. Personalization phải kết nối với vấn đề.
- **Frameworks**: Observation→Problem→Proof→Ask, Question→Value→Ask, Trigger→Insight→Ask, Story→Bridge→Ask
- **Output**: Email chính + 3-5 follow-ups + subject lines
- **Liên kết**: → `copywriting` (landing page), → `email-sequence` (lifecycle email), → `social-content` (LinkedIn)

---

### 10. social-content
**Mục đích**: Tạo và tối ưu nội dung mạng xã hội cho LinkedIn, Twitter/X, Instagram, TikTok, Facebook.

**Quy trình**:
```
Xác định nền tảng & đối tượng → Lập content calendar
→ Tạo nội dung theo best practices từng nền tảng
→ Tái sử dụng nội dung (repurposing) → Đo lường engagement → Tối ưu
```

- **Output**: Bài đăng theo nền tảng, content calendar, chiến lược repurposing
- **Liên kết**: → `content-strategy` (chiến lược tổng thể), → `copywriting` (viết copy)

---

## III. 📧 Nhóm Email & Tự Động Hóa

### 11. email-sequence
**Mục đích**: Thiết kế chuỗi email tự động (drip campaigns) cho mọi mục đích lifecycle.

**Quy trình**:
```
Xác định loại sequence → Hiểu audience & trigger
→ Thiết kế flow (số email, timing, delays) → Viết từng email (Hook→Context→Value→CTA)
→ Thiết lập exit conditions → Đo lường & tối ưu
```

- **Loại sequence**: Welcome (5-7 emails/12-14 ngày), Lead Nurture (6-8 emails/2-3 tuần), Re-engagement (3-4 emails/2 tuần), Onboarding (5-7 emails/14 ngày)
- **Nguyên tắc**: 1 email = 1 mục tiêu, 1 CTA. Giá trị trước yêu cầu.
- **Output**: Sequence overview + từng email chi tiết (subject, preview, body, CTA, timing)
- **Liên kết**: → `churn-prevention` (win-back email), → `onboarding-cro` (phối hợp in-app), → `popup-cro` (capture email)

---

## IV. 🔍 Nhóm SEO & Tìm Kiếm

### 12. seo-audit
**Mục đích**: Kiểm tra và chẩn đoán vấn đề SEO trên website.

**Quy trình**:
```
Crawl & phân tích kỹ thuật → Kiểm tra on-page (title, meta, headings, content)
→ Đánh giá backlinks & authority → Phân tích Core Web Vitals
→ Kiểm tra mobile-friendliness → Tổng hợp issues theo priority → Đề xuất khắc phục
```

- **Output**: Danh sách issues với mức độ ảnh hưởng, đề xuất khắc phục, thứ tự ưu tiên
- **Liên kết**: → `schema-markup` (structured data), → `programmatic-seo` (SEO quy mô), → `ai-seo` (AI search)

---

### 13. ai-seo
**Mục đích**: Tối ưu nội dung để được AI search engines (ChatGPT, Perplexity, Google AI Overviews) trích dẫn.

**Quy trình**:
```
Audit AI visibility hiện tại (test 10-20 queries trên ChatGPT/Perplexity/Google)
→ Phân tích citation patterns → Kiểm tra content extractability
→ Kiểm tra robots.txt cho AI bots → Tối ưu 3 trụ cột:
  Pillar 1: Structure (làm nội dung trích xuất được)
  Pillar 2: Authority (làm nội dung đáng trích dẫn)
  Pillar 3: Presence (xuất hiện nơi AI tìm kiếm)
→ Theo dõi AI visibility định kỳ
```

- **Nghiên cứu Princeton GEO**: Cite sources (+40%), Statistics (+37%), Quotations (+30%), Authoritative tone (+25%)
- **Output**: Audit AI visibility + recommendations + monitoring plan
- **Liên kết**: → `seo-audit`, → `schema-markup`, → `content-strategy`, → `competitor-alternatives`

---

### 14. schema-markup
**Mục đích**: Triển khai structured data (JSON-LD) để search engines hiểu nội dung và bật rich snippets.

**Quy trình**:
```
Audit schema hiện tại → Xác định loại schema cần thiết (Article, FAQ, Product, HowTo...)
→ Tạo JSON-LD markup → Validate bằng Schema.org Validator
→ Triển khai → Kiểm tra rich results
```

- **Output**: JSON-LD code cho từng trang, hướng dẫn triển khai
- **Liên kết**: → `seo-audit` (SEO tổng thể), → `ai-seo` (AI search visibility)

---

### 15. programmatic-seo
**Mục đích**: Tạo hàng trăm/ngàn trang SEO từ templates và dữ liệu.

**Quy trình**:
```
Xác định dạng trang (location, comparison, integration, directory...)
→ Nghiên cứu từ khóa quy mô → Thiết kế template trang
→ Thu thập/tổ chức dữ liệu → Tạo trang hàng loạt
→ Đảm bảo unique value (tránh thin content) → Internal linking strategy
```

- **Dạng trang phổ biến**: [Keyword] + [City], [Tool A] vs [Tool B], [Product] + Integration, Directory listings
- **Output**: Template design, data schema, sample pages, deployment plan
- **Liên kết**: → `seo-audit`, → `schema-markup`, → `competitor-alternatives`

---

## V. 📊 Nhóm Đo Lường & Thử Nghiệm

### 16. analytics-tracking
**Mục đích**: Thiết kế và triển khai hệ thống tracking (GA4, GTM, UTM) cung cấp dữ liệu hành động.

**Quy trình**:
```
Xác định quyết định cần dữ liệu → Thiết kế tracking plan (events, properties, conversions)
→ Đặt naming conventions (object_action format)
→ Triển khai GA4/GTM/Data Layer → UTM strategy → Debug & validate
→ Tạo tài liệu tracking plan
```

- **Nguyên tắc**: Track for Decisions (không phải data). Quality > Quantity. Naming conventions nhất quán.
- **Output**: Tracking plan document (events table, custom dimensions, conversions, UTM guide)
- **Liên kết**: → `ab-test-setup` (đo lường thí nghiệm), → `page-cro` (dùng data để tối ưu)

---

### 17. ab-test-setup
**Mục đích**: Thiết kế A/B test có tính thống kê chính xác, tạo kết quả hành động.

**Quy trình**:
```
Xác định bối cảnh & baseline → Xây dựng hypothesis (structured format)
→ Chọn loại test (A/B, A/B/n, MVT, Split URL)
→ Tính sample size → Chọn metrics (Primary + Secondary + Guardrail)
→ Thiết kế variants → Phân bổ traffic → Pre-launch checklist
→ Chạy test (KHÔNG peek) → Đạt sample size → Phân tích kết quả → Ghi tài liệu
```

- **Hypothesis format**: "Because [observation], we believe [change] will cause [expected outcome] for [audience]. We'll know this is true when [metrics]."
- **Output**: Test plan, hypothesis document, results analysis, decision + learnings
- **Liên kết**: → `page-cro` (ý tưởng test), → `analytics-tracking` (tracking), → `copywriting` (variant copy)

---

## VI. 💰 Nhóm Quảng Cáo Trả Phí

### 18. paid-ads
**Mục đích**: Tạo, tối ưu và scale chiến dịch quảng cáo trả phí trên các nền tảng.

**Quy trình**:
```
Xác định mục tiêu & ngân sách → Chọn nền tảng (Google/Meta/LinkedIn/TikTok/X)
→ Thiết kế cấu trúc campaign (Account→Campaign→Ad Set→Ad)
→ Naming conventions → Audience targeting → Creative development
→ Budget allocation (70% proven / 30% testing)
→ Tracking setup → Launch → Optimize (CPA, CTR, CPM levers)
→ Retargeting theo funnel stage → Reporting & attribution
```

- **Nền tảng**: Google (high-intent search), Meta (demand gen), LinkedIn (B2B), TikTok (younger), X (tech)
- **Output**: Campaign plan, audience strategy, creative briefs, optimization playbook
- **Liên kết**: → `ad-creative` (tạo creative quy mô), → `copywriting` (landing page), → `analytics-tracking` (conversion tracking)

---

## VII. 🎯 Nhóm Tối Ưu Chuyển Đổi (CRO)

### 19. page-cro
**Mục đích**: Phân tích và tối ưu conversion rate cho mọi loại trang marketing.

**Quy trình**:
```
Thu thập dữ liệu (traffic, conversion rate, heatmaps, user recordings)
→ Phân tích trang theo CRO framework
→ Đánh giá: Hero section, Value proposition, Social proof, CTA, Trust signals
→ Xác định issues & cơ hội → Ưu tiên theo impact
→ Đề xuất cải thiện cụ thể → A/B test ideas
```

- **Output**: Audit report (findings → impact → recommendations → priority), test hypotheses
- **Liên kết**: → `copywriting` (viết lại copy), → `form-cro` (tối ưu form), → `popup-cro` (popups), → `ab-test-setup` (test)

---

### 20. form-cro
**Mục đích**: Tối ưu mọi loại form KHÔNG phải signup — lead capture, contact, demo, survey, checkout.

**Quy trình**:
```
Audit form hiện tại (số fields, completion rate, drop-off points)
→ Đánh giá từng field (cần thiết? có đóng góp vào follow-up?)
→ Áp dụng nguyên tắc "Every Field Has a Cost"
→ Tối ưu layout (single column, label placement, field types)
→ Quyết định single-step vs multi-step → CTA optimization
→ Trust signals (privacy, social proof) → Mobile optimization
→ A/B test ideas
```

- **Output**: Form audit, redesign recommendations, experiment ideas
- **Liên kết**: → `signup-flow-cro` (signup form), → `popup-cro` (form trong popup), → `page-cro` (trang chứa form)

---

### 21. popup-cro
**Mục đích**: Tạo và tối ưu popups/modals/banners mà convert mà không gây phiền.

**Quy trình**:
```
Xác định mục đích popup (email capture, lead magnet, discount, exit intent)
→ Chọn trigger strategy (time, scroll, exit intent, click, behavior)
→ Thiết kế copy (headline formula, CTA, decline option)
→ Quy tắc hiển thị (frequency capping, audience targeting, page rules)
→ Compliance (GDPR, accessibility, Google guidelines)
→ Đo lường (impression rate, conversion rate, close rate)
```

- **Benchmarks**: Email popup 2-5%, Exit intent 3-10%, Click-triggered 10%+
- **Output**: Popup design (type, trigger, targeting, frequency, copy, design notes)
- **Liên kết**: → `form-cro` (form trong popup), → `email-sequence` (sau khi capture), → `page-cro` (trang xung quanh)

---

### 22. signup-flow-cro
**Mục đích**: Tối ưu luồng đăng ký/tạo tài khoản/activate trial.

**Quy trình**:
```
Audit signup flow hiện tại → Xác định friction points
→ Giảm số fields tối thiểu → Tối ưu social login options
→ Progressive profiling (hỏi thêm sau) → Inline validation
→ CTA optimization → Post-signup redirect strategy
→ A/B test ideas
```

- **Output**: Signup flow audit, redesign recommendations, experiment ideas
- **Liên kết**: → `onboarding-cro` (sau signup), → `form-cro` (lead capture khác signup)

---

### 23. onboarding-cro
**Mục đích**: Tối ưu trải nghiệm sau đăng ký để user đạt "aha moment" nhanh nhất.

**Quy trình**:
```
Xác định Aha Moment (hành động tương quan mạnh nhất với retention)
→ Thiết kế onboarding flow (Product-first / Guided setup / Value-first)
→ Onboarding checklist (3-7 items, quick wins first)
→ Empty states (cơ hội, không phải dead-end)
→ Multi-channel coordination (email + in-app)
→ Xử lý stalled users → Đo lường (activation rate, time to activation, Day 1/7/30 retention)
```

- **Formula**: Signup → Step 1 → Step 2 → Activation → Retention, tìm drop-off lớn nhất
- **Output**: Onboarding flow design, checklist, email triggers, metrics plan
- **Liên kết**: → `signup-flow-cro` (trước onboarding), → `email-sequence` (email hỗ trợ), → `paywall-upgrade-cro` (chuyển đổi paid)

---

### 24. paywall-upgrade-cro
**Mục đích**: Tạo và tối ưu paywall, upgrade screen, upsell modal trong sản phẩm.

**Quy trình**:
```
Xác định loại paywall (feature gate, usage limit, trial expiration, time-based)
→ Thiết kế screen components (headline, value demo, comparison, pricing, social proof, CTA, escape hatch)
→ Xác định timing (sau aha moment, KHÔNG trong onboarding)
→ Quy tắc frequency (limit per session, cool-down)
→ Tối ưu upgrade flow (minimize steps, pre-fill info)
→ Post-upgrade experience → A/B test
```

- **Nguyên tắc**: Value Before Ask. Show Don't Tell. Respect the No.
- **Output**: Paywall design, copy, timing rules, metrics plan
- **Liên kết**: → `churn-prevention` (sau upgrade), → `onboarding-cro` (trước upgrade), → `page-cro` (public pricing page)

---

## VIII. 🔄 Nhóm Giữ Chân & Tăng Trưởng

### 25. churn-prevention
**Mục đích**: Giảm churn cả voluntary (khách hàng chọn hủy) và involuntary (thanh toán thất bại).

**Quy trình — 3 chế độ**:

**Chế độ 1: Xây cancel flow**
```
Trigger (click Cancel) → Exit Survey (hỏi lý do)
→ Dynamic Save Offer (khớp offer với lý do) → Confirmation → Post-Cancel
```

**Chế độ 2: Tối ưu flow hiện có**
```
Phân tích dữ liệu cancel → Xác định patterns → Cải thiện save rate
```

**Chế độ 3: Thiết lập dunning (payment recovery)**
```
Pre-dunning (card expiry alerts) → Smart Retry (by decline type)
→ Dunning email sequence (4 emails/10 ngày) → Grace period → Hard cancel
```

- **Offer-to-reason mapping**: Too expensive → Discount; Not using → Pause; Missing feature → Roadmap; Switching → Comparison + discount
- **Metrics**: Monthly churn rate, Cancel flow save rate (target 25-35%), Dunning recovery (target 50-60%)
- **Liên kết**: → `email-sequence` (win-back emails), → `paywall-upgrade-cro`, → `pricing-strategy`, → `onboarding-cro`

---

### 26. referral-program
**Mục đích**: Thiết kế và tối ưu chương trình giới thiệu/affiliate biến khách hàng thành kênh tăng trưởng.

**Quy trình**:
```
Đánh giá product-market fit cho referral → Thiết kế incentive structure (two-sided rewards)
→ Xây dựng program mechanics (sharing, tracking, reward delivery)
→ Tối ưu viral coefficient → Đo lường & scale
```

- **Output**: Program design, incentive structure, referral flow, metrics plan
- **Liên kết**: → `email-sequence` (referral emails), → `marketing-psychology` (viral loops)

---

### 27. launch-strategy
**Mục đích**: Lên kế hoạch ra mắt sản phẩm/tính năng tạo momentum và chuyển đổi.

**Quy trình — 5 Phase**:
```
Phase 1: Internal Launch (feedback từ friendly users)
→ Phase 2: Alpha Launch (landing page + early access)
→ Phase 3: Beta Launch (teasers, influencers, waitlist)
→ Phase 4: Early Access Launch (leak details, usage data, PMF survey)
→ Phase 5: Full Launch (open signups, charge, announce everywhere)
```

- **ORB Framework**: Owned channels (email, blog) → Rented channels (social, marketplaces) → Borrowed channels (guest content, influencers)
- **Product Hunt strategy**: Pre-launch relationships → Optimize listing → All-day engagement → Post-launch follow-up
- **Output**: Phased launch plan, channel strategy, launch checklist, post-launch marketing plan
- **Liên kết**: → `marketing-ideas` (launch tactics), → `email-sequence` (launch emails), → `page-cro` (landing page)

---

## IX. 🛠️ Nhóm Công Cụ & So Sánh

### 28. free-tool-strategy
**Mục đích**: Lên kế hoạch và đánh giá free tools phục vụ marketing (lead gen, SEO, brand awareness).

**Quy trình**:
```
Ideation (pain points → search demand → validate)
→ Chọn loại tool (Calculator, Generator, Analyzer, Tester, Library, Interactive)
→ Lead capture strategy (gated vs ungated) → SEO considerations
→ Build vs Buy decision → MVP scope → Evaluation Scorecard (8 yếu tố, điểm 1-5)
```

- **Output**: Tool concept, evaluation scorecard, MVP plan, lead capture strategy
- **Liên kết**: → `page-cro` (landing page), → `seo-audit`, → `analytics-tracking`, → `email-sequence` (nurture leads)

---

### 29. competitor-alternatives
**Mục đích**: Tạo trang so sánh đối thủ/alternative pages cho SEO và sales enablement.

**Quy trình**:
```
Nghiên cứu sâu đối thủ (product, pricing, reviews, customer feedback)
→ Tạo centralized competitor data → Chọn format trang:
  Format 1: [Competitor] Alternative (singular — user muốn chuyển)
  Format 2: [Competitor] Alternatives (plural — user đang nghiên cứu)
  Format 3: You vs [Competitor] (so sánh trực tiếp)
  Format 4: [Competitor A] vs [Competitor B] (capture traffic đối thủ)
→ Viết nội dung (TL;DR, comparison table, who it's for, migration path)
→ SEO optimization → Cập nhật định kỳ
```

- **Nguyên tắc**: Honesty Builds Trust — thừa nhận điểm mạnh đối thủ, rõ ràng ai nên dùng sản phẩm nào
- **Output**: Competitor data files, full page content, page set plan (ưu tiên theo search volume)
- **Liên kết**: → `programmatic-seo` (tạo quy mô), → `copywriting` (viết copy), → `seo-audit`, → `schema-markup`

---

## Sơ Đồ Liên Kết Giữa Các Skill

```mermaid
graph TD
    PMC[product-marketing-context] --> |"Tham chiếu bởi TẤT CẢ skills"| ALL[29 Skills]

    subgraph "🧠 Chiến Lược"
        CS[content-strategy]
        MI[marketing-ideas]
        MP[marketing-psychology]
        PS[pricing-strategy]
    end

    subgraph "✍️ Nội Dung"
        CW[copywriting]
        CE[copy-editing]
        AC[ad-creative]
        CE2[cold-email]
        SC[social-content]
    end

    subgraph "🔍 SEO"
        SA[seo-audit]
        AI[ai-seo]
        SM[schema-markup]
        PSEO[programmatic-seo]
    end

    subgraph "🎯 CRO"
        PC[page-cro]
        FC[form-cro]
        PO[popup-cro]
        SF[signup-flow-cro]
        OB[onboarding-cro]
        PW[paywall-upgrade-cro]
    end

    subgraph "🔄 Giữ Chân"
        CP[churn-prevention]
        RP[referral-program]
        LS[launch-strategy]
    end

    CS --> CW
    CW --> CE
    AC --> PA[paid-ads]
    PA --> CW
    SF --> OB --> PW --> CP
    CP --> ES[email-sequence]
    SA --> SM
    SA --> AI
    SA --> PSEO
    MI --> CS
    MP --> PC
    PS --> PC
```

---

## Bảng Tra Cứu Nhanh: "Tôi Cần Làm Gì?"

| Bạn muốn... | Dùng skill |
|---|---|
| Thiết lập nền tảng marketing | `product-marketing-context` |
| Lên kế hoạch nội dung | `content-strategy` |
| Viết copy cho website | `copywriting` |
| Chỉnh sửa copy hiện có | `copy-editing` |
| Tạo quảng cáo | `ad-creative` + `paid-ads` |
| Viết cold email | `cold-email` |
| Tạo email tự động | `email-sequence` |
| Đăng mạng xã hội | `social-content` |
| Kiểm tra SEO | `seo-audit` |
| Tối ưu cho AI search | `ai-seo` |
| Thêm structured data | `schema-markup` |
| Tạo trang SEO hàng loạt | `programmatic-seo` |
| Thiết lập tracking | `analytics-tracking` |
| Chạy A/B test | `ab-test-setup` |
| Tối ưu trang chuyển đổi | `page-cro` |
| Tối ưu form | `form-cro` |
| Tạo popup hiệu quả | `popup-cro` |
| Tối ưu signup | `signup-flow-cro` |
| Tối ưu onboarding | `onboarding-cro` |
| Tạo paywall/upgrade | `paywall-upgrade-cro` |
| Giảm churn | `churn-prevention` |
| Tạo referral program | `referral-program` |
| Ra mắt sản phẩm | `launch-strategy` |
| Thiết kế giá | `pricing-strategy` |
| Tìm ý tưởng marketing | `marketing-ideas` |
| Áp dụng tâm lý marketing | `marketing-psychology` |
| Tạo free tool marketing | `free-tool-strategy` |
| Tạo trang so sánh đối thủ | `competitor-alternatives` |
