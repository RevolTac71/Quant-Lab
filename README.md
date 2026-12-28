# Quant Lab

금융시장 리포트와 주식 지표, 포트폴리오 시뮬레이션을 한 곳에서 확인하기 위한 개인 연구용 Streamlit 프로젝트입니다.

## 주요 기능

| 기능 | 내용 |
| --- | --- |
| [시장 리포트](main.py) | Gemini로 요약해 Supabase에 저장한 금융기관 리포트를 한국어 또는 영어로 표시 |
| [포트폴리오 분석](pages/MonteCarlo.py) | 원화 환산 자산 가치, 자산 간 상관관계, 몬테카를로 시뮬레이션 |
| [주식 지표 분석](pages/StockScoring.py) | 가격·거래량·RSI·이동평균 등을 활용한 시각화 |
| [정기 수집](daily_job.py) | 검색, 문서 수집, LLM 처리, 저장 및 구독자 이메일 발송 작업 |

## 기술 구성

Python, Streamlit, pandas, NumPy, yfinance, Matplotlib, Supabase, Gemini API

## 구조

```text
main.py          # 리포트 화면
pages/           # 포트폴리오 및 주식 분석
services/        # 수집, LLM, DB, 메일 연동
daily_job.py     # 정기 리포트 처리 작업
update_rates.py  # 환율 데이터 갱신
```

## 실행

```bash
pip install -r requirements.txt
streamlit run main.py
```

Python 3.12를 기준으로 구성했습니다. 데이터 조회에는 Supabase 연결이 필요하며, `config/settings.py`에서 환경변수 또는 `.streamlit/secrets.toml`을 읽습니다.

- DB: `SUPABASE_URL`, `SUPABASE_KEY`
- 검색 및 요약: `GOOGLE_SEARCH_API_KEY`, `SEARCH_ENGINE_ID`, `GEMINI_API_KEY`
- 메일: `GMAIL_USER`, `GMAIL_APP_PWD`

정기 작업은 한국 시간 07:30으로 설정되어 있습니다. 현재 실행 상태는 별도 확인이 필요합니다. `daily_job.py`는 실제 데이터 저장 및 이메일 발송을 수행할 수 있으므로 연결 대상과 구독자 데이터를 확인하기 전에는 실행하지 마세요. 전체 DB 스키마 구축 절차는 아직 문서화되어 있지 않습니다.

PDF 텍스트 추출 범위는 앞 10쪽이며, 환율 데이터가 없으면 설정된 고정 환율로 대체합니다. API 키와 인증정보는 커밋하지 마세요.

과거 데이터에 기반한 분석 도구이며, 투자 권유나 수익률 보장을 목적으로 하지 않습니다.
