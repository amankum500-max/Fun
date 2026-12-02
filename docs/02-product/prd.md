# Product Requirements Document (PRD)

## 1. Overview
- Product name: [XYZ]
- One-liner: "Short videos ka AI-powered social app"
- Platform: iOS, Android, Web

## 2. Problem
Users ko personalized short-video content chahiye jo unki language
aur interest ke hisaab se ho.

## 3. Goals (V1)
- 100K users in 3 months
- 20 min average daily watch time
- 40% D7 retention

## 4. Core Features (MVP)
| # | Feature | Priority | Owner |
|---|---------|----------|-------|
| 1 | Signup/Login (OTP + OAuth) | Must | Backend |
| 2 | Video upload + editor | Must | Mobile |
| 3 | For You feed (AI) | Must | ML |
| 4 | Like/Comment/Share | Must | Backend |
| 5 | Profile + Follow | Must | Backend |
| 6 | Push notifications | Should | Backend |
| 7 | Search | Should | Backend |
| 8 | DMs | Won't (V2) | - |

## 5. Non-Functional Requirements
- Feed load: < 500ms (p95)
- Video start: < 1s
- Uptime: 99.9%
- Scale: 1M DAU

## 6. Success Metrics
- DAU, D7 retention, watch time, uploads/day

## 7. Open Questions
- [ ] Monetization V1 me chahiye ya nahi?
- [ ] Live streaming V2 me?
