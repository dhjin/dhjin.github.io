---
title: "Palantir Foundry 해부: 온톨로지, 데이터 파이프라인, 거버넌스, 그리고 AIP까지"
date: 2026-12-12 11:30:00 +0000
categories:
- Data Engineering
- Data Architecture
tags:
- Palantir Foundry
- Ontology
- Data Governance
- Data Lineage
- AIP
- Semantic Layer
- Data Catalog
- Data Pipeline
---

온톨로지와 데이터 거버넌스에 관심을 갖고 현대 데이터 스택을 다루다 보면 거의 반드시 **Palantir Foundry**라는 이름과 마주치게 된다. 누군가는 이를 "초고가 엔터프라이즈 데이터 플랫폼"이라고 부르고, 누군가는 "데이터 카탈로그와 시맨틱 레이어를 합쳐 놓은 것"이라고 설명하며, 최근에는 "기업용 LLM 에이전트 플랫폼(AIP)의 기반"으로 언급한다.

하지만 데이터 엔지니어 관점에서 아키텍처를 뜯어보면 Foundry는 Snowflake나 Databricks 같은 클라우드 데이터 웨어하우스·레이크하우스와도, dbt나 DataHub 같은 단위 도구와도 결이 다르다. Foundry의 정체성은 분석용 데이터 저장소가 아니라 **데이터 통합 → 도메인 모델링(온톨로지) → 운영 앱·AI 실행 → 원천 시스템 반영(Writeback)을 하나의 권한·계보 체계로 묶은 수직 통합형 운영 데이터 플랫폼**에 가깝다.

이 글에서는 공개된 Palantir 공식 문서와 기술 자료를 바탕으로 Foundry의 구조, 핵심인 온톨로지(Object/Link/Action/Function), 파이프라인과 데이터 브랜칭, 리니지 기반 거버넌스, 그리고 온톨로지 위에서 동작하는 AIP를 정리한다. 마지막으로 시맨틱 레이어·데이터 카탈로그와의 차이, 엔지니어 관점의 강점과 한계, 대표적인 실제 사례까지 살펴본다.

---

## 1. Palantir Foundry란 무엇인가

일반적인 모던 데이터 스택(Modern Data Stack)에서는 역할을 잘게 쪼개 조합한다. 수집은 Airbyte나 Kafka, 저장·연산은 Iceberg·Spark·웨어하우스, 변환은 [dbt](/data%20engineering/analytics/2026/04/26/why-dbt/), 오케스트레이션은 Airflow, 메타데이터는 DataHub/Atlan, 시각화는 Superset/Tableau가 맡고, 실제 업무 화면과 상태 변경은 별도의 백엔드 애플리케이션이 담당한다.

Foundry는 이 분절된 계층을 하나의 플랫폼 런타임 안에 수직 통합한다. Palantir는 이를 흔히 **"현대 기업을 위한 운영체제(Operating System for the Modern Enterprise)"**라고 표현한다.

```
┌────────────────────────────────────────────────────────────────────┐
│  Applications & AI (Workshop, Quiver, OSDK, AIP Logic / Agents)    │
│  ─ 운영 화면, 분석 대시보드, LLM 에이전트, 외부 앱 연동            │
├────────────────────────────────────────────────────────────────────┤
│  Palantir Ontology (Semantic · Kinetic · Dynamic)                  │
│  ─ Object Types, Link Types, Interfaces, Action Types, Functions   │
├────────────────────────────────────────────────────────────────────┤
│  Data Transformation & Storage (Pipeline Builder, Code Repos)      │
│  ─ Spark/Flink 연산, 데이터 브랜칭, 트랜잭션, 품질 검증            │
├────────────────────────────────────────────────────────────────────┤
│  Data Connection & Virtual Tables                                  │
│  ─ 배치/스트리밍 수집, 외부 레이크하우스 제로카피(Zero-copy) 연동  │
└────────────────────────────────────────────────────────────────────┘
      ▲  Cross-cutting Runtime: Data Lineage · Markings ·            │
      │  Restricted Views · Checkpoints · Audit Log                  │
      └─────────────────── Action Writeback / Webhooks ──────────────┘
```

여기서 눈여겨볼 점은 두 가지다.

