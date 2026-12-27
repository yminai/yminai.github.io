# 김영민 | AI Engineer

**AI Agent · Agentic RAG · Applied AI · AX Transformation**

**동원산업 DT본부 AX팀** | 2021.12 ~ 현재  
**단국대학교** | 응용통계학 석사 · 인공지능융합학과 박사과정

경력기술서 웹페이지: **https://yminai.github.io**

동원그룹 지주사에서 **약 5년간** 제조·유통·건설·재무·영업 담당자들과 협업하며 **20건 이상의 AI 과제를 개발**했습니다. 현업 인터뷰로 업무의 판단 기준을 파악하고, AI 아키텍처 설계부터 모델·서비스 개발, 사내 시스템 연동, 배포와 운영까지 맡았습니다.

현재는 **AI Agent와 Agentic RAG**로 사내 업무를 자동화하고, 계열사 AX 전환 컨설팅과 그룹 AI 성과관리·개발 거버넌스 구축을 담당하고 있습니다.

박사과정에서는 텍스트와 3D 장면을 바탕으로 사람의 움직임을 생성하는 **Diffusion 모델**을 연구하고 있습니다. **국제학술지 논문 총 3편** 중 2편을 공저자로 게재했고, 참조 동작의 스타일과 장면 상호작용을 함께 평가한 **StyleHSI**를 제1저자로 **IEEE Access에 투고**했습니다.

## 주요 성과 | Key Achievements

| 분야 | 주요 성과 |
| --- | --- |
| Agentic RAG | 경영진단 Hub로 15개 사업장·12개 항목의 진단과 결과 통보를 자동화해 **연간 15,000시간 절감** |
| AI Agent | 건설 견적 검색·산출·문서 생성을 자동화해 견적서 작성 시간 **약 2주 → 약 30분** |
| AI 서비스 개발 | Tech Track Leader로 GEO Radar의 데이터 수집·LLM 분석, 대시보드, AWS 배포까지 **전 과정 직접 구축** |
| AX Transformation | 그룹 **AI 직원 과제 약 120개 발굴에 기여**하고 8대 메가 프로세스 기반 성과관리 체계 구축 |
| Vision AI | **산업용 비전검사 모델 개발 및 공장 적용**. YOLOv8 기반 객체 탐지와 세그멘테이션, 이상 탐지 모델 개발, 산업용 카메라·PLC 연동. Transformer 기반 DETR과 SAM 3 적용 검토 |
| AI Research | **국제학술지 논문 3편** (공저자 게재 2편 · IEEE Access 제1저자 투고 1편). **StyleHSI**에서 3D 장면과의 상호작용을 유지하며 참조 동작의 스타일을 전이하는 Style Adapter 설계 (Diffusion 기반 Text-to-Motion Generation) |

## 핵심 기술 | Technical Skills

| Category | Technologies |
| --- | --- |
| **Languages** | Python, SQL, JavaScript |
| **LLM & AI Agent** | LangGraph, LangChain, Azure OpenAI, OpenAI SDK, Dify |
| **Agent Orchestration** | StateGraph, Tool Calling, Conditional Routing, Human-in-the-Loop, Checkpointing |
| **Retrieval & RAG** | Agentic RAG, GraphRAG, Hybrid Search, BM25, RRF, Reranker, Query Rewriting |
| **Knowledge Engineering** | Chunk-based Graph, Semantic Chunking, Metadata Filtering, Domain Dictionary |
| **Evaluation** | RAGAS, LLM-as-a-Judge, Grounding, Citation Verification |
| **Backend & Data** | FastAPI, PostgreSQL, pgvector, SQLAlchemy, pandas, PyArrow |
| **Infrastructure** | AWS EC2, Docker, Nginx, GitLab CI/CD |
| **Computer Vision** | PyTorch, YOLOv8, OpenCV, OCR, VLM |
| **AI Research** | Transformer, Diffusion Models, Motion Generation, Style Transfer |

## 1. AI Agent·Agentic RAG 개발

