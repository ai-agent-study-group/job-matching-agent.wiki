# web 앱 구성 안내

프론트엔드(JMA 앱)는 레포의 [`web/`](https://github.com/ai-agent-study-group/job-matching-agent/blob/main/web) 폴더에 있습니다. 사이트 목록 설정, 이력 직접 등록, 공고별 평가 결과와 매칭 근거 확인 화면을 담당합니다. 백엔드(루트 `src/`, Python)와는 의존성·도구가 분리되어 있습니다.

## 기술 스택

- **Next.js 16** (App Router) · **React 19** · **TypeScript** (strict)
- **Tailwind CSS v4** + **shadcn/ui** (new-york, Radix 기반) · **lucide-react**
- 상태: **Zustand**(클라이언트) · **TanStack Query**(서버 데이터)
- 패키지 매니저 **npm** (`.npmrc`에 `legacy-peer-deps=true` — shadcn peer 충돌 회피)

단일 언어(한국어) 앱으로 i18n은 쓰지 않습니다. 계획(필요 시 도입): 애니메이션은 CSS 우선, 복잡할 때만 Framer Motion. 로컬 저장 `idb`/`localforage`. 테스트 `Vitest`/`Playwright`. Cloudflare는 현재 미사용.

## 로컬 실행

```bash
cd web
npm install
npm run dev          # http://localhost:3000
```

| 명령 | 내용 |
| --- | --- |
| `npm run dev` | 개발 서버 |
| `npm run build` | 프로덕션 빌드 |
| `npm run lint` | ESLint |
| `npm run type-check` | `tsc --noEmit` |
| `npm run format` | Prettier |

> 레포 루트의 `npm run docs:dev`(이 문서 사이트)와는 다릅니다. 그쪽은 문서 미리보기 전용 도구입니다.

## 폴더 구조 (목적별 레이어)

코드를 **무엇을 하는가**로 나눠 둡니다. 의존은 위→아래로만 흐르고 역방향 import는 금지합니다. import 별칭 `@/*`는 `web/` 루트를 가리킵니다.

```
app·components  →  domain  →  data·constants  →  utils·lib
(페이지·UI)        (앱 고유 로직)  (데이터·설정값)      (순수 유틸·외부 연동)
```

- `app/` — App Router 페이지·레이아웃·route handler.
- `components/` — `ui/`(shadcn 생성물) · `layout/`(전역 네비) · `shared/`(2개+ 도메인 재사용) · `<도메인>/`.
- `domain/` — 매칭·계산·검증 등 이 앱 고유 로직. `constants/` — 변하지 않는 설정값. `utils/` — 순수 유틸. `lib/` — 외부 SDK·인프라 어댑터.

### 현재 반영된 구조

매칭 기능을 레이어별로 아래처럼 둡니다. `app/`·`components/`의 세부 파일은 기능 추가에 따라 바뀌므로 **레이어 배치만 기준**으로 삼습니다. `domain/matching/`·`data/jobs/`가 이 앱의 고정 구조입니다.

```
app/             # /(홈) · /backend · /data · /admin · /study (라우트는 변동 가능)
components/
├── layout/      # SiteHeader 등 전역 네비
├── matching/    # DomainPage · ChatPanel (매칭 도메인 UI)
└── admin/       # 내부 가이드 UI
domain/matching/ # types · jobs(분야 설정) · search(공고 검색·읽기) · agent(규칙 기반 목 에이전트)
data/jobs/       # backend.json · data.json(공고) · sources.json(수집 소스)
hooks/           # use-chat (목 에이전트 호출)
```

> 백엔드·API는 **전부 목(mock)** 입니다. `domain/matching/agent.ts`의 `runAgent`가 실제 모델 대신 규칙으로 검색→읽기→답변을 재현합니다. 실제 백엔드가 붙으면 `hooks/use-chat.ts`의 `runAgent` 호출을 API 호출로 교체합니다.

주요 규칙: 라우트 진입점(`app/**/page.tsx`·`layout.tsx`)만 `export default function`, 나머지 컴포넌트는 `const` 화살표 함수. 기본 Server Component, 사용자 입력·브라우저 API가 필요할 때만 `'use client'`. `components/ui/`는 shadcn 생성물이라 직접 수정하지 않고 바깥 래퍼로 커스터마이즈합니다.

## 규칙·설계 문서

FE 규칙의 **단일 출처는 이 폴더(`docs/fe/`)** 입니다. 코드 작성 전 읽습니다.

- [TECH.md](FE-기술) — 스택·폴더 구조·상태관리·SEO·네이밍
- [AI_RULES.md](FE-AI-규칙) — 서버/클라 컴포넌트·선언 스타일·Tailwind 우선순위
- [ANIMATION.md](FE-애니메이션) — 애니메이션 용어·CSS 구현
- [FEATURE.md](FE-기능) — 공통 기능 패턴

코딩 에이전트용 요약은 [`web/CLAUDE.md`](https://github.com/ai-agent-study-group/job-matching-agent/blob/main/web/CLAUDE.md)·[`web/AGENTS.md`](https://github.com/ai-agent-study-group/job-matching-agent/blob/main/web/AGENTS.md)에 있습니다.
