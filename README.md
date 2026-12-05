# infra-deploy-tracker

Hands-on DevOps repository demonstrating Git version control, branching workflows, merge conflict resolution, and GitHub collaboration for a sample microservice (`order-worker`).

## Project Files

* `Dockerfile` — Container build definition for the sample service.
* `deploy-config.yaml` — Service replica counts, healthcheck probes, and resource limits.
* `.gitignore` — Prevents secrets (`.env`, `*.pem`, `*.key`), Terraform state (`*.tfstate`), and local build artifacts from being committed.

## Branching Strategy

* **`main`** — Protected primary branch representing reviewed, ready-to-deploy configuration. Direct pushes are blocked via branch protection rules; changes enter through Pull Requests.
* **Feature branches (`feat/<topic>`)** — Created from `main` for new functionality or configuration additions (for example, `feat/add-healthcheck-config`).
* **Bug fix branches (`fix/<topic>`)** — Created from `main` for targeted fixes (for example, `fix/replicas-four`).
* **Hotfix branches (`hotfix/<version-or-issue>`)** — Branched from a release tag or `main` for urgent fixes, merged back into `main`, and tagged as a new release.

### Standard Workflow

1. Sync local `main` (`git checkout main && git pull origin main`).
2. Create a descriptive branch (`git checkout -b feat/<name>`).
3. Stage changes selectively (`git add -p` or `git add <file>`) and make atomic Conventional Commits.
4. Push the branch to GitHub (`git push -u origin <branch>`), open a Pull Request, complete review, and merge into `main`.
5. Delete the merged local and remote feature branch after integration.

## Resolving Merge Conflicts

Merge conflicts occur when two branches modify the same lines of a file—such as `replicas` or `resources.memory` in `deploy-config.yaml`—and Git cannot automatically choose which edit to keep.

### Resolution Steps

1. Sync `main` and merge `main` into your working branch (`git merge main`) so you can test and resolve conflicts locally before opening or updating a PR.
2. Inspect conflicting files flagged by Git (`git status`) and locate conflict markers:
   * `<<<<<<< HEAD` — Current branch changes.
   * `=======` — Separator between the two conflicting versions.
   * `>>>>>>> main` — Incoming changes from the target branch.
3. Edit the file to keep the intended configuration and remove all `<<<<<<<`, `=======`, and `>>>>>>>` marker lines.
4. Validate file syntax (for example, verifying YAML structure and indentation in `deploy-config.yaml`).
5. Stage the resolved file (`git add deploy-config.yaml`), complete the merge commit (`git commit`), push the branch, and merge the Pull Request.

## GitHub Lifecycle Artifacts

* **Pull Requests:** Documented in the **Pull requests** tab with commit diffs and review history.
* **Issues:** Tracked in the **Issues** tab and linked to Pull Requests using keywords such as `Closes #<issue-number>`.
* **Releases & Tags:** Versioned milestones (such as `v1.0.0`) published under **Releases** and **Tags**.# infra-deploy-tracker

Sample microservice deployment configuration and Git/GitHub DevOps lab.
