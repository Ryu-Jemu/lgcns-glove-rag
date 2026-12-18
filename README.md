# lgcns-glove-rag

> LG CNS AI 캠프 · 조항·벡터·BM25 하이브리드 검색 기반 KBO 야구 규칙 에이전트

- **수행 시기 / 형태**: `2026.09` · LG CNS AI 캠프 미니프로젝트 (규칙 문서 수집·하이브리드 검색·인용 검증·SSE 스트리밍 및 Streamlit 화면·배포 담당)
- **핵심 스택**: `FastAPI` · `pgvector` · `BM25`

![Glove 규칙 질의응답 실행 화면](docs/images/glove-rule-chat.png)

## 핵심 기능
- **조항·키워드·벡터 3중 하이브리드 검색**: PyMuPDF 기반 KBO 규칙집 청킹·MinIO 원본 보관 및 Kiwi 형태소 `BM25` + `pgvector` 임베딩 검색의 RRF(Reciprocal Rank Fusion) 순위 통합
- **질문 유형 라우팅 및 출처 배지 스트리밍**: 규칙 해석 질의(규칙집 PDF 우선)와 구단·일정·영상 질의(선택형 도구 연동)를 분류하고 FastAPI SSE로 근거 조항·출처 유형 실시간 전송

## 아키텍처
```mermaid
flowchart LR
    PDF["규칙집 PDF"] --> Ingest["청킹 · 임베딩 (MinIO / PostgreSQL)"]
    UI["Streamlit UI"] --> API["FastAPI · 질의 유형 분류"]
    API --> Rules["하이브리드 검색 (조항 + BM25 + pgvector · RRF)"]
    Ingest --> Rules
    API --> Tools["구단·일정·영상 선택 도구"]
    Rules --> Answer["근거 출처 검증 · SSE 스트리밍"]
    Tools --> Answer --> UI
```

## 핵심 트러블슈팅 및 검증
- **야구 전문 용어·조항 번호 질의의 단일 벡터 검색 누락**
  - **원인**: `인필드 플라이`·특정 규칙 조항 번호 질의 시 임베딩 유사도만으로는 유사 상황 조항이 상위에 섞여 정확도 저하 발생
  - **해결**: 조항 번호 직접 매칭과 Kiwi 형태소 기반 `BM25` 키워드 순위를 `pgvector` 결과와 RRF로 결합해 조항 재현율 보완
- **규칙집 범위 밖 질문의 출처 혼동 방지**
  - **해결**: 응답 스키마에 출처 유형(규칙집 PDF / 외부 도구 / 자료 부족)을 명시 강제하고 오프라인 단위 테스트(`make test`)로 스키마·라우팅 회귀 검증 (KBO 및 소속 구단과 무관한 비제휴 학습 프로젝트)

## 빠른 실행
```sh
cp .env.example .env
uv sync --locked
make test
# 전체 인프라 기동 시: make setup && make api && make ui
```

## 디렉터리 구조
```text
├── src/baseball/        # 하이브리드 검색(BM25+pgvector)·질의 라우팅·응답 스키마·FastAPI
├── ui/                  # Streamlit 대화·구단 조회·근거 배지 렌더링
├── data/ · prompts/     # 규칙·구단 데이터 및 구조화 프롬프트
└── tests/ · docs/       # 오프라인 회귀 테스트 및 설계·배포 문서
```
