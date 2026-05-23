# DevOps Lab: Deploy a Flask App to AWS ECS Fargate

In this lab you will take a pre-built Flask application and build the entire DevOps pipeline around it from scratch — containerization, cloud infrastructure, and CI/CD automation.

**Time estimate:** 5-6 hours across multiple sessions.

---

## What You Will Build

```
Your machine
   │
   └── git push ──► GitHub ──► GitHub Actions
                                    │
                             1. Build Docker image
                             2. Push to ECR
                             3. Deploy to ECS
                                    │
                                    ▼
                    AWS Infrastructure (you build this with Terraform)
                    ┌─────────────────────────────────────┐
                    │  VPC                                │
                    │   ├── Public Subnets (x2)           │
                    │   ├── ALB  ◄──── Internet (port 80) │
                    │   ├── ECS Fargate Service           │
                    │   │     └── Flask container         │
                    │   └── ECR  (Docker image registry)  │
                    └─────────────────────────────────────┘
```

---

## Prerequisites

Install and configure these tools before starting:

- [ ] [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [ ] [AWS CLI](https://aws.amazon.com/cli/) — run `aws configure` with your credentials
- [ ] [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.6
- [ ] Git + a GitHub account
- [ ] An AWS account with permissions for: ECR, ECS, EC2 (VPC/ALB/SG), IAM, CloudWatch Logs

---

## Phase 0 — Set Up Your Repository

This is where you practice a real-world GitHub workflow.

```bash
# 1. Clone the instructor's repo to get the app code
git clone <instructor-repo-url>
cd devops-practice-labs

# 2. Remove the existing git history — this will be YOUR repo
rm -rf .git
git init

# 3. Create a new repo on github.com (name it: devops-practice-labs)
#    Then connect your local repo to it:
git remote add origin https://github.com/<your-username>/devops-practice-labs.git

# 4. Make your first commit
git add .
git commit -m "initial commit: flask app"
git push -u origin main
```

---

## Phase 1 — Run the App Locally with Docker

Before touching AWS, verify the app works in a container on your machine.

```bash
cd app

# Build the Docker image
docker build -t devops-lab:local .

# Run the container (maps port 8080 on your machine to port 8080 in the container)
docker run -p 8080:8080 devops-lab:local
```

Open a second terminal and test the three endpoints:

```bash
curl http://localhost:8080/
curl http://localhost:8080/health
curl http://localhost:8080/info
```

**Expected responses:**
- `/` → `{"message": "Hello from DevOps Lab!", "status": "running"}`
- `/health` → `{"status": "healthy"}`
- `/info` → `{"app": "devops-lab", "version": "1.0.0", "environment": "production"}`

**Stop the container with `Ctrl+C` when done.**

> **Think about it:** Why does the Dockerfile use `gunicorn` instead of running `python app.py`? Why does it create a non-root user?

---

## Phase 2 — Explore ECS in the AWS Console

**Goal:** understand every ECS concept visually before writing a single line of Terraform. You will deploy the app manually here, then destroy it, and let Terraform recreate it properly in Phase 3.

### Key concepts to know before starting

| Concept | What it is |
|---------|-----------|
| **Cluster** | A logical group that holds your services and tasks. Think of it as a namespace. |
| **Task Definition** | A versioned blueprint: what image to run, how much CPU/memory, what ports to expose, what env vars to set, where to send logs. |
| **Task** | A single running instance of a Task Definition (like a running process). |
| **Service** | A controller that keeps N tasks running, replaces unhealthy ones, and connects them to a load balancer. |
| **Fargate** | AWS-managed compute for containers — you don't provision or manage any EC2 instances. |
| **ECR** | Amazon's private Docker registry. ECS pulls images from here. |

---

### Step 2.1 — Create an ECR Repository

1. Go to **AWS Console → ECR → Create repository**
2. Set:
   - Visibility: **Private**
   - Repository name: `devops-lab`
   - Image scanning: **Enabled**
3. Click **Create repository**
4. Click into the repository and copy the **URI** (looks like `123456789.dkr.ecr.us-east-1.amazonaws.com/devops-lab`)

Now push your local image to ECR:

```bash
AWS_REGION="us-east-1"
ECR_URL="<paste your ECR URI here>"

# Authenticate Docker with ECR
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $ECR_URL

# Tag your local image and push it
docker tag devops-lab:local $ECR_URL:latest
docker push $ECR_URL:latest
```

Go back to the ECR console and verify the image appears under **Images**.

---

### Step 2.2 — Create an ECS Cluster

1. Go to **AWS Console → ECS → Clusters → Create cluster**
2. Set:
   - Cluster name: `devops-lab-console`
   - Infrastructure: **AWS Fargate (serverless)**
3. Click **Create**

> **Notice:** you didn't provision any EC2 instances. Fargate manages the underlying compute for you.

---

### Step 2.3 — Create a Task Definition

This is the most important step — pay attention to every field.

1. Go to **ECS → Task definitions → Create new task definition**
2. Fill in:
   - **Task definition family:** `devops-lab-console`
   - **Launch type:** Fargate
   - **CPU:** 0.25 vCPU | **Memory:** 0.5 GB
   - **Task execution role:** create a new role (AWS will create `ecsTaskExecutionRole` automatically)
3. Under **Container — 1:**
   - **Name:** `devops-lab`
   - **Image URI:** paste your ECR URI + `:latest`
   - **Port mappings:** container port `8080`, protocol TCP
   - **Environment variables:** add `ENV` = `production`
   - **Log collection:** leave enabled (sends logs to CloudWatch automatically)
4. Click **Create**

> **Think about it:** What is the Task Execution Role? Who uses it — your application code or AWS ECS itself?

Look at the JSON tab of the task definition you just created. You will recognize these exact fields when you write `aws_ecs_task_definition` in Terraform.

---

### Step 2.4 — Create a Service

1. Go to your cluster `devops-lab-console` → **Services → Create**
2. Fill in:
   - **Launch type:** Fargate
   - **Task definition:** select `devops-lab-console` (latest revision)
   - **Service name:** `devops-lab-console-svc`
   - **Desired tasks:** 1
3. Under **Networking:**
   - **VPC:** select the default VPC
   - **Subnets:** select any two subnets
   - **Security group:** create a new one, allow inbound TCP on port **8080** from anywhere
   - **Public IP:** **Turned on**
4. Skip the load balancer for now (we'll add one in Terraform)
5. Click **Create**

Wait ~1 minute for the task to reach **RUNNING** state.

---

### Step 2.5 — Access Your Running Container

1. Click into the service → **Tasks** tab → click the running task
2. Copy the **Public IP** address
3. In your terminal:

```bash
curl http://<public-ip>:8080/
curl http://<public-ip>:8080/health
curl http://<public-ip>:8080/info
```

Your Flask app is running on AWS — served directly from a Fargate container.

---

### Step 2.6 — Explore Logs

1. In the task detail page, click the **Logs** tab
2. You can see the gunicorn output — the same logs you saw locally

> **Think about it:** Where are these logs stored? What AWS service is collecting them?

---

### Step 2.7 — Simulate a Task Failure

1. In the task detail page, click **Stop task** → confirm
2. Watch the **Tasks** tab — within ~30 seconds, ECS automatically launches a new task to replace it

This is the Service in action: its job is to keep `desired_count = 1` task running at all times.

---

### Step 2.8 — Clean Up the Console Resources

Delete everything you created manually — Terraform will recreate it properly.

1. **Service:** go to the service → **Update** → set Desired tasks to **0** → Save. Then **Delete service**.
2. **Cluster:** ECS → Clusters → select `devops-lab-console` → **Delete cluster**
3. **Task Definition:** ECS → Task definitions → `devops-lab-console` → select all revisions → **Deregister**
4. **ECR images:** ECR → `devops-lab` → select the image → **Delete** (keep the repository, Terraform will manage it)

> **Before moving on, you should be able to answer:** What is the difference between a Task and a Service? What does the Task Execution Role do? Why did the task restart automatically when you stopped it?

---

## Phase 3 — Provision AWS Infrastructure with Terraform

Now that you understand every component visually, you will automate everything you just did (plus add a proper VPC and ALB) using Terraform.

Create a `terraform/` directory in your project. You will write one file at a time.

```bash
mkdir terraform
cd terraform
```

### 3.1 — Provider and backend (`main.tf`)

Create `main.tf` with:
- A `terraform` block declaring `required_version >= 1.6` and the `aws` provider `~> 5.0`
- A `provider "aws"` block using a `var.aws_region` variable

### 3.2 — Variables (`variables.tf`)

Create `variables.tf` and define at minimum:
- `aws_region` (default: `"us-east-1"`)
- `app_name` (default: `"devops-lab"`)
- `app_version` (default: `"latest"`) — will hold the Docker image tag
- `vpc_cidr` (default: `"10.0.0.0/16"`)
- `public_subnet_cidrs` (list of 2 CIDRs for two Availability Zones)
- `container_port` (default: `8080`)
- `task_cpu` and `task_memory` (use Fargate's smallest: `"256"` and `"512"`)

### 3.3 — ECR repository (`ecr.tf`)

Create an `aws_ecr_repository` resource. Enable image scanning on push. Add a lifecycle policy that keeps only the last 10 images.

> **Think about it:** What is the difference between ECR and Docker Hub?

### 3.4 — Networking (`vpc.tf`)

Create:
- A VPC with `enable_dns_hostnames = true`
- 2 public subnets in different Availability Zones (use the `aws_availability_zones` data source)
- An Internet Gateway
- A Route Table with a `0.0.0.0/0` route pointing to the IGW
- Route Table Associations for both subnets

### 3.5 — Security Groups (`sg.tf`)

Create two security groups:
- **ALB SG:** allows inbound HTTP (port 80) from anywhere (`0.0.0.0/0`)
- **ECS SG:** allows inbound on `var.container_port` **only from the ALB security group** — not from the internet

> **Think about it:** In Phase 2 you opened port 8080 to the internet directly. Why is the ALB approach better?

### 3.6 — IAM Role (`iam.tf`)

Create an IAM role named `devops-lab-task-execution-role` with:
- A trust policy allowing `ecs-tasks.amazonaws.com` to assume it
- The `AmazonECSTaskExecutionRolePolicy` managed policy attached

> **Think about it:** In Phase 2, AWS created `ecsTaskExecutionRole` automatically. What permissions does it have?

### 3.7 — Load Balancer (`alb.tf`)

Create:
- An `aws_lb` (Application Load Balancer), internet-facing, using the ALB security group and both public subnets
- An `aws_lb_target_group` with `target_type = "ip"`, health check path `/health`
- An `aws_lb_listener` on port 80 that forwards to the target group

> **Think about it:** Why does `target_type` need to be `"ip"` for Fargate (not `"instance"`)?

### 3.8 — ECS Cluster, Task Definition, and Service (`ecs.tf`)

You saw all of these fields in the console. Now express them as code.

Create:
- An `aws_ecs_cluster`
- An `aws_cloudwatch_log_group` at `/ecs/devops-lab` with 7 days retention
- An `aws_ecs_task_definition` with:
  - `requires_compatibilities = ["FARGATE"]`
  - `network_mode = "awsvpc"`
  - CPU and memory from your variables
  - `execution_role_arn` pointing to your IAM role
  - A container definition (use `jsonencode`) with the ECR image URL, port mapping, env vars, and `awslogs` log driver
- An `aws_ecs_service` with:
  - `launch_type = "FARGATE"`
  - `desired_count = 1`
  - Network config with `assign_public_ip = true`
  - A `load_balancer` block connecting to your target group
  - `lifecycle { ignore_changes = [task_definition] }` — look up why this matters

### 3.9 — Outputs (`outputs.tf`)

Add outputs for:
- `ecr_repository_url`
- `alb_dns_name`
- `ecs_cluster_name`
- `ecs_service_name`

### 3.10 — Apply

```bash
terraform init
terraform plan    # review what will be created before applying
terraform apply
```

Save the output values — you need them in the next phase.

> **Note:** The ECS service will stay in PENDING state until you push an image to ECR. That is expected.

---

## Phase 4 — Push the First Image to ECR

```bash
# Get values from Terraform outputs
ECR_URL=$(cd terraform && terraform output -raw ecr_repository_url)
AWS_REGION="us-east-1"

# Authenticate Docker with ECR
aws ecr get-login-password --region $AWS_REGION \
  | docker login --username AWS --password-stdin $ECR_URL

# Build, tag, and push
cd app
docker build -t $ECR_URL:latest .
docker push $ECR_URL:latest

# Force ECS to pick up the new image
aws ecs update-service \
  --cluster devops-lab \
  --service devops-lab-service \
  --force-new-deployment \
  --region $AWS_REGION
```

Wait ~2 minutes, then open the ALB URL in your browser:

```bash
cd terraform && terraform output alb_dns_name
```

---

## Phase 5 — Automate with GitHub Actions

Create the file `.github/workflows/deploy.yml` in your repository.

The pipeline must:
1. Trigger on push to `main` when files in `app/` change
2. **Job 1 — Build and push:**
   - Authenticate with AWS using repository secrets
   - Log in to ECR
   - Build the Docker image tagged with the short Git commit SHA (`${GITHUB_SHA::8}`)
   - Push the image to ECR (also tag it as `latest`)
3. **Job 2 — Deploy (needs Job 1):**
   - Download the current ECS task definition with `aws ecs describe-task-definition`
   - Update the image using `aws-actions/amazon-ecs-render-task-definition@v1`
   - Deploy using `aws-actions/amazon-ecs-deploy-task-definition@v2` with `wait-for-service-stability: true`

**Add these secrets to your GitHub repository** (Settings → Secrets and variables → Actions):

| Secret | Value |
|--------|-------|
| `AWS_ACCESS_KEY_ID` | Your IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | Your IAM user secret key |
| `AWS_REGION` | `us-east-1` |

**Test the pipeline:**

```bash
# Make a visible change to the app
# Edit app/app.py — change the message in the / endpoint

git add app/app.py
git commit -m "update welcome message"
git push origin main
```

Watch the pipeline in GitHub → Actions. Once it completes, refresh the ALB URL.

---

## Phase 6 — Verify and Reflect

With your app deployed and the pipeline running, answer these questions without looking anything up:

1. What happens if you run `terraform apply` again right now? Why doesn't it revert the image GitHub Actions deployed?
2. If you delete a Fargate task manually in the AWS console, what happens next?
3. How would you deploy version `v2.0` without touching the AWS console?
4. What would you change if you wanted zero-downtime deployments with 2 running tasks instead of 1?
5. How do you check the application logs from your container?

---

## Cleanup

Destroy all AWS resources when you are done to avoid charges:

```bash
cd terraform
terraform destroy
```

Also delete the ECR images manually from the AWS console or CLI before destroying, or the repository deletion may fail.

---

## Interview Questions to Practice

After completing the lab, make sure you can answer these out loud — not just in writing:

- What is a Task Definition? How is it different from a Service?
- What is the ECS Task Execution Role? Why is it needed?
- Why does `target_type = "ip"` matter for Fargate?
- How does the ALB know if an ECS task is healthy?
- What does `lifecycle { ignore_changes = [task_definition] }` do and why is it important in a CI/CD setup?
- What is the difference between Fargate and EC2 launch type?
- How would you roll back a bad deployment?
- What is `awsvpc` network mode and why does Fargate require it?
