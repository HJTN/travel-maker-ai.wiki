# Itinerary Generation

이 문서는 LangChain + Gemini 기반 일정 생성 플로우(`generator.py`)의 프롬프트 구성, 공통·분리·번갈아 일정 규칙, 장소 후보 데이터(`places.py`), 출력 검증 및 재시도 방식을 정리합니다.

## 1. 생성 흐름

```mermaid
graph TB
  req["1. ItineraryRequest"]
  context["2. 컨텍스트 구성 (취향 프로필·비교 결과·장소 후보)"]
  messages["3. SystemMessage (규칙·JSON Schema) + HumanMessage (여행 정보)"]
  llm["4. Gemini 호출 (LangChain ainvoke)"]
  parse["5. JSON 파싱 & Pydantic 검증"]
  rules["6. 규칙 검사 & 장소 이름·좌표 덮어쓰기"]
  ok["ItineraryResponse 반환"]
  retry["오류 내용을 대화에 추가해 재요청"]
  fail["ItineraryGenerationError → 502 GENERATION_FAILED"]

  req --> context
  context --> messages
  messages --> llm
  llm --> parse
  parse --> rules
  rules -->|"통과"| ok
  parse -->|"실패"| retry
  rules -->|"위반"| retry
  retry -->|"최대 3회"| llm
  retry -->|"3회 모두 실패"| fail
```

## 2. 장소 후보 데이터 (`places.py`, `data/`)

LLM이 존재하지 않는 장소를 지어내지 않도록, **후보 목록 안에서 장소 `id`로만** 고르게 합니다.

| 항목 | 내용 |
| --- | --- |
| **지원 도시** | `도쿄` (`tokyo_places.json`, 63곳). 다른 도시는 `400 UNSUPPORTED_CITY` |
| **수집 단위** | 가게 단위가 아니라 명소·거리·지역 단위 |
| **권역(area)** | 아사쿠사·우에노, 도쿄역·긴자, 시부야·하라주쿠, 신주쿠, 오다이바·베이, 롯폰기·미나토, 서부, 근교 |
| **좌표** | 수작업 입력값이라 대략적이며, 이후 지도 API로 검증·보강이 필요합니다. |

```json
{
  "id": "sensoji",
  "name": "센소지",
  "area": "아사쿠사·우에노",
  "lat": 35.7148,
  "lng": 139.7967,
  "concepts": ["유적지", "대표 명소"],
  "durationMin": 90
}
```

- `concepts`는 [[취향 퀴즈 및 컨셉 분류|Quiz-Taxonomy]]의 소분류 이름을 씁니다.
- 새 도시를 추가하려면 `travel_ai/data/<city>_places.json`을 만들고 `places.py`의 `CITY_FILES`에 등록합니다.

## 3. 프롬프트 구성

### 3.1 SystemMessage (규칙)

| 규칙 | 내용 |
| --- | --- |
| **역할** | 동행자들의 서로 다른 취향을 조율하는 일본 여행 플래너.<br/>한 사람에게 치우치지 않고, 인기순이 아닌 **모두의 예상 만족도** 기준으로 고릅니다. |
| **장소 선택** | 후보 목록의 `id`로만 고르고, 같은 장소를 여러 번 넣지 않습니다. |
| **취향 일치** | 그 장소에 가는 사람 전원이 고른 컨셉이 장소의 `concepts`에 있어야 합니다. |
| **하루 일정 수** | 여행 템포(`tempo`)에 따라 정합니다 (아래 3.3 표). |
| **시간** | `"HH:MM"` 24시간제, 겹치지 않게 오름차순 |
| **동선** | 이동 수단(`transport`)을 고려해 가까운 권역(`area`)끼리 묶고, 근교 장소는 하루를 통째로 쓸 때만 넣습니다. |
| **예산** | 예산(`budget`)에 맞게 고릅니다. |
| **추천 이유** | `reason`에 누구의 어떤 취향 때문에 골랐는지 참여자 이름으로 한 문장, `description`은 장소 소개 한두 문장 |
| **추가 요청** | `special_requests`가 있으면 위 규칙을 지키는 범위에서 반영합니다. |
| **출력 형식** | `ItineraryResponse`의 JSON Schema를 따르는 JSON 객체 하나만 출력합니다. |

### 3.2 HumanMessage (여행 정보)

`build_context`가 만든 JSON을 전달합니다.

