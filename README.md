# The AI Threat Index

**The exposed AI and build surface of the software everyone depends on. Measurements, not verdicts.**

Modern software stands on a small set of packages that almost everything else
imports. This index scans those packages — the actual published source, fetched
from the public registries — and reports the surface that matters to a security
review:

- **AI surface** — agent-SDK imports, model endpoints, and places where model
  output can reach something that executes.
- **Build surface** — files that run code on install, and build files that
  fetch remote content at build time (the xz-class entry route).
- **Committed credential-format matches** — strings matching documented vendor
  key formats. The scanner only ever emits redacted values (first characters
  plus length); this repository publishes **counts only**.
- **AI Bill of Materials** — which model providers, if any, each package's
  code can talk to.

## The method is the workflow

Every number here is produced by [the scan workflow](.github/workflows/scan.yml)
in this repository, running on GitHub-hosted runners with the
[publicly downloadable CodeDelta engine](https://github.com/code-delta-app/releases).
There is no private pipeline: the package list is `packages.csv`, the run logs
are public, and re-running the workflow reproduces the table below. Findings
are pointers for review, not verdicts — a flagged file is a place to look,
never an accusation.

## Disclosure

If a scan surfaces a credential-format match or a finding that could aid an
attacker against a specific package, the maintainers are notified privately
first; this repository publishes aggregate counts and nothing identifying
until the finding is resolved.

## Results

<!-- RESULTS:BEGIN -->
**Credential-format matches across the index: 0** — every one individually inspected (see reviewed.json): all are deliberate, documented fixtures — example keys, x'd placeholders, test material, and one detector's own patterns. Findings not yet reviewed would show "under disclosure" with identification withheld until maintainers are notified — see Disclosure.

| Ecosystem | Package | Files scanned | Flagged files | AI providers | Credential-format matches | Install hooks | Build fetchers |
|---|---|---|---|---|---|---|---|
| npm | _ai-sdk_provider | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _aws-sdk_credential-provider-login | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _aws-sdk_nested-clients | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _aws_lambda-invoke-store | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _babel_helper-globals | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _capcut_jianying-mcp | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _eslint_config-helpers | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _exodus_bytes | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _img_colour | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _inquirer_ansi | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _isaacs_nonrecursive-glob-match | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _jridgewell_remapping | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _opentelemetry_sdk-trace | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _pnpm_exe.linux-x64 | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_primitive | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-arrow | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-collection | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-compose-refs | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-context | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-dialog | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-direction | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-dismissable-layer | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-focus-guards | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-focus-scope | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-id | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-popper | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-portal | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-presence | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-primitive | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-roving-focus | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-slot | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-tabs | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-callback-ref | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-controllable-state | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-effect-event | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-is-hydrated | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-layout-effect | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-rect | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-use-size | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_react-visually-hidden | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _radix-ui_rect | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _rolldown_pluginutils | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _tailwindcss_node | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _typescript-eslint_project-service | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | _typescript-eslint_tsconfig-utils | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | napi-postinstall | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | obug | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | unrs-resolver | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | use-sync-external-store | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| npm | wsl-utils | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | agent-client-protocol | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | ast-serialize | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | backports.zstd | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | claude-agent-sdk | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | ddtrace-internal | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | fastar | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | fastmcp-slim | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | flask-cors | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | genai-prices | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | google-crc32c | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | griffelib | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | httpcore2 | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | httpx2 | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | ipython-pygments-lexers | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | langchain-protocol | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | langgraph-prebuilt | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | lazy-importer | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | librt | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | llama-cloud-services | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | mcp-types | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | meteorjson | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | nest-asyncio2 | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | opentelemetry-exporter-http-transport | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | opentelemetry-exporter-otlp-common | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | polars-runtime-32 | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | py-key-value-aio | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | python-discovery | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | rfc3987-syntax | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | strands-agents | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | ty | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | typing-inspection | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | uncalled-for | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
| pypi | uv-build | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; | &mdash; |
<!-- RESULTS:END -->

---

Produced with [CodeDelta](https://codedelta.app) — deterministic code churn
measurement and AI threat detection. The detection methods, limits included,
are documented at [codedelta.app](https://codedelta.app/ai-agent-dangers.html).
