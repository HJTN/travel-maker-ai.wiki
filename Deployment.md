# Deployment

이 문서는 AI 서버(`travel-maker-ai`)를 Google Cloud Run에 배포하는 절차와 Secret Manager 기반 API 키 관리, BE 호출 권한 설정 기준을 정리합니다.

> 실제 GCP 프로젝트 ID, 서비스 계정 이메일 및 운영 Cloud Run URL은 Wiki에 기록하지 않고 BE 담당자에게 별도로 전달합니다.

## 1. 배포 아키텍처

AI 서버는 BE만 호출하는 서버 간 API라서 **비공개(`--no-allow-unauthenticated`)** Cloud Run 서비스로 배포합니다.<br/>
현재는 CI/CD 없이 `gcloud run deploy --source`로 수동 배포합니다.

```mermaid
graph TB
  src["1. 로컬 소스 (Dockerfile)"]
  build["2. Cloud Build로 이미지 빌드 & Artifact Registry Push"]
  deploy["3. Google Cloud Run 배포 (travel-maker-ai)"]
  secret["Secret Manager (gemini-api-key)"]
  be["BE 서비스 계정 (roles/run.invoker)"]

  src --> build
  build --> deploy
  secret -->|"GOOGLE_API_KEY 주입"| deploy
  be -->|"ID 토큰으로 호출"| deploy
```

### 1.1 주요 인프라 구성

| 구분 | 항목 | 구성 |
| --- | --- | --- |
| **Compute** | Google Cloud Run | 서비스명 `travel-maker-ai`, 리전 `asia-northeast3` (서울) |
| **Runtime 스펙** | 리소스 및 타임아웃 | Memory `512Mi`, Timeout `300s` (`/itineraries`가 약 30초, 최대 170초 소요) |
| **Container** | Dockerfile | `python:3.14-slim`, 의존성 레이어 캐시, `PORT` 환경변수(기본 8080)로 `uvicorn` 실행 |
| **Build** | Cloud Build | `--source .` 배포 시 자동 빌드 |
| **Secret** | Secret Manager | Gemini API 키(`gemini-api-key`)를 런타임 환경변수 `GOOGLE_API_KEY`로 주입 |
| **Auth** | Cloud Run IAM | BE 서비스 계정에만 `roles/run.invoker` 부여 |

## 2. 배포 절차

### 2.1 GCP 준비 (소유자 계정, 최초 1회)

`GOOGLE_API_KEY`는 이미지에 넣지 않고 Secret Manager로 주입합니다.

```shell
gcloud config set project <PROJECT_ID>
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com
read -rs GOOGLE_API_KEY && printf '%s' "$GOOGLE_API_KEY" | gcloud secrets create gemini-api-key --data-file=-
```

### 2.2 배포

저장소 루트에서 실행합니다.

```shell
gcloud run deploy travel-maker-ai --source . --region asia-northeast3 \
  --no-allow-unauthenticated --timeout 300 --memory 512Mi \
  --set-secrets GOOGLE_API_KEY=gemini-api-key:latest
```

- 빌드 권한 오류가 나면 메시지에 나온 서비스 계정에 `roles/run.builder`를 부여합니다.
- 실행 서비스 계정에는 `roles/secretmanager.secretAccessor`를 부여합니다.

### 2.3 배포 후 스모크 체크

```shell
curl -s -H "Authorization: Bearer $(gcloud auth print-identity-token)" <SERVICE_URL>/health
# {"status":"ok"}  (토큰 없이 호출하면 403)
```

- 토큰 없이 `/health` 호출 시 `403`, 토큰 포함 시 `200 {"status":"ok"}`이면 서버 기동과 접근 제어가 정상입니다.
- 필요하면 `examples/tokyo_request.json`으로 `/itineraries`를 호출해 `200` 응답과 camelCase 키(`endTime`, `pickedBy`, `participantIds`)를 확인합니다.

### 2.4 BE 호출 권한 부여

BE 서비스 계정 이메일을 받아 호출 권한(`roles/run.invoker`)을 부여합니다. 이 계정만 AI 서버를 호출할 수 있습니다.

```shell
gcloud run services add-iam-policy-binding travel-maker-ai --region asia-northeast3 \
  --member="serviceAccount:<BE_SA_EMAIL>" \
  --role="roles/run.invoker"
```

BE는 요청마다 **ID 토큰(audience = 서비스 URL)** 을 `Authorization: Bearer <토큰>` 헤더에 붙여 호출합니다.

## 3. 환경변수 및 시크릿 관리

| 구분 | 이름 | 설명 | 기본값 / 비고 |
| --- | --- | --- | --- |
| Secret | `GOOGLE_API_KEY` | Gemini API 키 | Secret Manager `gemini-api-key:latest`로 주입 |
| Variable (선택) | `GEMINI_MODEL` | 사용할 Gemini 모델 | 기본값 `gemini-3.6-flash` |
| Runtime | `PORT` | 서버 포트 | Cloud Run이 지정, 로컬 기본값 `8080` |

- API 키를 바꿀 때는 Secret Manager에 새 버전을 추가한 뒤 재배포하면 `:latest` 버전이 반영됩니다.

## 4. BE 연동 체크리스트

| 항목 | 담당 | 내용 |
| --- | --- | --- |
| 서비스 URL 전달 | AI | Cloud Run 서비스 URL을 BE에 별도 전달 |
| 호출 권한 | AI | BE 서비스 계정에 `roles/run.invoker` 부여 |
| ID 토큰 | BE | 요청마다 Google ID 토큰(audience = AI 서비스 URL) 첨부 |
| 타임아웃 | BE | AI 서버 읽기 타임아웃 **180초** (서버 상한 170초보다 크게) |
| 재시도 처리 | BE | `retryable: true` 에러(`502`, `503`)는 S09 재시도로 연결 |

## 5. 참고 문서

- [[AI API 명세서|API-Spec]]
- [[로컬 개발 환경 및 테스트|Development-Guide]]
- [Backend Wiki CI/CD Pipeline](https://github.com/jungminmobile/travelMakerBE/wiki/CICD-Pipeline)
