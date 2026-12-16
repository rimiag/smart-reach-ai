# Track 2 — Minikube Staging Deployment (CI/CD, step-by-step, handover-ready)

Deploy the SmartReach AI staging stack to Kubernetes (minikube, `none`
driver) on any Ubuntu VM, deployed automatically by GitHub Actions. Written
so it can be handed to another engineer and executed on a fresh VM
unchanged.

**How the flow works:**

```
merge to main
   -> GitHub Actions ("Track 2 - Minikube Staging (CI/CD)") builds
      ghcr.io/...:k8s-sha-<sha7 of main's head>
   -> its deploy job runs ON the VM (self-hosted runner, label `staging`)
        kustomize edit set image ...:<tag>   (runner-local, never committed)
        kubectl apply -k infra/k8s/overlays/staging
        wait for rollouts + backend /health smoke check
   -> app lives on NodePorts 30080 (frontend) / 30081 (API) / 30082 (flower)
```

**Rules (read once):**

1. Every numbered step has a **✅ Gate** — complete it before moving on.
2. Secrets are created out-of-band per cluster (`kubectl`), never in git.
3. Intended manifest changes go through commits to `main` — the next merge
   re-applies them. Manual `kubectl edit` changes persist only until the
   next pipeline run overwrites them (there is no Argo selfHeal anymore,
   but the pipeline is still the source of truth in practice).
4. Do not run `docker compose` against any other project on this VM while
   deploying k8s — ports 30080–30082 must stay free.

---

## Part 0 — What you need before starting

| Item | Detail |
|---|---|
| VM | Ubuntu 22.04/24.04, **8 GB RAM / 4 vCPU min**, reachable by SSH |
| VM IP | The LAN IP k8s will serve on — used in `export VM_IP=` below |
| GitHub account | With push access to `rimiag/smart-reach-ai` |
| PAT | Classic PAT with **`read:packages`** (image pulls) |
| `secrets.env` | A copy of `infra/k8s/secrets.env` — handed over privately, NEVER committed. If none exists: `cp infra/k8s/secrets.env.example infra/k8s/secrets.env` and fill real values (MYSQL_PASSWORD and DATABASE_URL must agree) |

> ⚠️ If this VM also runs another environment (e.g. the docker-compose
> staging on the original VM), verify 8 GB total RAM and free ports first:
> `free -h` (need ≥ 7 GiB total) and `ss -ltn | grep -E ':(30080|30081|30082)'`
> (must print nothing).

---

## Part 1 — Prepare the VM (fresh Ubuntu, one-time)

SSH in, then:

```bash
# 1.1 Tools
sudo apt-get update && sudo apt-get install -y conntrack socat curl
curl -fsSL https://get.docker.com | sudo sh          # container runtime
sudo usermod -aG docker $USER                        # log out/in after this

# 1.2 kubectl
curl -LO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl && rm kubectl

# 1.3 minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64

# 1.3b CNI plugins — REQUIRED by the none driver on k8s 1.24+. Without
#      them, minikube start dies with NOT_FOUND_CNI_PLUGINS.
CNI_PLUGIN_VERSION=$(curl -s https://api.github.com/repos/containernetworking/plugins/releases/latest | grep -oP '"tag_name":\s*"\K[^"]+')
curl -LO "https://github.com/containernetworking/plugins/releases/download/${CNI_PLUGIN_VERSION}/cni-plugins-linux-amd64-${CNI_PLUGIN_VERSION}.tgz"
sudo mkdir -p /opt/cni/bin
sudo tar -C /opt/cni/bin -xzf "cni-plugins-linux-amd64-${CNI_PLUGIN_VERSION}.tgz"
rm "cni-plugins-linux-amd64-${CNI_PLUGIN_VERSION}.tgz"

# 1.4 kustomize (the CI/CD deploy job uses "kustomize edit set image")
curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash
sudo install kustomize /usr/local/bin/kustomize && rm kustomize

# 1.5 Define the VM IP used by EVERY later step
export VM_IP=<this-vm-LAN-IP>        # e.g. 192.168.1.30 — set in EVERY new SSH session

# 1.6 Firewall (skip if ufw is inactive)
sudo ufw allow 30080/tcp && sudo ufw allow 30081/tcp && sudo ufw allow 30082/tcp
```

