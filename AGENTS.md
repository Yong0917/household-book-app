# Repository Guidelines

## 프로젝트 개요
**MoneyLog**는 Next.js 15 (App Router) + React 19 + Supabase + Tailwind CSS v3 기반의 개인 가계부 PWA입니다. 별도의 Android WebView 래퍼 프로젝트(`money-logs-android`)에 패키징되어 네이티브 앱으로도 제공됩니다.

## 프로젝트 구조 및 모듈 구성
- `app/`: Next.js 15 App Router 라우트
  - `app/page.tsx`: 홈 엔트리포인트 (`getSession()`으로 즉시 `/ledger/daily` 또는 `/auth/login` 리다이렉트)
  - `app/(protected)/`: 보호 영역 (`ledger/{daily,calendar}`, `statistics/{,category/[categoryId],report/[year]/[month]}`, `notes/{,[id]}`, `settings/{,assets,categories,recurring,notifications,reports,cleanup}`). `GuestModeProvider`로 감싸 비인증 사용자도 게스트 모드로 탐색 가능
  - `app/auth/`: 인증 흐름 (`login`, `sign-up`, `sign-up-success`, `callback`, `confirm`, `set-session`, `forgot-password`, `update-password`, `account-recovery`, `error`)
  - `app/api/`: Route Handlers (`analyze-receipt`, `backup`, `export/transactions`, `import/transactions`)
  - 공개/법적 페이지: `app/privacy`, `app/terms`, `app/delete-account`
- `components/`: 기능별 UI 컴포넌트 (`layout/`, `ledger/`, `notes/`, `settings/`, `statistics/`, `legal/`, `ui/` shadcn/ui 프리미티브) 및 루트 공통 컴포넌트(`AppSplash`, `DeletionGuard`, `PushNotificationInit`, `Biometric*`, 인증 폼)
- `hooks/`: 커스텀 훅 (`useSwipeMonth.ts` 및 `__tests__/`)
- `lib/`:
  - `lib/actions/`: `"use server"` Server Actions (`transactions`, `categories`, `assets`, `recurring`, `notes`, `reports`, `notifications`, `account`, `receiptAccess`, `cleanup`)
  - `lib/supabase/`: Supabase 클라이언트 (`server.ts`, `client.ts`, `admin.ts`, `proxy.ts`)
  - `lib/context/`: `GuestModeContext.tsx`
  - `lib/mock/`: 게스트 모드 샘플 데이터(`guestData.ts`) 및 타입
  - `lib/utils/` 및 `lib/utils.ts`: KST 시간대(`timezone.ts`), 캐시(`ledgerCache.ts`), 생체인증 브리지(`biometric.ts`), 파일 다운로드(`download.ts`), 이미지 처리(`imageUtils.ts`), 메모 매칭(`memoMatch.ts`), PostgREST 이스케이프(`postgrest.ts`) 등
- `supabase/`:
  - `supabase/migrations/`: PostgreSQL 스키마, 인덱스, RPC 함수 마이그레이션
  - `supabase/functions/`: Deno 기반 Supabase Edge Functions (`send-monthly-report`, `send-recurring-notifications` — `tsconfig.json`에서 제외됨)
- `public/` & `docs/`: 정적 자산, PRD/로드맵(`docs/prd/`, `docs/roadmap/`), 성능 분석(`docs/PERFORMANCE_REVIEW.md`), 스크린샷(`docs/screenshots/01-login.png`~`06-add-transaction.png`, `docs/store-assets/`)

## 빌드, 테스트 및 개발 명령어
- `npm install`: `package-lock.json` 기준 의존성 동기화
- `npm run dev`: 로컬 개발 서버 실행 (`http://localhost:3000`)
- `npm run build`: 프로덕션 빌드 (App Router 및 TypeScript 오류 사전 검증)
- `npm run start`: 프로덕션 빌드 로컬 실행
- `npm run lint`: ESLint 검사 (`eslint .`)
- `npm test`: Jest 단위 테스트 실행 (`npm run test:watch`, `npm run test:coverage` 지원)

## 아키텍처 및 핵심 규칙

