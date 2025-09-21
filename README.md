Deploying a Node.js App on AWS EKS using Docker & Azure DevOps CI/CD

In this tutorial, we will deploy a Node.js application on AWS EKS (Elastic Kubernetes Service) using Docker, AWS ECR, and set up CI/CD using Azure DevOps.
We will also be using AWS Free Tier, which provides 12 months of free services including EC2, EKS (with some limitations), and ECR storage, perfect for testing and learning.

Why These Tools?
1, AWS ECR: Secure storage for Docker container images. Think of it as a private Docker Hub inside AWS.
2, AWS EKS: Managed Kubernetes cluster to orchestrate containerized applications.
3, Docker: Build and run your app inside a container.
4, Azure DevOps: Automates CI/CD to build, push Docker images, and deploy on EKS automatically.
5, Free Tier: AWS Free Tier allows testing on t2.micro/t3.micro instances for 12 months (good for learning & small apps).

Install Required Tools Locally
1. Docker
Download & install: Docker Desktop
Verify: docker --version

2. AWS CLI v2
Download & install: AWS CLI v2
Verify: aws --version
Configure: aws configure

3. kubectl
Download: https://kubernetes.io/docs/tasks/tools/
Add to PATH
Verify: kubectl version --client

4. Docker Desktop
Go to: https://www.docker.com/products/docker-desktop
Download the Windows installer.
Run and follow instructions.
Verify:
docker --version


Step 1 : 

Create an IAM User
  1, Go to AWS Management Console → IAM → Users → Add user.

  2, Enter username, e.g., devops-user.

  3, Select Programmatic access.

  4, Attach policies:
  
      AdministratorAccess
      AmazonEC2ContainerRegistryFullAccess
      AmazonEKSClusterPolicy
      AmazonEKSWorkerNodePolicy

  5, Click Next → Create User.

  6, Download the .csv file containing AWS Access Key ID and Secret Access Key.
  

Step 2 :

Configure AWS CLI
aws configure
Enter Access Key ID, Secret Key, default region (us-east-1), and json output.

Check your identity:
  
    aws sts get-caller-identity

Output example:

{
    "UserId": "AIDATG3IB.............",
    "Account": "220872........",
    "Arn": "arn:aws:iam::220872.......:user/devops-user"
}



Step 3 :

Create an ECR Repository

    aws ecr create-repository --repository-name my-app --region us-east-1

  1, This creates a private Docker repository in AWS.
  
  2, You will push your Docker images here, and EKS will pull from it.

Step 4 

Create Your Node.js App
Create project folder

    mkdir my-app
    cd my-app

Create a sample Node.js app

  src/index.js:

    const http = require('http');
    const port = 3000;
    const server = http.createServer((req, res) => {
      res.end("Hello from Node App on AWS EKS!");
    });
    server.listen(port, () => console.log(`Server running on port ${port}`));

package.json:

    {
    "name": "my-app",
    "version": "1.0.0",
    "main": "src/index.js",
    "scripts": {
      "start": "node src/index.js"
    }
    }

Create Dockerfile

    FROM node:18-alpine
    WORKDIR /app
    COPY package*.json ./
    RUN npm install --production
    COPY . .
    EXPOSE 3000
    CMD ["npm","start"]

Build & Test Locally

    docker build -t my-app:local .
    docker run -p 3000:3000 my-app:local

Open http://localhost:3000 → you should see:

    Hello from Node App on AWS EKS!


Step 5 

Create Kubernetes Manifests

    mkdir k8s

deployment.yaml:

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: myapp
    spec:
      replicas: 2
      selector:
        matchLabels:
          app: myapp
      template:
        metadata:
          labels:
            app: myapp
        spec:
          containers:
          - name: myapp
            image: 220872167971.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
            ports:
            - containerPort: 3000
            
service.yaml:

    apiVersion: v1
    kind: Service
    metadata:
      name: myapp-svc
    spec:
      type: LoadBalancer
      selector:
        app: myapp
      ports:
      - port: 80
        targetPort: 3000

replicas: 2 → Run 2 pods

LoadBalancer → Exposes your app publicly

Step 6 

