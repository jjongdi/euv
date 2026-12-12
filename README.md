# euv

같은 요청으로 세 AI 모델이 각각 만든 **EUV 노광 장비 3D 인터랙티브 시뮬레이터** 모음입니다.
LPP 주석 플라즈마 광원 → 조명계 → 반사형 레티클 → 투영 광학계 → 웨이퍼 스텝앤스캔까지의 광학 경로를 3D 절개도와 실시간 HUD로 보여줍니다.

**사이트:** https://jjongdi.github.io/euv/

| 페이지 | 모델 | 내용 |
|---|---|---|
| [Claude 버전](https://jjongdi.github.io/euv/claude.html) | Claude Opus 5.5 (v2) | 실제 CRAO 6°, 중앙 차폐 M5/M6와 NA 집속 원뿔, 노광·계측 듀얼 스테이지, Abbe 결상(다이폴/애뉼러·피치·NILS·DOF), 도즈 한계 처리량, 단축키·도움말·모바일 패널 |
| [ChatGPT 버전](https://jjongdi.github.io/euv/gpt.html) | GPT Astra 6.3 | 정밀 기계 디테일, 미러별 반사각 θ, 동기 스캔 속도·DOF 곡선, 단축키, three.js 내장(오프라인 실행) |
| [Gemini 버전](https://jjongdi.github.io/euv/gemini.html) | Gemini 4 Neon | 컷어웨이 챔버와 와이어프레임 X-Ray, 광자 펄스 링, 7×7 다이 서펜타인 노광과 진행률, NA에 따라 변하는 집속 원뿔 |
| [번갈아 보기](https://jjongdi.github.io/euv/compare.html) | — | 상단 토글(또는 `T` 키)로 세 버전을 같은 화면에서 전환 |

각 페이지는 HTML 파일 하나로 되어 있어 내려받아 더블클릭만 해도 열립니다.

시뮬레이터의 수치는 동작 원리를 이해하기 위한 교육용 가정값이며, 실제 장비의 사양이나 측정값과 다릅니다.
Claude · ChatGPT · Gemini 로고의 상표권은 각각 Anthropic · OpenAI · Google에 있으며, 이 저장소는 각 사와 무관한 개인 비교 프로젝트입니다.

made by june