### 인증 및 Supabase 클라이언트
- **클라이언트 선택**:
  - `lib/supabase/server.ts`: Server Component, Server Action, API 라우트
  - `lib/supabase/client.ts`: `"use client"` 컴포넌트
  - `lib/supabase/admin.ts`: RLS 우회가 필요한 서버 작업 전용 (`app/api/analyze-receipt`, `lib/actions/receiptAccess.ts` 등 최소 범위로 제한)
  - `lib/supabase/proxy.ts`: `middleware.ts`에서 호출하는 실제 세션 미들웨어 로직 (`updateSession`)
- **Fluid compute 주의**: Supabase 클라이언트를 전역 변수에 저장하지 말고 요청/함수 내부에서 매번 생성합니다.
- **`getClaims()` vs `getUser()`**:
  - `middleware.ts` → `lib/supabase/proxy.ts`는 홈(`/`)을 건너뛰고, 그 외 경로에서 `getClaims()`로 로컬 JWKS 검증을 먼저 수행한 뒤 토큰이 없거나 만료 10분 이내(`REFRESH_THRESHOLD_SEC = 600`)일 때만 `getUser()`로 세션을 갱신합니다.
  - Server Action은 `getClaims()`를 사용하고, API 라우트(`app/api/`)는 `getUser()`를 사용합니다.
  - `app/page.tsx`만 첫 진입 TTFB 단축을 위해 `getSession()`으로 즉시 리다이렉트합니다.

### Server Action, 캐싱 및 성능
- 모든 `lib/actions/*.ts` 첫 줄에 `"use server"`를 선언합니다.
- `revalidatePath`는 `/settings/categories`, `/settings/assets`, `/settings/recurring`, `/notes`에서 사용합니다. `transactions.ts`는 `revalidatePath`를 호출하지 않으며 클라이언트(`LedgerTabView`)가 로컬 캐시 반영 후 무음 재검증합니다.
- `getCategories`, `getAssets`는 `React.cache()`로 동일 요청 내 중복 호출을 제거합니다.
- 주요 DB RPC: `delete_current_user`, `get_monthly_report_data`, `get_report_list`, `get_monthly_trend`, `suggest_memos`, `reorder_assets`, `reorder_categories`, `get_category_memo_counts`.
- 가계부·통계 화면은 서버 Promise 스트리밍 + `localStorage`(`ledger_cache_v1`, `stats_cache_v1`) 캐시 우선 표시 패턴을 사용합니다. `next.config.ts`의 `experimental.staleTimes.dynamic = 30`으로 30초 내 탭 재방문 시 서버 왕복을 줄입니다.
- **초기 번들 주의**: `app/(protected)/layout.tsx`에 마운트되는 클라이언트 컴포넌트에서 `@/lib/supabase/client`를 정적 임포트하지 말고 필요한 시점에 동적 `import()`로 로드합니다.

### 시간대 처리 (KST)
- DB에는 UTC로 저장하고 UI에는 KST로 표시합니다. `lib/utils/timezone.ts` 유틸(`utcIsoToKST`, `getNowKST`, `getMonthRangeUTC` 등)을 사용합니다.
- `utcIsoToKST()`와 `getNowKST()` 반환값은 반드시 `getUTCFullYear()`, `getUTCHours()` 등 **UTC 계열 메서드**로 읽어야 합니다(`getHours()` 등 로컬 메서드 사용 금지).

### 게스트 모드
- 비인증 사용자가 보호 영역에 접근하면 `GuestModeContext`의 `isGuest`가 `true`가 되며 `lib/mock/guestData.ts`의 샘플 데이터를 표시합니다.
- 데이터 쓰기 동작 시 `useGuestMode().requireLogin()`으로 로그인 유도 모달을 표시합니다.

### Android WebView 연동
- 플랫폼 감지는 `lib/utils/biometric.ts`의 `isAndroidApp()`을 사용합니다(`AndroidBridge.getPlatform()` 우선, `__MONEYLOGS_ANDROID_APP__`, `localStorage`, UA 순 폴백).
- 네이티브 브리지 연동 기능: FCM 푸시 토큰 등록(`PushNotificationInit` → `device_tokens`), 생체인증 재로그인(`Biometric*` 컴포넌트 및 `lib/utils/biometric.ts`), 파일 다운로드(`lib/utils/download.ts`), 하드웨어 뒤로가기(`history.pushState` / `popstate`로 Drawer·SearchView 단계별 닫기).

