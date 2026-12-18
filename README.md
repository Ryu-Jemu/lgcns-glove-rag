# lgcns-glove-rag

> LG CNS AI 캠프 · 조항·벡터·BM25 하이브리드 검색 기반 KBO 야구 규칙 에이전트

- **수행 시기 / 형태**: `2026.09` · LG CNS AI 캠프 팀 미니프로젝트 (본인 담당: KBO 규칙집 PDF 구조 청킹·3중 RRF 하이브리드 검색·출처 스키마 검증·SSE 스트리밍 API 및 Streamlit 화면 통합)
- **핵심 스택**: `FastAPI` · `pgvector` · `BM25`

![Glove KBO 규칙 질의응답 화면](docs/images/glove-chat-ui.png)

## 핵심 기능
- **3중 하이브리드 규칙 검색(RRF)**: KBO 공식 규칙집 PDF 조항 단위 청킹 후 `조항 번호 정규식 직접 매칭 + Kiwi 형태소 BM25 + pgvector 의미 검색` 순위를 Reciprocal Rank Fusion으로 결합
- **질문 라우팅 및 출처 배지 SSE 스트리밍**: 규칙 해석 질의와 구단·일정 외부 도구 질의를 분기하고 응답 토큰과 근거 조항 배지를 Server-Sent Events로 실시간 전송

## 아키텍처
```mermaid
flowchart LR
    Q["사용자 질문 (Streamlit)"] --> Router["FastAPI · 질의 유형 라우터"]
    Router --> Hybrid["조항 매칭 + Kiwi BM25 + pgvector (RRF)"]
    Router --> Tool["구단 · 일정 보조 도구"]
    Hybrid --> Schema["출처 유형 스키마 강제 · SSE 스트리밍"]
    Tool --> Schema
```

## 핵심 트러블슈팅 및 검증
- **단일 벡터 임베딩 검색의 야구 전문 용어·조항 번호 누락 해결**
  - **원인**: `인필드 플라이`·`보크` 등 도메인 고유 용어나 특정 조항 번호(`제5.09조` 등) 질의 시 Dense 벡터 단독 검색에서 인접 일반 규칙이 상위에 노출되는 현상 확인
  - **해결**: 조항 번호 정규식 매칭과 `Kiwi` 한국어 형태소 기반 `BM25` 키워드 점수를 `pgvector`와 RRF로 결합해 조항 정확 매칭과 일상어 상황 질의를 동시 보완
- **규칙집 범위 밖 질문에 대한 무근거 추측 응답 통제**
  - **해결**: Pydantic 응답 계약에 출처 구분(`규칙집 PDF` / `외부 도구` / `근거 자료 부족`) 필드를 강제해 회수 조항이 없는 범위 밖 질문의 단정 답변 차단

## 빠른 실행
```bash
docker compose up -d
pip install -r requirements.txt
pytest
```

## 디렉터리 구조
```text
├── app/            # FastAPI 라우터 · 3중 RRF 하이브리드 검색 · SSE 스트리밍 · 스키마
├── frontend/       # Streamlit 대화형 규칙 가이드 및 근거 출처 배지 UI
├── scripts/        # KBO 규칙집 PDF 조항 청킹 및 pgvector 적재 스크립트
└── evaluation/     # 규칙 질의 검색·응답 품질 점검 세트
```

> KBO 및 소속 구단과 무관한 비제휴 교육·학습용 프로젝트