### 1-1. 경영진단 Hub | 사업장 진단 및 시정조치 자동화

`2026` · AI 아키텍처 설계, 판정 엔진 및 AI Agent 개발

> **15개 사업장·12개 진단 항목**의 판정과 결과 통보를 자동화하고 시정조치 등록을 시스템화해 **연간 15,000시간을 절감**했습니다.

#### AI Agent Architecture

- **판정과 설명의 역할 분리** — 사업장마다 동일한 기준으로 진단하도록 Databricks 판정 기준을 Python으로 이관했습니다. SAP·MES·POP 데이터로 위험도와 차이 금액을 산출하고, LLM은 판정 로그를 조회해 이유를 설명하도록 설계했습니다.
- **질문별 도구 선택** — 점수 집계, 생산오더별 판정 근거 추적, 실행 결과 비교 함수를 Docstring 기반 `@tool`로 정의했습니다. LangGraph에서 `bind_tools`와 `ToolNode`를 연결해 질문에 맞는 도구를 호출하도록 구현했습니다.
- **조회 범위와 승인 관리** — `InjectedState`로 화면에서 선택한 실행과 기준 버전을 전달하고 SQLite 체크포인트에 대화 상태를 저장했습니다. 기준 변경 시 `interrupt`로 실행을 멈추고 담당자 승인 후 적용했습니다.
- **사업장 후속 조치** — 월별 리포트와 이상 내역을 담당자에게 메일로 보내고, 사업장 담당자가 시정조치 결과를 등록할 수 있도록 구현했습니다.

#### Retrieval & GraphRAG

- **사례 단위 청킹** — 한 이슈의 지적 사항과 개선 계획이 여러 슬라이드에 흩어져 있어 VLM으로 PPT 이미지와 원문을 함께 분석했습니다. 같은 이슈를 사례 단위로 묶고 원본 페이지를 연결해 **1,076건을 색인**했습니다.
- **Dual Embedding** — 과거 사례의 현상·원인·금액과 재발 시 예상되는 진단 신호를 `text-embedding-3-large`로 각각 임베딩했습니다.
- **Hybrid Search** — 한글 문자 2-gram 기반 BM25와 벡터 검색 결과를 RRF로 통합하고, 사업장·시기·리스크 영역을 기준으로 후보를 필터링했습니다.
- **GraphRAG** — 공통 개체를 언급한 사례 청크끼리 연결한 **Chunk-based Graph**를 구축했습니다. 최초 검색에서 놓칠 수 있는 근거까지 검토하도록 이웃 청크를 검색 후보에 추가했습니다.

#### Evaluation & Reliability

- **근거 채점과 재검색** — 검증 단계를 빠짐없이 거치도록 LangGraph에 검색·채점·응답·검증 순서를 정의했습니다. 근거가 부족하면 검색어를 다시 작성하고 조건을 완화해 한 번 더 검색했습니다.
- **검색·답변 평가** — RAGAS로 검색 결과의 관련도와 답변의 근거 충실도를 평가했습니다. 문장별 출처를 표시하고 근거와 일치하지 않는 문장만 수정하거나 제외했습니다.
- **수치 정합성 검증** — Python 판정 결과를 Databricks Gold 정본과 건별로 대조했습니다. 답변에 포함된 수치는 코드로 원문이나 도구 실행 결과와 다시 대조했습니다.

### 1-2. 건설 견적 AI Agent | 도메인 특화 Agentic RAG

`2025~현재` · AI Agent 설계·개발, 후속 적산 자동화 PM

> 공종별 과거 견적 선별부터 금액 계산과 Excel 생성까지 자동화해 **견적서 작성 시간을 약 2주에서 약 30분으로 단축**했습니다.

#### Domain-specific Retrieval

