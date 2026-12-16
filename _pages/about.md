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
  /* ================= 现代化学术主页美化样式 ================= */
  .lang-toolbar {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    margin-bottom: 16px;
    padding-bottom: 10px;
    border-bottom: 1px solid #eaecef;
  }
  .lang-switch-btn {
    cursor: pointer;
    padding: 5px 14px;
    border-radius: 999px;
    border: 1.5px solid #2563eb;
    background: #eff6ff;
    color: #1d4ed8;
    font-size: 0.85em;
    font-weight: 600;
    letter-spacing: 0.3px;
    transition: all 0.2s ease;
  }
  .lang-switch-btn:hover {
    background: #2563eb;
    color: #ffffff;
    box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
  }

  /* 标题与分隔线优化 */
  .page__content h1 {
    font-size: 1.38em;
    font-weight: 700;
    color: #1e293b;
    margin-top: 1.8em;
    margin-bottom: 0.85em;
    padding-bottom: 0.35em;
    border-bottom: 2px solid #e2e8f0;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  /* 个人简介高亮卡片 */
  .bio-card {
    background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
    border-left: 4px solid #2563eb;
    border-radius: 10px;
    padding: 18px 22px;
    margin-bottom: 20px;
    color: #334155;
    line-height: 1.75;
    box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
  }

  /* 论文卡片排版 */
  .pub-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
    padding: 16px 20px;
    margin-bottom: 14px;
    box-shadow: 0 2px 6px rgba(15, 23, 42, 0.03);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  }
  .pub-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(15, 23, 42, 0.07);
    border-color: #cbd5e1;
  }
  .pub-title {
    font-weight: 650;
    font-size: 1.02em;
    color: #0f172a;
    text-decoration: none !important;
    line-height: 1.45;
    display: inline-block;
    margin-bottom: 4px;
  }
  .pub-title:hover {
    color: #2563eb !important;
  }
  .pub-authors {
    font-size: 0.9em;
    color: #475569;
    margin-bottom: 8px;
  }
  .badge-ccf {
    display: inline-block;
    background: #fef2f2;
    color: #dc2626;
    border: 1px solid #fecaca;
    font-size: 0.78em;
    font-weight: 700;
    padding: 1px 8px;
    border-radius: 6px;
    margin-right: 6px;
  }
  .badge-venue {
    display: inline-block;
    background: #eff6ff;
    color: #1d4ed8;
    border: 1px solid #bfdbfe;
    font-size: 0.78em;
    font-weight: 600;
    padding: 1px 9px;
    border-radius: 6px;
    margin-right: 6px;
  }
  .badge-year {
    display: inline-block;
    background: #f1f5f9;
    color: #475569;
    font-size: 0.78em;
    font-weight: 600;
    padding: 1px 8px;
    border-radius: 6px;
  }

  /* News 时间标签与列表优化 */
  .news-list {
    list-style: none !important;
    padding-left: 0 !important;
  }
  .news-list li {
    padding: 8px 12px;
    margin-bottom: 8px;
    background: #ffffff;
    border: 1px solid #f1f5f9;
    border-radius: 8px;
    font-size: 0.94em;
    line-height: 1.6;
  }
  .date-tag {
    display: inline-block;
    background: #1e293b;
    color: #ffffff;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 0.8em;
    padding: 1px 8px;
    border-radius: 5px;
    margin-right: 8px;
  }

  /* 合作邀请底部框 */
  .collab-box {
    background: #f0fdf4;
    border: 1px solid #bbf7d0;
    border-radius: 10px;
    padding: 14px 18px;
    color: #166534;
    font-size: 0.94em;
    line-height: 1.7;
  }
</style>

<!-- 顶部语言切换栏 -->
<div class="lang-toolbar">
  <button id="lang-toggle" class="lang-switch-btn" onclick="toggleLanguage()">🌐 切换中文 / EN</button>
</div>

