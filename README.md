# 김영민 | AI·LLM 엔지니어

**동원산업 DT본부 AX팀** · 2021.12~현재  
**단국대학교** · 응용통계학 석사 · 인공지능융합학과 박사과정

경력기술서 웹페이지: **https://yminai.github.io**

동원그룹 지주사 DT 조직에서 **AI Agent와 Agentic RAG를 직접 설계·개발**했습니다. 사내 문서와 ERP 데이터를 검색해 진단 근거 조회, 견적 계산, 문서 생성까지 연결했습니다.

## 1. AI Agent·Agentic RAG 개발

### 핵심 기술 역량

| 영역 | 기술 및 구현 경험 |
| --- | --- |
| LangGraph 기반 Agent | **Python, LangGraph, LangChain, Azure OpenAI**. Docstring 기반 `@tool`, `bind_tools`, `ToolNode`로 업무 도구를 연결하고 `InjectedState`로 조회 맥락을 전달. 조건 분기, 재시도 상한, `interrupt` 기반 승인, SQLite 체크포인트 적용 |
| 자체 Agent 워크플로 | **Python, OpenAI Python SDK, PostgreSQL·JSONB**. 코드 기반 실행 순서, JSON 라우팅, 재시도, 부분 실패 처리, 판정 캐시 및 담당자 검토 구현 |
| 검색·응답 검증 | **Hybrid Search, BM25, 한글 문자 2-gram, PostgreSQL·pgvector, RRF, Reranker**. 용어 사전, 메타데이터 필터링, 근거 채점, 조건부 재검색, 문장별 출처 인용, Python 기반 수치 검증 |
| GraphRAG | **Knowledge Graph, SBERT, GCN, 대조 학습**. 청크 간 관계와 이웃 청크의 맥락을 벡터 검색에 반영 |
| 서비스·데이터 처리 | **FastAPI, SQLAlchemy, pandas, PyArrow·Parquet, Docker Compose, Nginx, SSE**. 사내 SSO, 메일 API, Databricks 연동 및 VLM·LibreOffice·PyMuPDF 기반 문서 처리 |

### 1-1. 경영진단 Hub | 사업장 진단 및 시정조치 자동화

`2026` · 판정 엔진, Tool Calling Agent, Agentic RAG 설계·개발

> 경영진단실이 사업장 데이터를 기반으로 이상 내역을 진단·통보하고, 사업장 담당자가 시정조치 결과를 등록하는 시스템입니다.

- **경영진단 업무 자동화** — SAP·MES·POP 데이터로 **15개 사업장·12개 항목**을 자동 판정하고, 결과 메일 통보와 시정조치 등록까지 시스템화해 **연간 15,000시간을 절감**했습니다.
- **판정 엔진과 결과 질의 Agent** — Databricks 판정 기준을 Python으로 이관하고 Gold 정본과 건 단위로 대조했습니다. Docstring 기반 Tool Calling으로 점수 집계, 판정 근거 추적, 실행 결과 비교를 제공했습니다. 답변 수치는 코드로 검증하고, 기준 변경은 LangGraph `interrupt`를 통해 담당자 승인 후 적용하도록 구성했습니다.
- **과거 사례 검색용 Agentic RAG** — VLM으로 PPT 이미지와 원문을 분석해 출처가 있는 **과거 진단 사례 1,076건**을 색인했습니다. `text-embedding-3-large`로 사례 내용과 재발 신호를 각각 임베딩하고, **BM25·벡터 검색 → RRF 통합 → 근거 채점 → 조건부 재검색 → 출처 인용·검증** 흐름을 구현했습니다.

### 1-2. 건설 견적 AI Agent | 공종별 과거 견적 선별 및 Excel 생성

`2025~현재` · Agentic RAG 직접 설계·개발, 후속 적산 자동화 PM

> 새 공사의 각 공종에 적용할 수 있는 과거 내역을 찾아 금액을 계산하고 Excel 견적서로 생성하는 서비스입니다.

- **공종별 검색 품질 개선** — ‘철근콘크리트공사’, ‘철콘’ 등 현장마다 다른 표현과 약칭을 모아 **건설 공종 용어 사전**을 직접 구축했습니다. Hybrid Search와 Reranker로 신규 견적의 공종별로 적용 가능한 과거 내역을 선별했습니다.
- **견적서 생성 자동화** — 기존 Python 계산 모듈을 Docstring 기반 호출 도구로 연동하고, LangGraph로 검색부터 계산·Excel 생성까지 구현했습니다. **견적서 작성 시간을 약 2주에서 약 30분으로 단축**했습니다.
- **후속 적산 자동화** — 외부 개발사 PM으로 요구사항 분석, 설계 및 기술 지원을 수행했습니다.

### 1-3. 동원GPT | 계열사 지식검색 및 GraphRAG

`2024~2025` · RAG 개발, ERP·SAP 연계 PoC, GraphRAG 설계·검증

> 계열사 임직원의 자연어 업무 질문에 사내 문서와 ERP·SAP 데이터를 활용해 답변하는 서비스입니다.

- **사내 지식검색 설계** — ERP·SAP 연계 PoC를 수행하고 키워드·벡터 검색과 Reranker를 결합한 검색 파이프라인을 설계했습니다.
- **GraphRAG 설계 및 검증** — Knowledge Graph 연구를 바탕으로 SBERT 임베딩의 코사인 유사도로 청크를 연결하고, 대조 학습을 적용한 GCN으로 이웃 청크의 정보를 반영했습니다. **동원GPT 등 사내 데이터**에서 검색 방식을 실험하고 검증했습니다.

