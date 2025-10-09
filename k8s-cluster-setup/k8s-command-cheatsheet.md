## Kubernetes Command Cheatsheet (Practice-Ready, Comprehensive)

> Practical commands grouped by task, with clear explanations so teammates can learn **what the command does, why you’d use it, and what to watch for**.

### 1) Context & Setup

* `kubectl version --short` — Prints the client and server (cluster) versions. Use this to confirm your `kubectl` can talk to the API server and to check for version skew (large mismatches can cause odd errors).
* `kubectl config get-contexts` — Lists all saved contexts in your kubeconfig (each context = cluster + user + default namespace). Helpful when you work with multiple clusters.
* `kubectl config current-context` — Shows which context is active right now, so you know which cluster you’re about to modify.
* `kubectl config use-context <name>` — Switches your active context. Always double-check before running mutating commands to avoid changing the wrong cluster.
* `kubectl config set-context --current --namespace=<ns>` — Sets a default namespace for the current context so you can omit `-n <ns>` in other commands.

### 2) Cluster & Nodes

* `kubectl cluster-info` — Displays the control plane endpoints (API server, DNS, etc.). Quick “is the cluster up?” sanity check.
* `kubectl get nodes -o wide` — Lists nodes with extra columns (internal/external IPs, OS, kernel, container runtime). Useful for debugging scheduling and networking.
* `kubectl describe node <node>` — Deep dive into a node: capacity/allocations, conditions (Ready, DiskPressure), taints, and recent scheduling messages. Use when pods aren’t landing on a node.

### 3) Namespaces

* `kubectl get ns` — Lists namespaces (isolated “folders” for resources). Use namespaces to separate environments or teams.
* `kubectl create ns <name>` — Creates a namespace. Often the first step before deploying anything team-scoped.
* `kubectl delete ns <name>` — Removes a namespace and **everything** inside it. Irreversible—be careful.

### 4) Workloads (Pods / Deployments)

* `kubectl get pods -A` — Shows all pods across all namespaces. Great for cluster-wide health snapshots.
* `kubectl get deploy` — Lists Deployments in the current namespace (replicas, available/unavailable counts). A quick read on app rollout health.
* `kubectl run demo --image=nginx --port=80` — Starts a **single Pod** for quick tests (not a Deployment). Handy for fast checks; not production-grade.
* `kubectl create deploy web --image=nginx:stable` — Creates a **Deployment** that manages Pods and enables rolling updates and rollback.
* `kubectl scale deploy/web --replicas=3` — Changes desired replica count. Use to handle load or to reduce cost; watch `READY` pods to confirm.
* `kubectl set image deploy/web web=nginx:alpine` — Updates a container image in a Deployment (container name here is `web`). Triggers a rolling update.
* `kubectl rollout status deploy/web` — Streams rollout progress and fails if it times out. Use after updates to ensure the new version became healthy.
* `kubectl rollout history deploy/web` — Shows previous revisions and change causes, so you know what changed and when.
* `kubectl rollout undo deploy/web --to-revision=2` — Rolls back to a prior known-good revision. Essential for quick recovery after a bad deploy.
* `kubectl delete deploy/web` — Deletes the Deployment (and its managed Pods). Services pointing at those Pods will have no endpoints afterward.

### 5) Services & Networking

* `kubectl expose deploy/web --type=ClusterIP --port=80 --target-port=80` — Creates a Service that load-balances to Pods matching the Deployment’s labels. `ClusterIP` exposes inside the cluster only (good for internal microservices).
* `kubectl get svc` — Lists Services and their cluster IPs/ports. Useful to confirm exposure and port mappings.
* `kubectl describe svc <name>` — Detailed Service view (selectors, ports, session affinity) and events. Use when traffic doesn’t reach your Pods.
* `kubectl get endpoints <name>` — Shows which Pod IPs back the Service. If empty, your selectors don’t match any Pods.
* `kubectl port-forward svc/<name> 8080:80` — Forwards local port 8080 to Service port 80. Test an internal service in your browser without exposing it externally.
* `kubectl get ingress` — Lists Ingress objects (HTTP routing at L7). Works only if an Ingress Controller (e.g., NGINX, Traefik) is installed.

### 6) Logs, Exec & Debug

* `kubectl logs <pod>` — Fetches stdout/stderr logs for the Pod’s **first container**. Add `-f` to stream. Use for quick error checks.
* `kubectl logs <pod> -c <container>` — Targets logs for a specific container in a multi-container Pod (sidecars, init containers).
* `kubectl logs -f <pod>` — Streams logs live (“tail -f” equivalent). Great during rollouts and incident response.
* `kubectl exec -it <pod> -- sh` — Opens an interactive shell **inside** a running container (if it has `sh`/`bash`). Inspect runtime state and config.
* `kubectl top pod` — Shows Pod CPU/memory usage (requires metrics-server). Use to spot hot Pods or memory leaks.
* `kubectl get events --sort-by=.lastTimestamp` — Chronological event feed (scheduling, image pulls, OOMKills). Your first stop to understand “what just happened.”
* `kubectl debug <pod> -it --image=busybox` — Attaches an ephemeral debug container to a running Pod (K8s 1.25+). Lets you troubleshoot even if the app image lacks tools.

