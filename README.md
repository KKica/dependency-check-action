# Dependency-Check with job summary

[![Test action](https://github.com/KKica/dependency-check-action/actions/workflows/test.yml/badge.svg)](https://github.com/KKica/dependency-check-action/actions/workflows/test.yml)

A GitHub Action that scans your project with [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/), then:

- uploads the HTML and JSON reports as a workflow artifact
- writes a short table of vulnerable dependencies to the job summary
- can fail the build when a vulnerability reaches a CVSS score you choose
- can send a SARIF report to GitHub code scanning, so findings show on the Security tab

It wraps [dependency-check/Dependency-Check_Action](https://github.com/dependency-check/Dependency-Check_Action), which uses a nightly Docker image with an up-to-date vulnerability database, so no NVD download or API key is needed.

## Usage

```yaml
jobs:
  dependency-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: KKica/dependency-check-action@v1
        with:
          project_name: 'MyApp'
          path: 'src'
          fail_on_cvss: '7'
```

### With code scanning

```yaml
jobs:
  dependency-check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v7

      - uses: KKica/dependency-check-action@v1
        with:
          project_name: 'MyApp'
          upload_sarif: 'true'
```

Code scanning is free on public repositories. Private repositories need GitHub Advanced Security.

## Inputs

| Name | Description | Default |
|---|---|---|
| `project_name` | Project name shown in the reports. **Required.** | |
| `path` | Folder or file to scan, relative to the workspace | `.` |
| `report_directory` | Folder, relative to the workspace, where the reports are written | `reports` |
| `artifact_name` | Name of the uploaded report artifact. Empty skips the upload | `dependency-check-report` |
| `md_report_path` | Path of the Markdown summary file | `dependency-check-report.md` |
| `add_report_to_summary` | Add the Markdown summary to the job summary | `true` |
| `fail_on_cvss` | Fail when a vulnerability has a CVSS score at or above this value (0-10). Empty never fails | |
| `upload_sarif` | Upload a SARIF report to GitHub code scanning | `false` |
| `extra_args` | Extra [Dependency-Check CLI arguments](https://jeremylong.github.io/DependencyCheck/dependency-check-cli/arguments.html), for example `--enableRetired` | |

## Outputs

| Name | Description |
|---|---|
| `vulnerable_dependencies` | Number of dependencies with at least one vulnerability |
| `vulnerabilities` | Total number of vulnerabilities |
| `highest_cvss` | Highest CVSS score found, `0` when there are none |
| `report_directory` | Folder holding the reports |

## Requirements

- A **Linux** runner, because Dependency-Check runs in a Docker container.
- If you use `actions/setup-java` earlier in the job, set `JAVA_HOME: /opt/jdk` on this step, as [upstream explains](https://github.com/dependency-check/Dependency-Check_Action#error-java_home-is-not-defined-correctly).

## Upgrading from v0.1.x

- `html_report_path` is replaced by `report_directory`. The HTML report is always `<report_directory>/dependency-check-report.html`.
- `add_report_to_summary` now defaults to `true`, and the summary is a short table instead of the whole HTML report converted to Markdown.
- `path` now defaults to `.`.

## Licence

[MIT](LICENSE)
