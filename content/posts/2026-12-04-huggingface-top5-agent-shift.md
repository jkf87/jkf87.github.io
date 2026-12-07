---
title: "AI 에이전트 평가축이 바뀌었다 — Hugging Face 12월 4일 상위 5편"
date: 2026-12-07T13:48:00+09:00
author: 한준구(코난쌤)
description: "Hugging Face Daily Papers 2026년 12월 4일 추천 상위 5편을 원문으로 읽었습니다. GUI 속도, 3D 탈출방, Recurloop Transformer, Seoul World Model 2, Agentic Geometric Perception에서 공통으로 드러난 다음 평가축을 정리합니다."
tags:
  - AI-agent
  - Hugging-Face
  - GUI-agent
  - world-model
  - multimodal
  - Transformer
  - paper-review
categories:
  - AI Agents
  - LLM Research
source: Hugging Face Daily Papers
source_url: https://huggingface.co/papers/date/2026-12-04
draft: false
sources_read: "Hugging Face Daily Papers 목록, 상위 5편의 arXiv PDF 본문, Recurloop 코드 저장소, Seoul World Model 2 프로젝트 페이지"
novelty_vs_paper: "개별 수치와 주장은 각 논문 보고값이며, 다섯 편을 실행 루프라는 공통 축으로 묶은 해석만 이 글의 편집적 판단입니다."
---

12월 4일 Hugging Face Daily Papers 상위 5편을 쭉 읽었는데, 다섯 팀이 묻는 게 묘하게 겹칩니다. 모델이 답을 아는 건 알겠고, 그래서 실제 화면과 공간에서도 제때 보고 기억하고 계획을 고쳐서 움직일 수 있느냐는 겁니다.

<span style="background-color: #fff59d"><strong>모델 성능표의 관심사가 정적 벤치마크 점수에서 실행 중의 속도·기억·적응으로 넘어가고 있습니다.</strong></span> 다섯 편을 따로 읽을 때보다 한 줄에 놓았을 때 이 흐름이 더 잘 보이더군요.

추천수는 2026년 12월 7일 수집 시점 기준입니다. 계속 바뀌는 숫자라 논문의 절대 품질 순위로 읽으면 곤란합니다. 같은 날 연구자들이 어디에 반응했는지 보는 인기 온도계 정도로 보시면 됩니다.

## 한눈에 보는 결론

다섯 편을 읽고 남은 변화는 네 개였습니다.

1. <span style="background-color: #fff59d"><strong>GUI 평가는 정확도에 사람 기준 응답 시간과 하드웨어를 더했습니다.</strong></span>
2. <span style="background-color: #fff59d"><strong>3D 에이전트는 퍼즐 풀이보다 실패 감지와 장기 상태 유지에서 무너졌습니다.</strong></span>
3. <span style="background-color: #fff59d"><strong>Recurloop는 파라미터 대신 계산 재사용 방식을 다시 짰습니다.</strong></span>
4. <span style="background-color: #fff59d"><strong>월드 모델과 3D 비전은 입력마다 관찰·추론 절차를 계획하기 시작했습니다.</strong></span>

수집된 논문은 총 78편, 추천수 상위 5편은 아래와 같습니다.

| 순위 | 논문 | 추천수 | 한 줄로 읽으면 |
|---:|---|---:|---|
| 1 | Time to Ground | 276 | GUI 정확도와 사람 기준 응답 시간을 함께 잼 |
| 2 | PuzzleMixEscape | 238 | 3D 탈출방에서 탐색·기억·행동의 연결을 시험함 |
| 3 | Recurloop Transformer | 133 | 같은 가중치를 깊이와 토큰 양쪽에서 재사용함 |
| 4 | Seoul World Model 2 | 106 | 실제 서울의 시나리오와 카메라 경로를 에이전트가 계획함 |
| 5 | Agentic Geometric Perception | 84 | 샘플마다 맞춤형 비전 프로그램을 작성해 실행함 |

## 1위 Time to Ground: 정확도와 응답 시간을 같이 잰다

