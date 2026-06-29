# External Secrets Failure Troubleshooting on Amazon EKS

## 📌 Overview

This project demonstrates how to troubleshoot an application startup failure caused by an External Secrets synchronization issue in Amazon EKS.

The exercise simulates a production incident where an application fails to retrieve a database password because the External Secrets Operator loses permission to access AWS Secrets Manager.

---

# Incident

## Problem Statement

Application startup failure.

```
FATAL:
Database password not found
Environment Variable DB_PASSWORD missing
```

External Secret Status

```
READY=False
STATUS=SecretSyncedError
```

Root Cause

```
AccessDeniedException

User is not authorized to perform:

secretsmanager:GetSecretValue
```

---

# Objective

* Deploy External Secrets Operator on Amazon EKS.
* Store application credentials in AWS Secrets Manager.
* Configure IAM Roles for Service Accounts (IRSA).
* Synchronize AWS Secrets to Kubernetes Secrets.
* Deploy an application that consumes Kubernetes Secrets.
* Simulate an IAM permission failure.
* Investigate and resolve the issue.

---

# Architecture

```
                   AWS Secrets Manager
                           │
                           ▼
              External Secrets Operator
                           │
                           ▼
                 Kubernetes Secret
                           │
                           ▼
                  Application Pod
                           │
                           ▼
                Environment Variables
             DB_USERNAME / DB_PASSWORD
```

---

# Technologies Used

* Amazon EKS
* Kubernetes
* External Secrets Operator
* AWS Secrets Manager
* IAM
* IRSA (IAM Roles for Service Accounts)
* Helm
* eksctl
* kubectl
* BusyBox

---

# Project Structure

```
External-Secrets-Failure/

│── deployment.yaml
│── secretstore.yaml
│── clustersecretstore.yaml
│── externalsecret.yaml
│── external-secrets-policy.json
└── README.md
```

---

# Deployment Steps

## 1. Create EKS Cluster

```bash
eksctl create cluster \
--name external-secrets-failure \
--region us-east-1 \
--nodes 2
```

---

## 2. Install External Secrets Operator

```bash
helm repo add external-secrets https://charts.external-secrets.io

helm repo update

helm install external-secrets external-secrets/external-secrets \
-n external-secrets \
--create-namespace
```

---

## 3. Create AWS Secret

```bash
aws secretsmanager create-secret \
--name database-secret \
--secret-string '{"username":"admin","password":"Password@123"}' \
--region us-east-1
```

---

## 4. Configure IRSA

Associate OIDC Provider

```bash
eksctl utils associate-iam-oidc-provider \
--cluster external-secrets-failure \
--region us-east-1 \
--approve
```

Create IAM Policy

```bash
aws iam create-policy \
--policy-name ExternalSecretsPolicy \
--policy-document file://external-secrets-policy.json
```

Create IAM Service Account

```bash
eksctl create iamserviceaccount \
--cluster external-secrets-failure \
--namespace external-secrets \
--name external-secrets \
--attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ExternalSecretsPolicy \
--override-existing-serviceaccounts \
--approve
```

---

## 5. Configure ClusterSecretStore

```bash
kubectl apply -f clustersecretstore.yaml
```

---

## 6. Configure ExternalSecret

```bash
kubectl apply -f externalsecret.yaml
```

---

## 7. Verify Secret Synchronization

```bash
kubectl get clustersecretstore

kubectl get externalsecret

kubectl get secret
```

Expected

```
ClusterSecretStore
READY=True

ExternalSecret
READY=True

db-secret
```

---

## 8. Deploy Application

```bash
kubectl apply -f deployment.yaml
```

Verify

```bash
kubectl logs deployment/secret-app
```

Output

```
Application Started

Username=admin

Password=Password@123
```

---

# Simulating the Failure

Detach the IAM Policy

```bash
aws iam detach-role-policy \
--role-name <IRSA_ROLE_NAME> \
--policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ExternalSecretsPolicy
```

Restart External Secrets

```bash
kubectl rollout restart deployment external-secrets \
-n external-secrets
```

---

# Failure Symptoms

External Secret

```
READY=False

STATUS=SecretSyncedError
```

Controller Logs

```
AccessDeniedException

User is not authorized to perform:

secretsmanager:GetSecretValue
```

Application

```
Database password not found

Environment Variable DB_PASSWORD missing
```

---

# Investigation

## Check External Secret

```bash
kubectl describe externalsecret database-secret
```

---

## Check Controller Logs

```bash
kubectl logs deployment/external-secrets \
-n external-secrets
```

---

## Root Cause Analysis

### AWS Issue

✅ Yes

The IAM Role attached through IRSA no longer has permission to call:

```
secretsmanager:GetSecretValue
```

---

### Kubernetes Issue

❌ No

* External Secrets Operator is running.
* ClusterSecretStore is healthy.
* IRSA is configured correctly.

Kubernetes itself is functioning as expected.

---

### Secret Issue

❌ No

The secret still exists in AWS Secrets Manager.

The application cannot access it because IAM authorization fails.

---

# Resolution

Reattach the IAM Policy

```bash
aws iam attach-role-policy \
--role-name <IRSA_ROLE_NAME> \
--policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/ExternalSecretsPolicy
```

Restart External Secrets

```bash
kubectl rollout restart deployment external-secrets \
-n external-secrets
```

Verify

```bash
kubectl get externalsecret
```

Expected

```
READY=True

STATUS=SecretSynced
```

---

# Useful Commands

View ClusterSecretStore

```bash
kubectl get clustersecretstore
```

View ExternalSecret

```bash
kubectl get externalsecret
```

Describe ExternalSecret

```bash
kubectl describe externalsecret database-secret
```

View Kubernetes Secret

```bash
kubectl get secret
```

View External Secrets Logs

```bash
kubectl logs deployment/external-secrets \
-n external-secrets
```

Restart External Secrets

```bash
kubectl rollout restart deployment external-secrets \
-n external-secrets
```

---

# Learning Outcomes

* Amazon EKS
* AWS Secrets Manager
* External Secrets Operator
* IAM Roles for Service Accounts (IRSA)
* IAM Policy Management
* Kubernetes Secrets
* ClusterSecretStore
* Secret Synchronization
* Production Troubleshooting
* Root Cause Analysis

---

# Outcome

Successfully simulated and resolved a production-grade External Secrets failure by identifying an IAM permission issue that prevented the External Secrets Operator from accessing AWS Secrets Manager. Restoring the required IAM policy allowed secret synchronization to resume and the application to retrieve its database credentials successfully.
