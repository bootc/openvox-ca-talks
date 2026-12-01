---
layout: section
---

# Background

---

# Where this started

<!-- REFRESH-BEFORE-TALK: Latest openvox-ca release in the timeline’s “Today” stop. As of 2026-12-01: 1.0.0-alpha1. Recompute: `gh release list -R voxpupuli/openvox-ca --limit 1`. If newer, update this stop and every `1.0.0-alpha1` in pages/ (`grep -rn 1.0.0-alpha1 pages/`). -->

<div class="relative grid grid-cols-4 gap-6 mt-8 mb-10 text-center">
  <div class="absolute h-1 rounded-full" style="top: calc(4.75rem - 2px); left: 12.5%; width: 25%; background: repeating-linear-gradient(90deg, var(--ov-muted) 0 10px, transparent 10px 18px)"></div>
  <div class="absolute h-1 rounded-full" style="top: calc(4.75rem - 2px); left: 37.5%; width: 50%; background: var(--ov-orange)"></div>
  <div class="absolute text-sm italic px-3 py-0.5 rounded-full" style="top: calc(4.75rem - 2.2rem); left: 25%; transform: translateX(-50%); color: var(--ov-muted); background: var(--ov-code-bg)">stalled at the CA</div>

  <div class="relative">
    <div class="h-8 mb-3 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">2020</div>
    <div class="w-16 h-16 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-muted); background: var(--ov-paper)"><div class="i-ph-diamond-duotone text-3xl" /></div>
    <div class="mt-4 text-xl font-700">simp-webrick</div>
    <div class="text-base" style="color: var(--ov-muted)">Puppet Server, back in Ruby</div>
  </div>

  <div class="relative">
    <div class="h-8 mb-3 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">February 2026</div>
    <div class="w-16 h-16 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><div class="i-ph-certificate-duotone text-3xl" /></div>
    <div class="mt-4 text-xl font-700">golang-puppet-ca</div>
    <div class="text-base" style="color: var(--ov-muted)">Just the CA, in Go</div>
  </div>

  <div class="relative">
    <div class="h-8 mb-3 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">April 2026</div>
    <div class="w-16 h-16 mx-auto rounded-full flex items-center justify-center border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)"><img src="../assets/voxpupuli-8bit-vox.svg" alt="Vox Pupuli 8-bit vox" class="w-11 h-11"></div>
    <div class="mt-4 text-xl font-700">To Vox Pupuli</div>
    <div class="text-base" style="color: var(--ov-muted)">Chris Boot takes over</div>
  </div>

  <div class="relative">
    <div class="h-8 mb-3 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">Today</div>
    <div class="w-16 h-16 mx-auto rounded-full flex items-center justify-center border-4 shadow-lg" style="border-color: var(--ov-ink); background: var(--ov-orange)"><div class="i-ph-rocket-launch-duotone text-3xl" /></div>
    <div class="mt-4 text-xl font-700">openvox-ca</div>
    <div class="text-base" style="color: var(--ov-muted)">1.0.0-alpha1</div>
  </div>
</div>

