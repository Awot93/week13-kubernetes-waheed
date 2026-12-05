# Week 13 - Kubernetes Practical Assignment

**Name:** Waheed Oladunjoye
**Cluster tool:** kind (kind create cluster --name lw-week13), run inside GitHub Codespaces
**Namespace:** lw-week13
**Image:** nginx:stable-alpine (container port 80)
**Prerequisites:** Docker running, kubectl, kind

## Files

- deployment.yaml - Deployment lw-web (2 replicas)
- service.yaml - ClusterIP Service lw-web
- evidence/ - command outputs from my lab

## Setup, apply and check commands

    kind create cluster --name lw-week13
    kubectl config current-context
    kubectl get nodes
    kubectl create namespace lw-week13

    kubectl apply -f deployment.yaml -f service.yaml
    kubectl -n lw-week13 rollout status deployment/lw-web --timeout=120s
    kubectl -n lw-week13 get deployments,pods,services
    kubectl -n lw-week13 get pods --show-labels
    kubectl -n lw-week13 get endpointslices -l kubernetes.io/service-name=lw-web

    # HTTP test
    kubectl -n lw-week13 port-forward service/lw-web 8080:80
    curl -I http://localhost:8080

    # Scale to 2 (deployment.yaml was then updated to replicas: 2 and re-applied)
    kubectl -n lw-week13 scale deployment/lw-web --replicas=2
    kubectl -n lw-week13 get deployment lw-web

    # In-cluster test from a temporary client pod
    kubectl -n lw-week13 run lw-client --image=busybox:1.37 --restart=Never --command -- sleep 3600
    kubectl -n lw-week13 wait --for=condition=Ready pod/lw-client --timeout=120s
    kubectl -n lw-week13 exec lw-client -- wget -T 5 -qO- http://lw-web

## What a Deployment does and why two replicas

A Deployment tells Kubernetes the desired state of an application: which image to run and how many copies. It creates a ReplicaSet that keeps that many Pods running and replaces any that fail. I started with one replica, then scaled to two. Two replicas give availability: if one Pod fails or restarts, the other still serves traffic. This happened in my lab, where one Pod restarted when the Codespace stopped and the Service kept working through the other.

## How Service selectors connect the Service to Pods

A Service does not contain Pods. It has a selector (app: lw-web), and Kubernetes keeps an EndpointSlice listing the IP addresses of all ready Pods whose labels match that selector. Traffic sent to the Service is forwarded to those addresses. My Pods carry the label app=lw-web and the Service selects app: lw-web, so they match. The Deployment selector and the Pod template labels also use app: lw-web consistently.

## Readiness probe and resources

- **Readiness probe:** an HTTP GET on / at port 80, starting after 3 seconds and repeating every 5 seconds. A Pod is only added to the Service endpoints once the probe succeeds, so traffic never reaches a Pod that is not ready.
- **Requests (100m CPU, 64Mi memory):** the amount the scheduler reserves for the container when placing it on a node.
- **Limits (250m CPU, 128Mi memory):** the maximum the container may use. CPU above the limit is throttled, and memory above the limit gets the container killed.

## The fault: symptom, diagnosis, root cause, fix, recovery

**Baseline:** before the fault, the in-cluster request returned the Nginx welcome page (evidence/05-baseline.txt).

**Fault introduced:**

    kubectl -n lw-week13 patch service lw-web --type=merge -p '{"spec":{"selector":{"app":"wrong-label"}}}'

**Symptom:** the request from the client pod failed immediately with:

    wget: can't connect to remote host (10.96.16.212): Connection refused

(evidence/06-failure.txt). I expected a timeout, but Kubernetes refuses the connection straight away when a Service has no ready backends.

**Diagnosis commands:**

    kubectl -n lw-week13 get pods --show-labels
    kubectl -n lw-week13 describe service lw-web
    kubectl -n lw-week13 get endpointslices -l kubernetes.io/service-name=lw-web -o yaml

**What the output showed** (evidence/07-diagnosis.txt):
- Both lw-web Pods were still 1/1 Running with the label app=lw-web.
- The Service selector was app=wrong-label and its Endpoints field was empty.
- The EndpointSlice had endpoints: null.

**Root cause:** the Service selector no longer matched any Pod labels, so the Service had no backends and nowhere to send traffic, even though the Pods were healthy.

**Fix:** I restored the correct selector, app: lw-web, by applying the original file:

    kubectl apply -f service.yaml

**Recovery evidence** (evidence/08-recovery.txt): the EndpointSlice listed both Pod IPs (10.244.0.3 and 10.244.0.2) again, the client request returned the Nginx page, and the Deployment showed 2/2 ready. The committed service.yaml contains only the correct selector.

## Other problems I met

- **Codespace stopped twice.** GitHub Codespaces shuts down after 30 minutes idle. This killed my lw-client pod (it went to the Failed state, and exec failed with "cannot exec into a container in a completed pod"). I deleted and recreated lw-client, then repeated the recovery test. The kind cluster and my files survived.
- **Port-forward connection refused.** My first curl to localhost:8080 failed because the port-forward was not running in its own terminal. I restarted it and got HTTP 200.
- **kubectl binary committed by mistake.** A downloaded kubectl file (59 MB) landed in the repo folder and was committed. I removed it from tracking and added it to .gitignore.
- **Local setup.** My first server (a small AWS instance, 1 GB RAM) and my work PC (no admin rights for Docker Desktop) could not run kind, so I used GitHub Codespaces.

## Evidence

The evidence/ folder holds the real outputs from my lab:

- 01-context.txt - lab context and Ready node
- 02-initial-deploy.txt - one-replica deployment, Service and endpoints
- 03-http-test.txt - HTTP 200 from the port-forward test
- 04-scaled.txt - two ready replicas after scaling
- 05-baseline.txt - successful in-cluster Service request before the fault
- 06-failure.txt - failed request with the wrong selector
- 07-diagnosis.txt - Pod labels, Service describe and EndpointSlice showing the mismatch
- 08-recovery.txt - restored selector, successful response and 2/2 replicas

## Cleanup

Run only after all evidence is saved and pushed:

    kubectl delete namespace lw-week13
    kind delete cluster --name lw-week13
