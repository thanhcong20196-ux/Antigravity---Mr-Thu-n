# Marketing Skills — Antigravity AI Agent

Bộ sưu tập 29 AI Agent Skills chuyên về marketing, được chuẩn hóa theo cấu trúc **Antigravity AI Agent**.

## Cấu trúc thư mục

```
_agents/
├── skills/                    # 29 marketing skills
│   └── skill-name/
│       ├── SKILL.md           # Bắt buộc — hướng dẫn chính
│       └── references/        # Tùy chọn — tài liệu chi tiết
├── references/
│   └── tools/                 # 58 integration guides (API docs)
└── README.md                  # File này
```

## Danh sách Skills

### Conversion Optimization
| Skill | Mô tả |
|-------|--------|
| `page-cro` | Tối ưu bất kỳ trang marketing nào |
| `signup-flow-cro` | Tối ưu luồng đăng ký |
| `onboarding-cro` | Tối ưu trải nghiệm sau đăng ký |
| `form-cro` | Tối ưu form thu lead |
| `popup-cro` | Tối ưu popup, modal, overlay |
| `paywall-upgrade-cro` | Tối ưu paywall/upgrade trong app |

### Content & Copy
| Skill | Mô tả |
|-------|--------|
| `copywriting` | Viết copy cho trang marketing |
| `copy-editing` | Chỉnh sửa, polish copy |
| `cold-email` | Email B2B cold outreach |
| `email-sequence` | Chuỗi email tự động |
| `social-content` | Nội dung mạng xã hội |
| `content-strategy` | Chiến lược nội dung |

### SEO & Discovery
| Skill | Mô tả |
|-------|--------|
| `seo-audit` | Kiểm tra SEO kỹ thuật và on-page |
| `ai-seo` | Tối ưu cho AI search (AEO, GEO, LLMO) |
| `programmatic-seo` | Tạo trang quy mô lớn |
| `competitor-alternatives` | Trang so sánh và thay thế |
| `schema-markup` | Structured data |

### Paid & Distribution
| Skill | Mô tả |
|-------|--------|
| `paid-ads` | Chiến dịch Google, Meta, LinkedIn |
| `ad-creative` | Tạo ad creative hàng loạt |

### Measurement & Testing
| Skill | Mô tả |
|-------|--------|
| `analytics-tracking` | Thiết lập tracking sự kiện |
| `ab-test-setup` | Thiết kế thí nghiệm A/B |

### Retention
| Skill | Mô tả |
|-------|--------|
| `churn-prevention` | Cancel flows, save offers, dunning |

### Growth Engineering
| Skill | Mô tả |
|-------|--------|
| `free-tool-strategy` | Công cụ marketing miễn phí |
| `referral-program` | Chương trình giới thiệu/affiliate |

### Strategy & Monetization
| Skill | Mô tả |
|-------|--------|
| `marketing-ideas` | 140 ý tưởng marketing SaaS |
| `marketing-psychology` | Tâm lý học & mental models |
| `launch-strategy` | Ra mắt sản phẩm |
| `pricing-strategy` | Chiến lược giá, gói, monetization |
| `product-marketing-context` | Tài liệu bối cảnh sản phẩm |

## Cách sử dụng

Skills tự động được Antigravity nhận diện khi đặt trong thư mục `_agents/skills/`. Chỉ cần hỏi về các tác vụ marketing, AI sẽ tự động áp dụng skill phù hợp.

## Tool Integration Guides

Xem `references/tools/` cho hướng dẫn tích hợp API của 58 công cụ marketing (GA4, Stripe, Mailchimp, Meta Ads, v.v.).

## Nguồn gốc

Dựa trên [Marketing Skills](https://github.com/coreyhaines31/marketingskills) bởi Corey Haines. License: MIT.