- The goal: a server that is easier to **scale**, **debug** and **maintain**
- OpenVox Server is Clojure on the JVM, and Clojure experts are rare
- The CA was the hardest part to port, and it stopped the 2020 attempt
- In SIMP (now [Sicura](https://www.sicura.us/)), the CA always ran as its own service

<div class="absolute bottom-6 left-14 text-xs" style="color: var(--ov-muted)">Vox Pupuli 8-bit vox by Shelly Coen, CC BY-SA 4.0</div>

<!--
- In 2020 I started porting the Puppet Server back to pure Ruby, for better scalability, easier debugging and easier maintenance. Very few people can debug, review or safely change Clojure.
- It was an offshoot of SIMP (the System Integrity Management Platform, now Sicura): [simp-webrick](https://github.com/trevor-vaughan/simp-webrick), forked from the last Puppet commit before the WEBrick master was removed ([puppet#6794](https://github.com/puppetlabs/puppet/pull/6794)).
- It stopped when I hit the CA integration: too much time and complexity for the time I had.
- SIMP and Sicura deployments always put the CA on a separate service, for separation of duties. So a fully separate CA was a natural fit.
- In February 2026 that became golang-puppet-ca, the CA on its own in Go; simp-webrick now proxies `/puppet-ca/v1` to it. In April 2026 I handed it to Vox Pupuli, where it became openvox-ca and Chris Boot took over as primary developer.
-->

---

# Why Go, and only for the CA

<!-- REFRESH-BEFORE-TALK: voxagent status in Trevor's box. As of 2026-12-01: proof of concept, started 2026-11-24. Recompute: `gh api repos/trevor-vaughan/voxagent/readme --jq .content | base64 -d | grep -m1 Status`. Update the box and its speaker notes. -->

<div class="grid grid-cols-[1fr_auto] gap-10 items-center -mt-2">
<div class="grid grid-cols-2 gap-4">
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-scissors-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Already separate</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Own API, often its own host</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-users-three-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Go isn’t new here</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)"><a href="https://github.com/choria-io/go-choria">Choria</a>, <a href="https://github.com/voxpupuli/g10k">g10k</a>, <a href="https://github.com/voxpupuli/webhook-go">webhook-go</a>, <a href="https://github.com/voxpupuli/gorge">gorge</a></div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-package-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />One static binary</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">No JVM, fewer moving parts</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-shield-check-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Easy to lock down</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Small, reviewable, isolated</div>
</div>
</div>
<figure class="text-center">
<img src="../assets/go-gopher.svg" alt="The Go gopher" class="h-44 mx-auto">
<figcaption class="text-xs mt-2" style="color: var(--ov-muted)">Gopher by Renee French, CC BY 4.0</figcaption>
</figure>
</div>

<div class="mt-5 px-5 py-4 rounded-xl flex items-center gap-5" style="background: var(--ov-ink); color: var(--ov-paper)">
<img src="../assets/trevor-vaughan.png" alt="Trevor Vaughan" class="w-16 h-16 rounded-full object-cover shrink-0" style="border: 3px solid var(--ov-orange)">
<div>
<div class="text-lg font-700"><span style="color: var(--ov-orange)">Trevor’s controversial take:</span> why stop at the CA?</div>
<div class="mt-1 text-sm opacity-85"><a href="https://github.com/trevor-vaughan/simp-webrick">simp-webrick</a>: a Ruby-only Puppet 8 server, from agent bootstrap to catalog apply, autoscaling on Kubernetes</div>
<div class="text-sm opacity-85"><a href="https://github.com/trevor-vaughan/voxagent">voxagent</a>: a Go Puppet agent with Ruby fallback. A proof of concept, started November 2026</div>
</div>
</div>

<!--
- The CA was a logical isolation point: agents and tools already reach it over its own HTTP API, and scaled-out OpenVox installs already split it onto a dedicated server. Replacing just the CA needs no change to catalogs, reports or OpenVoxDB.
- There is an appetite for Go in the Puppet space: Choria (Go since 2017), and Vox Pupuli's own g10k (r10k in Go, since 2015), webhook-go (the Puppet webhook server, since 2021) and gorge (a Puppet Forge server, since 2024). OpenVox View's backend is Go too.
- Go lets us cut the moving parts: one statically linked binary using the standard library's crypto, with no JVM or JRuby. That makes a more isolated, more secure CA, and an easier one to audit.
- Trevor's take (his call how hard to push it): if the CA can leave the JVM, why not the rest?
  - [simp-webrick](https://github.com/trevor-vaughan/simp-webrick) runs a Puppet 8 master in Ruby on Passenger/Apache, with all CA work delegated to the Go CA. Working today: full agent bootstrap (CSR, signed certificate, catalog compile, apply), CRL revocation with automatic refresh on the master, and autoscaled compilers on Kubernetes (minikube). Still open: persistent volumes, real (non-container) clients, a comparison with OpenVox Server. Its README still says "massive work in progress (…but it seems to work)".
  - [voxagent](https://github.com/trevor-vaughan/voxagent) is a Go Puppet agent with opportunistic Ruby fallback, started 24 November 2026 and marked proof of concept. It applies a catalog, writes a `report_format 12` report, and refuses a catalog containing types it can't implement before applying anything; `voxagent agent --server` does a run against an OpenVox server.
- We're not rewriting the whole server. The CA is a security perimeter, and it's the part that benefits most from being small and on its own.
-->
