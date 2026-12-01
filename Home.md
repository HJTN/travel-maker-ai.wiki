# TravelMaker AI Wiki (GDGoC KNU 6th Team 2)

이 위키는 Travel Maker의 AI 일정 생성 파트(`travel-maker-ai`)의 설계, 파이프라인, API, 개발·배포 절차를 정리합니다.

> 동행자들의 취향을 분석하고, AI가 **공통·분리·번갈아** 일정으로 조율해 지도 위 하나의 여행길로 보여주는 서비스입니다.

## 문서 목차

### 1. 기획 및 설계

- [[서비스 개요 및 사용자 플로우|Service-Overview]] — 서비스 정의, 타깃 사용자, 화면 목록(S01~S17) 및 AI 호출 시점
- [[시스템 아키텍처|Architecture]] — AI 서버 구조, 모듈 구성, BE와의 연동 방식
- [[AI API 명세서|API-Spec]] — `/itineraries` 요청/응답 포맷 및 에러 코드 정의

### 2. AI 파이프라인

- [[취향 퀴즈 및 컨셉 분류|Quiz-Taxonomy]] — 퀴즈 문항·선택지 키, 컨셉 분류 체계, 취향 프로필 변환 규칙
- [[동행자 취향 비교|Preference-Comparison]] — 취향 일치도, 공통·차이 컨셉, 갈등 영역 분석
- [[LangChain 일정 생성|Itinerary-Generation]] — 프롬프트 구성, 공통·분리·번갈아 규칙, 검증 및 재시도

### 3. 개발 가이드 및 컨벤션

- [[로컬 개발 환경 및 테스트|Development-Guide]] — 가상환경, 환경변수, 테스트 및 로컬 서버 실행
- [[코드 스타일 및 컨벤션|Code-Convention]] — Python 코딩 규칙, 커밋·PR 규칙

### 4. 배포 및 운영

- [[Cloud Run 배포|Deployment]] — Secret Manager, Cloud Run 배포 및 BE 호출 권한 설정

## 관련 저장소

| 구분 | 저장소 | 비고 |
| --- | --- | --- |
| **AI** | [HJTN/travel-maker-ai](https://github.com/HJTN/travel-maker-ai) | 이 위키의 저장소 |
| **Backend** | [jungminmobile/travelMakerBE](https://github.com/jungminmobile/travelMakerBE) | [Backend Wiki](https://github.com/jungminmobile/travelMakerBE/wiki) |
| **Frontend** | [kyungminnn999/travel-maker](https://github.com/kyungminnn999/travel-maker) | |

## 팀 소개

|Frontend|Frontend|Backend|Backend|Backend|AI|Design|Design|
|:--:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|김경민|배병윤|김지원|전정민|정희균|허진수|김지환|전병진|
