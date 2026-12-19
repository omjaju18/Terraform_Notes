# 🏗️ Terraform Notes

Step-by-step Terraform notes, from the first EC2 instance to modules, remote state and secrets. Most examples use AWS.

## 📚 Topics

Read them in this order if you are new to Terraform.

| # | Topic | What it covers |
| :-: | :--- | :--- |
| 1 | 🚀 [**Introduction to Terraform**](Intro_to_terraform/intro_to_terraform.md) | Why Terraform, and creating an EC2 instance by hand compared with code |
| 2 | 📄 [**Configuration Files**](Terraform%20FileConfig/Terraform%20fileconfig.md) | The main blocks: provider, resource, variable, output, locals, data and module |
| 3 | 🗂️ [**State File**](Terraform%20Statefile/Terraform%20Statefile.md) | How state works, remote state in S3, and locking with DynamoDB |
| 4 | 🧩 [**Modules**](Terraform%20Modules/Terraform%20Modules.md) | Module structure, creating and calling modules, and best practices |
| 5 | 🌍 [**Workspaces**](Terraform%20Workspaces%3A/Terraform%20Workspaces.md) | Managing dev, staging and prod, and when to use separate state files instead |
| 6 | 🔐 [**Secrets Management**](Secrets%20Management/Secrets%20Management.md) | Environment variables, AWS Secrets Manager, Vault, Terraform Cloud and CI/CD secrets |
| 7 | 📥 [**Terraform Import**](Tf_Import/Tf_import.md) | Bringing existing resources under Terraform, with EC2 and S3 examples |
| 8 | 🔧 [**Provisioners**](Terraform%20Provisioners/Terraform%20Provisioners.md) | `local-exec`, `remote-exec` and `file`, and when to avoid them |

## 🛠️ See it in a project

[AWS Infrastructure with Terraform](https://github.com/omjaju18/AWS-Terraform-Project) uses reusable modules, separate dev and prod configurations, and remote state with locking.

## 🎤 Preparing for interviews?

Practise with these free [Terraform interview questions](https://store.omjaju.com/interview-questions/terraform/).

## 🔗 Related notes

[SRE](https://github.com/omjaju18/SRE_Notes) · [Docker](https://github.com/omjaju18/My-Docker-Notes) · [GitHub Actions](https://github.com/omjaju18/GithubActions-Notes) · [GitOps](https://github.com/omjaju18/GitOps-Notes)

---

By [Om Jaju](https://github.com/omjaju18) · [omjaju.com](https://omjaju.com/) · [LinkedIn](https://www.linkedin.com/in/omjaju)
