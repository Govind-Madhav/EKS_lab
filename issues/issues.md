# Lab Issues

Use these intentionally faulty inputs to practice diagnosing each issue. Do not apply the corrected files until the issue has been observed and diagnosed. Recovery steps and corrected YAML are in [how-to-fix.md](../fixes/how-to-fix.md) and the `fixes` folder.

## Module 1: Cluster Configuration

Apply [eks-cluster-config-broken.yaml](eks-cluster-config-broken.yaml). It contains two independent errors: Kubernetes version `1.28` is no longer supported, and `albumMigration` is not a valid `withAddonPolicies` field. `eksctl` reports the unknown field first; correcting that reveals the version error.

## Module 2: API Startup

Apply [01-backend-broken.yaml](01-backend-broken.yaml). The Deployment starts Node with a nonexistent script, causing `CrashLoopBackOff` and a module-not-found error in its logs.

## Module 3: Service Discovery

Apply [02-services-and-frontend-broken.yaml](02-services-and-frontend-broken.yaml). The API Service selects `taskmaster-wrong-label` while the backend pods use `app=taskmaster`; its endpoints remain empty.

## Module 4: Secret Reference

Apply [03-config-and-secrets.yaml](../fixes/03-config-and-secrets.yaml) first, then [03-backend-broken.yaml](03-backend-broken.yaml). The Deployment references `INVALID_KEY`, so its pod enters `CreateContainerConfigError`.

## Module 5: EBS Storage

Apply [04-storage-and-db.yaml](04-storage-and-db.yaml) before installing the EBS CSI driver. The PVC remains `Pending` and its events report that `ebs.csi.aws.com` is not registered.

## Module 6: Ingress Discovery

Use [05-ingress-routing.yaml](05-ingress-routing.yaml) after setting both lab public subnets' `kubernetes.io/role/elb` tag to `0`. The AWS Load Balancer Controller cannot discover public subnets, leaving the Ingress address blank.

## Module 7: Memory Limits

Apply [06-oom-simulation.yaml](06-oom-simulation.yaml). The process continuously allocates memory without a bound and is terminated with `OOMKilled` (exit code 137).
