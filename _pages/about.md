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

<style>
  /* ================= 全局视觉变量与基础排版 ================= */
  :root {
    --primary: #2563eb;
    --primary-light: #eff6ff;
    --primary-hover-bg: #f3f7ff;
    --primary-border: #bfdbfe;
    --text-main: #1e293b;
    --text-muted: #475569;
    --card-bg: #ffffff;
    --border-subtle: #e2e8f0;
  }

  .page__content {
    color: var(--text-main);
    font-size: 0.98rem;
  }

  /* 顶部悬浮感语言切换栏 */
  .lang-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
    padding: 10px 16px;
    background: #f8fafc;
    border: 1px solid var(--border-subtle);
    border-radius: 12px;
  }
  .status-pill {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    font-size: 0.84em;
    font-weight: 600;
    color: #0f766e;
    background: #f0fdfa;
    border: 1px solid #ccfbf1;
    padding: 4px 12px;
    border-radius: 999px;
  }
  .status-dot {
    width: 8px;
    height: 8px;
    background: #14b8a6;
    border-radius: 50%;
    box-shadow: 0 0 0 3px rgba(20, 184, 166, 0.2);
  }
  .lang-switch-btn {
    cursor: pointer;
    padding: 6px 16px;
    border-radius: 999px;
    border: 1.5px solid var(--primary);
    background: #ffffff;
    color: var(--primary);
    font-size: 0.85em;
    font-weight: 600;
    transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  }
  .lang-switch-btn:hover {
    background: var(--primary);
    color: #ffffff;
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(37, 99, 235, 0.28);
  }

  /* 章节标题重构 */
  .section-header {
    font-size: 1.32em;
    font-weight: 750;
    color: #0f172a;
    margin-top: 2.1em;
    margin-bottom: 1em;
    padding-bottom: 0.45em;
    border-bottom: 2px solid #e2e8f0;
    display: flex;
    align-items: center;
    gap: 10px;
    letter-spacing: -0.01em;
  }
  .section-header::after {
    content: "";
    flex: 1;
    height: 2px;
    background: linear-gradient(90deg, var(--primary) 0%, transparent 100%);
    opacity: 0.25;
    margin-left: 8px;
  }

  /* 个人简介Hero卡片 */
  .hero-bio-card {
    background: linear-gradient(135deg, #ffffff 0%, #f8faff 100%);
    border: 1px solid #dbeafe;
    border-left: 5px solid var(--primary);
    border-radius: 14px;
    padding: 22px 26px;
    margin-bottom: 24px;
    line-height: 1.8;
    box-shadow: 0 4px 20px rgba(37, 99, 235, 0.05);
    transition: all 0.3s ease;
  }
  .hero-bio-card:hover {
    background: linear-gradient(135deg, #f8faff 0%, #eff6ff 100%);
    border-color: #93c5fd;
    box-shadow: 0 8px 28px rgba(37, 99, 235, 0.1);
  }
  .interest-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 12px 0 14px 0;
  }
  .interest-tag {
    background: #eff6ff;
    color: #1d4ed8;
    border: 1px solid #bfdbfe;
    padding: 4px 12px;
    border-radius: 8px;
    font-size: 0.85em;
    font-weight: 600;
    transition: all 0.2s ease;
  }
  .interest-tag:hover {
    background: #2563eb;
    color: #ffffff;
    border-color: #2563eb;
    transform: translateY(-1px);
  }

  /* 通用悬停变色交互卡片（News / Projects / Honors） */
  .interactive-item {
    background: var(--card-bg);
    border: 1px solid var(--border-subtle);
    border-radius: 10px;
    padding: 12px 16px;
    margin-bottom: 10px;
    line-height: 1.65;
    transition: all 0.22s ease;
  }
  .interactive-item:hover {
    background: var(--primary-hover-bg);
    border-color: var(--primary-border);
    transform: translateX(4px);
    box-shadow: 0 4px 14px rgba(37, 99, 235, 0.07);
  }
  .date-tag {
    display: inline-block;
    background: #1e293b;
    color: #ffffff;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 0.78em;
    font-weight: 600;
    padding: 2px 9px;
    border-radius: 6px;
    margin-right: 10px;
    transition: background 0.22s ease;
  }
  .interactive-item:hover .date-tag {
    background: var(--primary);
  }

  /* 教育背景垂直时间轴 */
  .edu-timeline {
    position: relative;
    padding-left: 24px;
    margin-left: 6px;
    border-left: 2px solid #cbd5e1;
  }
  .edu-node {
    position: relative;
    background: #ffffff;
    border: 1px solid var(--border-subtle);
    border-radius: 10px;
    padding: 12px 18px;
    margin-bottom: 12px;
    transition: all 0.22s ease;
  }
  .edu-node::before {
    content: "";
    position: absolute;
    left: -31px;
    top: 18px;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: #ffffff;
    border: 3px solid var(--primary);
    transition: all 0.22s ease;
  }
  .edu-node:hover {
    background: var(--primary-hover-bg);
    border-color: var(--primary-border);
    transform: translateX(3px);
  }
  .edu-node:hover::before {
    background: var(--primary);
    box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.2);
  }
  .edu-period {
    font-size: 0.83em;
    font-weight: 700;
    color: var(--primary);
    margin-bottom: 2px;
  }

  /* 论文精装卡片 */
  .pub-card {
    background: #ffffff;
    border: 1px solid var(--border-subtle);
    border-left: 4px solid #cbd5e1;
    border-radius: 12px;
    padding: 16px 20px;
    margin-bottom: 14px;
    box-shadow: 0 2px 6px rgba(15, 23, 42, 0.02);
    transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  }
  .pub-card:hover {
    background: #f4f8ff;
    border-color: #93c5fd;
    border-left-color: var(--primary);
    transform: translateY(-2px);
    box-shadow: 0 10px 24px rgba(37, 99, 235, 0.09);
  }
  .pub-title {
    font-weight: 700;
    font-size: 1.02em;
    color: #0f172a;
    text-decoration: none !important;
    line-height: 1.48;
    display: inline-block;
    margin-bottom: 5px;
    transition: color 0.2s ease;
  }
  .pub-card:hover .pub-title {
    color: #1d4ed8 !important;
  }
  .pub-authors {
    font-size: 0.9em;
    color: #475569;
    margin-bottom: 9px;
  }
  .badge-ccf {
    display: inline-block;
    background: #fef2f2;
    color: #dc2626;
    border: 1px solid #fecaca;
    font-size: 0.77em;
    font-weight: 700;
    padding: 2px 9px;
    border-radius: 6px;
    margin-right: 6px;
  }
  .badge-venue {
    display: inline-block;
    background: #eff6ff;
    color: #1d4ed8;
    border: 1px solid #bfdbfe;
    font-size: 0.77em;
    font-weight: 600;
    padding: 2px 10px;
    border-radius: 6px;
    margin-right: 6px;
    transition: all 0.2s ease;
  }
  .pub-card:hover .badge-venue {
    background: #dbeafe;
  }
  .badge-year {
    display: inline-block;
    background: #f1f5f9;
    color: #475569;
    font-size: 0.77em;
    font-weight: 600;
    padding: 2px 9px;
    border-radius: 6px;
  }

  /* 审稿期刊铭牌矩阵 */
  .reviewer-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }
  .reviewer-pill {
    background: #ffffff;
    border: 1px solid var(--border-subtle);
    color: #334155;
    font-weight: 600;
    font-size: 0.88em;
    padding: 7px 15px;
    border-radius: 8px;
    transition: all 0.22s ease;
  }
  .reviewer-pill:hover {
    background: var(--primary-hover-bg);
    border-color: var(--primary);
    color: var(--primary);
    transform: translateY(-2px);
    box-shadow: 0 4px 10px rgba(37, 99, 235, 0.1);
  }

  /* 底部合作邀请卡片 */
  .collab-box {
    background: linear-gradient(135deg, #f0fdf4 0%, #ecfdf5 100%);
    border: 1px solid #bbf7d0;
    border-left: 4px solid #16a34a;
    border-radius: 12px;
    padding: 16px 20px;
    color: #166534;
    font-size: 0.94em;
    line-height: 1.75;
    transition: all 0.25s ease;
  }
  .collab-box:hover {
    background: #dcfce7;
    border-color: #86efac;
    box-shadow: 0 6px 18px rgba(22, 163, 74, 0.1);
  }
</style>

<!-- 顶部状态与中英文切换栏 -->
<div class="lang-toolbar">
  <span class="status-pill">
    <span class="status-dot"></span>
    <span class="lang-en">Open to Research Collaboration</span>
    <span class="lang-zh" style="display:none;">欢迎科研合作与学术交流</span>
  </span>
  <button id="lang-toggle" class="lang-switch-btn" onclick="toggleLanguage()">🌐 切换为中文</button>
</div>

<!-- 个人简介 Hero 卡片 -->
<div class="hero-bio-card">
  <div class="lang-en">
    I am currently a <strong>PG Visiting Intern</strong> at <strong>The Hong Kong University of Science and Technology (HKUST)</strong> and a <strong>Ph.D. candidate</strong> in Cyberspace Security at the School of Cyberspace Security, <strong>Hangzhou Dianzi University</strong>.
    <div class="interest-tags">
      <span class="interest-tag">🔐 Applied Cryptography</span>
      <span class="interest-tag">🪪 Identity Authentication</span>
      <span class="interest-tag">🤖 AI Agent Security</span>
    </div>
    <a href='https://scholar.google.com'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
  </div>
  <div class="lang-zh" style="display:none;">
    我目前是<strong>香港科技大学（HKUST）</strong>研究生访问实习生（PG Visiting Intern），同时也是<strong>杭州电子科技大学</strong>网络空间安全学院在读博士生。
    <div class="interest-tags">
      <span class="interest-tag">🔐 应用密码学 (Applied Cryptography)</span>
      <span class="interest-tag">🪪 身份认证 (Identity Authentication)</span>
      <span class="interest-tag">🤖 AI 智能体安全 (AI Agent Security)</span>
    </div>
    <a href='https://scholar.google.com'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
  </div>
</div>

<!-- News -->
<div class="section-header">🔥 <span class="lang-en">News</span><span class="lang-zh" style="display:none;">最新动态</span></div>

<div class="interactive-item">
  <span class="date-tag">2026.11</span>
  <span class="lang-en">🎉🎉 Awarded funding from the <strong>Zhejiang Provincial Natural Science Foundation of China</strong>.</span>
  <span class="lang-zh" style="display:none;">🎉🎉 获批<strong>浙江省自然科学基金</strong>项目资助。</span>
</div>

<div class="interactive-item">
  <span class="date-tag">2026.10</span>
  <span class="lang-en">🎉🎉 Our paper "<a href="https://ieeexplore.ieee.org/document/11703418">DPGA: Decentralized and Privacy-Preserving Group Authentication for Data Interactions in Dynamic Vehicular Platoons</a>" was accepted by <strong>IEEE Transactions on Dependable and Secure Computing (TDSC)</strong>!</span>
  <span class="lang-zh" style="display:none;">🎉🎉 论文 "<a href="https://ieeexplore.ieee.org/document/11703418">DPGA: Decentralized and Privacy-Preserving Group Authentication for Data Interactions in Dynamic Vehicular Platoons</a>" 被信息安全顶刊 <strong>IEEE TDSC</strong> 录用！</span>
</div>

<div class="interactive-item">
  <span class="date-tag">2026.08</span>
  <span class="lang-en">🎉🎉 Our paper "<a href="https://ieeexplore.ieee.org/document/11583696">PAPS: A Power-Aware and Physically-Secure Cross-Domain Authentication Scheme for UAV-Assisted VANETs</a>" was accepted by <strong>IEEE Transactions on Dependable and Secure Computing (TDSC)</strong>!</span>
  <span class="lang-zh" style="display:none;">🎉🎉 论文 "<a href="https://ieeexplore.ieee.org/document/11583696">PAPS: A Power-Aware and Physically-Secure Cross-Domain Authentication Scheme for UAV-Assisted VANETs</a>" 被信息安全顶刊 <strong>IEEE TDSC</strong> 录用！</span>
</div>

<!-- Educations -->
<div class="section-header">📖 <span class="lang-en">Educations</span><span class="lang-zh" style="display:none;">教育背景</span></div>

<div class="edu-timeline">
  <div class="edu-node">
    <div class="edu-period">2026.09 - <span class="lang-en">Present</span><span class="lang-zh" style="display:none;">至今</span></div>
    <div class="lang-en"><strong>PG Visiting Intern</strong>, The Hong Kong University of Science and Technology (HKUST), Hong Kong.</div>
    <div class="lang-zh" style="display:none;"><strong>研究生访问实习生 (PG Visiting Intern)</strong>，香港科技大学 (HKUST)，香港。</div>
  </div>

  <div class="edu-node">
    <div class="edu-period">2024.09 - <span class="lang-en">Present</span><span class="lang-zh" style="display:none;">至今</span></div>
    <div class="lang-en"><strong>Ph.D. Candidate</strong> in School of Cyberspace Security, Hangzhou Dianzi University, Zhejiang. Advisor: Prof. <a href="https://faculty.hdu.edu.cn/wlkaqy/xyj/main.htm">Yingjie Xia</a>.</div>
    <div class="lang-zh" style="display:none;"><strong>博士研究生</strong>，网络空间安全学院，杭州电子科技大学，浙江。导师：<a href="https://faculty.hdu.edu.cn/wlkaqy/xyj/main.htm">夏莹杰</a> 教授。</div>
  </div>

  <div class="edu-node">
    <div class="edu-period">2021.09 - 2024.06</div>
    <div class="lang-en"><strong>M.E.</strong> in Electrical and Electronic Information, Jilin University of Chemical Technology, Jilin.</div>
    <div class="lang-zh" style="display:none;"><strong>工学硕士</strong>，电子信息专业，吉林化工学院，吉林。</div>
  </div>

  <div class="edu-node">
    <div class="edu-period">2017.09 - 2021.06</div>
    <div class="lang-en"><strong>B.E.</strong> in School of Computer Science and Technology, Hebei Finance University, Hebei.</div>
    <div class="lang-zh" style="display:none;"><strong>工学学士</strong>，计算机科学与技术学院，河北金融学院，河北。</div>
  </div>
</div>

<!-- Publications -->
<div class="section-header">📝 <span class="lang-en">Publications</span><span class="lang-zh" style="display:none;">学术论文</span></div>

<div class="pub-card">
  <a class="pub-title" href="https://ieeexplore.ieee.org/document/11006564">LETA: A Lattice-based Efficient and Traceable Privacy-Preserving Batch Authentication Scheme for Vehicle Platoon in VANETs</a>
  <div class="pub-authors"><strong>Q. Li</strong>, Y. Xia, et al.</div>
  <span class="badge-ccf">CCF-A</span>
  <span class="badge-venue">IEEE JSAC (IF: 17.2)</span>
  <span class="badge-year">2025</span>
</div>

<div class="pub-card">
  <a class="pub-title" href="https://ieeexplore.ieee.org/document/11703418">DPGA: Decentralized and Privacy-Preserving Group Authentication for Data Interactions in Dynamic Vehicular Platoons</a>
  <div class="pub-authors">Y. Xia, <strong>Q. Li</strong>, et al.</div>
  <span class="badge-ccf">CCF-A</span>
  <span class="badge-venue">IEEE TDSC (IF: 6.8)</span>
  <span class="badge-year">2026</span>
</div>

<div class="pub-card">
  <a class="pub-title" href="https://ieeexplore.ieee.org/document/11583696">PAPS: A Power-Aware and Physically-Secure Cross-Domain Authentication Scheme for UAV-Assisted VANETs</a>
  <div class="pub-authors">X. Liu, X. Zhao, Y. Xia, Y. Li, Y. Zhang, <strong>Q. Li</strong>, X. Liu</div>
  <span class="badge-ccf">CCF-A</span>
  <span class="badge-venue">IEEE TDSC (IF: 6.8)</span>
  <span class="badge-year">2026</span>
</div>

<div class="pub-card">
  <a class="pub-title" href="https://link.springer.com/book/10.1007/978-981-96-3121-6">Secure Data Sensing, Computing, and Dissemination in Vehicular Ad Hoc Networks [Monograph]</a>
  <div class="pub-authors">Y. Xia, X. Liu, H. Wu, <strong>Q. Li</strong></div>
  <span class="badge-venue">Springer</span>
  <span class="badge-year">2025</span>
</div>

<div class="pub-card">
  <a class="pub-title" href="https://thesai.org/Publications/ViewPaper?Volume=14&Issue=5&Code=IJACSA&SerialNo=44">A method for network intrusion detection based on GAN-CNN-BiLSTM</a>
  <div class="pub-authors">S. Li, <strong>Q. Li</strong>, M. Li</div>
  <span class="badge-venue">IJACSA, 14(5)</span>
  <span class="badge-year">2023</span>
</div>

<div class="pub-card">
  <a class="pub-title" href="https://journals.sagepub.com/doi/10.1177/18758967241305471">Improved deep learning intrusion detection model based on GAN data enhancement</a>
  <div class="pub-authors">S. Li, <strong>Q. Li</strong>, M. Li, et al.</div>
  <span class="badge-venue">Journal of Intelligent & Fuzzy Systems, 49(1): 125-139</span>
  <span class="badge-year">2025</span>
</div>

<div class="pub-card">
  <a class="pub-title" href="https://thesai.org/Publications/ViewPaper?Volume=14&Issue=11&Code=IJACSA&SerialNo=79">Hyperchaotic Image Encryption System Based on Deep Learning LSTM</a>
  <div class="pub-authors">S. Li, M. Li, <strong>Q. Li</strong>, et al.</div>
  <span class="badge-venue">IJACSA, 14(11)</span>
  <span class="badge-year">2023</span>
</div>

<!-- Projects -->
<div class="section-header">💻 <span class="lang-en">Projects</span><span class="lang-zh" style="display:none;">科研项目</span></div>

<div class="interactive-item">
  <span class="date-tag">2027</span>
  <span class="lang-en"><strong>Zhejiang Provincial Natural Science Foundation of China</strong>, <em>"Research on Continuous Trusted Interaction Mechanism for Embodied Intelligence"</em> — <strong>Project Leader</strong></span>
  <span class="lang-zh" style="display:none;"><strong>浙江省自然科学基金项目</strong>，《具身智能持续可信交互机制研究》 — <strong>项目负责人</strong></span>
</div>

<div class="interactive-item">
  <span class="date-tag">2024 - Present</span>
  <span class="lang-en"><strong>National Natural Science Foundation of China (NSFC)</strong> — Participant</span>
  <span class="lang-zh" style="display:none;"><strong>国家自然科学基金项目</strong> — 参与</span>
</div>

<div class="interactive-item">
  <span class="date-tag">2021 - 2023</span>
  <span class="lang-en"><strong>Scientific Research Project of Jilin Provincial Education Department</strong> — Participant</span>
  <span class="lang-zh" style="display:none;"><strong>吉林省教育厅科学研究项目</strong> — 参与</span>
</div>

<!-- Honors and Awards -->
<div class="section-header">🎖 <span class="lang-en">Honors and Awards</span><span class="lang-zh" style="display:none;">荣誉与奖项</span></div>

<div class="interactive-item">
  <span class="lang-en">🏆 <strong>2026-2027</strong> School Scholarship First Class</span>
  <span class="lang-zh" style="display:none;">🏆 <strong>2026-2027</strong> 学年校一等奖学金</span>
</div>
<div class="interactive-item">
  <span class="lang-en">🏆 <strong>2023-2024</strong> School Scholarship First Class (top 2%)</span>
  <span class="lang-zh" style="display:none;">🏆 <strong>2023-2024</strong> 学年校一等奖学金（前 2%）</span>
</div>
<div class="interactive-item">
  <span class="lang-en">🏆 <strong>2022-2023</strong> School Scholarship First Class (top 10%)</span>
  <span class="lang-zh" style="display:none;">🏆 <strong>2022-2023</strong> 学年校一等奖学金（前 10%）</span>
</div>
<div class="interactive-item">
  <span class="lang-en">🥇 <strong>2022-2023 & 2023-2024</strong> Excellent Graduate Student</span>
  <span class="lang-zh" style="display:none;">🥇 <strong>2022-2023 & 2023-2024</strong> 学年优秀研究生</span>
</div>
<div class="interactive-item">
  <span class="lang-en">🥇 Gold Award of the 14th "Challenge Cup" QinChuangYuan Platform National College Students' Entrepreneurship Competition (2nd)</span>
  <span class="lang-zh" style="display:none;">🥇 第十四届“挑战杯”秦创原中国大学生创业计划竞赛全国金奖（第 2 完成人）</span>
</div>
<div class="interactive-item">
  <span class="lang-en">🥉 Third Prize in the 11th "Certification Cup" Mathematical China Online Modeling Challenge in 2018</span>
  <span class="lang-zh" style="display:none;">🥉 2018 年第十一届“认证杯”数学中国数学建模网络挑战赛三等奖</span>
</div>
<div class="interactive-item">
  <span class="lang-en">📜 3 items of Software Copyright</span>
  <span class="lang-zh" style="display:none;">📜 授权软件著作权 3 项</span>
</div>

<!-- Academic Activities -->
<div class="section-header">😄 <span class="lang-en">Academic Activities</span><span class="lang-zh" style="display:none;">学术活动</span></div>

<div class="interactive-item">
  <span class="date-tag">2026.12</span>
  <span class="lang-en">"The IEEE Pacific Rim International Symposium on Dependable Computing (PRDC) 2026 Doctoral Symposium"</span>
  <span class="lang-zh" style="display:none;">IEEE 环太平洋可信计算国际会议（PRDC 2026）博士生论坛</span>
</div>
<div class="interactive-item">
  <span class="date-tag">2026.11</span>
  <span class="lang-en">"The CCF Clear Water Bay Forum on Cybersecurity and Intelligent Security at HKUST"</span>
  <span class="lang-zh" style="display:none;">CCF 清水湾网络与智能安全论坛（香港科技大学）</span>
</div>
<div class="interactive-item">
  <span class="date-tag">2021.10</span>
  <span class="lang-en">"Smart Space Network and Information Security" Advanced Training Program</span>
  <span class="lang-zh" style="display:none;">“智能空间网络与信息安全”高级研修班</span>
</div>

<!-- Reviewer -->
<div class="section-header">📖 <span class="lang-en">Reviewer</span><span class="lang-zh" style="display:none;">期刊审稿</span></div>
<div class="reviewer-grid">
  <span class="reviewer-pill">IEEE TIFS</span>
  <span class="reviewer-pill">IEEE TDSC</span>
  <span class="reviewer-pill">IEEE TMC</span>
  <span class="reviewer-pill">IEEE Access</span>
</div>

<!-- Others -->
<div class="section-header">🤝 <span class="lang-en">Collaboration & Contact</span><span class="lang-zh" style="display:none;">学术合作与交流</span></div>
<div class="collab-box">
  <div class="lang-en">
    I welcome research collaborations and academic exchanges. Please feel free to reach out if you are interested in my research.<br>
    If you have any research collaboration or career opportunities that align with my interests and expertise, please feel free to contact me. Fighting!
  </div>
  <div class="lang-zh" style="display:none;">
    欢迎任何形式的科研合作与学术交流！如果您对我的研究方向感兴趣，请随时与我联系。<br>
    若有与我研究兴趣相契合的科研合作或职业发展机会，也欢迎随时沟通交流。Fighting!
  </div>
</div>

<script>
  function applyLanguage(lang) {
    const enEls = document.querySelectorAll('.lang-en');
    const zhEls = document.querySelectorAll('.lang-zh');
    const btn = document.getElementById('lang-toggle');

    if (lang === 'zh') {
      enEls.forEach(el => el.style.display = 'none');
      zhEls.forEach(el => el.style.display = '');
      if (btn) btn.textContent = '🌐 Switch to English';
    } else {
      zhEls.forEach(el => el.style.display = 'none');
      enEls.forEach(el => el.style.display = '');
      if (btn) btn.textContent = '🌐 切换为中文';
    }
    localStorage.setItem('academic_site_lang', lang);
  }

  function toggleLanguage() {
    const current = localStorage.getItem('academic_site_lang') || 'en';
    applyLanguage(current === 'en' ? 'zh' : 'en');
  }

  document.addEventListener('DOMContentLoaded', () => {
    const saved = localStorage.getItem('academic_site_lang') || 'en';
    applyLanguage(saved);
  });
</script>
