# Code Convention

이 문서는 AI 파트(`travel_ai/`, `tests/`)의 Python 코딩 규칙과 커밋·PR 규칙을 정리합니다.<br/>
새 코드는 이 규칙과 주변 코드를 따릅니다.

> 규칙과 기존 코드가 어긋나면 임의로 고치지 않고 먼저 팀에 알립니다.

## 1. 언어 및 문서화

- 주석, docstring, 에러 메시지, 프롬프트는 **한국어**로 작성합니다. 식별자는 영어로 작성합니다.
- 모든 모듈은 첫 줄에 docstring을 둡니다. 모듈이 하는 일과 흐름을 쓰고, 관련 화면이 있으면 화면 ID(S01~S17)를 씁니다.
  - 예: `"""동행자 취향 비교 (S08 이후, 일정 생성 전 단계)."""`
- 주석은 "무엇"보다 <b>"왜"</b>를 씁니다. 코드만 보고 알 수 없는 제약·근거(프론트 관례, 화면 시안, LLM 특성 등)를 남깁니다.
- 함수 docstring은 인자 형식이나 예외 조건처럼 시그니처로 드러나지 않는 것만 짧게 씁니다.
  - 예: `"""profiles: {참여자 id: build_profile 결과}. 참여자는 2명 이상."""`

## 2. 이름 및 구조

|대상|규칙|예시|
|---|---|---|
|함수·변수·모듈|`snake_case`|`build_profile`, `match_rate`|
|클래스|`PascalCase`|`ItineraryRequest`|
|상수|`UPPER_SNAKE_CASE` (모듈 상단)|`ITEMS_PER_DAY`|
|모듈 내부용 함수·클래스|`_` 접두사, 공개 함수 **아래에** 배치|`_hydrate_and_check`|

- 모듈은 기능 단위로 나눕니다 (`quiz`, `compare`, `places`, `generator`, `api`, `schemas`, `taxonomy`).
  - 한 파일이 커지기 전에는 미리 쪼개지 않습니다.
- 데이터 파일은 `travel_ai/data/`에 두고 `Path(__file__).parent` 기준으로 찾습니다.

## 3. import

- 순서: 표준 라이브러리 → 서드파티 → 패키지 내부. 묶음 사이에 빈 줄 하나를 둡니다.
- 패키지 내부는 상대 import(`from .schemas import ...`)를 씁니다.
- `datetime`은 `import datetime as dt`로 씁니다 (필드명 `date`와 충돌 방지).
- 무겁거나 API 키가 필요한 모듈(`langchain_google_genai` 등)은 쓰는 함수 안에서 import해 테스트가 키 없이 돌게 합니다.

## 4. 타입 및 데이터

- 공개 함수에는 타입 힌트를 답니다. 내장 제네릭(`list[str]`, `dict[str, int]`)을 쓰고 `typing.List`는 쓰지 않습니다.
- **입출력 경계(API 요청·응답, LLM 출력)는 Pydantic v2 모델**로 정의합니다 (`schemas.py`).
  - Python 속성은 snake_case로 쓰고, JSON 키는 BE `AiItineraryRequest`·`AiItineraryResponse`와 같은 camelCase로 맞춥니다.
  - 요청 모델은 `_Input`을 상속합니다. camelCase 키만 받고(`alias_generator=to_camel`), 모르는 키는 거부합니다(`extra="forbid"`).
  - 응답 모델은 `_Output`을 상속합니다. 내보낼 때만 camelCase 키가 됩니다(`serialization_alias`).
    - LLM 출력 검증과 프롬프트 스키마는 snake_case 그대로입니다.
  - 선택지가 정해진 값은 `Literal`로 정의하고, 문자열은 FE 화면 라벨과 같게 맞춥니다.
- 모듈 내부 중간 결과(취향 프로필, 비교 결과 등)는 일반 `dict`/`list`로 둡니다. 필요 전에는 클래스로 만들지 않습니다.
- 파일을 읽고 쓸 때는 항상 `encoding="utf-8"`, JSON 덤프는 `ensure_ascii=False`를 씁니다.

## 5. 에러 처리

