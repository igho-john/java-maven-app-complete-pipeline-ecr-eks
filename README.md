![Architecture](architecture.png)
# Java Maven App: Jenkins CI/CD to Amazon ECR and EKS

A Jenkins pipeline that builds a Java (Spring Boot) app with Maven, packages it as a Docker image, pushes the image to Amazon ECR, and deploys it to an Amazon EKS cluster. Jenkins then commits the version bump back to this repo.

The app is the sample `java-maven-app` from the TechWorld with Nana DevOps bootcamp. I changed the pipeline to run on GitHub, ECR and EKS in `ca-central-1`, and I set up the Jenkins server, the cluster and the access permissions myself.

## What it does

```
GitHub repo  -->  Jenkins (Docker on EC2)  -->  Amazon ECR  -->  Amazon EKS  -->  LoadBalancer URL
   push            build, test, package         image storage     Deployment + Service
```

On every build, the `Jenkinsfile` runs these stages:

| Stage | What it does |
|---|---|
| Checkout SCM | Jenkins pulls the code from this private repo |
| Increment version | `mvn build-helper:parse-version versions:set` bumps the patch version in `pom.xml`; the image tag becomes `<version>-<build number>` |
| Build app | `mvn clean package` builds the JAR |
| Build and push image | Logs in to ECR, builds the Docker image, pushes it |
| Deploy | Generates a kubeconfig with `aws eks update-kubeconfig`, fills in the YAML variables with `envsubst`, runs `kubectl apply`, then waits on `kubectl rollout status` |
| Commit version update | Commits the new `pom.xml` back to `main` with `[skip ci]` so it does not trigger a loop |

## Tools used

- **Jenkins** (`jenkins/jenkins:lts`) running as a Docker container on an Ubuntu EC2 instance, with the host Docker socket mounted so the pipeline can build images
- **Maven** (configured as a Jenkins tool named `Maven`)
- **Docker** and **Amazon ECR** for the image registry
- **Amazon EKS**, created with `eksctl`: 2 `t3.medium` managed nodes in `ca-central-1`
- **kubectl**, **AWS CLI** and `envsubst` installed inside the Jenkins container
- **AWS IAM** and **EKS access entries** for permissions

## Repo layout

```
.
├── Jenkinsfile                 # the pipeline
├── Dockerfile                  # eclipse-temurin 11 JRE, runs the JAR on port 8080
├── pom.xml
├── src/                        # Spring Boot app and tests
└── kubernetes/
    ├── deployment.yaml         # Deployment; uses $APP_NAME, $IMAGE_REPO, $IMAGE_NAME
    └── service.yaml            # Service type LoadBalancer, port 80 -> 8080
```

The two YAML files contain variables such as `$IMAGE_REPO` and `$IMAGE_NAME`. The pipeline fills them in with `envsubst` at deploy time, so the image tag changes on every build without editing the files.

## How I set it up

1. **EKS cluster**
   ```
   eksctl create cluster --name practice-eks --region ca-central-1 --nodes 2 --node-type t3.medium
   ```
2. **ECR repository** named `java-maven-app` in `ca-central-1`.
3. **Jenkins server:** Ubuntu EC2 (`t3.medium`), Docker installed, Jenkins started with a `jenkins_home` volume and the Docker socket mounted. SSH and port 8080 are open to my IP only.
4. **Tools inside the Jenkins container:** `kubectl`, AWS CLI, Docker client, `gettext-base` (for `envsubst`). Maven is added under Manage Jenkins → Tools.
5. **A dedicated IAM user for Jenkins** (`jenkins-eks`) with two permissions:
   - `AmazonEC2ContainerRegistryPowerUser`, so it can push images
   - `eks:DescribeCluster`, so it can generate a kubeconfig
6. **Cluster access.** IAM permission alone is not enough for kubectl. I added an EKS **access entry** for the Jenkins user with the `AmazonEKSClusterAdminPolicy` access policy.
7. **Jenkins credentials:**
   - `aws-jenkins`: the IAM user's access key (type: username with password)
   - `github-token`: a GitHub token that can read and push to this repo
8. **Pipeline job** `eks-deploy`: Pipeline script from SCM, this repo, branch `main`, script path `Jenkinsfile`.

No keys, kubeconfig files or account IDs are stored in this repo. The kubeconfig is generated during each run, and the AWS account ID is looked up with `aws sts get-caller-identity`.

## Result

Build #3 passed every stage. The Service created an AWS load balancer, and opening its URL shows the "Welcome to maven app" page. Jenkins also pushed the version bump commit to `main`.

## Problems I hit and fixed

| Problem | Cause | Fix |
|---|---|---|
| `Tool type "maven" does not have an install of "Maven"` | The Jenkins Maven tool name did not match the Jenkinsfile (case-sensitive) | Renamed the tool to `Maven` |
| `could not read Username ... terminal prompts disabled` | No Git credentials selected on the job | Added the `github-token` credential |
| `403 Write access to repository not granted` | The token could read but not push | Gave the token Contents read and write on this repo |
| `invalid principal` when creating the access entry | The IAM user was created in the wrong AWS account (wrong CLI profile) | Recreated it in the right account with `--profile`, deleted the stray user and key |
| Load balancer URL timed out while `kubectl port-forward` worked | Network path from the internet to the nodes, not the app | Checked the node security group and load balancer instance health |

## Clean up (the cluster bills by the hour)

```
kubectl delete svc java-maven-app        # removes the load balancer first
eksctl delete cluster --name practice-eks --region ca-central-1 --wait
```
Then stop the Jenkins EC2 instance, delete the Jenkins IAM user's access key, and check that no NAT gateways or Elastic IPs are left.

## What I would improve next

- Use IAM roles instead of a long-lived access key for Jenkins
- Pull the image from ECR with a tighter, least-privilege policy instead of `AmazonEKSClusterAdminPolicy`
- Add automated tests and an image scan stage
- Put the infrastructure into Terraform instead of `eksctl` commands
- Restrict Jenkins port 8080 and put it behind HTTPS