- **현장 용어 표준화** — 같은 공종을 ‘철근콘크리트공사’, ‘철콘’ 등으로 다르게 표기해 검색에서 누락되거나 잘못 연결되는 문제를 분석했습니다. 현장별 표현과 약칭을 수집해 **건설 공종 용어 사전**을 직접 구축했습니다.
- **적용 가능한 내역 선별** — 공종 코드와 작업 유형으로 검색 범위를 좁히고, Hybrid Search로 찾은 후보를 Reranker로 재정렬했습니다. 규격·단위·작업 범위를 대조해 신규 견적에 사용할 내역을 선별했습니다.

#### Agent Orchestration

- **공종별 상태 관리** — LangGraph `StateGraph`에 공종별 검색 조건, 후보 내역, 검증 결과와 계산 결과를 저장해 각 단계에서 다음 작업을 결정했습니다.
- **계산 도구 연동** — 기존 견적 산출 기준을 일관되게 적용하기 위해 Python 계산 모듈을 Docstring 기반 호출 도구로 등록하고, 계산 결과를 Excel 견적서로 출력했습니다.

#### Project Management

- 후속 적산 자동화 PM을 맡아 현업 요구사항을 구체화하고 외부 개발사와 구현 범위를 조율했습니다. 시스템 설계와 기술 검토를 담당했습니다.

### 1-3. 동원GPT | Enterprise RAG 및 GraphRAG

`2024~2025` · RAG 파이프라인 개발, 검색 아키텍처 설계, ERP·SAP 연계 PoC

> 계열사 임직원이 자연어로 사내 문서를 검색하고 답변의 근거를 확인할 수 있는 질의응답 서비스를 개발했습니다.

#### Enterprise RAG

- **검색 파이프라인** — 업무 용어의 정확한 일치와 표현이 다른 유사 문서를 함께 찾기 위해 키워드 검색과 벡터 기반 Semantic Search를 결합했습니다. Reranker로 질문과 후보 문서를 다시 비교해 순위를 조정했습니다.
- **업무시스템 연계** — ERP·SAP 연계 PoC를 통해 업무 데이터와 사내 문서를 함께 조회하는 방식을 검증했습니다.

#### GraphRAG

- **청크 간 관계 설계** — 한 질문에 필요한 근거가 여러 문서에 흩어진 경우를 다루기 위해 원문 청크를 노드로 정의하고, 같은 개체를 언급하는 청크끼리 연결하는 **Chunk-based Graph**를 설계했습니다.
- **검색 후보 확장 및 검증** — 초기 검색 결과에서 이웃 청크를 탐색해 후보를 확장하고, 질문에 필요한 근거를 함께 찾을 수 있는지 동원GPT 등 사내 데이터로 검증했습니다.

### 1-4. GEO Radar | 생성형 AI 검색 분석 시스템 및 웹사이트 GEO 최적화

`2026` · Tech Track Leader, 그룹 GEO 프로젝트 리딩, 시스템 설계·개발·운영

> 생성형 AI 검색에서 동원 브랜드의 노출과 인용을 측정하는 시스템을 **직접 설계·개발**하고, 측정에 그치지 않고 **그룹 웹사이트의 기술 개선**까지 이끌었습니다.

| 기술 영역 | 직접 구현한 내용 |
| --- | --- |
| **Data Acquisition** | 브랜드·제품·산업별 질문 세트를 구성하고 OpenAI Web Search, SerpAPI, Perplexity API로 ChatGPT·Gemini·Google AI 검색·Perplexity의 답변과 인용 출처를 매일 자동 수집. 채널별 추이를 비교할 수 있도록 측정 모델과 판정 모델을 분리 |
| **Consumer Intelligence** | 네이버 데이터랩의 키워드별 검색량 추이로 소비자 관심 주제를 파악하고 콘텐츠 기획에 사용할 질문 후보 발굴 |
| **LLM Evaluation** | Python과 Azure OpenAI·OpenAI SDK로 수집·판정 절차를 제어. 문자열 매칭으로 판단하기 어려운 브랜드 언급과 인용은 LLM-as-a-Judge로 판정 |
| **GEO Metrics** | Query Coverage(질문별 결과 확보 범위), Answer Inclusion Rate(AI 답변 내 브랜드 포함률), Share of Citation(출처 인용 점유율), Prompt Penetration Rate(프롬프트별 브랜드 노출률) 정의 |
| **Content Agent** | LangGraph로 콘텐츠 기획·초안 생성·검수 흐름을 구성. LLM이 검색 수요와 콘텐츠 가이드라인을 반영해 초안을 작성하고 담당자가 직접 편집·검토할 수 있도록 구현 |
| **Backend** | FastAPI로 API를 구현하고 PostgreSQL의 JSONB에 판정 결과와 이력을 저장. 동일한 응답의 재판정을 줄이기 위해 캐시 적용 |
| **Dashboard** | Vue 3와 ApexCharts로 브랜드별·채널별·기간별 노출 및 인용 성과 시각화 |
| **Infrastructure** | AWS EC2와 Nginx로 운영 환경을 구성하고 GitLab CI/CD로 배포 |

