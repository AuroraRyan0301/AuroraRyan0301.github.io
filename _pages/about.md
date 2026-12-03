---
layout: home
permalink: /
title: "Ruihan Yu"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section id="about" class="sect-lane">
  <div class="hero">
    <div class="hero__text">
      <h1 class="hero__name">Ruihan Yu <span style="font-weight:400;color:var(--color-muted);font-size:1.4rem;">Ryan</span></h1>
      <p class="hero__tagline">Working on 3D vision and rendering related topics.</p>
      <div class="hero__bio">
        <p>
          I am an <strong>M2 student</strong> in
          <a href="https://cgenglab.github.io/en/"><strong>Umetani Lab</strong></a>
          at <strong>The University of Tokyo</strong>.
          Before that, I received a B.S. in
          <strong>Physics and Mathematics</strong> from the
          Department of Physics, <strong>Tsinghua University</strong>.
        </p>
        <p>
          I am fortunate to collaborate with Prof.
          <a href="http://xufeng.site/"><strong>Feng Xu</strong></a>
          (Tsinghua University), Prof.
          <a href="https://shuangz.com/"><strong>Shuang Zhao</strong></a>
          (University of Illinois Urbana-Champaign), and Prof.
          <a href="https://faculty.ucmerced.edu/mhyang/"><strong>Ming-Hsuan Yang</strong></a>
          (University of California, Merced), and to have had a
          wonderful internship under Prof.
          <a href="https://www.haosu.ai/"><strong>Hao Su</strong></a>
          at UC San Diego.
        </p>
        <p>
          My long-term goal is to build faithful <strong>world models</strong>
          (of course, a term that is kind of abused today) &mdash; some kind of
          representations we can not only render and reconstruct, but also
          <em>act on</em> to understand and feed back into the physical world. I work on
          <strong>video models</strong>, <strong>3D generation</strong>,
          <strong>physics-based / differentiable rendering</strong>, and
          <strong>neural scene representations</strong>, and I'm broadly interested
          in <strong>simulation</strong> and <strong>robotics</strong>.
        </p>
        <p>
          <strong>I am currently looking for a PhD position and welcome
          collaborations</strong> &mdash; please feel free to reach out.
        </p>
      </div>
      <div class="hero__social">
        <a href="mailto:auroraryan0301@gmail.com" title="Email" aria-label="Email">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/></svg>
        </a>
        <a href="https://github.com/AuroraRyan0301" title="GitHub" aria-label="GitHub">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 .3a12 12 0 0 0-3.8 23.4c.6.1.8-.3.8-.6v-2c-3.3.7-4-1.6-4-1.6-.6-1.4-1.4-1.8-1.4-1.8-1-.7.1-.7.1-.7 1.2.1 1.8 1.2 1.8 1.2 1 1.8 2.8 1.3 3.5 1 .1-.8.4-1.3.7-1.6-2.7-.3-5.5-1.3-5.5-6 0-1.2.5-2.3 1.3-3.1-.2-.4-.6-1.6.1-3.2 0 0 1-.3 3.3 1.2a11.5 11.5 0 0 1 6 0C17.3 4.7 18.3 5 18.3 5c.7 1.6.2 2.9.1 3.2.8.8 1.3 1.9 1.3 3.1 0 4.6-2.8 5.6-5.5 5.9.4.4.8 1.1.8 2.2v3.3c0 .3.2.7.8.6A12 12 0 0 0 12 .3"/></svg>
        </a>
        <a href="https://scholar.google.com/citations?user=4G3y0ZoAAAAJ" title="Google Scholar" aria-label="Google Scholar">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5.242 13.769 0 9.5 12 0l12 9.5-5.242 4.269C17.548 11.249 14.978 9.5 12 9.5c-2.977 0-5.548 1.748-6.758 4.269zM12 10a7 7 0 1 0 0 14 7 7 0 0 0 0-14z"/></svg>
        </a>
      </div>
    </div>
    <div class="hero__photo">
      <img src="{{ '/images/profile.jpg' | relative_url }}" alt="Ruihan Yu">
    </div>
  </div>
</section>

