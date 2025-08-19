
# Kubernetes YAML Prompts Portfolio

This repository contains a collection of prompts for generating and analyzing Kubernetes manifests. Each prompt is paired with an example manifest from the `yaml/` directory.

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
|------|--------|-------------|---------|
| app.yaml | Generate a simple Pod manifest with one container exposing port 8000 | Basic Pod manifest with single container | [app.yaml](yaml/app.yaml) |
| app-livenessProbe.yaml | Add a liveness probe to a Pod for container health checking | Ensures container restarts if unhealthy | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| app-readinessProbe.yaml | Add a readiness probe to a Pod to check service availability | Marks Pod ready only when service is responsive | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| app-volumeMounts.yaml | Add volume mounts to a Pod container | Mount hostPath volumes inside container | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| app-cronjob.yaml | Create a CronJob manifest to run a command periodically | Schedules periodic jobs | [app-cronjob.yaml](yaml/app-cronjob.yaml) |
| app-job.yaml | Create a Job manifest to run a one-time task | Executes tasks with persistent disk access | [app-job.yaml](yaml/app-job.yaml) |
| app-multicontainer.yaml | Create a Pod with multiple containers sharing a volume | Demonstrates multi-container Pod pattern | [app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| app-resources.yaml | Specify resource requests and limits for a Pod container | Ensures proper CPU and memory allocation | [app-resources.yaml](yaml/app-resources.yaml) |
| app-secret-env.yaml | Use secrets as environment variables in a Pod | Inject sensitive data securely | [app-secret-env.yaml](yaml/app-secret-env.yaml) |

## Directory structure

```
.
├── README.md
└── yaml
    ├── app.yaml
    ├── app-livenessProbe.yaml
    ├── app-readinessProbe.yaml
    ├── app-volumeMounts.yaml
    ├── app-cronjob.yaml
    ├── app-job.yaml
    ├── app-multicontainer.yaml
    ├── app-resources.yaml
    └── app-secret-env.yaml
```
