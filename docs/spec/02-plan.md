# 구현 계획 (Plan)

- 상태: v0.1 · 2026-09-17 · SRS v0.3 기준. 라이브러리 선택은 M1 스파이크 후 확정(§8)
- 원칙: 모든 커밋 실행 가능(헌장 P3) · 동작 → 레이아웃 → 세부 스타일 · 코어 순수(P4) · 크기 무관 성능(P7)

## 1. 산출물·실행 방식
- 산출물: `dist/archive-viewer.html` 1개(JS·CSS·Worker 인라인). `file://`로 열림. 커밋하지 않고 GitHub Releases에 첨부 **[제안]**. 모바일 경로용 정적 호스팅은 M6 이후
- 개발: `npm run dev`(localhost) · 릴리스 검증은 반드시 `file://`에서(제약이 다름)
- 명령: `npm run dev` · `npm run build` · `npm run check`(= 타입검사 + lint + 테스트) · `npm test`

## 2. 모듈 구조 (ADR-0004)
| 경로 | 책임 | 의존 |
|---|---|---|
| `src/core/archive` | YTD 접두 파서 · manifest 해석 · 분할 파일 목록 · 원시 스키마 타입 · 정규화(`normalizeTweet`) | 없음 |
| `src/core/model` | `Account` `Profile` `Tweet` `MediaRef` `Like` 타입 · 판별 유니온 `kind` | 없음 |
| `src/core/query` | 탭 필터 · 정렬 · 셀프 스레드 재구성 · 날짜 인덱스(연→월→건수) · 검색(부분 일치, 후에 인덱스) | model |
| `src/core/ports` | `ArchiveSource` `TweetStore` `MediaResolver` `SourceHandleStore` 인터페이스 | model |
| `src/adapters/zip` | zip 중앙 디렉터리 인덱스 · 엔트리 텍스트/Blob 지연 읽기 | ports |
| `src/adapters/idb` | IndexedDB 저장소(스토어: accounts · tweets · likes · meta) · 커서 페이지네이션 | ports |
| `src/adapters/memory` | 인메모리 `TweetStore`(테스트) | ports |
| `src/adapters/worker` | 파싱 파이프라인을 Worker에서 실행, 진행률·배치 메시지 | core, zip |
| `src/ui` | 해시 라우터 · 화면 · 컴포넌트 · 테마 토큰 · i18n 문자열 | ports(주입) |
| `src/app` | 조립(어댑터 생성·주입) · 진입점 | 전부 |
- 의존 방향 `ui → app → core ← adapters`. `core`는 브라우저 전역(`window` `document` `indexedDB`) 참조 금지(lint 규칙으로 강제)

## 3. 핵심 인터페이스 (요지)
```ts
interface ArchiveSource {            // zip · 추출 폴더 · (확장) 서버
  entries(): Promise<EntryMeta[]>;   // 경로·크기만. 본문은 읽지 않음
  readText(path: string): Promise<string>;
  readBlob(path: string): Promise<Blob>;
}
interface TweetStore {               // IndexedDB · memory · (확장) 서버
  putAccount(a: Account, p: Profile): Promise<void>;
  putTweets(accountId: string, batch: Tweet[]): Promise<void>;
  timeline(accountId: string, q: { tab: Tab; before?: Cursor; limit: number }): Promise<Page<Tweet>>;
  get(id: string): Promise<Tweet | undefined>;
  thread(id: string): Promise<Tweet[]>;
  search(accountId: string, q: SearchQuery): Promise<Page<Tweet>>;
  dateIndex(accountId: string): Promise<DateIndex>;
  listAccounts(): Promise<Account[]>;
  deleteAccount(accountId: string): Promise<void>;
}
interface MediaResolver { url(ref: MediaRef): Promise<string>; release(url: string): void; }
interface SourceHandleStore { save(accountId, h: SourceHandle): Promise<void>; restore(accountId): Promise<ArchiveSource | null>; }
```
- `Tweet`: `id` `accountId` `createdAt`(epoch ms, 직접 파싱) `text`(엔티티 언이스케이프·range 적용) `entities[]`(멘션·해시태그·URL, 오프셋) `media: MediaRef[]` `kind: 'post'|'reply'|'retweet'|'quote'` `inReplyTo?` `quotedUrl?` `counts{likes,reposts}` `source` `lang` `isSelfThread`
- `MediaRef`: `tweetId` `fileName`(zip 내 경로) `type` `aspect` `alt?`

