---
layout: page
title: Projects
permalink: /projects/
description: "Flagship open-source platforms, Qorksoft LLC AI systems, Lake of Tears data lakehouse architecture, and enterprise engineering delivery."
---

<section id="lake-of-tears" class="lot-spotlight" style="margin-bottom: 2.5rem;">
  <div class="lot-top">
    <div>
      <div class="lot-brand-row">
        <img src="{{ "/images/lake-of-tears-logo.png" | relative_url }}" alt="Lake of Tears logo" class="lot-logo">
        <div>
          <div class="lot-tagline">Creator &amp; Lead Architect &middot; Open Source (MIT)</div>
          <h3>Lake of Tears</h3>
        </div>
      </div>

      <p class="lot-desc">
        A self-hosted, open-source Databricks alternative built on Kubernetes. Lake of Tears unifies object storage, Apache Iceberg tables, DuckDB SQL, Apache Airflow pipelines, Apache Superset BI, native Jupyter-backed notebooks, and multi-provider AI semantic search behind a single web shell and one-command Helm install.
      </p>

      <ul class="lot-features">
        <li><strong>Unified Storage &amp; Compute:</strong> MinIO S3 + Apache Iceberg (sort-on-write &amp; automated compaction DAGs) + DuckDB SQL &amp; DuckDB VSS vector search.</li>
        <li><strong>Multi-Provider AI Engine:</strong> Supports Anthropic Claude (Bedrock), OpenAI, Azure AI Foundry, Google Gemini, and local Ollama models for natural-language AI Query, Genie SQL assistant, agentic chunking, and Isolation Forest anomaly detection.</li>
        <li><strong>Enterprise Governance:</strong> Multi-workspace catalog sharing, OIDC / Okta / Microsoft Entra ID / Google / GitHub SSO, Databricks-parity AES-256-GCM secret vault (plus Azure Key Vault &amp; AWS Secrets Manager), and pluggable scheduled backups (S3, R2, GCS, Azure, SFTP).</li>
        <li><strong>TOON Declarative Ops &amp; Angler CLI:</strong> Compiles compact Token-Oriented Object Notation config directly into Helm streams with zero plaintext secrets on disk, paired with the <a href="https://github.com/Lake-of-Tears/angler" target="_blank" rel="noopener noreferrer">Angler CLI</a> (Homebrew &amp; Scoop).</li>
      </ul>

      <div class="hero-actions">
        <a class="btn btn-teal" href="https://thelakeoftears.com" target="_blank" rel="noopener noreferrer">thelakeoftears.com &#8599;</a>
        <a class="btn btn-secondary" href="https://github.com/Lake-of-Tears/lake-of-tears" target="_blank" rel="noopener noreferrer">Lake of Tears GitHub &#8599;</a>
        <a class="btn btn-secondary" href="https://www.qorksoft.com/#contact" target="_blank" rel="noopener noreferrer">Deploy via Qorksoft &#8599;</a>
      </div>
    </div>

    <div class="lot-screenshot-frame">
      <div class="lot-screenshot-bar">
        <span class="lot-dot"></span>
        <span class="lot-dot"></span>
        <span class="lot-dot"></span>
        <span class="lot-screenshot-url">lake.thelakeoftears.com</span>
      </div>
      <img src="{{ "/images/lake-of-tears-ui.jpg" | relative_url }}" alt="Lake of Tears unified workspace UI" class="lot-screenshot-img">
    </div>
  </div>
</section>

<h2>Contracting, Products &amp; Enterprise Delivery</h2>

