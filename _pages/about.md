---
permalink: /
title: ""
excerpt: ""
author_profile: true
mathjax: false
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
Hi, I'm **Jiwen**. I'm a Ph.D. student at <a class="inline-org" href="https://mmlab.hk/"><img class="inline-org__logo inline-org__logo--mmlab" src="images/logo/HKU_MMLAB_text.png" alt="" width="18" height="18"><strong>HKU-MMLab</strong></a>, advised by Prof. [Xihui Liu](https://xh-liu.github.io/). I'm currently at <a class="inline-org" href="https://robotics.xiaomi.com/index.html"><img class="inline-org__logo" src="images/logo/xiaomi.png" alt="" width="18" height="18"><strong>Xiaomi Robotics</strong></a>, where I work closely with my friend [Yiran Qin](https://iranqin.github.io/) on **simulation infrastructure** and on **pretraining and post-training for VLA and RUA**.

<strong>Open to collaborations</strong>: if these directions interest you, let's talk!

<p class="intro-actions">
  <span class="intro-action">
    Contact me via
    <button type="button" class="contact-trigger" data-contact-dialog="email-modal" aria-haspopup="dialog">Email</button>
    /
    <button type="button" class="contact-trigger" data-contact-dialog="wechat-qr" aria-haspopup="dialog">WeChat</button>
  </span>
  <a class="intro-action intro-action--link" href="https://scholar.google.com.hk/citations?user=uoRPLHIAAAAJ" target="_blank" rel="noopener noreferrer">Google Scholar Citations: <strong id="total_cit">3222</strong></a>
</p>

<!-- Email Modal -->
<dialog id="email-modal" class="contact-dialog" aria-labelledby="email-heading">
  <button type="button" class="contact-dialog__close" data-dialog-close aria-label="Close email dialog">&times;</button>
  <span class="contact-dialog__eyebrow">DIRECT CONTACT</span>
  <h2 id="email-heading" class="contact-dialog__heading">Let’s connect.</h2>
  <p class="contact-dialog__description">For research, collaborations, and conversations.</p>
  <p class="contact-dialog__address">yujiwen.hk@connect.hku.hk</p>
  <div class="contact-dialog__actions">
    <button type="button" class="contact-dialog__copy" data-copy-email autofocus>Copy email</button>
    <a href="mailto:yujiwen.hk@connect.hku.hk" class="contact-dialog__mail">Open mail app ↗</a>
  </div>
  <p class="contact-dialog__status" role="status" aria-live="polite"></p>
</dialog>

<!-- WeChat QR Code Modal -->
<dialog id="wechat-qr" class="contact-dialog contact-dialog--wechat" aria-labelledby="wechat-heading">
  <button type="button" class="contact-dialog__close" data-dialog-close aria-label="Close WeChat dialog" autofocus>&times;</button>
  <span class="contact-dialog__eyebrow">WECHAT</span>
  <h2 id="wechat-heading" class="contact-dialog__heading">Scan to connect.</h2>
  <div class="contact-dialog__qr"><img data-src="images/wechat_qr.jpg" alt="WeChat QR Code" width="1083" height="1464" decoding="async"></div>
  <p class="contact-dialog__description">Please tell me your name and affiliation (current or past) when adding my WeChat. Thanks!</p>
</dialog>

<span class='anchor' id='publications'></span>
# Selected Works

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Open Source 2026</div><video class="paper-video" data-src="videos/mibot-rua.mp4" preload="none" poster="images/optimized/mibot-rua-poster.webp" loop muted playsinline width="404" height="304"></video></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>Mibot-RUA: A Harness for In-Loop Self-Improving Embodied Agents</strong></span>

<span class="credit-role">Core contributors</span> <span class="credit-note">(alphabetical)</span>: Yutao Fan, Li Kang, Zhenyang Ni, <u><strong>Jiwen Yu</strong></u>, Heng Zhou; Yiran Qin (Technical Lead), Tao Kong

<span class="venue">Open Source 2026 <span class="venue__award">#1 on RoboDojo Agent Track</span></span>

Lets embodied agents write code to control robots and improve through closed-loop practice; 79.33% success across 1,700 RoboDojo evaluation episodes.

[**GitHub**](https://github.com/ffanyt/Mibot-RUA-Preview) **|** [**Leaderboard**](https://robodojo-benchmark.com/LeaderBoard) **|** [**Post on X**](https://x.com/XiaomiTech_/status/2126285325362471011)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SIGGRAPH Asia 2025</div><video class="paper-video" data-src="videos/CaM.mp4" preload="none" poster="images/optimized/CaM-poster.webp" loop muted playsinline width="640" height="360"></video></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>Context as Memory: Scene-Consistent Interactive Long Video Generation with Memory Retrieval</strong></span>

<u><strong>Jiwen Yu</strong></u><sup></sup>, Jianhong Bai, Yiran Qin, Quande Liu<sup>#</sup>, Xintao Wang, Pengfei Wan, Di Zhang, Xihui Liu<sup>#</sup>

<span class="venue">SIGGRAPH Asia 2025<a class="venue__cites" data-gs="uoRPLHIAAAAJ:0EnyYjriUFMC" data-n="238" href="https://scholar.google.com/scholar?cites=5732715643892015076">238 citations</a></span>

[**Paper**](https://arxiv.org/pdf/2506.03141) **|** [**Project Page**](https://context-as-memory.github.io/) **|** [**Dataset**](https://huggingface.co/datasets/KwaiVGI/Context-as-Memory-Dataset)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><video class="paper-video" data-src="videos/GameFactory.mp4" preload="none" poster="images/optimized/GameFactory-poster.webp" loop muted playsinline width="640" height="352"></video></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>GameFactory: Creating New Games with Generative Interactive Videos</strong></span>

<u><strong>Jiwen Yu</strong></u><sup>*</sup>, Yiran Qin<sup>*</sup>, Xintao Wang<sup>#</sup>, Pengfei Wan, Di Zhang, Xihui Liu<sup>#</sup>

<span class="venue">ICCV 2025 <span class="venue__award">Highlight</span><a class="venue__cites" data-gs="uoRPLHIAAAAJ:roLk4NBRz8UC" data-n="189" href="https://scholar.google.com/scholar?cites=2723334366421900530">189 citations</a></span>

[**Paper**](https://arxiv.org/pdf/2501.08325) **|** [**Project Page**](https://yujiwen.github.io/gamefactory/) **|** [**GitHub**](https://github.com/KwaiVGI/GameFactory) **|** [**Dataset**](https://huggingface.co/datasets/KwaiVGI/GameFactory-Dataset)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2025</div><img src="images/optimized/worldsimbench-640.webp" srcset="images/optimized/worldsimbench-320.webp 320w, images/optimized/worldsimbench-640.webp 640w, images/optimized/worldsimbench-960.webp 960w" sizes="220px" loading="lazy" decoding="async" alt="sym" width="640" height="384"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>WorldSimBench: Towards Video Generation Models as World Simulators</strong></span>

Yiran Qin<sup>*</sup>, Zhelun Shi<sup>*</sup>, <u><strong>Jiwen Yu</strong></u>, Xijun Wang, Enshen Zhou, Lijun Li, Zhenfei Yin, Xihui Liu, Lu Sheng, Jing Shao, Lei Bai, Wanli Ouyang, Ruimao Zhang

<span class="venue">ICML 2025<a class="venue__cites" data-gs="uoRPLHIAAAAJ:_FxGoFyzp5QC" data-n="171" href="https://scholar.google.com/scholar?cites=358080476652275308,2300459427712679494">171 citations</a></span>

[**Paper**](https://arxiv.org/pdf/2410.18072) **|** [**Project Page**](https://iranqin.github.io/WorldSimBench.github.io/)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2023</div><img src="images/optimized/cross-640.webp" srcset="images/optimized/cross-320.webp 320w, images/optimized/cross-640.webp 640w, images/optimized/cross-960.webp 960w" sizes="220px" loading="lazy" decoding="async" alt="sym" width="640" height="342"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>CRoSS: Diffusion Model Makes Controllable, Robust and Secure Image Steganography</strong></span>

<u><strong>Jiwen Yu</strong></u>, Xuanyu Zhang, Youmin Xu, Jian Zhang<sup>#</sup>

<span class="venue">NeurIPS 2023<a class="venue__cites" data-gs="uoRPLHIAAAAJ:qjMakFHDy7sC" data-n="230" href="https://scholar.google.com/scholar?cites=7472944508336251635">230 citations</a></span>

[**Paper**](https://arxiv.org/abs/2305.16936) **|** [**GitHub**](https://github.com/yujiwen/CRoSS)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2023</div><img src="images/optimized/freedom-640.webp" srcset="images/optimized/freedom-320.webp 320w, images/optimized/freedom-640.webp 640w, images/optimized/freedom-960.webp 960w" sizes="220px" loading="lazy" decoding="async" alt="sym" width="640" height="397"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>FreeDoM: Training-Free Energy-Guided Conditional Diffusion Model</strong></span>

<u><strong>Jiwen Yu</strong></u>, Yinhuai Wang, Chen Zhao<sup>#</sup>, Bernard Ghanem, Jian Zhang<sup>#</sup>

<span class="venue">ICCV 2023<a class="venue__cites" data-gs="uoRPLHIAAAAJ:9yKSN-GCB0IC" data-n="453" href="https://scholar.google.com/scholar?cites=15504141706652812591">453 citations</a></span>

[**Paper**](https://arxiv.org/abs/2303.09833) **|** [**GitHub**](https://github.com/yujiwen/FreeDoM)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR, 2023</div><img src="images/optimized/ddnm-640.webp" srcset="images/optimized/ddnm-320.webp 320w, images/optimized/ddnm-640.webp 640w, images/optimized/ddnm-960.webp 960w" sizes="220px" loading="lazy" decoding="async" alt="sym" width="640" height="360"></div></div>
<div class='paper-box-text' markdown="1">

<span class="paper-title"><strong>Zero-Shot Image Restoration Using Denoising Diffusion Null-Space Model</strong></span>


Yinhuai Wang<sup>*</sup>, <u><strong>Jiwen Yu</strong></u><sup>*</sup>, Jian Zhang<sup>#</sup>

<span class="venue">ICLR 2023 <span class="venue__award">Spotlight</span><a class="venue__cites" data-gs="uoRPLHIAAAAJ:d1gkVwhDpl0C" data-n="1091" href="https://scholar.google.com/scholar?cites=17296818141853799466">1,091 citations</a></span>

[**Paper**](https://arxiv.org/pdf/2212.00490) **|** [**GitHub**](https://github.com/wyhuai/DDNM) **|** [**Project Page**](https://wyhuai.github.io/ddnm.io/)
</div>
</div>


<span class='anchor' id='educations'></span>
# Education

<div class="experience-box education-box">
    <div class="experience-box-logo">
        <img src="images/logo/HKU.png" alt="HKU Logo" loading="lazy" decoding="async">
        <img class="mmlab-logo" src="images/logo/HKU_MMLAB_text.png" alt="HKU-MMLab Logo">
    </div>
    <div class="experience-box-text">
        <p>Ph.D., <a href="https://www.hku.hk/">University of Hong Kong</a>, <a href="https://mmlab.hk/">HKU-MMLab</a></p>
        <p>Advisor: Prof. <a href="https://xh-liu.github.io/">Xihui Liu</a></p>
    </div>
</div>

<div class="experience-box education-box">
    <div class="experience-box-logo">
        <img src="images/logo/pku.svg.png" alt="Peking University Logo" loading="lazy" decoding="async">
    </div>
    <div class="experience-box-text">
        <p>M.S., <a href="https://english.pku.edu.cn/">Peking University</a>, <a href="https://villa.jianzhang.tech/">VILLA Lab</a></p>
        <p>Advisor: Prof. <a href="https://jianzhang.tech/">Jian Zhang</a></p>
    </div>
</div>



<span class='anchor' id='experiences'></span>
# Experiences

<div class="experience-box">
    <div class="experience-box-logo">
        <img src="images/logo/xiaomi.png" alt="Xiaomi Logo" loading="lazy" decoding="async">
    </div>
    <div class="experience-box-text">
        <p><strong>2026.09 - Now</strong></p>
        <p>Researcher (Top Talent Program) at <a href="https://robotics.xiaomi.com/index.html">Xiaomi Robotics</a>, Beijing, China</p>
    </div>
</div>

<div class="experience-box">
    <div class="experience-box-logo">
        <img src="images/logo/anuttacon_logo.png" alt="Anuttacon Logo" loading="lazy" decoding="async">
    </div>
    <div class="experience-box-text">
        <p><strong>2026.01 - 2026.06</strong></p>
        <p>Student Researcher at <a href="https://www.anuttacon.com/about/">Anuttacon</a>, Mountain View, CA, US</p>
        <p>Advisor: Dr. <a href="https://scholar.google.com/citations?user=P91a-UQAAAAJ&hl=en">Xin Tong</a></p>
    </div>
</div>

<div class="experience-box">
    <div class="experience-box-logo">
        <img src="images/logo/kuaishou.png" alt="Kuaishou Technology Logo" loading="lazy" decoding="async">
    </div>
    <div class="experience-box-text">
        <p><strong>2024.09 - 2026.01</strong></p>
        <p>Student Researcher (Kuai Star) at <a href="https://klingai.com/">Kling</a> team, Shenzhen, China</p>
        <p>Advisor: Dr. <a href="https://xinntao.github.io/">Xintao Wang</a></p>
    </div>
</div>

<div class="experience-box">
    <div class="experience-box-logo">
        <img src="images/logo/tencent_ai_lab.png" alt="Tencent AI Lab Logo" loading="lazy" decoding="async">
    </div>
    <div class="experience-box-text">
        <p><strong>2023.04 - 2024.01</strong></p>
        <p>Student Researcher at <a href="https://ailab.tencent.com/ailab/en/index/">Tencent AI Lab</a>, Shenzhen, China</p>
        <p>Advisor: Prof. <a href="https://vinthony.github.io/academic/">Xiaodong Cun</a></p>
    </div>
</div>

<span class='anchor' id='talks'></span>
# Talks

- <span class="talk-date">Jul 2026</span> **Interactive Video Generation towards World Models**
  - F2S Workshop @ ICML 2026. [[Workshop]](https://icml2026-f2s-workshop.github.io/)

- <span class="talk-date">Dec 2025</span> **Controllable, Generalizable, and Memory-Enabled: Interactive Video World Models**
  - SAAI. [[News Report]](https://mp.weixin.qq.com/s/v5QRFAu5SeodanhqeX1e8Q) (Chinese)

- <span class="talk-date">Dec 2025</span> **Context as Memory: Scene-Consistent Interactive Long Video Generation with Memory Retrieval**
  - GAMES. [[Video]](https://www.bilibili.com/video/BV1WnmCByEnT) (Chinese)

- <span class="talk-date">Oct 2025</span> **Toward Higher-Level Intelligence in Interactive Generative Video for World Model**
  - AITIME. [[Video]](https://www.bilibili.com/video/BV1uu4wzuE4B) (Chinese)

- <span class="talk-date">Jul 2025</span> **Toward Higher-Level Intelligence of Interactive Generative Video**
  - TechBeat. [[Video]](https://www.bilibili.com/video/BV1cy8kzEEtQ/) (Chinese)

<span class='anchor' id='service'></span>
# Academic Service and Honors
- Invited Outstanding Student Speaker at VALSE 2026 Outstanding Student Forum [[News Report]](https://mp.weixin.qq.com/s/muATsaDvIJb2LcrtcXm8Tg) (Chinese)
- Primary Organizer, [VideoWorldModel](https://videoworldmodel-workshop.github.io/) (CVPR'26 Workshop)
- Reviewer, [ICLR](https://iclr.cc/), [NeurIPS](https://neurips.cc/), [ICML](https://icml.cc/), [ECCV](https://eccv.ecva.net/), [CVPR](https://cvpr.thecvf.com/), [ICCV](https://iccv.thecvf.com/), [SIGGRAPH](https://www.siggraph.org/), [SIGGRAPH Asia](https://asia.siggraph.org/), [TPAMI](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=34).

<div class="workshop-recap">
  <div class="workshop-recap__heading">
    <span class="workshop-recap__title">VideoWorldModel</span>
    <span class="workshop-recap__badge">CVPR 2026 Workshop</span>
  </div>
  <p>
    I served as a Primary Organizer of the <strong>Video World Models</strong> workshop at CVPR 2026. The workshop has now concluded — you can revisit the program and accepted works on the workshop website.
  </p>
  <a class="workshop-recap__link" href="https://videoworldmodel-workshop.github.io/" target="_blank" rel="noopener">View Recap →</a>
</div>
