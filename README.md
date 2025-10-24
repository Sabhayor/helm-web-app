# 🧭 Introduction to Helm

## 📘 Overview
Helm is a **package manager for Kubernetes applications**. It simplifies the deployment and management of applications on Kubernetes by providing a way to define, install, and upgrade even the most complex Kubernetes applications.

This hands-on project introduces Helm and helps you learn how to utilize it to **streamline the deployment and management of applications** in a Kubernetes environment.

Imagine you're a chef in a large, busy kitchen — Kubernetes is the kitchen, while Helm is your recipe book that automates cooking (application deployment). Each Helm chart is a recipe that defines the ingredients (containers, services, etc.) and instructions (manifests) to prepare a dish (application).

By the end of this project, you’ll be able to deploy and manage Kubernetes applications efficiently using Helm — becoming that organized chef in the Kubernetes kitchen.

---

## 🎯 Project Objective
Deploy a **simple web application** in a Kubernetes cluster using **Helm**. You’ll create and customize Helm charts, install and run Helm, and integrate it into a basic **CI/CD pipeline**.

---


## ⚙️ Step 1: Install Helm

### 🖥️ For Linux and macOS Users

**1. Open VS Code**  
Run VS Code as an administrator and open the terminal.

**2. Download Helm**  
- For **Linux**:
```bash
curl -L https://get.helm.sh/helm-v3.5.0-linux-amd64.tar.gz -o helm.tar.gz
```
- For **macOS**:
```bash
curl -L https://get.helm.sh/helm-v3.5.0-darwin-amd64.tar.gz -o helm.tar.gz
```

**3. Extract the Downloaded File**
```bash
tar -zxvf helm.tar.gz
```

**4. Move the Helm Binary**
- Linux:
```bash
sudo mv linux-amd64/helm /usr/local/bin/helm
```
- macOS:
```bash
sudo mv darwin-amd64/helm /usr/local/bin/helm
```

**5. Verify Installation**
```bash
helm version
```

**6. Clean Up**
```bash
rm helm.tar.gz && rm -r *-amd64
```

---

### 🪟 For Windows Users

**1. Open VS Code**  
Run VS Code as an administrator and open the terminal.

**2. Install Helm using Chocolatey**
```bash
choco install kubernetes-helm
```
![Helm install](./images/helm%20install.png)

> 💡 Note: If you don't have Chocolatey installed, follow the [official documentation](https://chocolatey.org/install).

**3. Verify Installation**
```bash
helm version
```

---

## 🧩 Step 2: Create a New Helm Chart

Now that Helm is installed, let’s create a Helm chart for our web application.

**1. Create Project Directory**
```bash
mkdir helm-web-app
cd helm-web-app
```

**2. Create a New Helm Chart**
```bash
helm create webapp
```
![Helm create](./images/helm%20create.png)

**3. Initialize a Git Repository**
```bash
git init
git add .
git commit -m "Initial Helm webapp chart"
```

**4. Push to Remote Repository**
Create a new repository on GitHub, GitLab, or your preferred Git hosting service.  
Then push your local repo to remote:

```bash
git remote add origin <REMOTE_REPOSITORY_URL>
git push -u origin master
```

---

## 🚀 Next Steps
After creating your Helm chart, you can:

- Customize templates and values in the `webapp` directory.
- Deploy your chart to your Kubernetes cluster using:
  ```bash
  helm install webapp ./webapp
  ```
- Explore Helm commands like `helm upgrade`, `helm rollback`, and `helm uninstall`.

---

## 🧠 Key Takeaways
- Helm simplifies Kubernetes application management.  
- Charts are reusable, versioned blueprints for deployments.  
- Ideal for automating and scaling Kubernetes workloads.  

---


