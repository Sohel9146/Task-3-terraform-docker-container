# 🚀 Task 3: Infrastructure as Code (IaC) with Terraform and Docker

This project demonstrates the use of **Terraform** to provision a **Docker container running Nginx** on a local machine. It highlights core Infrastructure as Code (IaC) principles using Terraform's Docker provider.

---
## 📂 Folder Preview

```
terraform-docker-container/
├── main.tf
├── README.md
├── terraform.tfstate
├── screenshots/
│   ├── terraform-init.png
│   ├── terraform-plan.png
│   ├── terraform-apply.png
│   ├── terraform-destroy.png
│   ├── terraform-state-list.png
│   ├── docker-ps.png
│   └── nginx-welcome-page.png
```
---

## 📚 Table of Contents
- [Objective](#-objective)
- [Tools & Technologies](#️-tools--technologies)
- [Project Structure](#-project-structure)
- [What This Project Does](#-what-this-project-does)
- [How to Run](#-how-to-run)
- [Screenshots to Include](#-screenshots-to-include)
- [Screenshot Previews](#-Screenshot-Previews)
- [Learnings](#-learnings)
- [Tech Stack](#-tech-stack)
- [Author](#-author)
- [Project Status](#-project-status)

---

## 🎯 Objective

✅ Use **Terraform** to automate the provisioning of a **Docker container running Nginx** on your local system.

---

## 🛠️ Tools & Technologies

- 🌍 Terraform
- 🐳 Docker
- 💻 Local machine (Windows/Ubuntu/Mac)

---

## 📂 Project Structure

| File         | Purpose                                 |
|--------------|-----------------------------------------|
| `main.tf`    | Terraform configuration for Docker setup |
| `.terraform/`| Auto-generated Terraform files (ignored) |
| `terraform.tfstate` | Tracks infrastructure state       |

---

## ✅ What This Project Does

- Pulls the **nginx:latest** Docker image
- Creates and runs a Docker container named `nginx_container`
- Maps port `8080` (local) to port `80` (container)
- Displays the **Nginx welcome page** at [http://localhost:8080](http://localhost:8080)

---

## 🧪 How to Run

### 🔧 Prerequisites

- Docker installed and running
- Terraform installed and configured

### ▶️ Commands to Execute

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Then open your browser and visit:
```
http://localhost:8080
```

You should see the default **Nginx welcome page** 🎉

---

## 📷 Screenshots to Include

| Step                    | Screenshot Description                   |
|-------------------------|-------------------------------------------|
| `terraform init`        | Terminal output of init command           |
| `terraform plan`        | Terminal output of plan                   |
| `terraform apply`       | Terminal output of apply                  |
| `terraform destroy`     | Terminal output of destroy                |
| `terraform state list`  | Terminal output of state list             |
| `docker ps`             | Shows running `nginx_container`           |
| `http://localhost:8080` | Nginx welcome page in browser             |

## 📸 Screenshot Previews

#### ✅ terraform init
![terraform init](screenshots/terraform-init.png)

#### ✅ terraform plan
![terraform plan](screenshots/terraform-plan.png)

#### ✅ terraform apply
![terraform apply](screenshots/terraform-apply.png)

#### ✅ terraform destroy
![terraform destroy](screenshots/terraform-destroy.png)

#### ✅ terraform state list
![terraform state list](screenshots/terraform-state-list.png)

#### ✅ docker ps
![docker ps](screenshots/docker-ps.png)

#### ✅ Nginx Welcome Page
![nginx browser](screenshots/nginx-welcome-page.png)

---

## 🧠 Learnings

- How to use **Terraform Docker provider**
- Provisioning Docker containers with **IaC**
- Managing container lifecycle using Terraform

## ⚙️ Tech Stack

- 🐳 Docker
- ☁️ Terraform
- 🖥️ Localhost (Windows)
- 🖼️ Nginx

---

## 🙌 Author

**Sohel Shaikh**  
📧 suhailshaikh7866@gmail.com  
🔗 [Naukri](https://www.naukri.com/mnjuser/profile) • [GitHub](https://github.com/Sohel9146)

---

## 📦 Project Status

✅ Completed and tested locally  
🟢 Ready for GitHub submission

---

