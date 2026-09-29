# How to Fix the Lab Issues

Start from the matching faulty input in [the issues folder](../issues/issues.md). Diagnose before applying the corresponding fix. Run commands from the workspace root unless noted otherwise.

## Module 1: Cluster Provisioning

### Trigger the configuration errors

```bash
eksctl create cluster -f lab_files/issues/eks-cluster-config-broken.yaml
```

Fix `albumMigration` to `albIngress` in the issue file, then retry to expose the unsupported Kubernetes version.

### Inspect supported Kubernetes versions

```bash
aws eks describe-cluster-versions --region us-east-1 \
  --query 'clusterVersions[].clusterVersion' --output table
```

Use [eks-cluster-config.yaml](eks-cluster-config.yaml) with a supported version.

### Create and verify the cluster

```bash
eksctl create cluster -f lab_files/fixes/eks-cluster-config.yaml
aws eks update-kubeconfig --region us-east-1 --name taskmaster-eks-cluster
kubectl get nodes -o wide
```

## Module 2: API CrashLoopBackOff

### Deploy the broken API

Apply [the broken API](../issues/01-backend-broken.yaml):

```bash
kubectl apply -f lab_files/issues/01-backend-broken.yaml
kubectl get pods -l tier=backend
```

### Inspect the pod and logs

```bash
kubectl describe pod -l app=taskmaster,tier=backend
kubectl logs -l app=taskmaster,tier=backend
```

The logs identify the nonexistent startup script. Apply [01-backend-deployment.yaml](01-backend-deployment.yaml):

### Apply the fix and verify recovery

```bash
kubectl apply -f lab_files/fixes/01-backend-deployment.yaml
kubectl rollout status deployment/taskmaster-api
kubectl get pods -l tier=backend
```

## Module 3: Service Selectors

### Apply the mismatched selector

Apply [the mismatched-selector manifest](../issues/02-services-and-frontend-broken.yaml) and observe empty endpoints:

```bash
kubectl apply -f lab_files/issues/02-services-and-frontend-broken.yaml
kubectl get endpoints taskmaster-api-service
```

### Compare the selector and pod labels

Compare the selector with pod labels:

```bash
kubectl get service taskmaster-api-service -o jsonpath='{.spec.selector}'
kubectl get pods --show-labels
```

The selector should match `app=taskmaster,tier=backend`.

### Apply the corrected Service

Apply [02-services-and-frontend.yaml](02-services-and-frontend.yaml):

```bash
kubectl apply -f lab_files/fixes/02-services-and-frontend.yaml
kubectl get endpoints taskmaster-api-service
kubectl get svc taskmaster-web-service -w
```

## Module 4: Secret Reference

### Deploy the invalid Secret reference

Create the ConfigMap and Secret, then apply the broken Deployment:

```bash
kubectl apply -f lab_files/fixes/03-config-and-secrets.yaml
kubectl apply -f lab_files/issues/03-backend-broken.yaml
kubectl get pods -l tier=backend
```

The pod event identifies `INVALID_KEY`.

### Inspect the pod event and Secret keys

Use the describe output and inspect the available keys. Then apply [03-backend-updated.yaml](03-backend-updated.yaml), which references `DB_USER`:

```bash
kubectl describe pod -l tier=backend
kubectl get secret taskmaster-db-secret -o jsonpath='{.data}'
```

### Apply the corrected deployment

```bash
kubectl apply -f lab_files/fixes/03-backend-updated.yaml
kubectl rollout status deployment/taskmaster-api
kubectl get pods -l tier=backend
```

## Module 5: EBS CSI

### Create the claim before the driver

Create the claim before installing the CSI driver:

```bash
kubectl apply -f lab_files/issues/04-storage-and-db.yaml
kubectl get pvc,pv
kubectl describe pvc taskmaster-db-pvc
kubectl get pods -n kube-system | grep ebs-csi
```

The claim events identify the missing driver.

### Install the driver and verify the claim

First associate OIDC and create the IRSA role. If these already succeeded, do not repeat them:

```bash
eksctl utils associate-iam-oidc-provider --cluster taskmaster-eks-cluster --approve
eksctl create iamserviceaccount --cluster taskmaster-eks-cluster --namespace kube-system --name ebs-csi-controller-sa --role-name eksctl-taskmaster-ebs-csi-role --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy --approve
SERVICE_ACCOUNT_ROLE_ARN=$(aws iam get-role --role-name eksctl-taskmaster-ebs-csi-role --query 'Role.Arn' --output text)
```

