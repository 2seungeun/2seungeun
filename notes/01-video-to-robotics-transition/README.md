# 비디오 모델은 어떻게 로보틱스로 이어졌나

**한국어** | [English](english.html)

<p class="article-byline">By <a href="https://www.linkedin.com/in/lee-seungeun" rel="author me">이승은</a> · 2026년 9월 1일 작성 · 2026년 12월 1일 기준</p>

비디오를 연구하던 사람들이 로보틱스로 많이 넘어간 것 같다는 인상에서 시작했다. 소속만 따라가서는 그 흐름이 잘 보이지 않았다. 어떤 비디오 문제를 풀었고, 그 표현이나 예측 구조가 로봇에서 무슨 역할을 맡았는지를 함께 봐야 했다.

이 글은 연구자 **46명**과 자료 **88건**을 연결한 지도다. 자료는 연구 논문 86편과 공식 프로젝트 기사·발표 2건으로 구성된다. 연구자 가운데 **30명**은 서로 다른 대표 비디오 논문과 로봇 논문의 인용수를 바탕으로 Bridge Impact를 계산했다. 자료·인용수 확인 기준일은 **2026년 12월 1일**이다.

| 자료의 쓰임 | 건수 | 포함 기준 |
|---|---:|---|
| 직접 연결 | 43 | 비디오 생성·예측·시간적 표현이 로봇 문제에 사용된 논문 또는 공식 프로젝트 자료 |
| 주변 사례·기술 계보 | 24 | 상호작용형 시뮬레이션, 비교 기준, 예측 구조를 설명하지만 직접적인 물리 로봇 전이 근거는 부족한 자료 |
| 한쪽 분야의 기준점 | 21 | 연구자의 비디오 또는 로보틱스 작업을 확인하는 대표 논문 |

한 논문에 여러 연구자가 참여할 수 있고 한 연구자도 여러 자료에 등장한다. 따라서 연구자 수와 논문 수는 다른 단위다. 차트에서는 각 연구자와 자료에 주된 분류를 하나씩 부여해 중복 집계를 피했다.

## 사람의 이동보다 연구 영역의 연결이 더 두드러졌다

| 유형 | 인원 | 의미 |
|---|---:|---|
| Switcher | 1 | 주 연구 주제나 조직이 비디오에서 로보틱스·월드 모델로 뚜렷하게 이동 |
| Bridger | 34 | 두 분야에서 작업했거나 기술을 직접 연결 |
| Native hybrid | 11 | 비교적 이른 시기부터 비디오와 로보틱스를 함께 연구 |
| **합계** | **46** | 연구자별로 한 번만 집계 |

이 표본에서는 좁은 의미의 분야 전환보다 두 영역을 오가며 연구를 연결하는 경우가 많았다. 이는 사람들의 경력 이동을 전수조사한 통계가 아니라, 확인 가능한 논문·저자 근거로 만든 표본의 특징이다. 나 역시 비디오에서 월드 모델을 거쳐 로보틱스로 관심이 옮겨졌기에 이 연결이 궁금했다.

![연구자 전환 유형](assets/researcher_transition_types.png)

## 비디오에서 가져온 구조와 로봇에서 맡은 역할

비디오 생성과 이해를 크게 나누는 것만으로는 연결 방식이 잘 드러나지 않는다. 이 글의 세로축은 **비디오 쪽에서 가져온 구조**, 가로축은 **로봇에서 쓰이는 주된 역할**을 뜻한다.

| 코드 | 비디오 쪽 구조 | 분류의 경계 |
|---|---|---|
| G1 | 시각 생성 | 로봇 행동이 핵심 입력이 아닌 이미지·비디오 생성 |
| G2 | 행동 조건부 미래 예측 | 명시적·잠재적·언어로 표현한 제어 행동을 조건으로 미래 상태 예측 |
| G3 | 시각 상태·행동 생성 | 하나의 모델에서 미래 시각·상태 정보와 행동을 공동 또는 순차 생성 |
| U1 | 의미·행동 이해 | 비디오의 사건·행동·장면 의미를 표현 |
| U2 | 모션·트래킹 이해 | 모션, 포인트 궤적, 상호작용, affordance를 표현 |
| U3 | 잠재 표현 예측 | 픽셀 복원 대신 미래 또는 마스킹된 잠재 표현을 예측 |
| VL | 비디오·언어 학습 | 시간적 비디오 정보와 언어를 정렬하거나 함께 추론 |
| Mixed | 여러 능력을 제공하는 모델 계열 | 하나의 모델군을 여러 실험처럼 중복 집계하지 않고, 작업별 능력을 분류 설명에 기록 |