## 코딩 스타일 및 네이밍 규칙
- TypeScript(`strict: true`), 2-space 들여쓰기, 세미콜론을 사용합니다.
- React 컴포넌트는 `PascalCase`(`TransactionSheet.tsx`), 함수와 변수는 `camelCase`, `app/` 라우트 세그먼트는 소문자를 사용합니다.
- `tsconfig.json`과 `components.json`에 정의된 `@/` 경로 별칭을 사용합니다.
- UI는 Tailwind CSS v3 + shadcn/ui(`components/ui/`, `new-york` 스타일, `lucide-react`), `vaul`(바텀 시트), `recharts`(차트), `@dnd-kit`(드래그 정렬)을 사용합니다. 디자인 토큰은 `app/globals.css`와 `tailwind.config.ts`에서 관리합니다.
- 폼 검증은 React Hook Form + Zod v4를 사용합니다(Zod v4에서는 `invalid_type_error` 대신 `z.number({ message: "..." })` 형식 사용).

## 테스트 및 검증 가이드라인
- Jest(`jsdom`) + React Testing Library 환경이 구성되어 있습니다(`jest.config.js`, `jest.setup.ts`).
- 테스트 파일은 `**/__tests__/**/*.{ts,tsx}` 또는 `**/*.{spec,test}.{ts,tsx}` 패턴으로 작성합니다(예: `lib/utils/__tests__/`, `lib/__tests__/`, `hooks/__tests__/`).
- PR 또는 작업 완료 전 최소한 `npm run lint`와 `npm test`를 실행하고, 라우트·타입 변경이 큰 경우 `npm run build`까지 확인합니다.
- UI 변경 시 브라우저에서 수동으로 확인하고, 필요 시 `docs/screenshots/` 스크린샷을 갱신합니다.
- 인증·리다이렉트·파일 다운로드/업로드·뒤로가기·safe-area·푸시·생체인증 관련 변경 시 일반 모바일 브라우저와 Android WebView 동작을 함께 점검합니다.
- Supabase 스키마나 RPC 변경 시 기존 마이그레이션을 수정하지 말고 `supabase/migrations/`에 새 마이그레이션 파일을 추가합니다.

## 커밋 및 PR 가이드라인
- Conventional Commits 형식(`feat:`, `fix:`, `perf:`, `refactor:`, `style:`, `chore:`, `build:` 및 선택적 scope 예: `feat(settings):`, `fix(auth):`, `perf(ledger):`)을 따릅니다.
- 커밋은 하나의 기능 또는 버그 단위로 간결하게 유지합니다.
- PR에는 변경 요약, 영향받는 화면/흐름, 필요한 환경 변수 또는 DB 마이그레이션 절차, UI 변경 시 스크린샷을 포함합니다.

## 보안 및 환경 변수
- 비밀값은 `.env.local`에만 저장하고 커밋하지 않습니다(`.env.example`에는 공개 설정 키 예시만 유지).
- 사용 중인 환경 변수:
  - 필수: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
  - 선택 / 서버 전용: `NEXT_PUBLIC_SITE_URL`(이메일 인증 리다이렉트), `SUPABASE_SERVICE_ROLE_KEY`(서버 전용, 절대 노출 금지), `ADMIN_USER_ID`(영수증 스캔 관리·정리 도구 관리자 UUID), `GOOGLE_GENERATIVE_AI_API_KEY`(영수증 AI 스캔·정리 도구용 Gemini `gemini-2.5-flash`)
- 인증·라우트 보호 로직 변경 시 `middleware.ts`, `proxy.ts`, `lib/supabase/proxy.ts`의 동작을 함께 검토합니다.
- 디렉토리별 세부 규칙은 `CLAUDE.md` 및 하위 `CLAUDE.md`(`lib/supabase/CLAUDE.md`, `lib/actions/CLAUDE.md`, `components/CLAUDE.md`, `app/api/CLAUDE.md`)를 참고합니다.
