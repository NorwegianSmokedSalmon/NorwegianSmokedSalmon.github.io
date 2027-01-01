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

I am currently a second-year master's student majoring in robotics at Zhejiang University, under the supervision of <a href='https://scholar.google.com/citations?hl=en&user=4RObDv0AAAAJ&view_op=list_works&sortby=pubdate'>Pro. Fei Gao<strong><span id='total_cit'></span></strong></a>. Also, I am fortunate to be advised by <a href='https://scholar.google.com/citations?hl=en&user=DvrngV4AAAAJ'>Pro. Xieyuanli Chen<strong><span id='total_cit'></span></strong></a> at NUDT. Also, I work closely with Xiaoyi Zhong at ZJU, Yiming Wang from SJTU and Zheng Lu from PKU. My research interests now lie in Agentic Manipulation and Distillation. Previously, I studied Multi-Sensor Fusion and Robot Mapping with a concentration on LiDAR Visual Fusion and Multi-Session Mapping, leading the LEMON series of works on multi-robot mapping.

I obtained my Bachelor Degree of Engineering majoring in **Robotics Engineering** with an honor degree at **Chu Kochen Honors College**, **Zhejiang University** in 2025.
During my undergraduate years, I collaborate with <a href='https://scholar.google.com/citations?user=tpOOC4zBfZ8C&hl=en'>Pro. Yu Zhang<strong><span id='total_cit'></span></strong></a>, <a href='https://scholar.google.com/citations?hl=en&user=1hI9bqUAAAAJ'>Pro. Rong Xiong<strong><span id='total_cit'></span></strong></a>, and <a href='https://scholar.google.com/citations?user=N543LSoAAAAJ&hl=en'>Pro. Yue Wang<strong><span id='total_cit'></span></strong></a>. In competitions, I'm the team leader of <a href='https://github.com/ZJUNlict'>ZJUNlict<strong><span id='total_cit'></span></strong></a>, Zhejiang University's team in the <a href='https://ssl.robocup.org/'>RoboCup Soccer Small Size League (SSL)<strong><span id='total_cit'></span></strong></a> from 2024 to 2025, and work as a mentor in 2026.

I am seeking collaborators to work together focusing on **Agentic**, **Distillation**, **Manipulation** and **3D Geometry**. Also, if you want LiDAR Mapping topics, feel free to email me.

<span style="color: red; font-weight: bold;">Open to both Ph.D. opportunities and industry positions.</span>


# 📝 Publications 
**\* denotes equal contribution.**

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2027 Underreview</div><img src='images/Second_Nature.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Second Nature: Consolidating Experience and Reasoning into the Habits of a Robot-Use Agent]()

**Lijie Wang**\*, Yiming Wang\*, Xiaoyu Wang\*, Zheng Lu\*, Zhengbo Zhang, Yi Xiong, Yizhou Hong, Chenqing Wang, Fan Yang, Wei Shan

[**Project**](...) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Robot use-agent distillation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RSS 2027 Underreview</div><img src='images/LEMON-BA.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Slow to Solve, Hard to Determine: One Coarse Operator for Multi-Session LiDAR Bundle Adjustment (LEMON-BA)]()

**Lijie Wang**, Xiaoyi Zhong, Kenghou Hoi, Qianhao Wang, Fei Gao

[**Project**](...) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Efficient multi-session LiDAR global bundle adjustment.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">T-RO 2027 Underreview</div><img src='images/DIVE-Mapping.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DIVE-Mapping: Metric-Divergence-Guided Large-Scale Multi-Session LiDAR Mapping (LEMON-Mapping++)]()

Xiaoyi Zhong\*, **Lijie Wang**\*, Xieyuanli Chen, Yuxin Fan, Shuhang Ji, Kenghou Hoi, Qianhao Wang, Jialiang Hou, Fei Gao

