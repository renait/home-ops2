# AGENTS.md

Instructions for coding agents working in this repository. Scope: the whole tree rooted here.

## What this repository is

A single k3s homelab cluster ("home prod") for `renait/home-ops2`, bootstrapped with Ansible and reconciled by Flux from Git. There is no application code here: every change is YAML, Ansible, or Taskfile configuration that Flux applies to a live cluster.

- Nodes are provisioned by Ansible (`ansible/`), k3s is installed by `task ansible:install`.
- Flux reconciles `kubernetes/flux` (the `cluster` Kustomization) and then `kubernetes/apps` (the `cluster-apps` Kustomization) from the `home-kubernetes` GitRepository on branch `main`.
- Secrets are SOPS-encrypted with age. Ingress is Cloudflare Tunnel plus cert-manager. Networking is Cilium, HA control plane is kube-vip.

## Environment

Most tasks fail without these, and they are set by `.envrc` (direnv) or by the Taskfile `env:` block:

- `KUBECONFIG` -> `./kubeconfig` (gitignored, must exist for any `cluster.*` task)
- `SOPS_AGE_KEY_FILE` -> `./age.key` (must exist to decrypt anything)
- `.venv` on `PATH`, `ANSIBLE_COLLECTIONS_PATH` -> `.venv/galaxy`, `ANSIBLE_ROLES_PATH` -> `.venv/galaxy/ansible_roles`

Run `direnv allow` once, or export the same variables by hand. `task` is required (verified: `task` 3.55.0 at `/usr/bin/task`).

## Commands

All of these were read from `Taskfile.yaml` and `.taskfiles/*.yaml` and exist as written.

Task names use a colon separator, not a dot: `task cluster:reconcile` runs, `task cluster.reconcile` only prints the task list.

```sh
task -l                     # list every task (this is also the default task)
task deps                   # create .venv, install requirements.txt and ansible-galaxy roles
task brew:deps              # install workstation dependencies with Brew

task cluster:verify         # check Flux prerequisites
task cluster:install        # install Flux into the cluster
task cluster:reconcile      # force Flux to pull changes from Git now
task cluster:hr-restart     # restart all failed HelmReleases

task cluster:nodes task cluster:pods task cluster:kustomizations
task cluster:helmreleases task cluster:helmrepositories task cluster:gitrepositories
task cluster:certificates task cluster:ingresses task cluster:resources

task ansible:prepare task ansible:install task ansible:rollout-update task ansible:nuke
task ansible:reboot task ansible:poweroff task ansible:list task ansible:ping
task ansible:uptime task ansible:apt-update task ansible:kubeconfig
```

`task cluster:resources` gathers the common resources and is the right thing to run when reporting a problem.

Validation before pushing: there is no local lint or test task. The gate is CI (below). For a quick local sanity check, `kubectl --kubeconfig ./kubeconfig kustomize <path>` or `flux-local` if installed; neither is wired into the Taskfile, so do not document them as project commands.

## Layout

```
ansible/            inventory/ and playbooks/ for node provisioning
bootstrap/          vars/ consumed by the Ansible bootstrap
kubernetes/
  flux/             config/ (cluster.yaml, flux.yaml), repositories/ (git, helm, oci), vars/
  apps/<namespace>/ one directory per namespace
  components/       reusable Kustomize components (dragonfly, redisinsight)
  templates/        volsync and postgres-database building blocks
.taskfiles/         AnsibleTasks, BrewTasks, ClusterTasks, VolSync
.github/            workflows/ and renovate/ (split json5 presets)
.archive/           historical config, not reconciled
_patches/           scratch patches, not reconciled
```

## Adding or changing an app

Follow the existing shape exactly; `kubernetes/apps/media/tautulli` and `kubernetes/apps/media/immich` are the reference pair.

