<div align="center">

# KubePACS

**Performant, highly available, and cost-efficient spot instances for Kubernetes**

[![Paper: Middleware '26](https://img.shields.io/badge/Middleware%20%2726-10.1145%2F3801927.3810468-0A66C2)](https://doi.org/10.1145/3801927.3810468)
[![arXiv](https://img.shields.io/badge/arXiv-2604.24027-b31b1b)](https://arxiv.org/abs/2604.24027)
[![Artifact Evaluated](https://img.shields.io/badge/ACM%20Artifacts-Available%20%C2%B7%20Functional%20%C2%B7%20Reproduced-2E7D32)](#reproducing-the-paper)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green)](LICENSE)
[![Helm chart](https://img.shields.io/badge/Helm%20chart-1.8.1-0F1689)](charts/README.md)
[![Website](https://img.shields.io/badge/Website-kubepacs.ddps.cloud-0ea5e9)](https://kubepacs.ddps.cloud/)

[Paper](https://doi.org/10.1145/3801927.3810468) ·
[Website](https://kubepacs.ddps.cloud/) ·
[Quick Start](#quick-start) ·
[Reproduce the Paper](#reproducing-the-paper) ·
[Cite](#citation)

</div>

KubePACS is a Kubernetes-native spot-instance provisioning system. It builds
node pools that are optimized for both **cost and performance** while keeping
**availability** high, and it plugs into the
[Karpenter](https://karpenter.sh/) node autoscaler so that instance-type
selection and node scaling are decided together in a standard provisioning
workflow.

In the evaluation of our Middleware '26 paper, KubePACS achieves on average
55.09% and up to 81.06% higher performance per dollar than Karpenter,
SpotVerse, and SpotKube.

## Why KubePACS

Existing spot provisioners pick nodes from spot prices and minimum resource
requests. That leaves three gaps, which KubePACS addresses:

- **Performance heterogeneity.** Instance types with the same vCPU and memory
  differ widely in real compute power. KubePACS scores candidates with
  benchmark results (CoreMark) instead of nominal resources alone.
- **Cluster-scale availability.** Single-node placement scores say little
  about launching many nodes at once. KubePACS uses the multi-node Spot
  Placement Score (SPS) to bound how many instances it requests per
  instance type and availability zone.
- **Workload awareness.** Network- and disk-intensive workloads benefit from
  specialized instances. KubePACS scales performance scores by a workload
  preference (`default`, `network`, `disk`, or `disk_network`).

## How It Works

```mermaid
flowchart LR
    subgraph data["Cloud datasets"]
        price["Spot prices"]
        bench["Benchmark scores"]
        sps["Multi-node SPS"]
    end

    subgraph optimizer["KubePACS optimizer"]
        pre["1 · Metric<br/>preprocessor"]
        ilp["2 · ILP node<br/>selection"]
        gss["3 · Golden Section<br/>Search"]
        pre --> ilp
        ilp <-->|"α"| gss
    end

    pods["Pending pods"] --> karpenter["Karpenter controller<br/>(KubePACS-enabled NodePool)"]
    karpenter -->|"pod count, CPU, memory"| pre
    data --> pre
    ilp -->|"instance types, zones, counts"| karpenter
    karpenter --> nodes["Spot nodes"]
```

1. **Metric preprocessor** merges spot prices, benchmark scores, and
   multi-node SPS, and applies the workload-specific performance scaling.
2. **ILP node selection** formulates node-pool construction as an integer
   linear program that covers the requested pods, respects the availability
   limits, and avoids over-allocation.
3. **Golden Section Search (GSS)** iterates over the cost-performance weight
   α to find the best trade-off without a manual parameter sweep.

The modified Karpenter controller invokes the optimizer for NodePools that opt
in through an annotation. Other NodePools keep the default Karpenter behavior,
and the controller falls back to it when the optimizer cannot produce a
result.

## Quick Start

### Try the Optimizer Locally

No AWS account or Kubernetes cluster is needed. This runs the optimizer on the
price, availability, hardware, and benchmark snapshots stored in the
repository. It needs [uv](#install-uv-and-python) and has been verified on
Linux x86-64.

```sh
git clone https://github.com/ddps-lab/KubePACS.git
cd KubePACS
uv sync --locked --project optimizer
uv run --locked --project optimizer python optimizer/check_optimizer.py --case us-east-1,10,1,2 --output artifact-results/optimizer-quickstart
```

`--case` takes `REGION,PODS,VCPU,GIB`, where CPU and memory are per pod. The
report for this request recommends ten `t2.small` nodes in one zone at an
estimated $0.061 per hour:

```json
"nodepool_config": [
  {
    "instance_type": "t2.small",
    "availability_zone": "us-east-1c",
    "num_instances": 10,
    "T3": 50
  }
]
```

`T3` is the stored multi-node availability limit that caps `num_instances`
for that candidate. The run ends with `PASS: 1 local optimizer scenarios`.
See [Local Optimizer Evaluation](optimizer/README.md) for the supported
regions, the report fields, and the default ten-scenario suite.

### Deploy on Amazon EKS

> [!WARNING]
> This creates billable AWS resources. Use a dedicated test cluster and
> account, and read the full [deployment guide](KubePACS_with_Karpenter/README.md)
> before installing.

KubePACS ships as a Helm chart containing the modified Karpenter controller.
On an EKS cluster that already has the Karpenter IAM roles, tagged discovery
subnets and security groups, and an interruption queue:

```sh
helm repo add kubepacs https://helm.kubepacs.ddps.cloud/charts
helm repo update
cp KubePACS_with_Karpenter/karpenter-provider-aws/charts/karpenter/examples/kubepacs-values.yaml kubepacs-values.yaml
# Replace every <placeholder> in kubepacs-values.yaml with your cluster's values.
helm upgrade --install karpenter kubepacs/karpenter --version 1.8.1 --namespace karpenter --create-namespace -f kubepacs-values.yaml --wait --timeout 10m
```

A NodePool opts in to KubePACS with one annotation. The chart adds it to the
NodePool it creates:

```yaml
spec:
  template:
    metadata:
      annotations:
        kubepacs.io/strategy: kubepacs
```

The hosted chart and its default image tag are conveniences and may differ
from your checkout. To build the controller image from source, verify that
the optimizer was actually invoked, and clean up, follow the
[deployment guide](KubePACS_with_Karpenter/README.md). To create a fresh test
cluster with Terraform instead, see the
[AWS test environment](IaC/IaC_karpenter_kubepacs/README.md).

## Repository Layout

| Path | Contents | Guide |
| --- | --- | --- |
| `KubePACS_with_Karpenter/` | Modified Karpenter core and AWS provider, Python optimizer CLI, Helm chart | [Karpenter](KubePACS_with_Karpenter/README.md) |
| `optimizer/` | Local optimizer runner with stored inputs for four AWS regions | [Local Optimizer Evaluation](optimizer/README.md) |
| `api/` | AWS Lambda handler that runs the optimizer on packaged price data | [API](api/README.md) |
| `charts/` | Packaged Helm repository | [Charts](charts/README.md) |
| `IaC/IaC_karpenter_kubepacs/` | Terraform for a dedicated AWS/EKS test environment | [Terraform](IaC/IaC_karpenter_kubepacs/README.md) |
| `figures/` | Stored experimental results and scripts for the paper's figures and tables | [Figures and Tables](figures/README.md) |
| `docs/` | Artifact appendix and major claims of the paper | [Artifact Appendix](docs/artifact_appendix.pdf) |
| `frontend/` | Source of the [project website](https://kubepacs.ddps.cloud/) | [Website](frontend/README.md) |

## Reproducing the Paper

The repository is the artifact of the Middleware '26 paper. See the
[Artifact Appendix](docs/artifact_appendix.pdf) for an overview of the
artifact, requirements, and evaluation workflows, and
[Major Claims](docs/major-claims.md) for how the paper's claims map to the
supplied results. The artifact passed the Middleware '26 artifact evaluation
and was awarded the **Artifacts Available**, **Artifacts Functional**, and
**Results Reproduced** badges. The
[`middleware26-ae`](https://github.com/OKESTRO-AICloudRecovery/KubePACS/tree/middleware26-ae)
tag marks the artifact evaluation version.

Running the experiments on AWS requires cloud resources, setup time, and usage
costs. To minimize this burden, the artifact includes stored experimental
results and scripts that regenerate the paper's results locally. The
evaluation workflow runs the optimizer with stored inputs and regenerates
Figures 1, 2, and 5-12 and Tables 2-3 on a local machine. It requires no AWS
account, Kubernetes cluster, or cloud deployment. Figures 3 and 4 are
architectural illustrations supplied as PPTX sources.

Commands start at the repository root unless stated otherwise. Record
`git rev-parse HEAD` with evaluation results. When evaluating a working copy,
also retain any uncommitted artifact files.

### Install uv and Python

Python is managed by uv without changing system Python. The commands below
follow the
[official uv installation guide](https://docs.astral.sh/uv/getting-started/installation/).
End-to-end artifact execution has been verified on Linux x86-64. macOS and
native Windows execution still need platform-specific verification.

**Linux.** Use Bash or Zsh with Git and curl installed. On Ubuntu or Debian:

```sh
sudo apt-get update
sudo apt-get install -y git curl ca-certificates
```

For other Linux distributions, install Git, curl, and CA certificates with
your distribution's package manager. Then install uv and Python:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv --version
uv python install 3.11
```

<details>
<summary><b>macOS</b></summary>

Open Terminal. Run `git --version` first. If macOS prompts you to install
Command Line Tools, complete that installation before continuing.

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv --version
uv python install 3.11
```

If you already use Homebrew, `brew install uv` is an alternative to the
installer above. Then run `uv python install 3.11`.

</details>

<details>
<summary><b>Windows</b></summary>

Open PowerShell. Install Git using the
[Git for Windows installer](https://git-scm.com/downloads/win) if
`git --version` is not available, then reopen PowerShell. Install uv and
Python:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"
uv --version
uv python install 3.11
```

With WinGet, `winget install --id=astral-sh.uv -e` is an alternative to the
uv installer. Reopen PowerShell after installation before running uv.

</details>

If `uv` is not found in a later terminal, reopen it or repeat the PATH command
for your shell. The single-line `git`, `uv sync`, and `uv run` commands below
work with Bash, Zsh, and PowerShell. Use single-line commands in PowerShell
instead of the Bash `\` line continuations shown in some component READMEs.

### Figures and Tables

Requirements: Python 3.11 and uv. Allow approximately 4 GiB free disk for
dependencies, a temporary data copy, and outputs; this is a planning
allowance, not a measured minimum. Supplied figure data occupy about 1.1 GiB.
No GPU or cloud account is needed. Internet access is required to obtain the
repository and install dependencies, not to generate the results.

```sh
git clone https://github.com/ddps-lab/KubePACS.git
cd KubePACS
```

```sh
uv sync --locked --project figures --python 3.11
uv run --locked --project figures python figures/reproduce.py
```

Expected outcome: exit code 0 and `PASS: 16 scripts, 24 PDFs`. Generated PDFs,
per-script logs, and `summary.json` are placed under `artifact-results/figures/`.
Reference PDFs are not overwritten. Choose a fresh `--output` directory for
each subsequent run.

See [Figures](figures/README.md) for setup, output checks, individual
commands, input descriptions, and the paper-to-output mapping.

Regenerate Table 2 from stored results with no additional dependencies:

```sh
uv run --locked --project figures python figures/table2_alpha/table_02.py
```

Success is `PASS: Table 2, 240 samples per configuration`. CSV, Markdown,
and LaTeX outputs are written to `artifact-results/table2/`. The command checks
all five values against the paper at four decimal places. See
[Table 2](figures/README.md#table-2) for the inputs and aggregation method.

Generate Table 3 from the recorded workload measurements and prices:

```sh
uv run --locked --project figures python figures/table3_compute/table_03.py
```

Success is `PASS: Table 3`. CSV, Markdown, and LaTeX outputs are written to
`artifact-results/table3/`. See [Table 3](figures/README.md#table-3).

### Local Optimizer Check

Follow the [local optimizer command](optimizer/README.md)
to run the existing optimizer on the supplied price, availability, hardware,
and benchmark inputs. Ten scenarios vary region, pod count, CPU, and memory
across Virginia, Oregon, Ireland, and Tokyo.

```sh
uv sync --locked --project optimizer
uv run --locked --project optimizer python optimizer/check_optimizer.py
```

The script accepts repeated `--case REGION,PODS,VCPU,GIB` arguments for custom
requests and a fresh `--output` directory for each run. Regional CSVs and AZ
mappings are included in `optimizer/data/`.

Success is `PASS: 10 local optimizer scenarios`, ten scenario JSON reports,
and `summary.json` in `artifact-results/optimizer/`. Inspect the selected
instance types, zone names, instance counts, estimated hourly cost,
performance score, and pod capacity. The command checks that each allocation
covers the requested pod count and respects the stored per-candidate
availability limits. It also recomputes cost and capacity from the regional
CSV. It reads both the CSV and AZ mapping locally.

### Interpreting the Results

Collect the generated PDFs, table files, and figure runner's `summary.json`
from `artifact-results/`. Compare them with the paper and supplied reference
PDFs using the metric definitions in
[Figures and Tables](figures/README.md#inputs-and-interpretation).
The figure runner checks successful execution and output presence. Table 2
also checks the reported values at four decimal places. Table 2 is
regenerated from stored allocation and alpha-sweep results, and Table 3
summarizes recorded workload throughput and instance prices.

Inspect the optimizer JSON reports alongside the regenerated figures and tables.

The [website](https://kubepacs.ddps.cloud/), hosted Helm repository, and
hosted API are conveniences; evaluate the supplied source and data.

## Citation

If you use KubePACS in your research, please cite our Middleware '26 paper:

```bibtex
@inproceedings{kim2026kubepacs,
  author    = {Kim, Taeyoon and Kim, Kyumin and Molina-Gim{\'e}nez, Enrique and Garc{\'i}a-L{\'o}pez, Pedro and Lee, Kyungyong},
  title     = {{KubePACS}: Kubernetes Cluster Using Performant, Highly Available, and Cost Efficient Spot Instances},
  booktitle = {Proceedings of the 27th International Middleware Conference},
  series    = {Middleware '26},
  year      = {2026},
  pages     = {91--104},
  numpages  = {14},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  location  = {Tarragona, Spain},
  doi       = {10.1145/3801927.3810468},
  url       = {https://doi.org/10.1145/3801927.3810468}
}
```

> Taeyoon Kim, Kyumin Kim, Enrique Molina-Giménez, Pedro García-López, and
> Kyungyong Lee. 2026. KubePACS: Kubernetes Cluster Using Performant, Highly
> Available, and Cost Efficient Spot Instances. In *Proceedings of the 27th
> International Middleware Conference (Middleware '26)*, December 14-18, 2026,
> Tarragona, Spain. ACM, New York, NY, USA, 91-104.
> https://doi.org/10.1145/3801927.3810468

A preprint is available at [arXiv:2604.24027](https://arxiv.org/abs/2604.24027).
GitHub's **Cite this repository** button uses [`CITATION.cff`](CITATION.cff).

## Contributing

Bug reports, questions, and pull requests are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for how to report issues and which checks
to run before opening a pull request.

## License

KubePACS is released under the [Apache License 2.0](LICENSE). The Karpenter
forks under `KubePACS_with_Karpenter/` keep their upstream Apache 2.0 license
and notice files.

## Acknowledgments

KubePACS is developed by the [DDPS Lab](https://ddps.cloud/) at Hanyang
University in collaboration with Universitat Rovira i Virgili. It builds on
[Karpenter](https://github.com/kubernetes-sigs/karpenter) and the
[Karpenter AWS provider](https://github.com/aws/karpenter-provider-aws).

This work was supported by the National Research Foundation of Korea (NRF)
grants funded by the Korea government (NRF-2020R1A2C1102544,
RS-2023-00265538), the Institute of Information & Communications Technology
Planning & Evaluation (IITP) grants funded by the Korea government (MSIT)
(RS-2022-00144309, RS-2025-25441560, RS-2026-25507506), AWS Cloud Credits,
the European Union through the Horizon Europe projects NEARDATA (101092644),
CLOUDSTARS (101086248), and EXTRACT (101093110), and the Spanish Ministry of
Science, Innovation and Universities through the X-AI project
(PID2023-148202OB-C21).
