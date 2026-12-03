# Jet-Rag

[![CI](https://github.com/woongminKi/Jet-Rag/actions/workflows/ci.yml/badge.svg)](https://github.com/woongminKi/Jet-Rag/actions/workflows/ci.yml)

> 한국 직장인을 위한 멀티포맷 RAG 기반 개인 지식 에이전트.
>
> "정리하지 않아도, 기억의 단편으로 꺼내 쓰는 앱."

> **2026-12-03 운영 종료.** Supabase 프로젝트를 삭제해 데모·API 는 더 이상 동작하지 않는다. 아래는 운영 당시의 기록이다. 경위: `work-log/2026-12-03 운영 종료 — 과금 연결 파악과 서비스 삭제.md`

**상태**: v0.1 MVP — **production live** (2026-05-18 배포 → 2026-05-19 도메인 부착 → 2026-05-21 D1+D2 ship + E4 fix) / **2026-09-08 백엔드 Railway FastAPI → Supabase Edge Functions 이관 완료** (앱 라우트 33건 전부 Edge) / 검색 정확도 80% PRD **M0~M2 완료** (top-1 0.7966 — 0.80 게이트 noise band 내 사실상 달성, M2 W-4 `beb83b4`) / 마이그레이션 **29개**.
**목적**: **이직 포트폴리오** + 페르소나 A (한국 직장인) 개인 지식 보조. 공공·대기업 비IT 실무자가 일상적으로 받는 HWP/HWPX·PDF·DOCX·이미지·URL 자료를 자연어로 역검색.

## 🚀 라이브 사이트

**👉 <https://jetrag.woong-s.com>** — 로그인 없이 즉시 사용 가능. 미리 인덱싱된 **14개 한국어 문서**(사업보고서·법률판례·정책·학술논문·이력서) 위에서 검색·답변 시연.

### 추천 검색어

홈 화면 검색바 아래 칩을 클릭하면 즉시 검색됩니다. 또는 직접 입력:

| 추천 query | 시연 포인트 |
|---|---|
| `2026 한국 경제 성장률 전망` | sample-report 경제전망 + 정량 답변 (성장률·물가·경상수지) |
| `SK 사업보고서 매출 흐름` | DART 공시 PDF 표 데이터 vision OCR |
| `하도급 직접지급합의 묵시적 해지 요건` | 법률 RAG (복잡한 한국어 문장 + 판례 인용) |
| `데이터센터 산업 활성화 지원 사업 내용` | 정책 문서 다중 단락 추론 |
| `기웅민 이력서 프로젝트 경험` | 본인 이력서 — 자기소개 query 어필 |

### 현재 운영 모드 — 데모 병행 (수익화 W1)

- **익명 방문자**: owner 인덱싱 12 docs 위에서 검색·답변·태그 탐색 read-only 데모 (온보딩 퍼널)
- **로그인 유저**: `/ingest` 업로드 → 본인 user_id 격리 컨텍스트 (RLS 마이그 019/020) 에서 인제스트·검색·답변
- **쓰기 게이트**: 업로드·재인제스트·feedback·eval 7 endpoint 는 `require_authenticated_user` — 익명 시 401
- **admin 게이트**: `require_admin` — 익명 fallback 은 user_id 가 owner 와 같아도 403 (is_authenticated 체크)
- **일일 rate limit (W2)**: 익명 데모(IP 기준)·로그인 사용자(user_id 기준) 모두 일일 답변 50회 상한 — 초과 시 429. `JETRAG_RATE_LIMIT_ANSWERS_PER_DAY` ENV 로 조정(0=무제한). 업로드는 일일 상한 대신 **분당 60건**(`upload_burst`) 남용 방지다.
- **플랜 quota (W3 → 2026-09-15 계량 교체, 마이그 031)**: 문서 수 대신 **저장 용량 + 월 Vision 페이지**로 잰다 — Free(1GB · 100페이지/월 · 답변 일 5회) / Pro(10GB · 1,000페이지/월 · 50회). 용량 초과는 402, Vision 페이지 초과는 잡을 `deferred_quota` 로 보류했다가 매일 00:00 KST 에 되돌린다. 한도는 `plans` 테이블 seed(UPDATE 로 조정) — **잠정값**이라 출시 전 Vision 단가 실측으로 재산정한다. 익명 데모는 W2 rate limit(429)만 적용.

### 📱 모바일에서 설치하기 (PWA)

App Store / Play Store 등록 **없이** 폰 브라우저로 직접 설치 가능 — PWA (Progressive Web App) 방식:

- **Android (Chrome)**: `jetrag.woong-s.com` → 우상단 ⋮ → **"앱 설치"** → 홈 화면 아이콘 생성
- **iOS (Safari)**: `jetrag.woong-s.com` → 하단 공유 ↑ → **"홈 화면에 추가"** → 홈 화면 아이콘 생성

설치 후 standalone (주소창 없는 풀스크린) 모드로 동작. PDF 를 다른 앱에서 Jet-Rag 로 직접 공유하는 진입점도 지원:
- **Android**: Acrobat·Drive·파일 앱의 공유 시트에서 "Jet-Rag" 한 번 탭 (PWA `share_target` 자동 등록)
- **iOS**: 단축어 앱 1회 설정 (~3분) 으로 공유 시트 진입점 추가

(공유 업로드는 로그인 세션 필요 — 익명 시 401 한국어 wrap 응답. 로그인 후 본인 user_id 격리 컨텍스트로 인제스트)

**관련 문서**:
- 비개발자 사용 가이드: [`work-log/2026-05-28 베타테스터 안내문 — Jet-Rag 설치·사용법.md`](./work-log/2026-05-28%20베타테스터%20안내문%20—%20Jet-Rag%20설치·사용법.md)
- iOS Shortcuts 설정: [`work-log/2026-05-28 iOS Shortcuts PDF 공유 가이드.md`](./work-log/2026-05-28%20iOS%20Shortcuts%20PDF%20공유%20가이드.md)
- 개발자/QA 실기기 검증: [`work-log/2026-05-28 실기기 검증 가이드 — iOS + Android.md`](./work-log/2026-05-28%20실기기%20검증%20가이드%20—%20iOS%20+%20Android.md)

## Production (live)

| 컴포넌트 | URL | 호스팅 | 월 비용 |
|---|---|---|---:|
| Frontend (custom) | <https://jetrag.woong-s.com> | Vercel Hobby | $0 |
| Frontend (default) | <https://jetrag.vercel.app> | Vercel Hobby | $0 |
| API 진입 | <https://jetrag-api.woong-s.com> | Cloudflare Workers (경로 라우팅 프록시) | $0 |
| Backend | Supabase Edge Functions 6개 (`ap-northeast-2`) | Supabase Pro | (아래 포함) |
| DB / Storage | Supabase (Seoul) | **Supabase Pro** | $25 |
| 임베딩 | `BAAI/bge-m3` via DeepInfra (always-warm) | DeepInfra pay-per-token | < $1 |
| 생성 LLM | Gemini 2.5 Flash | Google AI Studio | $0 (cap 안) |

**총 운영비**: **~$26/월** (도메인 `woong-s.com` 별도 ~$10/년 Cloudflare Registrar).

Supabase Pro $25 에는 컴퓨트 크레딧 $10(Micro 인스턴스 1개) · DB 8GB · Storage 100GB ·
egress 250GB · **Edge Function 호출 200만 건**이 포함된다 (공식 가격 페이지 확인 2026-09-08).
백엔드가 Edge Functions 로 옮겨 왔으므로 이 호출 한도가 새 관측 대상이다.

> **비용 이력**: 이관 전은 Railway $5 + Supabase Free 로 ~$5~6/월이었다.
> 2026-09-08 Supabase 를 Pro 로 올리면서 ~$26/월이 됐다. **Railway 서비스는
> 2026-09-15 삭제 완료** — `jet-rag-production.up.railway.app` 404 확인. Railway 과금 종료.
> (`work-log/2026-09-14 목적 대비 점검 + 이관 마무리 착수.md` §4.1).

**2026-09-08 — 백엔드가 Railway FastAPI 에서 Supabase Edge Functions 로 이관 완료.**
`jetrag-api.woong-s.com` 은 그대로지만 그 뒤가 바뀌었다. Cloudflare Worker 가 경로를
보고 Supabase Edge Function 으로 넘긴다 (`workers/api-proxy/src/routes.js` 가 그 표).
프론트·이메일 워커·CI 모니터 **세 진입점 모두 이 도메인만 부른다** — 앱 코드는 안 바뀌었다.

앱 라우트 **33 건(메서드 단위) 전부 Edge** 다. 이관 대상이 아니었던 건 FastAPI 가 스스로
만들던 문서 페이지 5 개(`/` · `/docs` · `/docs/oauth2-redirect` · `/openapi.json` · `/redoc`)
뿐이고, 지금은 404 다.

**검증 성과**:
- 전환 전후 앱 라우트 11 건 응답 **동일**(200/401), `/documents` 응답 **바이트 단위 일치**
- 응답 헤더로 출처 확인: `x-served-by: supabase-edge-runtime` · `x-sb-edge-region: ap-northeast-2`
- KPI #10 production P95 검색 응답 **1.705s** (게이트 2.5s 의 32% 여유, 60 warm 호출 · 2026-05-19 Railway 측정)
- DeepInfra ↔ HF Inference Providers 어댑터 swap R@10 회귀 **0.0000** (115/115 row top-5 ordering 100% 일치, W-0 cosine 0.999984 보증)

## PC 에이전트 (폴더 감시 자동 수집)

PC의 지정 폴더(다운로드·카카오톡 저장 폴더 등)에 새 문서가 들어오면 자동으로 Jet-Rag에 올린다.
맥·윈도우용 단일 실행 파일이고 따로 설치할 것이 없다.

### 설치

1. 웹 **설정 → 연결된 기기**에서 기기 토큰을 발급한다 (`jrd_…`, 발급 화면에서 한 번만 보인다).
2. [Releases](https://github.com/woongminKi/Jet-Rag/releases)에서 내 OS용 파일을 받는다.
   - 맥 (Apple Silicon): `jetrag-agent-macos-arm64`
   - 맥 (Intel): `jetrag-agent-macos-x64`
   - 윈도우: `jetrag-agent-windows-x64.exe`
3. 터미널(윈도우는 PowerShell)에서 실행한다.

```bash
chmod +x ./jetrag-agent-macos-arm64   # 맥만
./jetrag-agent-macos-arm64 init
./jetrag-agent-macos-arm64 install
```

`init` 은 최근 90일 안에 이미 폴더에 있던 문서를 세어 **"대상 137개, 412MB. 시작할까요?"** 로 물어본다.
백로그는 새로 들어오는 파일보다 뒤에서 천천히 올라간다.

### 명령

| 명령 | 하는 일 |
|---|---|
| `init` | 설정 만들기 (기기 토큰, 감시 폴더, 백로그 기간) |
| `run` | 감시 시작 (터미널을 닫으면 멈춘다) |
| `status` | 대기·처리중·완료·실패·제외 개수와 최근 문제 5건 |
| `logs --lines 100` | `~/.jetrag/agent.log` 보기 |
| `install` / `uninstall` | 로그인 시 자동 시작 등록/해제 |

설정과 원장은 `~/.jetrag/` (윈도우는 `%USERPROFILE%\.jetrag\`)에 있다.
`config.json` 에는 기기 토큰이 평문으로 들어 있어 맥·리눅스에서는 `0600` 으로 저장한다.
윈도우는 파일 권한을 따로 걸지 않으므로, 공용 PC라면 설치하지 않는 편이 낫다.

### 처음 실행할 때 경고가 뜨는 이유

코드서명·공증을 하지 않았다. 그래서:

- **맥**: "개발자를 확인할 수 없어 열 수 없습니다" → **시스템 설정 → 개인정보 보호 및 보안** 맨 아래
  "확인 없이 열기"를 누른다. 또는 `xattr -d com.apple.quarantine ./jetrag-agent-macos-arm64`.
- **윈도우**: SmartScreen "Windows의 PC 보호" → **추가 정보 → 실행**.

맥은 첫 실행 때 `~/Downloads` 접근 권한(TCC)을 물을 수 있다. 거부하면 폴더 감시가 조용히 아무것도 하지 않는다.

### 무엇을 올리고 무엇을 안 올리는가

- **올린다**: `.pdf .hwp .hwpx .docx .pptx .jpg .jpeg .png .heic .txt .md` — 50MB 이하
- **안 올린다**: 그 외 확장자, 50MB 초과, 숨김 파일, 다운로드 중인 임시 파일(`.crdownload` `.part` `~$…`)
- **지정한 폴더만 본다.** 디스크 전체를 훑지 않는다.
- 로컬에서 파일을 지워도 Jet-Rag 문서는 남는다(삭제 동기화 없음).
- 같은 파일을 다시 넣으면 sha256이 같아 **다시 올리지 않는다**.

## 아키텍처

### 고수준 (Edge 이관 후, 2026-09-08 기준)

```mermaid
flowchart TB
    User([User Browser])

    subgraph Frontend ["프론트엔드 · Vercel CDN · $0/월"]
        Vercel["Next.js 16<br/>jetrag.woong-s.com<br/>(default: jetrag.vercel.app)"]
    end

    subgraph EdgeNet ["진입 · Cloudflare Workers · $0/월"]
        Proxy["api-proxy<br/>jetrag-api.woong-s.com<br/>(routes.js 경로 표 · 33건)"]
        EmailW["email-ingest Worker<br/>@in.woong-s.com catch-all"]
    end

    subgraph Backend ["백엔드 · Supabase Edge Functions · ap-northeast-2"]
        FnSearch["api-search"]
        FnAccount["api-account"]
        FnDocs["api-documents"]
        FnAnswer["api-answer"]
        FnPay["api-payments"]
        FnWorker["api-ingest-worker<br/>(pgmq drain · pg_cron)"]
        Adapter{{"Embedding Adapter<br/>JETRAG_EMBED_PROVIDER<br/>(ENV 1줄 swap)"}}
    end

    subgraph DataLayer ["데이터 계층 · Supabase Seoul"]
        DB[("Postgres<br/>+ pgvector HNSW<br/>+ PGroonga Mecab<br/>+ pgmq · pg_cron · Vault")]
        Storage[("Supabase Storage<br/>PDF · HWP · 이미지")]
    end

    subgraph AILayer ["AI Provider 계층 · 무료 + DeepInfra <$1/월"]
        DeepInfra["DeepInfra BGE-M3 dense 1024<br/>(production · always-warm)"]
        HF["HF Inference Providers BGE-M3<br/>(fallback · cold-start)"]
        Gemini["Gemini 2.5 Flash<br/>LLM + Vision<br/>(tag · summary · answer · caption)"]
    end

    User -->|HTTPS| Vercel
    Vercel -->|"NEXT_PUBLIC_API_BASE_URL<br/>(HTTPS · CORS env)"| Proxy
    EmailW -->|"POST /ingest/email"| Proxy
    Proxy -->|"경로 매칭 → 함수 선택"| FnSearch
    Proxy --> FnAccount
    Proxy --> FnDocs
    Proxy --> FnAnswer
    Proxy --> FnPay
    DB -->|"pg_cron 이 깨움"| FnWorker
    DB -->|"pg_cron · Vault<br/>(마이그 029)"| FnPay
    FnSearch -->|"SQL · RPC<br/>(search_hybrid_rrf)"| DB
    FnDocs -->|"signed URL"| Storage
    FnSearch --> Adapter
    Adapter -.->|"ENV=deepinfra"| DeepInfra
    Adapter -.->|"ENV=hf (default)"| HF
    FnWorker -->|"REST · vision_budget cap"| Gemini

    classDef prod fill:#0f172a,stroke:#3b82f6,stroke-width:3px,color:#f8fafc
    classDef fallback fill:#475569,stroke:#94a3b8,stroke-dasharray:5 5,color:#f1f5f9
    classDef boundary fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc
    class DeepInfra prod
    class HF fallback
    class Adapter boundary
```

> **경로 표가 스위치였다** — 이관은 `routes.js` 에 한 줄씩 더하는 방식으로 진행했다. 한 줄을
> 더하면 그 경로만 Edge 로 넘어가고, 지우면 되돌아온다. 그래서 33 건을 한 번에 던지지 않고
> 경로 단위로 원본과 응답을 대조하며 옮길 수 있었다 (`api/scripts/verify_*_parity.py` 14 종).
>
> 어댑터 계층이 embedding provider 의 swap path 를 ENV 1줄로 추상화 — **HF Inference
> Providers ↔ DeepInfra production 간 R@10 회귀 0.0000 으로 검증** (W-0 결정성 시험
> cosine 0.999984, 호출 사이트 8건 무수정).

<details>
<summary>이관 전 구조 (2026-05-18 ~ 2026-09-07, Railway 4-tier)</summary>

프론트엔드 (Vercel) / 백엔드 **FastAPI · Railway Singapore $5/월** / 데이터 (Supabase Seoul)
/ AI Provider (DeepInfra + Gemini) 의 4-tier 였다. `jetrag-api.woong-s.com` 이 Railway 를
직접 가리켰고, 총 운영비는 ~$5~6/월이었다.

Railway 를 걷어낸 이유와 12 주 이관 기록은
[`docs/superpowers/plans/2026-08-24-railway-제거-supabase-전면이관.md`](./docs/superpowers/plans/2026-08-24-railway-제거-supabase-전면이관.md)
와 `work-log/2026-09-07 RAGAS 평가 폐기 — Phase 2 종료.md` §40~§56 에 있다.

</details>

### 인제스트 파이프라인 (9 stage + Vision rerouting)

```mermaid
flowchart TB
    Upload[("📤 Upload<br/>PDF · HWP · HWPX · DOCX ·<br/>PPTX · 이미지 · URL · TXT/MD<br/>(최대 50MB)")]

    Upload --> Detect["1. detect<br/>magic bytes + 확장자 → doc_type"]
    Detect --> Gate["2. content_gate<br/>빈 / SHA-256 중복 차단"]
    Gate --> Parser{"3. extract<br/>확장자별 Parser 7종"}

    Parser -->|text 충분| Chunk["4. chunk<br/>target 800자 / min 200자<br/>(page 경계 분리)"]
    Parser -.->|"이미지 · 스캔 PDF<br/>(text &lt; 5자)"| Vision["Gemini 2.5 Flash Vision<br/>OCR + 표/그림 caption<br/>vision_page_cache (마이그 015)"]
    Vision --> Chunk

    Chunk --> Filter["5. chunk_filter<br/>extreme_short · table_noise 마킹"]
    Filter --> Entity["5.5 entity_extract<br/>dates · amounts · ids → metadata.entities"]
    Entity --> Embed["6. embed (chunk)<br/>BGE-M3 dense 1024<br/>(DeepInfra / HF — ENV 1줄 swap)"]
    Embed --> Summary["7. tag_summarize<br/>Gemini 2.5 Flash<br/>(태그 + 요약 LLM 1회/doc)"]
    Summary --> DocEmbed["8. doc_embed<br/>요약 기반 1024-dim<br/>(MMR diversity 용)"]
    DocEmbed --> Load[("9. load<br/>Supabase Postgres + Storage<br/>documents · chunks · ingest_jobs")]

    classDef vision fill:#475569,stroke:#94a3b8,stroke-dasharray:5 5,color:#f1f5f9
    classDef terminal fill:#0f172a,stroke:#3b82f6,stroke-width:3px,color:#f8fafc
    classDef stage fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc
    class Vision vision
    class Upload,Load terminal
    class Chunk,Embed,Summary,DocEmbed stage
```

> **확장자 무관 공통 흐름** — 7 Parser 가 `text` 를 일관 추출, Vision rerouting 은 스캔 PDF / 이미지 / 텍스트 < 5자 PDF 페이지에서만 발화 (`vision_budget` cap). caption prefix (`[표 p.N: cap]`) 가 검색에 직접 노출 — M2 W-3 의 `caption_dependent gap +0.28 → +0.012` 효과 (96% 압축). entity_extract 는 chunk 의 sub-step (검색에서는 default OFF, factor 1.10 mock).

### 검색 파이프라인 (intent routing + Hybrid RRF)

```mermaid
flowchart TB
    Q(["🔍 자연어 질문"])

    Q --> Intent["intent_router (룰)<br/>T1 cross_doc · T2 compare · T7 multi_target<br/>+ qtype 분류 (table / numeric / cross_doc / generic)"]

    Intent --> FastPath{"meta-only?<br/>(날짜·#태그·doc-suffix 명사구)"}
    FastPath -->|Yes — S3 D2| MetaSearch["documents SELECT 1회<br/>(임베딩 0 · RPC 0 · cost 0)"]
    FastPath -->|No| Embed["embed_query (BGE-M3)<br/>+ embed_query_cache 마이그 016<br/>(HF ↔ DeepInfra 키 공유)"]

    Embed --> Hybrid["RPC search_hybrid_rrf (003)<br/>┌─ PGroonga sparse (Mecab 한국어 어절)<br/>├─ pgvector dense HNSW (1024-dim)<br/>└─ RRF k=60 Python merge"]

    Hybrid --> Guards["가드 다단<br/>① 표지 (W25 D4 — text ≤ 30자 + page=1, ×0.3)<br/>② TOC (목차 패턴 penalty, ENV ON)<br/>③ chunk_id dedupe (dense+sparse 동일 chunk)"]
    Guards --> MMR{"cross_doc T1<br/>+ 다중 doc?"}
    MMR -->|Yes — S3 D4| MMRApply["MMR 재정렬<br/>λ=0.7 (relevance vs diversity)<br/>4중 가드 통과 시"]
    MMR -->|No| Group

    MMRApply --> Group["doc 그룹화<br/>matched_chunks cap:<br/>· 일반 = 3 (chunk_idx asc)<br/>· cross_doc-class (T1/T2/T7) = 8 (RRF score desc)"]

    MetaSearch --> Resp[(응답)]
    Group --> Resp
    Resp --> UI(["검색 결과 카드<br/>매칭 강도 % · snippet ±240자 · doc 단위"])

    classDef gate fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc
    classDef fast fill:#475569,stroke:#94a3b8,stroke-dasharray:5 5,color:#f1f5f9
    classDef core fill:#0f172a,stroke:#3b82f6,stroke-width:3px,color:#f8fafc
    class Intent,Guards gate
    class MetaSearch fast
    class Hybrid core
```

> **default 경로는 여전히 Hybrid RRF + 표지/TOC 가드 + doc 그룹** — reranker(D6 net-neg 확정), paid query decomposition(S3 D3, /answer 한정 + budget cap), entity_boost(S4-B ablation 결론 OFF) 는 모두 default OFF 또는 좁은 발화 범위. KPI #7 qtype-aware 우세 실증: table top-1 **+0.34** / numeric top-1 **+0.43** / cross_doc R@10 **+0.045**. KPI #10 production P95 **1.705s** (게이트 2.5s 의 32% 여유, 60 warm 호출).

### 어댑터 layer (5 Protocol + impl swap path)

```mermaid
flowchart LR
    subgraph Core ["api/app — 핵심 비즈니스 로직<br/>(Protocol 만 import, 구현체 직접 의존 X)"]
        Routers["routers/<br/>documents · search · answer · stats"]
        Services["services/<br/>intent_router · query_decomposer · search"]
        IngestStages["ingest/stages/<br/>detect · extract · chunk · embed · ..."]
    end

    subgraph Protocols ["api/app/adapters/ — Protocol 5종 + Vision"]
        PLLM["LLM"]
        PEmbed["Embedding"]
        PVS["VectorStore"]
        PParser["Parser"]
        PStorage["Storage"]
        PVision["Vision"]
    end

    subgraph Impls ["api/app/adapters/impl/ — 교체 가능 구현"]
        ILLM["GeminiLLM<br/>(v2: OllamaLLM 가능)"]
        IEmbedDI["BGE-M3 DeepInfra<br/>(production · always-warm)"]
        IEmbedHF["BGE-M3 HF<br/>(fallback / dev)"]
        IVS["Supabase pgvector<br/>(v2: LanceDB 가능)"]
        IParser["7종 Parser<br/>PyMuPDF · Hwpx · Hwp5 ·<br/>Docx · Pptx · Image · Url"]
        IStorage["Supabase Storage"]
        IVision["Gemini 2.5 Vision"]
    end

    Routers --> PLLM
    Routers --> PEmbed
    Routers --> PVS
    Services --> PLLM
    Services --> PEmbed
    IngestStages --> PEmbed
    IngestStages --> PParser
    IngestStages --> PVision
    IngestStages --> PStorage

    PLLM --> ILLM
    PEmbed -.->|"JETRAG_EMBED_PROVIDER=deepinfra<br/>(default production)"| IEmbedDI
    PEmbed -.->|"=hf (dev / fallback)"| IEmbedHF
    PVS --> IVS
    PParser --> IParser
    PStorage --> IStorage
    PVision --> IVision

    classDef boundary fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc
    classDef prod fill:#0f172a,stroke:#3b82f6,stroke-width:3px,color:#f8fafc
    classDef alt fill:#475569,stroke:#94a3b8,stroke-dasharray:5 5,color:#f1f5f9
    class Protocols boundary
    class IEmbedDI,ILLM,IVS prod
    class IEmbedHF alt
```

> **기획서 §9.4 직교성 실증** — DeepInfra ↔ HF 임베딩 어댑터 swap 시 호출 사이트 **8건 무수정**, R@10 회귀 **0.0000** (115/115 row top-5 ordering 100% 일치, W-0 cosine 0.999984 사전 검증). v2 에서 Ollama LLM + LanceDB VectorStore 로컬 전환도 동일 패턴 — 코어 비즈니스 로직 변경 0 + ENV 1줄.

## 진척 현황

### MVP (W1~W21, 2026-04-22 ~ 2026-05-03)
- ✅ 9 stage 인제스트 파이프라인 (extract → chunk → chunk_filter → content_gate → tag_summarize → load → embed → doc_embed → dedup)
- ✅ 하이브리드 검색 (PGroonga sparse + pgvector dense + RRF k=60) + 진정 ablation RPC (008 split RPC)
- ✅ 시계열 추세 시각화 + metrics 영속화 + 두 단계 quota 보호

### 검색 정확도 80% PRD (W22~W26, 2026-05-04 ~ 2026-05-15)
- ✅ **M0** 측정 기반 정비 — golden_v2 라벨 재검수 (broken row 정정) · embed-cache 마이그 016 · baseline 재측정 사인오프
- ✅ **M1** cross_doc + synonym 핀포인트 4종 시도 — 전부 net-neg 실증 (search-side 막다른 골목 확정, ENV default OFF 로 코드 보존)
- ✅ **M2** chunk augmentation + 클린 재인제스트 — `[표 p.N: cap]` caption prefix (`6588053`), 전체 13 doc 재인제스트 (`beb83b4`)
  - **top-1 0.7910 → 0.7966** (게이트 0.80 의 -0.0034pp = noise floor 안, **사실상 달성**)
  - **table_lookup top-1 0.5 → 0.92** (대폭 향상)
  - **caption_dependent gap +0.28 → +0.012** (W-3 효과 96% 압축)
  - cross_doc R@10 +0.032
- ✅ **M3** KPI 7개 자동 측정 마감 (4 ✅ / 3 ❌ "현재 + 가설")
  - ✅ #4 RAGAS Faithfulness 0.908 / ✅ #5 Answer Relevancy 0.801 / ✅ #7 하이브리드 우세 (DECISION-13 qtype-aware) / ✅ #10 P95 174ms
  - ❌ #6① R@10 0.6738 / ❌ #9 환각률 9.2% / ❌ #11 인제스트 SLO 48.3%
- ✅ **DECISION-12** 인제스트 KPI #1·#2·#3 인프라 측정 — 현 corpus 12 doc 기준 모두 게이트 초과 (8/8 · 11/11 · 201/201)

### v1.5 sprint (DeepInfra swap, W30 2026-05-18 ~ 2026-05-19)
- ✅ **W-0** 결정성 시험 — n=100, min cosine **0.999984** ≥ 0.999 PASS → 캐시 entry 공유 안전, dense_vec 재인제스트 불요 (`e57c3ec`)
- ✅ **W-1** DeepInfra OpenAI-compatible 어댑터 — `JETRAG_EMBED_PROVIDER` ENV 1줄 토글, 호출 사이트 8건 무수정 (`4396913`)
- ✅ **W-2** production 측정 + DECISION-14 — P95 1.705s · R@10 회귀 0 · 단위 테스트 1219 → 1229 (`155653b`)

### Deploy sprint (W29~W30, 2026-05-18 ~ 2026-05-19)
- ✅ Railway Dockerfile + Vercel 배포 + CORS env 화 (`e57c3ec`)
- ✅ DECISION-13 — 배포 D 안 (Railway + Vercel + DeepInfra) production 도달 (`6361894`)
- ✅ 도메인 부착 — `woong-s.com` (Cloudflare Registrar) + `jetrag.woong-s.com` + `jetrag-api.woong-s.com`, **코드 변경 0** (`c2c4e26`)

### W31 멀티유저 sprint — D1 Auth + D2 RLS + E4 fix (2026-05-20 ~ 2026-05-21)
- ✅ **D1 Auth 인프라** — Supabase JWT (ES256/HS256 분기 + JWKS), `invite_codes` (마이그 017), `JETRAG_AUTH_ENABLED` 토글, `OWNER_USER_ID` admin 게이트, IDOR 차단 (`da5c640` + `2822ca5` + `96ac048` work-log)
- ✅ **D2 멀티유저 격리** — 7 테이블 RLS 25 정책 (마이그 019, documents/chunks EXISTS join/ingest_jobs/ingest_logs 2-hop/answer_feedback/answer_ragas_evals/invite_codes) + Storage `user/<uid>/` prefix 4 정책 (마이그 020) + RPC `get_chunks_stats_for_user` SECURITY DEFINER + GRANT service_role only (`31f1e9a`)
- ✅ **D1 Phase 4 데이터 이관** — 018 SQL 17 row legacy→owner UPDATE (documents 12 / answer_feedback 1 / answer_ragas_evals 4) via admin REST API, Railway `OWNER_USER_ID` upsert via GraphQL `variableUpsert` (자동 redeploy 트리거) — 사용자 작업 0건 dashboard, 모든 단계 automation (`96ac048` 종합)
- ✅ **D2 Phase 5 RLS+Storage** — 019 RLS apply (사용자 SQL Editor) + 020 PART 1 storage_path PATCH (PostgREST) + script native move 12 객체 (~6초) + 020 PART 2 Storage RLS apply
- ✅ **E4 fix** — `require_authorized_user` dependency 추가 + 4 라우터(`/documents`, `/search`, `/answer`, `/stats`) 적용 → invite redeem 안 한 user 가 backend API 직접 호출로 베타 cap 우회 risk 차단. 단위 테스트 +8 PASS (`378b8db`)
- ✅ **README 다이어그램 3종 + 데모 GIF 가이드** — 인제스트 9-stage + 검색 파이프라인 (intent + Hybrid RRF) + 어댑터 5 Protocol + DeepInfra↔HF swap path (`e5640c6`)

**누적 검증**: 단위 테스트 1336+ PASS / production smoke 401·200·12 doc inbox / Storage 무인증 GET 400 / Railway deploy SUCCESS.

### 수익화 sprint W2~W6 (2026-07-04 ~ 2026-07-08)
- ✅ **W2 rate limit** — `usage_counters` 기반 per-user 일일 abuse cap (answers/docs, 429) + Gemini 유료 키 전환
- ✅ **W3 plans/quota** — `plans`·`subscriptions` (마이그 022) + 플랜 한도 402 게이트 (`JETRAG_QUOTA_ENFORCEMENT_ENABLED`)
- ✅ **W4 이메일 인제스트 (Pro 전용)** — Cloudflare Email Routing catch-all `@in.woong-s.com` → Email Worker (`workers/email-ingest`) → `POST /ingest/email` (공유 시크릿 + 발신자 화이트리스트 + Pro 게이트 fail-closed) → 업로드 동일 게이트 (확장자·50MB·magic·dedup) → `source_channel='email'` 인제스트. `/settings` 에서 주소 확인·재발급. 실메일 e2e PASS (수집→청킹→임베딩 83초)
- ✅ **W5-6 카카오페이 정기결제 (Pro 구독)** — `PaymentProvider` Protocol + `KakaoPayImpl` 어댑터(ready→approve→subscription/inactive), SID(빌링키) Fernet 암호화 저장, 상태 머신 `active → past_due(7일 grace) → canceled`(Free 강등·데이터 보존). `/payments/subscribe/{ready,approve,cancel}` + 매일 배치(당시 `scripts/billing_charge.py` + Railway cron → **2026-09-08 `pg_cron` 마이그 029 로 이관**)가 만료 자동결제 + grace sweep. 이중청구 멱등 마커. `/settings` 구독/해지 UI + `/billing/{success,fail,cancel}` + 공용 footer(이용약관·개인정보처리방침). 재청구 방지·재구독 다운그레이드 방지 코드리뷰 반영.

#### 정기결제 운영 (W5-6 · 2026-09-08 pg_cron 전환)

**월 자동결제 — Supabase `pg_cron` (마이그 029, 적용 완료)**

Railway cron 을 쓰던 자리다. 지금은 DB 안에서 돈다 — 외부 스케줄러도, 별도 컨테이너도 없다.

```
pg_cron  ─(매일 0 18 * * * UTC = KST 03:00)─▶  billing_run_tick()
             │  Vault 에서 billing_cron_secret · billing_run_url 을 꺼내
             └─▶ net.http_post → POST /billing/run  (api-payments Edge Function)
                    → 만료 자동결제 + past_due 7일 grace sweep
```

셋업은 두 단계다 (둘 다 완료됨):
1. Vault 에 시크릿 2개 등록 — `billing_cron_secret`(= `JETRAG_BILLING_CRON_SECRET` 과 동일 값) · `billing_run_url`
2. `api/migrations/029_billing_cron.sql` 을 Supabase SQL Editor 에서 적용

> Vault 가 비어 있으면 `billing_run_tick()` 은 **조용히 넘어가지 않고 `RAISE EXCEPTION`** 한다.
> 조용히 실패하면 결제가 안 도는 이유를 나중에 못 찾기 때문이다.

**동작 확인** (SQL Editor):
```sql
SELECT jobname, schedule, active FROM cron.job WHERE jobname = 'billing-run';
SELECT public.billing_run_tick();                    -- 요청 id 반환
SELECT status_code, content FROM net._http_response  -- 응답 확인
  ORDER BY created DESC LIMIT 1;
```
카카오페이 심사 전이라 지금 응답은 **503 `결제 기능이 비활성화되어 있습니다`** 다.
이건 정상이다 — cron → Vault → Edge 경로가 다 통과했고 마지막 결제 게이트에서만 막혔다는 뜻이다.

**회복(rollback) 토글**
- 결제 전면 비활성: `JETRAG_KAKAOPAY_SECRET_KEY` 또는 `JETRAG_BILLING_KEY_ENCRYPTION_KEY` 빈값 → payments 503 (기존 구독 DB 상태는 유지).
- 배치 중단: `SELECT cron.unschedule('billing-run');` 또는 `JETRAG_BILLING_CRON_SECRET` 빈값 → `/billing/run` 503.
- 심사 지연 시 수동 결제 fallback: `POST /admin/subscriptions` 로 admin 이 `status=active` 수동 upsert (마이그 022 경로).
- 선행 마이그레이션: `api/migrations/025_billing_subscription.sql` (pending_tid·past_due_since·payment_history).

---

## 데모

> 화면 녹화 산출물 — production endpoint <https://jetrag.woong-s.com> 동작 시연.
> 시나리오 3종 (검색 / 인제스트 / RAG 답변) — 녹화·변환·임베드 가이드는 [`docs/demo/README.md`](docs/demo/README.md) 참조.

<!-- 녹화 후 활성화:
### 검색
![검색 데모](docs/demo/search.gif)

> 자연어 질문 → Hybrid RRF (PGroonga sparse + pgvector dense) → doc 그룹 결과 카드 + 매칭 강도 % + snippet ±240자. KPI #10 production P95 **1.705s** (60 warm 호출).

### 인제스트
![인제스트 데모](docs/demo/ingest.gif)

> PDF/HWP/HWPX/DOCX/PPTX/이미지/URL 5경로 9-stage. 스캔 PDF · 이미지는 Vision rerouting (vision_budget cap). 표/그림 caption 이 검색에 직접 노출.

### RAG 답변
![RAG 답변 데모](docs/demo/answer.gif)

> Gemini 2.5 Flash + 출처 highlight + Ragas Faithfulness/Answer Relevancy 점수. KPI #4 **0.908** / #5 **0.801**.
-->

**준비 중** — gif 파일 commit 후 위 placeholder 활성화.

---

## 문제

한국 직장인은 하루에 HWP·PDF·스크린샷·URL 20건을 받지만 일주일 뒤엔 무엇을 받았는지도, 어디에 있는지도 기억하지 못한다. 기존 도구(Notion AI / Mem / Apple Notes / Obsidian / Evernote)는 **HWP 미지원 + 한국어 RAG 취약 + 공공·대기업 보안 정책과 충돌**로 이 페르소나를 커버하지 못한다.

## 해결 접근

1. **멀티포맷 인제스트** — HWP/HWPX·PDF·DOCX·이미지·URL 5경로
2. **Vision 캡셔닝 + OCR 2-pass** — 표·다이어그램·화이트보드까지 검색 가능화
3. **하이브리드 검색** — BM25 + Vector + RRF + 메타 필터
4. **쿼리 라우팅** — "지난달"·"이 파일만" 같은 자연어 제약을 스코프/필터로 변환
5. **Ragas 평가 루프** — "잘 되는 척"이 아니라 수치로 증명

---

## 포트폴리오 어필 포인트

이직 포트폴리오로서의 강조점 5가지:

### 1. 4-tier production 운영
Railway (backend) · Vercel (frontend) · Supabase (DB·Storage) · DeepInfra (embedding) — 4개 SaaS 를 stateless backend + ENV 토글로 결합, **월 ~$5~6** 로 운영 부담 0 달성. 도메인 부착도 dashboard + ENV 갱신만으로 **코드 변경 0**.

### 2. 어댑터 layer 직교성 (기획서 §9.4 실증)
`api/app/adapters/` 의 `LLM` / `Embedding` / `VectorStore` / `Parser` / `Storage` 5개 Protocol 로 외부 의존성 격리. **HF Inference Providers ↔ DeepInfra ENV 1줄 swap, R@10 회귀 0.0000** (115/115 row top-5 ordering 100% 일치) 으로 어댑터 내러티브 실증. 호출 사이트 8건 무수정.

### 3. 측정 문화 (Ragas + golden_v2 + 결정성 시험)
- **golden_v2** 182 row 자체 골든셋 (broken row 라벨 재검수 거친 사용자 보강)
- **Ragas** Faithfulness / Answer Relevancy / Context Precision 자동 측정 + Gemini 2.5 Flash judge
  (2026-09-07 폐기 — Python 전용이라 Edge 로 못 옮겼다. 아래 수치는 운영했던 기간의 기록이다)
- **결정성 시험** — DeepInfra swap 전 n=100 cosine 0.999984 ≥ 0.999 사전 검증 → 캐시 호환 + R@10 회귀 0 이론 보장
- **noise floor 도달 확인** — top-1 ±0.012 변동 인제스트 비결정성 정량화, surgical 실험 종결 판단

### 4. 한국어 멀티포맷 RAG + 멀티모달
- BGE-M3 (1024-dim dense + sparse) — 한국어 다국어 강건성
- Gemini 2.5 Flash **Vision** — 표·다이어그램·화이트보드 캡셔닝 (vision 201장 누적, $1.72)
- **PGroonga** 토큰 분석 (Mecab) — 한국어 어절 sparse
- **하이브리드 RRF k=60** (dense + sparse + RRF Python merge) → KPI #7 qtype-aware 우세 실증

### 5. 운영 정합 설계
- **Cloud → Local 전환 경로** — v2 에 Ollama + LanceDB 로 ENV swap 만으로 전환 가능
- **graceful degrade** — 휴리스틱 fail 시 fallback (HwpxParser → DocxParser → PyMuPDFParser)
- **두 단계 quota 보호** — Vision cap + fast-fail + class-based + tag_summarize summary skip
- **RLS + per-user 격리 ✅ ship 완료** (2026-05-21) — **D1 Auth** (Supabase JWT, ES256 + JWKS 분기, invite_codes 게이트, OWNER_USER_ID admin) + **D2 RLS** (7 테이블 25 정책 + RPC `get_chunks_stats_for_user` SECURITY DEFINER + GRANT service_role only + Storage RLS 4 정책 + user/<uid>/ prefix native move) + **E4 fix** (`require_authorized_user` dependency — 4 라우터 redeem 검증). 베타 30명 공개 게이트 해소 — senior-qa 의 P0/P1 차단 모두 닫힘.

---

## 기술 스택 (2026-09-08 Edge 이관 완료 기준)

| 레이어 | 선택 |
|---|---|
| Backend | **Supabase Edge Functions** (Deno · TypeScript) 6개 — `api-search` · `api-account` · `api-documents` · `api-answer` · `api-payments` · `api-ingest-worker` |
| API 진입 | **Cloudflare Workers** `api-proxy` — 경로 표(`routes.js`) 로 함수 선택. 앱 라우트 33건 |
| 비동기 인제스트 | `pgmq` 큐 (마이그 026) + `pg_cron` drain (028) → `api-ingest-worker`. Edge 의 요청당 CPU 2초 제약을 큐로 우회 |
| Frontend | Next.js 16 + Tailwind v4 + shadcn/ui (new-york, neutral) + Noto Sans KR + 'use client' Server initial / Client refetch 패턴 |
| DB / Storage | Supabase (Postgres + pgvector HNSW + Storage, Seoul region) — 마이그레이션 **29개** (`api/migrations/`) |
| Sparse FTS | PGroonga TokenBigram (Mecab) — 한국어 어절 sparse 검색 |
| 임베딩 | **BGE-M3** (dense 1024) — `JETRAG_EMBED_PROVIDER` ENV 토글 (`hf` default / `deepinfra` production) + LRU cache + 영구 캐시 (마이그 016) |
| 생성 LLM | Gemini 2.5 Flash — Vision 통합 + class-based quota 감지 + factory 어댑터 |
| 검색 RPC | `search_hybrid_rrf` (003) + `search_dense_only` / `search_sparse_only` (008 진정 ablation) |
| Vision | Gemini 2.5 Flash Vision + `vision_page_cache` (마이그 015) + per-doc budget cap |
| 평가 | `golden_v2.csv` 182 row + `golden_batch_smoke` CI gate (Ragas 는 2026-09-07 폐기 — 아래 각주) |
| 호스팅 | **Cloudflare Workers** (진입) · **Supabase Edge Functions** (BE, `ap-northeast-2`) · **Vercel Hobby** (FE) · **Supabase** (DB) · **DeepInfra** (embedding) |
| 도메인 / DNS | Cloudflare Registrar (`woong-s.com`) — Vercel CNAME + Worker route (`jetrag-api`) |

**어댑터 레이어 설계** — 원본 `api/app/adapters/` 의 `LLM` / `Embedding` / `VectorStore` / `Parser` / `Storage` 5개 Protocol 을 Edge 로 옮기면서 `supabase/functions/_shared/` 의 모듈 경계로 재구성했다. 파서는 5종(PDF·HWP·HWPX·DOCX·PPTX)+이미지가 Deno 에서 돈다.

> **Ragas 폐기 (2026-09-07)** — `POST /answer/eval-ragas` · `POST /search/eval-precision` 은
> `ragas` + `langchain-google-genai` + `datasets` 에 묶인 Python 전용이라 Edge 로 옮길 수 없었다.
> `answer_ragas_evals` 4행의 최근 생성이 **2026-05-05** — 4개월간 신규 0 이라 폐기를 택했다.
> 아래 KPI 표의 RAGAS 수치는 그 시점의 **역사 기록**이다.

### 운영 환경 변수 (W15~v1.5 누적)

| env | default | 효과 |
|---|---|---|
| `JETRAG_EMBED_PROVIDER` | `hf` | `deepinfra` 지정 시 DeepInfra OpenAI-compatible API 사용 (always-warm, KPI #10 안정화) |
| `DEEPINFRA_API_TOKEN` | — | DeepInfra 호출 시 필수 |
| `JETRAG_CORS_ORIGINS` | `http://localhost:3000` | 콤마 구분 (`https://jetrag.woong-s.com,https://jetrag.vercel.app`) 양쪽 도메인 허용 |
| `JET_RAG_METRICS_PERSIST_ENABLED` | `"1"` | DB write-through 활성/비활성 |
| `JET_RAG_METRICS_PERSIST_ASYNC` | `"1"` | ThreadPoolExecutor fire-and-forget vs sync |
| `JET_RAG_VISION_ERROR_MSG_MAX_LEN` | `"200"` | error_msg DB row 크기 |
| `JET_RAG_QUERY_TEXT_HASH` | `"0"` | search_metrics_log.query_text SHA256 (멀티 유저 PII) |
| `JETRAG_PAID_DECOMPOSITION_ENABLED` | `"0"` | M1 W-1(a) paid LLM query decomposition (net-neg 실증 후 default OFF) |
| `JETRAG_CROSS_DOC_SCOPED_SEARCH` | `"0"` | M1 W-1(b) doc-scoped 필터 (net-neg 실증 후 default OFF) |

## 레포 구조

```
Jet-Rag/
├── supabase/
│   ├── functions/       # 현 백엔드 — Edge Functions 6개 + _shared/ 공용 모듈
│   └── config.toml
├── workers/
│   ├── api-proxy/       # 경로 → 함수 라우팅 (routes.js 가 전환 스위치였다)
│   └── email-ingest/    # @in.woong-s.com catch-all → POST /ingest/email
├── web/                 # Next.js 프론트엔드 (Vercel)
├── agent/               # PC 폴더 감시 에이전트 (Deno, 단일 바이너리 3종)
├── api/
│   ├── migrations/      # **현역** — Supabase SQL 마이그레이션 29개
│   ├── scripts/         # **현역** — verify_*_parity.py 14종 (이관 대조 하네스)
│   └── app/             # 이관 전 FastAPI 원본. 대조 기준으로 남겨 둔 상태
├── docs/                # ADR · 아키텍처 노트 · 이관 플랜 · v0 와이어프레임
├── evals/               # 골든셋 / 러너 / golden_v2.csv
└── work-log/            # 일자별 작업 로그 + 기획서 + PRD
```

> `api/app/` 의 FastAPI 소스는 **더 이상 배포되지 않는다.** 이관이 원본과 응답을 대조하는
> 방식이었기 때문에 `verify_*_parity.py` 가 아직 그것을 import 한다 — 지우려면 대조 하네스를
> 먼저 정리해야 한다.

## 기획 문서 + 핸드오프

| 문서 | 목적 |
|---|---|
| `work-log/2026-04-22 개인 지식 에이전트 기획서 v0.1.md` | 마스터 (페르소나·KPI·아키텍처) |
| **`work-log/2026-05-12 검색 정확도 80% 달성 PRD.md`** | **정확도 80% master plan (v1.5)** |
| `work-log/2026-05-13 종합 — M1+M2 완료 + M3 진입 핸드오프.md` | M2 W-4 noise floor 도달 + M3 진입 |
| `work-log/2026-05-14 세션 종합 — M3 자동 측정 마감 + v1.4 핸드오프.md` | KPI 7개 자동 측정 마감 |
| `work-log/2026-05-15 HF self-host 검토 — v1.5 sprint 설계.md` | DeepInfra 권장 + 7 옵션 비교 |
| `work-log/2026-05-18 배포 방법 검토 — Railway + HuggingFace.md` | 배포 D 안 + 다른 컴퓨터 진입 가이드 |
| `work-log/2026-05-19 v1.5 W-1 DeepInfra 어댑터 swap.md` | W-1 + W-2 + DECISION-14 |
| `work-log/2026-05-19 도메인 부착 — woong-s.com.md` | production custom domain ship |
| `api/migrations/README.md` | 마이그레이션 적용 가이드 (16개 누적) |
| `api/scripts/README.md` | 운영·진단·백필 스크립트 entry-point |

---

## 개발

### 사전 요구 사항

| 도구 | 용도 |
|---|---|
| Python 3.12 + [uv](https://docs.astral.sh/uv/) | 백엔드 |
| Node.js 20+ + pnpm | 프론트 |
| Git + gh CLI | 형상 관리 |
| Supabase 프로젝트 | DB + Storage |
| Gemini API 키 (Google AI Studio) | LLM |
| Hugging Face 토큰 또는 DeepInfra 토큰 | 임베딩 (ENV 토글) |

집 / 다른 컴퓨터 셋업 절차는 `work-log/2026-05-18 배포 방법 검토 — Railway + HuggingFace.md` §17 (다른 컴퓨터 진입 가이드) 참고.

### 환경 변수

```bash
# 레포 루트
cp .env.example .env
# 편집기로 SUPABASE_URL / SUPABASE_KEY / SUPABASE_SERVICE_ROLE_KEY / GEMINI_API_KEY / HF_API_TOKEN 입력
# (선택) DeepInfra swap 시 JETRAG_EMBED_PROVIDER=deepinfra + DEEPINFRA_API_TOKEN
```

```bash
# 프론트 (web/)
cd web
cp .env.example .env.local
# NEXT_PUBLIC_API_BASE_URL=http://localhost:8000 (기본값)
# (production) NEXT_PUBLIC_API_BASE_URL=https://jetrag-api.woong-s.com
```

### 백엔드 (Edge Functions) 실행

```bash
supabase functions serve                 # http://localhost:54321/functions/v1/<함수명>
```

- 헬스: <http://localhost:54321/functions/v1/api-account/health>
- 경로 매핑은 `workers/api-proxy/src/routes.js` 참조 (프록시를 안 거치면 `/<함수명>` 접두어가 붙는다)

테스트·검증:
```bash
cd supabase/functions && deno test --allow-env --allow-net --allow-read
cd workers/api-proxy   && deno test --allow-net
cd api && uv run python scripts/verify_search_rrf_parity.py   # 원본 대조 하네스 14종 중 하나
```

<details>
<summary>이관 전 FastAPI 로컬 실행 (배포되지 않음 · 대조용으로만 남아 있다)</summary>

```bash
cd api
uv sync
uv run uvicorn app.main:app --reload     # http://localhost:8000
```
`verify_*_parity.py` 가 이 앱을 import 해 Edge 구현과 응답을 비교한다.

</details>

### 프론트 (web) 실행

```bash
cd web
pnpm install                             # 첫 실행 시
pnpm dev                                 # http://localhost:3000
```

- 홈 (S1): <http://localhost:3000>
- 검색 (S2): <http://localhost:3000/search?q=반도체>
- 인제스트 (S6): <http://localhost:3000/ingest>

> **두 서버를 동시에 띄워야** 프론트가 백엔드 API 를 호출할 수 있다. 터미널 두 개 또는 `tmux` 권장.

### Supabase 초기 셋업 (첫 1회)

1. [Supabase](https://supabase.com) 프로젝트 생성
2. SQL Editor → 마이그레이션 **29건** 순서대로 적용 (`api/migrations/`)
   - 검색·인제스트: 001 init · 003 hybrid_search · 004 pgroonga_korean_fts · 005 vision_usage_log · 008 search_mode_split_rpc · 015 vision_page_cache · 016 embed_query_cache
   - 멀티유저: 018 이관 · 019 RLS · 020 Storage prefix · 022 plans/subscriptions
   - Edge 이관: **026 pgmq 큐 · 027 ingest_artifacts · 028 pg_cron drain · 029 billing cron**
3. Storage → New bucket: `documents` (Private)
4. Settings → API → service_role 키 복사 → Edge secret `SUPABASE_SERVICE_ROLE_KEY` 로 등록
   (`supabase secrets set --env-file <file>`). **프론트·공개 번들에는 절대 넣지 않는다.**
5. 적용 후 검증 SQL: `api/migrations/README.md` 참조

> Edge secret 은 `SUPABASE_` 접두어를 **거부**한다(조용히 무시된다). 그래서 코드가 별칭 이름을
> 먼저 읽고 원래 이름으로 fallback 한다 — `supabase/functions/_shared/config.ts` 주석 참조.

---

## 현재 가용 기능

### 백엔드 엔드포인트
- `POST /documents` — 멀티파트 업로드 (PDF/HWP/HWPX/DOCX/PPTX/JPG·PNG·HEIC/TXT/MD, 최대 50MB), 매직바이트 검증, SHA-256 dedup, 9스테이지 파이프라인 비동기 시작
  - `.txt` · `.md` 는 **원본에도 파서가 없다** — 업로드는 받되 extract 에서 `flags.extract_skipped` 를 켜고 정상 완료한다
  - `POST /documents/url` (웹 클립)은 2026-09-07 폐기 — 사용 0건이었다
- `POST /ingest/email` — Cloudflare Email Worker 전용 (공유 시크릿 + 발신자 화이트리스트 + Pro 게이트)
- `POST /documents/{id}/reingest` — 기존 doc chunks/메타 reset 후 재처리
- `POST /documents/{id}/incremental_reingest` — 누락 vision 페이지만 재처리 (DB 보존)
- `GET /documents` — 최신순 리스트 (tags/summary/flags/chunks_count/latest_job_status 포함)
- `GET /documents/{id}/status` — 인제스트 진행 상태 + 스테이지 로그
- `GET /search?q=` — 하이브리드 검색 (PGroonga sparse + pgvector dense + RRF k=60) + doc 그룹화 + relevance + matched_chunks + meta filter + `?mode={hybrid,dense,sparse}` 진정 ablation
- `POST /answer` — LLM RAG 답변 (Gemini 2.5 Flash + 신뢰도 배지 + 출처 highlight)
- `GET /stats` — 시스템 통계 + search_slo + chunks 분포 + ingest_slo_aggregate
- `GET /stats/trend` — 시계열 추세 (search/vision RPC + zero-fill)

### 인제스트 파이프라인 (9 stage)
```
extract → chunk → chunk_filter → content_gate → tag_summarize → load → embed → doc_embed → dedup
```

### 지원 파서 (Edge · 6종)

Deno 에서 도는 현재 구현이다. 괄호 안은 이관 전 Python 원본.

- **PDF** — `mupdf` npm (원본 PyMuPDF) · block 단위 + bbox + page + heading 휴리스틱 + arXiv 영어 학술 page-header 블랙리스트
- **HWPX** — section/paragraph + heading sticky propagate
- **HWP 5.x** — `@rhwp/core` (원본 pyhwp OLE2)
- **DOCX** — paragraph/table 순서 보존
- **PPTX** — `fflate` unzip + 텍스트 0 슬라이드 **Vision OCR rerouting**, 1~49자 슬라이드는 기존 텍스트 뒤에 붙이는 augment
- **이미지** (PNG/JPEG/HEIC) — EXIF orientation 8종 보정 후 Vision 캡셔닝 + 스캔 PDF rerouting

`.txt` · `.md` 는 파서가 없어 graceful skip (위 엔드포인트 항목 참조).
`UrlParser` (web 클립) 는 `POST /documents/url` 폐기와 함께 이관하지 않았다.

### Vision augmentation (M2 W-3)
- 표·다이어그램 캡셔닝 → chunk **prefix** (`[표 p.N: cap]\n\n{base}`) 로 prepend (DECISION-8)
- `vision_page_cache` (마이그 015) per-page · per-purpose 캐시 + per-doc budget cap
- caption_dependent gap **+0.28 → +0.012** (W-3 효과 96% 압축 실증)

### KPI 달성 현황 (PRD M3 마감, 2026-05-14)
| KPI | 목표 | 결과 | 충족 |
|---|---|---|---|
| #4 RAGAS Faithfulness | ≥ 0.85 | **0.908** | ✅ |
| #5 RAGAS Answer Relevancy | ≥ 0.80 | **0.801** (경계) | ✅ |
| #7 하이브리드 우세 (qtype-aware, DECISION-13) | + 5pp | table top-1 **+0.34** / numeric **+0.43** / cross_doc R@10 **+0.045** | ✅ |
| #10 P95 검색 응답 (warm) | ≤ 3초 | **174ms** (eval) / **1.705s** (production) | ✅ |
| top-1 hit rate (DECISION-1, golden_v2 182) | ≥ 0.80 | **0.7966** (noise band 내) | ✅ 사실상 달성 |
| #1 HWP/HWPX 인제스트 성공률 | ≥ 95% | **100%** (8/8) | ✅ |
| #2 PDF 인제스트 성공률 | ≥ 98% | **100%** (11/11) | ✅ |
| #3 Vision 캡셔닝 성공률 | ≥ 90% | **100%** (201/201) | ✅ |

**"현재 + 가설" 정직성 포지셔닝** (기획서 §13.3 정합):
- ❌ #6① R@10 0.6738 (게이트 0.75) — search-side cross_doc 한계 실증, M2 W-3 chunk augment 가 진짜 fix 였음
- ❌ #9 환각률 9.2% (게이트 3%) — Faithfulness 0.908 역산
- ❌ #11 인제스트 SLO 48.3% (게이트 90%) — HF cold-start 영향 (v1.5 DeepInfra swap 후 재측정 예정)

---

## KPI 목표 (발표 카드)

> HWP 인제스트 ≥95% · Ragas Faithfulness ≥0.85 · top-1 hit rate ≥0.80 · P95 검색 응답 ≤3초

## CI

`.github/workflows/ci.yml` — push (main) / pull_request / 수동 (`workflow_dispatch`):
- **api · unittest** — `uv sync --frozen` + `python -m unittest discover tests` (외부 secrets 0, mock.patch 기반)
- **web · tsc + lint** — pnpm tsc --noEmit + ESLint
- **edge · deno fmt/lint/test** — `supabase/functions` (`--allow-env --allow-net --allow-read`)
- **proxy · deno fmt/lint/test** — `workers/api-proxy` (`--allow-net`)
- **agent · deno fmt/lint/test** — `agent` (`--allow-read --allow-write --allow-env --allow-net`). `input_gate.ts` 를
  직접 import 하므로 서버가 확장자 표를 바꾸면 여기가 먼저 깨진다 — 그래서 edge 와 같은 잡에 있다
- **이관 대조 하네스 14종** — `api/scripts/verify_*_parity.py` 를 각각 별도 step 으로 실행
- **golden_batch_smoke gate** — `--mode all --require-top1-min` (W21 도입)

GitHub 에서 자동 실행. fork 시 별도 secrets 불필요 (단위 테스트는 mock 기반이라 dummy env 만 사용).

> `deno fmt --check` 가 CI 게이트다. 로컬에서 `deno fmt` 를 안 돌리고 push 하면 깨진다 —
> "원래 깨져 있었다" 고 넘기기 전에 세션 시작 커밋과 대조할 것.

`.github/workflows/agent-release.yml` — 태그 `agent-v*` 에서만 돈다. 테스트 통과 후 `deno compile` 로
맥 arm64/x64·윈도우 x64 바이너리 3종 + `SHA256SUMS.txt` 를 GitHub Release 에 올린다. main 푸시마다
75~83MB 짜리 3개를 만들 이유가 없어 태그 전용이다.

`monitor_search_slo.py` 같은 라이브 모니터는 별도 workflow `monitor-search-slo.yml` 로 분리:

1. API base 는 **기본값이 박혀 있다** — `vars.JET_RAG_API_BASE || 'https://jetrag-api.woong-s.com'`.
   공개 URL 이라 secret 이 아니다. 별도 설정 없이 그대로 돈다.
2. workflow 의 `schedule` 주석 해제 (기본 매일 02:00 UTC = 11:00 KST) 또는 Actions 탭에서 수동 실행
3. 결과는 GitHub Actions artifact 로 30일 보관 (`search-slo-snapshot-{run_id}`)

local 에서 즉시 실행:
```bash
cd api && JET_RAG_API_BASE=https://jetrag-api.woong-s.com \
  uv run python scripts/monitor_search_slo.py --warmup
```

## 운영 정책 (W3~v1.5 누적 표준)

1. **graceful degrade** — 휴리스틱 fail 시 fallback (HwpxParser → DocxParser → PyMuPDFParser 모두 채택)
2. **인메모리 + 영구 LRU 캐시** — embed_query_cache 마이그 016 (model_id 기반 entry 공유 → HF↔DeepInfra swap 안전)
3. **dry-run before 본 적용** — chunks 변동 시 항상 dry-run 리포트 + 사용자 confirm
4. **chunk_filter 책임 분리** — 표 청크는 chunk.py 4.6 으로 분리 + chunk_filter table_noise 로 검색 제외
5. **trust-but-verify** — senior-developer 산출물 직접 smoke 검증 필수 (senior-qa 별도 위임)
6. **마이그레이션 적용** — Supabase MCP 가 read-only → DDL 은 Studio 직접 적용
7. **search 응답 메타 투명성** — rrf_score + metadata 노출, debug mode 펼침
8. **e2e mock 패턴** — `unittest.mock.patch` 5+곳 namespace 가로채기로 stage 함수 시그니처 변경 0
9. **결정성 시험** — 외부 provider swap 전 cosine ≥ 0.999 사전 검증 (v1.5 W-0 패턴)
10. **CORS env 화** — `JETRAG_CORS_ORIGINS` 콤마 구분 다중 origin 허용 → 도메인 부착 시 코드 변경 0

## 포트폴리오 공개 규칙

- `.env` · API 키 일체 비커밋 (`.gitignore` 엄수)
- 평가 데이터셋은 공공·합성 자료만 (실업무 자료 금지)
- 개인 업로드 샘플은 repo 외부에 보관 (`assets/` 는 gitignored)

## 라이선스

[MIT](./LICENSE)
