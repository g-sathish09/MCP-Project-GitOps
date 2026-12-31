# AWS setup steps that are not managed by GitOps

Run these after creating or rebuilding the cluster or database. Argo CD does not apply them.

## 1. Let pods reach each other on port 80 (node to node)

Symptom without it: the frontend returns 504 when it runs on a different node from nginx.

With `terraform-aws-modules/eks` v20, add this inside `module "eks"` in `2-eks/main.tf`:

```hcl
node_security_group_additional_rules = {
  ingress_self_http = {
    description = "Node to node HTTP"
    protocol    = "tcp"
    from_port   = 80
    to_port     = 80
    type        = "ingress"
    self        = true
  }
}
```

If the rule was already added by hand, delete or import it before `terraform apply`, or the apply fails on a duplicate.

By CLI instead:

```bash
NODE_SG=<node security group id>
aws ec2 authorize-security-group-ingress --region ap-southeast-2 \
  --group-id "$NODE_SG" --protocol tcp --port 80 --source-group "$NODE_SG"
```

## 2. Let the cluster reach RDS

Needed while RDS is public and in a different VPC from EKS.
Symptom without it: `auth-service` never becomes ready.

The NAT IP changes when the network is rebuilt, so look it up:

```bash
VPC_ID=<EKS VPC id>
DB_SG=<RDS security group id>
NAT_IP=$(aws ec2 describe-nat-gateways --region ap-southeast-2 \
  --filter Name=vpc-id,Values="$VPC_ID" Name=state,Values=available \
  --query 'NatGateways[0].NatGatewayAddresses[0].PublicIp' --output text)
aws ec2 authorize-security-group-ingress --region ap-southeast-2 \
  --group-id "$DB_SG" --protocol tcp --port 5432 --cidr "$NAT_IP/32"
```

## 3. Other things to set for a new environment

- Database host: `base/auth-service/configmap.yaml` and `base/user-service/configmap.yaml`.
  `base/configmap.yaml` and `base/platform-config/configmap.yaml` still hold old hostnames.
- Cluster secret `mcp-secrets`: create it from `base/secret.example.yaml` with real values,
  outside Git. `OPENAI_API_KEY` must hold a Groq key (`gsk_...`).
- The ingress has no host or TLS, so the app is served over plain HTTP on the load balancer URL.
  Use it for testing only.