## 4. 데이터 흐름
- 불러오기: zip 선택 → `ZipSource.entries()` → Worker: `manifest.js` → `account.js`·`profile.js` → `tweets*.js` 순서로 `readText` → 파싱·정규화 → 1,000건 배치로 `putTweets` → `note-tweet.js` 병합 → `like.js` → 진행률 → 원본 핸들 저장 → `#/<username>`으로 이동
- 열람: 타임라인이 `timeline()` 커서 호출(최신순 인덱스 `[accountId, createdAt]`) → 가상화 목록이 화면 근처 20~40행만 렌더 → 카드가 보일 때 `MediaResolver.url()` → zip 엔트리 1개 추출 → Blob URL → 화면 밖이면 `release`
- 재방문: `listAccounts()`에 계정 있으면 파싱 없이 타임라인. 미디어는 `SourceHandleStore.restore()`로 원본 재연결(불가 시 재선택 안내, 텍스트는 그대로 표시)

## 5. 마일스톤 (완료 기준 = 체크아웃 후 실행해 보이는 것)
| M | 내용 | 완료 기준 |
|---|---|---|
| M0 | 헌장·SRS·ADR·plan·tasks | 완료 2026-09-17 |
| M1 | 스파이크·골격: Node · Vite+React+TS · 단일 파일 빌드 · zip 선택→`account.js`·`tweets*.js` 파싱 · 한계 측정 | `dist` html 더블클릭 → zip 드롭 → "@user · N건 · 파싱 s초" 표시. ADR-0003/0005 확정 |
| M2 | 타임라인 MVP: 모델·정규화(테스트) · Worker 파싱 · IDB 저장 · 가상화 타임라인 텍스트 카드 · 엔티티 링크 · 게시물/답글 탭 · 재방문 즉시 표시 | 3만 건 스크롤 끊김 없음, 재방문 ≤ 2초 |
| M3 | 미디어·프로필: zip 지연 추출 · 사진 그리드 · 동영상/GIF · 확대 · 프로필 헤더 · 미디어 탭 | 미디어 트윗이 X처럼 보임, 메모리 zip 크기 무관 |
| M4 | 상세·스레드·검색·날짜·좋아요: `#/status/<id>` · 셀프 스레드 · 검색·기간·유형 필터 · 연/월 점프 · 좋아요 탭 · note-tweet 병합 | 일기처럼 특정 달로 이동해 열람 가능 |
| M5 | 다중 계정·영속화·테마: 계정 전환 · 핸들 저장/폴백 · 계정 데이터 삭제 · 다크/라이트 · CSP 네트워크 0 검증 | 계정 3개 전환, 개발자 도구 네트워크 탭 요청 0 |
| M6 | UI 충실도·반응형: X 3열 레이아웃 픽셀 다듬기 · 모바일 반응형 · i18n 분리 · 접근성 기본 · 릴리스 | 스크린샷 비교 통과, 폰 브라우저에서 열람 |
| M7+ | 확장: PWA · 통계 · 내보내기 · 온라인 보강 · tweet-sweep 연계 · 서버 모드 | 별도 계획 |

## 6. 테스트 전략
- 픽스처: `tests/fixtures/synthetic/` — 스크립트로 생성한 가짜 아카이브(트윗 ~30건: 원글·답글·RT·인용·사진·동영상·GIF·장문·HTML 엔티티·range·분할 파일). 실데이터 금지
- `core`: Vitest 단위 테스트 필수(파서·정규화·쿼리·스레드·날짜 인덱스). 커버리지 목표 core 90%
- `adapters/idb`: `fake-indexeddb`로 Node에서 테스트. `adapters/zip`: 테스트 중 생성한 zip으로
- `ui`: 핵심 컴포넌트(`TweetText` 엔티티 렌더, `MediaGrid` 배치) 컴포넌트 테스트. 화면 전체는 수동 체크리스트(`file://`·네트워크 0·재방문)
- 성능: M1·M2에서 3만 건 합성 데이터로 파싱·스크롤 측정, 수치는 `docs/log/`에 기록

## 7. 품질 게이트
- 커밋 전 `npm run check` 통과 · 빌드 산출물 ≤ 2MB · `core`에서 브라우저 전역 참조 0(lint)
- 네트워크 0: `<meta http-equiv="Content-Security-Policy">`로 `connect-src 'none'` 등 차단 + 개발자 도구 확인 **[검증: `file://`에서 CSP 동작]**

## 8. 미정 (M1 스파이크로 결정)
- zip 라이브러리: zip.js(1순위) / unzipit · 가상화: `@tanstack/react-virtual`(1순위) · IDB 래퍼: `idb`(1순위) / 직접 · 스타일: CSS Modules + 토큰(1순위) · Worker 인라인 방식(단일 파일 안에서) · 릴리스 채널(Releases / Pages)

## 9. 위험 대응 (SRS §8 보강)
- `file://`에서 File System Access API 불가 시: zip Blob 사본을 IDB에 저장(용량 확인) → 불가 시 매번 재선택. 텍스트 열람은 어떤 경우에도 유지
- 단일 파일 2MB 초과 시: 라이브러리 교체(Preact·경량 zip) 검토
