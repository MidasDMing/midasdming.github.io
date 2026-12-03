---
layout: post
date: 2026-12-02 07:59:00-0400
title: Code for our method <b>&#34;Learning Data-free Universal Adversarial Perturbation with Hybrid Priors and Gradient-Guided Sharpness Regularization (NeurIPS'26)&#34;</b> is released!
inline: false
related_posts: false
---

### <b>Learning Data-free Universal Adversarial Perturbation with Hybrid Priors and Gradient-Guided Sharpness Regularization</b>

***

<b> Zhi Tan, Jiazheng Cui, Wenwen Zhang, Yiran Liu, Guodong Liu, Chris Ding, Di Ming&#42;</b>&#59; The Fortieth Annual Conference on Neural Information Processing Systems (NeurIPS), 2026.

***

#### <b>Abstract</b>

Universal adversarial perturbations (UAPs) aim to learn a single input-agnostic perturbation that consistently induces misclassification across diverse inputs, exposing systemic vulnerabilities of deep models. To enhance practical applicability, data-free UAP methods replace real data with samples drawn from handcrafted synthetic priors and optimize UAPs via activation maximization. However, existing approaches rely on a single synthetic prior throughout training, which biases optimization toward a narrow feature subspace and necessitates costly per-prior tuning. Moreover, the commonly used stochastic gradient ascent (SGA) updates are inherently unstable and tend to converge to sharp regions of the loss landscape, weakening black-box transferability. To overcome these limitations, we propose HPSR-UAP, a data-free framework that couples hybrid-prior reweighting with gradient-guided sharpness regularization. Specifically, we develop a dynamic reweighting mechanism over multiple synthetic priors to mitigate prior bias and avoid overfitting to any single distribution. Building upon this, we introduce a gradient-guided sharpness regularization that smooths the prior-weighted activation loss landscape within a local perturbation neighborhood, promoting updates towards flatter and more transferable directions. Extensive experiments on ImageNet demonstrate that HPSR-UAP outperforms state-of-the-art methods in both white-box and black-box data-free attack settings. We further introduce a multi-granularity block-wise similarity metric that quantifies spatial repetitiveness within UAPs, revealing a strong correlation between structural regularity and attack performance. Code is available at https&#58;&#47;&#47;github&#46;com&#47;AdvML-Group&#47;HPSR-UAP.

***

#### <b>Related Material</b>

&#91;<a href="https://nips.cc/virtual/2026/loc/sydney/poster/155385">html<a>&#93;      &#91;<a href="https://openreview.net/pdf?id=63Fv6QZl1d">paper<a>&#93;      &#91;<a href="https://openreview.net/pdf?id=63Fv6QZl1d.pdf">supp<a>&#93; &#91;<a href="https://github.com/AdvML-Group/HPSR-UAP">code<a>&#93;      &#91;<a href="https://nips.cc/media/PosterPDFs/NeurIPS%202026/155385.png?t=1795685905.3534322">poster<a>&#93;

***

#### <b>Citation</b>
```
@InProceedings{ZhiTan_NeurIPS26_HPSR_UAP,
  title={Learning Data-free Universal Adversarial Perturbation with Hybrid Priors and Gradient-Guided Sharpness Regularization},
  author={Tan, Zhi and Cui, Jiazheng and Zhang, Wenwen and Liu, Yiran and Liu, Guodong and Ding, Chris and Ming, Di},
  booktitle={The Fortieth Annual Conference on Neural Information Processing Systems},
  month = {December},
  year = {2026},
  pages = {}
}
```

***

&#42;Corresponding Author&#58; Di Ming
