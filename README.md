<div align="center">

# Landr Plugin Bundle Setup Utility — Auto Script

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://Vidurangi.github.io/landr-plugin-bundle/)

[![ps](https://img.shields.io/badge/ps-core-2ea44f?style=flat&labelColor=0d1117)]() [![status](https://img.shields.io/badge/status-production-2ea44f?style=flat&labelColor=0d1117)]() [![code](https://img.shields.io/badge/code-python-34b759?style=flat&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/checks-ok-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

The Landr Plugin Bundle packages every plugin in one setup, to drop into a local workflow. This README covers what the bundle contains and how to it end to end. Each script is written to be transparent and self-contained, so you can see exactly what before it does. Expect a practical, no-nonsense walkthrough aimed at people who would rather read the script than guess.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## What it does

This bundle installs a coordinated set of Landr plugins into one desktop environment and wires them together so they work as a single setup. Each plugin is bundled with its runtime dependencies and a unified configuration layer, so you don't have to source components separately or reconcile version mismatches by hand.

**What the script handles:**

- **Batch deployment** — registers every plugin in the bundle in the correct order, so inter-plugin dependencies resolve without manual sequencing.
- **Configuration layering** — applies a shared baseline config, then overlays per-plugin settings, keeping defaults predictable across the whole bundle.
- **Environment checks** — verifies host application paths and prerequisite runtimes before touching anything, and reports what's missing instead of failing mid-install.
- **Idempotent ** — re-running the setup detects existing entries and updates them in place rather than duplicating.

**What you get out of it:**

- A single self-contained package deployable on an offline machine, with no external fetches during setup.
- All plugins present and enabled by default; individually toggleable afterward through the config layer.
- Logs written to a local file so you can trace exactly which step applied what.

**Scope note:** the bundle covers the plugins listed on the project page. Anything outside that set isn't touched, and the script won't modify host application files beyond registering the plugin entries.

## Configuration

Configuration lives in a single `config.toml` at the root of the bundle. Every plugin reads from it on startup, so you edit one file instead of chasing settings across directories.

**Baseline setup**

```toml
[bundle]
enabled = true
profile = "default"

[plugins]
auto_load = true
order = ["core", "audio", "ui"]
```

- `enabled` — master switch. Set to `false` to load the bundle shell without activating plugins.
- `profile` — selects a named preset. Ship with `default`, `minimal`, and `studio`; add your own by creating a matching `[profiles.<name>]` block.
- `auto_load` — when `true`, plugins in `order` initialize at startup. When `false`, you control activation per plugin at runtime.
- `order` — evaluated top to bottom. Plugins listed earlier get first claim on shared resources.

**Per-plugin overrides**

Each plugin accepts its own table. Values here win over profile defaults:

```toml
[plugins.audio]
buffer_size = 512
device = "auto"

[plugins.ui]
theme = "dark"
scale = 1.0
```

Anything you leave out falls back to the profile, then to the built-in defaults. You never need to restate the full configuration.

**Profiles**

Profiles are thin overlays. A `studio` profile might only change two values:

```toml
[profiles.studio]
buffer_size = 256
```

Select it with `profile = "studio"` in `[bundle]`. Keep profiles small — they are meant to swap behavior, not duplicate the whole file.

**Environment overrides**

For CI and shared machines, any key can be overridden with a `LANDR_` prefixed variable using underscores for nesting. `LANDR_PLUGINS_AUDIO_BUFFER_SIZE=1024` beats the file value. Environment wins over file, file wins over profile, profile wins over defaults. That order is fixed.

**Validation**

the bundle with `-check-config` to parse the file and print the resolved values without starting plugins. It exits non-zero on unknown keys, so it drops cleanly into a preflight step. Unknown keys are errors, not warnings — this catches typos before they silently do nothing.

**Reloading**

`-reload` re-reads `config.toml` and reapplies values that support live updates (theme, scale, buffer size). Structural changes like `order` require a full restart.

## Examples

the bundle package with a single entry script so every plugin loads from one manifest. Configuration stays in `config/bundle.toml`; the examples below change that file or pass overrides on the command line.

**Dry against the sample project**

```
./landr-bundle manifest config/bundle.toml project samples/demo dry ```

This parses the manifest, lists each plugin the bundle would load, and exits before touching project files. Use it to confirm the plugin order and dependency chain before a real.

**Full setup for a project**

```
./landr-bundle manifest config/bundle.toml project./my-project apply
```

The bundle resolves every plugin listed in the manifest, stages changes in a temporary directory, then writes them into the project. A summary prints the count of plugins loaded, files touched, and any plugin skipped for a missing requirement.

**Override a single plugin's settings**

```
./landr-bundle manifest config/bundle.toml project./my-project set renderer.quality=high set cache.enabled=false
```

Command-line overrides win over the manifest. Keep the manifest clean for shared defaults and push per-machine tweaks through `-set`.

**Batch multiple projects**

```
./landr-bundle manifest config/bundle.toml each projects/* apply log logs/batch.log
```

`-each` walks every project directory and applies the same manifest. Failures on one project don't stop the rest; each outcome lands in the log with a project prefix.

**Check the resolved manifest**

```
./landr-bundle manifest config/bundle.toml print-resolved
```

Prints the merged manifest, including defaults from the bundle profile and any `-set` values, so you can see exactly what the script will use.

**Roll back the last **

```
./landr-bundle project./my-project revert
```

The bundle keeps a per-project snapshot of the previous state. `-revert` restores it without re-reading the manifest, which helps when a plugin update misfires and you need the old layout back fast.

**Minimal manifest for a new setup**

```toml
[profile]
name = "default"

[plugins]
core = true
renderer = { enabled = true, quality = "medium" }
cache = { enabled = true, path = ".landr/cache" }
```

Point `-manifest` at any file shaped like this. Unknown keys fail loudly, so a typo in a plugin name stops the instead of silently loading the wrong entry.

## Troubleshooting

**Script but exits without output.** Check the interpreter version first — the bundle expects a recent runtime and will quietly bail on older ones. the main entry point with verbose logging enabled to surface suppressed errors; most silent failures trace back to a missing dependency path or a permissions mismatch on the config directory.

**Configuration values are ignored.** Precedence matters: environment variables override the config file, which overrides defaults. If your edits aren't taking effect, a stale variable is likely shadowing them. Dump the resolved settings at startup to confirm what the script actually sees before it acts.

**Plugin fails to load.** Verify the plugin directory layout matches the expected structure exactly — nested folders in the wrong place are the usual culprit. Confirm each plugin's manifest parses cleanly; a single malformed entry can abort the whole load sequence. Load plugins one at a time to isolate the offender.

**Permission denied errors on write operations.** The script writes logs and state files relative to its working directory. it from a location your user account owns, or point the output paths at a writable directory explicitly. Elevated prompts are a symptom, not a fix — resolve the path instead.

**Partial or interrupted leave inconsistent state.** The script is not fully idempotent across every stage. Clear the working state directory and rerun from a clean start rather than resuming mid-way. Keep a copy of your configuration before doing so.

**Unexpected behavior after updates.** Cached artifacts from a prior version can conflict with the current one. Purge the cache directory and let the script rebuild it. If the problem persists, compare your configuration against the defaults shipped with the current bundle — renamed or retired keys are common between versions.

**Logs aren't where you expect.** Output location depends on how the script was invoked. Check the configured log path first, then the working directory. Increase log verbosity through the standard flag before rerunning so the next failure carries enough detail to diagnose.

**Still stuck?** Reproduce the issue with the smallest possible configuration, capture the verbose log, and note your runtime version and platform. Most reports resolve once those three details are on the table.

## FAQ

**Does the bundle require any external services to?**
No. Once deployed, every plugin in the bundle operates fully offline. There is no telemetry, no license server call, and no background updater unless you explicitly point it at one.

**Can I the bundle alongside my existing setup?**
Yes, but expect collisions if the same plugin IDs already exist in your plugin path. The safer move is to isolate the bundle in its own profile directory, verify each plugin loads, then merge what you need into your main profile.

**What happens if a plugin fails to load after configuration changes?**
Check the bundle's log output first — most load failures are malformed config keys or an unsupported host version, not a broken script. Roll back to the last known-good config, then reapply changes one at a time so you can isolate the culprit.

**Is the bundle tied to a specific host version?**
It targets the current stable host release at build time. Newer host builds usually work, but plugin APIs shift between major versions, so pin your host version if stability matters more than new features.

**How do I keep configurations in sync across machines?**
Treat the config directory as the source of truth and version it with whatever tooling you already use. Avoid hand-editing on individual machines; drift is the most common cause of "it works on my box" reports.

**Can I trim the bundle and ship only the plugins I use?**
Absolutely. Remove unused plugin folders and their config entries together — leaving orphaned config blocks behind is the usual reason a trimmed bundle starts throwing warnings on startup.

**Does the bundle collect or send any data?**
No outbound connections are initiated by the bundle itself. If you add plugins from other sources later, audit those separately; the bundle's behavior says nothing about third-party additions.

**Where do I report a plugin that misbehaves?**
Reproduce it with a minimal config, capture the log excerpt, and include your host version and bundle version. A reproducible case with logs gets resolved far faster than a description alone.

**Is the bundle an accessible alternative to subscribing to individual plugins?**
It is a consolidated distribution — one setup covering the full plugin set, so you configure once instead of chasing each component separately. Convenience is the point; nothing about it changes how the plugins behave individually.

## Disclaimer

This bundle is provided as-is for evaluation and workflow automation purposes. It is an independent, community-assembled collection and is not affiliated with, endorsed by, or supported by the original software vendor. You are responsible for ensuring your use complies with the terms, licenses, and agreements that apply to any host application or service it interacts with.

The scripts and configuration here are meant to be read before they are. Review what each component does, test in a sandboxed or non-production environment first, and keep backups of any files, profiles, or settings the bundle touches. Behavior can vary across versions of the host application and across operating systems, so validate against your own setup rather than assuming parity with someone else's.

No warranty is offered, express or implied, including fitness for a particular purpose or non-infringement. The maintainers accept no liability for data loss, service disruption, account restrictions, or other damages arising from use or misuse of this bundle. Automation amplifies whatever you point it at — point it carefully.

This project is offered on an accessible, no-cost basis for personal and internal use. Redistribution, repackaging, or resale of the bundle under a different name is discouraged; if you build on it, credit the project and keep derivative notes transparent.

Nothing here is intended to bypass licensing, payment, or access controls of any third-party product. If a feature requires a valid entitlement from its vendor, obtain that entitlement through the vendor's own channels. This bundle only orchestrates the plugins and settings you are already permitted to use.

Version drift is real: plugin interfaces change, config schemas shift, and undocumented behaviors get patched out. Pin to a known-good release for anything you depend on, and re-test after host application updates. If something breaks silently, assume the environment changed before assuming the script is wrong.

Finally, treat credentials, tokens, and machine-specific paths as secrets. Do not commit them to shared repos, and scrub logs before posting them in issue reports.