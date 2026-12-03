---
title: "Modeling Diversity Decay in Synthetic Retraining"
title_ko: "합성 데이터 재학습에서의 다양성 감소 모델링"
category: manuscripts
permalink: /publication/2026-diversity-decay/
date: 2026-09-01
authors: "Juho Lee"
authors_ko: "이주호"
note: 'Mentored by Professor <a href="https://www.haifeng-xu.com/">Haifeng Xu</a> (University of Chicago) through the Seoul Research Program.'
note_ko: 'Seoul Research Program에서 시카고대학교 <a href="https://www.haifeng-xu.com/">Haifeng Xu</a> 교수의 지도를 받아 작성했습니다.'
venue: 'Under review at the <a href="https://journaljyi.org">Journal of Youth Impact</a>'
venue_ko: '<a href="https://journaljyi.org">Journal of Youth Impact</a> 심사 중'
excerpt: "How the diversity of a generative model's outputs decays when it is retrained on its own samples, in a Gaussian model and a CVAE trained on MNIST."
excerpt_ko: "생성 모델을 자신의 샘플로 재학습시킬 때 출력 다양성이 줄어드는 과정을 가우시안 모델과 MNIST로 학습한 CVAE에서 분석했습니다."
links:
  - label: "PDF (LaTeX)"
    url: /files/DiversityDecayTex.pdf
  - label: "PDF (Word)"
    url: /files/DiversityDecayWord.pdf
  - label: "Code: Gaussian"
    label_ko: "코드: 가우시안"
    url: /portfolio/gaussian-toy-model/
  - label: "Code: CVAE/MNIST"
    label_ko: "코드: CVAE/MNIST"
    url: /portfolio/diversity-decay-synthetic-retraining/
---

<div lang="en" markdown="1">

When generative models are retrained on their own synthetic data, the diversity of their outputs can decay over generations, a problem known as model collapse. This paper studies that decay in two settings. First, a Gaussian model gives a proof of diversity loss, supported by simulation. Second, a CVAE trained on MNIST compares three retraining strategies: no filtering, verifier filtering, and verifier filtering combined with real data. The main finding is that common metrics can miss or misrepresent diversity loss.

</div>
<div lang="ko" markdown="1">

생성 모델을 자신이 만든 합성 데이터로 다시 학습시키면 세대가 지날수록 출력의 다양성이 줄어들 수 있으며, 이를 모델 붕괴(model collapse)라고 합니다. 이 논문은 두 가지 설정에서 이 현상을 분석합니다. 먼저 가우시안 모델에서 다양성이 감소한다는 것을 증명하고 시뮬레이션으로 확인합니다. 다음으로 MNIST로 학습한 CVAE에서 세 가지 재학습 방식(필터링 없음, 검증기 필터링, 검증기 필터링과 실제 데이터 혼합)을 비교합니다. 주요 결론은 흔히 쓰이는 지표가 다양성 감소를 놓치거나 잘못 나타낼 수 있다는 것입니다.

</div>
