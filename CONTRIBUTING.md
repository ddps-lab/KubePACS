# Contributing to KubePACS

Thank you for your interest in KubePACS. Bug reports, questions, and pull
requests are welcome. This guide explains how to report a problem and which
checks to run before opening a pull request.

## Reporting Bugs and Asking Questions

Open an issue on
[GitHub Issues](https://github.com/ddps-lab/KubePACS/issues).
Search existing issues first to avoid duplicates. A useful report includes:

- The commit you used (`git rev-parse HEAD`) or the Helm chart version.
- The exact command you ran and its full output or error message.
- Your platform (OS and architecture) and the `uv --version` output.
- For EKS deployments, the Karpenter controller logs around the failure and
  the NodePool definition.

Remove AWS account IDs, access keys, ARNs, IP addresses, and other
credentials or private identifiers from logs before posting them.

## Submitting Pull Requests

1. Fork the repository and create a branch from `main`.
2. Keep each pull request focused on one change, and describe what it changes
   and why.
3. Update the relevant README when a change affects commands, inputs, or
   outputs.
4. Run the checks below for the parts you changed.

The `middleware26-ae` tag marks the version used for the Middleware '26
artifact evaluation. Pull requests target `main`, and that tag is not
modified.

### Optimizer

Before opening a pull request that changes the optimizer, run the local
checks from the repository root:

```sh
uv run --locked --project optimizer python -m unittest discover -s optimizer -p 'test_*.py'
uv run --locked --project optimizer python optimizer/check_optimizer.py
```

The second command should end with `PASS: 10 local optimizer scenarios`. See
[Local Optimizer Evaluation](optimizer/README.md) for details.

### Figures and Tables

If you change scripts or stored results under `figures/`, regenerate the
outputs as described in [Figures and Tables](figures/README.md):

```sh
uv run --locked --project figures python figures/reproduce.py
```

The expected result is `PASS: 16 scripts, 24 PDFs`.

### Karpenter Forks

The code under `KubePACS_with_Karpenter/` is forked from
[Karpenter](https://github.com/kubernetes-sigs/karpenter) and the
[Karpenter AWS provider](https://github.com/aws/karpenter-provider-aws). Keep
the upstream license headers and notice files intact when changing it.

## License

By contributing, you agree that your contributions are licensed under the
[Apache License 2.0](LICENSE), the license of this project.