Build Docker Image & Push to ECR

    # Authenticate Docker with ECR
    aws ecr get-login-password --region us-east-1 \
      | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
    
    # Build Docker image
    docker build -t my-app .
    
    # Tag image for ECR
    docker tag my-app:latest <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
    
    # Push to ECR
    docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

Step 7

Create EKS Cluster

    eksctl create cluster --name my-eks-cluster --region us-east-1 --nodes 2 --node-type t3.micro
    
Free Tier limitation: Micro instances may not run heavy workloads; adjust nodes for real projects.

Update kubeconfig:

    aws eks update-kubeconfig --region us-east-1 --name my-eks-cluster
    kubectl get nodes

Step 8 

Deploy App to EKS

    kubectl apply -f my-app/k8s/deployment.yaml
    kubectl apply -f my-app/k8s/service.yaml

Check pods:

    kubectl get pods
    kubectl get svc
Step 9 — Setup Azure DevOps CI/CD

We want Azure DevOps to talk to AWS so it can push Docker images to ECR and deploy to EKS automatically.

Go to Service Connections

  1, pen your Azure DevOps project.
  
  2, Navigate to Project Settings → Service connections.
  
  3, Click New service connection.

At this stage, you should see a list of connection types (Azure, GitHub, AWS, etc.).

Install AWS Toolkit for Azure DevOps (if AWS is not visible)

Sometimes AWS does not appear in the service connection options because the extension is not installed.

To install the extension:

  1, Open your browser and go to the Azure DevOps Marketplace:
  AWS Toolkit for Azure DevOps: https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.aws-vsts-tools
  
  2, Click Get it free.
  
  3, Choose your Azure DevOps organization where your project resides.
  
  4, Click Install and wait a few seconds.

You should see a success message:
AWS Toolkit for Azure DevOps installed successfully

Create the AWS Service Connection

  1, Go back to Project Settings → Service connections → New service connection
  
  2, Now AWS should appear in the list. Select it.
  
  3, Enter the Access Key ID and Secret Key from the IAM user you created.
  
  4, Choose the default AWS region, e.g., us-east-1.
  
  5, Give it a name, e.g., AWS-EKS-Connection.
  
  6, Click Save.

This service connection allows your Azure Pipelines to authenticate to AWS without exposing credentials in your YAML files.

Push Your Code to Azure Repos

Before the pipeline can run:

  1, Open terminal in your my-app project folder.

  2, Initialize git (if not already done):

    git init

  3, Add Azure DevOps repo as remote:

    git remote add origin <YOUR_AZURE_DEVOPS_REPO_URL>

  4, Add all files and commit:

    git add .
    git commit -m "Initial commit: Node.js app with Docker and Kubernetes manifests"

  5, Push to Azure Repos:

    git push -u origin main


Step 10 

reate Azure Pipeline

  1, Go to Pipelines → Create Pipeline → YAML
  
  2, Select Azure Repos Git
  
  3, Select your repo
  
  4, Use starter pipeline or azure-pipelines.yml

