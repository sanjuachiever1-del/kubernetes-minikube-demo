\# Kubernetes Cluster with Minikube



\## Objective



Deploy and manage applications locally using Kubernetes and Minikube.



\## Tools Used



\* Kubernetes

\* Minikube

\* kubectl

\* Docker Desktop



\## Steps Performed



1\. Installed Docker Desktop, Minikube, and kubectl.

2\. Started a local Kubernetes cluster using Minikube.

3\. Created an Nginx Deployment.

4\. Exposed the deployment using a NodePort Service.

5\. Verified pods, deployments, and services.

6\. Scaled the deployment to 4 replicas.

7\. Accessed the application through Minikube.

8\. Used kubectl describe and kubectl logs for inspection.



\## Commands Used



```bash

minikube start --driver=docker

kubectl get nodes

kubectl create deployment nginx-deployment --image=nginx

kubectl expose deployment nginx-deployment --type=NodePort --port=80

kubectl get pods

kubectl get services

kubectl scale deployment nginx-deployment --replicas=4

kubectl describe deployment nginx-deployment

```



\## Outcome



Successfully deployed and managed an application in Kubernetes using Minikube. Learned Kubernetes concepts including Pods, Deployments, Services, Scaling, and Cluster Management.



