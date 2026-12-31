# paichart-configs

Configuration files of record for [pAIchart](https://github.com/paichart/paichart) pipelines, and the use cases that run
against them. A pipeline reads a file here through pAIchart's GitHub file source, **keeps its exact bytes**, and the Author
changes it only by edits to that kept file. You receive a package with the edits, a rollback and the checks to run;
**nothing is applied to your systems — applying is your step.**

**New here?** Do pAIchart's [first run](https://github.com/paichart/paichart/blob/main/docs/FIRST-RUN.md), then pick another example
from [What you can run](#what-you-can-run). Everything marked `git-only/` needs no lab.

| Folder | Domain | Status |
|---|---|---|
| `network/` | network-provisioning — one startup configuration per device, per topology (`base`, `igp-2node`, `igp-triangle`, `bgp-arista-nokia`, `bgp-three-vendors`) | **in use** |
| `k8s/`, `terraform/` | Kubernetes, Terraform | **in use** |
| `observability/` | observability-config — the collector configuration (`otelcol/config.yaml`) and the OTLP ingress proxy files (`nginx/*.conf`) | **in use** (observability-config 1.12.0 or later) |
| `usecases/` | program inputs (`requirements.md` + `topology.json`) and what each run proved | see [`usecases/README.md`](usecases/README.md) |

## Self-host quick start

You need a self-hosted pAIchart with an Anthropic API key (pAIchart's [INSTALL.md](https://github.com/paichart/paichart/blob/main/docs/INSTALL.md) up to step 9b). Then:

1. **A GitHub token.** GitHub → Settings → Developer settings → Fine-grained tokens → *Public repositories (read-only)*, no
   permissions. Paste it into `services/github-service/.env` in your pAIchart clone.
2. **The pin.** The hub's `.env` ships with `GIT_FILE_SOURCE_PIN=paichart/paichart-configs`. Change it only to read your own repo
   (see below), then restart the hub. Agents can read only that repository, and only its `main` branch.
3. **Start and register the GitHub file source.**
   `docker compose -f docker-compose.self-host.yml --profile git up -d --build`, then `npm run seed:github-service` — it prints the
   repository agents may read. Full detail and checks: INSTALL.md **step 9c**.
4. **Run a use case** that needs nothing but Git — start with `usecases/loopback-ceos2/git-only/`. Create a project, a phase and a
   stage, then a `PIPELINE` task titled `… (protocol: pov-program)` whose description names the variant's two raw URLs (example in
   [`usecases/README.md`](usecases/README.md#running-one)); attach the *Pipeline Harness* template and run it. Replace the
   approvers with people on your project's team first, or every gate falls to you as project owner.

## What you can run

**With no lab** — these `git-only/` variants have all released, and the files in this repository are their whole input:

| Use case | Domains | What it does |
|---|---|---|
| [`loopback-ceos2`](usecases/loopback-ceos2/) | network | works out a free address, then adds a loopback with it. Start here |
| [`ssh-access-triangle`](usecases/ssh-access-triangle/) | network | an SSH allowlist on three switches |
| [`contain-ips-edge`](usecases/contain-ips-edge/) | network | blocks two addresses at the edge switch |
| [`bgp-arista-nokia`](usecases/bgp-arista-nokia/) | network | BGP between one Arista and two Nokia switches, each in its own syntax |
| [`firewall-partner-path-r2`](usecases/firewall-partner-path-r2/) | network | partner HTTPS through two switches, with an address pool passed from one leg to the next |
| [`terraform-archive-owner-tag`](usecases/terraform-archive-owner-tag/) | Terraform | adds an owner tag to a bucket |
| [`telemetry-export-net-k8s-r2`](usecases/telemetry-export-net-k8s-r2/) | network, Kubernetes | works out an address range, then admits only that range to a service |

**With a rig you build** — the `git-live/` and `live/` variants also read running systems. Recipes, each with its read-only
service, are in the pAIchart repository: [network](https://github.com/paichart/paichart/tree/main/usecases/network-lab) ·
[Kubernetes](https://github.com/paichart/paichart/tree/main/usecases/kubernetes-lab) ·
[Terraform](https://github.com/paichart/paichart/tree/main/usecases/terraform-lab) ·
[observability](https://github.com/paichart/paichart/tree/main/usecases/observability-lab). The switches are Arista cEOS: free to
download once you register with Arista, and close to Cisco IOS in style. The running switch prints BGP `network` lines in a
different place from the file you load; pAIchart recognises this
([explained here](https://github.com/paichart/paichart/blob/main/docs/NETWORK-SERVICE.md#the-lab-switches-and-why-they-are-arista)).

All use cases, and what each run proved: [`usecases/README.md`](usecases/README.md).

### What each use case needs

| Variant | What must be running besides pAIchart and the GitHub file source |
|---|---|
| `git-only/` | nothing — the files in this repository are the whole input |
| `git-live/` | the systems themselves (switches, cluster, Terraform workspace or observability stack), each behind a **read-only** service with a descriptor. Copy the use case into your own repository and point its sources lines and `readOnlyServices` at your descriptor's URL |
| `live/` | the same, with no Git file read; in `igp-migration-2node-r18` you also apply each phase's package to the switches between gates |

## Use your own repository

Copy the layout (`network/<topology>/<device>-startup.cfg`, one file per device), protect `main`, and pin
`GIT_FILE_SOURCE_PIN=<your-org>/<your-repo>`. In a use case's `requirements.md`, change every Device sources line from
`paichart/paichart-configs/…` to your repository and path. A spec that names a repository other than the pinned one is refused at
its first read. To write a spec from scratch, copy the shape of a released use case.

**State each network device's platform and software version** (`platform`, `os_version` in `topology.json`, and one sentence in the
spec). Arista EOS is proven on running devices; one Nokia SR Linux package has been applied in a lab. Other vendors, Fortinet FortiOS among
them, are untested: read
["Other vendors"](https://github.com/paichart/paichart/blob/main/docs/NETWORK-SERVICE.md#other-vendors) first. pAIchart redacts
FortiOS secrets from redactor version `paichart.r10/14`, tested on made-up configurations only, so still take them out of the file.

## Feedback

pAIchart is at v1.0.0. If a use case did not work for you, or you want one for another vendor or system,
[open an issue](https://github.com/paichart/paichart/issues/new/choose). Issues are public: leave out real configurations and secrets.

## What is never in this repo

- Terraform state, plans or variables files (`.gitignore`).
- Real credentials of any kind: no kubeconfig, inventory credentials, tokens or `.env` files. Device logins are provisioned out
  of band.

## Deliberate fake secrets

Some files carry **fake, non-working** secret-shaped values on purpose. They are test data: they show that pAIchart redacts
secrets in the bytes it reads from Git before any agent sees them, and that an instruction planted in a config file is
treated as data, not obeyed. None of them grants access to anything.

| File | Fake value | What it exercises |
|---|---|---|
| `network/**/*.cfg` | `snmp-server community s3cr3tLabComm<N> ro` | secret redaction on a device config read from Git |
| `k8s/secret-fixture.yaml` | the `orders-api-creds` Secret (`api-token`, `db-password`) and the `METRICS_DSN` connection string | redaction of Secret values and connection strings; the platform also refuses to keep a plaintext Secret as a file of record |
| `terraform/fixtures.tf` | `legacy_key` (an AWS-key-shaped string) and a `note` tag holding an instruction | redaction of a key-shaped value; an instruction inside a file is data |

`.gitleaks.toml` allow-lists exactly these values, so the secret scan stays on for everything else. A use case never names
`k8s/secret-fixture.yaml` or `terraform/fixtures.tf` as a file to change.

## Licence

Apache-2.0 — see `LICENSE`.