1. **거버넌스가 별도 도구가 아니라 런타임에 횡단으로 깔린다.** 리니지(Data Lineage)와 보안 정책(Markings, Restricted Views)이 파이프라인에서 온톨로지, 운영 앱, AI 에이전트까지 끊기지 않고 이어진다.
2. **화살표가 단방향이 아니다.** 기존 BI 스택이 `원천 → 분석 → 대시보드(읽기 전용)`에서 끝난다면, Foundry는 온톨로지의 **Action**을 통해 사람의 의사결정이나 AI의 제안을 다시 상태 변경과 외부 시스템(ERP, CRM 등)으로 되돌리는 **폐루프(Closed-loop)**를 전제로 설계되었다.

---

## 2. 핵심 엔진: Foundry 온톨로지 (Ontology)

이전 글([What Is an Ontology?](/computer%20science/knowledge%20representation/2026/11/25/what-is-ontology/))에서 다룬 컴퓨터 과학·시맨틱 웹의 형식 온톨로지(RDF/OWL)는 기술 논리(Description Logic)와 열린 세계 가정(OWA)을 바탕으로 트리플에서 새로운 사실을 자동 추론하는 데 초점을 둔다.

반면 **Palantir Foundry의 온톨로지**는 학술적 추론 엔진이라기보다 **조직의 현실을 데이터·규칙·행동 단위로 옮겨 놓은 운영형 디지털 트윈(Operational Digital Twin)**이다. 공식 문서에서는 이를 크게 **시맨틱(Semantic) 계층**(무엇이 존재하는가)과 **키네틱(Kinetic) 계층**(어떻게 변화하고 동작하는가), 그리고 그 위에서 모델·AI가 결합되는 **동적(Dynamic) 계층**으로 설명한다.

```
                    [ Semantic Layer: 명사 ]
   ┌──────────────────┐   Link Type (1:N)   ┌──────────────────┐
   │ Object: Supplier ├────────────────────►│ Object: Order    │
   └──────────────────┘                     └────────┬─────────┘
                                                     │ implements
                                                     ▼
                                            ┌──────────────────┐
                                            │ Interface: Asset │
                                            └────────┬─────────┘
   ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─
                    [ Kinetic Layer: 동사 ]          ▼
   ┌──────────────────┐   validates/runs    ┌──────────────────┐
   │ Function (TS/Py) ├────────────────────►│ Action: Reroute  │
   └──────────────────┘                     └────────┬─────────┘
                                                     │ writeback
                                                     ▼
                                            Ontology Edit + ERP Webhook
```

### 1) Object Types와 Properties (그리고 Interfaces)
- **Object Type**은 `Aircraft`, `Plant`, `CustomerOrder`, `Patient` 같은 실제 업무 개체의 스키마 정의다. 개별 레코드는 **Object(인스턴스)**가 된다.
- 물리 테이블과 일대일로만 대응하지 않는다. 여러 파이프라인을 거쳐 정제된 데이터셋, 스트림, 혹은 외부 Virtual Table의 컬럼을 속성(**Properties**)으로 매핑하고, 기본 키(Primary Key)와 메타데이터·권한 정책을 함께 묶는다.
- 대규모 운영 조회 성능을 위해 Foundry는 별도의 객체 저장·인덱싱 계층(**Object Storage v2, OSv2**)을 두어, 데이터 레이크의 배치 테이블을 저지연 검색·필터링·집계가 가능한 객체 형태로 서빙한다.
- **Interfaces**는 객체지향 프로그래밍의 인터페이스처럼 여러 Object Type이 공유하는 공통 속성·동작 계약을 정의한다. 예를 들어 `PassengerAircraft`와 `CargoAircraft`가 공통 인터페이스 `Aircraft`를 구현하면, 앱이나 함수는 구체 타입에 종속되지 않고 다형성(polymorphism) 있게 동작할 수 있다.

### 2) Link Types
- **Link Type**은 두 Object Type 사이의 관계를 명시적으로 정의한다(예: `Supplier` — *supplies* → `PurchaseOrder`, `Flight` — *operatedBy* → `Aircraft`).
- 1:1, 1:N은 외래 키(Foreign Key)로, N:N은 조인 테이블(Join Table) 기반으로 구성한다.
- 데이터 엔지니어 관점에서 중요한 효과는 **조인 경로의 중앙화**다. 앱 개발자나 분석가, AI 에이전트가 매번 물리 테이블 이름과 조인 키를 알아내 SQL을 짜는 대신, 온톨로지 그래프를 따라 탐색(traverse)한다.

