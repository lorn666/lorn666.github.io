---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html

---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hi! I am a Master’s student in the <a href = "https://www.ml.cmu.edu/">Machine Learning Department</a> at <a href = "https://www.cmu.edu/">Carnegie Mellon University</a>, advised by Prof. <a href = "https://azanette.com/">Andrea Zanette</a>. I earned my B.Sc. and B.Eng. degree from SCU, where I majored in Statistics and Mathematics and minored in Software Engineering. I was also an exchange student at UC Berkeley during Spring and Summer 2025. My research interest lies in post-training and reinforcement learning. I am always excited to discussing cool ideas and potential collaborations!


# 🔥 News

- 2026.11: 🎉 Our new paper [Reinforcement Learning Can Be Recovered From Its Own Rollouts](https://arxiv.org/abs/2611.33102) is out! Check out the [project page](https://zanette-labs.github.io/rl-rollouts).

- 2026.8: 🎉🎉 Our paper [A Survey on Hallucination in Video Understanding: Taxonomy, Causes, and Mitigation Techniques](https://openreview.net/forum?id=qbO71rVrIG) is accepted at TMLR! Click the [link](https://openreview.net/forum?id=qbO71rVrIG) to check out!

- 2026.4: 🎉 Our paper [A Survey on Hallucination in Video Understanding: Taxonomy, Causes, and Mitigation Techniques](https://github.com/lorn666/video-understanding-hallucination-survey) is released now! 

- 2026.3 🎉 I will be joining **CMU** as a Master’s student in the **Machine Learning Department** in Fall 2026!

- 2025.9: 🎉🎉 Our paper [Solving Inequality Proofs with Large Language Models](https://arxiv.org/abs/2506.07927) is accepted at [NeurIPS 2025](https://nips.cc/Conferences/2025) as a **Spotlight**!

- 2025.1: Finished our new paper [Auto-Verify: A Plug-and-Play Step-wise Verification
and Self-Correction Pipeline in Mathematical Reasoning](https://lorn666.github.io/)!

# 📝 Papers

<!-- RL Rollouts -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/rl_rollouts.png' alt="Preprint"></div></div>
<div class='paper-box-text' markdown="1">

<span class='paper-title'><a href="https://arxiv.org/abs/2611.33102">Reinforcement Learning Can Be Recovered From Its Own Rollouts</a></span>

**Jiayi Sheng**\*, Jingwen Gu\*, Guanning Zeng, Zhaoyi Zhou, Stefano Viel, Qianqian Wang, Fahim Tajwar, Andrea Zanette

<span class='paper-venue'>Preprint, 2026</span>

[**Project**](https://zanette-labs.github.io/rl-rollouts) | [**Paper**](https://arxiv.org/abs/2611.33102)

</div>
</div>

<!-- Video Understanding Survey -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TMLR</div><img src='images/video_hallucination.jpg' alt="TMLR"></div></div>
<div class='paper-box-text' markdown="1">

<span class='paper-title'><a href="https://openreview.net/forum?id=qbO71rVrIG">A Survey on Hallucination in Video Understanding: Taxonomy, Causes, and Mitigation Techniques</a></span>

**Jiayi Sheng**, Wei Luo, Wotao Yin

<span class='paper-venue'>Transactions on Machine Learning Research (TMLR), 2026</span>

[**Paper**](https://openreview.net/forum?id=qbO71rVrIG) | [**Code**](https://github.com/lorn666/video-understanding-hallucination-survey)

</div>
</div>

<!-- IneqMath -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025 Spotlight</div><img src='images/ineqmath.png' alt="NeurIPS 2025 Spotlight"></div></div>
<div class='paper-box-text' markdown="1">

<span class='paper-title'><a href="https://arxiv.org/abs/2506.07927">Solving Inequality Proofs with Large Language Models</a></span>

Pan Lu\*, **Jiayi Sheng**\*, Luna Lyu\*, Jikai Jin, Tony Xia, Alex Gu, James Zou

<span class='paper-venue'>NeurIPS 2025 <span style="color: red;"><b>Spotlight (Top 3% of all submissions)</b></span></span>

[**Project**](https://ineqmath.github.io/) | [**Paper**](https://arxiv.org/abs/2506.07927) | [**Code**](https://github.com/lupantech/ineqmath) | [**Dataset**](https://huggingface.co/datasets/AI4Math/IneqMath) | [**Leaderboard**](https://huggingface.co/spaces/AI4Math/IneqMath-Leaderboard)

</div>
</div>

<!-- OBLR-PO -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026 FLLMPT</div><img src='images/oblrpo.png' alt="NeurIPS 2026 FLLMPT"></div></div>
<div class='paper-box-text' markdown="1">

<span class='paper-title'><a href="https://arxiv.org/abs/2511.23310v4">Variance-Aware Baselines and Adaptive Learning Rates for Reinforcement Learning with Verifiable Rewards</a></span>

Zixun Huang\*, **Jiayi Sheng**\*, Zeyu Zheng

<span class='paper-venue'>NeurIPS 2026 FLLMPT Workshop</span>

[**Paper**](https://arxiv.org/abs/2511.23310v4)

</div>
</div>

<!-- ScholarStack -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint</div><img src='images/scholarstack.png' alt="Preprint"></div></div>
<div class='paper-box-text' markdown="1">

<span class='paper-title'><a href="https://arxiv.org/abs/2609.23735">ScholarStack: Layered Research Asset Orchestration and Cross-Task Reuse for Scientific Agents</a></span>

ScholarSeed AI Team

<span class='paper-note'>Core contributor (alphabetical order by last name): Caoqinwei Gong, Xue Jiang, Wei Luo, Xiaoyu Qiu, <b>Jiayi Sheng</b>, Yi Wang, Zheng Yu, Ao Zhang, Haifan Zhang, Hanwei Zhang, Jihai Zhang</span>

<span class='paper-venue'>Preprint, 2026</span>

[**Paper**](https://arxiv.org/abs/2609.23735)

</div>
</div>

<span class='anchor' id='-coursework'></span>

# 📚 Coursework

- **Selected Math Courses (out of 100):** Probability Theory (100), Multivariable Statistics (99), Mathematical Analysis (99), Ordinary Differential Equations (98), Mathematical Modeling and Experiment (98), Advanced Algebra (96), Function of Real Variable (95), Function of Complex Variable (95), Numerical Analysis (95)

- **Courses at UC Berkeley:** **STAT154** Modern Statistical Prediction and Machine Learning **(A+)**, **CS188** Introduction to Artificial Intelligence **(A+)**, **CS61A** An Introduction to Programming and Computer Science **(A)**


# 🔬 Research Experience

- *2026.09 - Present*, **Carnegie Mellon University**, USA. Advised by Prof. Andrea Zanette.
- *2026.01 - 2026.07*, **DAMO Academy, Alibaba Group**, USA.
- *2025.02 - 2025.08*, **Stanford University**, USA.
- *2024.06 - 2025.01*, **DAMO Academy, Alibaba Group**, USA.
- *2023.06 - 2024.06*, **Thz Lab in College of Mathematics, Sichuan University**, China.



<!-- # 🎖 Honors and Awards

- **National Scholarship**  (10,000 CNY, Top 1%, **twice**)
- Sichuan University "Youth Medal" (Top 0.1%)
- Sichuan University Presidential Scholarship (Top 0.1%)
- Outstanding Graduate of Sichuan Province (Top 5%)
- Excellent Student of Sichuan University (Top 10%)
- Excellent Student Cadre of Sichuan University (Top 10%) -->

  <footer class="footer" style="font-size:0.8em;">
    <div class="content has-text-centered">
      <div style="display: flex; justify-content: center; align-items: center;">
        <div style="max-width:120px; min-width:80px; width:100%; display:flex; justify-content:center;">
          <script type="text/javascript" id="clstr_globe" src="//clustrmaps.com/globe.js?d=XuGCk0QNqefpJaBDYT1hm6U3wH-dIy6LMI2O18TfpCE"></script>
        </div>
      </div>
    </div>
  </footer>