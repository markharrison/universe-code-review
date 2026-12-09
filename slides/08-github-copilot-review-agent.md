---
title: GitHub Copilot Review Agent
layout: content
---

::title::

# GitHub Copilot Review Agent

<ReviewAgentBadge />

::default::

**AI helps us write code faster. Reviewing and approving has become the bottleneck.**

<section class="review-agent-stat">
  <p class="review-agent-stat-value"><strong>17% → &gt;40%</strong></p>
  <div>
    <p class="review-agent-stat-description"><em>Share of GitHub pull requests first drafted by a detectable coding agent, March to September 2026</em></p>
    <p class="review-agent-stat-source"><a href="https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/#developers-are-reshaping-their-workflow" target="_blank" rel="noopener noreferrer">Source: GitHub Octoverse 2026</a></p>
  </div>
</section>

<div class="review-agent-points">
  <p>Copilot reviews your code and gives feedback,</p>
  <p class="review-agent-detail">Often with suggested changes you can apply in a couple of clicks.</p>
  <p>Use a branch ruleset to automatically request Copilot code review on pull requests.</p>
  <p>Give Copilot more context about your project:</p>
  <p class="review-agent-detail"><strong>Custom instructions</strong>: set team standards and tell Copilot what to check in reviews (Active).</p>
  <p class="review-agent-detail"><strong>Copilot Memory</strong>: learns repository facts and coding preferences over time (Passive).</p>
</div>

<!--
In a branch ruleset, enable "Automatically request Copilot code review".
Optionally enable reviews of new pushes and draft pull requests.
https://docs.github.com/copilot/how-tos/agents/copilot-code-review/automatic-code-review
-->

<style scoped>
.review-agent-stat {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  align-items: center;
  gap: 20px;
  margin: 8px 0 30px;
  padding: 8px 18px;
  border-left: 4px solid #08872a;
}

.review-agent-stat p {
  margin: 0;
}

.review-agent-stat-value {
  color: #fff;
  font-size: 44px;
  font-weight: 700;
  line-height: 1;
}

.review-agent-stat-description {
  font-size: 17px;
  line-height: 1.3;
}

.review-agent-stat-source {
  margin-top: 4px !important;
  font-size: 15px;
  line-height: 1.3;
}

.review-agent-stat-source a {
  color: var(--deck-accent);
  text-decoration: underline;
}

.review-agent-points p {
  margin: 0 0 16px;
  line-height: 1.3;
}

.review-agent-points p:last-child {
  margin-bottom: 0;
}

.review-agent-points .review-agent-detail {
  margin-top: -8px;
  margin-left: 32px;
  font-size: 0.85em;
}
</style>
