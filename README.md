# agentevals-scorer

The scorer scores each completed [agentevals](https://github.com/agentevals-dev/agentevals)
session of a gated agent against a golden EvalSet. It sends each verdict to a
[kworkflow](https://github.com/kworkflow-dev/kworkflow) EventSource as a CloudEvent, so a
workflow can gate on an agent step's score without trusting a model to report it.

The example
[`examples/agentevals-regression`](https://github.com/kworkflow-dev/kworkflow/tree/main/examples/agentevals-regression)
in kworkflow deploys the scorer with a scheduled regression workflow. It covers the
Deployment, RBAC, NetworkPolicy, goldens and what a run does with a verdict.

## How it scores

The scorer reads a list of gates from a JSON file. Each gate names an agent, a golden
EvalSet and a threshold for each agentevals metric. Every 5 seconds the scorer lists
agentevals' sessions. It scores each session of a gated agent once, after agentevals marks
it complete:

1. It exports the session with `GET /api/streaming/sessions/<id>/otlp` and streams the
   export, with the golden from the EvalSets directory, into `POST /api/evaluate/json`. Each
   threshold becomes the `threshold` of one agentevals metric. An export over
   `-max-export` fails the scoring.
2. It sends the verdict to the EventSource at `-events-url` as a CloudEvent of type
   `agentevals.verdict` from source `agentevals-scorer`, with the ID `<session>/<evalSet>`,
   the session as the subject, and the data below. It authenticates with the token in
   `-token-file`, which it reads again for each verdict.

```json
{
  "session_id": "7f3e2a9c-0d41-4c8e-9b6a-2f5d1e8c4a10",
  "agent": "kagent/cluster-check",
  "eval_set": "cluster-check",
  "thresholds": {"tool_trajectory_avg_score": 1},
  "passed": false,
  "scores": {"tool_trajectory_avg_score": 0},
  "details": {"tool_trajectory_avg_score": {"status": "FAILED", "threshold": 1}}
}
```

`passed` is true only when agentevals scored every metric in `thresholds` and each result
for it passed with a score at or above the threshold. These all fail the verdict: a metric
agentevals couldn't score or left out, a metric with any failed result, a passed result
without a score or below the threshold, and an error that stopped every metric. When scoring
fails, the scorer still sends a verdict, with `passed: false` and the reason in `error`.

The scorer scores one session at a time. When the events endpoint refuses a verdict, the
scorer keeps it and sends it again on the next poll. On its first successful poll, the
scorer marks every complete session agentevals holds as done, so a restart doesn't score
them again. A session that completed while no scorer ran gets no verdict, and neither does a
session whose verdict was still unsent at the restart.

The scorer logs JSON lines to standard output. It logs every verdict as `scored session`
with the session, the eval set, `passed`, the scores and any error, and a refused send as
`verdict not delivered`.

## Gates

The gates file is a JSON list:

```json
[{"agent": "kagent/cluster-check", "evalSet": "cluster-check", "thresholds": {"tool_trajectory_avg_score": 1.0}}]
```

- `agent` is the agent's namespace and name, as kagent reports it in the session's
  `gen_ai.main_agent.id`. The scorer scores that agent's sessions, whatever started them.
- `evalSet` names the golden, `<evalSet>.json` in the EvalSets directory, in Google ADK's
  EvalSet JSON.
- `thresholds` maps each agentevals metric to its lowest passing score, from 0 to 1.

The scorer reads its gates when it starts, so restart it after a change.

## Flags

| Flag | Default | Meaning |
|---|---|---|
| `-agentevals-url` | `http://agentevals.agentevals.svc.cluster.local:8001` | agentevals' REST API |
| `-events-url` | none, required | The kworkflow direct EventSource that receives verdicts, such as `http://kworkflow-server.kworkflow.svc:8080/v1/events/kagent/agentevals-verdicts` |
| `-token-file` | `/var/run/secrets/kworkflow/token` | The projected ServiceAccount token sent to the EventSource |
| `-gates` | `/etc/scorer/gates.json` | The gates file |
| `-eval-sets` | `/eval-sets` | The directory of golden EvalSets |
| `-poll` | `5s` | How often to list agentevals' sessions |
| `-max-export` | `33554432` (32 MiB) | The largest session export, in bytes, the scorer sends to agentevals |

## Image

Every push to `main` publishes `ghcr.io/kworkflow-dev/agentevals-scorer` for `linux/amd64`
and `linux/arm64`, tagged `sha-<commit>` and `main`. Pin a release version instead.

[release-please](https://github.com/googleapis/release-please) keeps a release PR open from
the Conventional Commits on `main`. Merging it tags `v<version>`, creates a GitHub Release,
and tags that commit's image `<version>`. A weekly job scans the latest release's image with
Trivy.

The image runs as a non-root user on a distroless base. To build your own:

```sh
docker build -t registry.example.com/agentevals-scorer:v1 .
```

## Develop

The scorer uses only the Go standard library.

```sh
gofmt -l .
go vet ./...
go test -race ./...
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