<!-- 个人简介 -->
<div class="bio-card">
  <div class="lang-en">
    I am currently a <strong>PG Visiting Intern</strong> at <strong>The Hong Kong University of Science and Technology (HKUST)</strong> and a <strong>Ph.D. candidate</strong> in Cyberspace Security at the School of Cyberspace Security, <strong>Hangzhou Dianzi University</strong>.<br>
    <strong>Research Interests:</strong> Applied Cryptography, Identity Authentication, AI Agent Security.<br><br>
    <a href='https://scholar.google.com'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
  </div>
  <div class="lang-zh" style="display:none;">
    我目前是<strong>香港科技大学（HKUST）</strong>研究生访问实习生（PG Visiting Intern），同时也是<strong>杭州电子科技大学</strong>网络空间安全学院在读博士生。<br>
    <strong>研究方向：</strong>应用密码学、身份认证、AI 智能体安全（AI Agent Security）。<br><br>
    <a href='https://scholar.google.com'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>
  </div>
</div>

<!-- News -->
<h1>🔥 <span class="lang-en">News</span><span class="lang-zh" style="display:none;">最新动态</span></h1>
<ul class="news-list">
  <li>
    <span class="date-tag">2026.11</span>
    <span class="lang-en">🎉🎉 Awarded funding from the <strong>Zhejiang Provincial Natural Science Foundation of China</strong>.</span>
    <span class="lang-zh" style="display:none;">🎉🎉 获批<strong>浙江省自然科学基金</strong>项目资助。</span>
  </li>
  <li>
    <span class="date-tag">2026.10</span>
    <span class="lang-en">🎉🎉 Our paper "<a href="https://ieeexplore.ieee.org/document/11703418">DPGA: Decentralized and Privacy-Preserving Group Authentication for Data Interactions in Dynamic Vehicular Platoons</a>" was accepted by <strong>IEEE Transactions on Dependable and Secure Computing (TDSC)</strong>!</span>
    <span class="lang-zh" style="display:none;">🎉🎉 论文 "<a href="https://ieeexplore.ieee.org/document/11703418">DPGA: Decentralized and Privacy-Preserving Group Authentication for Data Interactions in Dynamic Vehicular Platoons</a>" 被信息安全顶刊 <strong>IEEE TDSC</strong> 录用！</span>
  </li>
  <li>
    <span class="date-tag">2026.08</span>
    <span class="lang-en">🎉🎉 Our paper "<a href="https://ieeexplore.ieee.org/document/11583696">PAPS: A Power-Aware and Physically-Secure Cross-Domain Authentication Scheme for UAV-Assisted VANETs</a>" was accepted by <strong>IEEE Transactions on Dependable and Secure Computing (TDSC)</strong>!</span>
    <span class="lang-zh" style="display:none;">🎉🎉 论文 "<a href="https://ieeexplore.ieee.org/document/11583696">PAPS: A Power-Aware and Physically-Secure Cross-Domain Authentication Scheme for UAV-Assisted VANETs</a>" 被信息安全顶刊 <strong>IEEE TDSC</strong> 录用！</span>
  </li>
</ul>

