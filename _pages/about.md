---
permalink: /
excerpt: "PhD Candidate • ML for Stock Market Forecasting • Data Engineering & BI • Public Writing"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="hero">
  <img class="hero-img" src="https://upload.wikimedia.org/wikipedia/commons/5/5d/Gezicht_op_Ankara_Rijksmuseum_SK-A-2055.jpeg" alt="View of Ankara">
  <div class="hero-overlay"></div>

  <div class="hero-content">
    <div class="kicker">PhD Candidate · Intelligent Systems group, Bernoulli Institute · University of Groningen · Supervised by Prof. Michael Biehl &amp; Prof. Nicolai Petkov</div>
    <h1 class="title">Ozancan Ozdemir</h1>

    <p class="subtitle">I study machine learning for <strong>stock market forecasting</strong> with <strong>fundamental indicators</strong>, with an emphasis on feature selection and robust evaluation. Alongside my PhD I work as a <strong>data engineering &amp; BI consultant</strong>, and I write publicly about AI, labor markets, and institutions.</p>

    <div class="chips">
      <span class="chip">Time Series</span>
      <span class="chip">Stock Market</span>
      <span class="chip">Deep Learning</span>
      <span class="chip chip-r">
        <span class="dot-r">R</span> R Developer
      </span>
      <span class="chip">Data Engineering</span>
      <span class="chip">Forecasting</span>
      <span class="chip">Evaluation</span>
    </div>

    <div class="cta-row">
      <a class="btn primary" href="https://ozancanozdemir.github.io/cv/">CV</a>
      <a class="btn" href="/publications/">Publications</a>
      <a class="btn" href="/talks/">Talks</a>
      <a class="btn" href="https://x.com/OzancanOzdemir">X</a>
      <a class="btn" href="/tr/">Türkçe</a>
    </div>
  </div>
</div>

<div class="stats">
  <div class="stat">
    <div class="stat-top">Research</div>
    <div class="stat-main">ML for Time Series</div>
    <div class="stat-sub">Forecasting · representation learning · robustness</div>
  </div>
  <div class="stat">
    <div class="stat-top">Finance</div>
    <div class="stat-main">Stock Market</div>
    <div class="stat-sub">Excess returns · fundamentals · feature selection</div>
  </div>
  <div class="stat">
    <div class="stat-top">Engineering</div>
    <div class="stat-main">Data Engineering &amp; BI</div>
    <div class="stat-sub">Microsoft Fabric · dbt · Power BI · SQL Server · R</div>
  </div>
</div>

---

## Selected publications

<div class="selpubs">
{% assign selected = site.publications | where: "selected", true | sort: "date" | reverse %}
{% for pub in selected %}
  <div class="selpub">
    <a class="selpub-title" href="{{ pub.url | relative_url }}">{{ pub.title }}</a>
    <div class="selpub-meta"><em>{{ pub.venue }}</em> · {{ pub.date | date: "%Y" }}{% if pub.paperurl %} · <a href="{{ pub.paperurl }}">Paper</a>{% endif %}</div>
    {% if pub.short_summary %}<div class="selpub-sum">{{ pub.short_summary }}</div>{% endif %}
  </div>
{% endfor %}
  <div class="selpub-all"><a href="/publications/">All publications →</a></div>
</div>

---

## Current work

- **PhD thesis.** Classification pipelines for stock return prediction from fundamental indicators, evaluated out of sample against standard asset-pricing baselines.
- **European benchmark.** Exploring a fundamental-analysis benchmark for European companies based on ESEF/XBRL filings.

---

## Writing

<div class="grid2">
  <a class="linkcard t24" href="https://t24.com.tr/yazarlar/ozancan-ozdemir">
    <div class="brand">
      <!-- T24 badge/wordmark (stylized, not official asset) -->
      <svg viewBox="0 0 92 28" aria-hidden="true">
        <rect x="0" y="0" width="92" height="28" rx="10" fill="currentColor" opacity="0.10"/>
        <text x="12" y="19" font-size="14" font-family="ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto" font-weight="800" fill="currentColor">T24</text>
        <path d="M48 8h30" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity="0.55"/>
        <path d="M48 14h24" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity="0.40"/>
        <path d="M48 20h18" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity="0.25"/>
      </svg>
    </div>
    <div>
      <div class="label">T24 Column</div>
      <div class="desc">Public essays on AI, society, and democratic life (Turkish).</div>
      <div class="hint">Read the column →</div>
    </div>
  </a>

  <a class="linkcard ss" href="https://substack.com/@ozancanozdemir">
    <div class="brand">
      <!-- Substack badge/wordmark (stylized, not official asset) -->
      <svg viewBox="0 0 120 28" aria-hidden="true">
        <rect x="0" y="0" width="120" height="28" rx="10" fill="currentColor" opacity="0.10"/>
        <path d="M12 9h16M12 14h16M12 19h16" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity="0.8"/>
        <text x="36" y="19" font-size="12.5" font-family="ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto" font-weight="800" fill="currentColor">Substack</text>
      </svg>
    </div>
    <div>
      <div class="label">Substack</div>
      <div class="desc">Notes, drafts, and ongoing thinking — more informal.</div>
      <div class="hint">Open Substack →</div>
    </div>
  </a>
</div>

<div class="latest">
<div class="latest-head">Latest on this site</div>
{% for post in site.posts limit: 5 %}
<div class="latest-item"><span class="latest-date">{{ post.date | date: "%b %Y" }}</span><a href="{{ post.url | relative_url }}">{{ post.title }}</a></div>
{% endfor %}
<div class="selpub-all"><a href="/year-archive/">All posts →</a></div>
</div>

---

