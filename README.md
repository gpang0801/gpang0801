# AI Backend Developer · LLM Evaluation

사용자의 요청을 실제 기능으로 구현하고, 평가와 검증으로 AI 서비스의 품질을 높입니다.<br>
AI 백엔드 개발과 LLM 평가 파이프라인 구축에 관심이 있습니다.

## 👨🏻‍💻 Contact

[LinkedIn](https://www.linkedin.com/in/%EC%A7%80%EA%B4%91-%EA%B9%80-678645453/) · [Velog](https://velog.io/@gpang0801/posts)

## 🛠 Tech Stack

- **Backend** : Python, FastAPI, Redis, Docker, PostgreSQL, Qdrant
- **LLM** : Azure OpenAI, 구조화 출력, Tool Use, LLM-as-a-Judge, Langfuse
- **Frontend** : React, React Native, TypeScript

## 💼 Experience

**Kakao Tech Bootcamp** · 교육생 (2026.12 ~ 현재)

## 🎓 Education & Activities

- **Ajou University.** Department of Software (Mar 2022 ~ Present)
- **Google Developer Groups on Campus (GDGoC) Ajou.** Core Member (Mar 2026 ~ Present) · 인하대 연합 해커톤 기획·운영
- **Hantor Core Member.** Ajou Univ Software Society (Sep 2025 ~ Present)
- **Sweat.** 코딩 교육 봉사, 고등학생 파이썬·초등학생 AI 기초 교육 (Mar 2022 ~ Present)
- **Google 융합 캡스톤 경진대회 참가.** 생성형 AI 기반 서비스 기획·개발 (2025)
- **LG Aimers 7기 수료** (Jul 2025)

## 🚀 Projects

### LittleTask

2026.09 ~ 현재 · 7인 팀 · AI 서버 설계·개발·배포 (AI 서버 기여도 100%)

막연한 할 일을 미루기 유형에 맞춰 바로 시작할 수 있는 작은 단계로 나눠주는 앱

- **할 일 세분화 API:** 6가지 미루기 유형에 맞춰 할 일을 1~5단계로 나누고, 정보가 부족하면 먼저 질문
- **대화형 수정 API:** 요청 해석과 문장 생성은 LLM, 검증과 결과 조립은 서버가 맡도록 역할 분리
- **문제 해결:** 삭제와 추가를 함께 요청하면 하나를 빠뜨리던 문제를 서버 검증으로 해결, 회귀 테스트 40회 모두 반영
- **품질 평가:** LLM-as-a-Judge로 규칙 검사가 놓친 버그 3건을 찾아 수정, 단위 테스트 401개 작성

`FastAPI` `Pydantic` `Azure OpenAI` `Redis` `Langfuse` `Docker`

[App Store](https://apps.apple.com/kr/app/id6770778950) · 블로그: [수정 기능 설계](https://velog.io/@gpang0801/tgixp1w4), [수정 기능 개선](https://velog.io/@gpang0801/%E3%85%9C%E3%85%91%E3%85%91%E3%85%93), [LLM 심판 구축](https://velog.io/@gpang0801/llm-as-a-judge-%EA%B5%AC%EC%B6%95%EA%B8%B0)

### 동글

2026.06 ~ 2026.09 · 4인 팀 · AI 파트 담당 (AI 파트 기여도 100%) · 관광 데이터 공모전

취향에 맞춰 안동의 숨은 명소와 여행 코스를 추천하는 앱

- **장소 분위기 분석:** 장소 182곳의 사진을 VLM으로 분석해 분위기를 점수화하고 Qdrant에 저장
- **숨은 명소 점수:** 숨겨진 정도와 방문 가치로 점수를 정의하고, 리뷰가 적은 장소는 베이지안 평점으로 보정
- **코스 생성 API:** 가능한 방문 순서를 모두 따져 이동·영업시간상 불가능한 코스를 제외
- **문제 해결:** LLM이 점수 대신 5단계 등급을 고르게 바꿔, 같은 입력을 30회 실행했을 때 1위 코스 일치율을 40%에서 97%로 개선

`FastAPI` `GPT Vision` `Qdrant` `PostgreSQL` `TMAP API`

[App Store](https://apps.apple.com/kr/app/id6811626328) · 블로그: [순위 불안정성 분석](https://velog.io/@gpang0801/%EA%B0%99%EC%9D%80-%EC%9E%85%EB%A0%A5-%EB%8B%A4%EB%A5%B8-%EC%B6%94%EC%B2%9C-LLM-%EA%B8%B0%EB%B0%98-%EC%97%AC%ED%96%89-%EC%BD%94%EC%8A%A4-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%9D%98-%EC%88%9C%EC%9C%84-%EB%B6%88%EC%95%88%EC%A0%95%EC%84%B1-%ED%8C%8C%ED%97%A4%EC%B9%98%EA%B8%B0), [분위기 태그 설계](https://velog.io/@gpang0801/vlm-%EA%B8%B0%EB%B0%98-semantic-tag-%EC%84%A4%EA%B3%84-75a6k4x8), [숨은 명소 점수 정의](https://velog.io/@gpang0801/google-map-%EB%A6%AC%EB%B7%B0-%EC%88%98-%EA%B8%B0%EB%B0%98-hidden-score-%EC%A0%95%EC%9D%98)
