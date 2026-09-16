# ADR-0004: core / adapters / ui 계층 분리

- 상태: 제안 · 2026-09-17

## 맥락
- 확장 경로: 데스크톱 → 모바일 웹/PWA · IndexedDB → 서버 모드 · zip → 추출 폴더/분할 zip · 트윗 → 좋아요/DM · tweet-sweep 연계
- 헌장 P4(코어 순수) · P5(확장 지점)

## 결정
```
src/
  core/        순수 TS. 브라우저·React 무의존
    archive/   YTD 접두 파서 · manifest · 스키마 타입 · 버전 대응
    model/     정규화 모델: Account, Profile, Tweet, Media, Entity
    query/     타임라인 정렬·탭 필터·검색·스레드 재구성·날짜 인덱스
    ports/     인터페이스: ArchiveSource, TweetStore, MediaResolver
  adapters/    ports 구현
    zip/       zip 엔트리 인덱스·지연 추출(ADR-0005)
    idb/       IndexedDB 저장소
    memory/    테스트용 인메모리 저장소
    worker/    파싱 Worker 브리지
  ui/          React. 라우트·화면·컴포넌트·테마·i18n
  app/         조립(의존성 주입) · 진입점
```
- 의존 방향: `ui → app → core ← adapters`. `core`는 `ports`만 알고 구현을 모름
- 콘텐츠 유형은 `model`에 판별 유니온으로 추가(좋아요·DM은 새 타입 + 새 파서)

## 이유
- UI·저장소·소스를 바꿔도 파서·쿼리 유지. 코어는 Node에서 빠르게 테스트
- tweet-sweep(ADR-0005)과 같은 원칙 → 두 프로젝트 학습 연결

## 대안과 기각 사유
| 대안 | 기각 사유 |
|---|---|
| 컴포넌트 안에서 직접 파싱·저장 | 모바일·서버 모드 전환 시 재작성 |
| 처음부터 모노레포(패키지 분리) | 현 규모에 과함. 폴더 경계로 시작, 필요 시 분리 |

## 결과·후속
- `02-plan.md`에 모듈별 책임·인터페이스 시그니처 기술
