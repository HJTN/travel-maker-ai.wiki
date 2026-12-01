# API 명세

이 문서는 AI 서버(`travel_ai/api.py`)가 BE에 제공하는 HTTP API의 요청/응답 포맷, 검증 규칙, 에러 코드 및 타임아웃 기준을 정리합니다.

## 1. 공통 규약 (API Overview)

### 1.1 기본 정보

- **Base URL**: Cloud Run 서비스 URL (BE에 별도 전달)
- **Content-Type**: `application/json`
- **인증 방식**: Google ID Token (`Authorization: Bearer <id_token>`, audience = 서비스 URL)
  - Cloud Run 비공개 서비스로 배포되며, `roles/run.invoker` 권한을 받은 BE 서비스 계정만 호출할 수 있습니다.
  - 토큰 없이 호출하면 `403`을 반환합니다.
- **상태 저장**: 없음 (Stateless). 일정 저장은 BE가 담당합니다.
- **API 문서 (로컬)**: `http://localhost:8000/docs` (FastAPI Swagger UI)

### 1.2 키 네이밍 규칙

- 요청·응답 JSON 키는 BE `AiItineraryRequest`·`AiItineraryResponse`와 같은 **camelCase**입니다.
  - `startDate`, `quizSelections`, `endTime`, `pickedBy`, `participantIds` 등
- 요청에 **snake_case 키나 모르는 키**가 있으면 `422`를 반환합니다.
  - 오타가 조용히 기본값으로 처리되는 것을 막기 위해서입니다.
- 응답에서 값이 `null`인 필드는 생략됩니다.
  - `response_model_exclude_none=True`

### 1.3 표준 HTTP 상태 코드

| HTTP 상태 코드 | 내용 | 비고 |
| :---: | :--- | :--- |
| `200 OK` | 일정 생성 성공 | - |
| `400 Bad Request` | 지원하지 않는 도시 | `UNSUPPORTED_CITY` |
| `403 Forbidden` | ID 토큰 없음 또는 호출 권한 없음 | Cloud Run 단에서 차단 |
| `422 Unprocessable Entity` | 요청 형식 오류 | FastAPI 기본 포맷 |
| `500 Internal Server Error` | API 키 등 설정 문제 | `LLM_ERROR` |
| `502 Bad Gateway` | AI가 3번 시도해도 규칙에 맞는 일정을 못 만듦 | `GENERATION_FAILED` |
| `503 Service Unavailable` | Gemini 과부하·한도 초과·타임아웃 | `LLM_UNAVAILABLE` |

### 1.4 에러 응답 포맷 (`ErrorResponse`)

`422`를 제외한 에러는 아래 포맷으로 응답합니다.