<!-- Educations -->
<h1>📖 <span class="lang-en">Educations</span><span class="lang-zh" style="display:none;">教育背景</span></h1>
<div class="lang-en" markdown="1">
- **2026.09 - present**, PG Visiting Intern, The Hong Kong University of Science and Technology (HKUST), Hong Kong.
- **2024.09 - present**, Ph.D. candidate in School of Cyberspace Security, Hangzhou Dianzi University, Zhejiang. Advisor: Prof. [Yingjie Xia](https://faculty.hdu.edu.cn/wlkaqy/xyj/main.htm).
- **2021.09 - 2024.06**, M.E. in Electrical and Electronic Information, Jilin University of Chemical Technology, Jilin.
- **2017.09 - 2021.06**, B.E. in School of Computer Science and Technology, Hebei Finance University, Hebei.
</div>
<div class="lang-zh" style="display:none;" markdown="1">
- **2026.09 - 至今**，研究生访问实习生（PG Visiting Intern），香港科技大学（HKUST），香港。
- **2024.09 - 至今**，网络空间安全学院，博士研究生，杭州电子科技大学，浙江。导师：[夏莹杰](https://faculty.hdu.edu.cn/wlkaqy/xyj/main.htm) 教授。
- **2021.09 - 2024.06**，电子信息专业，工学硕士，吉林化工学院，吉林。
- **2017.09 - 2021.06**，计算机科学与技术学院，工学学士，河北金融学院，河北。
</div>

<!-- Publications -->
<h1>📝 <span class="lang-en">Publications</span><span class="lang-zh" style="display:none;">学术论文</span></h1>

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
<h1>💻 <span class="lang-en">Projects</span><span class="lang-zh" style="display:none;">科研项目</span></h1>
<div class="lang-en" markdown="1">
1. **Zhejiang Provincial Natural Science Foundation of China**, *"Research on Continuous Trusted Interaction Mechanism for Embodied Intelligence"*, 2027, **Role: Project Leader**.
2. **National Natural Science Foundation of China (NSFC)**, 2024 - Present.
3. **Scientific Research Project of Jilin Provincial Education Department**, 2021 - 2023.
</div>
<div class="lang-zh" style="display:none;" markdown="1">
1. **浙江省自然科学基金项目**，《具身智能持续可信交互机制研究》，2027，**项目负责人**。
2. **国家自然科学基金项目**，2024 - 至今，参与。
3. **吉林省教育厅科学研究项目**，2021 - 2023，参与。
</div>

<!-- Honors and Awards -->
<h1>🎖 <span class="lang-en">Honors and Awards</span><span class="lang-zh" style="display:none;">荣誉与奖项</span></h1>
<div class="lang-en" markdown="1">
- 2026-2027 School Scholarship First Class
- 2023-2024 School Scholarship First Class (top 2%)
- 2022-2023 School Scholarship First Class (top 10%)
- 2022-2023 & 2023-2024 Excellent Graduate Student
- Gold Award of the 14th "Challenge Cup" QinChuangYuan Platform National College Students' Entrepreneurship Competition (2nd)
- Third Prize in the 11th "Certification Cup" Mathematical China Online Modeling Challenge in 2018
- 3 items of Software Copyright
</div>
<div class="lang-zh" style="display:none;" markdown="1">
- 2026-2027 学年校一等奖学金
- 2023-2024 学年校一等奖学金（前 2%）
- 2022-2023 学年校一等奖学金（前 10%）
- 2022-2023 & 2023-2024 学年优秀研究生
- 第十四届“挑战杯”秦创原中国大学生创业计划竞赛全国金奖（第 2 完成人）
- 2018 年第十一届“认证杯”数学中国数学建模网络挑战赛三等奖
- 授权软件著作权 3 项
</div>

<!-- Academic Activities -->
<h1>😄 <span class="lang-en">Academic Activities</span><span class="lang-zh" style="display:none;">学术活动</span></h1>
<div class="lang-en" markdown="1">
- **2026.12** "The IEEE Pacific Rim International Symposium on Dependable Computing (PRDC) 2026 Doctoral Symposium"
- **2026.11** "The CCF Clear Water Bay Forum on Cybersecurity and Intelligent Security at HKUST"
- **2021.10** "Smart Space Network and Information Security" Advanced Training Program
</div>
<div class="lang-zh" style="display:none;" markdown="1">
- **2026.12** IEEE 环太平洋可信计算国际会议（PRDC 2026）博士生论坛
- **2026.11** CCF 清水湾网络与智能安全论坛（香港科技大学）
- **2021.10** “智能空间网络与信息安全”高级研修班
</div>

<!-- Reviewer -->
<h1>📖 <span class="lang-en">Reviewer</span><span class="lang-zh" style="display:none;">期刊审稿</span></h1>
<p>IEEE TIFS, IEEE TDSC, IEEE TMC, IEEE Access</p>

<!-- Others -->
<h1>🤝 <span class="lang-en">Collaboration & Contact</span><span class="lang-zh" style="display:none;">学术合作与交流</span></h1>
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