**✅ Gate 1:** `minikube version`, `kubectl version --client` and
`kustomize version` all print versions; `ls /opt/cni/bin` shows plugin
binaries (bridge, host-local, ...); `echo $VM_IP` shows the IP;
`curl -s http://checkip.amazonaws.com` works (the VM needs outbound
internet).

> The `none` driver runs the control plane directly on the VM, so NodePorts
> bind on `$VM_IP` itself — no port-forwarding needed, ever.

---

## Part 2 — Start the cluster

```bash
# none driver ignores --memory/--cpus and uses the whole machine - no flags.
# If this dies with NOT_FOUND_CNI_PLUGINS, Part 1.3b was skipped.
sudo minikube start --driver=none
sudo chown -R $USER $HOME/.kube                      # make kubeconfig user-readable
# Newer minikube (>= 1.39) already writes the kubeconfig to YOUR home, so
# the copy below may fail with "No such file or directory" - that is fine.
# It only matters if `kubectl get nodes` says the config is missing.
mkdir -p $HOME/.kube && sudo cp -i /root/.kube/config $HOME/.kube/config && sudo chown $USER $HOME/.kube/config
```

**✅ Gate 2:** `kubectl get nodes` → `minikube   Ready`.

---

## Part 3 — Cluster secrets (once per cluster, never in git)

```bash
# 3.1 App secret — copy secrets.env from your machine to the VM first, e.g.:
#     (on YOUR machine, repo root):
#     scp infra/k8s/secrets.env <user>@$VM_IP:/tmp/secrets.env
kubectl create namespace smartreach
kubectl -n smartreach create secret generic smartreach-env \
  --from-env-file=/tmp/secrets.env && rm /tmp/secrets.env

# 3.2 Image-pull secret for private GHCR images (name MUST be ghcr-pull)
kubectl -n smartreach create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<PAT with read:packages>
```

**✅ Gate 3:** `kubectl -n smartreach describe secret smartreach-env` lists
key names only (values never shown), and `kubectl -n smartreach get secret
ghcr-pull` exists. Confirm `MYSQL_PASSWORD` and `DATABASE_URL` in
secrets.env agreed before creating the secret.

---

## Part 4 — Point git at THIS VM (once per VM)

The frontend's API URL is baked into its bundle at BUILD time, and the
configmap tells the backend which browser origin to allow. Both must use
`$VM_IP` — do this ONCE per VM **before** the first deploy.

```bash
# 4.1 Set the repo variable so the build bakes the right URL (GitHub →
#     Settings → Variables → Actions, or from your machine):
#     gh variable set K8S_NEXT_PUBLIC_API_URL --body "http://$VM_IP:30081"

# 4.2 Edit infra/k8s/overlays/staging/patches/configmap.yaml — replace the
#     old VM IP in all three values with $VM_IP:
#       API_URL:       "http://<VM_IP>:30081"
#       FRONTEND_URL:  "http://<VM_IP>:30080"
#       CORS_ORIGINS:  "http://<VM_IP>:30080"
#     get both commits onto main (that merge IS the first deploy)
```

**✅ Gate 4:** GitHub shows the repo variable `K8S_NEXT_PUBLIC_API_URL` =
`http://$VM_IP:30081`, and `overlays/staging/patches/configmap.yaml` on
main carries the same IP in all three values.

---

## Part 5 — Let the runner deploy to this cluster (one-time)

The deploy job of `ci-cd-k8s.yml` runs on the self-hosted runner already
installed on this VM (label `staging` — same one the docker-compose Track 1
uses). It needs three things, all as the user the runner service runs as:

```bash
# 5.1 Switch to the runner user (adjust name; check with systemctl cat github-actions-runner or similar)
sudo -iu <runner-user>

# 5.2 kubectl + kustomize must be on PATH and working (Part 1 installed them
#     system-wide, so usually already true)
kubectl version --client | head -1 && kustomize version

# 5.3 KUBECONFIG must point at this cluster
kubectl get nodes            # must print minikube Ready
```

If 5.3 fails (runner user never got the kubeconfig), copy it:

