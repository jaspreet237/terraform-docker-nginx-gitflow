# Terraform + Docker + Nginx + Git Branching Workflow

## 📌 Project Overview
This project demonstrates:
- **Provisioning a local Docker container** running Nginx using **Terraform**.
- Using **Git branching strategy** to manage multiple versions of the project.
- Tagging versions in Git for release management.

---

## 📂 Branch Structure

We are using three branches:

| Branch Name        | Purpose | Project Content |
|--------------------|---------|-----------------|
| **main**           | Stable production-ready code. | Contains the final tested project that provisions an Nginx container via Terraform. |
| **dev**            | Development environment for ongoing work. | Same core functionality as main but used for testing new changes before merging. |
| **feature-add-index** | Experimental feature branch for adding a custom `index.html` page in the Nginx container. | Includes Terraform code + a mounted custom HTML file. |

---

## 🔍 Why We Use Branches

- **Isolation** → Work on new features without breaking production.
- **Parallel Development** → Multiple developers can work on different tasks simultaneously.
- **Safe Testing** → Test changes in `dev` or `feature` before merging into `main`.

---

## 🆚 How Branch Projects Differ

- **main** → Only deploys a default Nginx container.
- **dev** → Mirrors main but used for intermediate testing.
- **feature-add-index** → Adds a mounted HTML file for custom homepage.

> **Note:** In our current setup, `dev` and `feature-add-index` have similar Terraform structure, but `feature-add-index` contains additional files for the custom index page.

---

## 🏷️ Why We Use Tags

Tags are used to:
- Mark **release versions** (e.g., `v1.0`).
- Quickly roll back to a known working state.
- Provide a reference for deployment without using a branch.

---

## 📌 Example Tagging Commands

```bash
# Create a tag
git tag v1.0

# Push tag to remote
git push origin v1.0
🛠️ How to Test Each Branch
bash
Copy
Edit
# Clone the repository
git clone https://github.com/jaspreet237/terraform-docker-nginx-gitflow.git
cd terraform-docker-nginx-gitflow

# Switch to a branch
git checkout main      # or dev / feature-add-index

# Initialize Terraform
terraform init

# Plan and apply
terraform plan
terraform apply -auto-approve

# Access Nginx
http://localhost:8081
📜 Tasks Completed in This Project
Created Git repository and connected it to GitHub.

Created multiple branches (main, dev, feature-add-index).

Implemented Terraform configuration to run Nginx in Docker.

Tested all branches to verify they work independently.

Added Git tags to mark release versions.

Documented the project in Markdown for better understanding.

📦 Tech Stack
Terraform → Infrastructure as Code (IaC)

Docker → Containerized Nginx server

Git → Version control

GitHub → Remote repository hosting
