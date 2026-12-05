# End-to-End DevOps CI/CD Pipeline Project 🚀

We'll build your project from the beginning, understand every technology, execute every command, troubleshoot errors and finally deploy a working application.

This will be your first major DevOps portfolio project for your AWS/DevOps fresher resume.

We'll use your existing GitHub repository and Docker Hub account.
Your project details
GitHub username

rahulguthi033-tech

Repository

end-to-end-devops-project

Docker Hub

rahulguthi

Java version

JDK 21

Build tool

Maven

Application

Spring Boot


1. Final technology stack
Technology	Why we use it
Ubuntu Linux	Operating system
Git	Version control
GitHub	Store source code
JDK 21	Java development
Maven	Build Java application
Jenkins	Automate CI/CD
Docker	Containerize application
Docker Hub	Store container images
Kubernetes	Container orchestration
Prometheus	Collect metrics
Grafana	Visualize monitoring data

2. Final project architecture
Developer

Writes Java application code


Git + GitHub

Source code management


Jenkins CI/CD

Build → Test → Package


Docker + Docker Hub

Build and publish image


Kubernetes

Deploy and manage containers


Prometheus

Metrics


Grafana

Dashboards




3. Project implementation roadmap
We'll complete these phases in order.
1. Phase 1 – Infrastructure setup
   
   Create AWS EC2 instances, configure security groups and install prerequisites.
2. Phase 2 – Java application
   
   Create Spring Boot application using JDK 21 and Maven.
3. Phase 3 – Git and GitHub
   
   Configure repository, commits and source-code management.
4. Phase 4 – Docker
   
   Create Dockerfile, build image and test containers.
5. Phase 5 – Jenkins
   
   Install Jenkins, configure tools and create pipeline.
6. Phase 6 – Docker Hub
   
   Configure credentials and automated image publishing.
7. Phase 7 – Kubernetes
   
   Configure cluster, Pods, Deployments and Services.
8. Phase 8 – Prometheus
   
   Install monitoring and configure metrics collection.
9. Phase 9 – Grafana
   
   Configure dashboards and monitor the application.
10. Phase 10 – Final project
    
    Test automatic deployment, document the architecture and prepare GitHub and resume.
4. Phase 1 – Infrastructure setup
Starting here
My recommended architecture is three EC2 instances for this learning project.
Instance	Purpose	Suggested configuration
EC2-1	Jenkins + JDK 21 + Maven + Docker	4 vCPU, 8 GB RAM
EC2-2	Kubernetes control plane	2 vCPU, 4 GB RAM
EC2-3	Kubernetes worker + application	2 vCPU, 4 GB RAM

Prometheus and Grafana will run inside Kubernetes.








dev.to


Important: This is a learning architecture, not a free-tier architecture. Three instances of these sizes can incur AWS charges. We'll stop instances when not using them and check pricing before creation.
What we will install
EC2-1 – Jenkins server
- Git
- JDK 21
- Maven
- Jenkins
- Docker
- kubectl
EC2-2 – Kubernetes control plane
- Container runtime
- kubeadm
- kubelet
- kubectl
EC2-3 – Kubernetes worker
- Container runtime
- kubeadm
- kubelet
5. Before we execute Phase 1
I want to confirm one important thing so I give you the correct installation commands.
Where will you build the project?

AWS EC2

Local Ubuntu / VirtualBox


AWS region

Mumbai (ap-south-1)

Another AWS region


Budget preference

Low-cost learning environment
