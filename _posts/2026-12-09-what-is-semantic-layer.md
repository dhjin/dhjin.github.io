---
title: "시맨틱 레이어란 무엇인가"
date: 2026-12-09 07:00:00 +0000
categories:
- Data Engineering
- Analytics
tags:
- Semantic Layer
- Data Engineering
- Analytics Engineering
- dbt
- BI
- SQL
- AI
---

# 시맨틱 레이어란 무엇인가

## 한 줄 정의

시맨틱 레이어는 데이터 웨어하우스의 테이블·컬럼 위에 "매출", "활성 사용자" 같은 업무 용어와 계산식을 한 곳에 정의해 두고, 모든 도구가 그 정의를 거쳐 숫자를 가져가게 하는 중간 계층이다.

- 문제: 같은 "월 매출"이 대시보드, 엑셀, 노트북마다 SQL이 달라 숫자가 어긋난다.
- 해법: 지표 정의를 코드로 한 번만 쓰고, BI·스프레드시트·API·AI가 모두 같은 정의를 호출한다.
- 결과: 숫자 하나에 정답 하나(single source of truth), 정의 변경도 한 곳에서.

## 구성 요소

| 요소 | 뜻 | 예시 |
| --- | --- | --- |
| 엔티티(Entity) | 분석 대상과 그 키 | 주문(order_id), 고객(customer_id) |
| 차원(Dimension) | 자르고 묶는 기준 | 주문일, 지역, 요금제 |
| 측정값(Measure) | 집계할 원재료 | SUM(결제금액), COUNT(DISTINCT 고객) |
| 지표(Metric) | 업무가 부르는 이름의 계산 | 순매출 = 결제금액 - 환불, 전환율 = 결제 고객 / 방문 고객 |
| 관계(Join) | 엔티티끼리 잇는 경로 | 주문 N : 1 고객 |

## 동작 방식

1. 요청: `metric=순매출, group_by=지역, 월, where=2026년`
2. 해석: 정의에서 테이블·조인 경로·집계식을 찾는다.
3. SQL 생성: 조인 중복(fan-out)을 피하도록 미리 집계 후 조인한다.
4. 실행: 웨어하우스에서 돌린다. 도구에 따라 사전 집계 캐시를 쓴다.
5. 응답: 결과를 BI·API·AI에 돌려준다.

계산 논리가 리포트가 아니라 레이어 안에 있어서, 대시보드를 바꿔도 숫자는 같다.

## 대표 도구

| 도구 | 정의 위치 | 실행·캐시 | 잘 맞는 팀 |
| --- | --- | --- | --- |
| dbt Semantic Layer (MetricFlow) | dbt 프로젝트 YAML | 웨어하우스 실행, 자체 캐시 없음. MetricFlow는 2025년 10월 오픈소스화 | dbt 쓰는 팀 |
| Cube | 별도 모델 파일, dbt 읽기 가능 | 사전 집계 캐시, SQL·REST·GraphQL API (Apache 2.0) | 여러 BI·임베디드 분석 |
| LookML (Looker) | Looker 프로젝트 | Looker 안에서만 통제 | Looker 주력 팀 |
| AtScale 등 | 별도 서버 | OLAP식 가상 큐브 | 엑셀·Power BI 대규모 조직 |

비교 글 대부분이 업체 블로그라 결론은 걸러 읽어야 한다.

## AI 에이전트 시대에 다시 주목받는 이유

LLM이 SQL을 직접 짜면 조인과 지표 정의를 추측하다 틀린다. 시맨틱 레이어를 거치면 LLM은 "어떤 지표를 어떤 차원으로"만 고르고 SQL은 엔진이 결정적으로 만든다.

- dbt Labs 벤치마크(업체 실험): 직접 SQL 90.0% → 시맨틱 레이어 98.2% (Claude Sonnet 4.6), 84.1% → 100% (GPT-5.3-codex).
- 조인이 많은 질문일수록 차이가 크다.
- 학계 연구도 업무 의미를 명시하면 text-to-SQL 주요 오류가 줄어든다고 본다.
- 한계: 모델링된 질문에만 답한다.

## 도입할 때 볼 점

- 핵심 지표 10~20개부터 정의하고 소유자를 정한다.
- 마트가 정돈돼 있어야 한다.
- 같은 지표가 도구마다 다르게 나오는지 정기 검증한다.
- 캐시 없는 방식은 쿼리 비용이 웨어하우스로 간다.
- 기존 BI 연결 여부를 확인한다.

## 참고 자료

- [Semantic Layer vs. Text-to-SQL 2026 — dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026)
- [dbt semantic layer alternatives 2026 — Cube](https://cube.dev/articles/dbt-semantic-layer-alternatives-2026)
- [Open source semantic layer — Cube](https://cube.dev/articles/open-source-semantic-layer)
- [LookML vs universal semantic layer — Atlan](https://atlan.com/know/ai-agent/semantic-layer/lookml-vs-universal-semantic-layer/)
- [Semantic layer for text-to-SQL — Atlan](https://atlan.com/know/ai-agent/semantic-layer/semantic-layer-for-text-to-sql/)
- [arXiv 2604.25149](https://arxiv.org/abs/2604.25149)
- [Same metric in 4 semantic layers — HackerNoon](https://hackernoon.com/i-defined-the-same-business-metric-in-4-semantic-layers-3-of-them-disagreed)