<section id="news" class="sect-lane">
  <h2 class="subhead">News</h2>
  <ul class="news-list">
    <li class="news">
      <span class="news__date">2026.05</span>
      <span class="news__emoji" aria-hidden="true">&#x1F4E3;&#x1F389;</span>
      <span class="news__text">
        Our paper
        <a href="{{ '/samplematching/' | relative_url }}">Sample Matching</a>
        received a <strong>SIGGRAPH 2026 Best Paper Honorable Mention</strong>!
      </span>
    </li>
    <li class="news">
      <span class="news__date">2025.10</span>
      <span class="news__emoji" aria-hidden="true">&#x1F52C;</span>
      <span class="news__text">
        I started my internship at
        <a href="https://alaya-lab.github.io/AlayaLab/"><strong>Shanda Alaya Lab</strong></a>.
      </span>
    </li>
  </ul>
</section>

<section id="publications" class="sect-lane sect-lane--frag">
  <h2 class="subhead">Selected Publications</h2>
  <div class="pub-list">

    <article class="pub">
      <div class="pub__thumb">
        <img src="{{ '/images/sample_matching_thumb.jpg' | relative_url }}" alt="Sample Matching teaser (Ours panel)">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">Sample Matching for Joint Extinction Gradient Estimation in Differentiable Volume Rendering</h3>
        <p class="pub__authors">
          {% include author.html id="ruihan_yu" me=true %},
          {% include author.html id="yu_chen_wang" %},
          {% include author.html id="jingwang_ling" %},
          {% include author.html id="feng_xu" %},
          {% include author.html id="shuang_zhao" %}
        </p>
        <p class="pub__venue">ACM Transactions on Graphics (TOG), 2026</p>
        <p class="pub__award">
          <span class="pub__award-icon" aria-hidden="true">&#x1F3C6;</span>
          <span class="pub__award-text">Best papers award honorable mention</span>
        </p>
        <p class="pub__links">
          <a href="{{ '/samplematching/' | relative_url }}">project page</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb">
        <img src="{{ '/images/edithero_thumb.jpg' | relative_url }}" alt="EditHero teaser: multi-turn part-level edits">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">EditHero: A Benchmark for Long-Horizon Part-Level 3D Editing and Vibe Modeling</h3>
        <p class="pub__authors">
          {% include author.html id="ruihan_yu" me=true eq=true %},
          {% include author.html id="yu_ju_tsai" eq=true %},
          {% include author.html id="muyao_niu" %},
          {% include author.html id="runyi_li" %},
          {% include author.html id="lian_fu" %},
          {% include author.html id="hanqing_liu" %},
          {% include author.html id="zheng_hui_huang" %},
          {% include author.html id="yonghao_yu" %},
          {% include author.html id="sho_kuno" %},
          {% include author.html id="ming_hsuan_yang" %},
          {% include author.html id="kaipeng_zhang" %},
          {% include author.html id="zhixiang_wang" %}
        </p>
        <p class="pub__venue">arXiv preprint, 2026</p>
        <p class="pub__links">
          <a href="https://alaya-lab.github.io/EditHero/">project page</a>
          <a href="https://arxiv.org/abs/2610.02298">arXiv</a>
          <a href="https://github.com/AlayaLab/EditHero">code</a>
          <a href="https://huggingface.co/datasets/AlayaLab/EditHero">dataset</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb">
        <img src="{{ '/images/pwm_thumb.jpg' | relative_url }}" alt="Programmable World Model: explicit 3D OBB world state and generative rendering">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">Programmable World Model</h3>
        <p class="pub__authors">
          {% include author.html id="zheng_hui_huang" eq=true %},
          {% include author.html id="guixu_lin" eq=true %},
          {% include author.html id="jiacheng_lin" %},
          {% include author.html id="yi_chuan_huang" %},
          {% include author.html id="ruihan_yu" me=true %},
          {% include author.html id="muyao_niu" %},
          {% include author.html id="siqi_yang" %},
          {% include author.html id="yu_lun_liu" %},
          {% include author.html id="yung_yu_chuang" %},
          {% include author.html id="kaipeng_zhang" %},
          {% include author.html id="zhixiang_wang" %}
        </p>
        <p class="pub__venue">arXiv preprint, 2026</p>
        <p class="pub__links">
          <a href="https://alaya-lab.github.io/pwm">project page</a>
          <a href="https://arxiv.org/abs/2609.10540">arXiv</a>
          <a href="https://github.com/AlayaLab/pwm">code</a>
          <a href="https://alaya-lab.github.io/PROWBench/">benchmark</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb">
        <img src="{{ '/images/gwr_thumb.png' | relative_url }}" alt="Generative World Renderer — Ours visual condition (snowy weather)">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">Generative World Renderer</h3>
        <p class="pub__authors">
          {% include author.html id="zheng_hui_huang" %},
          {% include author.html id="zhixiang_wang" %},
          {% include author.html id="jiaming_tan" %},
          {% include author.html id="ruihan_yu" me=true %},
          {% include author.html id="yidan_zhang" %},
          {% include author.html id="bo_zheng" %},
          {% include author.html id="yu_lun_liu" %},
          {% include author.html id="yung_yu_chuang" %},
          {% include author.html id="kaipeng_zhang" %}
        </p>
        <p class="pub__venue">arXiv preprint, 2026</p>
        <p class="pub__links">
          <a href="https://alaya-studio.github.io/renderer/">project page</a>
          <a href="https://arxiv.org/abs/2604.02329">arXiv</a>
          <a href="https://github.com/ShandaAI/AlayaRenderer">code (AlayaRenderer)</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb">
        <img src="{{ '/images/2dgh_thumb.png' | relative_url }}" alt="2DGH triangle fitting comparison">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">2DGH: 2D Gaussian-Hermite Splatting for High-quality Rendering and Better Geometry Features</h3>
        <p class="pub__authors">
          {% include author.html id="ruihan_yu" me=true eq=true %},
          {% include author.html id="tianyu_huang" eq=true %},
          {% include author.html id="jingwang_ling" %},
          {% include author.html id="feng_xu" %}
        </p>
        <p class="pub__venue">IEEE Transactions on Visualization and Computer Graphics (TVCG), 2025</p>
        <p class="pub__links">
          <a href="{{ '/2dgh/' | relative_url }}">project page</a>
          <a href="https://ieeexplore.ieee.org/document/11204833/">IEEE</a>
          <a href="https://arxiv.org/abs/2408.16982">arXiv</a>
          <a href="https://github.com/AuroraRyan0301/2DGH">code</a>
          <a href="https://huggingface.co/datasets/AuroraRyan2/Detail">dataset</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb">
        <img src="{{ '/images/nerf_emitter.gif' | relative_url }}" alt="NeRF as a Non-Distant Environment Emitter">
      </div>
      <div class="pub__body">
        <h3 class="pub__title">NeRF as a Non-Distant Environment Emitter in Physics-based Inverse Rendering</h3>
        <p class="pub__authors">
          {% include author.html id="jingwang_ling" %},
          {% include author.html id="ruihan_yu" me=true %},
          {% include author.html id="feng_xu" %},
          {% include author.html id="chun_du" %},
          {% include author.html id="shuang_zhao" %}
        </p>
        <p class="pub__venue">ACM SIGGRAPH 2024 (Conference Track)</p>
        <p class="pub__links">
          <a href="https://nerfemitterpbir.github.io/">project page</a>
          <a href="https://arxiv.org/abs/2402.04829">arXiv</a>
          <a href="https://github.com/gerwang/nerf-emitter">code</a>
        </p>
      </div>
    </article>

  </div>