```json
{
  "code": "GENERATION_FAILED",
  "message": "일정을 만들지 못했습니다: ...",
  "retryable": true
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `code` | `string` | `UNSUPPORTED_CITY`, `GENERATION_FAILED`, `LLM_UNAVAILABLE`, `LLM_ERROR` 중 하나 |
| `message` | `string` | 사용자 및 디버깅용 에러 설명 (한국어) |
| `retryable` | `boolean` | `true`면 같은 요청으로 다시 시도해 볼 만합니다 (S09 재시도 버튼) |

---

## 2. API 엔드포인트 목록 요약

| 도메인 | HTTP Method | Endpoint | 설명 | 상태 |
| --- | --- | --- | --- | --- |
| **상태 확인** | `GET` | `/health` | 서버 기동 확인 | 구현 완료 (`main`) |
| **AI 일정 생성** | `POST` | `/itineraries` | 동행자 전원의 퀴즈 응답 + S05 조건 → 일정 (S10) | 구현 완료 (`main`) |

---

## 3. 상세 API 명세

### 3.1 상태 확인

#### `GET /health`

- **설명**: 서버가 정상 기동했는지 확인합니다.
- **Response (`200 OK`)**:

```json
{"status": "ok"}
```

### 3.2 AI 일정 생성

#### `POST /itineraries`

- **설명**: 동행자 전원의 퀴즈 응답과 S05 여행 조건을 받아 공통·분리·번갈아 일정을 생성합니다. 호출 시점은 S08 전원 퀴즈 완료, S09 재시도, S10 재생성입니다.
- **Request Body** (`examples/tokyo_request.json`):

```json
{
  "city": "도쿄",
  "startDate": "2026-11-03",
  "endDate": "2026-11-05",
  "participants": [
    {"id": "me", "name": "진수", "quizSelections": {
        "Q_DESTINATION": ["CITY"],
        "Q_PLACE": ["HISTORIC_SITE"],
        "Q_TIME": ["EXHIBITION"],
        "Q_FOOD": ["CAFE_TOUR"],
        "Q_EVENING": ["WINE_BAR"],
        "Q_ACCOMMODATION": ["HOTEL_RESORT"],
        "Q_EXPERIENCE": ["CRAFT_MAKING"],
        "Q_FREE_TIME": ["ALLEY_WALK"],
        "Q_RELAXATION": ["HOT_SPRING_SPA"]
      }},
    {"id": "friend", "name": "민지", "quizSelections": {
        "Q_DESTINATION": ["SEA"],
        "Q_PLACE": ["LANDMARK"],
        "Q_TIME": ["NIGHT_VIEW"],
        "Q_FOOD": ["MARKET_FOOD"],
        "Q_EVENING": ["NIGHT_MARKET"],
        "Q_ACCOMMODATION": ["GUESTHOUSE"],
        "Q_EXPERIENCE": ["LOCAL_FESTIVAL"],
        "Q_FREE_TIME": ["SHOPPING"],
        "Q_RELAXATION": ["THEME_PARK"]
      }}
  ],
  "conditions": {"companion": "친구", "transport": "대중교통", "budget": "50만원-100만원", "tempo": "적당히"}
}
```

##### Request 필드

| 필드 | 타입 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| `destination` | `string` | N | `"일본"` | 여행 국가 |
| `city` | `string` | Y | - | 여행 도시. 현재 `"도쿄"`만 지원 |
| `startDate` | `date` | Y | - | 여행 시작일 (`YYYY-MM-DD`) |
| `endDate` | `date` | Y | - | 여행 종료일. `startDate` 이후여야 합니다 |
| `participants` | `array` | Y | - | 참여자 목록 (1명 이상, `id` 중복 불가) |
| `participants[].id` | `string` | Y | - | 참여자 식별자 |
| `participants[].name` | `string` | Y | - | 참여자 이름 (추천 이유 문장에 사용) |
| `participants[].quizVersion` | `string` | N | `"v1.0"` | `"v1.0"`만 허용 (다른 값은 `422`) |
| `participants[].quizSelections` | `object` | Y | - | `{문항 키: [선택지 키, ...]}`. 퀴즈를 안 한 참여자는 `{}` 가능 |
| `conditions.companion` | `enum` | Y | - | `혼자`, `연인`, `가족`, `친구`, `동료` |
| `conditions.transport` | `enum` | Y | - | `대중교통`, `도보`, `기차`, `비행기`, `렌트카` |
| `conditions.budget` | `enum` | Y | - | `50만원 이하`, `50만원-100만원`, `100만원-200만원`, `200만원-300만원`, `300만원 이상` |
| `conditions.tempo` | `enum` | Y | - | `여유`, `조금 여유`, `적당히`, `조금 바쁨`, `바쁨` |
| `options.maxSeparateBlocksPerDay` | `int` | N | `1` | 하루에 둘 수 있는 분리 일정 수 (0 이상) |
| `specialRequests` | `string` | N | `null` | 추가 요청사항 (최대 1000자). 공백만 보내면 요청 없음으로 처리 |

> - `conditions`의 선택지 문자열은 FE S05 화면의 버튼 라벨과 같습니다.
> - `quizSelections`의 문항·선택지 키는 [[취향 퀴즈 및 컨셉 분류|Quiz-Taxonomy]]의 기준표를 따르며, 모르는 키는 `422`입니다.

- **Response (`200 OK`)** *(구조 설명용 예시이며, 실제 일정은 LLM이 생성합니다)*:

```json
{
  "destination": "일본",
  "city": "도쿄",
  "days": [
    {
      "day": 1,
      "date": "2026-11-03",
      "title": "아사쿠사·우에노에서 취향 번갈아 즐기기",
      "schedule": [
        {
          "time": "10:00",
          "endTime": "11:30",
          "title": "구라마에 카페 골목",
          "mode": "alternate",
          "place": {"id": "kuramae", "name": "구라마에", "lat": 35.7035, "lng": 139.7905, "concept": "카페 투어"},
          "description": "공방과 로스터리 카페가 모인 조용한 동네입니다.",
          "reason": "진수의 카페 투어 취향을 반영했습니다.",
          "pickedBy": ["me"]
        },
        {
          "time": "13:00",
          "endTime": "15:00",
          "title": "각자 취향대로 오후 보내기",
          "mode": "separate",
          "separate": [
            {
              "participantIds": ["me"],
              "title": "도쿄 국립박물관 관람",
              "place": {"id": "tokyo-national-museum", "name": "도쿄 국립박물관", "lat": 35.7188, "lng": 139.7765, "concept": "전시"},
              "description": "일본 최대 규모의 박물관입니다.",
              "reason": "진수의 전시 관람 취향을 반영했습니다."
            },
            {
              "participantIds": ["friend"],
              "title": "아메요코 시장 먹거리 탐방",
              "place": {"id": "ameyoko", "name": "아메요코 시장", "lat": 35.71, "lng": 139.7745, "concept": "시장 먹거리"},
              "description": "길거리 음식과 잡화점이 늘어선 시장입니다.",
              "reason": "민지의 시장 먹거리 취향을 반영했습니다."
            }
          ]
        }
      ]
    }
  ]
}
```

##### Response 필드

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `destination`, `city` | `string` | 요청의 여행 국가·도시 |
| `days[]` | `array` | 일차별 일정 (여행 기간의 날짜와 순서대로 일치) |
| `days[].day` | `int` | 일차 (1부터) |
| `days[].date` | `date` | 날짜 |
| `days[].title` | `string` | 일차 제목 |
| `days[].schedule[]` | `array` | 시간 오름차순 일정 항목 |
| `schedule[].time`, `schedule[].endTime` | `string` | 시작·종료 시각 (`HH:MM`, 24시간제) |
| `schedule[].title` | `string` | 항목 제목 |
| `schedule[].mode` | `enum` | `common`(공통), `alternate`(번갈아), `separate`(분리) |
| `schedule[].place` | `Place` | `common`·`alternate`일 때 다 함께 가는 장소 |
| `schedule[].description` | `string` | 장소 소개 (`common`·`alternate`) |
| `schedule[].reason` | `string` | 추천 이유 (`common`·`alternate`) |
| `schedule[].pickedBy` | `string[]` | `alternate`일 때 이 장소를 고른(취향의 주인인) 참여자 id |
| `schedule[].separate[]` | `array` | `separate`일 때 그룹별 일정 (2개 이상, 모든 참여자가 정확히 한 그룹에 속함) |
| `separate[].participantIds` | `string[]` | 그룹 참여자 id |
| `separate[].title`, `separate[].place`, `separate[].description`, `separate[].reason` | - | 그룹이 가는 곳과 추천 이유 |
| `Place.id` | `string` | 장소 후보 데이터의 id |
| `Place.name`, `Place.lat`, `Place.lng` | - | 장소 이름·좌표 (후보 데이터 값으로 덮어씀) |
| `Place.concept` | `string` | 이 장소를 고른 근거가 된 컨셉 소분류 |

##### Error Response

| 상태 | `code` | `retryable` | 의미 → 화면 |
| --- | --- | --- | --- |
| `200` | - | - | 일정 생성 성공 → S10 |
| `400` | `UNSUPPORTED_CITY` | `false` | 장소 데이터가 없는 도시 (현재 도쿄만) |
| `422` | - | `false` | 요청 형식 오류 (FastAPI 기본 포맷) |
| `502` | `GENERATION_FAILED` | `true` | AI가 3번 시도해도 규칙에 맞는 일정을 못 만듦 → S09 재시도 |
| `503` | `LLM_UNAVAILABLE` | `true` | Gemini 과부하·한도 초과·서버 상한(170초) 초과 → S09 재시도 |
| `500` | `LLM_ERROR` | `false` | API 키 등 설정 문제 |

---

## 4. 응답 시간 및 타임아웃

| 구분 | 값 | 비고 |
| --- | --- | --- |
| **측정 응답 시간** | 약 29초 | 2026-11-30, Cloud Run 배포본, 도쿄 3일·2명, 1회 측정 |
| **LLM 호출 1회 상한** | 60초 | `ChatGoogleGenerativeAI(timeout=60)` |
| **규칙 위반 재시도** | 최대 3회 | [[LangChain 일정 생성|Itinerary-Generation]] 참고 |
| **서버 전체 상한** | 170초 | 초과 시 `503 LLM_UNAVAILABLE` |
| **BE 권장 타임아웃** | 180초 | 서버 상한보다 크게 잡아야 BE가 S09용 에러 응답을 받을 수 있습니다 |
| **Cloud Run 요청 타임아웃** | 300초 | [[Cloud Run 배포|Deployment]] 참고 |

> 재시도가 겹치면 60초 이상 걸릴 수 있으므로 BE의 AI 서버 읽기 타임아웃은 **180초**를 유지해 주세요.

## 5. 참고 문서

- [[시스템 아키텍처|Architecture]]
- [[LangChain 일정 생성|Itinerary-Generation]]
- [Backend Wiki API-Spec — AI 일정 생성 비동기 작업](https://github.com/jungminmobile/travelMakerBE/wiki/API-Spec)
