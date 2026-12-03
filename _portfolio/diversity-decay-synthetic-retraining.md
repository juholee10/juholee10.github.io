---
title: "Diversity Decay: CVAE/MNIST Experiments"
title_ko: "다양성 감소: CVAE/MNIST 실험"
order: 2
excerpt: "Recursive retraining of a conditional VAE on its own MNIST samples, with and without a verifier."
excerpt_ko: "조건부 VAE를 자신이 생성한 MNIST 샘플로 반복 재학습시키는 실험으로, 검증기를 쓰는 경우와 쓰지 않는 경우를 비교합니다."
note: 'Code for the paper <a href="/publication/2026-diversity-decay/">Modeling Diversity Decay in Synthetic Retraining</a>.'
note_ko: '논문 <a href="/publication/2026-diversity-decay/">합성 데이터 재학습에서의 다양성 감소 모델링</a>의 코드입니다.'
links:
  - label: "GitHub"
    url: https://github.com/juholee10/diversity-decay-synthetic-retraining
  - label: "Paper"
    label_ko: "논문"
    url: /publication/2026-diversity-decay/
---

<div lang="en" markdown="1">

Code for the CVAE/MNIST experiments of [Modeling Diversity Decay in Synthetic Retraining](/publication/2026-diversity-decay/). A CVAE trained on 500 real MNIST digits is retrained from scratch on its own samples for 50 generations under three conditions: no verifier, a discriminator that keeps the top 10% of samples, and the discriminator plus 10% real data. Each generation is measured with the Vendi Score, Coverage, FID, and held-out reconstruction loss.

The Gaussian simulation is in a separate project: [Diversity Decay: Gaussian Simulation](/portfolio/gaussian-toy-model/).

</div>
<div lang="ko" markdown="1">

[합성 데이터 재학습에서의 다양성 감소 모델링](/publication/2026-diversity-decay/) 논문의 CVAE/MNIST 실험 코드입니다. 실제 MNIST 숫자 500개로 학습한 CVAE를 자신이 만든 샘플로 50세대 동안 처음부터 다시 학습시키며, 조건은 세 가지입니다: 검증기 없음, 상위 10% 샘플만 남기는 판별기, 그리고 판별기에 실제 데이터 10%를 더한 경우. 각 세대는 Vendi Score, Coverage, FID, 검증 데이터 재구성 손실로 측정합니다.

가우시안 시뮬레이션은 별도 프로젝트에 있습니다: [다양성 감소: 가우시안 시뮬레이션](/portfolio/gaussian-toy-model/).

</div>