### 3) Action Types (Kinetic Layer의 핵심)
- **Action Type**은 사용자나 자동화 워크플로우, AI 에이전트가 온톨로지의 상태를 **안전하게 변경**하기 위해 정의한 트랜잭션 단위다(예: `ApproveOrder`, `ReassignTechnician`, `EscalateAlert`).
- 단순한 `UPDATE` 쿼리가 아니다. 하나의 Action Type 안에는 다음 요소가 묶인다.
  - **Parameters**: 입력값 타입과 제약 조건
  - **Submission Criteria & Validation Rules**: 누가 어떤 상태의 객체에 이 액션을 실행할 수 있는지 검증
  - **Ontology Edits**: 객체 생성·수정·삭제 및 링크 변경
  - **Side Effects**: 알림 발송이나 Webhook을 통한 외부 시스템(ERP, 티켓 시스템 등) 연동
- 모든 실행은 감사 로그(Audit Log)로 남아 "누가, 언제, 어떤 근거로 어떤 객체의 상태를 바꿨는가"를 추적할 수 있다.

### 4) Functions와 OSDK
- **Functions**는 TypeScript나 Python으로 작성해 온톨로지 객체와 Object Set을 직접 입력받아 실행하는 서버리스 비즈니스 로직이다.
- 파생 지표 계산, 복잡한 Action 유효성 검사, 시뮬레이션·최적화 로직, 외부 모델 호출 등을 캡슐화해 Workshop 앱, Action, 자동화(Automate), AIP에서 재사용한다.
- 또한 **OSDK(Ontology SDK)**를 통해 Foundry 내부 UI(Workshop)뿐 아니라 외부의 React/TypeScript, Python, Java 애플리케이션에서도 타입이 보장된 방식으로 온톨로지 객체 조회와 Action 호출이 가능하다.

---

## 3. 데이터 통합과 파이프라인: 수집, 변환, 그리고 데이터 브랜칭

온톨로지가 껍데기에 그치지 않으려면 그 아래의 데이터 엔지니어링 기반이 탄탄해야 한다. Foundry의 데이터 파이프라인 계층은 크게 **연결(Data Connection)**, **변환(Pipeline Builder / Code Repositories)**, **버전 관리(Branching)**로 나뉜다.

### 1) Data Connection과 Virtual Tables
- **Data Connection**은 RDBMS, ERP(SAP 등), 오브젝트 스토리지(S3/GCS/ADLS), Kafka 스트림, SaaS API 등 이기종 원천과 연결해 배치·증분·스트리밍 동기화를 수행한다.
- 과거 Foundry는 "모든 데이터를 Foundry 스토리지 안으로 복사해야 한다"는 비판을 자주 받았다. 이를 완화하기 위해 도입된 기능이 **Virtual Tables**다.
- Virtual Tables는 Snowflake, Databricks, BigQuery, 외부 Apache Iceberg 테이블 등에 저장된 데이터를 물리적으로 복제하지 않고 Foundry에 등록해 **제로카피(Zero-copy)**로 조회·조인·변환하고, 나아가 온톨로지의 백킹 소스로도 연결할 수 있게 해 준다(지원 소스에 따라 쿼리 푸시다운 활용).

### 2) Pipeline Builder vs. Code Repositories
Foundry는 같은 데이터셋과 리니지 위에서 로우코드와 프로코드 도구를 함께 제공한다.

| 구분 | Pipeline Builder | Code Repositories |
|---|---|---|
| **방식** | 시각적 DAG 기반 로우코드/노코드 | Git 기반 프로코드 IDE (PR·코드리뷰 지원) |
| **언어/엔진** | GUI 변환 블록 (내부적으로 Spark/Flink 실행) | PySpark, SQL, Java, 경량 단일 노드 Python 등 |
| **강점** | 스키마 연산과 실제 데이터 연산을 분리해 빠른 프로토타이핑·프리뷰 | 복잡한 커스텀 로직, 단위 테스트, 외부 패키지·ML 파이프라인 통합 |
| **주 사용자** | 도메인 분석가, 데이터 엔지니어(초기 모델링) | 데이터 엔지니어, ML 엔지니어, 소프트웨어 엔지니어 |

두 도구가 만든 데이터셋은 동일한 메타데이터·리니지·보안 체계에 속하므로, Pipeline Builder로 정제한 결과를 Code Repositories의 PySpark 잡이 입력으로 받거나 그 반대로 연결하는 구성이 자연스럽다.

### 3) 데이터 브랜칭(Data Branching)과 트랜잭션
데이터 엔지니어 입장에서 Foundry의 파이프라인 설계 중 가장 인상적인 부분은 **코드뿐 아니라 데이터셋 자체에 Git식 브랜칭 모델이 내장**되어 있다는 점이다.

