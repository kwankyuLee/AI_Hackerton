# RESOURCES — 본선 당일 활용 오픈소스·리소스 목록

> 당일 clone/세팅해서 쓸 공개 리소스 모음. 전부 공개 오픈소스·공개데이터 = 규정 OK.
> ⚠️ 공개 오픈소스 사용은 허용이나 **출처를 SOURCE_LOG에 기록**. 커뮤니티 MCP는 **미리 테스트**(당일 처음 X).

---

## 1. 디자인 — AI용 디자인 토큰 레퍼런스
| 리소스 | 용도 | 가져오기 |
|---|---|---|
| **awesome-design-md** (VoltAgent, MIT) | 73개 브랜드(stripe·linear·claude·notion 등) 디자인을 색·폰트·간격 토큰으로 정리. AI에게 "○○ 스타일로" 지시 시 참고 | `git clone https://github.com/VoltAgent/awesome-design-md` |
- 활용: *"DESIGN.md 원칙(접근성) 지키되, stripe/linear의 절제된 톤 참고"* → 해당 `design-md/<브랜드>/DESIGN.md` 읽혀서 적용
- ⚠️ "감각 참고"만, 복제 X. 복지 서비스는 **신뢰감·가독성** 우선(stripe·linear 류)

## 2. 데이터 MCP (공공데이터)
| MCP | 용도 | GitHub |
|---|---|---|
| **opendata-mcp** (ceami) | 공공데이터포털 API 검색·호출 → 복지 카탈로그 연동 | github.com/ceami/opendata-mcp |
| **data-go-mcp** (Koomook) | data.go.kr API를 MCP로 | github.com/Koomook/data-go-mcp-servers |

## 2-1. 법령 MCP (법제처 국가법령정보) ⭐ 우리 차별화 직결
> P7 "권리·근거 조문 제시"의 핵심. 복지 서류·상황 → **관련 법령 조문을 출처와 함께 인용**(환각 방지).
| MCP | 특징 | GitHub |
|---|---|---|
| **korean-law-mcp** (chrisryugj) | 법제처 42 API → 9 도구. 법령·판례·조례·조약 + **인용검증·환각방지·판례 생사 확인** — "근거 출처 명시"가 중요한 우리에 최적 | github.com/chrisryugj/korean-law-mcp |
- ⚠️ 커뮤니티 오픈소스 → **연습 때 미리 붙여 호출 테스트**. 법령 API는 OC(이메일ID) 신청 필요할 수 있음(무료). 안 되면 직접 API 호출로 폴백

## 3. UI·스타터 (공개 표준)
| 리소스 | 용도 | 명령 |
|---|---|---|
| **create-next-app** | Next.js 표준 스타터(=당일 프로젝트 시작점) | `npx create-next-app@latest` |
| **shadcn/ui** (선택) | 공개 UI 컴포넌트 — 빠른 폼·카드·모달 | `npx shadcn@latest init` |
- ⚠️ create-next-app이 **AGENTS.md를 자동 생성** → 우리 md 세트로 덮기

## 3-1. 에이전트 SDK (서비스의 두뇌 — 도구 호출형 에이전트) ⭐
> Opus 4.8/GPT-5 + 우리 도구(복지검색·korean-law-mcp·자격판정)를 **자율 조합 호출**.
> SDK는 무료, **LLM 토큰만 과금**(지원금 커버). 풀 자율 루프 X → 도구 호출 1~2단계로 통제.
| SDK | 특징 | 비용 |
|---|---|---|
| **Vercel AI SDK** ⭐ (vercel/ai, MIT) | Next.js 친화. tool calling·스트리밍·Claude/GPT 공통 인터페이스·`useChat` | SDK 무료 / LLM 토큰만 |
| Claude Agent SDK (Anthropic) | Claude Code 엔진을 SDK로 — 본격 자율 에이전트 | SDK 무료 / Claude 토큰만 |
- **본선 권장**: Vercel AI SDK (가볍고 Next.js 친화, Claude·GPT 한 코드로 교체). 미리 1회 연습

## 3-2. 기획·개발 워크플로우 강화 (Claude Code 플러그인) — 선택
| 도구 | 초점 | 특징 | 비용 |
|---|---|---|---|
| **spec-kit** (github 공식, 115k★) | **기획·스펙** ⭐ | GitHub 공식 **Spec-Driven Development**. `/specify`(스펙)→`/plan`(계획)→`/tasks`(작업분해). 자연어 의도→실행 스펙. Claude·Copilot·Cursor 지원 | 무료/토큰만 |
| **BMAD-METHOD** (bmad-code-org, 49k★) | 기획·역할 | Analyst·PM·Architect 에이전트가 PRD·아키텍처 협업 생성 → Scrum Master가 개발 스토리로 분해. 19+ 에이전트. 더 포괄적·무거움 | 무료/토큰만 |
| **Superpowers** (obra, 236k★) | **품질·방법론** | TDD(RED-GREEN-REFACTOR)·디버깅·근본원인 분석·코드리뷰. **Anthropic 공식 마켓** `/plugin install superpowers@claude-plugins-official` | 무료/토큰만 |
| **oh-my-claudecode** (Yeachan-Heo, 37k★) | 오케스트레이션 | 멀티에이전트 plan→PRD→execute→verify→fix + 19개 에이전트 + 모델 라우팅(30~50%↓) | 무료/토큰만 |
- **역할 구분**: 기획 = **spec-kit**(공식·가벼움) 또는 BMAD(포괄·무거움) / 품질 = **Superpowers** / 오케스트레이션 = oh-my-claudecode
- 우리 서비스 기획(문제정의·복지 아이디어)은 `05_서비스기획/`에 이미 준비 → spec-kit은 그걸 **스펙·작업으로 구조화**하는 보조
- ⚠️ 모두 **미리 익혀둘 것**. 토큰↑(지원금 커버). 4시간엔 풀 프로세스가 무거우면 **핵심 단계만** 골라 쓰거나 기본 Claude Code로 충분

## 4. DB·배포 (필요 시)
| 리소스 | 용도 |
|---|---|
| **Supabase MCP** (공식) | DB가 꼭 필요할 때 — 스키마·쿼리를 AI가 직접. 대개 정적 JSON으로 충분해 불필요 |

## 5. 우리 준비 자료 (이미 본선 폴더에 — 가져갈 것)
| 자료 | 위치 |
|---|---|
| 공공데이터 전체목록 CSV (11.9만건) | `02_공개데이터·API/공공데이터_전체목록.csv` |
| 복지 카탈로그 (큐레이션 33 / 전체 1.07만) | `02_공개데이터·API/복지데이터셋_목록.xlsx`, `복지데이터_전체.xlsx` |
| 가상 페르소나·API 가이드·SOURCE_LOG 초안 | `02_공개데이터·API/페르소나_더미데이터.md` |
| 서비스 패턴·설계 (머리 준비용) | `05_서비스기획/`, `06_시스템설계/` |

---

## 당일 준비 순서 (이 중 미리 할 것)
1. (미리) awesome-design-md clone 또는 클라우드에 올려두기
2. (미리) 데이터·법령 MCP 1~2개 붙여 **호출 테스트** + 키 발급
3. (미리) create-next-app + 우리 md 세트 복사 흐름 1회 리허설
4. (당일) 필요한 것만 clone → SOURCE_LOG에 출처 기록
