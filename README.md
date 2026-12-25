<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Iris: one front door for your apps, an application layer for Kubernetes.">

[![CI](https://github.com/zyvorai/iris/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/iris/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/iris?label=release&color=0071e3)](https://github.com/zyvorai/iris/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](docs/README.md) &nbsp;·&nbsp; [API](docs/api.md) &nbsp;·&nbsp; [Feature guide](docs/iris-customer-feature-guide.md)

</div>

<p align="center"><b>Stop port-forwarding. Every tool in the cluster gets a door.</b></p>

Iris discovers the dashboards, APIs and internal tools running in a Kubernetes cluster and gives users a permanent front door to open them without `kubectl port-forward`.

## Quickstart

Install the published chart from GHCR. Set the image tags: the chart's default tag is not published.

```bash
helm install iris oci://ghcr.io/zyvorai/charts/iris \
  --version 0.2.4 \
  --namespace iris-system --create-namespace \
  --set controller.publicBaseUrl=https://<node-ip>:31847 \
  --set image.controller.tag=0.2.4 \
  --set image.server.tag=0.2.4
```

Or build from source and use the local chart. The pods use local images named `iris-controller` and `iris-server`; `./scripts/deploy-remote.sh <host> <user>` builds them on a k3s host and installs.

```bash
git clone https://github.com/zyvorai/iris.git && cd iris
./scripts/deploy-remote.sh <host> <user>
```

`./scripts/smoke-test.sh` checks a locally built server: it seeds demo data, exercises the API and gateway, then stops it.

Zyra AI works without a key (rule-based fallback). To use a model, export `IRIS_LLM_API_URL` and `IRIS_LLM_API_KEY` before deploying, or run `./scripts/setup-ollama-remote.sh <host> <user>`.

## What you get

<table>
<tr>
<td width="33%" valign="top">

**App catalog**

A living catalog of what runs in the cluster, with one-click launch.

</td>
<td width="33%" valign="top">

**Permanent URLs**

A gateway front door to each workload, instead of port-forwarding.

</td>
<td width="33%" valign="top">

**Continuous discovery**

A Go controller scans across namespaces and is annotation-aware. [Annotations](docs/annotations.md)

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Zyra AI**

Fleet insight, natural-language Spotlight search and diagnosis flows. [UI and Zyra AI](docs/ui.md)

</td>
<td width="33%" valign="top">

**Web launchpad**

A React UI served by a Rust API and gateway.

</td>
<td width="33%" valign="top">

**Helm install**

Chart in `charts/iris/`; an optional [Gateway API front door](docs/zyvor-stack.md).

</td>
</tr>
</table>

## How it works

```mermaid
flowchart BT
  Apps[Applications in cluster]
  Iris[Iris Gateway]
  K8s[Kubernetes]
  Apps --> Iris --> K8s
```

The controller and CLI are in `controller/` and `cmd/`, the API and gateway in `crates/`, the UI in `ui/`. [Architecture](docs/architecture.md)

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/install.md) · [Customer manual](docs/customer/README.md) · [Feature guide (PDF)](docs/iris-customer-feature-guide.pdf) |
| Build | [Development](docs/development.md) · [API](docs/api.md) · [Architecture](docs/architecture.md) |
| Background | [User stories](docs/USER_STORIES.md) · [Full product deep dive](docs/FULL_README_LEGACY.md) · [Zyvor stack](docs/zyvor-stack.md) |
| Project | [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Code of Conduct](CODE_OF_CONDUCT.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