```bash
# as the admin user who ran Part 2:
sudo cp -i $HOME/.kube/config /home/<runner-user>/.kube/config
sudo chown -R <runner-user>: /home/<runner-user>/.kube
```

**✅ Gate 5:** as the runner user, `kubectl get nodes` → `minikube Ready`
and `kustomize version` prints a version.

### Part 5b — Remove Argo CD (only if this cluster ran the old GitOps flow)

Clusters deployed before 2026-12-15 have Argo CD installed (~0.8 GB RAM +
NodePort 30083). Remove it WITHOUT taking the running stack down — the
`--cascade=orphan` flag is what keeps the smartreach workloads alive:

```bash
kubectl -n argocd delete application smartreach-staging --cascade=orphan
kubectl delete namespace argocd
```

Then verify the stack survived:

```bash
kubectl -n smartreach get pods     # all still Running
ss -ltn | grep 30083               # must print nothing (port reclaimed)
```

The next `ci-cd-k8s.yml` run adopts the orphaned workloads — the deploy is
a plain `kubectl apply`, which updates the same Deployments in place.

---

## Part 6 — Verification (deployment is confirmed ONLY here)

Run in order; a green workflow run alone proves nothing is on the cluster.

**V1 — The pipeline run went green**

GitHub → Actions → "Track 2 - Minikube Staging (CI/CD)" — the latest run
(build + deploy) is green. The run page shows which `k8s-sha-<sha7>` it
deployed.

**V2 — All workloads Running**

```bash
kubectl -n smartreach get pods
# mysql-0 1/1 (StatefulSet), backend, worker, scheduler, flower, frontend all 1/1 Running
```

**V3 — They run the NEW images (the commonly missed check)**

```bash
kubectl -n smartreach get deploy \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
# every app row must show :k8s-sha-<sha7> matching the run from V1
```

**V4 — Endpoints respond**

```bash
curl http://$VM_IP:30081/health        # {"status":"ok",...}
curl -sI http://$VM_IP:30080 | head -1 # HTTP/1.1 200
curl -sI http://$VM_IP:30082 | head -1 # flower
```

**V5 — Functional E2E**

```bash
# browser: http://$VM_IP:30080 -> register a user, log in (DB is empty on a new cluster)
kubectl -n smartreach logs deploy/backend | grep -E "tables|SCHEMA"   # "All required tables exist."
kubectl -n smartreach exec -it deploy/backend -- python promote_admin.py <registered-email>
# CORS proof:
curl -s -i -m 5 -X OPTIONS http://$VM_IP:30081/api/v1/auth/register \
  -H "Origin: http://$VM_IP:30080" -H "Access-Control-Request-Method: POST" | grep -i access-control
# expect: Access-Control-Allow-Origin: http://$VM_IP:30080
```

**✅ V1–V5 all pass = minikube staging is DEPLOYED AND VERIFIED.**

---

## Part 7 — Daily release / rollback / secret changes

```bash
# RELEASE
merge to main                          # that's it - the workflow builds AND deploys
GitHub: watch "Track 2 - Minikube Staging (CI/CD)" go green, then re-run V2–V4

# ROLLBACK
GitHub: Actions -> Track 2 -> Run workflow -> image_tag = k8s-sha-<old7>
(builds are skipped; that tag deploys as-is. Old tags stay in GHCR.)

# MANUAL DEBUG STATE
a manual kubectl edit persists until the next pipeline run re-applies git -
redo it as a proper manifest commit to main instead

# SECRET CHANGE (secret is out-of-band; the pipeline never touches it)
kubectl -n smartreach delete secret smartreach-env
kubectl -n smartreach create secret generic smartreach-env --from-env-file=<updated-file>
kubectl -n smartreach rollout restart deployment
```

---

## Handover checklist (give this to the next person)

1. VM credentials + its LAN IP (their `$VM_IP`)
2. `secrets.env` — privately, never via chat/commit
3. GitHub username + PAT with `read:packages`
4. This file — Parts 1–7 are the complete procedure, in order
5. Warning: if `$VM_IP` differs from the IP in
   `overlays/staging/patches/configmap.yaml` (committed git state) and the
   `K8S_NEXT_PUBLIC_API_URL` repo variable, Part 4 MUST be redone and the
   frontend rebuilt — otherwise the UI loads but API calls fail.
