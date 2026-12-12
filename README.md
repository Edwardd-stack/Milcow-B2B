<div align="center">

# 🥛 Milcow — B2B 유제품 거래 플랫폼

**B2B dairy trading platform**

원유 · 유제품을 톤 단위로 구매하고 공급 계약 · 창고 픽업 · 품질 추적까지 한 곳에서 처리하는 B2B 플랫폼입니다.<br/>
Buy raw milk and dairy products by the ton, sign supply contracts, pick up at a warehouse and trace every lot — in one place.

🌐 **[milcow-b2b.vercel.app](https://milcow-b2b.vercel.app)** &nbsp;·&nbsp; 📘 API docs (Swagger): [milcow-api-us.onrender.com/api/docs](https://milcow-api-us.onrender.com/api/docs)

`한국어` · `English` · `O'zbekcha`

</div>

> 🧪 **데모 · Demo** — 로그인 화면의 데모 버튼으로 **구매자 · 관리자 · 창고 직원** 계정을 바로 체험할 수 있습니다. 결제는 토스페이먼츠 **테스트 모드**이고 데모 데이터는 매일 아침 초기화됩니다.<br/>
> One click on the login page opens a **buyer, admin or warehouse staff** demo account. Payments run in Toss Payments **test mode** and demo data is reset every morning.<br/>
> ⏱ 무료 서버라 첫 요청에 30~50초 걸릴 수 있습니다 · The free API server may take 30–50 s to wake up.

---

## ⏱ 30초 요약 · At a glance

| | |
|---|---|
| **무엇을 · What** | 유가공 업체를 위한 원유 B2B 거래 — 대량 주문, 월 단위 공급 계약, 창고 픽업, 로트(Lot) 품질 추적 |
| **역할 · Role** | 1인 개발 — 기획 · ER 설계 · NestJS API · Next.js 웹 · 관리자 화면 · AI 기능 · 배포 |
| **핵심 · Highlights** | ① 계약 → 매월 주문 자동 생성 (cron) ② 픽업 슬롯 초과 예약을 DB 제약으로 차단 ③ 원유 로트 QR 품질 이력 ④ RAG 챗봇 · AI 계약 초안 · 관리자 AI 코파일럿 |
| **규모 · Scale** | PostgreSQL 16개 테이블 · NestJS 모듈 17개 · 3개 언어 (ko / en / uz) |

---

## ✨ 주요 기능 · Features

### 구매자 · Buyer
| 기능 | 설명 · Description |
|---|---|
| 🛒 **대량 주문** · Bulk orders | 톤 단위 주문, 배송 또는 창고 픽업 선택, 토스페이먼츠 결제 (테스트 모드) |
| 📄 **공급 계약** · Supply contracts | 기간 · 월 물량 · 고정 단가 · 부가 서비스(콜드체인 · 품질검사 등) 선택 → 관리자 승인 후 **매월 주문이 자동 생성** · PDF 계약서 |
| 🤖 **AI 계약 초안** · AI contract draft | 요구 사항을 문장으로 쓰면 Gemini가 **구조화된 계약 초안(JSON)** 을 만들어 폼을 채움 |
| 🔥 **잉여 원유 거래소** · Surplus exchange | 유통기한이 가까운 원유 로트를 할인가로 판매, 결제 전까지 **30분 홀드**, 미결제 시 자동 해제 |
| 🧾 **원유 여권** · Milk passport | 로트별 착유 시각 · 세균수/체세포수 등급 · 온도 기록 · 탄소 배출량을 **QR 코드**로 확인 |
| 🚚 **픽업 예약** · Warehouse pickup | 창고 · 시간 슬롯 선택 → 픽업 코드 발급 → 상태가 **실시간**으로 변경 (Socket.IO) |
| 🗺 **농장 · 창고 지도** · Map | 카카오맵에 농장 · 창고 표시, 배송 차량 이동 시뮬레이션 |
| 💬 **RAG 챗봇** · RAG chatbot | 서비스 문서(ko/en/uz)에서 관련 내용을 찾아 **문서 근거로만** 답변 |

### 관리자 · 직원 · Admin & staff
| 기능 | 설명 · Description |
|---|---|
| 📊 대시보드 · Dashboard | 매출 · 주문 · 계약 현황 |
| 📦 주문 / 계약 / 문의 관리 | 상태 변경 · 계약 승인 · 반려(사유 표시) · 문의 답변 처리 |
| 🧠 **AI 운영 코파일럿** · Ops copilot | "이번 달 매출은?" 같은 질문 → Gemini **function calling**으로 매출 요약 · 상위 고객 · 재고 부족 · 계약 파이프라인 조회 |
| 🏷 상품 관리 · Products | 상품 등록 · 수정 (SKU 서버 자동 생성) |
| 🔑 **창고 직원** · Staff | 픽업 코드 확인 → 상차 · 준비 · 출고 단계 업데이트 |

---

## 🧠 기술적 의사결정 · Engineering decisions

| 문제 · Problem | 해결 · Solution |
|---|---|
| 계약 주문 생성 cron이 두 번 실행되면 주문이 중복됨 | `@@unique([contractId, orderScheduledDate])` — 같은 계약 · 같은 날짜의 주문은 DB가 하나만 허용 → cron을 다시 실행해도 안전 |
| 픽업 슬롯 동시 예약 시 정원 초과 | `slotBooked`를 `0..slotCapacity` **CHECK 제약**(마이그레이션)으로 보호 → 코드가 아닌 DB가 막음 |
| 상품 가격이 바뀌면 과거 주문 금액도 바뀜 | 주문 시점 단가(`itemPricePerTon`) · 서비스 가격(`servicePrice`)을 **스냅샷**으로 저장 |
| 잉여 원유를 결제 없이 붙잡아 두는 문제 | `orderHoldUntil` (30분) + 10분마다 도는 스케줄러가 미결제 홀드를 자동 취소하고 로트 잔량을 되돌림 |
| 데모 계정이 실제 데이터를 바꿀 수 있음 | `memberIsDemo` 플래그 — 데모 계정은 데모 데이터만 수정 가능, 데모 로그인은 IP당 rate limit |
| LLM이 문서에 없는 내용을 지어냄 | RAG: pgvector 유사도 검색으로 상위 5개 청크만 컨텍스트로 전달하고 **문서 밖 질문은 답하지 않음**, 모든 AI 호출은 `ai_logs`에 기록 |
| 무료 Render 서버가 밤에 잠듦 | GitHub Actions(헤드리스 Chrome)로 아침에 깨우고 cron-job.org가 10분마다 ping, 야간 cron은 06:00 이후로 이동 |

## 🔥 트러블슈팅 · Troubleshooting

**배포 후 AI 기능만 실패한 문제 · AI failed only in production**
- **문제:** 로컬에서는 정상인데 배포된 API(싱가포르 리전)에서는 Gemini 요청이 지역 제한으로 거부되었습니다.
- **해결:** API(Render)와 DB(Neon)를 **미국 리전으로 이전**했습니다. `pg_dump` / `pg_restore`로 운영 데이터를 그대로 옮기고 프론트엔드의 API 주소만 바꿔 서비스 중단 없이 복구했습니다.
- **Lesson:** 외부 API를 쓸 때는 서버 리전도 요구 사항입니다 · Server region is part of an external API's requirements.

---

## 🏗 아키텍처 · Architecture

```
apps/web  (Next.js · Vercel) ──REST + JWT cookie──▶  apps/api  (NestJS · Render)  ──Prisma──▶  PostgreSQL + pgvector (Neon)
         ◀────────── Socket.IO (pickup status) ─────────┘   │
                                                            ├──▶ Toss Payments API
                                                            └──▶ Google Gemini API (chat · embeddings · function calling)
packages/shared — 프론트엔드와 백엔드가 함께 쓰는 타입 · enum · Shared types and enums
```

- **모노레포 · Monorepo:** Turborepo + pnpm workspace
- **API:** 기능별 모듈 (`modules/<feature>/` 안에 controller · service · dto), 전역 prefix `/api/v1`, Swagger 문서
- **스케줄러 · Cron (Asia/Seoul):** 06:05 픽업 슬롯 생성 · 06:10 계약 월 주문 생성 · 06:15 데모 초기화 · 06~23시 매시 20분 원유 로트 입고 · 10분마다 홀드 해제

## 🗂 ER 다이어그램 · Data model

<p align="center"><img src="docs/erd.png" alt="Milcow ER diagram" width="100%" /></p>

PostgreSQL 16개 테이블 · 주황색은 핵심 테이블(members · contracts · orders · warehouses · products) · 16 tables, core tables in orange.

---

## 🛠 기술 스택 · Tech stack

**Frontend** — Next.js (App Router) · React · TypeScript · Tailwind CSS · TanStack Query · next-intl (ko/en/uz) · Socket.IO client · Kakao Map<br/>
**Backend** — NestJS · TypeScript · Prisma · PostgreSQL · pgvector · Socket.IO · @nestjs/schedule · Swagger · class-validator · Throttler · PDFKit<br/>
**Auth** — JWT (httpOnly cookie) · Kakao / Google 로그인 · 역할 BUYER / STAFF / ADMIN<br/>
**AI** — Google Gemini API: RAG (embeddings + pgvector) · structured output · function calling<br/>
**Payment** — Toss Payments (테스트 모드 · test mode)<br/>
**Infra** — Turborepo · pnpm · Docker (로컬 PostgreSQL) · Vercel · Render · Neon · GitHub Actions

## 📁 폴더 구조 · Structure

```
Milcow-B2B/
├── apps/
│   ├── web/                 # Next.js — 고객 화면 + /admin (역할별 화면)
│   │   └── src/app/[locale]/   products · contracts · surplus · passport · map · orders · checkout · admin/*
│   └── api/                 # NestJS REST API
│       ├── prisma/schema/   # 도메인별 *.prisma 파일 (member, order, contract, lot ...)
│       ├── knowledge/       # RAG 문서 (ko / en / uz)
│       └── src/modules/     # auth · member · product · order · payment · contract · pickup
│                            # lot · warehouse · farm · inquiry · admin · ai · realtime · demo · health
├── packages/shared/         # 공통 타입 · enum
├── docker-compose.yml       # 로컬 PostgreSQL 17 + pgvector
└── docs/                    # ER 다이어그램
```

## 🚀 로컬 실행 · Run locally

**Requirements:** Node.js 22+ · pnpm (`corepack enable pnpm`) · Docker Desktop

```bash
cp .env.example .env                          # 루트 · root (Docker PostgreSQL)
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
pnpm install
pnpm db:up                    # PostgreSQL (Docker)
pnpm db:migrate               # 마이그레이션 · migrations
pnpm db:seed                  # 데모 데이터 · demo data
pnpm dev                      # web http://localhost:3001 · api http://localhost:3000/api/docs
```

---

<div align="center">

Made by **[Edwardd-stack](https://github.com/Edwardd-stack)** · 2026

</div>
