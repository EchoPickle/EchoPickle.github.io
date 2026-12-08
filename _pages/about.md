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

Hi! I’m a first-year Ph.D. student at the <a href='https://www.polyu.edu.hk/comp/'>Department of Computing</a>, <a href='https://www.polyu.edu.hk/'><img src="images/polyu_logo.png" style="width:1em;height:1em;vertical-align:middle;">&nbsp;The Hong Kong Polytechnic University</a>, advised by <a href='https://yang7879.github.io/'>Prof. Bo Yang</a>. I am a member of the <a href='https://vlar-group.github.io/'>vLAR Group</a>. I received my Master’s degree in Computer Science from the <a href='https://www.ict.ac.cn/'>Institute of Computing Technology, Chinese Academy of Sciences</a> (<img src="images/ict_logo.png" style="width:1em;height:1em;vertical-align:middle;">&nbsp;ICT, CAS), supervised by <a href='https://people.ucas.ac.cn/~jiangh'>Prof. Hao Jiang</a> and <a href='https://people.ucas.ac.cn/~zhangyucheng'>Prof. Yucheng Zhang</a>. I was also fortunate to work closely with <a href='https://vanoracai.github.io/'>Prof. Yujun Cai</a>.

My research interests include <strong>3D vision</strong> and <strong>embodied AI</strong>. <a href='https://scholar.google.com/citations?user=5LrKbhcAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>

<!-- <span style="color: #8a3684;">I'm currently seeking a CS PhD position for Fall 2026. Please refer to my **<a href='https://drive.google.com/file/d/1jdHsfJaW1sIlOHJc5SHqNnW20HLx1uKF/view?usp=sharing' style="color: #f5a13d; text-decoration: underline;">CV</a>** for more details.</span> -->



# 📣 News
<!-- - 2025.09: &nbsp;🎉🎉 Start my homepage!  -->
- **[2026.12]** **<span style="color: #8a3684;">Preprint</span>**&nbsp;&nbsp;<a href='https://arxiv.org/abs/2612.11034'>VibeShaping</a>, our work on reconstructing physically stable 3D scenes from a single image, is now on arXiv.
- **[2026.07]** **<span style="color: #f5a13d;">ACM MM'26</span>**&nbsp;&nbsp;Our paper <a href='https://arxiv.org/pdf/2505.22400'>STDR</a> was accepted to ACM Multimedia 2026!
- **[2026.01]** **<span style="color: #f5a13d;">ICLR'26</span>**&nbsp;&nbsp;Our paper <a href='https://arxiv.org/pdf/2510.02732'>T2N</a> was accepted to ICLR 2026!
- **[2025.10]** **<span style="color: #8a3684;">Preprint</span>**&nbsp;&nbsp;Our new work on dynamic 3DGS using VFMs <a href='https://arxiv.org/pdf/2510.02732'>T2N</a> is now available on arXiv.
- **[2025.09]** **<span style="color: #f5a13d;">NeurIPS'25</span>**&nbsp;&nbsp;Our paper <a href='https://arxiv.org/pdf/2506.09518'>HAIF-GS</a> was accepted to NeurIPS 2025!
- **[2025.06]** **<span style="color: #8a3684;">Preprint</span>**&nbsp;&nbsp;Our new work on dynamic 3D reconstruction <a href='https://arxiv.org/pdf/2505.22400'>STDR</a> is now available on arXiv.

# 📑 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/F2N.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**<a href='https://arxiv.org/pdf/2510.02732' style="color: #262626; text-decoration: none;">From Tokens to Nodes: Semantic-Guided Motion Control for Dynamic 3D Gaussian Splatting</a>**

**Jianing Chen**\*, <a href='https://scholar.google.com/citations?user=ZTxkDr4AAAAJ&hl=en'>Zehao Li</a>\*, <a href='https://scholar.google.com/citations?user=TE7lbQwAAAAJ&hl=en'>Yujun Cai</a>, Hao Jiang, Shuqin Gao, Honglong Zhao, Tianlu Mao, Yucheng Zhang

[<a href='https://arxiv.org/pdf/2510.02732'>paper</a>]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/HAIF_GS.jpg' alt="sym" width="100%"></div></div>

<div class='paper-box-text' markdown="1">
**<a href='https://arxiv.org/pdf/2506.09518' style="color: #262626; text-decoration: none;">HAIF-GS: Hierarchical and Induced Flow-Guided Gaussian Splatting for Dynamic Scene</a>**