#### 웹사이트 GEO 최적화 및 성과

- **크롤링 환경 정비** — AI 검색엔진이 그룹 홈페이지 구조를 파악하도록 약 1,753개 URL의 XML Sitemap을 구축하고 robots.txt와 연계했습니다. AI 크롤러 10종의 접근과 정상 응답을 검증했습니다.
- **기업 정보 구조화** — Organization·WebSite JSON-LD, 301 Redirect, hreflang을 적용하고 미디어 영역에 매거진룸을 신설해 콘텐츠 구조를 개선했습니다.
- **성과 측정** — 그룹 홈페이지 오픈 후 GEO Radar로 노출과 인용을 추적해, 동원F&B 매거진 콘텐츠 인용이 **전주 대비 12회에서 27회로 증가**한 것을 확인했습니다.

### 1-5. 웹 리서치·Document AI·현업 업무 Agent

| Agent | 직접 개발한 내용 |
| --- | --- |
| **웹 리서치 Agent** | 조사 주제에 맞춰 여러 웹 출처를 검색하고, 핵심 정보와 출처를 취합해 조사 결과로 정리 |
| **OCR Agent** | 이미지 전처리, OCR, 후처리 파이프라인을 FastAPI·Docker 기반 공통 API로 배포해 계열사 업무시스템에서 재사용하도록 구현 |
| **현업 업무 Agent** | Dify 기반 업무 Agent와 경영조정실 성과관리 AI Agent를 개발하고 현업에 배포 |

## 2. 그룹 AX 전환 | Enterprise AX Transformation

### 2-1. 그룹사 AX 전환 컨설팅

`2026` · 계열사 업무 분석 및 AI 과제 발굴

> 계열사 현업과 AI 적용 범위와 우선순위를 정해 **그룹 AI 직원 과제 약 120개 발굴에 기여**했습니다.