<style>
  /* HERO */
  .hero { position: relative; border-radius: 18px; overflow: hidden; margin: 0 0 1.1rem 0; min-height: 360px; display:flex; }
  .hero-img { position:absolute; inset:0; width: 100%; height: 100%; object-fit: cover; display:block; }
  .hero-overlay { position:absolute; inset:0; background: linear-gradient(90deg, rgba(0,0,0,.82), rgba(0,0,0,.45)); }
  .hero-content { position:relative; z-index:1; width:100%; padding: 28px; display:flex; flex-direction:column; justify-content:flex-end; gap: 10px; }
  .kicker { color: rgba(255,255,255,.88); font-size: .95rem; letter-spacing: .2px; }
  .title { color:#fff; margin:0; font-size: 2.25rem; line-height:1.1; }
  .subtitle { color: rgba(255,255,255,.90); margin: 0; max-width: 980px; font-size: 1.05rem; }

  /* CHIPS */
  .chips { display:flex; flex-wrap:wrap; gap:8px; margin-top: 6px; }
  .chip { display:inline-flex; align-items:center; gap:8px; padding: 7px 10px; border-radius: 999px;
          border: 1px solid rgba(255,255,255,.30); background: rgba(255,255,255,.10); color:#fff;
          backdrop-filter: blur(6px); font-size: .92rem; }
  .chip-r { border-color: rgba(255,255,255,.45); background: rgba(255,255,255,.16); }
  .dot-r { width: 22px; height: 22px; border-radius: 999px; display:inline-flex; align-items:center; justify-content:center;
           background: rgba(255,255,255,.20); border: 1px solid rgba(255,255,255,.30); font-weight: 800; }

  /* CTA */
  .cta-row { display:flex; flex-wrap:wrap; gap:10px; margin-top: 8px; }
  .btn { display:inline-block; padding:10px 14px; border-radius: 999px; text-decoration:none;
         border: 1px solid rgba(255,255,255,.38); color:#fff; background: rgba(255,255,255,.10);
         backdrop-filter: blur(6px); }
  .btn:hover { background: rgba(255,255,255,.16); }
  .btn.primary { border-color: rgba(255,255,255,.55); background: rgba(255,255,255,.18); }

  /* STATS */
  .stats { display:grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin: 10px 0 0 0; }
  .stat { border: 1px solid rgba(0,0,0,.10); border-radius: 16px; padding: 14px; background: rgba(255,255,255,.80); }
  .stat-top { font-size: .85rem; opacity: .75; }
  .stat-main { font-size: 1.08rem; font-weight: 800; margin-top: 4px; }
  .stat-sub { font-size: .92rem; opacity: .75; margin-top: 6px; line-height: 1.35; }

  /* SELECTED PUBLICATIONS */
  .selpubs { display:flex; flex-direction:column; gap: 10px; margin-top: 6px; }
  .selpub { border: 1px solid rgba(0,0,0,.10); border-radius: 14px; padding: 12px 14px; background: rgba(255,255,255,.85); }
  .selpub-title { font-weight: 800; text-decoration:none; line-height: 1.35; }
  .selpub-meta { font-size: .92rem; opacity: .78; margin-top: 4px; }
  .selpub-all { font-weight: 800; margin-top: 2px; }

  /* WRITING CARDS */
  .grid2 { display:grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .linkcard { display:flex; gap: 12px; align-items:flex-start; text-decoration:none;
              border: 1px solid rgba(0,0,0,.10); border-radius: 16px; padding: 14px;
              background: rgba(255,255,255,.85); }
  .linkcard:hover { transform: translateY(-1px); transition: transform .12s ease; }
  .brand { width: 120px; height: 40px; border-radius: 14px; display:flex; align-items:center; justify-content:center;
           border: 1px solid rgba(0,0,0,.08); background: rgba(0,0,0,.03); color: rgba(0,0,0,.78); flex: 0 0 auto; }
  .brand svg { width: 100%; height: 100%; padding: 6px 8px; }

  .label { font-weight: 900; color: rgba(0,0,0,.88); letter-spacing: .1px; }
  .desc { color: rgba(0,0,0,.72); margin-top: 2px; line-height: 1.35; }
  .hint { margin-top: 10px; font-weight: 800; color: rgba(0,0,0,.82); }

  /* 3 cards row */
  .grid { display:grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 10px; }
  .card { border: 1px solid rgba(0,0,0,.10); border-radius: 16px; padding: 16px; background: rgba(255,255,255,.80); }
  .card-title { font-weight: 900; font-size: 1.05rem; margin-bottom: 6px; }
  .card-text { margin: 0; opacity: .82; line-height: 1.45; }
  .mini { display:flex; flex-wrap:wrap; gap:8px; margin-top: 12px; }
  .pill { display:inline-block; padding: 6px 10px; border-radius: 999px; font-size: .9rem;
          border: 1px solid rgba(0,0,0,.10); background: rgba(0,0,0,.03); }

  .selpub-sum { font-size: .93rem; opacity: .82; margin-top: 6px; line-height: 1.4; }
  .latest { display:flex; flex-direction:column; gap: 8px; margin-top: 16px; }
  .latest-head { font-weight: 900; }
  .latest-item { display:flex; gap: 12px; align-items:baseline; }
  .latest-date { flex: 0 0 76px; font-size: .88rem; opacity: .7; }
  
  /* Responsive */
  @media (max-width: 980px) {
    .stats { grid-template-columns: 1fr; }
    .grid { grid-template-columns: 1fr; }
    .grid2 { grid-template-columns: 1fr; }
    .hero { min-height: 320px; }
    .hero-content { padding: 22px; }
    .title { font-size: 2.0rem; }
    .brand { width: 140px; }
  }
</style>