- 잘못된 입력·규칙 위반은 한국어 메시지와 함께 `ValueError`를 던집니다.
- 화면 분기와 연결되는 실패는 전용 예외 클래스로 만들고 docstring에 화면을 적습니다 (예: `ItineraryGenerationError` → S09).
- API 에러 응답은 `ErrorResponse`(`code`, `message`, `retryable`) 포맷을 따릅니다.
  - 새 에러 코드를 추가하면 README와 [[AI API 명세서|API-Spec]]의 응답 표도 함께 갱신합니다.
- 처리할 수 없는 예외를 넓게 잡아 삼키지 않습니다.

## 6. LLM

- LLM 객체는 함수 인자로 주입받습니다 (`await generate_itinerary(request, llm)`, API에서는 `Depends(get_llm)`).
  - 테스트에서 가짜 LLM으로 바꿀 수 있게 하기 위해서입니다.
- 모델 이름은 `GEMINI_MODEL` 환경변수로 받고, 비밀 값은 `.env`에만 둡니다.
- LLM 출력은 그대로 믿지 않습니다. Pydantic 검증 + 규칙 검사 후, 문제를 LLM에 돌려주며 재시도합니다.
- 장소 등 사실 데이터는 LLM이 지어내지 않게 후보 id로만 고르게 하고, 실제 값은 데이터에서 덮어씁니다.

## 7. 테스트

- pytest를 사용하며, `tests/test_<모듈>.py`에 `test_<동작>` 형태의 평범한 함수로 작성합니다. 클래스로 묶지 않습니다.
- 테스트는 API 키·네트워크 없이 돌아야 합니다.
  - LLM은 가짜 객체(`ainvoke(messages)`를 가진 클래스)로 대체합니다.
- 준비 → 빈 줄 → `assert` 순서로 쓰고, 기대값은 가능하면 전체 값을 비교합니다.
- 실행: `python -X utf8 -m pytest -q`. 코드를 바꾸면 커밋 전에 전체 테스트를 실행합니다.

## 8. 형식

- 들여쓰기 4칸, 문자열은 큰따옴표를 씁니다.
- 포매터·린터는 아직 정하지 않았습니다.
  - 도입하려면 먼저 팀과 의논합니다.
  - 관련 없는 줄의 형식만 바꾸는 수정은 하지 않습니다.

## 9. 커밋 및 PR 규칙

### 9.1 커밋 메시지

형식은 `<type>: <한국어 요약>`이며, 요약은 50자 안팎으로 마침표 없이 씁니다. 화면이 관련되면 화면 ID(S01~S17)를 넣습니다.

|Type|설명|
|---|---|
|`feat`|새로운 기능 추가|
|`fix`|버그 수정|
|`docs`|문서 수정 (README, Wiki 등)|
|`refactor`|코드 리팩토링 (기능 변화 없음)|
|`test`|테스트 코드 추가 또는 수정|
|`chore`|설정, 의존성, 빌드, `.gitignore` 등|

```text
feat: 사진 퀴즈 응답을 취향 프로필로 변환 (S03→S04)

- 엑셀 컨셉 분류를 taxonomy.py로 옮기고 엑셀과 일치 여부를 테스트
- 6번 문항(숙소)은 컨셉 점수에서 제외하고 lodging으로 분리
```

### 9.2 브랜치 및 PR

- `main`에 직접 커밋하지 않고 `feature/<짧은-영문-설명>` 브랜치에서 작업한 뒤 PR로 병합합니다.
- `.env`, API 키 등 비밀 정보와 `__pycache__/`, `.pytest_cache/`, `.venv/` 같은 생성물은 커밋하지 않습니다.
- PR 본문은 `docs/pull-request-template.md`를 따르며, 특히 **BE 연동 영향**과 **리뷰 포인트**(BE·FE와 맞춰야 할 입출력 형식, 기획 확인이 필요한 결정)를 빠짐없이 적습니다.

## 10. 참고 문서

- [[로컬 개발 환경 및 테스트|Development-Guide]]
- [Backend Wiki Git-Convention](https://github.com/jungminmobile/travelMakerBE/wiki/Git-Convention)