</section>

<section id="projects" class="sect-lane">
  <h2 class="subhead">Projects</h2>
  <div class="pub-list">

    <article class="pub">
      <div class="pub__thumb pub__thumb--cover">
        <img src="{{ '/images/smrast_thumb.jpg' | relative_url }}" alt="SMRast-VK: Pure-compute Vulkan 1.3/1.4 software rasterizer ICD for any datacenter GPU">
      </div>
      <div class="pub__body">
        <h3 class="pub__title"><a href="{{ '/smrast-vk/' | relative_url }}" style="color:inherit;border:none;">SMRast-VK: Making Efficient AAA Game Rendering Possible on Any Datacenter GPU</a></h3>
        <p class="pub__desc">
          A general-purpose Khronos Vulkan 1.3 (+ emulated 1.4) software rasterizer ICD that executes all 5 graphics
          shader stages and the full rasterization/ROP pipeline 100% on compute-only datacenter GPU SMs (portable
          Vulkan Compute with optional Hopper <code>sm_90a</code> PTX 8.2 acceleration) &mdash; reaching ~60 FPS
          (58.4&ndash;67.7 FPS) in live <em>Assassin's Creed Unity</em>, 1.56 Gtris/s 1080p PBR, 16,432 / 16,432
          Khronos VK-GL-CTS pass rate, and sub-1-LSB per-pixel parity against native hardware Vulkan (software ray
          tracing next).
        </p>
        <p class="pub__venue">Open-Source Project &middot; Vulkan Compute ICD &middot; v2.0.0, 2026</p>
        <p class="pub__links">
          <a href="{{ '/smrast-vk/' | relative_url }}">project page</a>
          <a href="https://github.com/AuroraRyan0301/smrast-vk">code</a>
          <a href="https://github.com/AuroraRyan0301/smrast-vk/blob/main/ARCHITECTURE.md">architecture</a>
          <a href="https://github.com/AuroraRyan0301/smrast-vk/blob/main/docs/CTS_DASHBOARD.md">CTS dashboard</a>
          <a href="https://github.com/AuroraRyan0301/smrast-vk/blob/main/ROADMAP.md">roadmap</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb pub__thumb--cover">
        <a href="https://github.com/mitsuba-renderer/mitsuba3/pull/1939" style="display:block;width:100%;height:100%;border:none;">
          <img src="{{ '/images/mitsuba3_vol_thumb.jpg' | relative_url }}" alt="Mitsuba 3 prbvolpath_sm: SOTA differentiable volume renderer with sample matching">
        </a>
      </div>
      <div class="pub__body">
        <h3 class="pub__title"><a href="https://github.com/mitsuba-renderer/mitsuba3/pull/1939" style="color:inherit;border:none;">A SOTA Differentiable Volume Renderer in Mitsuba 3</a></h3>
        <p class="pub__desc">
          Implements <code>prbvolpath_sm</code> in Mitsuba 3 &mdash; an unbiased differentiable volumetric path integrator
          that estimates scattering and transmittance extinction gradients jointly via Sample Matching (with configurable
          weighted reservoir sampling for linear-complexity adjoint passes), drastically reducing gradient variance over <code>prbvolpath</code>.
        </p>
        <p class="pub__venue">Open-Source Contribution &middot; Mitsuba 3 PR #1939, 2026</p>
        <p class="pub__links">
          <a href="https://github.com/mitsuba-renderer/mitsuba3/pull/1939">GitHub PR #1939</a>
        </p>
      </div>
    </article>

    <article class="pub">
      <div class="pub__thumb pub__thumb--cover">
        <a href="https://github.com/AuroraRyan0301/falcor2-prbvolpath-sm" style="display:block;width:100%;height:100%;border:none;">
          <img src="{{ '/images/falcor2_sm_thumb.jpg' | relative_url }}" alt="Falcor's version for sample matching">
        </a>
      </div>
      <div class="pub__body">
        <h3 class="pub__title"><a href="https://github.com/AuroraRyan0301/falcor2-prbvolpath-sm" style="color:inherit;border:none;">Falcor's Version for Sample Matching</a></h3>
        <p class="pub__desc">
          A SlangPy / Vulkan <code>RayQuery</code> port of <code>prbvolpath_sm</code> for another popular rendering architecture
          (NVIDIA Falcor2), achieving 4&times;&ndash;7&times; faster forward+backward steps than Mitsuba 3.
        </p>
        <p class="pub__links">
          <a href="https://github.com/AuroraRyan0301/falcor2-prbvolpath-sm">GitHub</a>
        </p>
      </div>
    </article>

  </div>
</section>
