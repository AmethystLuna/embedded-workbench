# DSH Compatibility Evidence — Embedded Workbench

Evidence for the DSH STORE fixed-Commit contract (author-remediation notice
[AI-Scarlett/DSH-Store#251](https://github.com/AI-Scarlett/DSH-Store/issues/251)):
per-release install / start / uninstall verification of this plugin's native
dsh bundle against the DSH releases listed in `dsh.compatibility.dshReleases`.

## Environment

| Item | Value |
|---|---|
| Host | Windows 11 (x64), build 19045 |
| Node.js | v24.17.0 (earlier rounds) · v24.22.3 (rounds of 2026-12-02) · v24.23.0 (rounds of 0.4.0-alpha.1 and 0.4.0-rc.1) |
| npm | 11.13.0 (earlier rounds) · 11.19.1 (rounds of 2026-12-02) · 11.21.3 (rounds of 0.4.0-alpha.1 and 0.4.0-rc.1) |
| pnpm | 11.21.0 |
| Test date | 2026-09-25 (headless rounds) · 2026-09-29 (live-field round) · 2026-10-05 (headless round for 0.2.1-alpha.1) · 2026-10-09 (headless round for 0.9.2 on 0.2.1-alpha.2) · 2026-10-18 (headless gate round for 0.9.3 on 0.2.1-rc.1 and 0.2.1-rc.2) · 2026-10-24 (headless gate round for 0.9.5 on 0.2.1-rc.3) · 2026-10-27 (headless gate round for 0.9.6 on 0.2.1-rc.4) · 2026-10-31 (headless gate round for 0.9.7 on 0.2.1-rc.5 and 0.2.2-alpha.2) · 2026-11-05 (headless gate round for 0.9.8 on 0.2.2-rc.1 and 0.2.2-alpha.3) · 2026-11-14 (headless gate round for 0.9.9 on 0.2.2-rc.3) · 2026-11-19 (headless round for 0.9.9 on 0.2.2-rc.5) · 2026-12-02 (headless + Web round for 0.9.11 on 0.2.3-alpha.2 and 0.2.3-alpha.3) · 2026-12-14 (headless round for 0.9.13 on 0.3.0-rc.1) · 2026-12-20 (headless round for 0.9.14 on 0.3.0-rc.4) · 2026-12-24 (headless round for 0.9.15 on 0.4.0-alpha.1) · 2026-12-28 (headless round for 0.9.16 on 0.4.0-rc.1) |
| Package under test | `dsh-embedded-workbench` 0.9.16 (bundle patch `cordis.patch.yml`, entry id `embedded-workbench`) |

## Method (one disposable profile per version)

Each DSH release was run from its own runtime (global CLI for
0.1.0-rc.7 … 0.1.2-alpha.3; temporary npm install under an isolated prefix for
0.1.2-alpha.4 through 0.2.0-rc.2) against a fresh `DSH_HOME`, so no state
leaked between versions. 0.1.3-alpha.1 predates its npm publish, so it ran from
a local pnpm workspace build of git tag `dsh-v0.1.3-alpha.1`; every later row was
installed from its published npm release. The `fs-ext` native dependency
introduced in 0.1.3 (cross-process session write lease) is a POSIX `flock` shim
that the Windows lease path never calls — it takes a kernel semaphore instead —
so the two 0.1.3 rows ran with `fs-ext` substituted by a no-op stub on this
MSVC-less host (`npm install --ignore-scripts`). 0.1.5-alpha.1 replaced `fs-ext`
with the lazily loaded prebuilt `@deepseek-ai/node-addon-system/flock`, so that
row installed exactly as published.

The 2026-10-09 round (`0.9.2`) installed the published `0.2.1-alpha.2` into a temporary npm
prefix under one task scratch root, gave it a fresh `DSH_HOME` under that same root, and
added both this package and its sibling `dsh-logicprobe` 1.0.0 to one disposable `headless`
profile. `DSH_HOME` is set explicitly for every command and never inherited: this host's own
`DSH_HOME` points at the real user home, which the round must not touch. Both packages were
removed from the profile afterwards and the row was confirmed gone.

The 2026-10-18 round (`0.9.3`) repeated that isolated shape for `0.2.1-rc.2` and `0.2.1-rc.1`:
one `npm install --prefix <scratch>/<version> @deepseek-ai/dsh@<version>` tree per release, one
fresh `DSH_HOME` per release under the same scratch root, and the plugin added from this
checkout with `file:`. It also measured the gate, which the 2026-10-09 round could not: a local
HTTP endpoint speaking the Messages SSE protocol stood in for the provider, because the round ran
without a real provider key. One run opened a session and ran its first model step. A second run
adopted that session with `--session-id` and ran the next turn. The persisted v4 log was
decompressed with `zstd` and read as events, and the mock endpoint logged every request body, so
the gate was counted in both the durable history and the bytes the model received. The reply text
is fixed; the round measures the injection path, not model behaviour.

```bash
# 1) install: fresh profile, plugin added as a file: dependency
dsh plugin --profile headless add "file:<this-repo>"      # pnpm add succeeds

# 2) mount check: composed tree contains the plugin row, enabled
dsh --profile headless --dump-config                       # id: embedded-workbench / enabled: true

# 3) start: headless boot with a deliberately invalid API key.
#    Expected: tree mounts and the app reaches the model-provider stage,
#    failing only with AUTH for the fake key; no plugin load errors.
DEEPSEEK_API_KEY=fake-key-for-boot-test dsh --profile headless "reply OK"

# 4) uninstall: plugin removed, row gone from the composed tree
dsh plugin --profile headless remove dsh-embedded-workbench
dsh --profile headless --dump-config                       # no embedded-workbench row
```

The headless `AUTH` rejection proves the profile booted with the plugin applied
(any bundle apply error would surface before the provider call). End-to-end
model calls were not exercised (no real provider key used).

The live-field round (2026-09-29) used a different procedure, because the
capability it measures lives in the Web client rather than the headless path:
each release was installed with `npm install --prefix <dir>
@deepseek-ai/dsh@<version>`, given a fresh `DSH_HOME`, and booted as
`dsh --from-default-profile web --profile compat` followed by
`dsh --profile compat --port 0 --no-open` on an OS-assigned port (`--port 0`),
never a fixed one. Both plugins were added with `dsh plugin --profile compat add
"file:<this-repo>"`. Evidence was read from three surfaces rather than a
headless boot: the injected `window.__DSH_BOOT__` client graph (are this
package's client bundles supplied?), `POST /api/pluginManager/listPlugins`
(fiber phase of each plugin row), and `POST /api/settings/describe` (is the
namespace served, and does its schema hold exactly one `enabled` boolean?).
Uninstall was re-run for every release in this round, through the same profile:
row present → `dsh plugin --profile compat remove <package>` → row gone from
`--dump-config` → re-add → row restored.

One measurement caveat belongs here: on the newest releases the namespace schema
must be read through the root node, `refs[schema.uid]` — the root's `.dict` maps
`enabled` to a ref id and `schema.dict` itself is undefined — and those ref ids are
regenerated on every call, so a naive `schema.dict` read reports an empty schema.

Every row re-run in this round also asserts that the install and the boot were
**not** refused by the plugin-compatibility preflight that DSH 0.1.7-rc.1
introduced (see Notes): `dsh plugin add` must not report the named package as
incompatible, `--dump-config` must not contain a `disabling profile plugin`
line, and the boot must not contain `incompatible` or `skipping profile bundle`.
The preflight only exists on 0.1.7-rc.1 and later, so the 0.1.7-rc.1,
0.1.7-rc.2 and 0.2.0-rc.2 rows are the ones that actually exercise it; on the
older rows the same assertions only confirm the refusal wording is absent. The
pre-install check is evaluated from this package's `peerDependencies`, never
from `dsh.compatibility.dshReleases`.

Since 0.8.13 each row is further inspected at the session-log level with a
format-agnostic scanner (`seam-scan.mjs`) that decompresses every zstd frame and
asserts two seams at once: the injected gate landed as a `user/message` carrying
this producer's message source, and an `embedded-workbench` entry reached the
session skill catalog. The gate payload was later trimmed to the Plan Verification
Gate plus the context-budget rule, with the 1% Rule and the Red Flags table moved
into the skill body — this scan does not depend on the wording, only on the message
source. All six runtimes re-verified in this round (0.1.5-rc.3,
0.1.6-alpha.2, 0.1.7-alpha.1, 0.1.7-alpha.2, 0.1.7-rc.1, 0.1.7-rc.2 × both
plugins) passed 12/12, recording session format v3 on 0.1.5-rc.3 and
0.1.6-alpha.2 and v4 on the four 0.1.7 releases.

0.9.0 carried no DSH-facing change, so the matrix was **not** re-run. Its bundle
differs from 0.8.13 (tag `v0.8.13`) only in non-executable text: the injected
gate string, the JSDoc around it, and the inspect-provider description. Strip the
`DEFAULT_GATE_CONTENT` block and every comment line from both revisions and the
remaining 129-line body differs in exactly one line — that description string;
`lib/index.js` follows it verbatim, so no branch, guard, event name, or registry
call changed. `lib/types/index.d.ts` additionally picks up the declaration shape
emitted by the newer devDependency `@deepseek-ai/schemastery`, which is
type-only. Every historical row above therefore stands for 0.9.0 as well, and on
a host that cannot carry a live field it still describes what 0.9.1 does there,
because the guarded `Config` falls back to exactly the ordinary boolean those
rows were measured against. What 0.9.1 adds is the browser half, and its switch
needs a settings service that projects live fields (dsh ≥ 0.1.7-alpha.1), so the
historical rows say nothing about the switch — see the degradation note in Notes
and the re-measured table above. If a store review requires fresh per-version
evidence rather than an equivalence argument, the four-step procedure above
applies unchanged to 0.9.0.

The release-time mount check was re-run on 0.9.0 against a fresh isolated
`DSH_HOME`: `dsh plugin --profile scratch add "file:<repo>"` succeeded, and
`--dump-config` reports `id: embedded-workbench` with `enabled: true`, with no
`disabling profile plugin`, `incompatible`, or `skipping profile bundle` line.

For the 0.1.3-alpha.2 row the boot was additionally inspected at the session-log
level: the persisted v2 log (`session.v2.jsonl.zstd`) records the injected gate
as a `user/message` event with `data.source = {"kind":"plugin",
"plugin":"embedded-workbench"}`. That proves the `agent/pre-step` hook ran and
its `Session` snapshot read resolved on the new release. The 0.1.5-alpha.1 row
repeated that inspection against the v3 log (`session.v3.jsonl.zstd`, a
multi-frame zstd stream): the gate is recorded the same way and the rendered
prompt now lives in a `system/message` surface node. The 0.1.5-alpha.2, 0.1.5-rc.1, 0.1.5-rc.2, 0.1.6-alpha.1 and 0.1.6-alpha.2 rows repeated the same v3 inspection with the same result. The 0.1.7-alpha.1 row inspected the v4 log (`session.v4.jsonl.zstd`): the gate is recorded as a `user/message` whose source is now the producer-owned `{"kind":"plugin:embedded-workbench"}` (see Notes), and the rendered prompt still arrives as a `system/message` surface node. The 0.1.5-rc.3, 0.1.6-alpha.2 and 0.1.7-alpha.1 regression rows and the 0.1.7-alpha.2, 0.1.7-rc.1 and 0.1.7-rc.2 new rows repeated that inspection with a format-agnostic scanner that matches the gate source and the skill-catalog entry on both the v3 and v4 log shapes.

## Results

The groups are kept apart on purpose and ordered newest first. Each group names the package
version and the dsh releases that round measured. A carried-over row is still declared
compatible. It was produced by an earlier round's procedure, though, and was not re-run against
this build, so presenting it as newly verified would overstate the evidence.

### Measured on `0.4.0-rc.1` (`0.9.16` on 2026-12-28)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.4.0-rc.1 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |

0.4.0-rc.1 was installed into its own npm prefix under one task scratch root, with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was packed with `npm pack` and installed as a `file:` tarball into a disposable profile created from the headless template; the sibling tarballs for `dsh-logicprobe` and `dsh-model-everything` used the same profile.

The composed tree carried the `embedded-workbench` row with no refusal, and the installed copy shipped its `skills/`, `locale/`, `lib/` and `cordis.patch.yml`. The headless boot with a fake key reached provider authentication and stopped there with no plugin load error.

Offline suites ran against the installed `lib/` with the host dependencies resolved from the rc.1 prefix: the gate-injection suite passed 16/16 checks, and the client-half suite passed, including the module id, the slot registration and the settings write. The repository's offline checks and markdownlint also passed.

The measured checkout prints `0.9.16`; relative to the prior release it changes the compatibility declaration and peer ranges, moves the development toolchain to `0.4.0-rc.1`, and updates the `MessageSourceMap` module augmentation to `@deepseek-ai/dsh-llm/types`. Runtime `lib/` is unchanged; the emitted declaration changed.

**What it does not establish**: the Web page (no browser round on 0.4.0-rc.1), the committed session-log shape of the gate (the suite drives the pre-step listener, not a session), and a live model session (the boot stops at AUTH).

### Measured on `0.4.0-alpha.1` (`0.9.15` on 2026-12-24)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.4.0-alpha.1 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |

0.4.0-alpha.1 was installed into its own npm prefix under one task scratch root, with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was packed with `npm pack` and installed as a `file:` tarball into a disposable profile created from the headless template; the sibling tarballs for `dsh-logicprobe` and `dsh-model-everything` used the same profile.

The composed tree carried the `embedded-workbench` row with no refusal, and the installed copy shipped its `skills/`, `locale/`, `lib/` and `cordis.patch.yml`. The headless boot with a fake key reached provider authentication and stopped there with no plugin load error.

Offline suites ran against the installed `lib/` with the host dependencies resolved from the alpha prefix: the gate-injection suite passed 16/16 checks, and the client-half suite passed, including the module id, the slot registration and the settings write.

The measured checkout prints `0.9.15`; relative to the prior release it changes the compatibility declaration and peer ranges, moves the development toolchain to `0.4.0-alpha.1`, and records this round. `lib/` is unchanged.

**What it does not establish**: the Web page (no browser round on 0.4.0-alpha.1), the committed session-log shape of the gate (the suite drives the pre-step listener, not a session), and a live model session (the boot stops at AUTH).

### Measured on `0.3.0-rc.4` (`0.9.14` on 2026-12-20)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.3.0-rc.4 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |

0.3.0-rc.4 was installed into its own npm prefix (663 packages) under one task scratch root,
with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was
packed with `npm pack` and installed as a `file:` tarball into a disposable `headless` profile;
the sibling tarballs for `dsh-logicprobe` and `dsh-model-everything` used the same profile.

The composed tree carried the `embedded-workbench` row with no refusal, and the installed copy
shipped its `skills/`, `locale/`, `lib/` and `cordis.patch.yml`. The headless boot with a fake
key reached provider authentication and stopped there with no plugin load error.

Offline suites ran against the installed `lib/` rather than the checkout: the gate-injection
suite passed 16/16 checks, including the single-entry history guard and the live switch; the
client-half suite passed, including the module id, the slot registration and the settings write;
the volatile-fallback suite passed.

The measured checkout printed `0.9.14`; relative to the prior release it changed only the
version, the compatibility declaration, the 0.3.0-rc.4 development dependency line and this
evidence document. `lib/` is byte-identical.

**What it does not establish**: the Web page (no browser round on 0.3.0-rc.4), the committed
session-log shape of the gate (the suite drives the pre-step listener, not a session), and a live
model session (the boot stops at AUTH).

### Measured on `0.3.0-rc.1` (`0.9.13` on 2026-12-14)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.3.0-rc.1 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |

0.3.0-rc.1 was installed into its own npm prefix (664 packages) under one task scratch root,
with Node.js 24.23.0, npm 11.21.3 and pnpm 11.21.0, and a fresh `DSH_HOME`. This package was
packed with `npm pack` and installed as a `file:` tarball into a disposable `headless` profile;
the sibling tarballs for `dsh-logicprobe` and `dsh-model-everything` used the same profile.

The composed tree carried the `embedded-workbench` row with no refusal, and the installed copy
shipped its `skills/`, `locale/`, `lib/` and `cordis.patch.yml`. The headless boot with a fake
key reached provider authentication and stopped there with no plugin load error.

Two offline suites ran against the installed `lib/` rather than the checkout: the gate-injection
suite passed 16/16 checks, including the single-entry history guard and the live switch; the
client-half suite passed, including the module id, the slot registration and the settings write.

The measured checkout printed `0.9.11`; 0.9.13 changes only the version, the compatibility
declaration and this evidence document, and `lib/` is byte-identical.

**What it does not establish**: the Web page (no browser round on 0.3.0-rc.1), the committed
session-log shape of the gate (the suite drives the pre-step listener, not a session), and a live
model session (the boot stops at AUTH).

### Measured on `0.2.3-alpha.2` and `0.2.3-alpha.3` (`0.9.11` on 2026-12-02)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.3-alpha.2 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |
| 0.2.3-alpha.3 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |

Each release got its own npm prefix and a fresh `DSH_HOME` under one task scratch root, with
Node.js 24.22.3 and pnpm 11.21.0. This package, its sibling `dsh-logicprobe` 1.4.8 and
`dsh-model-everything` 0.7.2 were added to one disposable `headless` profile with `file:` from
their checkouts, and later to a `web` profile for the browser checks. The measured checkout
printed `0.9.10`; 0.9.11 changes only the version, the compatibility declaration and this
evidence document, and `lib/` is byte-identical.

A probe mounted the shipped `lib/` against each release's host packages. It discovered the
bundled skills through `FileSystemSkillProvider`, registered the `embedded-workbench` inspect
provider, and appended the gate to a pre-step decision. The headless boot with a fake key
stopped at provider authentication, with no plugin load error.

The Web round listed the plugin on the Plugins page and opened its bundle page. The page
rendered without a console error or a failed request. The Web-switch interaction itself was
exercised on the sibling `dsh-logicprobe` install in the same profile, not on this package's
switch.

`0.2.3-alpha.1` is absent from `dsh.compatibility.dshReleases` on purpose. Its published npm
package cannot boot: `dsh-app-boot@0.2.3-alpha.1` imports `EntryValidationError` from
`@deepseek-ai/cordis-plugin-loader`, while `@deepseek-ai/dsh@0.2.3-alpha.1` pins the loader at
`~1.1.0`, which does not export it. The failure happens before any plugin loads, so the release
was not measurable and is not claimed.

Gate history remains outside this round's evidence. The probe observed the pre-step decision, not
the committed session log, so the single-entry and second-step columns stay unprobed here.

### Measured on `0.2.2-rc.5` (`0.9.10` on 2026-11-19)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.2-rc.5 | pass | pass | pass | AUTH-only | not probed (headless round) | not probed | pass (row gone) |

`0.2.2-rc.5` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. This
package, its sibling `dsh-logicprobe` 1.4.7 and `dsh-model-everything` 0.7.1 were added to
one disposable `headless` profile with `file:` from their checkouts. The installed manifests
printed `0.9.10`, `1.4.7` and `0.7.1`, and no `plugin add` was refused by the preflight.

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried its `skills/` directories and `locale/` with
`en.json` and `zh.json`. The headless boot with a fake key reached the provider and stopped
there with no plugin load error:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: https://api.deepseek.com/models answered HTTP 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

This round is **headless**. The gate seam was not re-probed, and neither was the second step,
`rows active`, `__DSH_BOOT__`, the settings namespace or the live Web switch. All three
packages were removed from the profile afterwards, and the composed tree contained none of
their rows.

### Measured on `0.2.2-rc.3` (`0.9.9` on 2026-11-14)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.2-rc.3 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

`0.2.2-rc.3` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. Both
this package and its sibling `dsh-logicprobe` 1.4.6 were added to one disposable `headless`
profile with `file:` from their checkouts, after the version bump. The installed manifests
printed `0.9.9` and `1.4.6`, and neither `plugin add` was refused by the preflight.

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried its `skills/` directories and `locale/` with
`en.json` and `zh.json`. The headless boot with a fake key reached the provider and stopped
there with no plugin load error. Its output is the same two lines as the previous rounds:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

For the gate, a local Messages-compatible endpoint logged every request body and streamed a
fixed reply. The first headless run opened the session and its first step; the second adopted
the same session with `--session-id` and ran the next turn. The release still issues a separate
session-title request, so the log holds three requests. The decompressed v4 log held exactly one
`user/message` whose `source.kind` is `plugin:embedded-workbench`, and the gate text appeared
once. Both model-bearing steps carry that one message in their history; no second copy was
injected. Both runs exited 0.

`pnpm` printed its advisory `[WARN] Issues with peer dependencies found` on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Two caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. And the gate ran against a stand-in
endpoint, not a model.

The previous `^0.2.2-rc.1` branch already admits this release under `includePrerelease: true`,
so the added `|| ^0.2.2-rc.3` branch records the release this round ran. The tree ships
`cordis` 4.1.0 and `schemastery` 3.19.0, the same pair as `0.2.2-rc.1`; the install passed with
only pnpm's advisory, so the tree did not refuse the declared peer.

### Measured on `0.2.2-rc.1` and `0.2.2-alpha.3` (`0.9.8` on 2026-11-05)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.2-rc.1 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |
| 0.2.2-alpha.3 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

Each release got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. Both
this package and its sibling `dsh-logicprobe` 1.4.5 were added to one disposable `headless`
profile with `file:` from their checkouts, after the version bump. The installed manifests
printed `0.9.8` and `1.4.5`, and neither `plugin add` was refused by the preflight.

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried its `skills/` directories and `locale/` with
`en.json` and `zh.json`. The headless boot with a fake key reached the provider and stopped
there with no plugin load error. Its output is the same two lines as the previous rounds:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

For the gate, a local Messages-compatible endpoint logged every request body and streamed a
fixed reply. The first headless run opened the session and its first step; the second adopted
the same session with `--session-id` and ran the next turn. Both releases still issue a separate
session-title request, so the log holds three requests. The decompressed v4 log held exactly one
`user/message` whose `source.kind` is `plugin:embedded-workbench`, and the gate text appeared
once. Both model-bearing steps carry that one message in their history; no second copy was
injected. Both runs exited 0.

`pnpm` printed its advisory `[WARN] Issues with peer dependencies found` on both adds. Every
`add` and `remove` exited 0, and after removal `--dump-config` contained neither row.

Two caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. And the gate ran against a stand-in
endpoint, not a model.

The previous `^0.2.1-alpha.2` branch already admits both releases under `includePrerelease:
true`, so the added `|| ^0.2.2-rc.1 || ^0.2.2-alpha.3` branches record the releases this round
ran. The rc.1 tree ships `schemastery` 3.19.0 and the alpha.3 tree ships 3.18.6-alpha.2; the
installs passed with only pnpm's advisory, so neither tree refused the declared peer.

### Measured on `0.2.1-rc.5` (`0.9.7` on 2026-10-31)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.1-rc.5 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

`0.2.1-rc.5` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. Both
this package and its sibling `dsh-logicprobe` 1.4.4 were added to that one disposable
`headless` profile with `file:` from their checkouts, after the version bump. The installed
manifests printed `0.9.7` and `1.4.4`.

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried its `skills/` directories and `locale/` with
`en.json` and `zh.json`. The headless boot with a fake key reached the provider and stopped
there with no plugin load error. The output is the same two lines as `0.2.1-rc.4`:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

For the gate, a local Messages-compatible endpoint logged every request body and streamed a
fixed reply. The first headless run opened the session and its first step; the second adopted
the same session with `--session-id` and ran the next turn. The separate session-title request
is still present, so the log holds three requests. The decompressed v4 log held exactly one
`user/message` whose `source.kind` is `plugin:embedded-workbench`, and the gate text appeared
once. Both model-bearing steps carry that one message in their history; no second copy was
injected. Both runs exited 0.

`pnpm` printed its advisory `[WARN] Issues with peer dependencies found` on both adds. Every
`add` and `remove` exited 0. After `dsh plugin --profile headless remove` for both packages,
`--dump-config` contained neither row.

Two caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. And the gate ran against a stand-in
endpoint, not a model.

Under semver the previous `^0.2.1-alpha.2` branch already admits `0.2.1-rc.5`, so the added
`|| ^0.2.1-rc.5` branch records the release this round ran. It is a declaration, not a gate
the host imposes.

### Measured on `0.2.2-alpha.2` (`0.9.7` on 2026-10-31)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.2-alpha.2 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

`0.2.2-alpha.2` is the alpha-channel build and ran the same procedure in its own npm prefix and
a fresh `DSH_HOME`. Both plugins were added to one disposable `headless` profile with `file:`;
the installed manifests printed `0.9.7` and `1.4.4`, and neither `plugin add` was refused by
the preflight.

The composed tree carried the row enabled:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package carried its `skills/` directories and both `locale/` files. The boot with
a fake key reached the provider with no plugin load error, and its output is the same two lines
as above.

For the gate, the same stand-in endpoint logged three requests (first step, session title,
second step). The decompressed v4 log held exactly one `user/message` whose `source.kind` is
`plugin:embedded-workbench`, and the gate text appeared once. The second step carried it from
history and injected no second copy. Both runs exited 0.

`pnpm` printed its advisory peer warning on both adds, every `add` and `remove` exited 0, and
after removal `--dump-config` contained neither row.

The same two caveats apply: this is a **headless** round, so the Web half was not probed, and
the gate ran against a stand-in endpoint.

The previous `^0.2.1-alpha.2` branch admits `0.2.2-alpha.2` under `includePrerelease: true`,
so the added `|| ^0.2.2-alpha.2` branch records the release this round ran rather than a
boundary the host enforces.

### Measured on `0.2.1-rc.4` (`0.9.6` on 2026-10-27)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.1-rc.4 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

`0.2.1-rc.4` got its own npm prefix and a fresh `DSH_HOME` under one task scratch root. Both
this package and its sibling `dsh-logicprobe` 1.4.3 were added to that one disposable
`headless` profile with `file:` from their checkouts, after the version bump. The installed
manifests printed `0.9.6` and `1.4.3`, so the measured artifact is the one this document
declares.

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried its `skills/` directories and `locale/` with
`en.json` and `zh.json`. The headless boot with a fake key reached the provider and stopped
there with no plugin load error. The boot output is the same two lines as `0.2.1-rc.3`:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

For the gate, a local Messages-compatible endpoint logged every request body and streamed a
fixed reply. The first headless run opened the session and its first step; the second adopted
the same session with `--session-id` and ran the next turn. This release also issues a separate
session-title request, so the log holds three requests: the first step, the title, and the
second step. The decompressed v4 log held exactly one `user/message` whose `source.kind` is
`plugin:embedded-workbench`, and the gate text appeared once. Both model-bearing steps carry
that one message in their history; no second copy was injected. Both runs exited 0.

`pnpm` printed its advisory `[WARN] Issues with peer dependencies found` on both adds. Every
`add` and `remove` exited 0. After `dsh plugin --profile headless remove` for both packages,
`--dump-config` contained neither row.

Two caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. And the gate ran against a stand-in
endpoint, not a model.

Under semver the previous `^0.2.1-alpha.2` branch already admits `0.2.1-rc.4`, so the added
`|| ^0.2.1-rc.4` branch records the release this round ran. It is a declaration, not a gate
the host imposes.

### Measured on `0.2.1-rc.3` (`0.9.5` on 2026-10-24)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.1-rc.3 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

`0.2.1-rc.3` was installed from its own npm tree under one task scratch root and given a fresh
`DSH_HOME`. Both this package and its sibling `dsh-logicprobe` 1.4.2 were added to that one
disposable `headless` profile with `file:` from their checkouts. The round ran after the
version bump, and the installed manifests printed `0.9.5` and `1.4.2`, so the measured
artifact is the one this document declares.

```bash
npm install --prefix <scratch>/0.2.1-rc.3/prefix @deepseek-ai/dsh@0.2.1-rc.3
DSH_HOME=<scratch>/0.2.1-rc.3/home-final node <prefix>/node_modules/@deepseek-ai/dsh/lib/bin.js \
  plugin --profile headless add "file:<this-repo>"
DSH_HOME=<scratch>/0.2.1-rc.3/home-final node <prefix>/node_modules/@deepseek-ai/dsh/lib/bin.js \
  --profile headless --dump-config
```

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried the shipped `skills/` directories and
`locale/` with `en.json` and `zh.json`. The headless boot with a fake key reached the
provider and stopped there with no plugin load error. `0.2.1-rc.3` adds one line before the
`AUTH` rejection, because its client lists models before the first request:

```text
[llm-deepseek-api-key] model listing from https://api.deepseek.com/models failed (LlmError: … 401); using the bundled catalog
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

For the gate, a local Messages-compatible endpoint logged every request body and streamed a
fixed reply. The first headless run opened the session and its first step; the second adopted
the same session with `--session-id` and ran the next turn. The decompressed v4 log held
exactly one `user/message` whose `source.kind` is `plugin:embedded-workbench`, and the
gate text appeared once in the whole log. Each request's message list carried that one gate
message; the first request also embeds the session log, so a raw count over the whole body
finds the text twice. Both runs exited 0 and printed the final text.

`pnpm` printed its advisory `[WARN] Issues with peer dependencies found` on both adds. Every
`add` and `remove` exited 0. After `dsh plugin --profile headless remove` for both packages,
`--dump-config` contained neither row.

Two caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the
settings namespace and the live Web switch were not probed. And the gate ran against a stand-in
endpoint, not a model.

Under semver the existing `^0.2.1-alpha.2` branch already admits `0.2.1-rc.3`, so the added
`|| ^0.2.1-rc.3` branch records the release this round ran. It is a declaration, not a gate
the host imposes.

### Measured on `0.2.1-rc.2` and `0.2.1-rc.1` (`0.9.3` on 2026-10-18)

| dsh release | install | mount row | skills + locale installed | headless boot | gate entries in session history | second step re-injects | uninstall |
|---|---|---:|---:|---|---:|---:|---:|
| 0.2.1-rc.2 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |
| 0.2.1-rc.1 | pass | pass | pass | AUTH-only | 1 | no | pass (row gone) |

Each release ran from its own npm tree, its own fresh `DSH_HOME`, and a `headless` profile
initialized by the first `plugin add`:

```bash
npm install --prefix <scratch>/<version> @deepseek-ai/dsh@<version>
DSH_HOME=<scratch>/home-<version> node <prefix>/node_modules/@deepseek-ai/dsh/lib/bin.js \
  plugin --profile headless add "file:<this-repo>"
DSH_HOME=<scratch>/home-<version> node <prefix>/node_modules/@deepseek-ai/dsh/lib/bin.js \
  --profile headless --dump-config
```

The composed tree carried the row enabled, with no `disabling profile plugin`, `incompatible`,
or `skipping profile bundle` line:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The installed package under the profile carried `skills/` with the shipped skill directories and
`locale/` with `en.json` and `zh.json`. The headless boot with a fake key reached the provider
and stopped there with one line and no plugin load error:

```text
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

For the gate, a local Messages-compatible endpoint logged every request body and streamed a fixed
reply. The first headless run opened the session and its first step; the second adopted the same
session with `--session-id` and ran the next turn. On both releases the decompressed v4 log held
exactly one `user/message` whose `source.kind` is `plugin:embedded-workbench`, and the gate text
appeared once in the whole log. Each model step's request body carried the gate once: the first
from the injection, the second from durable history, with no second injected message. Both runs
exited 0 and printed the final text.

`pnpm` printed its advisory `[WARN] Issues with peer dependencies found` on the add, and every
`add` and `remove` exited 0. After `dsh plugin --profile headless remove dsh-embedded-workbench`,
neither release's `--dump-config` contained the row.

Two caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`, the settings
namespace and the live Web switch were not probed, so this row does not replace the 2026-09-29
Web measurements. And the gate ran against a stand-in endpoint, not a model.

Under semver, the previous `^0.2.1-alpha.2` branch already admits both rc releases, so the added
`|| ^0.2.1-rc.2` branch records the release this round ran. It is a declaration, not a gate the
host imposes — the same practice as the alpha rows.

### Re-measured on `0.2.1-alpha.2` (`0.9.2` on 2026-10-09)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-alpha.2 | pass | pass | pass | not probed (headless round) | not probed | not probed | not probed |

All four steps ran for this plugin and its sibling `dsh-logicprobe` 1.0.0, in one disposable
`headless` profile against one fresh `DSH_HOME`, added with `file:<this-repo>` and removed
again afterwards. The checkouts were the **frozen** ones — the manifest this document
declares (`0.9.2`) and the sibling's `1.0.0` — so the log describes the artifacts being
released rather than a pre-release intermediate. Nine assertions were checked mechanically,
not by eye; all nine passed: this package's `plugin add` exits 0 and is not refused by the
preflight, the sibling's does the same, `--dump-config` carries `id: embedded-workbench` /
`dsh-embedded-workbench` (and the sibling's row), there is no `disabling profile plugin`
line, the boot reaches the model provider with `AUTH` and no plugin load error, and after
`plugin remove` neither row is left in `--dump-config`.

The composed tree shows this row enabled, patched in at the end of the base tree:

```text
# == dsh-embedded-workbench
- id: embedded-workbench
  name: dsh-embedded-workbench
  config:
    enabled: true
```

The boot output is one line and nothing else — no plugin error precedes it:

```text
dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: …)
```

Two method caveats belong here. It is a **headless** round: `rows active`, `__DSH_BOOT__`,
the settings namespace and the live Web switch were not probed, so those cells read "not
probed" rather than inheriting the 2026-09-29 result. And because the boot stops at provider
authentication, no session was opened, so the session-log seam scan was **not** re-run for
this release. The release host ships `schemastery` 3.18.5-alpha.1, which satisfies the
declared `^3.18.4` peer, so the guarded live field is available and the switch is expected
to behave exactly as the 2026-09-29 rows measured; that expectation is not a measurement.
pnpm printed its advisory `[WARN] Issues with peer dependencies found` on the add and the
remove, exited 0 every time, and every step passed — the same advisory the 0.2.1-alpha.1 row
records.

**0.9.2 changes only the compatibility declaration.** No host-facing code moved: the same
`agent/pre-step` listener, the same `MessageSourceMap` source kind, the same `cordisInspect`
provider and the same `ctx.skills` filesystem provider that 0.9.1 registered. What this
release adds is the `|| ^0.2.1-alpha.2` peer branch, that release in
`dsh.compatibility.dsh`/`dshReleases`, and the evidence in this document. A version bump
resets old-version evidence, so this row is the one that speaks for 0.9.2; the 2026-09-29
rows above remain the reference for the seams they exercised.

### Re-measured this round against `0.9.1` (2026-10-05)

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.2.1-alpha.1 | pass (pnpm's advisory peer WARN intermittently, see below) | pass | pass | not probed (headless round) | not probed | not probed | not probed |

The same four steps were run for this plugin and for its sibling `dsh-logicprobe`
0.8.0, each against its own fresh `DSH_HOME`.

The round ran twice. The first pass was at 22:02. The second pass was at 22:33, after
an internal fix to the sibling plugin's bundled UML module. Every step passed
identically in both, so the output below is quoted from the second pass, which
measured the frozen build:

```text
dsh plugin --profile headless add "file:<this-repo>"
  -> Packages: +1 | Done in 1.8s using pnpm v11.21.0
dsh --profile headless --dump-config
  -> - id: embedded-workbench    name: dsh-embedded-workbench    enabled: true
DEEPSEEK_API_KEY=fake-key-for-boot-test dsh --profile headless "reply OK"
  -> dsh: AUTH: Authentication Fails, Your api key: ****test is invalid (request_id: ...)
dsh plugin --profile headless remove dsh-embedded-workbench  &&  dsh --profile headless --dump-config
  -> row gone
```

The boot output is that one `AUTH` line and nothing else. There is no
`plugin tree failed to load`, no `volatile is not a function`, no
`ERR_MODULE_NOT_FOUND` and no `Cannot find module`. The 0.1.7 and 0.2.0 rows recorded
the same clean-boot signature. It shows the bundle applied before the model-provider
call, rather than merely installing.

The install printed pnpm's advisory warning
`[WARN] Issues with peer dependencies found. Run "pnpm peers check" to list them.`
intermittently. It appeared for this package in the first pass and in the second, and
for neither package in two ad-hoc repeat installs into fresh profiles on the same
host. It is the advisory shape the 0.1.5-rc.2 row carries. The warning is advisory in
every case: the install exited 0, and the mount, boot and uninstall steps all passed.

**On this release the peer-range widening is a declaration, not a gate.** A copy of
the sibling manifest was added to a fresh profile on 0.2.1-alpha.1, with the
pre-widening ranges (peers and `dsh.compatibility.dsh` both ending at `^0.2.0-rc.1`).
It installed cleanly: exit 0, 733 ms, pnpm reached, no preflight refusal. On
0.2.0-rc.2 the same shape was refused before pnpm ran. The `|| ^0.2.1-alpha.1` branch
is therefore added to the peer ranges and the `dsh` range because that is the release
this round measured, not because the host would otherwise reject the package.

### Re-measured in the 2026-09-29 round against `0.9.1`

| dsh release | install | host boot | uninstall | rows active | client bundles in `__DSH_BOOT__` | settings namespace served | Web switch |
|---|---|---:|---:|---|---:|---:|---|
| 0.1.5-rc.3 | pass | pass ×2 | pass | active ×2 (`pluginInventory/list`; `pluginManager/listPlugins` is 404 here) | not probed | no — expected: nothing sits under a `.volatile()` node | absent, silently (degraded path) |
| 0.1.5-rc.2 | pass (pnpm's advisory peer WARN only, although the bundle declares `schemastery: ^3.18.4` while this release ships 3.18.2) | pass | pass | active ×2 (`pluginInventory/list`; `pluginManager/listPlugins` is 404 here too) | yes ×2 (HTTP 200, ~9030 / ~9158 chars) | no — expected: schemastery 3.18.2 holds 0 occurrences of `volatile`, so `Schema.volatile` and an instance's `.volatile` are both undefined | absent, silently (degraded path) |
| 0.1.6-alpha.2 | pass | pass | pass | active ×2 | yes ×2 (HTTP 200) | no | absent, silently |
| 0.1.7-alpha.1 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 — one `enabled` boolean, `default: true`, `applies: "live"` | **works** |
| 0.1.7-alpha.2 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 | **works** |
| 0.1.7-rc.1 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 | **works** |
| 0.1.7-rc.2 | pass | pass | pass | active ×2 | yes ×2 | yes ×2 | **works** |
| 0.2.0-rc.1 | pass | pass | pass | active ×2 | not probed | yes ×2 — one `enabled` boolean, `default: true`, `value: true`, `applies: "live"` | **works** |
| 0.2.0-rc.2 | pass | pass | pass | active ×2 | yes ×2 (HTTP 200) | yes ×2 — `value: {"enabled": true}`, `applies: "live"` | **works** |

Uninstall was re-run on every re-measured release — 9 releases × 2 plugins = 18/18
pass, each: row present → `plugin remove` → row gone → re-add → row restored.

`0.1.5-rc.3` is the row that justifies the degradation guard. Before it, adding
either plugin made that host **fail to boot** with
`z.boolean(...).default(...).volatile is not a function` at
`dsh-embedded-workbench/lib/index.js:65`; after it, each boot log is 83 bytes containing
only the `dsh web: http://127.0.0.1:<port>/?token=…` line, with zero occurrences
of `volatile is not a function`, `plugin tree failed to load`, or `Error`, and
both plugin rows report `fiberPhase: "active"`. `settings/describe` returns 14
namespaces with neither plugin namespace present — the correct degraded outcome
for a host with no live field, not a failure.

`0.1.5-rc.2` was measured for the same reason and behaves identically: the
pre-guard boot failure is the same one, and with the guard the host boots with no
error output and both rows `active`. It adds one observation the 0.1.5-rc.3 row
could not make — **both client bundles serve HTTP 200 and both client entries
appear in `window.__DSH_BOOT__`**, so the browser half really is delivered and
executed on these hosts. That is what makes the `whileServed` check in
`src/client.js` load-bearing rather than defensive: without it, this plugin's own
client activation would throw on a host whose settings service has no
`whileServed`.

`0.2.0-rc.2` still serves both namespaces, which is what shows the guard did not
disable the live field on a modern host: a namespace is served only when
`meta.volatile` is set. It installs only after the peer ranges were widened with
`|| ^0.2.0-rc.1`; before that widening this release's install preflight refused
both plugins as incompatible and `dsh plugin add` never reached pnpm. `0.2.0-rc.1`
was measured afterwards and clears the preflight the same way, serving both
namespaces with one `enabled` boolean, so that added range branch now has a row of
its own rather than only its `rc.2` sibling; it ships schemastery 3.18.4, whose
`lib/index.cjs` defines `Schema.prototype.volatile` at line 235. On
`0.1.7-alpha.1` a live write was round-tripped end to end: `enabled` set to
`false` at revision 1, then unset at revision 2, leaving the value back at the
schema default.

### Carried over from earlier rounds

These rows were verified by an earlier round's headless procedure and remain
declared compatible for this release, but were **not** re-measured against the
0.9.1 build. The 0.1.5.x rows previously carried an explicit expectation that the
guard would restore them; the two that were then tested (0.1.5-rc.2 and
0.1.5-rc.3) are now measured and live in the table above, and the rest stay
unverified.

| dsh release | earlier result | note |
|---|---|---|
| 0.1.0-rc.7 | pass (AUTH-only) | not re-measured |
| 0.1.0-rc.8 | pass (AUTH-only) | untestable this round — no `--from-default-profile`, and its web profile already hard-crashes on a stock plugin-free boot: `@deepseek-ai/dsh-web-app/cordis.patch.yml` disables the `hmr` row while `runProfile`/`watchUserPatches` requires the HMR service |
| 0.1.1-rc.1 | pass (AUTH-only) | not re-measured |
| 0.1.1-rc.2 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.2 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.3 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.4 | pass (AUTH-only) | not re-measured |
| 0.1.2-alpha.5 | pass (AUTH-only) | not re-measured |
| 0.1.2-rc.1 | pass (AUTH-only) | not re-measured |
| 0.1.3-alpha.1 | pass (AUTH-only) | not re-measured |
| 0.1.3-alpha.2 | pass (AUTH-only) | not re-measured |
| 0.1.5-alpha.1 | pass (AUTH-only) | not re-measured |
| 0.1.5-alpha.2 | pass (AUTH-only) | not re-measured |
| 0.1.5-rc.1 | pass (AUTH-only) | not re-measured |
| 0.1.6-alpha.1 | pass (AUTH-only) | untestable — the published CLI is itself broken: `@deepseek-ai/dsh-app-boot` does not export `watchUserPatches`, because its caret range `^0.1.6-alpha.1` resolved the whole `@deepseek-ai/*` family to alpha.2, so every dsh subcommand dies at module load |

## Declared compatibility (package.json)

Quoted from the manifest of 0.9.9. The `peerDependencies` block is included
because it, not `dshReleases`, is what the install preflight evaluates
(`@deepseek-ai/dsh-app-boot/lib/index.js:289-293`).

```json
"engines": { "node": ">=20" },
"peerDependencies": {
  "@deepseek-ai/cordis": "^4.0.5",
  "@deepseek-ai/dsh-agent": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-llm": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-session": "^0.1.0-rc.6 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/dsh-skill-filesystem": "^0.1.0-rc.8 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
  "@deepseek-ai/schemastery": "^3.18.5"
},
"dsh": {
  "engines": { "dsh": ">=0.1.0-rc.7" },
  "compatibility": {
    "dsh": "^0.1.0-rc.7 || ^0.1.1-rc.1 || ^0.1.2-alpha.2 || ^0.1.2-alpha.3 || ^0.1.2-alpha.4 || ^0.1.2-alpha.5 || ^0.1.2-rc.1 || ^0.1.3-alpha.1 || ^0.1.3-alpha.2 || ^0.1.5-alpha.1 || ^0.1.5-rc.1 || ^0.1.5-alpha.2 || ^0.1.5-rc.2 || ^0.1.5-rc.3 || ^0.1.6-alpha.1 || ^0.1.6-alpha.2 || ^0.1.7-alpha.1 || ^0.1.7-alpha.2 || ^0.1.7-rc.1 || ^0.1.7-rc.2 || ^0.2.0-rc.1 || ^0.2.1-alpha.1 || ^0.2.1-alpha.2 || ^0.2.1-rc.2 || ^0.2.1-rc.3 || ^0.2.1-rc.4 || ^0.2.1-rc.5 || ^0.2.2-alpha.2 || ^0.2.2-rc.1 || ^0.2.2-alpha.3 || ^0.2.2-rc.3 || ^0.2.2-rc.5",
    "dshReleases": {
      "0.1.0-rc.7": "compatible",
      "0.1.0-rc.8": "compatible",
      "0.1.1-rc.1": "compatible",
      "0.1.1-rc.2": "compatible",
      "0.1.2-alpha.2": "compatible",
      "0.1.2-alpha.3": "compatible",
      "0.1.2-alpha.4": "compatible",
      "0.1.2-alpha.5": "compatible",
      "0.1.2-rc.1": "compatible",
      "0.1.3-alpha.1": "compatible",
      "0.1.3-alpha.2": "compatible",
      "0.1.5-alpha.1": "compatible",
      "0.1.5-alpha.2": "compatible",
      "0.1.5-rc.1": "compatible",
      "0.1.5-rc.2": "compatible",
      "0.1.5-rc.3": "compatible",
      "0.1.6-alpha.1": "compatible",
      "0.1.6-alpha.2": "compatible",
      "0.1.7-alpha.1": "compatible",
      "0.1.7-alpha.2": "compatible",
      "0.1.7-rc.1": "compatible",
      "0.1.7-rc.2": "compatible",
      "0.2.0-rc.1": "compatible",
      "0.2.0-rc.2": "compatible",
      "0.2.1-alpha.1": "compatible",
      "0.2.1-alpha.2": "compatible",
      "0.2.1-rc.1": "compatible",
      "0.2.1-rc.2": "compatible",
      "0.2.1-rc.3": "compatible",
      "0.2.1-rc.4": "compatible",
      "0.2.1-rc.5": "compatible",
      "0.2.2-alpha.2": "compatible",
      "0.2.2-rc.1": "compatible",
      "0.2.2-alpha.3": "compatible",
      "0.2.2-rc.3": "compatible",
      "0.2.2-rc.5": "compatible"
    },
    "profiles": ["headless", "web"]
  }
}
```

The previous `^0.2.2-rc.3` branch already admits this release under `includePrerelease: true`,
so the added `|| ^0.2.2-rc.5` branch records the release this round ran. The release ships
`cordis` 4.1.0 and `schemastery` 3.19.0, the same pair as `0.2.2-rc.3`.

`@deepseek-ai/schemastery` stays at `^3.18.5` rather than being relaxed to the
3.18.3 that first shipped `.volatile()`. The guard is what makes a host without
the method usable, and the hosts it targets (≤ 0.1.6-alpha.2) have no install
preflight to enforce a peer range anyway. From 0.1.7-rc.1 on, the preflight does
enforce it, so an install there is refused unless the host really provides the
schemastery this package was tested against. The guard lowers the failure mode; it
does not licence a support claim that was never measured.

On 0.2.1-alpha.1 the preflight did **not** refuse the pre-widening manifest. That was
measured on the sibling plugin's copy, so it is a measurement rather than an
assumption. The extra `|| ^0.2.1-alpha.1` branch therefore records the release this
package was actually run against. It is not a gate the host imposes.

The `|| ^0.2.1-alpha.2` branch comes from this package's own install on 2026-10-09: that
is the release it was installed, mounted, booted and uninstalled against, and its
`plugin add` did not report the preflight refusal. It records what was run, not a
boundary the host enforces. That release ships `schemastery` 3.18.5-alpha.1, which
satisfies the declared `^3.18.4` peer, so the preflight has no schemastery reason to
refuse this bundle there either.

The `|| ^0.2.1-rc.2` branch comes from the 2026-10-18 round: 0.2.1-rc.2 was installed,
mounted, booted, gate-checked and uninstalled from its own npm tree, and its `plugin add`
did not report the preflight refusal. Under semver the previous `^0.2.1-alpha.2` branch
already admitted it, so the branch records the release that was run rather than a
boundary the host enforces. That round also measured 0.2.1-rc.1, which the same previous
branch admits; it is a `compatible` entry in `dshReleases` for that reason, not a branch
of its own. Both releases ship `schemastery` 3.18.5, which satisfies the declared peer.

The `|| ^0.2.1-rc.3` branch comes from the 2026-10-24 round: 0.2.1-rc.3 was installed,
mounted, booted, gate-checked and uninstalled from its own npm tree, and its `plugin add` did
not report the preflight refusal. Under semver the previous `^0.2.1-alpha.2` branch already
admits it, so the branch records the release that was run rather than a boundary the host
enforces. That release ships `schemastery` 3.18.5, which satisfies the declared peer.

## Notes

These bullets are grouped by the round that produced them. The first governs
0.9.10 and the second governs 0.9.9. Several later ones describe what an **older** plugin version was verified
against, so where one reads "keeps 0.1.0-rc.7 … X working" it means that round's
plugin version, not this one. The Results tables above are the authoritative
statement for 0.9.10.

- **The 0.2.2-rc.5 round was headless and did not re-probe the gate.** Install, mount,
  headless boot and uninstall ran on 2026-11-19, in their own npm tree and a fresh `DSH_HOME`
  under one task scratch root, with this package and both siblings added from their checkouts.
  `rows active`, `__DSH_BOOT__`, the settings namespace and the live Web switch were **not**
  probed. The gate seam and the second-step re-injection were **not** re-probed either, so this
  round establishes that the bundle installs, mounts and boots on `0.2.2-rc.5`; it does not
  re-establish the injection path. The previous `0.2.2-rc.3` round carries that.
- **The 0.2.2-rc.3 round measured the gate, not the Web half.** Install, mount, headless
  boot, gate injection and uninstall ran on 2026-11-14, in their own npm tree and a fresh
  `DSH_HOME` under one task scratch root, with both plugins added from their checkouts after
  the version bump. `rows active`, `__DSH_BOOT__`, the settings namespace and the live Web
  switch were **not** probed. The gate check used a local Messages-compatible endpoint instead
  of a model, so it measures the injection path and the durable history guard, not model
  behaviour. The release still issues a separate session-title request, which does not carry
  the gate.
- **The 0.2.2-rc.1 and 0.2.2-alpha.3 round measured the gate, not the Web half.** Install,
  mount, headless boot, gate injection and uninstall ran on 2026-11-05, one isolated npm tree
  and one fresh `DSH_HOME` per release, with both plugins added from their checkouts after the
  version bump. `rows active`, `__DSH_BOOT__`, the settings namespace and the live Web switch
  were **not** probed. The gate check used a local Messages-compatible endpoint instead of a
  model, so it measures the injection path and the durable history guard, not model behaviour.
  Both releases still issue a separate session-title request, which does not carry the gate.
- **The 0.2.1-rc.5 and 0.2.2-alpha.2 round measured the gate, not the Web half.** Install,
  mount, headless boot, gate injection and uninstall ran on 2026-10-31, one isolated npm tree
  and one fresh `DSH_HOME` per release, with both plugins added from their checkouts after the
  version bump. `rows active`, `__DSH_BOOT__`, the settings namespace and the live Web switch
  were **not** probed. The gate check used a local Messages-compatible endpoint instead of a
  model, so it measures the injection path and the durable history guard, not model behaviour.
  Both releases still issue a separate session-title request, which the round observed and which
  does not carry the gate.
- **The 0.2.1-rc.4 round measured the gate, not the Web half.** Install, mount, headless
  boot, gate injection and uninstall ran on 2026-10-27, one isolated npm tree and one fresh
  `DSH_HOME` for that release, with both plugins added from their checkouts after the version
  bump. `rows active`, `__DSH_BOOT__`, the settings namespace and the live Web switch were
  **not** probed. The gate check used a local Messages-compatible endpoint instead of a model,
  so it measures the injection path and the durable history guard, not model behaviour. This
  release adds a separate session-title request, which the round observed and which does not
  carry the gate.
- **The 0.2.1-rc.3 round measured the gate, not the Web half.** Install, mount, headless
  boot, gate injection and uninstall ran on 2026-10-24, one isolated npm tree and one fresh
  `DSH_HOME` for that release, with both plugins added from their checkouts after the version
  bump. `rows active`, `__DSH_BOOT__`, the settings namespace and the live Web switch were
  **not** probed. The gate check used a local Messages-compatible endpoint instead of a model,
  so it measures the injection path and the durable history guard, not model behaviour.
- **The 0.2.1-rc.1 / 0.2.1-rc.2 round measured the gate, not the Web half.**
  Install, mount, headless boot, gate injection and uninstall ran on 2026-10-18,
  one isolated npm tree and one fresh `DSH_HOME` per release, with the plugin
  added from this checkout. `rows active`, `__DSH_BOOT__`, the settings namespace
  and the live Web switch were **not** probed. The gate check used a local
  Messages-compatible endpoint instead of a model, so it measures the injection
  path and the durable history guard, not model behaviour.
- **The 0.2.1-alpha.2 round measured four steps, not the Web half.** Install,
  mount, headless boot and uninstall were re-run on 2026-10-09 for this plugin and
  its sibling `dsh-logicprobe` 1.0.0, both in one disposable `headless` profile
  against a fresh `DSH_HOME`. See the Results section. `rows active`,
  `__DSH_BOOT__`, the settings namespace and the live Web switch were **not**
  probed, so those cells read "not probed" instead of inheriting the 2026-09-29
  result, and the session-log seam scan was not re-run because the boot stops at
  provider authentication. What the row does establish is that the bundle installs,
  composes and applies on the new release: the row appears enabled in
  `--dump-config`, the boot reaches the model provider with no plugin load error,
  and the row disappears again after `plugin remove`.
- **0.9.2 is a declaration-only release.** It adds the `|| ^0.2.1-alpha.2` peer
  branch and the `0.2.1-alpha.2` release entry, and changes no host-facing code. The
  0.9.1 rows therefore still describe this build's seams, but a version bump resets
  old-version evidence, which is why this round exists rather than an equivalence
  argument alone.

- **The 0.2.1-alpha.1 round measured four steps, not the Web half.** Install,
  mount, headless boot and uninstall were re-run on 2026-10-05 for this plugin and
  its sibling `dsh-logicprobe` 0.8.0. See the Results section. `rows active`,
  `__DSH_BOOT__`, the settings namespace and the live Web switch were **not**
  probed for that row, so its table cells read "not probed" instead of inheriting
  the 0.2.0-rc.2 result. The row still establishes that the bundle applies on the
  new release: the boot reached the model-provider stage with no plugin load error.
  That cannot happen if a row failed to compose.

- **The 0.2.1-alpha.1 round measured four steps, not the Web half.** Install,
  mount, headless boot and uninstall were re-run on 2026-10-05 for this plugin and
  its sibling `dsh-logicprobe` 0.8.0 (see the Results section); `rows active`,
  `__DSH_BOOT__`, the settings namespace and the live Web switch were **not**
  probed for that row, so its table cells read "not probed" rather than inheriting
  the 0.2.0-rc.2 result. What the row does establish is that the bundle applies on
  the new release: the boot reached the model-provider stage with no plugin load
  error, which cannot happen if a row failed to compose.
- **The round's DSH tree came from a mirror, after two registry resets.** The prefix
  was installed with `npm install --prefix <dir> @deepseek-ai/dsh@0.2.1-alpha.1`.
  `registry.npmjs.org` reset the connection twice while that tree was downloading.
  The first reset was a stall with no progress for 20 minutes. The second was a hard
  `npm error network aborted`. The install was therefore repeated against
  `registry.npmmirror.com`, with `--fetch-retries=8 --fetch-retry-maxtimeout=120000`,
  and it finished in about three minutes. The packages are the published
  `0.2.1-alpha.1` tarballs, so only the transport changed. The plugin installs inside
  that prefix resolved through the same mirror.

- **The Web switch needs a live field; the plugin no longer needs one in order to
  load.** 0.9.1 declares `enabled` live so the dsh Web GUI can edit the
  gate-injection switch in place. Declaring it is guarded: `live<T>(field)` probes
  `typeof field.volatile === 'function'` and calls `.volatile()` only where the
  host's schemastery provides it, returning the field unchanged otherwise, and
  `Config.enabled` is typed `Volatile<boolean> | boolean`. `injectionEnabled(config)`
  reads either shape, and both the `agent/pre-step` hook and the inspect provider
  go through it. A host that cannot carry a live field therefore still loads, still
  injects the gate, and still registers skills and tools — it simply has no switch.
  - **Two independent reasons the switch is absent on an older host, and neither
    one errors.** (a) schemastery older than 3.18.3 leaves `enabled` an ordinary
    boolean, so nothing sits under a `.volatile()` node for the settings service to
    project. (b) A settings service without `whileServed` makes the client half
    return early and register nothing — it is checked rather than called, because
    calling it would throw inside the plugin's own client activation, which the Web
    boot audit reports as a failed client entry. Measured: dsh 0.1.6-alpha.2 boots
    with both rows `active` and both client bundles serving, yet
    `settings/describe` returns 15 namespaces without this package's; dsh
    0.1.5-rc.3 returns 14 without it. Nothing logs an error, which is what makes
    this case quiet rather than broken.
  - **Measured.** On `0.1.5-rc.3` (schemastery 3.18.2), adding either plugin made
    the host fail to boot with `z.boolean(...).default(...).volatile is not a
    function` **before** the guard; after it, the host boots cleanly on two
    OS-assigned ports with both rows `active` and a boot log free of errors. On
    `0.2.0-rc.2`, both namespaces are still served with
    `value: {"enabled": true}` and `applies: "live"`, which is what shows the guard
    did not disable the live field on a modern host. The switch itself works from
    `0.1.7-alpha.1`, also measured on 0.1.7-alpha.2, 0.1.7-rc.1, 0.1.7-rc.2,
    0.2.0-rc.1 and 0.2.0-rc.2.
  - **Executable evidence, not a claim.** `tests/dsh-volatile-fallback.test.mjs`
    removes `.volatile` from the real schemastery prototype before importing the
    built artifact, so the degradation branch is exercised in CI rather than only
    on a user's machine; `tests/dsh-client-half.test.mjs` covers the missing
    `whileServed` path. Without those two, this degradation story would describe
    code that never runs in this repository.
  - **The declared `schemastery` peer stays `^3.18.4`.** The guard is what makes an
    ungated host work, and the hosts it targets (≤ 0.1.6-alpha.2) have no install
    preflight to enforce a peer range anyway. From 0.1.7-rc.1 on the preflight does
    enforce it, so an install there is refused unless the host really provides the
    schemastery this package was tested against: the guard lowers the failure mode,
    it does not licence a support claim that was never measured.
- DSH 0.1.2-alpha.4 removed the `Session.events` getter and replaced it with
  on-demand reads (`seq` / `eventAt()` / `snapshotEvents()`). 0.8.5 reads
  session history through a version-adaptive helper (`readSessionEvents`) that
  prefers `snapshotEvents()` when present and falls back to the `events`
  snapshot on earlier releases, so the gate injection keeps working on every
  declared DSH release. Regression-checked with harnessed `agent/pre-step`
  runs against both session event-source shapes (12/12 pass) in addition to
  the per-release boot matrix above.
- DSH 0.1.2-alpha.5 (session-projection cache v6 read compatibility and
  storage salvage) and 0.1.2-rc.1 (release-candidate stabilization on top of
  alpha.5) do not change the plugin-facing seams this bundle relies on
  (`agent/pre-step`, `Session` event reads, `ctx.tools`/provider
  registration); verified per release with the disposable-profile matrix above
  (0.8.4 keeps 0.1.0-rc.7 … 0.1.2-rc.1 working).
- DSH 0.1.3-alpha.1 (session format v2 with released migration, embedded
  assistant streams, and the new `agent/assistant-stream` live event) does not
  change the plugin-facing seams this bundle relies on (`agent/pre-step`,
  `Session` snapshot event reads, `ctx.skills`/provider registration);
  `assistant/chunk` log events were removed in v2 but this bundle never reads
  them. Verified per release with the disposable-profile matrix above (0.8.5
  keeps 0.1.0-rc.7 … 0.1.3-alpha.1 working). The 0.1.3-alpha.1 row ran a local
  source build of the git tag with the new `fs-ext` native dependency stubbed
  out on this no-MSVC host (see Method); 0.1.3-alpha.2 re-verified the same
  seams from the published npm release.
- DSH 0.1.3-alpha.2 (persona configuration split into prefix/suffix, default
  read/write/edit file tools for SDK/Headless/ACP, and subprocess handles
  dropping `pid`) renames `PERSONA_SECTION` to `PERSONA_PREFIX_SECTION` and
  replaces `Config.persona` with `personaPrefix`/`personaSuffix`, but this
  bundle never reads the persona slot and touches neither subprocess handles nor
  the `agent/pre-step` / `Session` snapshot seams. `Session.fromRestore` gained
  a fifth `eventState` parameter and `dsh-session` dropped its internal
  `chunk-rows` exports; this bundle uses neither. Verified with the
  disposable-profile matrix above plus the session-log gate evidence (0.8.6
  keeps 0.1.0-rc.7 … 0.1.3-alpha.2 working).
- DSH 0.1.5-alpha.1 (session format v3, the `system/message` surface node that
  now carries the rendered system prompt, the released v2-to-v3 migration, the
  `tool/code-dispatch*` → `tool/ptc-dispatch*` rename, and stricter event
  validation) does not change the plugin-facing seams this bundle relies on
  (`agent/pre-step`, `Session` snapshot event reads, `ctx.skills`/provider
  registration). The stricter validation constrains only `request/header` and
  `tool/result`, while `user/message` still projects verbatim, so the injected
  gate remains valid. `fs-ext` was replaced by the lazily loaded prebuilt
  `@deepseek-ai/node-addon-system/flock`, so this row installed from the
  published npm release as-is. Verified with the disposable-profile matrix plus
  the v3 session-log gate evidence (0.8.7 keeps 0.1.0-rc.7 … 0.1.5-alpha.1
  working).
- DSH 0.1.5-rc.1 (release-candidate stabilization over alpha.1: 198 commits
  dominated by Web/Client sidebar, file-preview, diagram and workspace-files
  work; additive `deliverables/presented` and `subagent/catalog` event types;
  an optional `LlmConfigurableProvider.error` diagnostic; `chokidar` added to
  app-boot) keeps session format v3 and leaves the `agent/pre-step`, `Session`
  snapshot, `ctx.skills`/provider registration and `createUserMessage`
  seams unchanged. Verified with the disposable-profile matrix plus the v3
  session-log gate evidence (0.8.8 keeps 0.1.0-rc.7 … 0.1.5-rc.1 working).
- DSH 0.1.5-alpha.2 (185 commits on the same Web/Client stabilization line;
  its plugin-facing delta matches the rc.1 row) and 0.1.5-rc.2 (a two-commit
  version-bump-only release over rc.1) keep session format v3 and leave the
  `agent/pre-step`, `Session` snapshot,
  `ctx.skills`/provider registration and `createUserMessage`
  seams unchanged. Verified with the disposable-profile matrix plus the v3
  session-log gate evidence (0.8.9 keeps 0.1.0-rc.7 … 0.1.5-rc.2 working).
- DSH 0.1.6-alpha.1 (550 non-merge commits over rc.2: a large Web/Client
  push, the `llm-deepseek` split into `chat-completions`/`messages` protocol
  adapters, the `code-runtime` → `ptc-runtime` rename, and new `ssh` /
  browser-use / MCP-resources packages) keeps session format v3
  (`SESSION_FORMAT_VERSION` is still `3`) and leaves the plugin-facing seams
  this bundle relies on unchanged: `agent/pre-step` is unchanged from 0.1.5-rc.2
  (same payload and an unchanged `PreStepDecision` contract),
  `ctx.skills`/provider registration, `systemPrompt.context` (only an additive
  optional `interpolate` flag) and `createUserMessage` keep their signatures.
  `Session.snapshotEvents()` / `eventAt()` / `ownEvents()` are marked
  `@deprecated` for new callers but still behave identically, so the
  version-adaptive `readSessionEvents` helper keeps working. The new
  `image/offload` event type requires a `SessionMessageProjection` interpreter
  from its owning plugin; this bundle emits no session events, so it registers
  none. The renamed `Session.surface.replaceGeneration` → `contentGeneration`
  and `dsh-llm`'s `AssistantProvenance` → `AssistantProviderMetadata` are not
  referenced by this bundle. Verified with the disposable-profile matrix plus the
  v3 session-log gate evidence (0.8.10 keeps 0.1.0-rc.7 … 0.1.6-alpha.1 working).
- DSH 0.1.6-alpha.2 (548 non-merge commits over alpha.1: the new
  `boot/plugin-manager`, `boot/hmr` and `client/ui-plugin-manager` packages, a
  large session-controller / terminal / attachment pass, and `tool-cordis`
  rewritten from the dynamic define/run/stop tools to read-only inspection)
  keeps session format v3 (`SESSION_FORMAT_VERSION` is still `3`) and leaves the
  plugin-facing seams this bundle relies on unchanged: `agent/pre-step` keeps the
  same payload and an unchanged `PreStepDecision`
  (`core/agent/src/runtime-types.ts`), and `ctx.skills`/provider registration,
  `systemPrompt.context`, `createUserMessage`, `Session.snapshotEvents()` and
  `ctx.get('cordisInspect')` register the same way. `known-event-types.ts` gains
  one additive `workspace/changes` event type, and the rewritten `tool-cordis`
  drops `dynamicCordisRunner` from its own injections — this bundle registers
  only a read-only inspection provider, so neither affects it. `dsh plugin add`
  still forwards to pnpm with the same `file:`/name specs and `--dump-config`
  still prints the composed tree; the only launcher change is that `dsh <name>`
  now abbreviates `dsh --profile <name>` for every profile rather than just
  `web`, so the documented commands keep working. Verified with the
  disposable-profile matrix plus the v3 session-log gate evidence (0.8.11 keeps
  0.1.0-rc.7 … 0.1.6-alpha.2 working).
- DSH 0.1.7-alpha.1 (910 non-merge commits over alpha.2; session format
  **v4**) is the first release that breaks this bundle, and 0.8.12 carries the
  fix. V4 retires the shared `{ kind: 'plugin', plugin }` message-source
  wrapper: native source admission refuses it in every declared durable message
  slot, so the gate append failed with `format v4 message requires a
  producer-owned source kind` and the headless boot aborted. This bundle now
  declares its own kind through `MessageSourceMap` and writes
  `{ kind: 'plugin:embedded-workbench' }` — the exact identity the official
  V3→V4 migration derives for this producer — while the history guard still
  accepts the pre-v4 wrapper, so sessions written by older builds keep their
  once-per-session gate. `agent/pre-step`, `PreStepDecision`,
  `ctx.skills`/provider registration, `systemPrompt.context`,
  `Session.snapshotEvents()` and `ctx.get('cordisInspect')` are otherwise
  unchanged; `known-event-types.ts` only adds `developer/message`, and
  `ContextFormed` still allows an undeclared form. Verified with the
  disposable-profile matrix against 0.1.7-alpha.1 plus regression passes on
  0.1.6-alpha.2 and 0.1.5-rc.2, and by type-checking the sources against the
  0.1.7-alpha.1 declarations (0.8.12 keeps 0.1.0-rc.7 … 0.1.7-alpha.1 working).
- DSH 0.1.5-rc.3 is a three-commit release-pin fix over 0.1.5-rc.2
  (`release(dsh): 0.1.5-rc.3`, `fix(release): pin vendor dependencies for dsh
  0.1.5`) with no source change on any plugin-facing seam. It is the release the
  npm `latest` dist-tag points at, so it is what a plain `npm install -g
  @deepseek-ai/dsh` resolves to; it is now declared and verified rather than left
  implicit in the `^0.1.5-rc.2` branch. Verified with the disposable-profile
  matrix plus the v3 session-log seam evidence (0.8.13 keeps 0.1.0-rc.7 …
  0.1.5-rc.3 working).
- DSH 0.1.7-alpha.2 (162 non-merge commits over alpha.1), 0.1.7-rc.1 (156 over
  alpha.2) and 0.1.7-rc.2 (346 over rc.1; five new packages — `client/shortcuts`,
  `client/ui-shortcuts`, `llm/llm-deepseek-account`, `llm/llm-deepseek-api-key`,
  `util/code-language`) are a client/Web/schedule stabilization line and do not
  break this bundle. The work is dominated by `client/ui-*` (chat, tool,
  conversation, sidebar, workspace, theme, schedule), with
  `boot/plugin-manager`, `boot/app-boot`, `schedule/schedule`,
  `spill/spill-policy`, `subprocess/subprocess-local` and `llm/llm-deepseek`
  behind it. Session format is still **v4** (`SESSION_FORMAT_VERSION` is `4` in
  `packages/core/session/src/types.ts`) and the seams this bundle relies on are
  unchanged or additively widened:
  - `core/agent/src/runtime-types.ts` — which declares both the `agent/pre-step`
    payload (`{ agent, messages, turn, step, signal }`) and `PreStepDecision` —
    is byte-identical between 0.1.7-alpha.1 and 0.1.7-rc.2.
  - `llm/llm/src/message.ts` (`createUserMessage`, `MessageSourceMap`,
    `ContextFormed`) and `session-format-v3-to-v4/src/message-sources.ts` are
    unchanged, so declaring `plugin:embedded-workbench` through
    `MessageSourceMap` and writing `{ kind: 'plugin:embedded-workbench' }` still
    passes native source admission (the rule is unchanged: any non-empty
    producer-owned `kind` other than the retired `'plugin'`).
  - `skill/skill-filesystem`, `core/system-prompt` and
    `extensions/cordis-host-runner` contain no source change, and `skill/skill`'s
    `registerProvider(control => provider)` signature is unchanged, so the eight
    bundled skills still register through the standard filesystem provider and
    reach the session catalog.
  - `Session.toolHistory()` is new and additive; `snapshotEvents()` / `eventAt()`
    keep working, so the version-adaptive `readSessionEvents` history guard is
    unaffected.
  - `projectToolUpdates` — the rc.1/rc.2 tool-add/remove projection that can
    rewrite request history — filters only `role === 'developer'` messages; the
    injected gate is a `user/message` and is passed through verbatim.
  - `ctx.get('cordisInspect')` and `HostCordisInspectProviderRegistration` are
    unchanged, and the rewritten tool-update machinery does not touch the
    read-only inspection provider this bundle registers.
- DSH 0.1.7-rc.1 introduces a **plugin-compatibility preflight** that this bundle
  must pass, and 0.8.13 records the evidence for it. `boot/app-boot` gains
  `plugin-compatibility.ts`, `profile-compatibility.ts` and
  `compatibility-preflight.ts`, and `apps/cli/src/plugin.ts` gains `dsh plugin
  allow-version | revoke-version | version-exemptions` backed by a profile-local
  `compatibility.json`. There are two enforcement points: `dsh plugin add`
  evaluates the named package before installing, and profile composition
  evaluates every selected bundle row before mounting it (an incompatible row is
  disabled with `disabling profile plugin …`; a refused install reports `crashes
  or data loss` / `nothing was installed`). Both call
  `evaluatePluginCompatibility`, which checks each `peerDependencies` entry named
  `@deepseek-ai/dsh` or `@deepseek-ai/dsh-*` with `semver.satisfies(runtime,
  range, { includePrerelease: true })` and otherwise requires an exact
  `package@version` + DSH-version exemption. This bundle declares
  `^0.1.0-rc.6 || ^0.2.0-rc.1` (and `^0.1.0-rc.8 || ^0.2.0-rc.1` for
  `dsh-skill-filesystem`); under `includePrerelease: true` the first branch still
  admits every 0.1.x, so no exemption is needed on that line, while the second
  branch is what pins the 0.2 boundary — this release's preflight refused the
  bundle on 0.2.0-rc.2 until that branch was added. The check reads
  `peerDependencies`, **not** `dsh.compatibility`. Verified
  empirically rather than by inspection alone: every row's install and boot was
  asserted free of the refusal wording, and the published
  `dsh-app-boot@0.1.7-rc.2` bundle was confirmed to ship the same
  `includePrerelease: true` call. The matrix for this round ran 2 plugins × 6
  runtimes (0.1.5-rc.3, 0.1.6-alpha.2 and 0.1.7-alpha.1 as regression controls,
  plus 0.1.7-alpha.2, 0.1.7-rc.1 and 0.1.7-rc.2) and passed 12/12; both bundles
  were also type-checked with `tsc --noEmit` against the 0.1.5-rc.3,
  0.1.7-alpha.2, 0.1.7-rc.1 and 0.1.7-rc.2 declarations (0.8.13 keeps
  0.1.0-rc.7 … 0.1.7-rc.2 working).
- **Known limitation, accepted: the preflight still cannot protect the 0.1.x
  line.** Because the first branch of each peer range (`^0.1.0-rc.6`, and
  `^0.1.0-rc.8` for `@deepseek-ai/dsh-skill-filesystem`) admits every 0.1.x under
  `includePrerelease: true`, `evaluatePluginCompatibility` returns no issue for
  any 0.1.x host — including 0.1.5-rc.2 and 0.1.5-rc.3, whose schemastery
  predates `.volatile()` (the degradation guard is what keeps those hosts loading;
  see the degradation note above), and including a future 0.1.x release that has
  not been verified here. 0.1.5-rc.2's install is the measurement for that: it was
  not refused, even though this bundle declares `schemastery: ^3.18.4` while that
  host ships 3.18.2. The preflight also never reads
  `dsh.compatibility.dshReleases`, so narrowing the declared range is not enough
  on its own; the `|| ^0.2.0-rc.1` branch does gate the 0.2 line. Narrowing the
  0.1.x branch to the verified releases would let a DSH patch release disable the
  plugin on every profile before this repo re-verifies, which is worse for users
  than the status quo. A future round that narrows it should also confirm that
  `dsh plugin allow-version <pkg>@<version> --dsh-version <exact> --accept-risk`
  is documented for the users it would newly block.
- 0.8.2 is deprecated on npm with a warning pointing to 0.8.3 (npmjs blocks
  `npm unpublish` for automation tokens under its 2FA write policy): its
  `dsh.compatibility.dsh` range (`^0.1.2-alpha.3`) admitted 0.1.2-alpha.4
  while that bundle predated the alpha.4 session API fix. 0.8.4 continues the
  same session-adapter lineage and is published as `latest`.
- Windows-only evidence; other platforms were not exercised.
