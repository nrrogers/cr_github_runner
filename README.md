# cr_github_runner

Ansible role to install and configure a GitHub Actions self-hosted runner as a systemd service.

## Requirements

- A GitHub Personal Access Token (PAT) with `admin:org` scope for org-level runners
- Ubuntu host (tested on 22.04/24.04)

## Role Variables

### Required (no defaults)

| Variable | Description |
|---|---|
| `cr_github_runner_org` | GitHub organization name |
| `cr_github_runner_pat` | PAT with `admin:org` scope |
| `cr_github_runner_name` | Runner name (should be unique per runner) |
| `cr_github_runner_user` | OS user to run the service as |
| `cr_github_runner_group` | OS group for file ownership |

### Optional (have defaults)

| Variable | Default | Description |
|---|---|---|
| `cr_github_runner_version` | `2.322.0` | Runner release version |
| `cr_github_runner_install_dir` | `/opt/github-runner` | Installation directory |
| `cr_github_runner_labels` | `["self-hosted"]` | Runner labels |

## Example host_vars

```yaml
cr_github_runner_org: castlerogers
cr_github_runner_pat: "{{ github_runner_castlerogers_pat }}"
cr_github_runner_name: wintergrasp
cr_github_runner_user: "{{ user_info.username }}"
cr_github_runner_group: "{{ user_info.groupname }}"
```

## Notes

- The role is idempotent: it skips download and configuration if the runner is already configured (`.runner` file exists)
- The registration token is short-lived and fetched fresh from the GitHub API only during initial setup
- To re-register, remove the `.runner` file from the install directory and re-run