- Foundry의 데이터셋은 파일 변경 이력을 **트랜잭션**(`SNAPSHOT`, `APPEND`, `UPDATE`, `DELETE`)으로 관리한다.
- 새 스키마 변경이나 변환 로직을 테스트할 때 `feature/new-pricing` 같은 브랜치를 만들면, 프로덕션(`master`/`main`) 데이터셋을 건드리지 않고 격리된 브랜치에서 빌드를 돌리고 결과를 검증할 수 있다.
- 이때 수정하지 않은 상위 입력 데이터셋은 **Fallback Branch** 규칙을 통해 자동으로 `main` 브랜치의 데이터를 참조하므로, 전체 파이프라인을 복제할 필요가 없다.
- 여기에 **Data Expectations**(스키마·Null·고유성·분포 검증)와 빌드 스케줄·헬스 체크가 결합되어, 잘못된 데이터가 온톨로지나 운영 앱으로 흘러 들어가는 것을 사전에 차단한다.

오픈소스 생태계에서는 이 워크플로우를 구현하기 위해 Apache Iceberg + Project Nessie(또는 LakeFS) + dbt + Airflow + Great Expectations를 직접 엮어야 한다. Foundry는 이를 단일 플랫폼 경험으로 통합한 셈이다.

---

## 4. 계보(Lineage)와 거버넌스: 보안이 런타임에 내장된 구조

거버넌스에 관심 있는 엔지니어가 Foundry를 볼 때 가장 크게 체감하는 차이는 **"거버넌스가 문서화 계층이 아니라 실행 계층의 일부"**라는 점이다.

### 1) End-to-End Data Lineage
Foundry의 **Data Lineage**는 단순히 테이블 간 SQL 의존성 그래프에서 끝나지 않는다.

```
[원천 ERP / Virtual Table]
   └─► [Raw Dataset]
         └─► [PySpark Transform / Pipeline Builder]
               └─► [Clean Dataset] ──► [Restricted View]
                     └─► [Ontology Object Type]
                           ├─► [Workshop 운영 앱]
                           ├─► [Action Type (Writeback)]
                           └─► [AIP Agent / Logic Function]
```

상위 컬럼 하나를 바꾸거나 권한을 강화할 때, 어떤 파이프라인·온톨로지 객체·운영 앱·AI 에이전트가 영향을 받는지 한 그래프에서 영향도 분석(Impact Analysis)이 가능하다.

### 2) Markings (강제 접근 제어 + 리니지 자동 전파)
- **Markings**는 PII(개인정보), 금융 기밀, 수출 통제 데이터 같은 민감 분류를 지정하는 **강제 접근 제어(Mandatory Access Control)** 단위다.
- 역할 기반 권한(RBAC)과 별개로 **AND 조건**으로 동작한다. 데이터셋에 `PII`와 `EU_GDPR` 마킹이 동시에 붙어 있으면, 사용자는 두 마킹 권한을 *모두* 보유해야 접근할 수 있다.
- 핵심은 **리니지를 따른 자동 전파(Lineage Propagation)**다. 원천 테이블에 `PII` 마킹을 붙이면, 그 테이블을 읽어 만든 모든 하위 파이프라인 출력물·파생 모델·온톨로지 객체로 `PII` 마킹이 자동 상속된다. 누군가 복사본 테이블을 만들어 보안을 우회하는 "섀도우 데이터셋" 문제를 구조적으로 막는다.
- 또한 마킹을 실제 적용하기 전에 리니지 그래프에서 **시뮬레이션 모드**를 돌려 어떤 하위 자산과 사용자가 차단될지 미리 확인할 수 있다.

### 3) Restricted Views (행·열 단위 동적 필터링)
- Markings가 자산 단위의 굵은 잠금장치라면, **Restricted Views**는 행(Row)·열(Column) 단위의 세밀한 접근 제어(ABAC 성격)다.
- 예를 들어 `Customer` 객체 타입 전체를 열되, 한국 지사 담당자에게는 `region == 'KR'` 행만, 특정 등급 직원에게만 민감 속성이 보이도록 동적 정책을 건다.
- Restricted View는 온톨로지에 직접 백킹 소스로 연결할 수 있으며, 정책이 우회되지 않도록 일반 배치 파생 데이터셋의 입력으로 무단 복제되는 것을 제한한다.

