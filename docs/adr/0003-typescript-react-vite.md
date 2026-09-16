# ADR-0003: TypeScript + React + Vite 스택

- 상태: 제안 · 2026-09-17 · M1 스파이크 후 확정

## 맥락
- 목표: X 웹 UI 클론 수준의 컴포넌트 트리(타임라인·카드·미디어 그리드·상세) · 3만 건 가상 스크롤 · 단일 HTML 산출물 · 모바일 확장
- 개발 PC에 Node 없음. 실행에는 Node 불필요(산출물은 정적 HTML)
- tweet-sweep 2단계가 TS/React 프론트를 예정(그쪽 ADR-0005) → 스택 공유 시 학습 중복 제거

## 결정
- 언어 TypeScript(strict) · UI React · 빌드 Vite + `vite-plugin-singlefile` · 테스트 Vitest · 린트 ESLint + Prettier
- 스타일: CSS 변수 기반 디자인 토큰 + CSS Modules **[제안]**(유틸리티 프레임워크는 UI 단계에서 재검토)
- 목록 가상화: 경량 라이브러리(`@tanstack/react-virtual` 등) **[제안]**
- 라우팅: 해시 라우터(`file://` 호환). 상태 관리는 React 내장 + 필요 시 경량 스토어
- Node LTS를 개발 PC에 설치(winget). 패키지 매니저 npm(기본) **[제안]**

## 이유
- 컴포넌트 모델이 UI 클론에 적합. 채용 시장 표준 → 학습 목표(웹/프론트엔드 기본기)와 일치
- Vite는 단일 파일 번들·Worker 번들 지원, 빌드 빠름. Vitest는 Vite 설정 공유
- TS 타입이 아카이브 스키마를 문서화·검증(파서 안전성)

## 대안과 기각 사유
| 대안 | 기각 사유 |
|---|---|
| 바닐라 JS 무빌드 | Node 설치 회피 가능하나 타입·테스트·컴포넌트 재사용 없음. 3만 건 가상화·확장에 불리 |
| Svelte / Vue / Preact | 기술적으로 적합. 채용 빈도·tweet-sweep 연계에서 React 열세 없음. Preact는 번들 축소 필요 시 교체 후보 |
| Python(FastAPI+HTMX) | 서버 필요 → ADR-0001 위반 |

## 결과·후속
- M1: Node 설치 → Vite 템플릿 → 단일 파일 빌드가 `file://`에서 열리는지 확인 → 커밋
