---
title: "Diversity Decay: Gaussian Simulation"
title_ko: "다양성 감소: 가우시안 시뮬레이션"
order: 1
excerpt: "Monte Carlo simulation of diversity decay in a 1-D Gaussian model retrained on its own samples."
excerpt_ko: "자신의 샘플로 재학습되는 1차원 가우시안 모델에서 다양성 감소를 확인하는 몬테카를로 시뮬레이션입니다."
note: 'Code for the paper <a href="/publication/2026-diversity-decay/">Modeling Diversity Decay in Synthetic Retraining</a>.'
note_ko: '논문 <a href="/publication/2026-diversity-decay/">합성 데이터 재학습에서의 다양성 감소 모델링</a>의 코드입니다.'
links:
  - label: "GitHub"
    url: https://github.com/juholee10/gaussian-toy-model
  - label: "Paper"
    label_ko: "논문"
    url: /publication/2026-diversity-decay/
---

<div lang="en" markdown="1">

Code for the Gaussian setting of [Modeling Diversity Decay in Synthetic Retraining](/publication/2026-diversity-decay/). Each generation refits a 1-D Gaussian to samples drawn from the previous generation's fit, over 500 independent trials. The simulations compare three settings: no filtering, a fixed-radius verifier, and the verifier with 10% fresh real data each generation.

The CVAE/MNIST experiments are in a separate project: [Diversity Decay: CVAE/MNIST Experiments](/portfolio/diversity-decay-synthetic-retraining/).

</div>
<div lang="ko" markdown="1">

[합성 데이터 재학습에서의 다양성 감소 모델링](/publication/2026-diversity-decay/) 논문의 가우시안 설정 코드입니다. 각 세대마다 이전 세대의 분포에서 뽑은 샘플에 1차원 가우시안을 다시 맞추며, 500번의 독립 시행을 진행합니다. 시뮬레이션은 세 가지 설정을 비교합니다: 필터링 없음, 고정 반경 검증기, 그리고 매 세대 실제 데이터 10%를 섞은 검증기.

CVAE/MNIST 실험은 별도 프로젝트에 있습니다: [다양성 감소: CVAE/MNIST 실험](/portfolio/diversity-decay-synthetic-retraining/).

</div>
