# SilverFile

SilverFile helps a reviewer trace a draft 2025 Form 1040-SR back to the interview answers, W-2 images and calculations behind it. If a source changes, the previous checks expire and the reviewer must resolve the issue before exporting a new draft.

[Watch the recorded demo](demo/demo_video.mp4) · [Try the offline demo](#offline-demo) · [Explore the workflow](#workflow) · [Team contributions](#team-contributions)

**Classroom prototype for synthetic data only.** SilverFile runs locally for one operator. It provides no tax advice and never files a return.

![SilverFile case workspace with two cases needing attention and two drafts ready](docs/images/workspace.png)

## What happens when an answer changes?

The [correction scenario](demo/eval_case_2.md) starts with a misrecorded interview answer. The taxpayer was marked as wanting to itemize, which is outside the prototype’s scope.

1. **Pause.** The rules check flags the answer. LangGraph saves the case and stops before export.
2. **Verify.** Staff check the source. If the answer is accurate, they stop the case. For a confirmed entry mistake, they record the correction, their name and the reason.
3. **Recheck.** SilverFile retains the old answer in history and reruns the affected steps. A stale calculation or an unresolved finding blocks the PDF.
4. **Inspect.** Once checks pass, the reviewer can inspect individual amounts and download a four-page draft with an embedded JSON audit record.

<details>
<summary>View the correction and draft screens from the recording</summary>

**Review & actions** keeps the saved answer and proposed change visible together.

![Paused case with the intake answer selector, staff name and reason fields](docs/images/review.png)

**Draft & evidence** shows the export controls on a separate reviewed case.

![Draft download button and computed return with recorded evidence](docs/images/draft.png)

</details>

## Offline demo

With Docker running, use the following commands from a terminal. The first build downloads dependencies. The demo then runs without network access or API credentials.

```sh
git clone https://github.com/DhruvRawat418/SilverFile_taxsystem.git
cd SilverFile_taxsystem
docker compose build
docker run --rm --network none silverfile:local python run.py --synthetic-hitl-demo
```

The demo uses the actual LangGraph supervisor, local MCP calculation tools and deterministic audit replay. Fixtures supply intake, extraction, rules and model review. A test driver answers the review prompt automatically. This path skips OCR, external models, the dashboard and PDF export.

| Output field | Expected result |
|---|---|
| `human_interrupt_resumed` | `true` |
| `computation_tool_calls` | `40` |
| `audit_checks` | `40` |
| `status` | `ready_for_human_review` |
| `filed` | `false` |

Use `--synthetic-demo` instead to run without the pause. Add `--task-plan` to inspect individual steps. With the [Python 3.12 environment](README_TEAM.md) installed, run `python run.py --synthetic-hitl-demo` directly.

## Interactive dashboard

After the build, run `docker compose up -d --wait --wait-timeout 90` and open [localhost:8501](http://localhost:8501). Start with the [clean case](demo/eval_case_1.md) or [review a correction](demo/eval_case_2.md). Live review requires an OpenAI key in **Model settings**, sends review data to the provider and may incur charges.

The dashboard has no staff login. Keep it on localhost. Use `docker compose down` to stop it and retain saved cases in the Docker volume.

[Docker setup](README_Docker.md) · [Troubleshooting](docs/DOCKER_QUICKSTART.md) · [Replacing a W-2](docs/DOCUMENT_EDITOR.md)

## Workflow

```mermaid
flowchart TD
    A[Saved interview and W-2 images] --> B[Parallel document extraction]
    B --> C[Merge evidence and check rules]
    C -->|In scope| D[MCP calculations]
    D --> E[Deterministic audit replay]
    E --> F[Model review]
    C -->|Needs clarification| G[Staff review]
    F -->|Unresolved issue| G
    G -->|Confirmed correction| A
    G -->|Stop| H[Export blocked]
    F -->|Current checks pass| I[Draft PDF and audit JSON]
```

The [LangGraph supervisor](src/integration/graph.py) coordinates the workers and limits retries. Only document extraction runs in parallel. The [exporter](pdf_export.py) checks that the review evidence belongs to the current revision before creating the draft.

[Full routing diagram](docs/WORKFLOW.md) · [Guardrails and scope](docs/GUARDRAILS.md) · [PDF export tests](tests/integration/test_pdf_export.py)

## How much history does the reviewer need?

In the team’s October 2026 experiment, the same model reviewed ten synthetic W-2 variants in the same order under two strategies. Sending current evidence with a bounded summary of prior reviews reduced total input tokens by **81.61%**.

| Review context | Total input tokens across 10 calls |
|---|---:|
| Full history | 1,586,486 |
| Selective recall | 291,696 |

All 20 responses reported zero findings. This small experiment measures token usage. It cannot establish equivalent error detection or dollar savings.

[Experiment design](docs/metrics.md) · [Raw provider counts](docs/context-metrics-ten-documents-live.json) · [Integration test record](docs/FINAL_INTEGRATION_2026-10-30.md)

## Run the offline checks

```sh
docker run --rm --network none silverfile:local python -m pytest tests -q
docker run --rm --network none silverfile:local python -m demo.run_guardrails --json
```

## Team contributions

**Dhruv Rawat** integrated the [workflow, dashboard and PDF export](https://github.com/DhruvRawat418/SilverFile_taxsystem/commit/9c127057390d88babc8ab0b1eefec02e8b60a47b), [connected the task board and verified the release](https://github.com/DhruvRawat418/SilverFile_taxsystem/commit/48d6c1947ff69f694da6027a47015abb0c847a27), and [fixed the review retry flow](https://github.com/DhruvRawat418/SilverFile_taxsystem/commit/e2a9619b1406913078789ff998350188fb3b9ea1).

Hanna developed intake and memory, Xinrui handled extraction and task division, Jijuan worked on rules and guardrails, Xiaolong developed computation and Docker packaging, and Yong contributed audit, security, dashboard features and document editing.

[Integration handoff](docs/ORCHESTRATION_DASHBOARD_HANDOFF.md) · [AI-use disclosure](docs/AI_DISCLOSURE.md) · [Course submission checklist](docs/SUBMISSION_CHECKLIST.md)
