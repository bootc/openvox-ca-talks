---
layout: section
---

# Architecture and compatibility

---

# Where it fits

<div class="-mt-2">

```mermaid {scale: 0.85}
flowchart LR
  agents["OpenVox / Puppet agents"]
  server["OpenVox Server compilers<br/>CA service off"]
  ca["openvox-ca"]:::accent
  tools["<code>openvox-ca-ctl</code><br/><code>puppetserver ca</code><br/>OpenVox View"]
  agents -- "catalogs, reports" --> server
  agents -- "CSRs, certificates, CRL<br/>(<code>ca_server</code>, port 8140)" --> ca
  tools -- "sign, revoke, clean" --> ca
  classDef accent fill:#eb8521,stroke:#1d1d1b,stroke-width:2px,font-weight:bold
```

</div>

<div class="grid grid-cols-2 gap-5 mt-2">
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-check-circle-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Separate CA server already?</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Agents need <b>no</b> changes</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-arrows-clockwise-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Single server today?</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Agents only need <code>ca_server</code></div>
</div>
</div>

<div class="mt-3 pr-20 text-sm" style="color: var(--ov-muted)">The same layout as a scaled-out OpenVox install (<a href="https://dev.to/betadots/scaling-puppet-infrastructure-3p2o">betadots: Scaling Puppet Infrastructure</a>)</div>

<!--
- Nothing new here architecturally: scaling OpenVox (or Puppet) beyond one server already means compilers with the CA service disabled (`certificate-authority-disabled-service` in `services.d/ca.cfg`) behind a load balancer, plus a single dedicated CA server. openvox-ca simply is that CA server.
- Reference: Martin Alfke (betadots), "Scaling Puppet Infrastructure", dev.to, February 2024.
- openvox-ca takes over every CA request on port 8140; catalogs, reports and OpenVoxDB are untouched.
- OpenVox Server and openvox-ca can't share a hostname and port, so the CA needs its own name or port. If you already run a separate CA server, openvox-ca takes over its hostname and port and agents don't notice. If you run a single OpenVox Server today, agents need `ca_server` (and `ca_port` if not 8140) in `puppet.conf`; that's a one-line change you can roll out with OpenVox itself before the cutover.
- Admin tooling: `openvox-ca-ctl` mirrors `puppetserver ca`; the HTTP API is the same one `puppetserver ca` and `puppet ssl` use. OpenVox View (the web dashboard) can also sign, revoke and clean through it.
Source: openvox-ca [`docs/migrating-from-puppet-server.md`](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md) (steps 6-7, "Agent configuration").
-->

---

# Same wire, same disk

<div class="grid grid-cols-2 gap-12">
<div>

### <span class="i-ph-plugs-connected-duotone inline-block align-middle mr-1" style="color: var(--ov-orange)"></span> On the wire

- Same CA HTTP API, Puppet's too
- Same `/puppet-ca/v1/…` path
- Same `auth.conf` defaults
- `openvox-ca-ctl` mirrors `puppetserver ca`
- Same three autosign modes

</div>
<div>

### <span class="i-ph-hard-drives-duotone inline-block align-middle mr-1" style="color: var(--ov-orange)"></span> On disk

| OpenVox Server | openvox-ca |
| --- | --- |
| `ca_crt.pem`, `ca_crl.pem` | <span class="i-ph-check-bold inline-block align-middle mr-1" style="color: var(--ov-orange)"></span>same |
| `requests/`, `signed/` | <span class="i-ph-check-bold inline-block align-middle mr-1" style="color: var(--ov-orange)"></span>same |
| `ca_key.pem` | <span class="i-ph-check-bold inline-block align-middle mr-1" style="color: var(--ov-orange)"></span>same |
| `inventory.txt` | <span class="i-ph-check-bold inline-block align-middle mr-1" style="color: var(--ov-orange)"></span>same format |
| `serial` | <span class="i-ph-minus-bold inline-block align-middle mr-1" style="color: var(--ov-muted)"></span>left alone |

</div>
</div>

