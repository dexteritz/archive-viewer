# 작업 목록 (Tasks)

- 상태: v0.1 · 2026-09-17 · `02-plan.md` v0.1 기준. 표기: `[ ]` 대기 `[~]` 진행 `[x]` 완료
- 규칙: 작업 하나 = 커밋 하나(문서·테스트 분리 가능). 완료 기준을 만족해야 `[x]`. 순서는 위→아래, 의존 없는 것은 병행 가능

## M1 스파이크·골격
- [ ] T01 Node LTS 설치(winget) · `node -v` `npm -v` 확인 · 버전을 `docs/log/`에 기록
- [ ] T02 Vite React+TS 템플릿 · ESLint(TS·React·`core` 전역 참조 금지 규칙) · Prettier · Vitest · `npm run check` 통과 → 커밋. 완료: `npm run dev`로 빈 화면
- [ ] T03 `vite-plugin-singlefile` 적용 → `dist/archive-viewer.html` 1개 · `file://`로 열어 렌더 확인(스크린샷) → 커밋
- [ ] T04 zip 선택 UI(파일 선택 + 드롭) · zip 어댑터로 엔트리 목록 · `data/account.js` `readText` · YTD 접두 파서(단위 테스트) · 화면에 `@username` 표시 → 커밋
- [ ] T05 `manifest.js`로 `tweets*.js` 목록 → 전부 파싱 · 건수·첫 5건 텍스트 표시 · 파싱 시간 측정 → 커밋
- [ ] T06 한계 측정: `file://`에서 File System Access API 가용 · `navigator.storage.estimate()` · IDB에 zip Blob 저장 상한 · Worker 인라인 동작 · 탭 메모리 → `docs/learn/browser-limits.md` → 커밋
- [ ] T07 실아카이브 구조 확인(파일명·키·건수만) → `learn/x-archive-format.md`의 `(검증)` 해소 · ADR-0003/0005 상태 확정 · SRS §3 zip 크기 기입 → 커밋

## M2 타임라인 MVP
- [ ] T08 `core/model` 타입 · `normalizeTweet`(언이스케이프·range·엔티티 오프셋·kind 판정·날짜 파싱) · 합성 픽스처 생성 스크립트 · 단위 테스트
- [ ] T09 Worker 파싱 파이프라인(진행률·1,000건 배치) · 메인 스레드 비차단 확인
- [ ] T10 IDB 스토어(accounts·tweets·meta, 인덱스 `[accountId, createdAt]`) · 커서 페이지네이션 · `fake-indexeddb` 테스트
- [ ] T11 가상화 타임라인 · `TweetCard`(아바타·이름·@handle·상대시각·본문·지표) · `TweetText`(멘션·해시태그·URL 링크) · 컴포넌트 테스트
- [ ] T12 탭 게시물/답글 · 답글 헤더 · RT 카드 · 인용 링크 플레이스홀더
- [ ] T13 재방문: 저장된 계정 있으면 파싱 없이 타임라인 · 3만 건 합성 데이터로 스크롤·재방문 시간 측정 기록

## M3 미디어·프로필
- [ ] T14 `MediaResolver`(zip 엔트리 지연 추출 · Blob URL · 해제) · 누락 파일 플레이스홀더
- [ ] T15 사진 그리드 1~4장(X 배치 규칙) · 확대 뷰
- [ ] T16 동영상/GIF 인라인 재생(variants 중 최고 비트레이트 mp4)
- [ ] T17 프로필 헤더(배너·아바타·bio·위치·웹사이트·가입일·팔로워/팔로잉·게시물 수)
- [ ] T18 미디어 탭(그리드)

## M4 상세·스레드·검색·날짜·좋아요
- [ ] T19 해시 라우터 · `#/<username>/status/<id>` 상세 · 뒤로가기
- [ ] T20 셀프 스레드 재구성(query 테스트) · 상세에서 연결선 표시
- [ ] T21 검색(부분 일치) · 기간 · 유형 필터 · 해시태그 클릭
- [ ] T22 연/월 점프 · 날짜 구분선 · 날짜 인덱스(query 테스트)
- [ ] T23 좋아요 탭(`like.js`, 축약 카드 + 한계 안내)
- [ ] T24 `note-tweet.js` 장문 병합(매칭 규칙은 T07 결과 반영)

## M5 다중 계정·영속화·테마
- [ ] T25 계정 목록·전환 UI · 계정 데이터 삭제
- [ ] T26 `SourceHandleStore`: 핸들 저장(가능 시) → Blob 사본 → 재선택 폴백
- [ ] T27 다크/라이트 테마 토큰
- [ ] T28 CSP 삽입 · 개발자 도구로 네트워크 요청 0 확인 · 체크리스트 문서화

## M6 UI 충실도·반응형·릴리스
- [ ] T29 X 3열 레이아웃 · 카드 간격·타이포·아이콘 다듬기(스크린샷 비교)
- [ ] T30 모바일 반응형(1열·하단 탭) · 터치 확인
- [ ] T31 i18n 문자열 분리(ko 기본) · 접근성 기본(키보드·alt)
- [ ] T32 릴리스: 빌드 산출물 GitHub Releases 첨부 · README 빠른 시작 작성
