# Quiz & Taxonomy

이 문서는 S03 사진 퀴즈의 문항·선택지 키, 여행 컨셉 분류 체계(대분류·중분류·소분류),<br/>
그리고 퀴즈 응답을 일정 생성용 취향 프로필로 변환하는 규칙(`quiz.py`, `taxonomy.py`)을 정리합니다.

> 취향 프로필은 **일정 생성 내부에서만** 쓰이며, S04(취향 분석 결과) 화면용 API는 없습니다.

## 1. 컨셉 분류 체계 (`taxonomy.py`)

컨셉 분류의 원본은 `docs/core-documents/travel-concept-quiz-class.xlsx`의 **'컨셉 분류'** 시트입니다.<br/>
`tests/test_quiz.py`의 `test_taxonomy_matches_xlsx`에서 코드와 엑셀이 일치하는지 검사합니다.

- **대분류 (4개)**: `관광`, `미식`, `휴식`, `체험`
- **소분류 (28개)**: 각 퀴즈 선택지가 대응하는 단위이며, 장소 후보 데이터의 `concepts`도 같은 소분류 이름을 씁니다.

| 대분류 | 중분류 | 소분류 |
| --- | --- | --- |
| **관광** | 유명 랜드마크 | 대표 명소 |
|  | 역사·문화 유적 | 유적지, 전시 |
|  | 자연 경관 | 계절 경관, 트레킹·등산 |
|  | 숨은 명소 | 섬, 촬영지 탐방 |
| **미식** | 현지 로컬 맛집 | 로컬 음식 |
|  | 유명 맛집·핫플레이스 | 파인다이닝, 술 여행 |
|  | 카페·디저트 | 카페 투어 |
|  | 길거리 음식·시장 | 시장 먹거리 |
| **휴식** | 자연 속 힐링 | 캠핑, 명상·리트릿 |
|  | 호텔·리조트 | 호캉스, 독채·풀빌라 |
|  | 온천·스파 | 온천·스파 |
|  | 해변·휴양지 | 해변 |
| **체험** | 쇼핑·시장 구경 | 쇼핑 유형 |
|  | 현지 문화 체험 | 공연 관람, 지역 축제, 만들기, 농촌·생활 |
|  | 액티비티·레저 | 물놀이, 익스트림, 라이딩, 놀이시설 |
|  | 골목·거리 산책 | 로컬 산책 |

## 2. 퀴즈 문항 및 선택지 기준표 (`quizVersion: "v1.0"`)

