# archive-viewer

X(구 Twitter) 데이터 아카이브 zip을 넣으면 **인터넷 없이, 브라우저만으로** 과거 타임라인을 X 웹 UI와 거의 같은 모습으로 보여주는 개인용 뷰어.

- 저장소 https://github.com/dexteritz/archive-viewer · MIT

## 상태
- M0 계획 완료(2026-09-17). 코드 없음. 다음: M1 스파이크(Node 설치 · 단일 파일 빌드 · zip 파싱 · 한계 측정)
- 확정/미정 항목 `docs/spec/01-requirements.md` §9 · 진행 `docs/spec/03-tasks.md`

## 핵심 원칙 (요약)
- 실행 시 네트워크 요청 0. 입력은 아카이브 zip과 브라우저뿐 → `docs/spec/00-constitution.md`
- 서버 없음. 산출물은 단일 HTML 파일, 더블클릭으로 실행 → `docs/adr/0001`
- zip은 풀지 않고 필요한 것만 지연 읽기. 파생 데이터는 브라우저 안에만 → `docs/adr/0005`
- 모든 커밋은 빌드·실행 가능. 동작 → 레이아웃 → 세부 스타일 순

## 문서 지도
| 경로 | 내용 |
|---|---|
| `docs/spec/00-constitution.md` | 헌장(불변 원칙) |
| `docs/spec/01-requirements.md` | 요구사항 명세(SRS) |
| `docs/spec/02-plan.md` | 구현 계획(산출물·모듈·데이터 흐름·마일스톤·테스트) |
| `docs/spec/03-tasks.md` | 작업 목록·완료 기준 |
| `docs/adr/` | 아키텍처 결정 기록 |
| `docs/log/` | 작업 로그(일자별) |
| `docs/learn/` | 조사·학습 노트(아카이브 포맷 등) |

## 빠른 시작
- M1 완료 후 작성. 목표: `dist/archive-viewer.html` 더블클릭 → zip 드래그 → 타임라인
- 아카이브 zip은 `data/<계정명>/`에 둔다(`data/`는 커밋되지 않음)
