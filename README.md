# Log10x

Lower your Splunk, Datadog, Elastic, CloudWatch or ClickHouse log bill and keep every line. This plugin lets your coding agent see what each log pattern costs and choose where logs go. Log data never reaches log10x.

## Install

Claude Code:

```
/plugin marketplace add log-10x/log10x-plugin
/plugin install log10x@log10x
```

Codex:

```
codex plugin marketplace add log-10x/log10x-plugin
codex plugin add log10x@log10x
```

Gemini CLI:

```
gemini extensions install https://github.com/log-10x/log10x-plugin
```

Cursor and Grok install it from their own marketplaces.

Then ask the agent: "Which log patterns cost the most?"

The server starts read-only on a public demo dataset, with nothing to configure.

## What it can do on each platform

The 10x engine runs beside the log forwarder you already have, or in serverless on AWS and Azure.

| Platform | Compact (lossless, in place) | Tier down (the platform's own cheaper tier) | Offload to your S3 |
|---|---|---|---|
| Splunk | 10x Splunk app expands at search time | | yes |
| Elasticsearch, self-managed | 10x plugin expands at query time | frozen tier | yes |
| OpenSearch | 10x plugin expands at query time | | yes |
| Elastic Serverless | | cost-efficient tier | yes |
| Datadog | | Flex Logs | yes |
| CloudWatch | | Infrequent Access | yes |
| Azure Monitor | | Basic tier | yes |
| Coralogix | | Monitoring tier | yes |
| ClickHouse, New Relic, Google Cloud, Dynatrace, Sumo Logic, Loki, LogScale, VictoriaLogs | | | yes |

## What it installs

The plugin installs the [Log10x MCP server](https://github.com/log-10x/log10x-mcp) (npm package [`log10x-mcp`](https://www.npmjs.com/package/log10x-mcp), MIT). The server runs on the agent's machine over stdio, started with `npx` and pinned to one release. [Documentation](https://doc.log10x.com/apps/mcp/)

## With an account

Ask the agent to sign in. It calls `log10x_signin_start`, the browser opens a sign-in page, and `log10x_signin_complete` saves the key to `~/.log10x/credentials`. Setting `LOG10X_API_KEY` in the environment works too.

## Network endpoints

No log data reaches log10x.

| Host | When it is called | What it receives |
|---|---|---|
| `prometheus.log10x.com` | Every metrics query | PromQL queries over per-pattern metrics, with the account key or the public demo key |
| `api.log10x.com` | Sign-in and licence checks | The sign-in token and licence requests |
| `auth.log10x.com` | Sign-in | The device sign-in request |
| `dl.log10x.com` | Never, in this plugin | The server can fetch tool descriptions from here; the plugin turns that off with `LOG10X_MANIFEST_DISABLED=1`, so the descriptions that run are the ones in the pinned release |

The server also calls endpoints the user configures, such as a SIEM's API or a Kubernetes cluster. Usage telemetry is off unless `LOG10X_API_KEY` and `PROMETHEUS_REMOTE_WRITE_URL` (or `LOG10X_TELEMETRY_URL`) are both set.

## Local commands

Some tools run command-line programs that are already installed:

- the 10x engine (`tenx`, or its Docker image with `LOG10X_TENX_MODE=docker`) to name sample lines locally; the lines never leave the machine
- `kubectl` and `aws` to read cluster and account state during discovery
- `kubectl` to write the engine's policy ConfigMap, or `gh` to open a policy pull request, only with an account, only when the agent asks to apply, and subject to the client's approval prompt
- the system browser, for sign-in

`LOG10X_MCP_READ_ONLY=1` blocks the policy writes, the account changes and sign-in.

## License

MIT. See [LICENSE](LICENSE).