1. `kubernetes/apps/<namespace>/<app>/ks.yaml` — the Flux Kustomization, with the `yaml-language-server` schema comment as the first line, `metadata.name: &appname <app>`, `targetNamespace`, `commonMetadata.labels.app.kubernetes.io/name: *appname`, `interval: 10m`, `path: "./kubernetes/apps/<namespace>/<app>/app"`, `prune: true`, `sourceRef` to `home-kubernetes`, and `postBuild.substitute` for `APP`, `HOSTNAME`, `APP_UID`, `APP_GID`, and `VOLSYNC_CLAIM` where applicable.
2. `kubernetes/apps/<namespace>/<app>/app/` — `helmrelease.yaml`, `kustomization.yaml`, plus `externalsecret.yaml`, `pvc.yaml`, or `postgresCluster.yaml` as needed.
3. Register the `ks.yaml` in `kubernetes/apps/<namespace>/kustomization.yaml`, keeping the existing order: `namespace.yaml` first, then the `ks.yaml` entries, then standard resources.
4. Order dependencies in `dependsOn`. Storage (`democratic-csi-*`) and `volsync` come before anything that mounts a PVC; operators come before their CRs.

Reuse rather than copy: `../../../../templates/volsync` from an app kustomization, `kubernetes/templates/postgres-database` for Crunchy Postgres clusters, and `kubernetes/components/*` via `spec.components` in `ks.yaml` (see `immich`, `nextcloud`, `gitlab`).

Cluster-wide values come from `kubernetes/flux/vars/cluster-settings.yaml` (ConfigMap) and `cluster-secrets.sops.yaml` (Secret), substituted through `postBuild.substituteFrom` in `kubernetes/flux/apps.yaml`. Add a new shared value there, not inline in an app.

## Secrets

- `kubernetes/**/*.sops.yaml` and `ansible/**/*.sops.yaml` are age-encrypted with `encrypted_regex: "^(data|stringData)$"` per `.sops.yaml`.
- Edit with `sops <file>`; never decrypt into a tracked file and never commit a plaintext secret or a key.
- Never print a secret value in a command, log, or commit message. Refer to variables by name.
- `.envrc` is tracked and contains a live API key in plaintext. Do not add secrets to it; move new values to an untracked file or a secret store.

## CI and dependency automation

- `flux-diff` runs on every PR to `main` touching `kubernetes/**` and diffs HelmReleases and Kustomizations against the default branch with `flux-local`. A red diff means the rendered output changed unexpectedly.
- `labeler` runs on `pull_request_target`; `label-sync` runs on push to `.github/labels.yaml`; `lychee` checks links in Markdown on a nightly schedule; `release` runs monthly and on dispatch.
- Renovate config is split across `.github/renovate/*.json5` and extended from `renovate.json5`. `.archive/**` is ignored. Put new package rules in the matching preset file, not in the root config.

## Gotchas

- `kubernetes/apps` has no `kustomization.yaml` and `cluster-apps` reconciles `./kubernetes/apps` directly; it is Ready that way. Do not add one casually, it changes what Flux builds.
- `kubernetes/apps/<namespace>/kustomization.yaml` files are per-namespace and are required; a new namespace needs `namespace.yaml` plus that file.
- `.archive/` and `_patches/` are not reconciled. Do not treat them as current config or copy from them.
- The working tree carries untracked scratch directories (`index.html`, `_patches/`, `kubernetes/apps/default/openproject/`, `kubernetes/apps/democratic-csi/*`). They are not conventions to imitate.
- Formatting is enforced by `.editorconfig`: 2-space indent, LF, UTF-8, trailing whitespace trimmed, final newline; 4 spaces for shell scripts.
- `task ansible:nuke`, `task ansible:reboot`, and `task ansible:poweroff` act on every node. Never run them without explicit instruction.

## Working rules

- Change the smallest amount of YAML that achieves the goal; do not reformat untouched files.
- Verify a change renders before claiming it works: `flux-diff` in CI, or `kubectl kustomize` on the changed path.
- Do not invent task names, paths, or workflows. If something is not in the Taskfile or the tree, it is not a project command.