<!--
- The `filesystem` backend (the default) reads and writes an OpenVox Server cadir as it stands ([#399](https://github.com/voxpupuli/openvox-ca/pull/399), since 1.0.0-alpha1): the CA key at `ca_key.pem`, and `inventory.txt` as OpenVox Server wrote it, revoked and expired history included, so revoking by name works for certificates OpenVox Server issued. New lines are appended in OpenVox Server's own format; nothing existing is rewritten.
- openvox-ca adds what it needs beside OpenVox Server's files (`.inventory.hmac`, `private/`, `locks/`); OpenVox Server ignores them. It leaves `serial` and the `infra_*` files alone, so OpenVox Server carries on from its own counter if the directory is handed back.
- It has to run as OpenVox Server's user (`puppet`), which the shipped systemd unit and packages already do.
- The responses on `/puppet-ca/v1` are checked in CI against a contract recorded from a real OpenVox Server ([#415](https://github.com/voxpupuli/openvox-ca/pull/415)); the remaining differences are listed in the API docs.
- Endpoints are served on both the bare path and `/puppet-ca/v1`, so it also works behind a prefix-stripping proxy.
- Authorisation defaults match OpenVox Server's shipped `auth.conf` (`certificate_status` is admin-only, via `pp_cli_auth` or the allow list) and `allow-subject-alt-names: false`.
- CLI mapping: `list`, `sign`, `revoke`, `clean`, `setup`, `import`, `generate` all have `openvox-ca-ctl` equivalents.
- **Autosigning**, compared with OpenVox Server's `certificate_authority.clj`:
  - Same: `false`/`true`/allow-list file/executable, chosen by the execute bit; the executable gets the certname as `argv[1]` and the CSR on stdin, exit 0 signs; the allow-list takes exact names, `*` and `*.domain` globs (any depth), ignores blank and `#` lines, and is re-read per CSR. SAN policy still applies to autosigned CSRs.
  - Extra: a 30 s timeout on the executable (OpenVox Server sets none); checks the executable's whole path, every directory and symlink, with OpenSSH `StrictModes` rules at startup and before every run ([#520](https://github.com/voxpupuli/openvox-ca/pull/520)), and logs its SHA-256; a sanitised environment; a warning for exit codes ≥ 126; wildcards anywhere in a pattern; works on any HA replica.
  - Gaps today: the executable doesn't get OpenVox Server's environment (`RUBYLIB`/`GEM_PATH`, secrets in env); its stdout/stderr isn't logged and ordinary rejections aren't either; `*.example.com` doesn't match bare `example.com` and globs are case-sensitive; a missing autosign file stops startup instead of meaning "off". The configuration lives in openvox-ca's own config (`autosign_config`), not `puppet.conf`, and defaults to off.

Sources: [README: Features](https://github.com/voxpupuli/openvox-ca/blob/main/README.md#features); [HTTP API reference](https://github.com/voxpupuli/openvox-ca/blob/main/docs/api.md); [Migration guide: directory layout mapping](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md#directory-layout-mapping), [CLI command mapping](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md#cli-command-mapping); [Storage backends: filesystem](https://github.com/voxpupuli/openvox-ca/blob/main/docs/storage-backends.md#filesystem-backend-default), [sharing the cadir with OpenVox Server](https://github.com/voxpupuli/openvox-ca/blob/main/docs/storage-backends.md#sharing-the-cadir-with-openvox-server); [HTTP API: differences from OpenVox Server](https://github.com/voxpupuli/openvox-ca/blob/main/docs/api.md#differences-from-openvox-server).
-->

---

# Inside openvox-ca

<!-- REFRESH-BEFORE-TALK: FIPS build: “BoringCrypto today”. As of 2026-12-01: BoringCrypto; native Go FIPS module not yet adopted. Recompute: `gh issue view 330 -R voxpupuli/openvox-ca --json state,closedAt`. If #330 is closed, check the release notes and update this slide and its FIPS notes, including the CMVP certificate statuses. -->

```mermaid {scale: 0.8}
%%{init: {'themeVariables': {'edgeLabelBackground': '#f4f0ea'}}}%%
flowchart LR
  net(["agents, tools"]) --> fe
  subgraph proc ["openvox-ca"]
    fe["frontend<br/>HTTP API, mTLS"]
    signer["signer<br/>CA key"]:::accent
    fe <-- "digest out, signature back" --> signer
  end
  fe --> store[("storage")]
  signer --> key[("key custody")]
  classDef accent fill:#eb8521,stroke:#1d1d1b,stroke-width:2px,font-weight:bold
```

- The network-facing process never holds the CA key
- Separate FIPS builds (BoringCrypto today)

<div class="flex items-center gap-2 flex-wrap mt-3"><span class="i-ph-database-duotone text-2xl" style="color: var(--ov-orange)"></span><span class="font-700 mr-2">Storage</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">filesystem (drop-in)</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">SQLite</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">PostgreSQL</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">MySQL</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">etcd</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">Redis</span></div>
<div class="flex items-center gap-2 flex-wrap mt-3"><span class="i-ph-key-duotone text-2xl" style="color: var(--ov-orange)"></span><span class="font-700 mr-2">Key custody</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">file</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">encrypted file</span><span class="px-2.5 py-0.5 rounded-full text-base" style="background: var(--ov-code-bg)">OpenBao Transit</span></div>

<!--
- The default topology is three processes:
  - a **launcher**, which spawns the other two;
  - a **signer**, the only process that ever loads the CA key, with no network listener;
  - a **frontend**, which serves every request but never holds the key.
- The frontend sends digests to the signer over a pre-connected Unix socketpair and gets signatures back. The two ends first do a mutual challenge-response using a per-start pre-shared key.
- So a memory-disclosure bug in the HTTP layer can't leak the CA key: it isn't there. That holds in containers too: the published images and the Helm chart run the same three-process topology. `--single-process` collapses it into one and gives up the isolation; it's a debugging aid.
- Storage backends share one contract: CA cert and key, CRL, inventory, CSRs and issued certificates. `filesystem` is the default (an OpenVox Server-style cadir); the HA backends come in the next section.
- Key custody: a plain file, a file encrypted at rest with AES-256-GCM, or an OpenBao Transit key that never leaves OpenBao. An existing plaintext key can now be encrypted where it is, or on its way into a new store, with `openvox-ca-ctl import --encrypt-ca-key` or `migrate` ([#577](https://github.com/voxpupuli/openvox-ca/pull/577)).
- Crypto is `crypto/x509` and `net/http` from the standard library, with cgo off, so the normal build is a single static binary.
- Ways to install [1.0.0-beta1](https://github.com/voxpupuli/openvox-ca/releases/tag/v1.0.0-beta1) (a pre-release, 1 December 2026): tarballs with SBOMs and signed provenance; container images `ghcr.io/voxpupuli/openvox-ca:1.0.0-beta1` (distroless, the default) and `:1.0.0-beta1-alpine`, both running as uid 65532 with a `HEALTHCHECK` ([#619](https://github.com/voxpupuli/openvox-ca/pull/619), [#643](https://github.com/voxpupuli/openvox-ca/pull/643), [#645](https://github.com/voxpupuli/openvox-ca/pull/645), [#623](https://github.com/voxpupuli/openvox-ca/pull/623); the CentOS Stream image is gone); the Helm chart from `oci://ghcr.io/voxpupuli/openvox-ca-charts/openvox-ca --version 1.0.0-beta1`, which now needs Kubernetes 1.34 or later ([#622](https://github.com/voxpupuli/openvox-ca/pull/622)); and `.deb` and `.rpm` packages, as release assets only (no apt or yum repository yet, [#257](https://github.com/voxpupuli/openvox-ca/issues/257); RPMs unsigned, [#256](https://github.com/voxpupuli/openvox-ca/issues/256)).
  - The packages run the CA as `puppet` and provision a CA on first start. On Debian and Ubuntu, `apt install` starts it, unless it finds an existing CA or OpenVox Server; on EL, `dnf install` installs only ([#557](https://github.com/voxpupuli/openvox-ca/pull/557), [#558](https://github.com/voxpupuli/openvox-ca/pull/558)).
- Configuration is strict: an unknown config key or a malformed `OPENVOX_CA_*` value refuses startup, naming it ([#554](https://github.com/voxpupuli/openvox-ca/pull/554)), and the filesystem backend refuses another backend's settings rather than quietly starting on an empty store ([#573](https://github.com/voxpupuli/openvox-ca/pull/573)).
- FIPS in 1.0.0-beta1: separate `_fips` release tarballs for linux/amd64 and linux/arm64, built with `GOEXPERIMENT=boringcrypto`. BoringCrypto needs cgo, so these are dynamically linked. The release workflow checks every `_fips` artefact really is a BoringCrypto build. All storage backends work with it. No FIPS container image or deb/rpm package yet.
- Planned, not on the 1.0.0 milestone ([#329](https://github.com/voxpupuli/openvox-ca/issues/329)): move to Go's native FIPS 140-3 module, building with `GOFIPS140=certified` ([#330](https://github.com/voxpupuli/openvox-ca/issues/330)). No cgo, so the FIPS binary becomes static too, which makes a FIPS image ([#328](https://github.com/voxpupuli/openvox-ca/issues/328)) and `openvox-ca-fips` packages ([#333](https://github.com/voxpupuli/openvox-ca/issues/333)) cheap.
  - The Go Cryptographic Module holds CMVP certificate #5247 (FIPS 140-3, Level 1, active, sunset 2031-04-26); BoringCrypto's #4735 sunsets in 2029. Statuses as researched on 2026-09-11 ([#318](https://github.com/voxpupuli/openvox-ca/issues/318)): **check again before quoting**.
  - Wording: "uses a FIPS 140-3 validated cryptographic module", never "openvox-ca is FIPS certified". Only a `GOFIPS140=certified` build is covered by #5247; `GODEBUG=fips140=on` alone runs unvalidated code ([#331](https://github.com/voxpupuli/openvox-ca/issues/331)).
  - Outside the module either way: SHA-1 (required by RFC 5280/6960 for key identifiers and OCSP cert IDs) and Argon2id for the optional encrypted CA key ([#332](https://github.com/voxpupuli/openvox-ca/issues/332)).

Sources: [CA key security: process isolation](https://github.com/voxpupuli/openvox-ca/blob/main/docs/ca-key-security.md#process-isolation), [key encryption at rest](https://github.com/voxpupuli/openvox-ca/blob/main/docs/ca-key-security.md#ca-key-encryption-at-rest); [OpenBao Transit-engine CA key](https://github.com/voxpupuli/openvox-ca/blob/main/docs/openbao-transit.md); [Storage backends](https://github.com/voxpupuli/openvox-ca/blob/main/docs/storage-backends.md); [Storage internals: backend contract](https://github.com/voxpupuli/openvox-ca/blob/main/docs/development/storage-internals.md#backend-contract); [Building, including FIPS](https://github.com/voxpupuli/openvox-ca/blob/main/CONTRIBUTING.md#building).
-->

---

# Migrating in four steps

<div class="grid grid-cols-4 gap-5 mt-10">
<div class="rounded-xl p-4 text-center" style="background: var(--ov-code-bg)">
<div class="w-11 h-11 mx-auto -mt-9 rounded-full flex items-center justify-center text-xl font-700 border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)">1</div>
<div class="mt-2 text-base leading-snug">Back up the CA directory</div>
</div>
<div class="rounded-xl p-4 text-center" style="background: var(--ov-code-bg)">
<div class="w-11 h-11 mx-auto -mt-9 rounded-full flex items-center justify-center text-xl font-700 border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)">2</div>
<div class="mt-2 text-base leading-snug">Disable the CA service in OpenVox Server <span style="color: var(--ov-muted)">(and set <code>ca_server</code> on agents, if it was a single server)</span></div>
</div>
<div class="rounded-xl p-4 text-center" style="background: var(--ov-code-bg)">
<div class="w-11 h-11 mx-auto -mt-9 rounded-full flex items-center justify-center text-xl font-700 border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)">3</div>
<div class="mt-2 text-base leading-snug">Start openvox-ca on the <b>same</b> CA directory: no import</div>
</div>
<div class="rounded-xl p-4 text-center" style="background: var(--ov-code-bg)">
<div class="w-11 h-11 mx-auto -mt-9 rounded-full flex items-center justify-center text-xl font-700 border-4" style="border-color: var(--ov-orange); background: var(--ov-paper)">4</div>
<div class="mt-2 text-base leading-snug">Run <code class="whitespace-nowrap">puppet agent --test</code> and check</div>
</div>
</div>

<div class="grid grid-cols-3 gap-5 mt-6">
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-arrow-u-up-left-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Rollback</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">Stop openvox-ca and switch OpenVox Server’s CA back on. Same directory, no changes.</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-arrow-counter-clockwise-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Coming back</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">Run <code>openvox-ca rebuild-inventory-hmac</code> first, if OpenVox Server signed anything meanwhile.</div>
</div>
<div class="rounded-xl px-5 py-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-seal-check-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Tested in CI</div>
<div class="mt-1 text-sm" style="color: var(--ov-muted)">The whole round trip, against a real OpenVox Server.</div>
</div>
</div>

<!--
- openvox-ca reads and writes the OpenVox Server cadir as-is ([#399](https://github.com/voxpupuli/openvox-ca/pull/399), since 1.0.0-alpha1): `cadir` points at the existing directory (`/etc/puppetlabs/puppet/ssl/ca` or `/etc/puppetlabs/puppetserver/ca`). There's nothing to import or rebuild. Importing into a separate directory is still an option.
- openvox-ca runs as `puppet`, the same user as OpenVox Server, so both can read the key and inventory; the shipped systemd unit and packages already do.
- Installing the `.deb` on the OpenVox Server host: it leaves itself stopped and disabled when it finds the existing CA or OpenVox Server, and says so (`neither enabled nor started`). If it doesn't, `systemctl disable --now openvox-ca` straight away, so there aren't two CAs writing to one directory before step 2. The `.rpm` never starts on install.
- Step 2: a single OpenVox Server can't share its hostname and port with openvox-ca, so agents need `ca_server` (and `ca_port` if not 8140). Roll that out with OpenVox before the cutover.
- Step 3: the CA can now issue and renew its own serving certificate (`serving_cert`, [#344](https://github.com/voxpupuli/openvox-ca/pull/344)); `openvox-ca generate` still mints one offline if you prefer.
- Rollback changes nothing in the directory: stop openvox-ca, re-enable the CA service, undo `ca_server`. Delayed revocations still pending in `superseded.json` don't carry over.
- Coming back after OpenVox Server has signed: OpenVox Server appends to `inventory.txt` without updating openvox-ca's integrity value, so `openvox-ca rebuild-inventory-hmac` re-seals it ([#312](https://github.com/voxpupuli/openvox-ca/pull/312)). It reports first and needs `--yes-re-bless` to write; check the inventory against a copy kept at hand-back.
- CI: `test/roundtrip` hands one cadir between OpenVox Server's CA and openvox-ca four times; each side issues, revokes and cleans by name certificates the other issued, and `inventory.txt` must only grow, in OpenVox Server's format.

Sources: [Migration guide](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md), including [rollback](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md#rollback); [Operator CLI: `rebuild-inventory-hmac`](https://github.com/voxpupuli/openvox-ca/blob/main/docs/operator-cli.md#rebuild-inventory-hmac-re-asserting-inventory-integrity); [Testing](https://github.com/voxpupuli/openvox-ca/blob/main/docs/development/testing.md).
-->

---

# Deliberate differences

<div class="grid grid-cols-2 gap-5">
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-shuffle-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Random 128-bit serial numbers</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Unpredictable, not a counter, following CA/Browser Forum practice. The old <code>serial</code> file is ignored.</div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-identification-card-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Admin access by CN allow list</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Set in configuration, and now recommended. <code>pp_cli_auth</code> is still supported where wanted.</div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-prohibit-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />No authorisation extensions</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Stripped from CSRs and never signed, whatever the configuration</div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-arrows-clockwise-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Renewal only for its own certificates</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Ones this CA issued and hasn’t revoked</div>
</div>
</div>

<div class="mt-8 pr-16 text-lg flex items-center gap-3" style="color: var(--ov-muted)">
<span class="i-ph-seal-check-duotone text-3xl shrink-0" style="color: var(--ov-orange)"></span>

API checked against a contract recorded from OpenVox Server.

</div>

<!--
- **Serials:** the [CA/Browser Forum Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/requirements/) (§7.1) require non-sequential serial numbers containing at least 64 bits of output from a CSPRNG. They're written for public web PKI, but it's sound practice for any CA: unpredictable serials defeat attacks that rely on guessing the next certificate's contents. openvox-ca uses 128 random bits. The status API sends `serial_number` as a JSON number, as OpenVox Server does ([#404](https://github.com/voxpupuli/openvox-ca/pull/404)); parsers that read JSON numbers as doubles (JavaScript, `jq` before 1.7) round a value that large, and `serial_number_format` offers a hex string instead.
- **Admin access:** the recommended way to grant admin is the CN allow list: `puppet_server` in the config file (or `--puppet-server`), fixed at startup; or, preferably, `puppet_server_file` with one CN per line, which is re-read on `SIGHUP`. Withdrawing a grant is editing a file and reloading.
  - `pp_cli_auth` is still fully supported for those who want it; we just no longer recommend it. Neither OpenVox Server nor openvox-ca will sign it from a CSR (OpenVox Server's `allowed-extension?` excludes it even with `allow-authorization-extensions`), so mint it offline with `openvox-ca generate --pp-cli-auth`. Withdrawing it means revoking every live serial for that subject and restarting.
  - `--no-pp-cli-auth` turns that path off entirely.
- **Authorisation extensions:** OpenVox Server refuses a CSR carrying `ppAuthCertExt` extensions (`1.3.6.1.4.1.34380.1.3.*`, e.g. `pp_authorization`, `pp_auth_role`) unless `allow-authorization-extensions` is on, and then signs them. openvox-ca always strips them and signs the rest, with a `WARN`. It also drops extensions outside Puppet's OID arcs (which OpenVox still uses), where OpenVox Server refuses the CSR.
- **Renewal:** re-reads the CRL from storage, so revoking can't be outrun by renewing on a replica that hasn't synced yet.
- None of these changes a stock deployment; they bite only where something had been relaxed.
- The API contract suite ([#415](https://github.com/voxpupuli/openvox-ca/pull/415)) replays 55 fixtures recorded from OpenVox Server; each remaining difference carries an exception with its reason. Recent parity fixes: duplicate CSRs refused as OpenVox Server does ([#462](https://github.com/voxpupuli/openvox-ca/pull/462)), renewal recreating the original certificate ([#471](https://github.com/voxpupuli/openvox-ca/pull/471)), 404 for revoking an unknown subject ([#372](https://github.com/voxpupuli/openvox-ca/pull/372)), 409 for signing with no CSR ([#486](https://github.com/voxpupuli/openvox-ca/pull/486)).
- `test:puppet` (`test/compose-puppet.yml`) runs OpenVox Server with its CA disabled, an OpenVox agent and OpenVoxDB, and checks catalog compilation, OpenVoxDB reporting, exported resources and CRL revocation through openvox-ca with genuine TLS.

Sources: [Migration guide: differences to be aware of](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md#differences-to-be-aware-of), [authorisation parity](https://github.com/voxpupuli/openvox-ca/blob/main/docs/migrating-from-puppet-server.md#authorisation-parity); [Configuration](https://github.com/voxpupuli/openvox-ca/blob/main/docs/configuration.md); [Testing](https://github.com/voxpupuli/openvox-ca/blob/main/docs/development/testing.md).
-->

---
layout: section
---

# Features at scale

---

# Scale out

```mermaid {scale: 0.9}
flowchart LR
  agents["agents"] --> lb["load balancer<br/>TLS passthrough"]
  lb --> r1["openvox-ca"]:::accent
  lb --> r2["openvox-ca"]:::accent
  lb --> r3["openvox-ca"]:::accent
  r1 --> db[("PostgreSQL, MySQL,<br/>etcd or Redis/Valkey")]
  r2 --> db
  r3 --> db
  classDef accent fill:#eb8521,stroke:#1d1d1b,stroke-width:2px,font-weight:bold
```

- Any replica can sign, revoke and refresh the CRL; distributed locks keep them in step
- Revocations reach every replica within a minute, through the CRL (and OCSP, if enabled)
- `openvox-ca-ctl migrate` moves a CA between backends
- Sizes itself to its cgroup's CPU and memory limits

<!--
- Single-node backends: `filesystem` (the default) and `sqlite`. Shared, multi-replica backends: `postgres`, `mysql` (incl. MariaDB), `etcd`, `redis` (incl. Valkey, direct or Sentinel). All pure Go, so the static and FIPS builds work with every one.
- Coordination is automatic, per backend: PostgreSQL advisory locks, MySQL `GET_LOCK`, etcd lease-backed mutexes, Redis locks. A crashed replica's locks are released when its session or lease ends.
- The CRL agents download is served straight from storage. What lags is each replica's own revocation verdicts (client certificates it accepts, OCSP answers): reloaded every `crl_sync_interval_sec` (60 s). The OCSP serial index reloads every `ocsp_index_sync_interval_sec` (5 min).
- The load balancer must pass TLS through: the CA does its own mTLS.
- **OCSP:** a built-in RFC 6960 responder (`POST /ocsp`, `GET /ocsp/{request}`) for verifiers that prefer it to CRLs; OpenVox agents use the CRL. Issued certificates advertise it only when `ocsp_url` is set. Responses are cached, with nonce support. Since 1.0.0-beta1 the responder is off unless `enable_ocsp` is set, and rate-limited per client (`ocsp_rate_limit`, 300 requests per IP per minute by default) ([#593](https://github.com/voxpupuli/openvox-ca/pull/593)). Mention it, but don't push it: the web PKI is moving away from OCSP towards CRLs, so it's there for those who need it. See [HTTP API: OCSP](https://github.com/voxpupuli/openvox-ca/blob/main/docs/api.md#ocsp).
- `migrate` copies the CA cert and key, CRL, inventory and every issued certificate; it isn't transactional, so back up first. It refuses a source whose inventory integrity check fails, unless `--allow-unverified-source` ([#522](https://github.com/voxpupuli/openvox-ca/pull/522)).
- **Sizing to the cgroup** (containers and systemd alike): the signing-concurrency default follows the CPU limit via Go's `GOMAXPROCS`; set it explicitly with OpenBao.
- The launcher splits the cgroup memory limit into a `GOMEMLIMIT` per process, so the three processes don't each claim the whole budget.

Sources: [Configuration: bounding CA-key signing](https://github.com/voxpupuli/openvox-ca/blob/main/docs/configuration.md#bounding-ca-key-signing), [memory budget](https://github.com/voxpupuli/openvox-ca/blob/main/docs/configuration.md#memory-budget); [Storage backends](https://github.com/voxpupuli/openvox-ca/blob/main/docs/storage-backends.md); [Storage internals: cross-node coordination](https://github.com/voxpupuli/openvox-ca/blob/main/docs/development/storage-internals.md); [Configuration: revocation across replicas](https://github.com/voxpupuli/openvox-ca/blob/main/docs/configuration.md#revocation-across-replicas).
-->

---

# Keep the key out of the CA

<div class="grid grid-cols-2 gap-10 items-center mt-4">
<div>

```mermaid {scale: 0.8}
flowchart LR
  ca["openvox-ca<br/>no CA key"] -- "digest" --> bao["OpenBao Transit<br/>CA key"]:::accent
  bao -. "signature" .-> ca
  ca --> store[("storage<br/>certs, CRL, inventory")]
  classDef accent fill:#eb8521,stroke:#1d1d1b,stroke-width:2px,font-weight:bold
```

</div>
<div>

- Never in any openvox-ca process, on any host
- AppRole, token or Kubernetes ServiceAccount
- Works with every storage backend
- [OpenBao](https://openbao.org/); Vault should work too

<div class="mt-4 px-4 py-2 rounded-lg text-base flex items-center gap-3" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<span class="i-ph-warning-duotone text-2xl shrink-0" style="color: var(--ov-orange)"></span>
<span>OpenBao’s availability becomes the CA’s</span>
</div>
</div>
</div>

<!--
- Set `ca_key_provider: openbao` and `openbao.key_name` alongside the existing `storage_backend`; the CA certificate, CSRs, CRL and inventory still live in storage.
- Kubernetes auth is native: no Vault Agent sidecar.
- It uses the same key-custody interface as the isolated signer; PKCS#11/HSM support is planned through it too.
- What it costs:
  - OpenBao must be reachable at startup, or the CA exits rather than start unable to sign.
  - While it's unreachable, signing fails; the CA re-authenticates every ~5 s and recovers without a restart.
  - Every signature is a network round trip. Set `ca_signing_concurrency` to what the Transit key can sustain (and remember it's per replica); `/ocsp` is unauthenticated and signs on a cache miss.
- OpenBao describes itself as a community-driven fork of Vault "managed by the Linux Foundation's OpenSSF", where it's a Sandbox project. OpenBao states it "intends to remain API compatible with HashiCorp Vault" ([API libraries](https://openbao.org/docs/api/libraries/)). openvox-ca is built and tested against OpenBao and intends to work with Vault through the same Transit API and auth methods, but Vault isn't in its test matrix.

Sources: [OpenBao Transit-engine CA key](https://github.com/voxpupuli/openvox-ca/blob/main/docs/openbao-transit.md), including [performance and outage behaviour](https://github.com/voxpupuli/openvox-ca/blob/main/docs/openbao-transit.md#performance-and-outage-behaviour); [CA key security](https://github.com/voxpupuli/openvox-ca/blob/main/docs/ca-key-security.md).
-->

---

# At home in Kubernetes

<div class="grid grid-cols-2 gap-10">
<div>

### <span class="i-ph-steering-wheel-duotone inline-block align-middle mr-1" style="color: var(--ov-orange)"></span> Helm chart

- Signed OCI artefact, versioned with the server
- Ingress and Gateway routes, TLS passthrough
- Opt-in `ServiceMonitor` and network policies

### <span class="i-ph-certificate-duotone inline-block align-middle mr-1" style="color: var(--ov-orange)"></span> Managed certificates <span class="text-base font-400" style="color: var(--ov-muted)">(new in 1.0)</span>

- Certificates for OpenVox Server, OpenVoxDB and OpenVox View, straight into Secrets

</div>
<div>

### <span class="i-ph-export-duotone inline-block align-middle mr-1" style="color: var(--ov-orange)"></span> Export to Secrets and ConfigMaps

<div style="--slidev-code-font-size: 18px; --slidev-code-line-height: 28px">

```yaml
kubernetes_export:
  targets:
    - kind: Secret
      metadata:
        name: openvox-ca-trust
        namespace: openvox
      cert: true
      crl: true
```

</div>

</div>
</div>

<!--
- An Ingress or Gateway can verify client certificates against openvox-ca, and picks up every CRL change automatically.
- **Why export:** publish the CA certificate and CRL where cluster workloads consume trust. An Ingress or Gateway validating client certificates (mTLS at the edge) can reference the Secret directly; the default data keys `ca.crt` and `ca.crl` are what ingress-nginx's client-certificate auth expects. Every revocation re-applies the Secret, so the edge enforces it without anyone copying files.
- **Managed certificates** ([#336](https://github.com/voxpupuli/openvox-ca/pull/336) and [#322](https://github.com/voxpupuli/openvox-ca/pull/322), since 1.0.0-alpha1; [#344](https://github.com/voxpupuli/openvox-ca/pull/344) uses the same mechanism for the CA's own serving certificate): declare `managed_certs` entries (certname, extra names, TTL, `renew_before`) and the CA issues and renews each into a Secret in the component's namespace with `tls.crt`, `tls.key` and `ca.crt`. The Secret is the only copy of the private key. Goal: bring up OpenVox Server, OpenVoxDB and OpenVox View in Kubernetes without hand-issuing, converting and renewing certificates. It isn't a general-purpose cluster CA.
- Chart: `helm install openvox-ca oci://ghcr.io/voxpupuli/openvox-ca-charts/openvox-ca`. Signed and attested like the images (verify with `cosign`). Dual-stack Services. Server settings pass straight through to the config file, so every option is reachable.
- Default is the filesystem backend on a PVC, kept on `helm uninstall`; for replicas, switch to a shared backend and turn persistence off. The chart refuses more than one replica on `filesystem` or `sqlite` ([#519](https://github.com/voxpupuli/openvox-ca/pull/519)).
- Kubernetes export publishes the CA certificate and/or CRL into any number of Secrets or ConfigMaps, via in-cluster server-side apply. Other workloads mount them as a trust bundle or for CRL checks, with no HTTP fetches or shared volumes.
  - Names, namespaces, data keys, labels, annotations and Secret `type` are configurable; `cert_scope`/`crl_scope` choose how much of the chain to publish.
  - Reconciled at startup and whenever the CRL changes (revoke, reissue, refresh, cleanup). Safe from every replica, thanks to server-side apply.
  - In-cluster ServiceAccount only; PEM only; objects aren't deleted when a target is removed.
- Outside Kubernetes, `file_export` (new in 1.0.0-beta1, [#589](https://github.com/voxpupuli/openvox-ca/pull/589)) keeps the CA certificate and CRL current on disk, for example for a host's `localcacert` and `hostcrl` when the CA state lives in a database. See [File export](https://github.com/voxpupuli/openvox-ca/blob/main/docs/file-export.md).

Sources: [Deploying with Helm](https://github.com/voxpupuli/openvox-ca/blob/main/docs/helm-chart.md); [Kubernetes export](https://github.com/voxpupuli/openvox-ca/blob/main/docs/kubernetes-export.md).
-->

---

# Know before it breaks

<!-- REFRESH-BEFORE-TALK: Number of alerts in the mixin (“29 ready-made alerts”). As of 2026-12-01: 40 at v1.0.0-beta1 (and on main). Recompute: `gh api 'repos/voxpupuli/openvox-ca/contents/mixin/alerts.libsonnet?ref=TAG' --jq .content | base64 -d | grep -oE "alert: '[A-Za-z]+'" | sort -u | wc -l` with TAG set to the release the deck describes. Update the Alerting mixin card. -->

<div class="grid grid-cols-3 gap-5 mb-6">
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-chart-line-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Metrics</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">Prometheus: CA, CRL and leaf expiry, signing load</div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-bell-ringing-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Alerting mixin</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">40 ready-made alerts, in Jsonnet</div>
</div>
<div class="rounded-xl p-5" style="background: var(--ov-code-bg); border-left: 6px solid var(--ov-orange)">
<div class="flex items-center gap-3 text-xl font-700"><div class="i-ph-heartbeat-duotone text-3xl shrink-0" style="color: var(--ov-orange)" />Health probes</div>
<div class="mt-2 text-base" style="color: var(--ov-muted)">For Kubernetes; <code>systemd</code> readiness, status line and watchdog on VMs</div>
</div>
</div>

<div class="mt-2 text-sm font-700 tracking-widest uppercase" style="color: var(--ov-muted)">Days until the CA certificate expires</div>

<div style="--slidev-code-font-size: 20px; --slidev-code-line-height: 30px">

```text
(openvoxca_ca_certificate_not_after_timestamp_seconds - time()) / 86400
```

</div>

<!--
40 alerts in 1.0.0-beta1, up from 29 in 1.0.0-alpha1, after [#589](https://github.com/voxpupuli/openvox-ca/pull/589), [#593](https://github.com/voxpupuli/openvox-ca/pull/593) and later PRs. See the REFRESH-BEFORE-TALK comment on this slide.

- Enable with `metrics_listen` (e.g. `127.0.0.1:9140`). Plain HTTP on a separate listener, served by the frontend process. Leaf metrics carry hostnames as labels, so keep it on loopback or a management network.
- Series to call out: `openvoxca_ca_certificate_not_after_timestamp_seconds`, `openvoxca_crl_next_update_timestamp_seconds`, `openvoxca_leaf_certificate_not_after_timestamp_seconds`, `openvoxca_ca_signing_in_flight` / `_shed_total`, `openvoxca_crl_cached_number` (a replica's CRL behind the stored one).
- Metrics are `openvoxca_*` and alerts `OpenVoxCA*` since the rename to OpenVox CA ([#507](https://github.com/voxpupuli/openvox-ca/pull/507), since 1.0.0-alpha1; environment variables are now `OPENVOX_CA_*` and paths `/etc/openvox-ca`, `/var/lib/openvox-ca`). The `/puppet-ca/v1` API path doesn't change.
- A failed gather no longer drops the storage-derived series: the expiry metrics hold their last good values for up to an hour, so expiry alerts keep their `for` clocks running on a CA under load. The leaf expiry gather now reads the certificate index on SQL, etcd and Redis rather than parsing every certificate ([#553](https://github.com/voxpupuli/openvox-ca/pull/553)).
- The mixin's alerts cover exporter health, CA/CRL/leaf expiry, pending requests, CRL update and sync failures, OCSP index sync, delayed revocations, the upstream CRL chain, client trust domains, and Kubernetes export failures. Thresholds are configurable.
- `/healthz/live`, `/healthz/ready`, `/healthz/startup`. Under systemd: `Type=notify`, a live status line (listener, CA expiry, CRL freshness) and watchdog keep-alives.

- Another useful query, non-revoked leaf certificates expiring within 7 days: `openvoxca_leaf_certificate_not_after_timestamp_seconds{state!="revoked"} - time() < 7 * 86400`

Sources: [Metrics & monitoring](https://github.com/voxpupuli/openvox-ca/blob/main/docs/metrics.md); [alerting mixin](https://github.com/voxpupuli/openvox-ca/blob/main/mixin/); [Running under systemd](https://github.com/voxpupuli/openvox-ca/blob/main/docs/systemd.md).
-->
