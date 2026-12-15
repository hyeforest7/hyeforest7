# 유혜성

국민대학교 소프트웨어융합대학 인공지능학부 인공지능전공 (2027년 2월 졸업예정)

예상과 다른 결과가 나오면 원인을 끝까지 따라가고, 다른 사람이 같은 조건에서 다시 확인할 수 있게 기록을 남기는 방식으로 일합니다.

---

## Projects

### ReadyTalk for Academy — AI 기반 학원 상담 자동화 서비스
국민대 다학제간캡스톤디자인 · 산학협력(TechReady) · 5인 팀 · 2026년 1학기

- **팀 결과**: 학원 대상 SaaS 챗봇에 멀티 에이전트 구조를 적용해, 학부모의 출결·과제·시험 문의에 실제 DB 데이터 기반으로 응답하는 기능 개발
- **내 역할: AI Agent QA, 상담 전환(CTA) 흐름 설계, 프론트엔드 개선**
  - Router/Personal Agent 분기 정확도 검증용 QA 질문 세트 설계 및 테스트
  - OTP 기반 본인인증 흐름 QA 시나리오 작성 — 토큰 만료, 재시도 제한, 권한 외 데이터 접근 차단 등 엣지 케이스 검증
  - 학부모 실사용 시나리오 기반 QA 환경 구축, 멀티턴 대화 맥락 유지 검증
  - 관리자 페이지 프론트엔드 개선 — 입력 검증 로직, 알림 UI 통일, 성적 분포 히스토그램 시각화, 종료 분반 필터링 로직
  - 프로젝트 소개 페이지 제작
- **팀 기술스택**: FastAPI, PostgreSQL, GCP Vertex AI(Gemini), RAG, Docker, React
- 소개 페이지: [pages-making-main](https://github.com/hyeforest7/pages-making-main) (산학협력 협약으로 소스 코드는 비공개)

### MobileViT 경량화 연구 — Structured Pruning & Fine-tuning
학부연구참여(UROP) · 국민대 Efficient AI Computing Lab · 2025.03–2025.06

| 단계 | 결과 |
|---|---|
| MobileViT-XS(ImageNet 사전학습) → CIFAR-10 fine-tuning | 기준 정확도 92.39% |
| 각 Conv 레이어 output 채널 중 L1-norm 하위 30% 제거 | 정확도 10.00% |
| 5 epoch fine-tuning (Adam, lr 1e-5) | 정확도 84.94% |
| latency 측정 | 1.525ms → 1.518ms (약 0.46%) |

- 파라미터를 30% 줄이면 추론도 빨라질 것이라는 예상이 틀렸다. 원인을 추적해, 채널만 제거하고 구조를 유지한 방식으로는 실제 연산 경로가 단축되지 않는다는 것을 확인했다.
- 후속 과제: pruning-aware 학습, knowledge distillation
- PyTorch, timm, CIFAR-10

### Atari DQN 전처리 통제 실험
강화학습 교과목 개인 프로젝트 · 2025년 1학기

- 질문: DQN에서 관행적으로 쓰는 전처리 설정이 실제로 최적인가
- Atari Breakout에서 Baseline / No Skip / Color Input / Reduced Stack 4개 구성 비교
- 구성별 seed를 나눠 3회 독립 학습 × 2,000 에피소드 (총 12회), 평균 성능 비교
- 결과: frame skip 제거·RGB 입력 추가는 성능 향상 없이 연산량만 증가 / frame stack 4→2 축소 시 학습 성능 크게 저하
- 영문 논문 형식 보고서(4쪽) 작성
- PyTorch, Gymnasium(ALE), DQN(Experience Replay, Target Network)

### 제조 설비 이상탐지 (AI4I 2020)
인공지능보안 교과목 팀 프로젝트 · 2026년 1학기

- Isolation Forest, One-Class SVM 기반 이상탐지 모델 구축, SHAP으로 모델 해석, PR-AUC 기반 평가, 발표자료 제작 (팀으로 수행)

---

## Skills
Python · PyTorch · timm · Gymnasium(ALE) · SHAP

## Certifications
| 자격 | 취득 |
|---|---|
| ADsP (데이터분석 준전문가) | 2026.11 |
| Microsoft Certified: Azure AI Fundamentals | 2025.05 |
| PCCE Python3 Lv.1 | 2025.05 |
| 컴퓨터활용능력 1급 | 2022.07 |
| OPIc 영어 IH | 2026.04 |

## Languages
- English: OPIc IH
- Japanese: 기초 의사소통

## Routine
- 4년째 하루도 빠짐없이 자기성찰 일기를 쓰고 있습니다.

## Education
- 국민대학교 인공지능학부 인공지능전공 — 2024.03 편입, 2027.02 졸업예정
- 한성대학교 컴퓨터공학부 — 2020.03 입학, 2024.02 수료