### 1-4. GEO Radar | 생성형 AI 검색 측정 및 콘텐츠 개선 Agent

`2026` · 그룹 GEO 프로젝트 리딩, 서비스 직접 설계·개발 및 배포

> 생성형 AI 검색에서 자사 브랜드의 언급과 인용을 정기적으로 측정하고, 결과를 질문 발굴과 콘텐츠 개선에 활용하는 서비스입니다.

- **다채널 검색 측정** — SerpAPI, OpenAI Responses API 웹 검색, Perplexity API로 ChatGPT·Perplexity·Google AI 검색·네이버의 응답이나 검색 결과를 수집했습니다. 네이버 데이터랩으로 검색어를 조사하고 `httpx`로 인용 페이지를 확인했습니다. 판정용 모델과 측정 대상 프로필을 분리해 시계열 측정 조건을 관리했습니다.
- **Python 기반 Agent 오케스트레이션 직접 구현** — 수집, 언급·감정 판정, 채널 정리, 중복 콘텐츠 병합을 Python 함수로 연결했습니다. 백그라운드 실행, 진행률 표시, 재시도, 부분 실패 처리를 구현하고, OpenAI Python SDK로 사내 Azure OpenAI를 호출했습니다.
- **LLM-as-a-Judge와 판정 캐시** — 브랜드 언급·감정·인용 결과를 JSON으로 구조화하고 PostgreSQL·JSONB에 저장했습니다. 동일 답변은 판정 캐시를 재사용했습니다. 인용 검색은 키워드 매칭을 먼저 수행하고, 결과가 없으면 LLM으로 검색 표현을 바꿔 다시 찾도록 구현했습니다.
- **콘텐츠 편집 Agent** — **Router → Planner → Editor → Guard**로 편집 단계를 나누고, 생성 결과를 별도 검수 단계에서 확인했습니다. 요청 범위를 벗어난 수정은 되돌리고, 질문·별칭·경쟁사·콘텐츠 후보는 담당자 검토 후 등록하도록 구성했습니다.
- **배포 및 성과** — Vue 3·Element Plus·ApexCharts로 화면을 개발하고, FastAPI와 OIDC 인증·역할 권한을 연동했습니다. AWS EC2·Nginx·GitLab CI/CD로 배포하고 systemd 타이머로 매일 측정을 자동화했습니다. 계열사 웹사이트의 크롤링·인덱싱·구조화 데이터 개선을 주도해 **브랜드 포함 자사 인용률을 8.93%에서 26.79%로 개선**했습니다.

### 1-5. 추가 개발 Agent | 리서치·OCR·현업 업무 지원

| Agent | 직접 개발한 내용 |
| --- | --- |
| **웹 리서치 Agent** | 웹에서 주제 관련 정보를 검색·수집하고, 여러 출처의 내용을 취합해 리서치 결과로 정리하는 Agent를 개발했습니다. |
| **OCR Agent / 그룹 공통 Document AI** | 이미지 전처리, OCR, 후처리 파이프라인을 개발했습니다. FastAPI·Docker 기반 공통 API로 배포해 계열사 업무시스템에서 재사용할 수 있도록 했습니다. |
| **현업 업무 Agent** | Dify 기반 업무 Agent와 경영조정실 성과관리 AI Agent를 개발하고 현업에 배포했습니다. |

## 2. 수요예측·제조 Vision AI

- **식자재 수요예측** — 현업의 식자재 수요 판단을 지원하는 예측 과제를 수행해 **적용 품목을 약 2,500개에서 11,000개로 확대**했습니다.
- **참치 등급판정** — 이미지 기반 등급판정 모델의 **정확도를 약 80%에서 95%로 개선**했습니다.
- **제조 비전검사** — PyTorch·YOLOv8·OpenCV 기반 객체 탐지, 세그멘테이션, 이상 탐지 모델을 개발했습니다. 산업용 카메라, 라인스캔, 조명, 렌즈 구성부터 PLC I/O 연동까지 수행해 촬영, AI 추론, 검사 결과 전송을 현장에 적용했습니다.
- **Vision AI 관련 기술** — Transformer 기반 Detection, SAM 3, Vision-Language Model(VLM). VLM은 경영진단 PPT의 슬라이드 이미지와 원문을 통합 분석하는 데 적용했습니다.

## 3. 박사과정 연구 및 논문

### StyleHSI | Scene-Aware Text-to-Motion Generation

**StyleHSI: Motion Style Transfer for Human-Scene Interaction Motion Generation** · **제1저자 · IEEE Access 투고 원고**

> 텍스트로 지정한 동작을 3D 실내 장면과 상호작용하도록 생성하면서, 참조 모션의 자세·속도·리듬을 전이하는 연구입니다.

- **Reference-Based Motion Style Transfer** — 사전학습된 AffordMotion Diffusion 백본을 동결하고, 각 Transformer 층에 Style Adapter를 설계했습니다. Motion-only Attention Mask와 prior-preservation loss를 적용하고, 스타일 추출기와 어댑터 등 **추가 모듈 7.85M 파라미터**를 학습했습니다.
- **실험 결과** — HUMANISE·PerMo 평가에서 스타일 인식 정확도 **62.1%**를 기록했습니다. 텍스트로 스타일을 지정한 비교 모델의 최고치는 **29.2%**였습니다. 장면 접촉 점수는 **0.957**, 비충돌 점수는 **0.997**이었습니다.

### 게재 논문

- **SCI급 국제학술지 논문 2편 게재** — *Frontiers in Pharmacology*, *Applied Sciences*
