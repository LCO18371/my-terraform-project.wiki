# Welcome to the my-terraform-project wiki
# Create a repo 
gh repo create my-terraform-project --public --description "My Terraform project" 

# connect with the server & add the readme.md file
echo "# my-terraform-project" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/LCO18371/my-terraform-project.git
git push -u origin main

![image](https://github.com/user-attachments/assets/c89bee26-b4c4-46dd-9597-a00d9e44f770)

# commit the data.
git add .
git commit -m "main.tf bucket code updated"
git push origin main

#terraform deploy stage command
export release=AmazonLinux
dnf install -y dnf-plugins-core
dnf config-manager --add-repo https://rpm.releases.hashicorp.com/$release/hashicorp.repo
dnf install -y terraform
terraform init
terraform fmt -check
terraform plan -input=false
terraform apply -auto-approve -input=false

pipeline architecure:
Terraform Structure
📂 terraform-cicd/
├── 📂 modules/
│ ├── 📂 iam_roles/ (IAM roles & policies)
│ ├── 📂 codepipeline/ (CodePipeline, CodeBuild, etc.)
├── 📄 main.tf (Root module: Calls IAM & CodePipeline modules)
├── 📄 variables.tf (Defines input variables)
├── 📄 outputs.tf (Defines outputs)
├── 📄 terraform.tfvars (Defines values for variables)
├── 📄 providers.tf (Configures AWS provider)