| 필드 | 내용 |
| --- | --- |
| `destination`, `city` | 여행 국가·도시 |
| `dates` | `startDate`부터 `endDate`까지의 날짜 목록 |
| `participants` | 참여자별 `id`, `name`, 고른 소분류(`concepts`), 숙소 선호(`lodging`) |
| `comparison` | [[동행자 취향 비교\|Preference-Comparison]] 결과 (참여자 2명 이상일 때) |
| `places` | 장소 후보 (`id`, `name`, `area`, `concepts`, `durationMin`) |
| `special_requests` | 사용자 추가 요청 (있을 때만) |

> `special_requests`는 사용자 자유 입력이라 시스템 프롬프트가 아니라 HumanMessage의 **데이터로만** 전달합니다.

### 3.3 여행 템포 → 하루 일정 개수

| `tempo` | 여유 | 조금 여유 | 적당히 | 조금 바쁨 | 바쁨 |
| --- | --- | --- | --- | --- | --- |
| 하루 일정 수 | 3 | 4 | 5 | 6 | 7 |

## 4. 일정 유형(`mode`) 규칙

| `mode` | 사용 조건 | 필수 필드 | 장소 취향 검사 대상 |
| --- | --- | --- | --- |
| `common` | 공통 컨셉(`comparison.common`)의 장소. 공통 컨셉이 없거나 다 썼으면 `alternate`를 씁니다. | `place` | 참여자 전원 |
| `alternate` | 차이 컨셉 중 `alternate`를 먼저 쓰고, `separate` 한도를 넘는 `separate` 컨셉도 쓸 수 있습니다.<br/>하루 안에서 사람별로 고르게 번갈아 나오게 합니다. | `place`, `picked_by` | `picked_by` 전원 |
| `separate` | 차이 컨셉 중 `separate`인 것. 같은 시간대에 그룹별로 다른 장소에 갑니다. | `separate` (2개 그룹 이상) | 각 그룹원 전원 |

- 하루 `separate` 항목 수는 `options.maxSeparateBlocksPerDay`(기본 1)를 넘을 수 없습니다.
- `separate`의 그룹은 모든 참여자를 **정확히 한 번씩** 포함해야 합니다.

## 5. 출력 검증 및 재시도

### 5.1 검증 단계

1. **코드블록 제거**: LLM이 ```` ``` ````로 감싸 보내도 내용만 꺼냅니다.
2. **Pydantic 검증**: `ItineraryResponse` 스키마, 시간 형식(`HH:MM`), `mode`별 필수 필드를 검사합니다.
3. **규칙 검사 (`_hydrate_and_check`)**
   - `days[].date`가 여행 기간과 순서대로 일치하는지
   - 하루 `separate` 개수 한도, 시간 오름차순
   - `picked_by`·`separate` 그룹의 참여자 id가 올바른지
   - 장소 `id`가 후보 목록에 있는지
   - 장소의 `concepts`에 방문자 전원이 고른 컨셉이 있는지
4. **장소 정보 덮어쓰기**: 통과한 장소의 `name`, `lat`, `lng`는 후보 데이터 값으로 덮어쓰고, `place.concept`이 맞지 않으면 일치하는 컨셉으로 고칩니다.

### 5.2 재시도

- 검증에 실패하면 LLM의 이전 응답과 **문제 목록**을 대화에 추가해 "고쳐서 JSON 전체를 다시 출력"하도록 요청합니다.
- 최대 **3회** 시도 후에도 실패하면 `ItineraryGenerationError`를 발생시키며, API는 `502 GENERATION_FAILED`(S09 재시도 가능)로 응답합니다.

## 6. LLM 설정

| 항목 | 값 | 비고 |
| --- | --- | --- |
| 모델 | `gemini-3.6-flash` | `GEMINI_MODEL` 환경변수로 변경 |
| `temperature` | `0.7` | |
| `response_mime_type` | `application/json` | JSON 응답 모드 |
| `timeout` | `60`초 | LLM 호출 1회 상한 |
| `max_retries` | `2` | LangChain 레벨 네트워크 재시도 |

## 7. 직접 실행해 보기

실제 Gemini를 호출해 예시 요청으로 일정을 생성합니다. (`.env`에 `GOOGLE_API_KEY` 필요)

```shell
python -m travel_ai.generator examples/tokyo_request.json
```

## 8. 참고 문서

- [[동행자 취향 비교|Preference-Comparison]]
- [[AI API 명세서|API-Spec]]
