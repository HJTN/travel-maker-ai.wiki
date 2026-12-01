# Preference Comparison

이 문서는 동행자들의 취향 프로필을 비교해 취향 일치도, 공통 컨셉, 차이 컨셉의 일정 방식(번갈아·분리), 대분류별 선호 차이를 계산하는 규칙(`compare.py`)을 정리합니다.

> 호출 시점: S08에서 동행자 전원이 퀴즈를 마친 뒤, 일정 생성 직전 단계입니다. 참여자가 1명이면 비교를 생략합니다.

## 1. 처리 흐름

```mermaid
graph TB
  profiles["참여자별 취향 프로필 (build_profile 결과)"]
  union["1. 모든 참여자가 고른 소분류 합집합"]
  common["공통 컨셉 (전원이 고름) → common"]
  different["차이 컨셉 (일부만 고름)"]
  alternate["번갈아 → alternate"]
  separate["분리 → separate"]
  gaps["2. 대분류별 선호 차이 (category_gaps)"]
  rate["3. 취향 일치도 (match_rate)"]

  profiles --> union
  union --> common
  union --> different
  different -->|"안 고른 사람도 같은 중분류는 고름"| alternate
  different -->|"안 고른 사람 중 그 중분류 자체를 안 고른 사람이 있음"| separate
  profiles --> gaps
  profiles --> rate
```

## 2. 계산 규칙

### 2.1 취향 일치도 (`match_rate`)

- 참여자별로 고른 **소분류 집합**의 쌍별 Jaccard 유사도(`교집합 / 합집합`)를 구한 뒤 평균을 냅니다.
- 범위는 `0.0 ~ 1.0`이며, 클수록 취향이 비슷합니다.

### 2.2 공통 컨셉 (`common`)

- **모든 참여자가 고른** 소분류입니다.
- 일정 생성 시 `common`(함께하는 일정) 후보가 됩니다.

### 2.3 차이 컨셉 (`different`)과 일정 방식 판정

일부 참여자만 고른 소분류는 **중분류 기준**으로 일정 방식(`mode`)을 판정합니다.

| `mode` | 판정 조건 | 일정에서의 의미 |
| --- | --- | --- |
| `alternate` (번갈아) | 그 소분류를 안 고른 사람도 **모두 같은 중분류의 다른 소분류**를 골랐습니다. | 중분류 취향은 같으므로 시간대별로 서로의 장소를 섞어 다 같이 방문합니다. |
| `separate` (분리) | 안 고른 사람 중 **그 중분류 자체를 고르지 않은** 사람이 있습니다. | 같은 시간대에 그룹별로 각자 다른 장소를 방문합니다. |

> 예: A가 `만들기`, B가 `지역 축제`를 골랐다면 둘 다 중분류 `현지 문화 체험`에 속하므로 두 컨셉 모두 `alternate`입니다.

### 2.4 대분류별 선호 차이 (`category_gaps`)

- 대분류(관광·미식·휴식·체험)별로 참여자 간 비율의 `최댓값 - 최솟값`을 계산합니다.
- 차이가 큰 순으로 정렬하며, 차이가 클수록 **의견 충돌 가능성이 큰 영역**입니다.

### 2.5 정렬 규칙

- `common`, `different`는 전체 참여자의 선택 횟수 합이 많은 순, 같으면 소분류 이름 순으로 정렬합니다.

## 3. 비교 예시

| 참여자 | 퀴즈 응답 | 소분류 |
| --- | --- | --- |
| A | `CAFE_TOUR`, `CRAFT_MAKING`, `HISTORIC_SITE` | 카페 투어, 만들기, 유적지 |
| B | `CAFE_TOUR`, `LOCAL_FESTIVAL`, `HOT_SPRING_SPA` | 카페 투어, 지역 축제, 온천·스파 |

```json
{
  "match_rate": 0.2,
  "common": [
    {"name": "카페 투어", "category": "미식", "group": "카페·디저트", "liked_by": ["A", "B"]}
  ],
  "different": [
    {"name": "만들기", "category": "체험", "group": "현지 문화 체험", "liked_by": ["A"], "mode": "alternate"},
    {"name": "온천·스파", "category": "휴식", "group": "온천·스파", "liked_by": ["B"], "mode": "separate"},
    {"name": "유적지", "category": "관광", "group": "역사·문화 유적", "liked_by": ["A"], "mode": "separate"},
    {"name": "지역 축제", "category": "체험", "group": "현지 문화 체험", "liked_by": ["B"], "mode": "alternate"}
  ],
  "category_gaps": [
    {"category": "관광", "scores": {"A": 0.333, "B": 0.0}, "gap": 0.333},
    {"category": "휴식", "scores": {"A": 0.0, "B": 0.333}, "gap": 0.333},
    {"category": "미식", "scores": {"A": 0.333, "B": 0.333}, "gap": 0.0},
    {"category": "체험", "scores": {"A": 0.333, "B": 0.333}, "gap": 0.0}
  ]
}
```

*(가독성을 위해 소수점은 셋째 자리에서 줄였습니다.)*

- 합집합 5개 중 공통 1개라 `match_rate`는 `1 / 5 = 0.2`입니다.
- `만들기`와 `지역 축제`는 같은 중분류(`현지 문화 체험`)라 `alternate`, 나머지는 `separate`입니다.
- 관광(A만)과 휴식(B만)이 갈등 가능성이 큰 영역으로 앞에 정렬됩니다.

## 4. 일정 생성과의 연결

비교 결과는 프롬프트의 `comparison` 필드로 LLM에 전달되며, LLM은 이 결과를 근거로 각 일정 항목의 `mode`를 정합니다.<br/>
자세한 규칙은 [[LangChain 일정 생성|Itinerary-Generation]]을 참고하세요.

## 5. 참고 문서

- [[취향 퀴즈 및 컨셉 분류|Quiz-Taxonomy]]
- [[LangChain 일정 생성|Itinerary-Generation]]