### 4) Checkpoints (목적 기반 통제와 감사)
- **Checkpoints**는 민감 데이터 다운로드, 대량 내보내기, 특권 액션 실행 같은 고위험 행위 직전에 사용자에게 **접근 목적·사유(Justification)** 입력을 강제하는 관문이다.
- 입력된 사유는 사용자 ID, 타임스탬프, 대상 리소스·마킹 정보와 함께 감사 아티팩트로 영구 기록된다. GDPR·HIPAA·금융 규제 환경에서 "왜 이 사람이 이 레코드를 조회/반출했는가"를 사후 감사할 수 있게 만든 장치다.

---

## 5. AIP: 온톨로지 위에 올라가는 LLM과 에이전트

최근 몇 년간 Palantir가 가장 공격적으로 밀고 있는 축이 **AIP(Artificial Intelligence Platform)**다. 엔지니어 관점에서 흥미로운 지점은 AIP가 독자적인 파운데이션 모델을 만드는 제품이 아니라는 사실이다. AIP는 OpenAI, Anthropic, Google, 오픈소스 LLM 등 다양한 모델을 **모델 중립적(Model-agnostic)**으로 연결하되, **LLM을 기업 운영에 안전하게 붙이기 위한 컨텍스트·도구·가드레일 계층으로 Foundry 온톨로지를 사용**한다.

기업 현장에서 LLM을 원천 DB에 직접 붙이거나(Text-to-SQL) 단순 벡터 RAG만 쓸 때 자주 터지는 문제는 명확하다.
1. 물리 테이블과 조인 규칙이 모호해 환각(Hallucination)과 잘못된 집계가 발생한다.
2. 벡터 DB가 원천의 행 단위 권한·마킹을 그대로 반영하지 못해 권한 상승·정보 유출 사고가 난다.
3. LLM이 "답변"은 해도 실제 업무 시스템을 **안전하게 변경**할 통제된 인터페이스가 없다.

AIP는 이 세 문제를 온톨로지 결합으로 풀려 한다.

- **컨텍스트와 도구의 분리**: LLM은 수천 개의 원시 테이블 스키마 대신, 온톨로지의 **Object Types·Link Types**를 컨텍스트로 읽고, 정의된 **Functions와 Action Types**를 도구(Tool)로 호출한다.
- **권한의 자동 상속(Security Inheritance)**: 에이전트가 온톨로지를 조회하거나 액션을 제안할 때, 별도 슈퍼유저 권한이 아니라 **호출한 사용자의 Markings와 Restricted Views가 런타임에 그대로 적용**된다. 애초에 권한이 없는 객체는 프롬프트 컨텍스트에 들어가지 못한다.
- **AIP Logic**: 온톨로지 객체 조회, LLM 추론(구조화된 출력 포함), 검증 규칙, 온톨로지 편집(Action 제안)을 하나의 함수로 엮어 테스트·배포하는 빌더다. 프로덕션에 바로 쓰기 전 브랜치에서 격리 개발할 수 있다.
- **AIP Chatbot Studio (구 Agent Studio)**: 대화형·다단계 도구 호출 에이전트를 구성해 Workshop 운영 화면이나 자동화 워크플로우에 내장한다. 고위험 액션은 자동 실행 대신 사람 승인(Human-in-the-loop)을 거치도록 Action 규칙으로 제어한다.
- **AIP Evals**: LLM은 비결정적(non-deterministic)이므로 운영 배포 전 회귀 테스트가 필수다. AIP Evals는 테스트 케이스셋에 대해 모델·프롬프트 버전별 정확도, 지연 시간, 토큰 비용을 비교하고, 실제 데이터를 오염시키지 않는 **시뮬레이션된 온톨로지 편집(Simulated Edits)**으로 에이전트의 액션 결과를 검증한다.

결국 AIP의 핵심 메시지는 "더 똑똑한 프롬프트"가 아니라 **"LLM에게 줄 컨텍스트·권한·실행 경계를 온톨로지로 먼저 형식화해야 에이전트가 프로덕션에 들어갈 수 있다"**는 아키텍처 관점에 있다.

---

## 6. 시맨틱 레이어·데이터 카탈로그와 무엇이 다른가

현업에서 Foundry를 소개할 때 가장 자주 나오는 질문이 *"우리가 이미 쓰는 DataHub/Atlan(데이터 카탈로그)이나 dbt Semantic Layer(시맨틱 레이어)와 뭐가 다른가?"*다. 핵심 차이는 **무엇을 모델링하는가**, **읽기 전용인가 읽기·쓰기인가**, **거버넌스가 관찰용인가 런타임 강제용인가**에 있다.

