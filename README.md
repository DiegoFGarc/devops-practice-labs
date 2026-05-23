# DevOps Lab: Flask App on AWS ECS Fargate

A hands-on lab covering the full DevOps lifecycle: containerization, infrastructure as code, and CI/CD — using AWS ECR, ECS Fargate, Terraform, and GitHub Actions.

---

## Architecture

```
Developer
   │
   ├── git push ──► GitHub ──► GitHub Actions
   │                                  │
   │                           1. Build image
   │                           2. Push to ECR ──────────────────────┐
   │                           3. Deploy to ECS                     │
   │                                                                │
   └── terraform apply ──► AWS                                      │
                            │                                       │
                            ├── VPC + Subnets                       │
                            ├── ECR Repository ◄─────────────────── ┘
                            ├── ECS Cluster
                            │     └── Fargate Service ◄── Task Definition (image from ECR)
                            └── ALB ──► Internet (port 80)
                                  │
                                  └──► ECS Tasks (port 5000)

User ──► http://<alb-dns-name> ──► ALB ──► ECS Task ──► Flask App
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python / Flask | Web application |
| Docker | Containerization |
| Amazon ECR | Private Docker image registry |
| Amazon ECS Fargate | Serverless container orchestration |
| Application Load Balancer | Distributes traffic, exposes the app publicly |
| Terraform | Infrastructure as Code |
| GitHub Actions | CI/CD pipeline |

---

## Project Structure

```
devops-practice-labs/
├── app/
│   ├── app.py              # Flask application
│   ├── requirements.txt    # Python dependencies
│   ├── Dockerfile          # Container image definition
│   └── .dockerignore
├── terraform/
│   ├── main.tf             # Provider configuration
│   ├── variables.tf        # Input variables
│   ├── outputs.tf          # Useful values after apply
│   ├── vpc.tf              # Network (VPC, subnets, IGW)
│   ├── ecr.tf              # Container registry
│   ├── iam.tf              # Permissions for ECS
│   ├── sg.tf               # Security groups (firewalls)
│   ├── alb.tf              # Load balancer
│   └── ecs.tf              # Cluster, task definition, service
├── .github/
│   └── workflows/
│       └── deploy.yml      # CI/CD pipeline
└── README.md
```

---

## Prerequisites

Before starting, make sure you have:

- [ ] [AWS CLI](https://aws.amazon.com/cli/) installed and configured (`aws configure`)
- [ ] [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.6
- [ ] [Docker Desktop](https://www.docker.com/products/docker-desktop/) running
- [ ] A GitHub account with a repository for this project
- [ ] An AWS account with permissions for: ECR, ECS, EC2 (VPC/ALB/SG), IAM, CloudWatch Logs

---

## Phase 1 — Run the App Locally with Docker

Verify the app works before touching any cloud infrastructure.

```bash
# 1. Build the image
cd app
docker build -t devops-lab:local .

# 2. Run the container
docker run -p 5000:5000 devops-lab:local

# 3. Test all endpoints (open a new terminal)
curl http://localhost:5000/
curl http://localhost:5000/health
curl http://localhost:5000/info
```

Expected responses:
- `/`       → `{"message": "Hello from DevOps Lab!", "status": "running"}`
- `/health` → `{"status": "healthy"}`
- `/info`   → `{"app": "devops-lab", "version": "1.0.0", "environment": "production"}`

---

## Phase 2 — Provision Infrastructure with Terraform

```bash
cd ../terraform

# (Optional) Create a tfvars file to override defaults
cat > terraform.tfvars <<EOF
aws_region = "us-east-1"
app_name   = "devops-lab"
EOF

# Initialize Terraform (downloads the AWS provider)
terraform init

# Preview what will be created (no changes yet)
terraform plan

# Create all resources (~3-5 minutes)
terraform apply

