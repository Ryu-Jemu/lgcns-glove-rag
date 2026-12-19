# lgcns-glove-rag

- **한 줄 요약**: LG CNS AI 캠프 · 조항·벡터·BM25 하이브리드 검색 기반 KBO 야구 규칙 에이전트
- **수행 시기 / 형태**: `2026.09` · LG CNS AM Inspire Camp 팀 미니프로젝트
- **핵심 스택**: `FastAPI` · `pgvector` · `BM25`

## 서비스 시연 및 실행 화면

| KBO 규칙 질의응답 · 조항 출처 배지 스트리밍 | 구단 · 순위 · 일정 보조 탐색 화면 |
| :---: | :---: |
| <img src="docs/images/glove-rule-chat.png" width="400" alt="Glove KBO 야구 규칙 질의응답 및 출처 배지 화면" /> | <img src="docs/images/glove-club-view.png" width="400" alt="Glove 구단 및 일정 탐색 화면" /> |

## 내 역할 및 수행 작업
- **역할**: KBO 규칙집 구조 청킹, 3중 RRF 하이브리드 검색 엔진, 유사도 기권 가드·출처 응답 계약 및 FastAPI SSE 스트리밍 API 개발 주도
- **수행 작업**
  - **규칙집 조항·예외 주석 보존 청킹(`scripts/`, `chunker.py`)**: KBO 공식 규칙집 PDF의 조항 번호 경계와 `[주]`·`[원주]` 예외 판정 주석이 본문에서 분리되지 않도록 구조 청킹 및 부모 조항 확장 구현
  - **3중 RRF 하이브리드 리트리버(`retriever.py`)**: `조항 번호 정규식 직접 매칭 + Kiwi 형태소 BM25(가중치 0.5) + pgvector 의미 검색(가중치 0.5)`을 `RRF(k=60, Top-6)`로 결합
  - **유사도 기권 가드 및 SSE 스트리밍(`chain.py`, `app/`)**: Dense 유사도 임계 미달 시 기권(`abstain_dense_threshold`) 분기와 Pydantic 출처 구분 스키마 폴백(`SCHEMA_FALLBACK`) 및 실시간 SSE 전송 구현

## 핵심 기능
- **전문 용어·조항·상황어 통합 규칙 검색**: `인필드 플라이` 같은 전문 용어, `5.09` 같은 조항 번호, 입문자의 일상어 상황 묘사를 단일 RRF 파이프라인에서 동시 처리
- **질의 유형 라우팅 및 근거 출처 배지 표시**: 규칙 해석 질의와 구단·일정 보조 도구 질의를 자동 분기하고 답변 하단에 실제 참조한 규칙 조항 배지 제공

```mermaid
flowchart LR
    Q["사용자 질문 (Streamlit)"] --> Router["FastAPI · 질의 유형 라우터"]
    Router --> Hybrid["조항 매칭 + Kiwi BM25 + pgvector (RRF k=60, Top-6)"]
    Router --> Tool["구단 · 일정 보조 도구"]
    Hybrid --> Guard["유사도 기권 가드 · 출처 스키마 검증 · SSE"]
    Tool --> Guard
```

## 문제 해결 과정 및 성과
- **단일 벡터 검색의 야구 고유 용어·조항 번호 누락 해결**
  - **문제 및 원인**: Dense 임베딩 단독 검색 시 조항 번호나 고유 규칙명 질의에서 표면 어휘가 비슷한 일반 해설 문단이 상위에 노출되어 핵심 예외 주석이 누락되는 현상 확인
  - **해결 과정**: 조항 정규식 채널과 `Kiwi` 형태소 `BM25` 채널을 `pgvector`와 `RRF(k=60)`로 결합하고 최소 문맥 문서 보장(`context_min_docs=3`) 보정 적용
  - **검증 및 성과**: RRF 결합·문맥 선택 단위 테스트(`test_rrf.py`, `test_retrieval_calibration.py`) 및 골든 평가셋(`evaluation/golden_v1.yaml`) 기반 `rrf`·`dense`·`bm25` 비교 검증 체계 완성
- **규칙집 범위 밖 질문에 대한 허위 조항 환각 차단**
  - **문제 및 원인**: 회수 근거가 부실한 범위 밖 질문에도 LLM이 임의 조항 번호를 붙여 단정 답변할 위험 존재
  - **해결 과정 및 성과**: 서버 측 유사도 임계 미달 기권 가드와 응답 스키마 출처 구분(`규칙집 PDF` / `외부 도구` / `근거 자료 부족`) 강제를 결합해 무근거 단정 응답 차단

## 빠른 실행
```bash
docker compose up -d
pip install -r requirements.txt
pytest
```

## 디렉터리 구조
```text
├── app/ · src/     # FastAPI 라우터 · 3중 RRF(k=60) 검색 · 기권 가드 · SSE 스트리밍
├── frontend/       # Streamlit 대화형 규칙 가이드 및 구단 탐색 UI
├── scripts/        # KBO 규칙집 PDF 조항·원주 청킹 및 pgvector 적재 스크립트
└── evaluation/     # golden_v1.yaml 기반 rrf·dense·bm25 비교 및 거절 정합성 점검
```

## 고지
- KBO 및 소속 구단과 무관한 비제휴 교육·학습용 프로젝트
