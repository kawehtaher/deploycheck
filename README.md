# deploycheck

![Claude Code Plugin](https://img.shields.io/badge/Claude_Code-Plugin-blueviolet)
![License: MIT](https://img.shields.io/badge/License-MIT-green)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue)

Deploy readiness checker for Claude Code. An MCP server that lets Claude verify if your environments are safe to ship — health checks, CI status, Docker tag comparison, and release diffs in one sweep.

## Quick start

```bash
# Clone
git clone https://github.com/kawehtaher/deploycheck.git
cd deploycheck

# Install and build
cd server
npm install
npm run build
cd ..

# Configure
cp deploycheck.example.yml deploycheck.yml
# Edit deploycheck.yml with your project details

# Set tokens
export GITHUB_TOKEN=ghp_...      # or GITLAB_TOKEN for GitLab
export DOCKER_HUB_TOKEN=...      # optional, for private images

# Install the plugin in Claude Code
claude plugin add ./
```

## Configuration

Place a `deploycheck.yml` in your project root, or set the `DEPLOYCHECK_CONFIG` environment variable to point to it.

```yaml
project: my-app

environments:
  staging:
    url: https://staging.myapp.com
    health_endpoint: /api/health
    docker_image: myapp/api
    docker_tag_source: git       # "git" or "docker-hub"

  production:
    url: https://myapp.com
    health_endpoint: /api/health
    docker_image: myapp/api
    docker_tag_source: git

ci:
  provider: github-actions       # or "gitlab-ci"
  repo: owner/repo
  branch: main

git:
  staging_ref: staging
  production_ref: production
```

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `GITHUB_TOKEN` | Yes (GitHub) | GitHub personal access token |
| `GITLAB_TOKEN` | Yes (GitLab) | GitLab personal access token |
| `DOCKER_HUB_TOKEN` | No | Docker Hub token for private images |
| `DEPLOYCHECK_CONFIG` | No | Path to config file (default: `./deploycheck.yml`) |

## Available tools

### `check_health`

Ping one or all environment health endpoints. Returns status code, response time, and healthy/unhealthy verdict.

```
> Check if staging is healthy
> Check health on all environments
```

### `get_ci_status`

Get the latest CI pipeline status for a branch. Supports GitHub Actions and GitLab CI.

```
> What's the CI status on main?
> Is the latest build passing?
```

### `compare_envs`

Compare two environments side-by-side — Docker image tags, health status, and differences.

```
> Compare staging and production
> Are staging and production running the same version?
```

### `get_release_diff`

Show what would be deployed — commits between staging and production refs.

```
> What commits are waiting to be deployed?
> Show me the diff between staging and production
```

### `run_all_checks`

Full readiness sweep. Runs all checks and returns a go/no-go recommendation with blockers and warnings.

```
> Are we ready to deploy?
> Run a full deploy check
> Is it safe to ship?
```

## Example conversations

**Quick health check:**
```
You: Is staging healthy?
Claude: [runs check_health for staging]
> staging: HEALTHY — HTTP 200, 142ms
```

**Pre-deploy review:**
```
You: Are we ready to deploy to production?
Claude: [runs run_all_checks]
> Deploy Readiness: WARNINGS
> Health: staging OK, production OK
> CI: SUCCESS on main (abc1234)
> Tags: staging=v1.3.0, production=v1.2.9 (mismatch)
> 4 commits ahead, 12 files changed
> Warning: Tag mismatch between staging and production
```

**Investigating a failure:**
```
You: Why isn't production healthy?
Claude: [runs check_health for production]
> production: UNHEALTHY — HTTP 503, 2341ms
> The production health endpoint is returning 503. This usually indicates
> the service is overloaded or in maintenance mode.
```

## Development

```bash
cd server
npm install
npm run dev          # watch mode
npm test             # run tests
npm run build        # production build
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make your changes with tests
4. Ensure `npm test` passes
5. Submit a pull request

## License

[MIT](LICENSE) - Kaveh Taher