For an existing add-on, inspect its health. If it is `CREATE_FAILED` with a `ConfigurationConflict` for the ServiceAccount label, delete only that failed add-on entry and wait for deletion. Keep the existing IRSA role and Kubernetes service account:

```bash
aws eks describe-addon --region us-east-1 --cluster-name taskmaster-eks-cluster --addon-name aws-ebs-csi-driver --query 'addon.{status:status,issues:health.issues}' --output yaml
aws eks delete-addon --region us-east-1 --cluster-name taskmaster-eks-cluster --addon-name aws-ebs-csi-driver
aws eks wait addon-deleted --region us-east-1 --cluster-name taskmaster-eks-cluster --addon-name aws-ebs-csi-driver
```

Create the add-on with conflict resolution set to `OVERWRITE`, then wait for it to become active:

```bash
aws eks create-addon --region us-east-1 --cluster-name taskmaster-eks-cluster --addon-name aws-ebs-csi-driver --service-account-role-arn "$SERVICE_ACCOUNT_ROLE_ARN" --resolve-conflicts OVERWRITE
aws eks wait addon-active --region us-east-1 --cluster-name taskmaster-eks-cluster --addon-name aws-ebs-csi-driver
aws eks describe-addon --region us-east-1 --cluster-name taskmaster-eks-cluster --addon-name aws-ebs-csi-driver --query 'addon.{status:status,issues:health.issues}' --output yaml
```

Do not continue until the status is `ACTIVE`. The Pod Identity recommendation is informational here; this setup binds the add-on to the existing IRSA role.

```bash
kubectl get pods -n kube-system | grep ebs-csi
kubectl get pvc,pv
```

### Fix PostgreSQL initialization on EBS

After the claim binds, inspect the database container's previous logs if the pod is restarting:

```bash
kubectl get pods -l tier=database
kubectl logs -l tier=database -c postgres --previous
```

If PostgreSQL reports that `/var/lib/postgresql/data` contains `lost+found`, the PVC root is mounted directly as `PGDATA`. Apply the [fixed storage and database manifest](04-storage-and-db.yaml), which stores the database files in a subdirectory:

```bash
kubectl apply -f lab_files/fixes/04-storage-and-db.yaml
kubectl rollout status deployment/taskmaster-db
kubectl get pods -l tier=database
kubectl get pvc,pv
```

## Module 6: Ingress Subnet Discovery

### Install the controller

Install the AWS Load Balancer Controller:

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
POLICY_ARN="arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy"
eksctl create iamserviceaccount --cluster=taskmaster-eks-cluster --namespace=kube-system --name=aws-load-balancer-controller --role-name eksctl-taskmaster-lbc-role --attach-policy-arn="${POLICY_ARN}" --approve
helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=taskmaster-eks-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --disable-openapi-validation
```

### Create the discovery failure

On the two public subnets created for this lab only, set the public-load-balancer discovery tag to `0`, then apply [05-ingress-routing.yaml](../issues/05-ingress-routing.yaml):

```bash
aws ec2 create-tags --resources <PUBLIC_SUBNET_ID_1> <PUBLIC_SUBNET_ID_2> --tags Key=kubernetes.io/role/elb,Value=0
kubectl apply -f lab_files/issues/05-ingress-routing.yaml
kubectl get ingress taskmaster-ingress
```

### Inspect logs and correct the subnet tags

Inspect the controller logs. Then change the tag to `1` and add the cluster tag:

```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
aws ec2 create-tags --resources <PUBLIC_SUBNET_ID_1> <PUBLIC_SUBNET_ID_2> --tags Key=kubernetes.io/role/elb,Value=1 Key=kubernetes.io/cluster/taskmaster-eks-cluster,Value=shared
kubectl get ingress taskmaster-ingress --watch
```

## Module 7: Memory and Autoscaling

### Deploy and inspect the OOM workload

Apply the memory leak workload and inspect its restarts:

```bash
kubectl apply -f lab_files/issues/06-oom-simulation.yaml
kubectl get pods -l app=memory-leak
kubectl describe pod -l app=memory-leak
```

The process grows an array without a bound. Replace it with [06-oom-fixed.yaml](06-oom-fixed.yaml), which stops the leak and defines resource requests and limits.

### Apply the fixed workload

```bash
kubectl apply -f lab_files/fixes/06-oom-fixed.yaml
kubectl rollout status deployment/memory-leak-app
kubectl get pods -l app=memory-leak
```

```bash
kubectl run load-generator --image=busybox:1.36 --restart=Never --rm -i -- sh -c 'i=0; while [ "$i" -lt 20 ]; do (while true; do wget -q -O- http://taskmaster-api-service:3000 >/dev/null; done) & i=$((i+1)); done; wait'
```

### Install metrics and configure autoscaling

Install metrics and configure the API HPA:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl set resources deployment/taskmaster-api --requests=cpu=100m,memory=128Mi --limits=cpu=250m,memory=256Mi
kubectl autoscale deployment taskmaster-api --name=taskmaster-api-hpa --cpu-percent=50 --min=2 --max=8
kubectl get hpa taskmaster-api-hpa
```