azure-pipelines.yml


    trigger:
      branches:
        include:
          - main
    
    variables:
      AWS_REGION: 'us-east-1'
      ACCOUNT_ID: '220872167971'   # replace with your AWS account ID
      ECR_REPO: 'my-app'
      EKS_CLUSTER_NAME: 'my-eks-cluster'
      awsAccessKey: '*******************'
      awsSecretKey: '********************'
    
    stages:
    # ================== Build & Push Docker Image ==================
    - stage: BuildPush
      displayName: Build and Push Docker Image
      jobs:
      - job: Build
        displayName: Build Docker Image and Push to ECR
        pool:
          vmImage: 'ubuntu-latest'
        steps:
        - checkout: self
    
        - script: |
            set -e
            echo "==== DEBUG: Current working directory ===="
            pwd
            echo "==== DEBUG: List files ===="
            ls -la
    
            echo "Logging into AWS ECR..."
            aws ecr get-login-password --region $(AWS_REGION) \
              | docker login --username AWS --password-stdin $(ACCOUNT_ID).dkr.ecr.$(AWS_REGION).amazonaws.com
    
            echo "Building Docker image..."
            docker build -t $(ECR_REPO):$(Build.BuildId) .
    
            echo "Tagging Docker image..."
            docker tag $(ECR_REPO):$(Build.BuildId) $(ACCOUNT_ID).dkr.ecr.$(AWS_REGION).amazonaws.com/$(ECR_REPO):$(Build.BuildId)
    
            echo "Pushing Docker image to ECR..."
            docker push $(ACCOUNT_ID).dkr.ecr.$(AWS_REGION).amazonaws.com/$(ECR_REPO):$(Build.BuildId)
          env:
            AWS_ACCESS_KEY_ID: $(awsAccessKey)
            AWS_SECRET_ACCESS_KEY: $(awsSecretKey)
    
    # ================== Deploy to EKS ==================
    - stage: Deploy
      displayName: Deploy to EKS
      dependsOn: BuildPush
      jobs:
      - job: Deploy
        displayName: Update EKS Deployment
        pool:
          vmImage: 'ubuntu-latest'
        steps:
        - checkout: self
    
        - script: |
            echo "Current directory:"
            pwd
            echo "Files in current directory:"
            ls -R
    
        - script: |
            set -e
            echo "Updating kubeconfig for EKS..."
            aws eks update-kubeconfig --region $(AWS_REGION) --name $(EKS_CLUSTER_NAME)
    
            echo "Applying Kubernetes manifests..."
            kubectl apply -f k8s/deployment.yaml
            kubectl apply -f k8s/service.yaml
    
            echo "Updating deployment image..."
            kubectl set image deployment/myapp myapp=$(ACCOUNT_ID).dkr.ecr.$(AWS_REGION).amazonaws.com/$(ECR_REPO):$(Build.BuildId)
          env:
            AWS_ACCESS_KEY_ID: $(awsAccessKey)
            AWS_SECRET_ACCESS_KEY: $(awsSecretKey)

Delete EKS Cluster

EKS cannot be stopped—only deleted.

Using eksctl (simplest way)

      eksctl delete cluster --name my-eks-cluster --region us-east-1

This will delete:

  1, The EKS control plane

  2, All worker nodes created via eksctl

No need to specify node count or type when deleting.

Check deletion:

    eksctl get cluster --region us-east-1


It should show no clusters.

Using AWS Console

  1, Go to AWS Management Console → EKS → Clusters

  2, Select your cluster → Delete → Confirm

Manually created resources (like Load Balancers, EBS volumes, or PVs) may still incur charges. Delete them separately if needed.

Delete ECR Repository

This removes all stored Docker images.

    Using AWS CLI
    aws ecr delete-repository --repository-name my-app --region us-east-1 --force
    --force ensures all images inside the repository are deleted.

Verify deletion:

    aws ecr describe-repositories --region us-east-1


The repository my-app should no longer appear.

Using AWS Console

1, Go to AWS Management Console → ECR → Repositories

2, Select your repository → Delete → Confirm

You have successfully:

  1, Set up AWS ECR to store Docker images.
  
  2, Built a local Node.js app and created a Dockerfile.
  
  3, Created Kubernetes manifests (deployment.yaml & service.yaml).
  
  4, Launched an EKS cluster and deployed your app to it.
  
  5, Configured Azure DevOps with a service connection to AWS.
  
  5, Set up a CI/CD pipeline to automatically build, push, and deploy your Docker image.

Tips for Beginners

  1, Always verify your AWS region and account ID when tagging images.
  
  2, Keep IAM credentials secure; never commit them to GitHub or Azure Repos.
  
  3, Use AWS free tier for learning and testing—AWS provides 12 months free for most services including EKS, EC2, and ECR.
  
  4, This workflow demonstrates a full end-to-end DevOps pipeline using AWS for infrastructure and Azure DevOps for automation, which is a common setup in real-world projects.


To further enhance your project, you can explore:

  1, Add more stages to the pipeline (testing, staging, etc.).
  
  2, Implement monitoring and logging for your EKS pods (CloudWatch, Prometheus).
  
  3, Explore scaling and auto-scaling your application in EKS.
  
  4, Deploy multi-container apps using Kubernetes Deployment and Service.
  
  5, Use AWS Secrets Manager or Kubernetes Secrets for secure credentials management.

I will be implementing these enhancements in the upcoming days.
