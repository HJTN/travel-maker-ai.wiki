# Architecture

이 문서는 Travel Maker AI 서버의 전체 구조, 모듈 구성, 기술 스택 및 BE와의 연동 방식을 정리합니다.

## 1. 시스템 구성

AI 서버는 사용자(FE)와 직접 통신하지 않고, **BE만 호출하는 서버 간(Server-to-Server) API**입니다. 요청마다 필요한 데이터를 모두 받아 일정을 만들고, 아무것도 저장하지 않습니다(Stateless).

```mermaid
graph LR
  fe["Frontend (React, Vercel)"]
  be["Backend (Spring Boot, Cloud Run)"]
  ai["AI Server (FastAPI, Cloud Run 비공개)"]
  gemini["Google Gemini API"]
  db[("Supabase PostgreSQL")]

  fe -->|"REST /api/v1"| be
  be -->|"POST /itineraries (ID 토큰)"| ai
  ai -->|"LangChain"| gemini
  be --> db
```

### 1.1 역할 분리

| 구분 | 담당 |
| --- | --- |
| **BE** | 퀴즈 응답·취향 프로필 저장, 여행·참여자 관리, 생성 작업(`generation-jobs`) 비동기 처리, 생성된 일정 저장 |
| **AI** | 퀴즈 응답 → 취향 프로필 변환, 동행자 취향 비교, LLM 일정 생성 및 규칙 검증 |

> BE의 비동기 생성 작업(`POST /trips/{tripId}/generation-jobs`)이 내부적으로 AI 서버의 `POST /itineraries`를 동기 호출합니다. 자세한 BE 측 흐름은 [Backend Wiki API-Spec](https://github.com/jungminmobile/travelMakerBE/wiki/API-Spec)을 참고하세요.

## 2. 처리 파이프라인

```mermaid
graph TB
  req["1. 요청 수신 & 검증 (schemas.py)"]
  quiz["2. 퀴즈 응답 → 취향 프로필 (quiz.py)"]
  compare["3. 동행자 취향 비교 (compare.py)"]
  places["4. 도시별 장소 후보 로드 (places.py)"]
  prompt["5. 프롬프트 구성 & Gemini 호출 (generator.py)"]
  check["6. 형식·규칙 검증 & 장소 정보 덮어쓰기"]
  res["7. 일정 응답 (S10)"]

  req --> quiz
  quiz --> compare
  compare --> places
  places --> prompt
  prompt --> check
  check -->|"통과"| res
  check -->|"위반 시 오류를 돌려주며 재시도 (최대 3회)"| prompt
```

## 3. 모듈 구성

```text
travel-maker-ai/
├─ travel_ai/
│  ├─ quiz.py         # 사진 퀴즈 응답 → 취향 프로필
│  ├─ taxonomy.py     # 취향 컨셉 분류 (대분류·중분류·소분류)
│  ├─ compare.py      # 동행자 취향 비교, 공통 취향·갈등 영역 분석
│  ├─ places.py       # 도시별 장소 후보 로드
│  ├─ data/           # 도시별 장소 후보 데이터 (tokyo_places.json)
│  ├─ generator.py    # LangChain 일정 생성 플로우 (공통·분리·번갈아, 추천 이유)
│  ├─ schemas.py      # API 입출력 형식 (Pydantic v2)
│  └─ api.py          # FastAPI 서버 (BE 연동용)
├─ tests/             # pytest (가짜 LLM 사용, API 키 불필요)
├─ examples/          # API 요청 예시 (tokyo_request.json)
├─ docs/              # 기획안 원본, 컨셉 분류 엑셀, 화면 시안
├─ Dockerfile
└─ requirements.txt
```

| 모듈 | 역할 | 상세 문서 |
| --- | --- | --- |
| `schemas.py` | 요청·응답 Pydantic 모델, camelCase 변환, 입력 검증 | [[AI API 명세서\|API-Spec]] |
| `taxonomy.py` | 컨셉 소분류 → (대분류, 중분류) 매핑 | [[취향 퀴즈 및 컨셉 분류\|Quiz-Taxonomy]] |
| `quiz.py` | 퀴즈 문항·선택지 키 정의, 취향 프로필 생성 | [[취향 퀴즈 및 컨셉 분류\|Quiz-Taxonomy]] |
| `compare.py` | 일치도, 공통·차이 컨셉, 대분류별 선호 차이 계산 | [[동행자 취향 비교\|Preference-Comparison]] |
| `places.py` | 도시별 장소 후보 JSON 로드 | [[LangChain 일정 생성\|Itinerary-Generation]] |
| `generator.py` | 프롬프트 구성, LLM 호출, 규칙 검증, 재시도 | [[LangChain 일정 생성\|Itinerary-Generation]] |
| `api.py` | HTTP 엔드포인트, 타임아웃, 에러 코드 매핑 | [[AI API 명세서\|API-Spec]] |

## 4. 기술 스택

| 구분 | 항목 | 구성 |
| --- | --- | --- |
| **Language** | Python | 3.14 (Docker 이미지 `python:3.14-slim`) |
| **Web Framework** | FastAPI + Uvicorn | `fastapi 0.165.0`, `uvicorn 0.54.0` |
| **LLM Framework** | LangChain | `langchain-core 1.8.5`, `langchain-google-genai 4.5.3` |
| **LLM** | Google AI Studio (Gemini API) | 기본 모델 `gemini-3.6-flash` (`GEMINI_MODEL`로 변경 가능), `temperature 0.7`, JSON 응답 모드 |
| **Validation** | Pydantic v2 | `pydantic 2.14.4` |
| **Test** | pytest | 가짜 LLM으로 API 키·네트워크 없이 실행 |
| **Infra** | Google Cloud Run | 리전 `asia-northeast3`, 비공개 서비스, Secret Manager로 API 키 주입 |

## 5. 설계 원칙

- **Stateless**: AI 서버는 DB를 갖지 않습니다. 동행자 전원의 퀴즈 응답과 S05 조건을 매 요청에 함께 받습니다.
- **LLM 출력 불신**: LLM 응답은 Pydantic 검증과 규칙 검사를 거치며, 문제가 있으면 그 내용을 LLM에 돌려주고 재시도합니다.
- **장소 환각 방지**: LLM은 후보 목록의 장소 `id`로만 고르고, 장소 이름·좌표는 후보 데이터로 덮어씁니다.
- **LLM 주입**: LLM 객체는 함수 인자(`Depends(get_llm)`)로 주입받아 테스트에서 가짜 LLM으로 교체합니다.
- **BE와 동일한 키 규칙**: 요청·응답 JSON 키는 BE `AiItineraryRequest`·`AiItineraryResponse`와 같은 camelCase입니다.

## 6. 참고 문서

- [[AI API 명세서|API-Spec]]
- [[LangChain 일정 생성|Itinerary-Generation]]
- [[Cloud Run 배포|Deployment]]
