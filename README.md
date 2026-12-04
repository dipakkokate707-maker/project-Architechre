# project-Architechre

<img width="1200" height="638" alt="2ffd93df-637a-4661-874b-1b97b88a9aba" src="https://github.com/user-attachments/assets/c89b7b4f-0222-45d3-a36a-2b26c91ee681" />




<img width="3200" height="1520" alt="image" src="https://github.com/user-attachments/assets/51f1acc2-38cd-43ae-bd14-7eb6240b6dc3" />



**Application (the app you are deploying)**

**GitHub**: stores the source code and tracks every change.
**React**: builds the frontend, the screens the user sees.
**Node.js**: runs the backend, which handles requests and business logic.
**MongoDB:** the main database that stores data permanently.
**Redis**: keeps frequently used data in memory, so the app responds faster.

**Master machine (setting up the infrastructure)**

**Terraform:** creates cloud resources from code instead of manual clicking.
**IAM**: controls who or what can access which AWS services.
**Key Pair**: lets you log in to a server securely over SSH.
**Security Groups**: a firewall that controls which ports and addresses are allowed.
**Master (EC2):** a virtual server from which you run and manage the project.

**DevSecOps (build and security checks)**

**Jenkins**: automates the pipeline: get code, scan, build and push.
**OWASP Dependency-Check:** finds known vulnerabilities in the libraries your app uses.
**SonarQube (Sonar):** checks code for bugs, security issues and poor quality.
**Trivy:** scans files and Docker images for vulnerabilities.
**Docker:** packages the app with everything it needs into a container.
**Mail: **emails you whether the pipeline passed or failed.

**Kubernetes cluster (running the app)**

****EKS**: AWS's managed Kubernetes service, which runs and manages containers.
Node 1 and Node 2: worker servers where the app containers actually run.

**GitOps (deployment)**

**Git Repo:** holds the Kubernetes configuration files that describe what should be running.
**ArgoCD:** watches that repo and updates the cluster to match it.

**Monitoring**

**Prometheus:** collects metrics such as CPU, memory and request counts.
**Grafana**: shows those metrics as dashboards and graphs.

How it works together (typical flow)

Terraform sets up the server and its access rules.
A developer pushes code to GitHub.
Jenkins runs the security and quality checks.
Docker builds an image, which is pushed to an image registry.
The new image version is written to the Git repo.
ArgoCD deploys it to EKS.
Prometheus and Grafana monitor it, and Mail sends the pipeline result.




## Security Group Inbound Ports

| Port | Type | Use case |
|---|---|---|
| 22 | SSH | Log in to servers and connect Jenkins Master to Worker |
| 25 | SMTP | Email transfer between mail servers (not needed in this project) |
| 80 | HTTP | Normal web traffic |
| 443 | HTTPS | Secure web traffic |
| 465 | SMTPS | Secure email; Jenkins uses it outbound to send notifications |
| 6379 | Custom TCP | Redis cache |
| 6443 | Custom TCP | Kubernetes API server (self-managed kubeadm cluster) |
| 3000-10000 | Custom TCP | Application ports, such as Grafana 3000, frontend 5173 (Docker Compose), Jenkins 8080, SonarQube 9000 |
| 30000-32767 | Custom TCP | Kubernetes NodePort services, such as frontend 31000 and backend 31100 |

> **Security note:** This table lists the ports in the reference setup. Open only the ones you need, and do not allow `0.0.0.0/0` (the whole internet). Restrict the source to your own IP or security group.