G2의 언어 조건은 상태를 바꾸는 행동을 지정해야 한다. 단순한 장면 설명만으로 G2가 되지는 않는다. 로봇 모델이 언어를 입력받는다는 사실만으로 VL로 분류하지도 않는다. G3는 출력 구조에 관한 분류이므로, 비디오 사전학습 가중치를 실제로 이전했는지는 별도로 확인해야 한다.

![연구자의 비디오 출발점과 로봇 역할](assets/architecture_to_robot_role.png)

연구자 기준 G1은 planning에 5명으로 가장 많이 연결된다. 자료 기준으로는 G2가 19건으로 가장 크고, world simulation 9건과 planning 7건이 중심이다. 이 차이는 연구자별 대표 경로와 논문별 활용 경로가 같은 분포일 필요가 없음을 보여준다.

![직접 연결 자료의 구조와 로봇 역할](assets/bridge_paper_mechanism_to_robot_role.png)

### 미래 장면에서 실행 가능한 행동으로

[VERA](https://arxiv.org/abs/2605.27817)는 행동 조건이 없는 비디오 계획기와 로봇별 inverse dynamics model을 나눈다. [RoFacto](https://arxiv.org/abs/2607.22535)는 제어기·기구학·로봇 렌더링으로 행동 조건을 구성하고 모델이 장면의 반응을 예측하게 한다. 두 사례는 비디오의 미래 장면과 특정 로봇의 실행 사이에 어떤 인터페이스가 필요한지를 구체화한다.

[Track2Act](https://arxiv.org/abs/2405.01527)는 포인트 트래킹을 로봇 제어에 연결하는 U2 경로다. [V-JEPA 2](https://arxiv.org/abs/2506.09985)는 잠재 공간의 예측을 계획에 사용한다. 이처럼 미래 정보를 사용하더라도 픽셀을 생성하는 모델과 표현을 예측하는 모델은 구분할 필요가 있다.

### 행동 생성에 어떤 미래 정보가 필요한가

[WorldScape Policy 2.0](https://arxiv.org/abs/2607.18840)은 영상·행동 모델에 시각 및 이벤트 메모리를 결합한다. [ModAR](https://arxiv.org/abs/2609.17524)는 미래의 track·feature·depth 등 여러 정보를 순차 생성한 뒤 행동을 예측한다. ModAR는 from-scratch 학습이므로 결과를 비디오 사전학습의 효과로 해석해서는 안 된다.

[What Visual Representations Do World Action Models Need?](https://arxiv.org/abs/2610.13024)는 표현 종류와 결합 방식을 통제해 비교한다. 이 사례들은 영상이 보기 좋게 복원되는가와 별개로, 조작에 필요한 미래 정보가 행동 모델에 전달되는지를 묻게 한다. [Cosmos 3](https://arxiv.org/abs/2606.02800)처럼 추론·생성·행동 모델링을 함께 제공하는 계열은 Mixed로 한 번 집계하고 개별 작업의 능력은 따로 설명한다.

### 예측한 결과를 학습 과정으로 되돌리기

월드 모델은 실행 중 계획뿐 아니라 무엇을 더 학습할지 결정하는 데도 쓰인다. [RoboCoach](https://arxiv.org/abs/2609.39685)는 상상한 하위 작업 실패를 이용해 시연 수집 대상과 expert 업데이트를 정한다. [Repair-and-Reject](https://arxiv.org/abs/2610.04913)는 행동과 예측 영상의 일관성을 보정한 뒤 불리한 행동 샘플을 정책 후학습에 사용한다. [Rectified Generative Replay](https://arxiv.org/abs/2610.18038)는 생성한 관측·행동 rollout으로 과거 작업을 복습하며, 작업 완료 판정과 일관성 필터링을 적용한다.

이 세 경로는 표의 **Policy improvement**로 집계했다. 같은 R²-WAM 약칭을 쓰는 Repair-and-Reject, Representation Recipe, Rectified Generative Replay는 서로 다른 논문이므로 제목과 arXiv ID로 구분한다. 이 글에서 읽은 공통 흐름은 비디오 예측이 계획·정책의 입력을 넘어 데이터 수집, 정책 개선, 능력 보존을 잇는 학습 과정에 들어간다는 것이다.

<details markdown="1">
<summary><strong>게임·상호작용형 월드 모델의 경계</strong></summary>

[Genie](https://arxiv.org/abs/2402.15391)와 [GameNGen](https://arxiv.org/abs/2408.14837)은 행동 조건부 상태 예측이라는 점에서 G2지만, 해당 논문만으로 물리 로봇 전이가 확인되지는 않는다. 언어로 상태 변화를 지정하는 Pandora와 Promptable Game Models도 이런 기술 계보를 설명하는 맥락에 놓인다. [Genie 4 공식 발표](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/)의 휴머노이드 작업 시뮬레이션 역시 실제 하드웨어 정책 전이가 입증된 결과와 구분했다.

![상호작용형 월드 모델 계보](assets/interactive_g2_lineage.png)

</details>

## 두 분야에서 확인한 대표 작업과 인용수

Bridge Impact는 서로 다른 대표 비디오 논문과 로봇 논문이 있고, 양쪽 작업이 중요하다고 분류된 연구자 30명에 대해 계산했다. 46명 중 서로 다른 논문 쌍을 확인한 사람은 34명이며, 나머지 4명은 중요도 선정 조건에 해당하지 않아 점수를 부여하지 않았다. 같은 브리지 논문 한 편을 양쪽에 쓰는 11명과 공식 프로젝트 역할 근거를 사용하는 1명도 점수 계산에서 제외했다.

$$
\mathrm{Bridge\ Impact}=\sqrt{(C_{video}+1)(C_{robotics}+1)}\times w_{evidence}
$$

High는 1.0, Medium은 0.8이다. 직접 저자 또는 공식 근거가 충분히 확인되는 연결을 High로, 한쪽 근거가 간접적이거나 충분히 확인되지 않은 연결을 Medium으로 분류한다. 이는 표본의 연결 근거를 보수적으로 반영하는 규칙이며 통계적으로 추정한 가중치는 아니다. 동점에는 같은 순위를 주고 다음 순위는 건너뛴다.

| 순위 | 연구자 | 대표 비디오 논문 · 인용수 | 대표 로봇 논문 · 인용수 | Bridge Impact |
|---:|---|---|---|---:|
| 1 | Adrien Bardes | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Mahmoud Assran | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Nicolas Ballas | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Quentin Garrido | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 1 | Yann LeCun | [V-JEPA](https://arxiv.org/abs/2404.08471) · 940 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 1,172.92 |
| 6 | Jinwei Gu | [Cosmos](https://arxiv.org/abs/2501.03575) · 1,210 | [Cosmos Policy](https://arxiv.org/abs/2601.16163) · 580 | 838.80 |
| 7 | Chelsea Finn | [Deep Visual Foresight](https://arxiv.org/abs/1610.00696) · 950 | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | 731.72 |
| 7 | Sergey Levine | [Deep Visual Foresight](https://arxiv.org/abs/1610.00696) · 950 | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | 731.72 |
| 9 | Agrim Gupta | [WALT](https://arxiv.org/abs/2312.06662) · 425 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 568.62 |
| 9 | Fei-Fei Li | [WALT](https://arxiv.org/abs/2312.06662) · 425 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 568.62 |
| 11 | Yilun Du | [UniPi](https://arxiv.org/abs/2302.00111) · 928 | [RoboDreamer](https://arxiv.org/abs/2404.12377) · 322 | 547.78 |
| 12 | Frederik Ebert | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | [RoboNet](https://arxiv.org/abs/1910.11215) · 463 | 511.11 |
| 12 | Sudeep Dasari | [Visual Foresight](https://arxiv.org/abs/1812.00568) · 562 | [RoboNet](https://arxiv.org/abs/1910.11215) · 463 | 511.11 |
| 14 | Thomas Brox | [FlowNet](https://arxiv.org/abs/1504.06852) · 5,169 | [FlowControl](https://arxiv.org/abs/2007.00291) · 33 | 419.26 |
| 15 | Linxi Fan | [MineDojo](https://arxiv.org/abs/2206.08853) · 209 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 399.24 |
| 15 | Yuke Zhu | [MineDojo](https://arxiv.org/abs/2206.08853) · 209 | [VIMA](https://openreview.net/forum?id=oU2DzdTI94) · 758 | 399.24 |
| 17 | Ming-Yu Liu | [Video-to-Video Synthesis](https://arxiv.org/abs/1808.06601) · 988 | [PointWorld](https://arxiv.org/abs/2601.03782) · 157 | 395.30 |
| 18 | Deepak Pathak | [Watching Objects Move](https://arxiv.org/abs/1612.06370) · 528 | [WHIRL](https://arxiv.org/abs/2207.09450) · 172 | 302.52 |
| 19 | Russell Mendonca | [Video Affordances (VRB)](https://arxiv.org/abs/2304.08488) · 415 | [Structured World Models (SWIM)](https://arxiv.org/abs/2308.10901) · 197 | 287.00 |
| 20 | Yusuf Aytar | [Motion Prompting](https://arxiv.org/abs/2412.02700) · 233 | [RoboCat](https://arxiv.org/abs/2306.11706) · 349 | 286.18 |
| 21 | Shikhar Bahl | [Video Affordances (VRB)](https://arxiv.org/abs/2304.08488) · 415 | [WHIRL](https://arxiv.org/abs/2207.09450) · 172 | 268.27 |
| 22 | David Fan | [Motion-Guided Masking](https://arxiv.org/abs/2308.12962) · 48 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) · 1,461 | 267.65 |
| 23 | Abhinav Gupta | [Track2Act](https://arxiv.org/abs/2405.01527) · 289 | [Gen2Act](https://arxiv.org/abs/2409.16283) · 229 | 258.26 |
| 23 | Homanga Bharadhwaj | [Track2Act](https://arxiv.org/abs/2405.01527) · 289 | [Gen2Act](https://arxiv.org/abs/2409.16283) · 229 | 258.26 |
| 25 | Xiaolong Wang | [Cycle-Consistency of Time](https://arxiv.org/abs/1903.07593) · 597 | [Human Grasp Affordance](https://arxiv.org/abs/2204.02320) · 91 | 234.55 |
| 26 | Ivan Laptev | [Space-Time Interest Points](https://www.csc.kth.se/cvap/abstracts/LapLin03-ICCV.html) · 1,281 | [Video-Conditioned Policies](https://arxiv.org/abs/2305.06289) · 38 | 223.60 |
| 27 | Dinesh Jayaraman | [Time-Agnostic Prediction](https://arxiv.org/abs/1808.07784) · 88 | [LIV](https://arxiv.org/abs/2306.00958) · 317 | 168.23 |
| 28 | Jiajun Wu | [Visual Dynamics](https://arxiv.org/abs/1607.02586) · 224 | [Dream2Flow](https://arxiv.org/abs/2512.24766) · 50 | 107.12 |
| 29 | Cordelia Schmid | [Video-Conditioned Policies](https://arxiv.org/abs/2305.06289) · 38 | [ViViDex](https://arxiv.org/abs/2404.15709) · 90 | 59.57 |
| 30 | Oliver Groth | [RELATE](https://arxiv.org/abs/2007.01272) · 62 | [Mastering Stacking](https://arxiv.org/abs/2312.11374) · 17 | 33.67 |

인용수는 **2026년 12월 1일 OpenAlex의 cited_by_count**로 통일했다. 신규 매칭은 제목·저자·DOI를 대조했고, 여러 버전의 인용수를 더하지 않았다. Visual Dynamics는 OpenAlex가 연결한 2018년 저널 확장판 레코드의 인용수를 한 번 사용했다. Space-Time Interest Points의 저자 레코드에 이름 없이 Laptev만 표시되는 경우는 공식 KTH 자료와 대조했다. Visual Dynamics는 OpenAlex에서 2018년 확장판으로 연결되는 레코드를 사용하므로 그 값은 한 번만 반영했다. 관측된 0과 인용수 적용 대상이 아닌 공식 기사·발표는 구분한다.

### 오래된 논문의 누적 효과를 함께 보기

$$
\mathrm{Citations\ per\ year}=\frac{\mathrm{Observed\ citations}}{\max(1,\ 2026-\mathrm{first\ publication\ year}+1)}
$$

이 보정은 월 단위 인용 속도나 분야 정규화가 아니다. 최초 공개 연도를 기준으로 오래된 논문의 누적 이점을 거칠게 점검하는 용도다.

![직접 연결 자료의 누적·연차 보정 인용수](assets/top_bridge_papers_by_citations.png)

이 점수는 분야 전체나 연구자 경력의 우열을 평가하지 않는다. 두 분야에서 작업한 사람을 먼저 고른 뒤 대표 논문 두 편을 비교하므로 표본 선정의 영향을 받는다. 공동저자별 기여를 인용수로 분리할 수도 없다. 연구자별 논문 쌍은 연결 근거이며, 두 논문의 가중치나 구조가 실제로 이전됐다는 증거와는 다르다.

## 조사 데이터와 범위

[조사 데이터 내려받기](video_to_robotics_architecture_pilot.xlsx) · [전체 자료](data/references.json) · [연구자](data/researchers.json) · [인용 출처](data/citation_records.json)

엑셀과 데이터에는 88건 전체의 분류·출처·인용수, 연구자 46명의 근거, 30명의 점수, 차트 집계가 연결되어 있다. 이 지도는 공개 근거를 확인한 선별 표본이며 모든 연구자와 논문을 포괄하지 않는다. 현재 소속만으로 전환을 판단하지 않고, 개인별 저자 또는 프로젝트 근거와 비디오·물리 로봇 연결을 함께 확인했다.

<p class="article-copyright">© 2026 Seungeun Lee. All rights reserved.</p>