# Get the outputs — save these, you'll need them
terraform output
```

Key outputs:
- `ecr_repository_url` — where you will push Docker images
- `alb_dns_name` — the public URL of your app

> **Note:** The ECS service will show as PENDING on the first apply because there is no image in ECR yet. Complete Phase 3 to fix this.

---

## Phase 3 — Push the First Image to ECR Manually

```bash
# Get your ECR URL from Terraform output
ECR_URL=$(terraform output -raw ecr_repository_url)
AWS_REGION="us-east-1"
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Authenticate Docker with ECR
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $ECR_URL

# Tag and push the image you built in Phase 1
cd ../app
docker build -t $ECR_URL:latest .
docker push $ECR_URL:latest

# Force ECS to pull the new image
aws ecs update-service \
  --cluster devops-lab \
  --service devops-lab-service \
  --force-new-deployment \
  --region $AWS_REGION
```

After ~1-2 minutes, open the ALB DNS name in your browser.

---

## Phase 4 — Automate with GitHub Actions

Every push to `main` that changes `app/` will now automatically build and deploy.

**Step 1 — Add GitHub Secrets**

Go to your GitHub repository → Settings → Secrets and variables → Actions, and add:

| Secret name | Value |
|-------------|-------|
| `AWS_ACCESS_KEY_ID` | Your IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | Your IAM user secret key |
| `AWS_REGION` | `us-east-1` |

**Step 2 — Push a change and watch the pipeline**

```bash
# Make a small change to the app
echo "# updated" >> app/app.py

git add app/app.py
git commit -m "trigger CI/CD pipeline"
git push origin main
```

**Step 3 — Verify the deployment**

Go to GitHub → Actions and watch the pipeline run. Once it completes, refresh the ALB URL — you should see your change live.

---

## Common Interview Questions

Practice answering these before your interview:

1. **What is the difference between ECR and Docker Hub?**
   ECR is AWS's private registry — images stay inside your account, are scanned for CVEs, and integrate natively with ECS/IAM. Docker Hub is public by default and external to AWS.

2. **What is a Task Definition in ECS?**
   A versioned blueprint that defines what container image to run, how much CPU/memory to allocate, what environment variables to set, and where to send logs. Similar to a Pod spec in Kubernetes.

3. **How does Fargate differ from the EC2 launch type?**
   With Fargate you don't provision or manage any EC2 instances — AWS runs your containers on managed infrastructure. With EC2 launch type you manage the underlying instances (patching, scaling, capacity).

4. **What is a Target Group and why does ECS use `target_type = "ip"`?**
   A Target Group is the ALB's list of backends to send requests to. ECS Fargate tasks don't have a fixed EC2 host, so the ALB registers tasks by their private IP address (`target_type = "ip"`).

5. **How does Terraform state work?**
   Terraform records the real-world state of your infrastructure in a state file (`terraform.tfstate`). On each `apply`, it compares the desired config with the recorded state to compute a diff and make only the necessary changes.

6. **What is the ECS Task Execution Role?**
   An IAM role assumed by the ECS agent (not your app) that grants it permission to pull images from ECR and write logs to CloudWatch. Without it, ECS cannot start your container.

7. **How do you roll back a bad ECS deployment?**
   Register the previous task definition revision and update the service to use it: `aws ecs update-service --task-definition <family>:<previous-revision>`. With GitHub Actions you can also re-run a previous successful workflow.

8. **What is the difference between an ECS Task and an ECS Service?**
   A Task is a single running instance of a Task Definition (like a process). A Service is the controller that ensures a desired number of Tasks are always running, replaces unhealthy ones, and integrates with the load balancer.

9. **Why does the Terraform ECS service have `lifecycle { ignore_changes = [task_definition] }`?**
   Because GitHub Actions updates the task definition on every deploy. Without this, `terraform apply` would undo the CI/CD deployment by reverting to the Terraform-managed image tag.

10. **What is the role of the Application Load Balancer in this architecture?**
    The ALB is the single public entry point. It health-checks ECS tasks via `/health`, distributes traffic across healthy tasks, and allows zero-downtime deployments by only routing traffic to tasks that pass the health check.

---

## Cleanup

When you are done, destroy all AWS resources to avoid charges:

```bash
cd terraform
terraform destroy
```

> **Warning:** This will permanently delete all resources created by Terraform, including the ECR repository and all stored images.