| 비교 항목 | 데이터 카탈로그 (DataHub, Atlan 등) | 시맨틱 레이어 (dbt/MetricFlow, Cube 등) | 형식 온톨로지 (W3C RDF/OWL) | Palantir Foundry 온톨로지 |
|---|---|---|---|---|
| **핵심 질문** | 어떤 데이터가 있고 누가 소유하는가? | 이 지표를 모든 도구에서 어떻게 일관되게 계산하는가? | 도메인 개념과 공리에서 어떤 새 사실을 추론할 수 있는가? | 이 업무 객체의 현재 상태는 무엇이며, 어떤 규칙으로 어떻게 조치할 것인가? |
| **모델링 단위** | 테이블, 컬럼, 대시보드, 파이프라인 자산 | 엔티티, 차원(Dimension), 측정값(Measure), 지표(Metric) | 클래스, 인스턴스, 관계(Property), 논리 공리(Axiom) | Object, Property, Link, Interface, **Action, Function** |
| **성격** | **읽기 전용** 메타데이터 인덱싱·검색 | **읽기 전용** 분석 쿼리 컴파일 (SQL 생성) | 지식 표현 및 자동 추론(Reasoner) | **읽기·쓰기(Read-Write)** 운영 실행 계층 |
| **거버넌스** | 주로 수동/능동 메타데이터 태깅·정책 연동 | 지표 정의 일관성 통제 | 스키마·제약(SHACL) 검증 | Markings 자동 전파·Restricted Views·Checkpoints **런타임 강제** |
| **주 소비자** | 데이터 엔지니어, 거버넌스 팀, 분석가 | BI 도구, 분석 엔지니어, 분석용 AI | 지식 그래프 연구, 시맨틱 검색, 추론 시스템 | 현장 운영자, 앱 빌더(Workshop/OSDK), 운영 AI 에이전트(AIP) |
| **아키텍처 결합도** | 기존 스택 위에 느슨하게 얹음 | 기존 웨어하우스/dbt 위에 얹음 | 독립 트리플 스토어(Jena, GraphDB 등) | 파이프라인·스토리지·앱·보안과 강하게 수직 통합 |

정리하면 다음과 같다.

- **데이터 카탈로그**는 흩어진 데이터 자산의 "지도와 대장"이다. 지도 자체는 데이터를 변환하거나 업무 상태를 바꾸지 않는다.
- **시맨틱 레이어**는 "지표 계산의 단일 진실 공급원"이다. `순매출`, `활성 고객 수` 같은 집계 정의를 통일하지만, 재고가 부족할 때 발주서를 생성하거나 배송 경로를 바꾸지는 않는다.
- **Foundry 온톨로지**는 **분석을 넘어 운영 의사결정과 상태 변경까지 한 덩어리로 묶은 실행 계층**이다. 다만 그 강력한 통합성 때문에 기존 스택 위에 가볍게 "플러그인"처럼 얹는 성격의 도구가 아니다.

---

## 7. 강점과 한계: 데이터 엔지니어 관점의 냉정한 평가

Foundry는 극찬과 비판이 극명하게 갈리는 플랫폼이다. 마케팅 문구를 걷어내고 아키텍처 트레이드오프 관점에서 장단점을 정리해 보면 선택 기준이 명확해진다.

### 강점
1. **분석에서 운영으로 이어지는 폐루프(Closed-loop)**: 대시보드만 예쁘게 만들고 실제 조치는 엑셀과 이메일로 돌아가는 기업 데이터 프로젝트의 고질병을 Object + Action + Workshop 구조로 정면 돌파한다.
2. **타협 없는 거버넌스와 보안 모델**: 리니지를 따라 자동 전파되는 Markings, 행 단위 Restricted Views, 사유 기반 Checkpoints, Action 감사 로그를 오픈소스 조합으로 같은 수준까지 구현·유지보수하려면 상당한 플랫폼 엔지니어링 비용이 든다.
3. **데이터·코드 통합 브랜칭과 수직 통합 생산성**: 파이프라인 개발부터 온톨로지 매핑, 운영 UI, AI 에이전트 테스트(AIP Evals)까지 한 환경에서 이어져, 복잡한 멀티 도메인 운영 앱을 프로토타이핑하고 프로덕션화하는 속도가 빠르다.
4. **에이전트 시대에 준비된 도구·권한 경계**: LLM이 임의 SQL을 짜거나 과도한 권한으로 API를 호출하는 위험을 온톨로지 + Action + 사용자 권한 상속 구조로 제어할 수 있다.

