# lgcns-glove-rag

- **한 줄 요약**: LG CNS AI 캠프 · 조항·벡터·BM25 하이브리드 검색 기반 KBO 야구 규칙 에이전트
- **수행 시기 / 형태**: `2026.09` · LG CNS AM Inspire Camp 팀 미니프로젝트
- **본인 담당**: KBO 규칙집 조항·주석 보존 청킹 · 3중 RRF 하이브리드 검색 · 회수 검증 가드 및 출처 응답 계약 · SSE 스트리밍 API
- **핵심 스택**: `FastAPI` · `pgvector` · `BM25`

![Glove KBO 규칙 질의응답 화면](docs/images/glove-chat-ui.png)

## 핵심 기능
- **본인 직접 구현 (규칙집 구조 청킹 · 3중 RRF 검색 · 회수 가드 및 SSE API)**
  - **조항·예외 주석 보존 청킹 및 3중 RRF(`RRF_K=60`, `Top-K=6`)**: KBO 규칙집 PDF의 조항과 `[주]`·`[원주]` 예외 조건을 보존 청킹하고 `조항 번호 정규식 매칭 + Kiwi 형태소 BM25(가중치 0.5) + pgvector 의미 검색(가중치 0.5)`을 RRF 결합 후 부모 조항 확장 적용
  - **회수 검증 가드 및 SSE 스트리밍**: Dense 유사도 임계 미달 시 기권(`abstain_dense_threshold`) 가드와 응답 스키마 폴백(`SCHEMA_FALLBACK`)을 결합해 출처 배지·답변 토큰을 SSE로 스트리밍
- **팀 협업 구현 (보조 도구 및 품질 평가셋 연동)**
  - 구단·일정 보조 조회 도구 연결 및 골든 질의셋(`evaluation/golden_v1.yaml`) 기반 `rrf`·`dense`·`bm25` 베이스라인 라우팅·거절 응답 점검(`run_eval.py`)

## 아키텍처
```mermaid
flowchart LR
    Q["사용자 질문 (Streamlit)"] --> Router["FastAPI · 질의 유형 라우터"]
    Router --> Hybrid["조항 매칭 + Kiwi BM25 + pgvector (RRF k=60, Top-6)"]
    Router --> Tool["구단 · 일정 보조 도구"]
    Hybrid --> Guard["유사도 기권 가드 · 출처 스키마 검증 · SSE"]
    Tool --> Guard
```

## 핵심 트러블슈팅 및 검증
- **단일 벡터 검색의 야구 전문 용어·조항 번호 누락 해결**
  - **원인**: `인필드 플라이`·`보크` 등 고유 용어나 특정 조항 번호 질의 시 Dense 벡터 단독 검색에서 인접 일반 규칙이 상위에 노출되는 현상 확인
  - **해결**: 조항 번호 직접 매칭과 `Kiwi` 형태소 `BM25`를 `pgvector`와 `RRF(k=60)`로 결합하고 최소 문맥 문서 보장(`context_min_docs=3`) 보정 테스트(`test_retrieval_calibration.py`) 통과
- **회수 근거 미달 질문에 대한 임의 추측 답변 차단**
  - **원인**: 회수된 규칙 조항이 없거나 유사도가 낮은 범위 밖 질의에도 LLM이 임의 해석·허위 조항을 단정 답변할 위험 존재
  - **해결**: 서버 측 유사도 임계 미달 기권 분기와 Pydantic 출처 구분(`규칙집 PDF` / `외부 도구` / `근거 자료 부족`) 응답 계약을 이중 적용해 단정 답변 차단

## 빠른 실행
```bash
docker compose up -d
pip install -r requirements.txt
pytest
```

## 디렉터리 구조
```text
├── app/ · src/     # FastAPI 라우터 · 3중 RRF(k=60) 검색 · 기권 가드 · SSE 스트리밍
├── frontend/       # Streamlit 대화형 규칙 가이드 및 근거 출처 배지 UI
├── scripts/        # KBO 규칙집 PDF 조항·원주 청킹 및 pgvector 적재 스크립트
└── evaluation/     # golden_v1.yaml 기반 rrf·dense·bm25 비교 및 거절 정합성 점검
```

## 고지
- KBO 및 소속 구단과 무관한 비제휴 교육·학습용 프로젝트