GUI grounding은 화면에서 “저 버튼을 눌러라”라는 지시를 좌표로 바꾸는 능력입니다. 기존 평가는 좌표를 맞혔는지를 주로 봤죠. [Time to Ground](https://arxiv.org/abs/2611.41659)는 사람이 걸리는 시간까지 기준표에 붙였습니다.

연구진이 만든 `ScreenSpot-Efficiency(SS-E)`에는 실제 화면 녹화에서 뽑은 9,160개 과제와 36개 시나리오 유형이 들어갑니다. 모든 과제와 기존 주요 벤치마크 네 개에 인간 전문가의 완료 시간도 달았습니다.

정확도와 지연을 함께 계산하는 지표가 `H-GATE`입니다. 평가는 5개 벤치마크, 7종 GPU, 14개 모델 계열, 38개 모델, 87개 추론 설정까지 돌렸습니다. 이 정도면 “빠른 것 같더라” 수준의 이야기는 아닙니다.

![정확도와 평균 지연을 함께 놓은 Time to Ground Figure 1. 정확한 클릭도 늦으면 실제 자동화에서는 병목이 됩니다.](/media/2026-12-04-huggingface-top5-agent-shift/gui-efficiency-paper.png)

단순 과제에서는 최신 에이전트가 인간 전문가의 효율에 가까워졌습니다. 작은 표적, 복잡한 인터페이스, 즉시 반응이 필요한 상황에서는 전부 크게 뒤처졌구요.

오래 생각하고 화면을 확대하면 정확도는 오를 수 있습니다. 근데 대체로 전체 효율은 떨어졌습니다. 시각 토큰을 적당히 줄였을 때 일부 모델의 효율이 좋아진 결과도 나왔습니다.

GUI 에이전트의 성적표는 성공률 × 지연 × 하드웨어로 봐야 합니다. 같은 모델도 GPU가 달라지면 가장 효율적인 설정이 달랐거든요. 자동화 도입표에 정확도 한 칸만 넣으면 이 차이가 사라집니다.

## 2위 PuzzleMixEscape: 81.8%가 9.1%로 떨어진 이유

[PuzzleMixEscape](https://arxiv.org/abs/2612.00725)는 94개 3D 탈출방을 만들었습니다. 탐색 범위와 퍼즐 복잡도를 교차해 네 단계 난이도로 나누고, 공간 이해·코드·도구 사용 등 여섯 능력을 함께 봅니다.

정적인 이미지 한 장에 답하는 시험과는 조건이 다릅니다. 에이전트가 직접 방을 둘러보고 단서를 모으며, 자기 행동으로 바뀐 환경을 다시 읽어야 합니다.

![PuzzleMixEscape Figure 1. 3D 공간 탐색, 장기 계획, 공간·물리·논리 추론을 한 탈출방 안에서 함께 평가합니다.](/media/2026-12-04-huggingface-top5-agent-shift/puzzlemixescape-paper.png)

단서가 가까이 있고 퍼즐을 독립적으로 풀 때 탈출률은 최대 81.8%였습니다. 넓은 공간을 탐색하면서 복잡한 퍼즐까지 함께 풀게 하자 최고 성적이 9.1%로 추락했습니다. 인간 참가자는 모든 레벨을 탈출했습니다.

81.8%가 9.1%로 떨어졌는데, 모델이 단서를 못 찾은 게 주원인은 아니었습니다. 궤적을 보면 핵심 단서를 찾고 목적 있는 행동도 합니다.

문제는 방금 한 물리적 행동이 실패했다는 사실을 화면에서 다시 읽는 것, 그리고 여러 단계 계획의 상태를 오래 유지하는 것이었습니다. 아는 것과 끝까지 해내는 것 사이가 이만큼 벌어진 겁니다.

연구진은 기억 정리와 다음 행동 선택을 분리한 `CoordMem`을 제안했습니다. 관련 있는 기억만 골라 보여주자 탈출률이 4.2%p 올랐고, 전체 기억을 그대로 넣었을 때는 이득이 0이었습니다.

<span style="background-color: #fff59d"><strong>관련 기억만 골라 넣으면 +4.2%p, 전부 넣으면 0.</strong></span> 긴 컨텍스트를 기억력으로 착각하면 안 되는 숫자입니다.

## 3위 Recurloop Transformer: 같은 가중치를 두 방향으로 쓴다

[Recurloop Transformer](https://arxiv.org/abs/2612.03907)는 에이전트 논문은 아닙니다. 그래도 상위 5편의 흐름에서 빼기 어렵습니다. 모델 크기를 키우는 대신 같은 가중치를 더 잘 재사용할 수 있는지 묻는 연구거든요.

깊이 방향 loop는 한 토큰을 같은 층에 여러 번 통과시킵니다. 토큰 방향 loop는 이전 위치의 최종 상태를 다음 토큰으로 넘깁니다.

둘을 단순히 합치면 현재 토큰의 정체성과 누적 이력이 한 표현 안에서 충돌했습니다. 연구진은 현재 토큰을 훼손하지 않은 경로로 남기고, 게이트형 피드백·비대칭 2스트림·주기적 다중 패스를 결합했습니다.

![Recurloop Figure 1. 열 개 과제 평균, 학습 FLOPs, 같은 loss에 도달하는 계산량을 기준선과 비교합니다.](/media/2026-12-04-huggingface-top5-agent-shift/recurloop-paper.png)

113M부터 1.3B 파라미터까지 같은 토큰·FLOPs 조건에서 표준 Transformer와 loop 기준선을 모두 앞섰습니다.

최대 2.39배 FLOP 효율, H100 기준 1.64~1.85배 학습 속도 향상. 데이터 반복을 빼도 FLOP 효율은 2.0배였습니다.

1.3B 모델은 열 개 과제 평균과 네 개 수학·코딩 벤치마크에서 Qwen3.5-2B-Base를 앞섰습니다. full-prefix decoding과 Parallel KV caching을 적용하면 1.3B에서 7.6점이 더 올랐고, 단일 패스 디코딩 속도의 87~93%를 유지했습니다.

다만 “작은 모델이 큰 모델을 이겼다”만 떼면 설명이 반쪽입니다. 반복 계산을 더 쓰고 디코딩 방식도 맞춰야 합니다. <span style="background-color: #fff59d"><strong>공짜 성능이 생긴 게 아니고, 파라미터·FLOPs·벽시계 시간의 배분을 다시 짠 겁니다.</strong></span>

## 4위 Seoul World Model 2: 서울을 어디서 볼지도 정한다

NAVER AI Lab의 [Seoul World Model 2](https://arxiv.org/abs/2612.05086)는 이번 다섯 편 중 제일 눈에 들어왔습니다. 실도시 월드 모델에 자연어 요청을 주면 에이전트가 지형·건물 같은 지리공간 기록을 읽고 사건이 벌어질 범위를 판단합니다.

그리고 어떤 높이와 경로에서 봐야 하는지도 정합니다. 홍수는 내려다봐야 범위가 보이고, 도로에 나무가 쓰러진 장면은 지상에서 봐야 하니까요.

기존 SWM1은 사람이 텍스트 프롬프트와 카메라 경로를 지정했고 지상 시점만 다뤘습니다. SWM2는 이 결정을 에이전트 워크플로우로 옮겼고 항공 시점까지 다룹니다.

![Seoul World Model 2 Figure 1. 서울의 실제 지리 정보를 바탕으로 관측 높이와 카메라 이동을 계획한 뒤 영상을 합성합니다.](/media/2026-12-04-huggingface-top5-agent-shift/seoul-world-model-2-paper.png)

검색한 도시 이미지를 바로 영상으로 만들지는 않습니다. 사건의 범위와 진행을 반영하면서 주변 도시 경관을 보존한 simulation draft를 먼저 만들고, 월드 모델이 그 상태들 사이의 움직임을 합성합니다.

지상·항공 영상을 함께 학습하고 카메라 이동을 공통 척도로 정규화했습니다. 그래서 두 고도에서 같은 카메라 제어를 쓸 수 있습니다.

<span style="background-color: #fff59d"><strong>SWM1 대비 지상 FVD 27.3% 감소, 항공 카메라 오차 65.9% 감소.</strong></span> 화질 숫자도 좋지만 저는 앞단이 더 흥미롭습니다.

<span style="background-color: #fff59d"><strong>SWM2는 상황을 해석하고 관찰 위치까지 계획합니다.</strong></span> 장면 합성 전에 “이 사건은 어디서 봐야 하나”를 계산하는 녀석이 붙은 겁니다.

## 5위 Agentic Geometric Perception: 샘플마다 비전 코드를 다시 짠다

[Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)은 카메라 자세 추정, 물체 자세 추정, 포인트 추적, 뷰 합성 같은 3D 비전 과제를 다룹니다. 보통은 사람이 미리 만든 고정 추론 파이프라인을 실행합니다.

이 연구는 coding agent에게 이미지나 영상, 자연어 과제, 기존 비전 도구를 줍니다. 그러면 에이전트가 샘플마다 프로그램을 새로 작성하고 실행합니다.

![Agentic Geometric Perception Figure 1. 입력별로 만든 프로그램이 16개 벤치마크 설정에서 기존 방법과 비교됩니다.](/media/2026-12-04-huggingface-top5-agent-shift/agentic-geometric-perception-paper.png)

별도의 과제별 학습 없이 12개 과제, 16개 벤치마크 설정 중 15개에서 기존 최강 방법을 앞섰습니다. 정확도 향상은 최대 5.8배였습니다.

16개 벤치마크 설정 중 15개 우위, 최대 정확도 향상 5.8배. 5.8배는 가장 큰 향상폭입니다. 모든 과제 평균값으로 제시된 수치는 아닙니다.

여기서 agentic이라는 말은 도구 호출 횟수를 뜻하지 않습니다. 입력을 보고 어떤 단서를 믿을지 정하고, 중간 결과를 검사하며, 실패하면 추론 절차 자체를 바꿉니다.

입력별 예외에 강하고, 에이전트가 만든 코드를 보면 어떤 조합이 통했는지도 조사할 수 있습니다. 반대편 비용도 있습니다. 샘플마다 test-time computation을 쓰니 실행 시간·재현성·안전한 코드 실행 환경까지 같이 재야 합니다.

<span style="background-color: #fff59d"><strong>모델 정확도 표에 하네스와 실행 비용이 같이 들어오기 시작했습니다.</strong></span>

## 결과: 모델 다음 병목은 실행 루프다

- `Time to Ground`: 맞혔는지에 사람 기준 응답 시간을 더함
- `PuzzleMixEscape`: 문제 풀이에 장기 상태 유지와 행동 완료를 더함
- `Recurloop`: 파라미터 크기에 계산 재사용 방식을 더함
- `SWM2`: 장면 생성에 관찰 위치와 경로 계획을 더함
- `Agentic Geometric Perception`: 고정 추론에 입력별 절차 탐색을 더함

<span style="background-color: #fff59d"><strong>다섯 편에서 반복된 병목은 실행 루프였습니다.</strong></span> 무엇을 기억할지, 실패를 어떻게 알아챌지, 어느 하드웨어에서 얼마나 걸릴지, 절차를 언제 바꿀지를 함께 재고 있습니다.

모델 이름만 비교하면 이 부분이 안 보입니다. 모델이 똑똑해진 뒤에 남은 멍청비용이 어디서 생기는지, 논문들이 이제 그 계산서를 내밀기 시작한 셈이죠.

## 한계: 수치를 읽을 때 지킬 조건

- HF 추천수는 관심도 신호이며 동료평가 결과는 아닙니다.
- 각 수치는 논문 저자가 선택한 데이터·기준선·하드웨어에서 나온 결과입니다.
- Recurloop 효율은 반복 계산과 전용 디코딩 구성을 포함해 읽어야 합니다.
- PuzzleMixEscape의 9.1%와 인간 100%는 해당 94개 레벨에서 나온 결과입니다.
- Agentic Geometric Perception의 최대 5.8배는 가장 큰 향상폭입니다. 전체 평균값으로 제시된 수치는 아닙니다.

<span style="background-color: #fff59d"><strong>추천수도 성능 수치도 조건을 떼고 가져가면 바로 과장됩니다.</strong></span> 그래서 이번 글에서는 보고값과 제가 읽은 판단을 섞지 않고 구분했습니다.

## 제가 직접 확인한 것

제가 Hugging Face 12월 4일 목록 78편을 수집하고 추천수로 다시 정렬했습니다. 상위 5편은 초록만 읽은 게 아니라 PDF 본문을 내려받아 봤고, 실험 조건과 수치를 대조했습니다.

Recurloop 코드 저장소와 Seoul World Model 2 프로젝트 페이지는 링크가 실제로 열리는 것까지 확인했구요. 다만 다섯 논문의 코드와 벤치마크를 이 머신에서 직접 실행은 못 했습니다. 이 글의 숫자는 전부 논문 보고값이에요.

## 자주 묻는 질문

추천수 1~5위가 논문 품질 순위인가요?  
2026년 12월 7일 수집 시점의 관심도 순위입니다. 추천수는 계속 바뀌고 동료평가 결과도 아닙니다.

다섯 논문의 결과를 직접 재현했나요?  
PDF 본문과 공개 링크는 확인했지만 코드와 벤치마크를 직접 실행은 못 했습니다. 본문 수치는 각 논문 보고값입니다.

다섯 편에서 가장 반복된 문제는 무엇이었나요?  
기억 선택, 행동 실패 감지, 지연, 입력별 절차 변경이었습니다. 모델이 답을 아는 것과 실제 환경에서 끝까지 수행하는 것 사이의 문제입니다.

저는 당분간 새 모델 이름보다 이 실행 루프를 어떻게 재는 논문이 나오는지 더 보려고 합니다. 답을 아는 모델은 많아졌고, 방금 자기가 실패한 줄 아는 녀석은 아직 귀합니다.

## 원문

- [Hugging Face Daily Papers — 2026-12-04](https://huggingface.co/papers/date/2026-12-04)
- [Time to Ground: Can GUI Grounding Match Human Efficiency?](https://arxiv.org/abs/2611.41659)
- [PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act](https://arxiv.org/abs/2612.00725)
- [Recurloop Transformer: Superposition Across Depth and Tokens](https://arxiv.org/abs/2612.03907) · [코드](https://github.com/zgcagi/Recurloop)
- [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086) · [프로젝트](https://seoul-world-model-2.github.io)
- [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)

이미지는 각 논문의 Figure 1을 인용했습니다. 추천수는 2026년 12월 7일 수집 시점 기준입니다.

이 글은 제가 Hugging Face 목록과 논문 5편의 본문을 읽고, 일부는 에이전트를 활용해 수치와 링크를 확인한 내용으로 발행하였습니다.
