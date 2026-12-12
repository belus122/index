# HAN-YOIL AI — Character Research Database

《오늘의 한요일은 여자다》(송극장, 네이버웹툰) 등장인물·세계관 연구 자료. 최종 목적은 Claude Haiku 5.5 기반 캐릭터 AI가 원작 세계와 인물관계를 이해하고 한요일의 관점에서 대화하도록 하는 것이다.

## 작품 기본 정보 (PHASE 1 기준)

| 항목 | 값 | 신뢰도 |
|---|---|---|
| 제목 | 오늘의 한요일은 여자다 (영문 공식: Who's That Girl?) | VERIFIED (S02, S03) |
| 작가 | 송극장 (글·그림) | CORROBORATED |
| 플랫폼 | 네이버웹툰 (titleId 837504), 네이버 시리즈 | CORROBORATED |
| 장르 | TS(성전환)·연예계/아이돌 드라마, 코미디, 로맨스 요소 | CORROBORATED |
| 연재 시작 | 2025-03-26 | COMMUNITY |
| 연재 요일 | 목요일 (한국판) / 화요일 (영문판) | COMMUNITY / VERIFIED |
| 현재 상태 (2026-12-12) | 1부 71화 완결 후 휴재, 2부 2027-02 예정 | 1부 71화 = CORROBORATED, 2부 시기 = COMMUNITY |

## 폴더 구조

```
research/
├── README.md                  ← 이 파일
├── sources/                   ← 출처 목록, 신뢰도 정책, 작업 로그
├── world/                     ← 세계관·시간선·장소·용어·조직 (PHASE 6)
├── characters/                ← 인물 문서 (PHASE 2~4)
│   ├── master-character-list.md
│   ├── protagonist/  (hanyoil.md, kimsanghyeon.md)
│   ├── main/ supporting/ minor/
├── relationships/             ← 관계망 (PHASE 5)
├── psychology/                ← 성격·감정·행동·성장 (PHASE 7)
├── dialogue/                  ← 말투·보이스 가이드·테스트 대화 (PHASE 7~8)
├── events/                    ← 주요 사건·회차 색인 (PHASE 6)
└── ai-preparation/            ← AI 설계 문서 (PHASE 8~10)
```

## 데이터 원칙
1. 모든 주장에 `source_url / source_name / source_type / episode / evidence / confidence / verification_status`를 붙인다 → [sources/source-reliability.md](sources/source-reliability.md)
2. `INFERENCE`(해석)를 `VERIFIED`(사실)처럼 기록하지 않는다.
3. 충돌 자료는 양쪽 모두 보존하고 `CONFLICT`로 표시한다.
4. 원작 대사·장면을 대량 복제하지 않는다. 말투는 패턴으로 추상화한다.
5. 접근하지 못한 자료를 읽었다고 기록하지 않는다. 접근 상태는 [sources/source-index.md](sources/source-index.md)에 명시한다.

## 진행 상황
[sources/research-log.md](sources/research-log.md) 참고.
