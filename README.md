# project-Architechre
<img width="3200" height="1520" alt="image" src="https://github.com/user-attachments/assets/51f1acc2-38cd-43ae-bd14-7eb6240b6dc3" />



Application (the app you are deploying)

GitHub: stores the source code and tracks every change.
React: builds the frontend, the screens the user sees.
Node.js: runs the backend, which handles requests and business logic.
MongoDB: the main database that stores data permanently.
Redis: keeps frequently used data in memory, so the app responds faster.

Master machine (setting up the infrastructure)

Terraform: creates cloud resources from code instead of manual clicking.
IAM: controls who or what can access which AWS services.
Key Pair: lets you log in to a server securely over SSH.
Security Groups: a firewall that controls which ports and addresses are allowed.
Master (EC2): a virtual server from which you run and manage the project.

DevSecOps (build and security checks)

Jenkins: automates the pipeline: get code, scan, build and push.
OWASP Dependency-Check: finds known vulnerabilities in the libraries your app uses.
SonarQube (Sonar): checks code for bugs, security issues and poor quality.
Trivy: scans files and Docker images for vulnerabilities.
Docker: packages the app with everything it needs into a container.
Mail: emails you whether the pipeline passed or failed.

Kubernetes cluster (running the app)

EKS: AWS's managed Kubernetes service, which runs and manages containers.
Node 1 and Node 2: worker servers where the app containers actually run.

GitOps (deployment)

Git Repo: holds the Kubernetes configuration files that describe what should be running.
ArgoCD: watches that repo and updates the cluster to match it.

Monitoring

Prometheus: collects metrics such as CPU, memory and request counts.
Grafana: shows those metrics as dashboards and graphs.

How it works together (typical flow)

Terraform sets up the server and its access rules.
A developer pushes code to GitHub.
Jenkins runs the security and quality checks.
Docker builds an image, which is pushed to an image registry.
The new image version is written to the Git repo.
ArgoCD deploys it to EKS.
Prometheus and Grafana monitor it, and Mail sends the pipeline result.

The diagram has no arrows, so this order is the usual setup for such a project; the video's exact steps may differ.

can i add this photo on my git repo

Yes, you can add the redrawn image to your repo. Since the project design comes from TrainWithShubham, keep the credit on the image and mention it in your README. If the repo is public, check whether their project repo or video states any rules on reuse, or ask them. I'd upload this version rather than the photo of the screen, which also shows part of a person in the corner.

Using the GitHub website

Open your repo and click Add file → Upload files.
Drag in the image. Rename it to devops-mega-project.png before uploading, so the link has no spaces.
Click Commit changes.
