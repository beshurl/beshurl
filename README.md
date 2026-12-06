<h1 align="center">정준용 · Jeong Jun Yong</h1>

<p align="center">AI 서비스와 웹 백엔드를 개발합니다.</p>

서버 경고의 원인을 설명하는 AI를 만들고, 교육생 커뮤니티에서 화면이 늦게 뜨는 이유를 찾아 고쳤습니다. 기능을 만든 뒤에는 잘못된 입력이 들어오거나 외부 API가 늦어져도 사용자가 어디까지 서비스를 이용할 수 있는지 확인합니다.

## 주요 프로젝트

| 프로젝트 | 서비스와 내가 맡은 일 |
| --- | --- |
| [운영 진단 에이전트](https://github.com/beshurl/skala-ai-mini-project) | CPU 경고가 뜨면 로그와 지표를 찾아 가능한 원인을 설명합니다. 원인별 근거를 비교하는 절차와, 자료가 부족할 때 판단을 보류하는 기능을 개발했습니다. |
| SKALOUNGE | 교육생들이 공지와 팀 모집 글을 보고 공부 시간을 기록하는 커뮤니티입니다. 로그인 후 중복 조회를 없애 재방문 시 홈의 주요 콘텐츠가 표시되는 시간을 **5.10초에서 2.96초**로 줄였습니다. |
| Portune | 선박이 어느 순서로 부두에 들어오느냐에 따라 대기 시간과 비용이 어떻게 달라지는지 비교하는 팀 프로젝트입니다. 웹·백엔드·AI 서비스의 배포를 맡아, 승인 후 세 번 수동으로 반영하던 절차를 자동화했습니다. |
| [살래말래](https://github.com/beshurl/SallaeMallae) | 여러 종목의 시세를 한 화면에서 비교하는 서비스입니다. 종목 화면과 시세 API를 연결하고, 20개 종목을 표시할 때 DB 조회를 **21회에서 2회**로 줄였습니다. |
| [DotShelf](https://github.com/beshurl/DotShelf) | 책과 가구를 배치해 꾸민 3D 서재를 저장하고 서로 방문하는 서비스입니다. Unity 편집 화면과 서버 저장 기능을 연결하고, 테마를 바꿨을 때 이전 가구가 다시 나타나는 오류를 고쳤습니다. |
| [도로교통 AI 변호사](https://github.com/beshurl/traffic-lawyer-llm) | 교통 상황을 질문하면 관련 법 조항을 찾아 답하는 캡스톤 프로젝트입니다. 팀원과 질의응답 데이터를 정제하고 언어 모델을 미세조정했습니다. |

## 구현과 검증

<details>
<summary><b>운영 진단 에이전트 · 같은 CPU 경고를 어떻게 구분할까?</b></summary>

CPU가 올랐다는 사실만으로는 요청이 몰렸는지, 배치 작업이 시작됐는지 알 수 없습니다. MCP 도구로 로그와 지표를 조회하고 LangGraph에서 각 원인을 뒷받침하는 단서와 어긋나는 단서를 함께 비교하도록 했습니다. 조회에 실패한 항목은 미확인으로 남겨 성공한 조회 결과와 구분했습니다.

운영과 무관한 질문은 모델 실행 전에 걸러냈습니다. 실제 모델을 연결한 검사에서 범위 밖 입력 5건 모두 모델과 조회 도구 호출이 0회였습니다. [입력 검사 결과](https://github.com/beshurl/skala-ai-mini-project/blob/main/artifacts/input_validation_verification.json) · [합성 장애 사례별 진단 평가](https://github.com/beshurl/skala-ai-mini-project/blob/main/artifacts/investigation_evaluation.json)

</details>

<details>
<summary><b>SKALOUNGE · 홈을 열 때 프로필을 두 번 읽던 이유</b></summary>

로그인한 사용자가 홈을 열면 서버가 이미 사용자를 확인했는데도 브라우저가 프로필 응답을 다시 기다렸습니다. 서버에서 읽은 정보를 첫 화면에 전달하고 세션 갱신 응답에도 재사용했습니다. 배포 환경에서 홈의 주요 콘텐츠 표시 시간(LCP)은 첫 방문 5.09초에서 3.22초, 재방문 5.10초에서 2.96초로 줄었습니다.

공부 타이머는 한 사용자가 두 번 시작을 눌러도 진행 중인 기록을 하나만 만들도록 PostgreSQL에서 제한했습니다. 종료 시에는 기록 저장과 포인트 적립을 한 트랜잭션으로 묶었습니다.

</details>

<details>
<summary><b>Portune · 승인한 버전이 실제로 실행되기까지</b></summary>

세 서비스의 배포 변경을 승인해도 담당자가 각각 동기화를 눌러야 했습니다. 이미지 검사와 발행을 GitHub Actions로 구성하고, 변경이 병합되면 Argo CD가 승인된 버전을 Kubernetes에 반영하도록 했습니다. 세 서비스를 함께 갱신하는 시험에서 수동 동기화가 3회에서 0회로 줄었고, 이전 버전으로 되돌린 뒤 다시 복구하는 과정도 확인했습니다.

</details>

<details>
<summary><b>살래말래 · 종목 20개의 종가를 한꺼번에 조회하기</b></summary>

일봉 50만 건에서 비교할 종목 20개를 먼저 고른 뒤 종목마다 최근 두 거래일의 데이터를 따로 읽고 있었습니다. 실행 계획을 확인해 반복 정렬을 줄이는 복합 인덱스를 적용하고, 20개 종목의 ID를 한 번에 전달하도록 SQL을 바꿨습니다. 같은 데이터로 변경 전후 API를 각각 3,000회 호출한 비교에서 P99 응답시간은 240ms에서 150ms로 줄었습니다.

외부 증권사에서 일부 시세를 받아오지 못한 경우에는 현재 페이지에서 값이 빈 종목만 다시 조회하도록 했습니다. [시세 보완 코드와 테스트](https://github.com/beshurl/SallaeMallae/commit/08bdf207ef8fc30d3b1bd1b7d21236361e72894f)

</details>

<details>
<summary><b>DotShelf · 편집한 모습 그대로 서재 저장하기</b></summary>

테마를 바꾼 뒤 저장하면 화면에서 치운 가구가 다시 나타났습니다. 복구용으로 보관한 가구까지 저장 대상에 들어가는 문제를 찾아 실제 배치 영역의 가구만 전송하도록 수정했습니다. 팀원들과 위치·회전 등 12개 필드의 단위와 표기 방식을 맞췄고, API 연동 재작업은 주 3~4건에서 0~1건으로 줄었습니다. 팀은 SSAFY 자율 프로젝트 우수상을 받았습니다.

다른 사람의 서재를 방문할 때는 그 공간에 배치된 에셋 목록을 서버에서 받아 Unity가 복원하도록 연결했습니다. [공개 공간의 에셋 로딩 구현 기록](https://github.com/beshurl/DotShelf/blob/master/docs/study/2026-05-13-feat-unity-remote-asset-cache.md)

</details>

<details>
<summary><b>도로교통 AI 변호사 · 서로 다른 질문에 같은 조항이 나오는 문제</b></summary>

위반 유형이 다른 질문에도 신호위반 조항이 반복돼 유형별 학습 사례 수를 세고 편중된 표본을 조정했습니다. 팀원과 Polyglot-Ko를 QLoRA로 미세조정했고, 팀은 FAISS로 찾은 조문과 사례를 질문에 함께 전달했습니다. 답변을 검토할 때는 기준 답변과의 토큰 일치도와 실제 조문의 내용이 맞는지를 따로 살폈습니다. [데이터 구성과 모델 학습 기록](https://github.com/beshurl/traffic-lawyer-llm)

</details>

## 주로 사용하는 기술

| 분야 | 프로젝트에서 사용한 기술 |
| --- | --- |
| AI 서비스 | Python · FastAPI · LangGraph · MCP · QLoRA · FAISS |
| 웹과 데이터 | TypeScript · React · Next.js · Java · Spring Boot · PostgreSQL · Redis |
| 배포와 운영 | Docker · Kubernetes · Argo CD · GitHub Actions |
| 3D 클라이언트 | C# · Unity |
