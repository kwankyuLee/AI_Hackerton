# DEV_STACK — 기술 스택·개발 규칙

## 스택
- **프레임워크**: Next.js (App Router) — 단일 SPA, 한국어 UI
- **백엔드**: Next.js API Route (서버리스) — 외부 API 호출은 전부 여기서
- **배포**: Vercel (GitHub 연동 자동배포)
- **데이터**: 정적 JSON (`/data`) 기반. DB는 기본 없음(필요시에만 Supabase)
- **상태**: 브라우저 메모리 / localStorage (서버 상태 최소)

## 키 보안 (필수)
- API 키·토큰은 **서버측 API route에서만** 사용
- `.env.local`에 보관, `.gitignore`에 `.env*` 추가 → 공개 저장소 업로드 금지
- 배포 시 키는 Vercel **Environment Variables**에 등록
- 브라우저(클라이언트)에서 외부 API 직접 호출 금지(키 노출)

## 데이터 처리
- 핵심 매칭·분류는 **결정론 규칙(JS)** 으로 (LLM 없이도 작동)
- LLM은 **설명·요약·초안 생성**에만
- 외부 API(OCR·법령·LLM·TTS) 실패 시 **정적 데이터로 폴백**
- 샘플 입력은 결과를 미리 캐시(데모 안정)

## 코드 규칙
- 단순·가독 우선. 현장에서 5~10분 내 수정 가능하게 구조 명확히
- 과한 추상화·미래 대비 기능·불필요한 에러핸들링 금지
- 핵심 파일 역할 분명히(입력/매칭/API/UI) → "코드 설명 질의" 대비

## 커밋·배포 흐름
- 기능 단위로 커밋, 메시지 예: `initial setup` · `add data loader` · `add input form` · `add matching logic` · `connect API` · `add TTS` · `prepare demo`
- GitHub push → Vercel 자동배포 → `*.vercel.app` URL
- 30분에 1회 이상 커밋/푸시 (이력 = 검증)

## 외부 도구 (선택)
- OCR: Claude 멀티모달(별도키 불필요) 또는 Upstage
- 음성: ElevenLabs TTS (자연스러운 한국어) / 브라우저 Web Speech(무료)
- 법령: 국가법령정보 Open API