### 7) Config & Secrets

* `kubectl create configmap app-conf --from-literal=MODE=prod` — Creates a ConfigMap from key=value literals. Mount as env vars or files to inject non-secret config.
* `kubectl create configmap app-conf --from-file=./config/` — Builds a ConfigMap from files/dirs; filenames become keys. Useful for shipping config bundles.
* `kubectl get configmap/app-conf -o yaml` — Displays the full YAML so you can review the exact stored data and structure.
* `kubectl create secret generic app-secrets --from-literal=API_KEY=xxxx` — Creates a **Secret** (base64-encoded; treat as sensitive). Prefer external secret stores for production, but this is fine for demos.
* `kubectl get secret/app-secrets -o jsonpath='{.data}'` — Outputs base64-encoded values. Decode locally (`base64 -d`) only when necessary to avoid leaking secrets in terminals/CI logs.

### 8) Storage (PV/PVC)

* `kubectl get sc` — Lists StorageClasses (provisioners + parameters). Your default StorageClass is used when a PVC omits `storageClassName`.
* `kubectl get pvc` — Shows claims for storage (requested size, status, bound PV). If `Pending`, the provisioner may be missing or quota exceeded.
* `kubectl describe pvc <name>` — Detailed binding info, capacity, access modes, events. Use to debug failed or slow bindings.
* `kubectl get pv` — Lists PersistentVolumes (actual storage chunks). Useful to see what’s available and what’s already bound.

### 9) Scheduling & Node Maintenance

* `kubectl cordon <node>` — Marks a node unschedulable to **new** Pods (existing Pods keep running). Use before maintenance or investigation.
* `kubectl uncordon <node>` — Re-allows scheduling to the node after maintenance completes.
* `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` — Safely evicts Pods so you can reboot/patch a node. DaemonSets stay; `emptyDir` data will be lost (as designed).
* `kubectl taint nodes <node> key=value:NoSchedule` — Repels Pods unless they tolerate the taint. Good for dedicating nodes to special workloads.
* `kubectl taint nodes <node> key=value:NoSchedule-` — Removes the taint (note the trailing dash). Scheduling returns to normal.

### 10) Apply / Inspect Manifests

* `kubectl apply -f k8s/` — Creates or updates resources to match your YAML in `k8s/` (declarative). Use this for GitOps-style flows.
* `kubectl diff -f k8s/` — Shows what would change **without** applying. Great for reviews and CI checks.
* `kubectl delete -f k8s/` — Removes every resource defined in that folder. Useful for clean teardown of demos/sandboxes.
* `kubectl get <kind> <name> -o yaml` — Prints the full, server-side state of any resource (e.g., `kubectl get deploy web -o yaml`). The truth of what the cluster runs.

### 11) Labels, Selectors & JSONPath

* `kubectl label pod <pod> env=dev` — Adds or updates a label on a Pod. Labels enable selection, grouping, and rollouts; keep them consistent.
* `kubectl get pods -l env=dev` — Filters Pods by label selector. Combine with other selectors for powerful queries (e.g., `-l app=web,env=dev`).
* `kubectl get pods -o jsonpath='{.items[*].metadata.name}'` — Extracts specific JSON fields with JSONPath. Use for quick scripting (e.g., feeding names into loops).

### 12) RBAC (quick lookups)

* `kubectl get sa` — Lists ServiceAccounts in the namespace. Pods run as an SA; bindings attach permissions to it.
* `kubectl get role,rolebinding -A` — Cluster-wide view of Roles and RoleBindings to see who can do what and where.
* `kubectl auth can-i get pods --as system:serviceaccount:default:sa` — Answers “Does this identity have permission to do X?” Great for debugging 403/Forbidden errors.

---

### Tips for Using This Cheatsheet in Your Repo

* **Consistency first:** Prefer declarative (`apply`) over imperative (`create`, `run`) for real deployments. Use imperative in examples for fast learning only.
* **Be namespace-explicit in scripts:** In CI or prod scripts, pass `-n <namespace>` to avoid surprises.
* **Redact secrets in outputs:** Avoid `kubectl get secret -o yaml` in docs or CI logs.
* **Add examples as tasks:** Consider turning sections into hands-on labs (e.g., “scale up → check rollout → rollback”).
