# Develop

This page covers the local loop: the test suites and the command line. The app itself runs only as
deployed. The graph is private to the stack's VPC, so a laptop cannot reach it, and the sample has
no local server.

## Contents

* [Change, test, deploy](#change-test-deploy)
* [The command line](#the-command-line)
* [Python extras](#python-extras)
* [Tests](#tests)
* [Dependencies](#dependencies)
* [Where the code is](#where-the-code-is)

## Change, test, deploy

```bash
make setup        # backend/.venv (uv, the dev and agent extras), npm ci in infra/ and web/
make test         # offline: pytest and ruff, the CDK assertions with cdk-nag, the web tests, type-check and build
make build && (cd infra && npx cdk deploy)    # build the site, then deploy the stack again
```

`make test` runs without AWS: a fake Bedrock client, an in-memory graph and a stand-in embedder.
`npx cdk deploy` in `infra/` builds the Lambda and agent zips itself.

## The command line

`backend/.venv/bin/ontology-rag` has three commands. None of them needs the graph.

* `synth` regenerates the AnyCompany Apparel data set (`ontologies/fashion/datasets/anycompany-apparel/`) from
  `backend/src/ontology_rag/synth.py`. `make sample-data` runs it.
* `check-models` sends every Bedrock model the sample uses one small request. It exits with 1 when
  one of them fails. Run it before a deploy, with the deploy's credentials and `AWS_REGION`.
* `network-cleanup` reports the VPC a destroyed stack left, and with `--delete` deletes it.
  `make network-cleanup` runs it (see [deploy.md](deploy.md#cleanup)).

## Python extras

| Extra | What it adds |
|---|---|
| `dev` | pytest and ruff |
| `agent` | the Amazon Neptune MCP server the query agent starts |
| `lake` | PyIceberg and PyArrow, for the Iceberg write of tab 6's trends method 2; deployed, the lake agent's runtime runs it |

`make setup` installs `dev` and `agent`. [backend/README.md](../backend/README.md) has the package's
own commands and how to regenerate the pinned requirement files.

## Tests

`make test` runs the backend's pytest suite and ruff, the CDK assertions (with cdk-nag) and the web
tests, then type-checks and builds the site. On GitHub,
[.github/workflows/ci.yml](../.github/workflows/ci.yml) runs `make setup` and `make test` on every
pull request to `main` and every push to `main`, with uv 0.12.22, Python 3.14 and Node.js 26. A pull
request merges only when its `test` check passes.

## Dependencies

The manifests name the oldest version of each package the sample is tested with, not an exact one:
`^` ranges in `infra/package.json` and `web/package.json` (any later release of the same major
version) and `>=` minimums in `backend/pyproject.toml` and the three `requirements.in` files. The
lock files record the set the tests last passed with: `package-lock.json` in `infra/` and `web/`,
which `make setup` installs with `npm ci`, and the three hashed `requirements.txt` files the Lambda
and agent zips are built from.

To take the newest versions the ranges allow, run `npm update` in `infra/` and `web/`, regenerate the
three requirement files with `--upgrade` ([backend/README.md](../backend/README.md) has the
commands and the audit command), then run `make test`. A new major version (TypeScript 6, Vite 8)
is a change of its own, made and tested separately.

On GitHub, Dependabot takes the npm and CI part once a month
([.github/dependabot.yml](../.github/dependabot.yml)): one pull request each for `infra/`, `web/`
and the actions of the CI workflow, updating the lock files within the ranges and taking a release
once it is a week old. Its security updates for Dependabot alerts arrive as before.

These constraints stay, each for a compatibility reason:

| Constraint | Where | Why |
|---|---|---|
| boto3 1.43 or later | `backend/pyproject.toml`, the `.in` files | the `s3vectors` client of tab 3 |
| aws-cdk-lib 2.276 or later | `infra/package.json` | the first release that knows Python 3.15, the runtime of the Lambda functions |
| aws-opentelemetry-distro 0.23 or later | the two agents' `.in` files | the first release that pins the OpenTelemetry fix for CVE-2026-126360 |
| awslabs.s3-tables-mcp-server 0.1 releases | `agentcore-lake/requirements.in`, `lake_agent.py` | `lake_overrides.txt` replaces the exact pins of this release line |
| `lake_overrides.txt` | the lake agent | the S3 Tables MCP server pins versions without Linux arm64 or Python 3.14 wheels, and sqlparse 0.6.0 with a known advisory (GHSA-xmww-55xg-h3vc) |
| MCP SDK version 2 | `lake_overrides.txt` | the version the S3 Tables MCP server is written for |
| glob 14.0.6 and minimatch 11.0.10 or later | `overrides` in `infra/package.json` | jest 30.5 asks for releases with known advisories (GHSA-qxr8-q827-836c and others); the overrides can go once jest asks for fixed ones |

## Where the code is

| Folder | What it holds |
|---|---|
| `backend/src/ontology_rag/` | The API, the pipeline steps, retrieval, the two agents, the CLI. [architecture.md](architecture.md#backend-package-backend) lists every module |
| `backend/agentcore/`, `backend/agentcore-lake/` | The entry points of the two agent runtimes |
| `infra/lib/` | The CDK stack (`multimodal-ai-knowledge-graph-stack.ts`) and its parts: `agents`, `auth`, `bundling`, `context`, `function-logging`, `guardrail`, `models`, `nag`, `network` |
| `web/src/components/arch/` | The "How it works" panel every tab shares. A panel is a `Def`: its steps, texts and diagram geometry |
| `web/src/components/shared/` | The model catalog, the remembered choices, the elapsed-time ticker and the agent trace |
| `web/src/components/<tab>/` | One folder per tab: `setup`, `studio`, `pipeline`, `graph`, `query`, `retriever`, `payoff`, `lenses`; `tree` holds the SVG camera and helpers that tabs 2, 3 and 5 share |
