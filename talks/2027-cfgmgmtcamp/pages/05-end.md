---
layout: section
---

# How to get involved

---

# Try it, break it, tell us

<!-- REFRESH-BEFORE-TALK: Release timeline and “Try the beta” link. As of 2026-12-01: 1.0.0-beta1 out (1 December 2026, after 1.0.0-alpha1 on 13 November 2026); release candidates and 1.0.0 not yet released. Recompute: `gh release list -R voxpupuli/openvox-ca --limit 5` and the 1.0.0 milestone, `gh api repos/voxpupuli/openvox-ca/milestones`. Move the orange “Out now” stop, its date and the link to the latest release. -->

<div class="relative grid grid-cols-4 gap-6 mt-4 text-center">
  <div class="absolute h-1 rounded-full" style="top: calc(3.75rem - 2px); left: 12.5%; width: 25%; background: var(--ov-orange)"></div>
  <div class="absolute h-1 rounded-full" style="top: calc(3.75rem - 2px); left: 37.5%; width: 50%; background: repeating-linear-gradient(90deg, var(--ov-muted) 0 10px, transparent 10px 18px)"></div>
  <div class="relative">
    <div class="h-6 mb-2 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">Done</div>
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><div class="i-ph-flask-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700">1.0.0-alpha1</div>
    <div class="text-sm" style="color: var(--ov-muted)">13 November 2026</div>
  </div>
  <div class="relative">
    <div class="h-6 mb-2 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">Out now</div>
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-ink); background: var(--ov-orange)"><div class="i-ph-snowflake-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700">1.0.0-beta1</div>
    <div class="text-sm" style="color: var(--ov-muted)">1 December 2026<br>Feature freeze</div>
  </div>
  <div class="relative">
    <div class="h-6 mb-2 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">Next</div>
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-muted); background: var(--ov-paper)"><div class="i-ph-check-circle-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700">Release candidates</div>
    <div class="text-sm" style="color: var(--ov-muted)"></div>
  </div>
  <div class="relative">
    <div class="h-6 mb-2 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">Finally</div>
    <div class="w-14 h-14 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-muted); background: var(--ov-paper)"><div class="i-ph-flag-checkered-duotone text-2xl" /></div>
    <div class="mt-3 text-lg font-700">1.0.0</div>
    <div class="text-sm" style="color: var(--ov-muted)">No dates yet</div>
  </div>
</div>

<div class="grid grid-cols-3 gap-5 mt-10">
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-download-simple-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Try the beta</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Tarballs and deb/rpm packages on the <a href="https://github.com/voxpupuli/openvox-ca/releases/tag/v1.0.0-beta1">release page</a>; container images and the Helm chart on GHCR</div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-bug-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Tell us what breaks</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Feedback on the beta helps most right now: <a href="https://github.com/voxpupuli/openvox-ca/issues">issues</a></div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-git-pull-request-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Send a patch</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Start with <a href="https://github.com/voxpupuli/openvox-ca/blob/main/CONTRIBUTING.md">CONTRIBUTING.md</a></div>
</div>
</div>

<!--
- Try the beta: [1.0.0-beta1](https://github.com/voxpupuli/openvox-ca/releases/tag/v1.0.0-beta1), a pre-release published 1 December 2026, with tarballs, `.deb`/`.rpm`, container images (distroless by default, or Alpine) and the Helm chart. Feedback on it is the most useful contribution right now.
- Road to 1.0.0 (no dates): 1.0.0-beta1 is the feature freeze; release candidates come next, then 1.0.0. The beta added the last planned features: opt-in, rate-limited OCSP ([#593](https://github.com/voxpupuli/openvox-ca/pull/593)), `openvox-ca-ctl renew` ([#588](https://github.com/voxpupuli/openvox-ca/pull/588)) and file export of the CA certificate and CRL ([#589](https://github.com/voxpupuli/openvox-ca/pull/589)), plus a distroless image. The 1.0.0 milestone had no open issues on 1 December 2026; new work is going to 1.1.0.
-->

---
layout: end
---

# Thank you

<div class="mt-8 text-2xl">

[github.com/voxpupuli/openvox-ca](https://github.com/voxpupuli/openvox-ca)

</div>

<div class="mt-12 text-sm opacity-75">

Slides licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Chris Boot & Trevor Vaughan

</div>
