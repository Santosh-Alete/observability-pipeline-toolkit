# Observability Pipeline Toolkit

Terraform modules for deploying a production-grade observability stack on AWS EKS. Covers Prometheus + Thanos, Elasticsearch with ILM, CloudWatch metric exporting, and Alertmanager routing — all as reusable, composable modules.

## Modules

| Module | Description |
|--------|-------------|
| `prometheus-stack` | Prometheus + Thanos sidecar on EKS with S3 long-term storage |
| `elasticsearch-cluster` | AWS OpenSearch/ES cluster with hot-warm-cold, ILM policies |
| `cloudwatch-exporter` | Export CloudWatch metrics to Prometheus |
| `alertmanager-config` | Alertmanager deployment with PagerDuty/Slack routing |

## Usage

```hcl
module "prometheus" {
  source = "./modules/prometheus-stack"

  cluster_name     = "production"
  namespace        = "monitoring"
  thanos_bucket    = "my-thanos-metrics"
  retention_days   = 15
  storage_size     = "100Gi"
  replicas         = 2
}

module "elasticsearch" {
  source = "./modules/elasticsearch-cluster"

  domain_name       = "prod-logs"
  instance_type     = "r6g.xlarge.search"
  instance_count    = 3
  warm_instance_type  = "ultrawarm1.medium.search"
  warm_instance_count = 2
  ebs_volume_size   = 500
  vpc_id            = var.vpc_id
  subnet_ids        = var.private_subnet_ids
}

module "cloudwatch_exporter" {
  source = "./modules/cloudwatch-exporter"

  namespace    = "monitoring"
  aws_region   = "us-east-1"
  metrics      = ["AWS/EC2", "AWS/RDS", "AWS/ECS", "AWS/ELB"]
}
```

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    EKS Cluster                       │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐ │
│  │Prometheus │  │Thanos    │  │CloudWatch         │ │
│  │  + Thanos │──│Query +   │  │Exporter           │ │
│  │  Sidecar  │  │Store GW  │  │                   │ │
│  └─────┬─────┘  └────┬─────┘  └───────────────────┘ │
│        │              │                               │
│  ┌─────▼─────┐  ┌────▼─────┐                        │
│  │Alertmanager│  │Grafana   │                        │
│  │PD + Slack  │  │Dashboards│                        │
│  └───────────┘  └──────────┘                        │
└──────────────────────┬──────────────────────────────┘
                       │
              ┌────────▼────────┐
              │  S3 (Thanos)    │
              │  Long-term      │
              │  Metric Storage │
              └─────────────────┘

┌─────────────────────────────────────────────────────┐
│              AWS OpenSearch / Elasticsearch           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Hot Nodes │  │Warm Nodes│  │Cold/Frozen│          │
│  │ (r6g.xl) │──│(ultrawarm)│──│ (S3 tier) │          │
│  └──────────┘  └──────────┘  └──────────┘          │
│  ILM: 7d hot → 30d warm → 90d cold → delete        │
└─────────────────────────────────────────────────────┘
```

## Requirements

- Terraform >= 1.5
- AWS provider >= 5.0
- Kubernetes provider >= 2.20
- Helm provider >= 2.10
- Existing EKS cluster
- S3 bucket for Thanos (created by prometheus-stack module)

## License

MIT