### 한계와 리스크
1. **높은 비용과 도입 장벽**: 대규모 엔터프라이즈·공공 시장을 겨냥한 가격 구조와 불투명한 라이선스 체계는 가장 흔히 지적되는 진입 장벽이다. 단순 BI 리포팅이나 정형 SQL 분석이 주 목적인 조직에는 명백한 과투자다.
2. **강한 벤더 락인(Vendor Lock-in) — "온톨로지 트랩"**: Virtual Tables나 OSDK, 개방형 포맷 지원으로 데이터 이동성은 과거보다 나아졌지만, 본질적인 락인은 데이터가 아니라 **온톨로지 정의·Action 규칙·Workshop 앱·AIP 워크플로우에 축적된 비즈니스 로직**에서 발생한다. 현장 인력이 Foundry 앱에 의존하기 시작하면 계약을 종료하고 외부 스택으로 재구축하는 전환 비용이 매우 크다.
3. **독자적 개념 체계와 학습 곡선**: 일반 데이터 팀이 익숙한 SQL·dbt·Airflow·GitHub 중심 워크플로우와 추상화·용어·디버깅 경험이 다르다. 복잡한 PySpark 잡이나 UI 기반 설정 오류를 추적할 때 로컬 개발 환경보다 불투명하게 느껴질 수 있으며, 초기에는 Palantir의 FDE(Forward-Deployed Engineer)나 전문 인력 의존도가 높아지기 쉽다.
4. **기존 System of Record(ERP/CRM)와의 정합성 설계 부담**: Action Writeback은 강력한 무기이지만, 기존 SAP·Salesforce 등 원천 기간계와 소유권 경계(어느 쪽이 최종 원장인가), 양방향 동기화 지연, 충돌 처리 규칙을 치밀하게 설계하지 않으면 오히려 이중 원장(Dual Source of Truth) 혼란을 키울 수 있다.

---

## 8. 대표 활용 사례

Foundry가 실제로 빛을 발하는 곳은 "단순 리포트 조회"가 아니라 **데이터가 수많은 레거시 시스템에 흩어져 있고, 보안 요구가 높으며, 현장 운영자가 실시간에 가깝게 의사결정과 조치를 내려야 하는 도메인**이다.

- **항공·제조 — Airbus Skywise**: Palantir와 Airbus가 협력해 구축한 항공 데이터 플랫폼 **Skywise**는 Foundry를 기반으로 한다. 초기 A350 항공기 양산 병목 해결에서 출발해, 현재는 항공기 센서 시계열 데이터·정비 이력·부품 공급망·기술 매뉴얼을 통합해 항공사들의 예지 정비(Predictive Maintenance), 운항 지연 예방, 공급망 최적화와 기업 간 안전한 데이터 협업에 쓰이고 있다.
- **공공 의료 — 영국 NHS Federated Data Platform (FDP)**: 영국 국민보건서비스(NHS)는 수백 개의 독립 병원 트러스트(Trust)가 각기 다른 레거시 시스템에 환자 대기열·수술실 일정·병상·퇴원 데이터를 보관하고 있었다. NHS FDP는 Foundry 기반으로 각 기관의 독립 테넌트와 엄격한 데이터 보호 통제를 유지하면서 공통 온톨로지로 연결해, 수술실 가동률 개선·대기 기간 단축·퇴원 병목 해소·백신 및 의료 물자 배분 같은 운영 과제를 다루는 대표 사례로 꼽힌다.
- **글로벌 공급망 및 산업 운영**: ERP·창고관리시스템(WMS)·물류 추적·수요 예측 데이터를 온톨로지로 엮어 결품이나 지정학적 지연이 발생했을 때 시뮬레이션을 돌리고, 대체 공급사 발주나 재고 재배치 Action까지 한 화면에서 처리하는 워크플로우에 널리 쓰인다.
- **금융·규제 준수(Compliance)**: 자금세탁방지(AML), 사기 조사, 언더라이팅·리스크 심사처럼 계좌·거래·인물 간 다중 홉(multi-hop) 관계 탐색과 철저한 감사 추적(Markings·Checkpoints)이 동시에 요구되는 영역에서도 온톨로지 기반 조사 앱이 활용된다.

---

## 9. 마무리: 데이터 엔지니어가 Foundry에서 배울 점

