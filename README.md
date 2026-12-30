# Task Manager on Amazon EKS

The class example of Aviz Academy for GitHub Actions and Amazon EKS: one push builds, scans and deploys an application of five services.

Lab guide: *DevOps Handbook*, Chapter 35. The commands are in [steps.txt](steps.txt).

## The application

| Folder | What it does | Written in | Port |
|---|---|---|---|
| `frontend` | The pages in the browser | React, served by nginx | 80 |
| `user-service` | Sign up, sign in | Node.js | 3001 |
| `task-service` | Tasks: create, change, delete | Node.js | 3002 |
| `notification-service` | Mails for new tasks | Node.js | 3003 |
| `analytics-service` | Numbers and charts | Python (FastAPI) | 3004 |

Inside the cluster also run MongoDB (users), PostgreSQL (tasks), Redis (notifications) and Jaeger (traces). They keep their data in the pod: when the pod goes, the data goes. That is fine for a lab and wrong for real work.

## The pipeline

`.github/workflows/ci-cd.yml` starts on every push to `main`:

1. `secrets-scan`, `dependency-scan`, `code-quality`: three reusable workflows, all at the same time. They report and do not stop the run.
2. `detect-changes`: which folders changed?
3. `build-push`: build only those services, scan each image with Trivy, push it to Amazon ECR.
4. `deploy`: put the new tags into the Kubernetes files with Kustomize, `kubectl apply`, wait for the new pods.

`sonarcloud.yml` is optional and starts by hand only. It needs an account at SonarQube Cloud.

## Before the first run

- An EKS cluster with the AWS Load Balancer Controller
- Five repositories in Amazon ECR
- An IAM role for GitHub Actions (rights: `github-role-policy.json`) with access to the namespace `task-management`
- Three secrets in the repository: `AWS_ROLE_ARN`, `AWS_ACCOUNT_ID`, `EKS_CLUSTER_NAME`

## The history

The files are at the start of the lab, so you can do every step yourself. The commits in between are the pushes of Chapter 35, in the same order: a new welcome text, more CPU, a guard that really stops, and one deployment at a time. Look at one with `git show COMMIT`. The made-up keys in them are listed in `.gitleaksignore`.

## It costs money

An EKS cluster, two servers and a load balancer are billed by the hour, also when nobody uses them. Delete everything after the lab: the last part of `steps.txt`.

The passwords in `k8s/` are practice values. Real ones do not belong in Git.
