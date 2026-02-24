# Install EKS

## Create Cluster using Fargate

eksctl create cluster --name demo-cluster --region us-east-1 --fargate

## Delete Cluster

eksctl delete cluster --name demo-cluster --region us-east-1
