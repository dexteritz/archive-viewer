# X 데이터 아카이브 포맷 노트

- 작성 2026-09-17. 출처: 공개 문서·선행 프로젝트·과거 아카이브 경험. **실제 zip으로 검증 전** 항목은 `(검증)` 표기 → M1 스파이크에서 확인 후 갱신
- 아카이브 내용(트윗 본문·개인정보)은 이 저장소 어디에도 복사하지 않는다. 구조만 기록

## zip 루트
- `Your archive.html` — X 제공 오프라인 뷰어(단순 목록형). `assets/`의 JS·CSS 사용
- `assets/` — 공식 뷰어 리소스. 본 프로젝트는 사용하지 않음
- `data/` — 실데이터. `*.js` + 미디어 폴더

## data/*.js 형식
- 각 파일 = `window.YTD.<type>.part<N> = [ ...JSON 배열... ]` 한 줄 접두 + JSON. 접두를 잘라내고 `JSON.parse`
- 큰 타입은 `tweets.js`, `tweets-part1.js`… 로 분할. 분할 목록의 정본은 `manifest.js` (검증)
- `manifest.js` = `window.__THAR_CONFIG = {...}`: `userInfo{accountId,userName,displayName}` · `archiveInfo{sizeBytes,generationDate,isPartialArchive,maxPartSize}` · `dataTypes.<type>.files[{fileName,globalName,count}]` (검증)
- 인코딩 UTF-8. `full_text`는 HTML 엔티티 이스케이프됨(`&amp;` `&lt;` `&gt;`) → 표시 전 언이스케이프

## 주요 파일
| 파일 | 내용 | 비고 |
|---|---|---|
| `tweets.js` | 내 트윗(원글·답글·RT) 전체 | 핵심. 객체 키 `tweet` |
| `tweets_media/` | 트윗 첨부 미디어 | 파일명 `<tweet_id>-<원본 파일명>`. 사진 jpg/png, 동영상·GIF mp4 (검증) |
| `account.js` | `accountId` `username` `accountDisplayName` `createdAt` `email` | 계정 식별 키 = accountId |
| `profile.js` | `description{bio,website,location}` `avatarMediaUrl` `headerMediaUrl` | 파일은 `profile_media/` |
| `note-tweet.js` | 장문 게시물(Note Tweet) 전문 | 트윗 객체엔 절단 본문만. 매칭 키 (검증: `noteTweetId`↔트윗 연결 방법) |
| `like.js` | `tweetId` `fullText` `expandedUrl` | 작성자·시각 없음 → 카드 렌더 한계 |
| `follower.js` `following.js` | `accountId` 목록 | 이름 없음. 카운트 용도 |
| `direct-messages*.js` `direct-messages-media/` | DM | 범위 미정 |
| `deleted-tweets.js` | 최근 삭제 트윗 | 존재 여부 (검증) |
| `community-tweet.js` | 커뮤니티 게시물 | 존재 여부 (검증) |
| `tweet-headers.js` | id·user_id·created_at만 | 인덱스 용도 |
| 기타 | `block.js` `mute.js` `lists-*.js` `moment.js` `ad-*.js` `personalization.js` … | 범위 밖 |
- 북마크는 아카이브에 **없음**

## tweet 객체 필드 (사용 예정)
- 식별·본문: `id_str` `full_text` `display_text_range[start,end]` `lang` `source`(HTML `<a>`) `created_at`(`"Wed Oct 10 20:19:24 +0000 2018"` — 브라우저 `Date.parse` 의존 금지, 직접 파싱)
- 엔티티: `entities.hashtags[]` `entities.user_mentions[{screen_name,name,id_str,indices}]` `entities.urls[{url,expanded_url,display_url,indices}]` `entities.symbols[]`
- 미디어: `extended_entities.media[{id_str,type:photo|video|animated_gif,media_url_https,sizes,video_info{aspect_ratio,variants[{bitrate,content_type,url}]},indices}]`
- 관계: `in_reply_to_status_id_str` `in_reply_to_user_id_str` `in_reply_to_screen_name`
- 지표: `favorite_count` `retweet_count` `favorited` `retweeted` `possibly_sensitive` `edit_info`

## 오프라인 렌더링의 구조적 한계
- 타인 트윗 객체 없음: 답글 원문·인용 원문·RT 원문(미디어 포함) 모두 없음. RT는 `full_text`가 `RT @user: …`로 시작하고 절단됨(`retweeted_status` 없음, 검증)
- 인용 판정: `entities.urls[].expanded_url`이 `x.com|twitter.com/<user>/status/<id>` 패턴
- 셀프 스레드만 재구성 가능: `in_reply_to_user_id_str == 내 accountId`
- 프로필 이름 변경 이력 없음 → 모든 트윗은 현재 프로필로 표시
- 오래된 미디어는 파일 누락 가능 → 플레이스홀더 필요

## 규모 추정 (검증)
- 트윗 3만 건 텍스트 ≈ 30~60MB `tweets.js`. 미디어 포함 zip은 수백 MB~수 GB
- 대용량 계정은 zip 여러 개로 분할 제공(`isPartialArchive`) 가능성
