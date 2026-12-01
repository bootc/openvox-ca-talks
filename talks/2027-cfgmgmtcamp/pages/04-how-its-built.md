---
layout: section
---

# How it’s built

---

# Built with LLMs

<!-- REFRESH-BEFORE-TALK: The two stats. As of 2026-12-01: 245 commits mentioning the council; 21 docs-audit + 62 docs-update commits (shown as 80+). Recompute: `gh api 'search/commits?q=repo:voxpupuli/openvox-ca+council' --jq .total_count`, then the same with `docs-audit` and `docs-update` as the query. Round down on the slide, put exact figures and the new date in the speaker notes. -->

<div class="relative grid grid-cols-5 gap-4 mt-6 text-center">
  <div class="absolute h-1 rounded-full" style="top: calc(1.75rem - 2px); left: 10%; width: 80%; background: var(--ov-orange)"></div>
  <div class="relative">
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><div class="i-ph-robot-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700 leading-tight">LLM agents</div>
    <div class="mt-1 text-sm" style="color: var(--ov-muted)">write the change</div>
  </div>
  <div class="relative">
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><div class="i-ph-gavel-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700 leading-tight">Review council</div>
    <div class="mt-1 text-sm" style="color: var(--ov-muted)"><a href="https://github.com/lolables/lola-mod-review-council">lola-mod-review-council</a></div>
  </div>
  <div class="relative">
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><div class="i-ph-book-open-text-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700 leading-tight">Project docs</div>
    <div class="mt-1 text-sm" style="color: var(--ov-muted)"><a href="https://github.com/lolables/lola-mod-project-docs">lola-mod-project-docs</a></div>
  </div>
  <div class="relative">
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><div class="i-ph-smiley-angry-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700 leading-tight">Cranky review</div>
    <div class="mt-1 text-sm" style="color: var(--ov-muted)"><a href="https://github.com/lolables/lola-mod-cranky-review">lola-mod-cranky-review</a></div>
  </div>
  <div class="relative">
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-ink); background: var(--ov-orange)"><div class="i-ph-git-merge-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700 leading-tight">CI, then a human</div>
    <div class="mt-1 text-sm" style="color: var(--ov-muted)">approves and merges</div>
  </div>
</div>

<div class="grid grid-cols-2 gap-6 mt-10">
<div class="text-center">
<div class="text-5xl font-700" style="color: var(--ov-orange)">245</div>
<div class="mt-1 text-base" style="color: var(--ov-muted)">commits citing the review council</div>
</div>
<div class="text-center">
<div class="text-5xl font-700" style="color: var(--ov-orange)">80+</div>
<div class="mt-1 text-base" style="color: var(--ov-muted)">docs audits and updates</div>
</div>
</div>

<!--
- openvox-ca is written with LLM coding agents, Claude Code among them. The lola modules come from https://github.com/lolables:
  - **review-council**: a panel of reviewer agents (security, testing, docs, operations, intent drift) that reviews changes; its findings are verified against the code before they're reported.
  - **project-docs**: `/docs-audit` finds drift between code and documentation, `/docs-update` fixes it.
  - **cranky-review**: a fickle FOSS user who tries the documented commands and reports where docs and reality disagree (e.g. [#653](https://github.com/voxpupuli/openvox-ca/pull/653), a batch of cranky-review docs fixes).
- Humans approve and merge every PR, but not every line gets read. The safety net is the automation on the next slide.
- Numbers from GitHub commit search on 1 December 2026 (**recheck before the talk**):
  - 245 commits mentioning the council, e.g. "Raised as a low finding by the Council review on #697";
  - 21 commits mentioning `docs-audit` and 62 mentioning `docs-update` (some may overlap).
-->

---

# What every PR has to pass

<!-- REFRESH-BEFORE-TALK: Merge rules in the dark bar. As of 2026-12-01: required checks “CI success” and “Container images success”, CodeQL (errors, high or higher), signed commits, one approving review. Recompute: `gh api repos/voxpupuli/openvox-ca/rules/branches/main`; for the CI cards, the job names in `.github/workflows/ci.yml`. Update the bar, the cards and the speaker notes. -->

<div class="grid grid-cols-3 gap-4">
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-lg font-700"><div class="i-ph-stack-duotone text-2xl shrink-0" style="color: var(--ov-orange)" />The real OpenVox stack</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">An OpenVox 8 agent, OpenVox Server (CA disabled) and OpenVoxDB</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-lg font-700"><div class="i-ph-database-duotone text-2xl shrink-0" style="color: var(--ov-orange)" />Real storage backends</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">PostgreSQL, MySQL, etcd, Redis and OpenBao, each in its own suite</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-lg font-700"><div class="i-ph-arrows-left-right-duotone text-2xl shrink-0" style="color: var(--ov-orange)" />Migration round trip</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">OpenVox Server to openvox-ca and back, on the same directory</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-lg font-700"><div class="i-ph-file-magnifying-glass-duotone text-2xl shrink-0" style="color: var(--ov-orange)" />API contract</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">Responses checked against a contract recorded from OpenVox Server</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-lg font-700"><div class="i-ph-bug-beetle-duotone text-2xl shrink-0" style="color: var(--ov-orange)" />Unit tests</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">Under the Go race detector</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-lg font-700"><div class="i-ph-shield-check-duotone text-2xl shrink-0" style="color: var(--ov-orange)" />Security scans</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">CodeQL and govulncheck</div>
</div>
</div>

<div class="mt-8 px-5 py-4 rounded-xl flex items-center gap-3 text-base whitespace-nowrap" style="background: var(--ov-ink); color: var(--ov-paper)">
<span class="i-ph-git-merge-duotone inline-block text-3xl shrink-0" style="color: var(--ov-orange)"></span>
<span class="font-700 text-lg mr-1">To merge:</span>
<span>CI success</span><span style="color: var(--ov-orange)">·</span>
<span>container images build</span><span style="color: var(--ov-orange)">·</span>
<span>CodeQL clean</span><span style="color: var(--ov-orange)">·</span>
<span>signed commits</span><span style="color: var(--ov-orange)">·</span>
<span>one approving review</span>
</div>

<!--
- CI (`.github/workflows/ci.yml`) also runs format/vet/tidy, Dockerfile, Markdown and shell linting, the monitoring mixin, the Helm chart against Helm 3 and 4, release artefact and package builds, and compose integration tests.
- The OpenVox stack test runs real agents against openvox-ca with OpenVox Server (CA disabled) and OpenVoxDB, as on "Deliberate differences".
- Storage backends: one CI job each for PostgreSQL, MySQL, etcd, Redis (two suites) and OpenBao, against the real service in a container, except etcd, whose suite runs an embedded etcd in-process.
- Merge rules are the `main` branch ruleset: required checks "CI success" and "Container images success", CodeQL with no errors or high-severity alerts, signed commits, no force pushes, and one approving review. Checked via the GitHub API on 1 December 2026.
-->
