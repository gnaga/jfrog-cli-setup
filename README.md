# Install JFrog CLI from releases.jfrog.io, fall back to our Artifactory (OIDC)

A composite GitHub Action, `.github/actions/setup-jfrog-cli`, that installs JFrog CLI in two tries:

1. From `releases.jfrog.io` (the public download).
2. If that fails, from a remote repository on **our** JFrog instance. The repository is not anonymous,
   so the action signs in with **GitHub OIDC**: GitHub issues a short-lived identity token for the
   run, JFrog exchanges it for a short-lived access token, and that token downloads the CLI. No token
   or password is stored anywhere in GitHub.

Yes, OIDC works for downloading the CLI. The action supports it together with `download-repository`
(it then does the token exchange itself through the JFrog REST API).

## One-time setup on the JFrog platform

The remote repository already exists on both `psblr` and `psemea`: `jfrog-cli-remote`, a generic remote
repository for `https://releases.jfrog.io/artifactory/jfrog-cli/`. Keep that URL exactly. Then:

1. **Group and permission.** Create a group (for example `cli-download`) and a permission target that
   gives it **Read** on `jfrog-cli-remote` (Administration, Identity and Access, Permissions).
   Give it nothing else: this identity only downloads the CLI.
2. **OIDC integration.** Administration, General, Manage Integrations, New Integration, OpenID Connect:
   - Provider Name: for example `github-actions-cli` (you will use it below)
   - Provider Type: GitHub
   - Provider URL: `https://token.actions.githubusercontent.com`
   - Audience: must equal the `oidc-audience` the workflow sends. The example workflow sends the repo variable `JF_OIDC_AUDIENCE`, or the provider name if that is not set. If you leave the Audience empty in JFrog, send an empty `oidc-audience`.
3. **Identity mapping** on that integration, to say which workflows may sign in:
   - Priority: 1
   - Claims JSON, for example for one repository:
     `{"repository": "OWNER/REPO"}`
     or for a whole organization: `{"iss": "https://token.actions.githubusercontent.com", "repository_owner": "OWNER"}`
   - Token scope: **Applied Permissions / Groups**, then `cli-download` (the group from step 1)
   - Token expiry: short, for example 300 seconds
   - Username: any service name, for example `github-cli-download`

   Only the claims in the Claims JSON are checked, so make them as narrow as you can.

## One-time setup in each GitHub repository

Settings, Secrets and variables, Actions, **Variables** (not secrets):

| Variable | Value |
|---|---|
| `JF_URL` | `https://psblr.jfrog.io` or `https://psemea.jfrog.io`: the instance that has the OIDC integration |
| `JF_OIDC_PROVIDER_NAME` | the Provider Name from step 2 |
| `JF_CLI_REMOTE_REPO` | optional, defaults to `jfrog-cli-remote` |

No secret is needed.

## Use it in a workflow

```yaml
permissions:
  id-token: write    # required: lets the fallback request the OIDC identity token
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-jfrog-cli
        with:
          jf-url: ${{ vars.JF_URL }}
          oidc-provider-name: ${{ vars.JF_OIDC_PROVIDER_NAME }}
      - run: jf --version
```

To share it across repositories, keep it in one repository and call it as
`uses: OWNER/REPO/.github/actions/setup-jfrog-cli@main` (the repository must allow it under Settings,
Actions, General, Access).

The step output `source` says which path was used: `releases.jfrog.io` or `artifactory`. The job
summary shows it too.

## Test it

Actions tab, "JFrog CLI install check", Run workflow.

- Leave **force-fallback** off: the CLI comes from `releases.jfrog.io`.
- Tick **force-fallback**: the workflow blocks `releases.jfrog.io` on the runner, so the first try
  fails and the fallback must install the CLI from your Artifactory with OIDC. This is the real test of
  the JFrog setup above.

## Things to know

- **Pin the version.** `version` defaults to `2.137.0`. `jfrog-cli-remote` has *Store Artifacts
  Locally* on, so a floating `latest` would keep serving the first binary it cached. Change the
  default in `action.yml` (or pass `version`) when you want a newer CLI.
- **What each path leaves behind.** The public path installs the CLI only. The fallback also configures
  `jf` for `JF_URL` with the OIDC-issued token (valid for the minutes you set above), because that is
  what the action does when it is given `JF_URL` and an OIDC provider. If later steps need to talk to
  Artifactory, add `JF_URL` and `oidc-provider-name` to a separate `jfrog/setup-jfrog-cli` step after this one.
- **`id-token: write` is required in the calling job.** Without it the fallback cannot get a GitHub
  identity token and fails with a clear error. A composite action cannot grant it for you.
- **Pull requests from forks** get no OIDC token, so the fallback cannot run there; the public path
  still works if `releases.jfrog.io` is reachable.
- Not tested on GitHub yet: the files pass `actionlint`, but a real run needs the JFrog and GitHub setup above.