<div class="project-stack">
  <article class="project-card">
    <div class="project-card-head">
      <h3>Qorksoft LLC — Founder &amp; Principal AI Engineer</h3>
      <span class="project-period">Active &middot; <a href="https://www.qorksoft.com" target="_blank" rel="noopener noreferrer">qorksoft.com &#8599;</a></span>
    </div>
    <p>
      My enterprise AI engineering and deployment firm focused on moving organizations from strategy to production. Through Qorksoft, I architect custom AI agents, Model Context Protocol (MCP) integrations, LLM evaluation harnesses, cloud-native microservices, and turnkey Lake of Tears data lakehouses deployed directly into client infrastructure.
    </p>
    <div class="project-tech">Anthropic Claude &middot; MCP / FastMCP &middot; Lake of Tears &middot; AWS Bedrock &middot; Azure AI Foundry &middot; Kubernetes &middot; Python &middot; TypeScript</div>
  </article>

  <article class="project-card">
    <div class="project-card-head">
      <h3>Automated Medallion Financial &amp; Operations Pipelines</h3>
      <span class="project-period">2026 &middot; Production Lakehouse Workloads</span>
    </div>
    <p>
      Architected automated Bronze/Silver/Gold pipelines powered by Lake of Tears, Python, DuckDB, and MinIO S3 to ingest multi-source POS, supplier invoicing, banking, and labor telemetry via REST, GraphQL, and direct Okta/SAML API flows — delivering automated COGS reconciliation, margin tracking, and operational analytics.
    </p>
    <div class="project-tech">Python &middot; DuckDB &middot; MinIO S3 &middot; Apache Iceberg &middot; Airflow &middot; GraphQL &middot; Okta / SAML</div>
  </article>

  <article class="project-card">
    <div class="project-card-head">
      <h3>Avenera.ai — Lead AI Software Engineer</h3>
      <span class="project-period">Jul 2025 – Aug 2026</span>
    </div>
    <p>
      Led a cross-functional engineering team building production enterprise AI applications and full-stack software. Architected end-to-end AI lifecycles in Azure AI Foundry managing multi-model deployments and structured evaluations across Claude, AWS Bedrock, Azure OpenAI, and Vertex AI; built Databricks RAG data pipelines; and shipped containerized Python MCP / FastMCP servers integrating Jira, Confluence, SharePoint, Slack, Microsoft Teams, and web automation.
    </p>
    <div class="project-tech">Azure AI Foundry &middot; Claude &middot; AWS Bedrock &middot; Vertex AI &middot; FastMCP &middot; FastAPI &middot; Spring Boot &middot; React &middot; Angular &middot; Databricks</div>
  </article>

  <article class="project-card">
    <div class="project-card-head">
      <h3>Cognizant Softvision — Lead Software Engineer Architect</h3>
      <span class="project-period">Feb 2020 – Jul 2025</span>
    </div>
    <p>
      Led full-stack systems architecture and production delivery across Fortune 100 and federal engagements: event-driven policy and underwriting microservices on Microsoft Azure for <strong>Liberty Mutual</strong>; high-throughput HIPAA/EDI Kubernetes claims validation for <strong>UnitedHealth Group / Optum</strong>; multi-million-transaction federal platforms for <strong>USAC Lifeline &amp; USPS</strong> (earning active Federal Public Trust Clearance); and enterprise Okta/OAuth2/JWT IAM platforms for <strong>MGM Resorts</strong> and <strong>Schneider Electric</strong>.
    </p>
    <div class="project-tech">Java Spring Boot &middot; Python &middot; TypeScript / Node.js &middot; React &middot; Angular &middot; AWS EKS &middot; Azure &middot; GCP &middot; Kubernetes &middot; Okta / OAuth2</div>
  </article>

  <article class="project-card">
    <div class="project-card-head">
      <h3>Scientific Games &amp; Earlier Systems Engineering</h3>
      <span class="project-period">2012 – 2020</span>
    </div>
    <p>
      Led full-stack squads at Scientific Games building Java Spring Boot microservices, modular Angular operations platforms, Redis caching layers, and ELK monitoring; delivered full-stack cloud systems for Softvision, Evus Technologies, and Konami Gaming following earlier Linux/network administration at Time Warner Cable, CDW, and U.S. Navy Electronic Technician service (2001–2005).
    </p>
    <div class="project-tech">Java &middot; Spring Boot &middot; Angular &middot; TypeScript &middot; Python / Django &middot; Docker &middot; Oracle / MySQL &middot; Elasticsearch</div>
  </article>
</div>

<h2>Open-Source Repositories</h2>

<p style="color: var(--text-muted); margin-bottom: 1rem;">
  Loaded live from GitHub across <a href="https://github.com/Lake-of-Tears" target="_blank" rel="noopener noreferrer">Lake-of-Tears</a> and <a href="https://github.com/hubbertj?tab=repositories" target="_blank" rel="noopener noreferrer">@hubbertj</a>.
</p>

<div id="repo-buttons" class="repo-buttons">
  <span style="color: var(--text-muted);">Loading repositories&hellip;</span>
</div>

<script>
  (function () {
    const container = document.getElementById("repo-buttons");
    if (!container) return;

    const endpoints = [
      { url: "https://api.github.com/orgs/Lake-of-Tears/repos?per_page=20&sort=updated", owner: "Lake-of-Tears", priority: 1 },
      { url: "https://api.github.com/users/hubbertj/repos?per_page=30&sort=updated", owner: "hubbertj", priority: 2 }
    ];

    const hiddenNames = new Set([".github", "roblex-super-platforming", "Regis", "komani-gaming-project"]);

    function escapeHtml(s) {
      return String(s)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    Promise.all(
      endpoints.map((ep) =>
        fetch(ep.url, { headers: { Accept: "application/vnd.github+json" } })
          .then((r) => (r.ok ? r.json() : []))
          .then((list) => (Array.isArray(list) ? list.map((repo) => ({ ...repo, _priority: ep.priority, _owner: ep.owner })) : []))
          .catch(() => [])
      )
    ).then((results) => {
      const merged = results
        .flat()
        .filter((repo) => repo && repo.html_url && repo.name && !repo.fork && !hiddenNames.has(repo.name))
        .sort((a, b) => {
          if (a._priority !== b._priority) return a._priority - b._priority;
          return new Date(b.pushed_at || 0) - new Date(a.pushed_at || 0);
        })
        .slice(0, 12);

      if (merged.length === 0) {
        container.innerHTML = '<span style="color: var(--text-muted);">View repositories directly on <a href="https://github.com/Lake-of-Tears" target="_blank" rel="noopener noreferrer">GitHub</a>.</span>';
        return;
      }

      container.innerHTML = merged
        .map((repo) => {
          const fullName = repo._owner === "Lake-of-Tears" ? `Lake-of-Tears/${repo.name}` : repo.name;
          const desc = repo.description ? escapeHtml(repo.description) : "Open-source engineering repository.";
          const lang = repo.language ? escapeHtml(repo.language) : "";
          const stars = typeof repo.stargazers_count === "number" && repo.stargazers_count > 0 ? `★ ${repo.stargazers_count}` : "";
          const meta = [lang, stars].filter(Boolean).join(" · ");

          return `
            <a class="repo-button" href="${repo.html_url}" target="_blank" rel="noopener noreferrer">
              <span class="repo-button-name">${escapeHtml(fullName)}</span>
              <span class="repo-button-desc">${desc}</span>
              ${meta ? `<span class="repo-button-meta">${meta}</span>` : ""}
            </a>
          `;
        })
        .join("");
    });
  })();
</script>
