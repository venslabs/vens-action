# vens-action

GitHub Action for [vens](https://github.com/venslabs/vens): rate each CVE by the context you declare.

Add it after a Trivy or Grype scan. It re-rates the CVEs against the system you describe in `config.yaml` (exposure, data sensitivity, business criticality), with [OWASP Risk Rating](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology), and writes the ratings to a [CycloneDX VEX](https://cyclonedx.org/capabilities/vex/) file. It also counts the CVEs per severity, and `fail-on-severity` can fail the build on them.

> **v0.3.0.** Runs on Windows, and `fail-on-severity` now fails on a CVE it cannot place instead of letting it through. vens v0.7.0 reads a new `config.yaml` format: [migrate yours](https://venslabs.github.io/vens/reference/config-schema/#migrating) before you move `version` to it.

## Quick start

```yaml
- name: Scan image with Trivy
  run: trivy image python:3.11-slim --format json --output report.json

- name: Prioritize with vens
  id: vens
  uses: venslabs/vens-action@v0.3.0
  with:
    version: v0.7.0
    config-file: .vens/config.yaml
    input-report: report.json
    sbom-serial-number: ${{ vars.SBOM_SERIAL }}
    llm-provider: openai
    llm-model: gpt-5.4-mini
    llm-api-key: ${{ secrets.OPENAI_API_KEY }}
    fail-on-severity: critical
    enrich: "true"

- uses: actions/upload-artifact@v4
  with:
    name: vens
    path: |
      ${{ steps.vens.outputs.vex-file }}
      ${{ steps.vens.outputs.enriched-report }}
```

## `sbom-serial-number`

This is the **serial number of the SBOM that your scanner report was produced from** — the `urn:uuid:<uuid>` stored in the SBOM's `serialNumber` field. vens uses it as the BOM-Link anchor so the VEX output references the correct SBOM.

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `version` | yes\* | — | vens release tag (e.g. `v0.7.0`). Ignored when `bin-path` is set. |
| `bin-path` | yes\* | — | Path to a pre-installed vens binary, named `vens` (`vens.exe` on Windows, where `.exe` may be left out): the action puts its directory on `PATH` and calls `vens`. For air-gapped runners and custom builds. |
| `config-file` | yes | — | Path to `config.yaml` describing project context. See the [config.yaml reference](https://venslabs.github.io/vens/reference/config-schema/). |
| `input-report` | yes | — | Trivy or Grype JSON scan report. |
| `input-format` | no | `auto` | `auto` \| `trivy` \| `grype`. |
| `output-vex` | no | `$RUNNER_TEMP/vens-vex.cdx.json` | Output path for the CycloneDX VEX. |
| `sbom-serial-number` | yes | — | `urn:uuid:<uuid>` — see section above. |
| `sbom-version` | no | `1` | BOM-Link version integer. |
| `llm-provider` | no | `openai` | `openai` \| `anthropic` \| `googleai` \| `ollama` \| `mock`. |
| `llm-model` | no | *(provider default)* | Mapped to `<PROVIDER>_MODEL`. |
| `llm-api-key` | no | — | Masked in logs. Mapped to `<PROVIDER>_API_KEY`. |
| `llm-base-url` | no | — | Custom base URL (OpenAI-compatible endpoint or Ollama host). |
| `llm-batch-size` | no | `10` | CVEs per LLM request. |
| `enrich` | no | `false` | Also run `vens enrich` to emit an enriched Trivy report. |
| `output-enriched-report` | no | `$RUNNER_TEMP/vens-enriched.json` | Output path for the enriched report. |
| `sarif` | no | `false` | Also write the ratings as SARIF, see [GitHub code scanning](#github-code-scanning). |
| `output-sarif` | no | `$RUNNER_TEMP/vens.sarif` | Output path for the SARIF file. |
| `fail-on-severity` | no | — | Fail the step when a CVE is rated at or above this OWASP level: `critical` \| `high` \| `medium` \| `low` \| `info` (`info` = any rated CVE). See the gate note below. |
| `attest` | no | `false` | Also emit a [CycloneDX Attestations (CDXA)](https://cyclonedx.org/capabilities/attestations/) sidecar next to the VEX, recording how each CVE was scored (model, seed, prompt/input/config hashes, raw LLM response). Evidence, not a cryptographic signature. |

\* One of `version` or `bin-path` must be set.

## Outputs

| Name | Description |
|---|---|
| `vex-file` | Path to the CycloneDX VEX. |
| `attestation-file` | Path to the CDXA attestation sidecar (empty when `attest=false`, or when no vulnerabilities were scored). |
| `enriched-report` | Path to the enriched Trivy report (empty when `enrich=false`). |
| `sarif-file` | Path to the SARIF file (empty when `sarif=false`). |
| `sbom-serial-number` | Echoes back the serial passed in. |
| `version` | vens version installed (empty when `bin-path` is used). |
| `count-critical` / `-high` / `-medium` / `-low` / `-info` | CVE counts per OWASP severity bucket. |

## GitHub code scanning

Set `sarif: "true"` on the vens step, then upload the file in place of Trivy's SARIF. Each CVE becomes an alert at the severity vens gave it:

```yaml
permissions:
  contents: read
  security-events: write

steps:
  # ... the scan, then the vens step with sarif: "true"

  - uses: github/codeql-action/upload-sarif@v4
    if: ${{ !cancelled() && steps.vens.outputs.sarif-file != '' }}   # also when fail-on-severity failed the step
    with:
      sarif_file: ${{ steps.vens.outputs.sarif-file }}
      category: vens
```

It needs a Trivy report and a vens release newer than v0.7.0. The [`vens enrich` reference](https://venslabs.github.io/vens/reference/enrich/#sarif-output) says what the file holds.

## Self-hosted and air-gapped runners

Pre-install the vens binary and pass `bin-path` instead of `version`:

```yaml
- uses: venslabs/vens-action@v0.3.0
  with:
    bin-path: /opt/bin/vens
    config-file: .vens/config.yaml
    input-report: report.json
    sbom-serial-number: ${{ vars.SBOM_SERIAL }}
    llm-provider: ollama
    llm-base-url: http://ollama.corp.example:11434
    llm-model: llama3.1
```

## Notes

- Linux, macOS and Windows (x64, arm64). Windows needs vens v0.6.0 or later, the first release with Windows archives; the action's steps run in Git Bash there. `jq` must be on the runner (Git Bash and `jq` are preinstalled on GitHub-hosted runners).
- For every CVE, the action POSTs the CVE details + your `config-file` fields to the chosen LLM provider. Use `ollama` for self-hosted models, or `mock` in CI where you don't want to spend tokens.
- Pin the action by commit SHA for reproducibility: `uses: venslabs/vens-action@<40-char-sha>`. Dependabot and Renovate both track SHA-pinned actions.
- `fail-on-severity` is checked before vens runs, so a typo costs no LLM call. The gate fails on a CVE it cannot place (no OWASP rating, or a severity outside the five levels) instead of letting it through, and on an empty VEX when the scan report has findings. A scan report with no vulnerabilities passes.

## License

Apache-2.0 — see [LICENSE](LICENSE).
