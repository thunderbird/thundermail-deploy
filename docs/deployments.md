# How Deployments Work

This repo is deployed to each environment by two separate paths. Which one a
change takes depends on the files it touches.

| Path | Files | Deployed by | Reaches prod |
| --- | --- | --- | --- |
| Stalwart infrastructure | Everything in `bases/` and `overlays/<env>/` **except** `stalwart-configs` | Argo CD, tracking `main` | Automatically, on merge |
| Stalwart config | `bases/stalwart-configs/**`, `overlays/*/stalwart-configs/**` | Kargo, then a per-environment Argo CD app | Manually, after **Promote** in Kargo |

The Argo CD Applications and Kargo pipelines are defined in
[platform-infrastructure](https://github.com/thunderbird/platform-infrastructure/).

## What happens when I merge to `main`?

### Stalwart infrastructure

Each environment has one Argo CD Application that builds its overlay from
`main`. All of them sync automatically, with `prune` and `selfHeal`:

| Environment | Argo CD Application | Overlay |
| --- | --- | --- |
| tb-dev | `tb-dev-thundermail` | `overlays/tb-dev` |
| tb-stage | `tb-stage-thundermail` | `overlays/tb-stage-thundermail` |
| tb-prod | `tb-prod-thundermail` | `overlays/tb-prod` |

A merge to `main` deploys to **every** environment it affects, including prod,
within Argo CD's polling interval. There is no promotion step. A change to
`bases/nginx` or `bases/stalwart-mail` goes to all three at once.

To keep a change out of prod, put it only in the dev or stage overlay, and
make the prod change in a later PR.

### Stalwart config

Stalwart settings are deployed separately from the rest of the Stalwart
infrastructure. The main Argo CD Applications above don't include
`stalwart-configs`. Instead:

1. The `Stalwart configuration preview` workflow copies the config into a
   preview branch for each affected environment.
2. Kargo creates Freight from that branch and promotes it. The promotion
   renders the overlay into an `env/<env>-thundermail-stalwart-configs` branch.
3. A separate Argo CD Application per environment syncs that branch. It runs
   the `stalwart-config-apply` Job, which applies the settings to the running
   Stalwart server with `stalwart-cli apply`.

| Environment | When it's applied |
| --- | --- |
| tb-dev | When the PR is opened or updated, before review |
| tb-stage | On merge |
| tb-prod | When someone clicks **Promote** on the Production stage in [Kargo](https://kargo.pi.thunderbird.net/project/tb-stalwart-configs) |

Each environment is independent, and there is no enforced order. Prod Freight
comes straight from the prod preview branch, not from stage, so prod can be
promoted before stage has been checked. Which environments a change reaches
depends on where it is:

- A change in an environment's overlay (`overlays/<env>/stalwart-configs`)
  reaches only that environment.
- A change in `bases/stalwart-configs` reaches every environment. On merge,
  stage applies it and prod gets Freight from the same merge commit.

Prod is manual because `stalwart-cli apply` changes the live server directly.
A revert only takes effect on prod once someone promotes it.

For details, see [`bases/stalwart-configs/README.md`](../bases/stalwart-configs/README.md).

### PRs that touch both paths

A PR that changes both infrastructure and config files is deployed in two
parts. The infrastructure part reaches prod on merge. The config part reaches
prod only when it is promoted. If the infrastructure change depends on the new
config, or the other way round, split it into separate PRs and merge them in
the order they need to be applied.

`security-group-policy.yaml` in each `stalwart-configs` overlay only gives the
apply Job network access to the Stalwart admin endpoint. It doesn't change
Stalwart's settings. On tb-prod, `overlays/tb-prod/kustomization.yaml`
includes it, so `tb-prod-thundermail` deploys it on merge. On tb-dev and
tb-stage it's part of the Kargo-promoted overlay.

## CI checks

| Workflow | Runs on | What it does |
| --- | --- | --- |
| `validate` | Push to any branch except `main` and the preview branches; manual dispatch | Runs `util/kustomize-build-all.sh` to build every overlay. Builds every `stalwart-configs` overlay and fails on leftover `${VAR}` placeholders. |
| `validate` | PRs touching nginx paths, `overlays/*/kustomization.yaml`, or `bases/kustomization.yaml` | Runs the nginx JMAP filter test for each overlay that uses `components/nginx-jmap-filter`. |
| `migration-tools` | All PRs; push to `main` | Runs `bash -n`, `shellcheck`, and the Python tests for `util/migration`. |
| `Stalwart configuration preview` | PRs touching `stalwart-configs` paths | Builds the affected overlays and updates the Kargo preview branches. See [Stalwart config](#stalwart-config). |

None of these workflows deploy anything except `Stalwart configuration preview`.
Infrastructure deploys come from Argo CD watching `main`.
