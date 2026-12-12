# 최종 보고서 — HAN-YOIL AI 캐릭터 조사 (PHASE 10)
작성: 2026-12-12. 작업은 코드 없이 조사와 문서 작성만 했다.

## 1. 산출물
| 폴더/파일 | 내용 |
|---|---|
| README.md, sources/ | 작품 개요, 출처 색인(source-index), 신뢰도 기준과 충돌표(source-reliability), 작업 로그(research-log) |
| events/episode-index.md | 1~71화+후기 제목과 알려진 사건 |
| characters/protagonist | 김상현=한요일 통합 분석(프로필, 심리, 두 모습 대비, 상세 시간선) |
| characters/main | 한유연, 이루하, 박소애, 오민지, 이원진, 사토 이즈미, 배효정, 차공원, 정수련 (9명) |
| characters/supporting | 연습생 12명, 직원·트레이너 묶음, 파랑 임직원 묶음, 대표·디렉터·프로듀서, BLUE PLANET, 유희나, 키키, 은서영 |
| characters/minor | 가족, 학교, NEXT 9, 71화 신규 연습생 등 묶음 |
| characters/master-character-list.md | PHASE 2 목록(초안) |
| relationships/relationship-database.json | 41개 관계(쌍방/일방, 시간별 변화, 정체 인지 여부) |
| world/ | 세계관·설정, 월말 평가, 떡밥(해결/미해결), 시간선(연재 vs 작중) |
| dialogue/, psychology/ | 말투 규칙(추상화), 감정 반응 모델 |
| ai-preparation/ | Haiku용 캐릭터 카드(알고 있는 것/모르는 것 구분), 테스트 대화 10종과 채점표 |
| verification-report.md | 검증 결과와 한계 |

## 2. 구현한 것
- 모든 사실에 출처(나무위키 문서와 열람 시점)와 등급(COMMUNITY/INFERENCE/UNKNOWN)을 붙이고 추정은 분리.
- 한요일/김상현을 한 사람의 두 모습으로 분석하고, 대화 AI가 '정체를 아는 사람과 모르는 사람'을 구분하도록 카드에 규칙화.
- 모르는 설정을 지어내지 않도록 '미해결 떡밥'을 별도 파일로 정리.

## 3. 테스트(검증) 결과
- 파일 44개, 깨진 링크 0, JSON 유효, 관계 DB의 모든 인물과 source_file이 실제 파일과 일치.
- 규완·영웅·유연 친족 관계는 두 문서(W05, W09)에서 일치(CORROBORATED).
- AI 재현 테스트: Haiku 서브에이전트로 10개를 1회 실행(ai-preparation/test-results.md). 1차 통과 6/부분 1/실패 3 → 카드 수정 후 재테스트 통과 9(경미한 감점 2건)/부분 1/실패 0. 비블라인드·1회 실행이라 통계적 입증은 아님.

## 4. 남은 문제
1. 근거가 대부분 나무위키 한 곳이다(원작 대조 없음).
2. 46~71화의 상현·요일 시점은 위키가 비어 있거나 유료분이라 일부 공백.
3. 재조사 필요: 차공원·배효정·정수련 작중 행적, 한요일/인간관계 후반, 키키 정체 단락, 71화 신규 연습생 이름.
4. master-character-list의 supporting/minor 표가 초안 상태.
5. 말투 규칙은 서술 기반 추론이며 실제 대사 톤과 일치하는지 검증하지 못함.
6. 2부는 미연재라 포함하지 않았다.

## 5. 권장 다음 단계
1. 작품 밖 용어('2부' 등) 금지 규칙과 인물별 예시 문형을 카드에 추가하고 블라인드 채점으로 재검증.
2. 재조사 목록 해소.
3. 가능하면 영문판(WEBTOON EN)으로 사실 교차 검증.