- **업무 분석** — 제조·유통·건설·재무·영업 담당자를 인터뷰해 반복 작업과 병목을 찾고, 업무별 입력 자료와 판단 기준을 정리했습니다.
- **타당성 검토** — 필요한 데이터 확보 가능성, 기존 시스템 연계 방식, 예상 절감시간을 검토하고 현업과 적용 범위를 조율했습니다.
- **그룹 적용** — 그룹이 **6개 계열사에 배치한 1기 AI 직원** 중 제가 개발한 건설 견적 AI Agent가 대표 사례로 소개됐습니다. [매일경제 보도, 2026.06.21](https://www.mk.co.kr/news/it/12079141)

### 2-2. AI Agent 성과관리 체계 구축

`2026` · 그룹 업무 분류 및 성과 측정 기준 설계

- **8대 메가 프로세스** — 재무, 영업·마케팅, 유통·물류, 생산·품질, R&D, 경영지원, 전략기획, IT로 그룹 업무를 분류하고 AI Agent가 맡을 수 있는 세부 업무 단위(Lv.2 Agent Process)로 구체화했습니다.
- **성과 측정** — 계열사별 과제를 같은 기준으로 점검할 수 있도록 Agent의 역할, 수행 업무, 적용 범위와 연간 절감시간 등 성과 지표를 정의했습니다.

### 2-3. AI 개발 거버넌스 및 공통 플랫폼 설계

`2026` · 바이브코딩 도입 기준 수립, LLM 및 사내 데이터 연계 표준 설계

- **Claude Code·AWS Kiro** — 그룹 공통 개발 지침과 재사용 가능한 LLM Skill을 설계하고, GitLab·AWS 개발 환경에 자동 코드 리뷰와 보안 점검 절차를 연결했습니다.
- **LLM Gateway** — DA Studio의 업무 Agent가 동원GPT 모델을 표준 API로 호출하도록 설계했습니다. 프롬프트·컨텍스트·출력 규격을 정하고 모델 라우팅, 캐싱, 접근 권한, 감사 로그, 개인정보 필터링, 사용량·비용 집계와 품질 평가 기준을 정의했습니다.
- **Data Harness** — 계열사 담당자와 Agent가 필요한 사내 데이터를 찾아 활용하도록 SAP Zero Copy 연계와 DAP 데이터 카탈로그를 활용하는 구조를 설계했습니다.

## 3. 수요예측·Vision AI

### 3-1. 식자재 수요예측

식자재 수요예측 모델을 적용하는 품목을 **약 2,500개에서 11,000개로 확대**했습니다.

### 3-2. 산업용 비전검사 모델 개발 및 공장 적용

- **모델 개발** — PyTorch·YOLOv8·OpenCV로 제조 현장의 객체 탐지, 세그멘테이션, 이상 탐지 모델을 개발했습니다. Transformer 기반 객체 탐지 모델 DETR과 SAM 3의 적용 가능성도 검토했습니다.
- **설비 연동** — 산업용 카메라와 라인스캔 카메라, 조명, 렌즈를 구성했습니다. PLC I/O를 연동해 촬영부터 AI 추론과 검사 결과 전송까지 현장에 적용했습니다.
- **품질 판정** — 이미지 기반 참치 등급판정 모델의 **정확도를 약 80%에서 95%로 개선**했습니다.

## 4. 박사과정 연구 및 논문 | AI Research & Publications

**단국대학교 인공지능융합학과 박사과정**

**Research Interests** · Generative AI, Diffusion Models, Human-Scene Interaction, Motion Generation, GraphRAG

### 4-1. StyleHSI | Scene-Aware Text-to-Motion Generation

**StyleHSI: Motion Style Transfer for Human-Scene Interaction Motion Generation**  
제1저자 · **IEEE Access 투고**

> 텍스트 지시에 맞춰 사람이 3D 장면과 상호작용하는 동작을 생성하면서, 참조 모션의 자세·속도·리듬을 전이하는 방법을 연구했습니다.

- **연구 문제 및 실험 설계** — 선행연구를 분석하고 참조 스타일을 얼마나 잘 재현하는지, 장면 접촉과 충돌 회피가 함께 유지되는지 각각 측정하도록 비교 실험을 설계했습니다.
- **모델 설계 및 학습** — 사전학습한 AffordMotion Diffusion 백본을 동결하고 각 Transformer 층에 Style Adapter를 설계했습니다. Motion-only Attention Mask와 prior-preservation loss를 적용해 스타일 추출기와 어댑터 등 **추가 모듈 7.85M 파라미터**를 학습했습니다.
- **정량 평가** — HUMANISE·PerMo에서 측정한 스타일 인식 정확도는 참조 모션을 입력한 StyleHSI가 **62.1%**, 텍스트로 스타일을 지정한 비교 모델이 최고 **29.2%**로 나타났습니다. StyleHSI의 장면 접촉 점수는 **0.957**, 비충돌 점수는 **0.997**이었습니다.

### 4-2. 국제학술지 논문 총 3편 | 게재 2편 · 투고 1편

| 학술지 | 저자 역할 | 상태 |
| --- | --- | --- |
| **IEEE Access** | 제1저자 · StyleHSI | 투고 |
| **Frontiers in Pharmacology** | 공저자 | 게재 |
| **Applied Sciences** | 공저자 | 게재 |