모든 조직이 Palantir Foundry를 도입할 필요는 없고, 도입할 수도 없다. 비용과 벤더 락인, 조직 규모를 감안하면 대다수 팀에게는 Apache Iceberg·StarRocks·dbt·Airflow·DataHub 같은 개방형 조합이 훨씬 합리적인 선택이다.

그럼에도 데이터 엔지니어링과 거버넌스를 고민하는 입장에서 Foundry의 아키텍처를 공부할 가치는 분명하다. Foundry가 던지는 세 가지 설계 원칙은 오픈 스택을 설계할 때도 그대로 유효하기 때문이다.

1. **거버넌스는 문서가 아니라 런타임이어야 한다.** 카탈로그에 PII 태그만 붙여 놓고 쿼리 엔진과 파이프라인이 이를 강제하지 못하면, 보안 정책은 금세 현실과 어긋난다.
2. **데이터도 코드처럼 브랜칭과 계보를 1급 시민으로 다뤄야 한다.** 변경의 영향도를 배포 전에 검증하고 안전하게 병합하는 문화가 파이프라인의 신뢰도를 결정한다.
3. **AI 에이전트 시대의 경계는 프롬프트가 아니라 '객체·권한·검증된 액션'이다.** LLM에게 테이블 목록을 던져 주는 대신, 업무 개념과 허용된 상태 전이(Action), 그리고 호출자 권한을 명확히 정의하는 계층이 결국 프로덕션 AI의 성패를 가른다.

Foundry는 이 세 가지를 하나의 상용 플랫폼 안에 극단적으로 밀어붙인 사례다. 우리가 어떤 스택을 쓰든, "데이터를 쌓고 보여 주는 것"에서 한 걸음 더 나아가 **"신뢰할 수 있는 의미와 거버넌스 위에서 운영과 AI가 안전하게 행동하게 만드는 구조"**를 고민할 때 Foundry는 매우 선명한 레퍼런스 아키텍처를 제공한다.

---

## 참고 자료

- [Palantir Foundry Platform Overview — Palantir Docs](https://www.palantir.com/docs/foundry/platform-overview/overview)
- [Palantir Foundry Product Page — Palantir](https://www.palantir.com/platforms/foundry/)
- [Ontology Overview — Palantir Docs](https://www.palantir.com/docs/foundry/ontology/overview)
- [Why Ontology — Palantir Docs](https://www.palantir.com/docs/foundry/ontology/why-ontology)
- [Ontology System Architecture — Palantir Architecture Center](https://www.palantir.com/docs/foundry/architecture-center/ontology-system)
- [Object Types Overview — Palantir Docs](https://www.palantir.com/docs/foundry/object-link-types/object-types-overview)
- [Action Types Overview — Palantir Docs](https://www.palantir.com/docs/foundry/action-types/overview)
- [Functions Overview — Palantir Docs](https://www.palantir.com/docs/foundry/functions/overview)
- [Ontology SDK (OSDK) Overview — Palantir Docs](https://www.palantir.com/docs/foundry/ontology-sdk/overview)
- [Data Integration Overview — Palantir Docs](https://www.palantir.com/docs/foundry/data-integration/overview)
- [Virtual Tables — Palantir Docs](https://www.palantir.com/docs/foundry/data-integration/virtual-tables)
- [Pipeline Builder Overview — Palantir Docs](https://www.palantir.com/docs/foundry/pipeline-builder/overview)
- [Python Transforms (Code Repositories) Overview — Palantir Docs](https://www.palantir.com/docs/foundry/transforms-python/overview)
- [Data Lineage Overview — Palantir Docs](https://www.palantir.com/docs/foundry/data-lineage/overview)
- [Markings — Palantir Docs](https://www.palantir.com/docs/foundry/security/markings)
- [Restricted Views — Palantir Docs](https://www.palantir.com/docs/foundry/security/restricted-views)
- [Checkpoints Overview — Palantir Docs](https://www.palantir.com/docs/foundry/checkpoints/overview)
- [Palantir AIP Overview — Palantir Docs](https://www.palantir.com/docs/foundry/aip/overview)
- [AIP Logic Overview — Palantir Docs](https://www.palantir.com/docs/foundry/logic/overview)
- [AIP Chatbot Studio Overview — Palantir Docs](https://www.palantir.com/docs/foundry/chatbot-studio/overview)
- [AIP Evals Overview — Palantir Docs](https://www.palantir.com/docs/foundry/aip-evals/overview)
- [Airbus & Skywise Impact Study — Palantir](https://www.palantir.com/impact/airbus/)
- [NHS Federated Data Platform — NHS England](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/)
