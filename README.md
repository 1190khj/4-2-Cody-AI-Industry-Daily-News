# Cody AI Industry Daily News

AI 산업 뉴스를 매일 자동으로 수집하고, 최신 후보 기사 1건을 AI로 가공하여 Notion에 저장하는 노코드 뉴스 요약 자동화 프로젝트입니다.

> 코디세이 AI 도구 학습 · 트랙 B 뉴스 요약 자동화 워크플로우 만들기

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 목적 | AI 산업 동향 파악에 필요한 반복적인 뉴스 검색·요약·정리 업무 자동화 |
| 대상 | AI 산업 동향을 빠르게 파악하려는 독자 |
| 뉴스 출처 | ZDNet Korea RSS |
| 자동화 도구 | Make |
| AI 모델 | Gemini 3.5 Flash Lite |
| 저장 도구 | Notion |
| 실행 주기 | 매일 오전 9시, Asia/Seoul |
| 처리량 | 실행당 최대 20건 수집, 최신 후보 1건 가공, 최대 1건 저장 |
| 운영 상태 | 활성화 완료(2026-12-10), 최초 정기 실행 및 신규 기사 저장 결과 확인(2026-12-11 09:00) |

## 2. 결과물

- [Notion 뉴스 데이터베이스 (리스트 보기)](https://app.notion.com/p/431b5306c8768089a8e6e713de3a4187?v=432b5306c87680778077000c6ac70621) — 사용자에 의해 외부 열람 확인. 실제 공유 링크와 일치하는지 제출 전 확인 필요.
- [워크플로우 상세 설명](./워크플로우설명.md)
- [Make Blueprint](./workflow.json) — 공개용 사본: 계정 연결 및 Data Source ID 제거 완료.
- [스크린샷 및 증빙 목록](./screenshots/INDEX.md)

![Notion 저장 결과](./screenshots/03_notion_table.png)
![뉴스 리스트 보기](./screenshots/04b_notion_list_sorted.png)
![정기 자동 실행 저장 결과](./screenshots/17_scheduled_run_result.png)

## 3. 워크플로우 구조

```mermaid
flowchart TD
 A[RSS: 기사 수집] -->|AI 산업 필터| B[후보 기사 집계]
 B --> C[Notion: 기존 기사 조회]
 C --> D[기존 URL 문자열 집계]
 D --> E[후보 기사 개별 분리]
 E -->|중복 방지 필터| F[신규 후보 재집계]
 F --> G[최신 후보 1건 선정]
 G --> H[Gemini: 뉴스 가공 및 관련성 판단]
 H -->|응답 검증 필터| I[Notion: 신규 기사 저장]
 H -. 일시적 오류 .-> J[Retry: 최대 2회]
 I -. 저장 오류 .-> K[Skip]
```

![최종 Make 워크플로우](./screenshots/01_workflow.png)

## 4. 작업 과정 요약

1. 뉴스 주제를 AI 산업으로 정하고, 단일 출처인 ZDNet Korea RSS를 사용하도록 결정했다.
2. Make에서 RSS 수집 모듈과 AI·산업 키워드 필터를 구성했다.
3. Notion에 기사 제목, 요약문, 원문 링크, 발행일시 등을 구분하여 저장할 데이터베이스를 만들었다.
4. 기존 기사 URL을 조회하여 중복을 제거하고, 발행일 기준 최신 후보 1건을 선정하도록 구성했다.
5. Gemini를 연결하고 3줄 요약, 산업 분류, 핵심 키워드 및 감성 분석을 JSON으로 반환하도록 프롬프트와 Response Schema를 설정했다.
6. AI 응답 유효성 검증 필터와 Notion 자동 저장 모듈을 구성했다.
7. 중복 비교 오류를 발견하여 배열 기반 비교를 Text aggregator 기반 URL 문자열 비교로 변경하고 재시험했다.
8. AI가 단순히 기사 작성 수단으로 활용된 기사가 저장되는 문제를 발견하여 `is_relevant` 판단 필드와 Boolean 검증 조건을 추가했다. 부적합 기사 2건 차단 및 적합 기사 1건 저장을 확인했다.
9. 후보 0건 처리, Gemini 일시적 오류 재시도 및 Notion 저장 오류 건너뛰기 정책을 구성했다.
10. 매일 오전 9시 자동 실행을 활성화하고 Notion 표·리스트 보기, 외부 열람 권한 및 제출용 증빙 자료를 정리했다.

## 5. 필터 기준 및 선택 이유

| 필터 | 기준 | 선택 이유 |
|---|---|---|
| AI Industry Filter | 제목과 RSS Summary에서 AI 관련 키워드 및 산업 관련 키워드가 각각 하나 이상 일치하고 Summary가 존재하며 비어 있지 않을 것 | AI 호출 전에 불필요한 후보를 제거하고 산업적 관련성을 고려하기 위해 |
| Duplicate Prevention Filter | 기존 Notion URL 집계 문자열에 현재 기사 URL이 포함되지 않을 것 | 동일 기사 재가공 및 중복 저장을 줄이기 위해 |
| 최신 기사 선정 | 중복 제거 후 발행일 내림차순 첫 번째 후보 | 실행당 AI 정상 호출을 1회로 제한하고 최신 동향을 제공하기 위해 |
| AI Response Validation Filter | 요약문 존재 및 비어 있지 않음, 허용된 산업 분류·감성 분석 값, 키워드 속성 존재, `is_relevant = true` | 불완전한 응답과 AI 산업 무관 기사 저장을 방지하기 위해 |

AI 키워드에는 AI, 인공지능, 생성형, LLM, GPT, Gemini, GPU, HBM 등이 포함되며, 산업 키워드에는 사업, 시장, 투자, 출시, 정책, 규제 등이 포함된다. 전체 정규표현식과 실제 프롬프트는 [워크플로우 설명](./워크플로우설명.md)에 수록했다.

## 6. AI 가공 및 저장

Gemini에는 선정된 기사의 제목과 RSS Summary를 전달한다. 외부 검색과 URL Context는 비활성화했다. Temperature는 0.3, 최대 출력 토큰은 2,048이며 JSON 응답 형식을 사용한다.

| AI 응답 | 내용 |
|---|---|
| summary | 핵심 사건, 발생 배경, 산업적 시사점을 한국어 3줄 이내로 요약 |
| category | 기업 동향, 시장 동향, 투자·금융, 제품·서비스, 인프라, 정책·규제, 산업 적용 중 하나 |
| keywords | 핵심 키워드 3~5개 |
| sentiment | AI 산업에 미치는 영향 기준 긍정·부정·중립 |
| is_relevant | AI 산업이 기사 핵심 주제인지 Boolean으로 판단 |

Notion에는 제목, 요약문, 원문 링크, 발행일시, 산업 분류, 핵심 키워드, 출처, 수집일시, 감성 분석을 개별 속성으로 저장한다. `is_relevant`는 저장 여부 판단에만 사용한다.

## 7. 오류 처리 정책 및 선택 이유

| 상황 | 처리 정책 | 선택 이유 |
|---|---|---|
| 주제 필터 통과 0건 | 빈 집계에서 종료 | 불필요한 AI 호출 방지 |
| 기존 DB 조회 결과 0건 | 후속 처리 허용 | 초기 운영 지원 |
| 중복 제거 후 0건 | 빈 집계에서 종료 | 중복 가공 방지 |
| 무관 기사 또는 AI 응답 검증 실패 | Notion 저장 차단 | 데이터 품질 유지 |
| Gemini RateLimitError, ConnectionError, ModuleTimeoutError | 15분 간격 최대 2회 Retry, 불완전 실행 저장 활성화 | 일시적 오류 복구 및 무한 재시도 방지 |
| Notion 저장 오류 | Skip | 해당 오류 번들을 건너뛰기 위해 |

별도 실패 알림과 그 밖의 Gemini 오류를 위한 전용 처리 경로는 구성하지 않았다. 실제 Retry 및 Skip 동작은 아직 검증하지 않았다.

## 8. 테스트 및 개선 결과

2026년 12월 10일 수동 실행 및 12월 11일 정기 실행 저장 결과를 기준으로 작성하였다.

| 검증 항목 | 결과 | 증빙 |
|---|---|---|
| 정상 JSON 응답 및 Notion 저장 | PASS | [AI 출력](./screenshots/05_ai_output.png), [저장 결과](./screenshots/03_notion_table.png) |
| 중복 URL 차단 | PASS: 12건 → 11건 | [중복 테스트](./screenshots/06_duplicate_test.png) |
| 수집 후보 0건 | PASS | [빈 후보 테스트](./screenshots/07_empty_test.png) |
| 중복 제거 후 0건 | PASS | [전체 중복 차단](./screenshots/12_duplicate_all_blocked.png) |
| 요양병원 정책 기사(개선 전) | FAIL: 무관 기사 저장 | [개선 전](./screenshots/08_relevance_before.png) |
| 동일 기사(개선 후) | PASS: false 반환 및 저장 차단 | [개선 후](./screenshots/09_relevance_after.png), [차단 결과](./screenshots/09b_relevance_block.png) |
| 유니티 게임 엔진 기사 | PASS: false 반환 및 저장 차단 | [AI 결과](./screenshots/13_relevance_unity.png) |
| 델테크놀로지스 AI 투자 기사 | PASS: 정상 저장(임시 선정 조건 활용, 이후 제거) | [저장 결과](./screenshots/10_relevance_pass.png) |
| 정기 실행 | PASS: 2026년 12월 11일 오전 9시 신규 기사 자동 저장 확인 | [스케줄](./screenshots/02_schedule.png), [정기 실행 저장 결과](./screenshots/17_scheduled_run_result.png) |
| Retry 및 Skip | 설정 완료, 실제 오류 상황 미검증 | [오류 처리](./screenshots/11b_error_handler_final.png) |

관련성 개선 전후 동일 요양병원 기사에 대한 총 토큰 사용량은 2,760 → 2,892로 약 4.8% 증가했다. 정상 경로의 Gemini 호출 횟수는 각 1회로 유지했다. 관련성 검증 결과는 시험한 3개 사례에 한정되며 전체 분류 정확도를 의미하지 않는다.

## 9. 재현 및 실행 방법

1. Make 계정에서 `workflow.json`을 Import blueprint로 가져온다.
2. Gemini API Key 및 Notion 연결을 자신의 계정으로 설정한다. 인증정보를 JSON이나 GitHub에 직접 기록하지 않는다.
3. Notion 데이터베이스를 [상세 설명의 속성 구조](./워크플로우설명.md#5-notion-저장-구조)에 맞게 만들고 조회·저장 모듈의 Data Source ID와 필드 매핑을 재설정한다.
4. Run once로 수집, 요약, 저장 및 중복 방지 동작을 확인한다.
5. Schedule settings에서 Daily, 09:00, Asia/Seoul을 확인한 뒤 저장하고 Active로 전환한다. Blueprint에는 스케줄 정보가 포함되지 않아 별도 설정이 필요하다.
6. Make 실행 기록과 Notion을 확인한다. 적합한 기사가 없으면 새로운 저장 항목이 없을 수 있다.

정상 경로의 9개 모듈이 각각 1크레딧을 소비한다고 가정하면 30일 기준 약 270크레딧이다. 실제 사용량은 실행 결과, 재시도, 요금 정책 등에 따라 달라지며 Gemini API 사용량은 별도이다.

## 10. 한계 및 향후 개선

- 단일 RSS 출처 및 최대 20건 수집으로 기사 누락 가능성이 있다.
- 기존 기사 조회 한도가 100건이며 URL 문자열 포함 비교는 완전한 URL 정규화 및 정확 일치 방식이 아니다.
- 최신 후보가 부적합할 경우 다른 적합한 후보가 있어도 저장 없이 종료한다. 제외 기사 URL을 별도로 기록하지 않아 반복 선정될 가능성도 있다.
- RSS Summary에 의존하므로 원문 전체 확인과 요약의 사실성은 보장하지 않는다. 키워드 개수와 요약 줄 수도 별도로 자동 검증하지 않는다.
- 최초 빈 DB의 완전한 저장 경로와 실제 오류 상황에서의 재시도·건너뛰기 동작은 추가 검증이 필요하다.

향후에는 기사 출처 확대, 조회 범위 개선, 부적합 후보의 재선정 방지 및 실패 기록·알림을 검토할 수 있다.

## 11. 저장소 구성

```text
.
├── README.md
├── workflow.json
├── 워크플로우설명.md
├── screenshots/
│   ├── INDEX.md
│   └── 증빙 이미지 22장
└── 코랩세션리포트.md
```

## 12. 사용 도구 및 참고 출처

- [ZDNet Korea RSS](https://feeds.feedburner.com/zdkorea)
- [Make](https://www.make.com/)
- [Google AI Studio](https://aistudio.google.com/)
- [Notion](https://www.notion.so/)

뉴스 요약은 원문을 대체하지 않으며, 상세 내용은 Notion에 저장된 원문 링크를 통해 확인할 수 있다.


### 공개용 Blueprint 안내

공개용 `workflow.json`에서는 계정 연결 ID와 연결 표시 정보, Notion Data Source ID를 제거했다. 원본은 별도 보관한다. Import 후 Notion 및 Gemini 연결을 새로 선택하고, Notion 조회·저장 대상과 속성 매핑을 다시 지정해야 한다. 기존 속성 매핑은 참고용으로 보존했으나 새 DB의 속성 ID가 다를 수 있다. 공개용 사본의 실제 Import 및 재실행은 미검증이다.