**Jianing Chen**, <a href='https://scholar.google.com/citations?user=ZTxkDr4AAAAJ&hl=en'>Zehao Li</a>, <a href='https://scholar.google.com/citations?user=TE7lbQwAAAAJ&hl=en'>Yujun Cai</a>, Hao Jiang, Chengxuan Qian, Juyuan Kang, Shuqin Gao, Honglong Zhao, Tianlu Mao, Yucheng Zhang

[<a href='https://arxiv.org/pdf/2506.09518'>paper</a>]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2026</div><img src='images/STDR.webp' alt="STDR method overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**<a href='https://arxiv.org/pdf/2505.22400' style="color: #262626; text-decoration: none;">STDR: Spatio-Temporal Decoupling for Real-Time Dynamic Scene Rendering</a>**

<a href='https://scholar.google.com/citations?user=ZTxkDr4AAAAJ&hl=en'>Zehao Li</a>, Hao Jiang, <a href='https://scholar.google.com/citations?user=TE7lbQwAAAAJ&hl=en'>Yujun Cai</a>, **Jianing Chen**, Baolong Bi, Shuqin Gao, Honglong Zhao, Yiwei Wang, Tianlu Mao, Zhaoqi Wang

[<a href='https://arxiv.org/pdf/2505.22400'>paper</a>]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/VibeShaping.webp' alt="VibeShaping reconstruction pipeline" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**<a href='https://arxiv.org/abs/2612.11034' style="color: #262626; text-decoration: none;">VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image</a>**

<a href='https://tyalexios.github.io/'>Tianyi Zhang</a>, <a href='https://jinxi-li.github.io/'>Jinxi Li</a>, **Jianing Chen**, <a href='https://yafeiy.github.io/'>Yafei Yang</a>, Dongsheng Wang, <a href='https://zihui0930.github.io/'>Zihui Zhang</a>, <a href='https://whishing.github.io/'>Shenxing Wei</a>, <a href='https://yang7879.github.io/'>Bo Yang</a>

[<a href='https://arxiv.org/abs/2612.11034'>paper</a>] [<a href='https://vlar-group.github.io/VibeShaping.html'>page</a>]
</div>
</div>

<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 🎓 Education
- 2026.09 - Present, PhD Student, The Hong Kong Polytechnic University, Hong Kong.
- 2023.09 - 2026.06, Master, Institute of Computing Technology, Chinese Academy of Sciences, Beijing. 
- 2019.09 - 2023.06, Undergraduate, China University of Geosciences (Beijing), Beijing.

# 🏷️ Services
- Reviewer for ICLR, CVPR, ECCV, and NeurIPS.

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->


<!-- <div style="height:180px;">
  <div style="
  width:100%;
  display:flex;
  justify-content:center;
  align-items:center;">
  <div style="transform:scale(0.5); transform-origin:center center;">
    <script type="text/javascript" id="clustrmaps"
      src="//clustrmaps.com/map_v2.js?d=wtj1UfeAzDOm5LDbzaT_JEjsvSbcsmVjNP6ywgF9joE&cl=ffffff&w=a">
    </script>
  </div>
</div>
</div> -->


<!-- <div style="
  width:200px;
  height:150px;
  display:flex;
  justify-content:center;
  align-items:center;
  overflow:hidden;
">
<div style="transform:scale(0.6); transform-origin:center center;">
<script type="text/javascript" id="clustrmaps" src="//clustrmaps.com/map_v2.js?d=wtj1UfeAzDOm5LDbzaT_JEjsvSbcsmVjNP6ywgF9joE&cl=ffffff&w=a"></script>
</div>
</div> -->

<!-- <div style="text-align:center;">
  <div style="display:inline-block; transform:scale(0.5); transform-origin:center center;">
    <script type="text/javascript" id="clustrmaps"
      src="//clustrmaps.com/map_v2.js?d=wtj1UfeAzDOm5LDbzaT_JEjsvSbcsmVjNP6ywgF9joE&cl=ffffff&w=a">
    </script>
  </div>
</div> -->

<hr>
<div>
<center>
  <b>Site Analytics</b> (since Sep. 2026)<br>
  <script type="text/javascript" id="mapmyvisitors"
    src="//mapmyvisitors.com/map.js?d=zT1Bkvv9WyrRI9T7o2Hyv6xsUGEh6aIo0Uxde1-fwOQ&cl=ffffff&w=400">
  </script>
</center>
</div>

<div style="height:20px;">
</div>
