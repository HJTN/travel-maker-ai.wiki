# Development Guide

이 문서는 AI 서버(`travel-maker-ai`)를 로컬에서 개발하기 위한 가상환경 구성, 환경변수 설정, 테스트 및 서버 실행 방법을 정리합니다.

> `GOOGLE_API_KEY` 등 비밀 값은 코드·Wiki에 기록하지 않고 로컬 `.env`와 GCP Secret Manager로 분리 관리합니다.

## 1. 개발 환경 구성

### 1.1 가상환경 생성

```shell
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

### 1.2 의존성 설치

```shell
pip install -r requirements.txt
```

| 패키지 | 버전 | 용도 |
| --- | --- | --- |
| `fastapi` | 0.165.0 | HTTP API |
| `uvicorn` | 0.54.0 | ASGI 서버 |
| `pydantic` | 2.14.4 | 입출력 검증 |
| `langchain-core` | 1.8.5 | LLM 메시지·호출 추상화 |
| `langchain-google-genai` | 4.5.3 | Gemini 연동 |
| `python-dotenv` | 1.2.4 | `.env` 로드 |
| `pytest` | 9.2.0 | 테스트 |
| `httpx` | 0.28.1 | FastAPI 테스트 클라이언트 |
| `openpyxl` | 3.1.5 | 컨셉 분류 엑셀 검증 테스트 |

### 1.3 환경변수 설정

Google AI Studio에서 발급한 Gemini API 키를 저장소 루트 `.env`에 넣습니다. `.env`는 커밋하지 않습니다 (`.env.example` 참고).

```shell
# .env (저장소 루트)
GOOGLE_API_KEY=발급받은_키
GEMINI_MODEL=gemini-3.6-flash   # 선택. 기본값 gemini-3.6-flash
```

| 이름 | 필수 | 설명 |
| --- | --- | --- |
| `GOOGLE_API_KEY` | 서버 실행 시 Y | Gemini API 키. 테스트에는 필요 없습니다 |
| `GEMINI_MODEL` | N | 사용할 Gemini 모델 (기본값 `gemini-3.6-flash`) |

## 2. 테스트

테스트는 **가짜 LLM**(`ainvoke(messages)`를 가진 클래스)을 써서 API 키·네트워크 없이 돌아갑니다.

```shell
python -X utf8 -m pytest -q
# Windows에서 가상환경을 활성화하지 않았다면
.venv/Scripts/python -X utf8 -m pytest -q
```

> `-X utf8`은 Windows에서 한글 데이터 파일과 출력이 깨지지 않게 하기 위한 옵션입니다.

### 2.1 테스트 구성

| 파일 | 대상 | 주요 검증 내용 |
| --- | --- | --- |
| `tests/test_quiz.py` | `quiz.py`, `taxonomy.py` | 엑셀 컨셉 분류 일치, BE 퀴즈 기준표 키 일치, 프로필 계산, 모르는 키 거부 |
| `tests/test_compare.py` | `compare.py` | 일치도, 공통·차이 컨셉, `alternate`/`separate` 판정, 대분류 차이 |
| `tests/test_places.py` | `places.py`, `data/` | id 중복·필수 필드, 컨셉 이름 유효성, 좌표 범위, 컨셉별 후보 수, 미지원 도시 |
| `tests/test_schemas.py` | `schemas.py` | camelCase 입출력, 모르는 키 거부, 날짜·참여자 검증 |
| `tests/test_generator.py` | `generator.py` | 프롬프트 구성, 규칙 검사, 재시도, 장소 정보 덮어쓰기 |
| `tests/test_api.py` | `api.py` | `/health`, `/itineraries` 성공·`422`·에러 코드 매핑, 타임아웃 `503` |

### 2.2 테스트 작성 규칙

- `tests/test_<모듈>.py`에 `test_<동작>` 형태의 평범한 함수로 작성합니다. 클래스로 묶지 않습니다.
- 준비 → 빈 줄 → `assert` 순서로 쓰고, 기대값은 가능하면 전체 값을 비교합니다.
- 코드를 바꾸면 커밋 전에 전체 테스트를 실행합니다.

## 3. 로컬 서버 실행

서버는 실제 Gemini를 호출하므로 `.env`에 `GOOGLE_API_KEY`가 필요합니다.

```shell
uvicorn travel_ai.api:app --reload
```

- Swagger UI: `http://localhost:8000/docs`에서 요청·응답 형식을 확인하고 직접 호출해 볼 수 있습니다.
- 예시 요청 호출:

```shell
curl -s -X POST localhost:8000/itineraries \
  -H "Content-Type: application/json" \
  --data @examples/tokyo_request.json
```

- 서버 없이 생성기만 실행:

```shell
python -m travel_ai.generator examples/tokyo_request.json
```

## 4. 로컬 Docker 이미지 확인

배포 전 이미지가 정상 기동하는지 확인합니다.

```shell
docker build -t travel-maker-ai .
docker run --rm -d -p 8080:8080 --env-file .env --name tm-ai travel-maker-ai
curl -s localhost:8080/health   # {"status":"ok"}
docker stop tm-ai
```

## 5. 참고 문서

- [[코드 스타일 및 컨벤션|Code-Convention]]
- [[Cloud Run 배포|Deployment]]