문항·선택지 키는 [Backend Wiki API-Spec](https://github.com/jungminmobile/travelMakerBE/wiki/API-Spec)의 <b>퀴즈 문항 및 선택지 기준표 (quiz_version v1.0)</b>와 동일합니다.<br/>
`tests/test_quiz.py`의 `test_quiz_keys_match_be_spec`가 키 일치 여부를 검사합니다. 문항 순서는 화면 노출 순서입니다.

| 문항 키 | 선택지 키 | 선택지 라벨 | 대응 소분류 |
| --- | --- | --- | --- |
| `Q_DESTINATION` | `MOUNTAIN` | 산 | 트레킹·등산 |
|  | `CAMPING` | 캠핑 | 캠핑 |
|  | `SEA` | 바다 | 해변 |
|  | `CITY` | 도심 | 로컬 산책 |
| `Q_PLACE` | `LANDMARK` | 랜드마크 | 대표 명소 |
|  | `HISTORIC_SITE` | 유적지 | 유적지 |
|  | `SCENIC_VIEW` | 풍경명소 | 계절 경관 |
|  | `ISLAND` | 섬 | 섬 |
| `Q_TIME` | `EXHIBITION` | 전시관람 | 전시 |
|  | `TREKKING` | 트레킹·등산 | 트레킹·등산 |
|  | `SCENIC_TRAIN` | 풍경열차탐방 | 계절 경관 |
|  | `NIGHT_VIEW` | 야경 | 대표 명소 |
| `Q_FOOD` | `LOCAL_FOOD` | 로컬음식 | 로컬 음식 |
|  | `FINE_DINING` | 파인다이닝 | 파인다이닝 |
|  | `CAFE_TOUR` | 카페 투어 | 카페 투어 |
|  | `MARKET_FOOD` | 시장먹거리 | 시장 먹거리 |
| `Q_EVENING` | `LOCAL_PUB` | 전통주점 | 술 여행 |
|  | `WINE_BAR` | 와인바 | 술 여행 |
|  | `LOCAL_RESTAURANT` | 로컬식당 | 로컬 음식 |
|  | `NIGHT_MARKET` | 야시장 | 시장 먹거리 |
| `Q_ACCOMMODATION` | `CAMPGROUND` | 캠핑장 | *(숙소 선호, 컨셉 아님)* |
|  | `HOTEL_RESORT` | 호텔·리조트 | *(숙소 선호, 컨셉 아님)* |
|  | `GUESTHOUSE` | 게스트하우스 | *(숙소 선호, 컨셉 아님)* |
|  | `CAPSULE_HOTEL` | 캡슐호텔 | *(숙소 선호, 컨셉 아님)* |
| `Q_EXPERIENCE` | `LOCAL_FESTIVAL` | 지역 축제 | 지역 축제 |
|  | `CRAFT_MAKING` | 공예만들기 | 만들기 |
|  | `EXTREME_SPORTS` | 익스트림스포츠 | 익스트림 |
|  | `RURAL_EXPERIENCE` | 농촌체험 | 농촌·생활 |
| `Q_FREE_TIME` | `SHOPPING` | 쇼핑 | 쇼핑 유형 |
|  | `PERFORMANCE` | 공연 관람 | 공연 관람 |
|  | `WATER_PLAY` | 물놀이 | 물놀이 |
|  | `ALLEY_WALK` | 골목 산책 | 로컬 산책 |
| `Q_RELAXATION` | `MEDITATION_YOGA` | 명상·요가 | 명상·리트릿 |
|  | `HOT_SPRING_SPA` | 온천·스파 | 온천·스파 |
|  | `ANIMAL_INTERACTION` | 동물 교감 | 놀이시설 |
|  | `THEME_PARK` | 테마파크 | 놀이시설 |

> `Q_ACCOMMODATION`(숙소) 문항은 컨셉 점수에 넣지 않고 숙소 선호(`lodging`)로 따로 모읍니다.

## 3. 취향 프로필 변환 규칙 (`build_profile`)

```mermaid
graph LR
  input["quizSelections<br/>{문항 키: [선택지 키, ...]}"]
  validate["1. 문항·선택지 키 검증"]
  count["2. 선택지 → 소분류 카운트<br/>(숙소 문항은 lodging으로 분리)"]
  ratio["3. 대분류별 비율 계산"]
  profile["취향 프로필<br/>categories / concepts / lodging"]

  input --> validate
  validate --> count
  count --> ratio
  ratio --> profile
```

### 3.1 검증 규칙

- 모르는 **문항 키**는 선택지가 비어 있어도 `ValueError`를 발생시킵니다. API에서는 `422`로 응답합니다.
- 모르는 **선택지 키**는 `ValueError`를 발생시킵니다.
- 같은 문항에서 같은 선택지가 중복되면 한 번만 셉니다.
- 퀴즈를 하지 않은 참여자는 `{}`로 보낼 수 있으며, 이 경우 모든 대분류 비율이 `0.0`입니다.

### 3.2 프로필 구조

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `categories` | `{대분류: float}` | 대분류별 선택 비율 (4개 합계 1.0, 선택이 없으면 모두 0.0) |
| `concepts` | `list` | 고른 소분류 목록. 많이 고른 순으로 정렬되며 각 항목은 `name`, `category`, `group`, `count`를 가집니다. |
| `lodging` | `list[str]` | 숙소 선호 라벨 목록 (예: `["호텔·리조트"]`) |

### 3.3 변환 예시

`examples/tokyo_request.json`의 참여자 `me`(진수) 응답은 다음 프로필로 변환됩니다.

```json
{
  "categories": {"관광": 0.25, "미식": 0.25, "휴식": 0.125, "체험": 0.375},
  "concepts": [
    {"name": "로컬 산책", "category": "체험", "group": "골목·거리 산책", "count": 2},
    {"name": "유적지", "category": "관광", "group": "역사·문화 유적", "count": 1},
    {"name": "전시", "category": "관광", "group": "역사·문화 유적", "count": 1},
    {"name": "카페 투어", "category": "미식", "group": "카페·디저트", "count": 1},
    {"name": "술 여행", "category": "미식", "group": "유명 맛집·핫플레이스", "count": 1},
    {"name": "만들기", "category": "체험", "group": "현지 문화 체험", "count": 1},
    {"name": "온천·스파", "category": "휴식", "group": "온천·스파", "count": 1}
  ],
  "lodging": ["호텔·리조트"]
}
```

- `CITY`(도심)와 `ALLEY_WALK`(골목 산책)가 모두 `로컬 산책`에 대응해 `count`가 2입니다.
- 숙소 문항을 뺀 8개 선택 중 체험이 3개(로컬 산책 2, 만들기 1)라 `체험` 비율이 `0.375`입니다.

## 4. 향후 계획

- 취향 벡터화 및 VectorDB(pgvector / Pinecone) 저장은 MVP 이후 BE와 협업해 진행할 예정입니다.
- 퀴즈 문항이 바뀌면 `quizVersion`을 올리고, BE 기준표·`quiz.py`·테스트를 함께 갱신합니다.

## 5. 참고 문서

- [[동행자 취향 비교|Preference-Comparison]]
- [[AI API 명세서|API-Spec]]
- [Backend Wiki API-Spec — 퀴즈 문항 및 선택지 기준표](https://github.com/jungminmobile/travelMakerBE/wiki/API-Spec)