## Final Verification and Cleanup

Run the checks before cleanup:

```bash
kubectl get pods,svc,pvc,ingress,hpa
```

The commands below permanently delete this lab's Kubernetes workloads, externally provisioned load balancers, EBS storage, IAM service-account roles, controller policy, and EKS cluster networking. Confirm your AWS account and region first. Only use the subnet IDs created for this lab.

### Remove workloads and external endpoints

Delete the Ingress and LoadBalancer Service while their controllers are still running so AWS can remove their load balancers:

```bash
kubectl delete ingress taskmaster-ingress --ignore-not-found --wait=true
kubectl delete service taskmaster-web-service --ignore-not-found --wait=true
```

Delete the HPA and workloads, then remove the PVC after the database pod has detached its volume:

```bash
kubectl delete hpa taskmaster-api-hpa --ignore-not-found --wait=true
kubectl delete deployment taskmaster-db taskmaster-web taskmaster-api memory-leak-app --ignore-not-found --wait=true
kubectl delete service taskmaster-api-service --ignore-not-found --wait=true
kubectl delete pvc taskmaster-db-pvc --ignore-not-found --wait=true
kubectl delete storageclass ebs-gp3-sc --ignore-not-found
kubectl delete configmap taskmaster-config --ignore-not-found
kubectl delete secret taskmaster-db-secret --ignore-not-found
```

Confirm the PVC and load balancer resources are gone before uninstalling their controllers:

```bash
kubectl get pvc,pv,ingress,svc
```

### Remove add-ons and IAM resources

Uninstall the AWS Load Balancer Controller and EBS CSI add-on, then delete the IRSA service accounts created for them:

```bash
helm uninstall aws-load-balancer-controller --namespace kube-system --ignore-not-found
eksctl delete addon --name aws-ebs-csi-driver --cluster taskmaster-eks-cluster --region us-east-1
eksctl delete iamserviceaccount --cluster taskmaster-eks-cluster --namespace kube-system --name aws-load-balancer-controller --region us-east-1
eksctl delete iamserviceaccount --cluster taskmaster-eks-cluster --namespace kube-system --name ebs-csi-controller-sa --region us-east-1
```

Delete the customer-managed policy created for the Load Balancer Controller:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws iam delete-policy --policy-arn "arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy"
```

If this cluster's OIDC provider is dedicated to this lab and no remaining IAM roles use it, remove it before deleting the cluster:

```bash
OIDC_ISSUER=$(aws eks describe-cluster --region us-east-1 --name taskmaster-eks-cluster --query 'cluster.identity.oidc.issuer' --output text)
OIDC_PROVIDER_ARN="arn:aws:iam::${ACCOUNT_ID}:oidc-provider/${OIDC_ISSUER#https://}"
aws iam delete-open-id-connect-provider --open-id-connect-provider-arn "$OIDC_PROVIDER_ARN"
```

### Delete the EKS cluster

Finally, let eksctl delete the cluster, node group, CloudFormation stacks, VPC, NAT gateways, and related cluster networking:

```bash
eksctl delete cluster --name taskmaster-eks-cluster --region us-east-1
```

Verify that the cluster no longer exists:

```bash
eksctl get cluster --region us-east-1
aws eks list-clusters --region us-east-1
```