[**Project**](https://github.com/zxyzhong/DIVE-Mapping) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Complete multi-session/robot LiDAR Mapping system.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027 Reject</div><img src='images/ICLR.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Acting in Meters: Learning Metric Interactions for Precise Robotic Manipulation]()

**Lijie Wang**\*, Zheng Lu\*, Yiming Wang\*, Heyang Yu, Kenghou Hoi, Bowen Hu, Di Cui, Tianyu Xin, Haoran Liao, Wanqi Zhong, Xingjie Fan, Yizhao Xu, Ziliang Wang, Fei Gao, Yiming Li

[**Project**](...) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Precise Robotic Manipulation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/prism.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[PrismWAM: Decoupling State Representations in World Action Models](https://arxiv.org/pdf/2610.26564)

Tianyu Xin,\*, Wanqi Zhong,\*, Bowen Hu, Zhangchi Guo,  **Lijie Wang**, Yiming Wang, Haoran Liao, Heyang Yu, Xiaoyu Tian, Zhiding Yu, Yiming Li

[**Project**](https://prism-wam.github.io/) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Physical Representations in World-Action Models.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">T-ASE 2026 $\&$ IROS 2027</div><img src='images/tmech.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[🍋🍋LEMON-Mapping: Loop-Enhanced Large-Scale Multi-Session Point Cloud Merging and Optimization for Globally Consistent Mapping](https://ieeexplore.ieee.org/abstract/document/11593811)

**Lijie Wang**, Xiaoyi Zhong, Ziyi Xu, Kaixin Chai, Anke Zhao, Tianyu Zhao, Changjian Jiang, Qianhao Wang, Fei Gao

[**github**](https://github.com/NorwegianSmokedSalmon/LEMONMapping) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A multi-robot point cloud map fusion and optimization system that can generate locally accurate and globally consistent multi-robot maps, effectively eliminating blur and divergence of the map.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RA-L 2026 $\&$ ICRA 2027</div><img src='images/lidarvggt.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LiDAR-VGGT: Cross-Modal Coarse-to-Fine Fusion for Globally
Consistent and Metric-Scale Dense Mapping](https://ieeexplore.ieee.org/abstract/document/11399876)

**Lijie Wang**, Lianjie Guo, Ziyi Xu, Qianhao Wang, Fei Gao, Xieyuanli Chen

[**github**](https://github.com/NorwegianSmokedSalmon/LiDAR-VGGT) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A novel framework that integrates LiDAR with VGGT to achieve large-scale, dense, metric-accurate, and globally consistent reconstruction.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICRA 2025</div><img src='images/graphicAbstract.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RISED: Accurate and Efficient RGB-Colorized Mapping Using Image Selection and Point Cloud Densification](https://ieeexplore.ieee.org/abstract/document/11127540)

Changjian Jiang\*, **Lijie Wang**\*, Zeyu Wan, Ruilan Gao, Yue Wang, Rong Xiong, Yu Zhang

[**Project**](https://changjianjiang01.github.io/rised-homepage/) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- A offline system for high-precision dense color point cloud reconstruction, which provides a different approach from the current method and proposes a comprehensive and quantitative evaluation standard for colorized point clouds.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/layerroute.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LayerRoute: Action-Conditioned Mixture-of-Layers Routing for Vision-Language-Action Policies](https://arxiv.org/abs/2609.06079)

Zheng Lu, Haoran Liao, Wanqi Zhong, Yunhe Ni, **Lijie Wang**, Xingjie Fan, Zhisheng Chen, Yantang Qu, Meijia Chen, Tianyu Xin, Zirui Song, Yiming Li
[**Project**](https://arxiv.org/abs/2609.06079) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- LayerRoute replaces fixed representation access in VLA policies with action-conditioned routing over VLM layers and explicit action-state reuse..
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RA-L 2026</div><img src='images/rl_flight.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[High-Speed Vision-Based Flight in Clutter with Safety-Shielded Reinforcement Learning](https://ieeexplore.ieee.org/abstract/document/11563604)

Jiarui Zhang, Chengyong Lei, Chengjiang Dai, Kenghou Hoi, **Lijie Wang**, Zhichao Han and Fei Gao

[**Project**](https://ieeexplore.ieee.org/abstract/document/11563604) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- End-to-end high-speed safe flight based on depth map reinforcement learning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RA-L 2026</div><img src='images/fall_recovery.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Agile Fall Recovery for Quadrotors with Bidirectional Thrust via Reinforcement Learning](https://ieeexplore.ieee.org/abstract/document/11743847/)

Anke Zhao, Yuhang Zhong, Kenghou Hoi, Junyu Mou, Junjie Wang, **Lijie Wang**, Jialiang Hou, Fei Gao

[**Project**](https://ieeexplore.ieee.org/abstract/document/11743847/) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- End-to-end Fall Recovery from Any Initial Poses via Reinforcement Learning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Robocup SSL ETDP</div><img src='images/zjunlict2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ZJUNlict Extended Team Paper for Robocup Competition in Salvador, Brazil, 2025.7](https://arxiv.org/abs/2511.01186)

Zifei Wu, **Lijie Wang**, Zhe Yang, Shijie Yang, Liang Wang, Haoran Fu, Yinliang Cai and Rong Xiong

[**Project**](https://github.com/ZJU-RoboCup) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- ZJUNlict’s advancements in robot hardware and software for 2025, developed for participation in the RoboCup competition held in Salvador, Brazil.
</div>
</div>

# 📚 Robotics Projects

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Quadrotor RL</div><img src='https://cdn.jsdelivr.net/gh/calcualatexzy/Flight-RL@main/docs/media/figure8.gif' alt="Flight-RL figure-eight tracking" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Flight-RL: Quadrotor Trajectory Tracking with Reinforcement Learning](https://github.com/calcualatexzy/Flight-RL)

[**Code**](https://github.com/calcualatexzy/Flight-RL)
- A PyBullet + Gymnasium + PPO framework for quadrotor trajectory tracking over nine path families (hover, line, circle, figure eight, helix, slalom, wave, vertical loop, Lissajous) with 2,880 generated reference paths.
- Supports a direct policy (thrust and moments) and a residual policy that adds bounded corrections to a geometric feedforward controller, trained with a speed curriculum.
- Includes demo export (videos, GIFs, traces, metrics) and a held-out benchmark, with 67 automated tests.
</div>
</div>


# ✏️ Academic services
- Reviewer of T-RO, RSS, CVPR, RA-L, ICRA, IROS.

# 🎖 Honors and Awards

- *2026.12* , Ordos academic rising stars.
- *2026.10* , National scholarship.
- *2025.3* , Ordos academic rising stars.
- *2024.12* , Scholarship of <a href='https://cn.a4x.io/'>a4x<strong><span id='total_cit'></span></strong></a>.


# 📖 Educations
- *2021.09 - 2025.06*, B.Eng. in Robotics Engineering at Zhejiang University with an honor degree at Chu Kochen Honor College.
- *2025.09 - 2028.06*, M.Sc. in Control Engineering at Zhejiang University.

# 💬 Competitions
- *2026.05*, championship in the small size league at the Robocup Zhejiang series, Ningbo. 
- *2024.07*, the second place in the small size league at the Robocup international competition in Eindhoven, the Netherlands. 
- *2024.05*, two championships in the small size league in the Robocup China Series in Quanzhou, Fujian.
- *2024.03*, the third place in the small size league in the Robocup Japan Open.

# 💻 Hobbies
-  Texas Hold'em, Table Tennis, Swimming and Sleeping.


<div style="text-align: center; margin-top: 20px;">
  <span id="busuanzi_container_site_pv" style="display: inline;">
    👀 Total Views: <span id="busuanzi_value_site_pv"></span>
  </span>
  &nbsp;&nbsp;
  <span id="busuanzi_container_site_uv" style="display: inline;">
    🧍 Visitors: <span id="busuanzi_value_site_uv"></span>
  </span>
</div>

<script async src="//busuanzi.ibruce.info/busuanzi/2.3/busuanzi.pure.mini.js"></script>

