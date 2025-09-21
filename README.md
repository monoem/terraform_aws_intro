# Terraform + Python — Gestion de CV sur AWS

Ce dépôt montre comment utiliser **Terraform** pour provisionner l’infrastructure AWS pour un projet Python de gestion de CV. Il est conçu pour démontrer les bonnes pratiques et la maîtrise de Terraform dans un contexte réel.

Terraform est un outil open-source d’**Infrastructure as Code (IaC)** développé par HashiCorp. Il permet de décrire, déployer et gérer des infrastructures sur AWS, Azure, GCP, etc., via des fichiers `.tf` déclaratifs. Terraform crée, met à jour et supprime des ressources, et garde l’état dans `terraform.tfstate`.

Avec Terraform, on peut créer EC2, VPC, Subnets, Security Groups, provisionner RDS, déployer bucket S3, configurer ALB, définir politiques IAM, organiser l’infrastructure avec des modules réutilisables et versionner l’infrastructure.

Les modules Terraform peuvent être publics (terraform-aws-vpc, terraform-aws-ec2-instance), spécifiques à ton projet (cv_app_backend, cv_app_s3_bucket) ou des templates préconfigurés à adapter. Bonnes pratiques : combiner modules publics (stables) et modules spécifiques (besoin métier).

Le projet Python est une application minimaliste (Flask) pour la gestion des CV, permettant de télécharger des CV, les stocker sur S3, et les lister/rechercher. L’architecture cible est :

VPC
├── Public Subnet
│ └── ALB
├── Private Subnet
│ ├── EC2 (Python App)
│ └── RDS (PostgreSQL)
└── S3 bucket
IAM Roles / Security Groups

bash
Copy code

Structure du projet Git :

cv-aws-project/
├── README.md
├── python-app/
│ ├── app.py
│ ├── config.py
│ └── requirements.txt
├── terraform/
│ ├── main.tf
│ ├── variables.tf
│ ├── outputs.tf
│ ├── terraform.tfvars
│ └── modules/
│ ├── vpc/
│ ├── ec2/
│ ├── rds/
│ └── s3/
└── .gitignore

python
Copy code

## Python App

**python-app/app.py**
```python
from flask import Flask, request, redirect, url_for, render_template_string
import boto3
import os

app = Flask(__name__)
S3_BUCKET = os.environ.get("S3_BUCKET", "cv-bucket-demo")
AWS_REGION = os.environ.get("AWS_REGION", "us-east-1")
s3_client = boto3.client('s3', region_name=AWS_REGION)

HTML_PAGE = """
<!doctype html>
<title>Upload CV</title>
<h1>Upload CV</h1>
<form method=post enctype=multipart/form-data>
  <input type=file name=file>
  <input type=submit value=Upload>
</form>
<h2>Files in bucket:</h2>
<ul>
{% for file in files %}
  <li>{{ file }}</li>
{% endfor %}
</ul>
"""

@app.route("/", methods=["GET","POST"])
def upload_file():
    files = [obj['Key'] for obj in s3_client.list_objects_v2(Bucket=S3_BUCKET).get('Contents',[])]
    if request.method=="POST":
        file = request.files['file']
        s3_client.upload_fileobj(file, S3_BUCKET, file.filename)
        return redirect(url_for('upload_file'))
    return render_template_string(HTML_PAGE, files=files)

if __name__=="__main__":
    app.run(host="0.0.0.0", port=5000)
python-app/requirements.txt

nginx
Copy code
boto3
Flask
python-app/config.py

python
Copy code
import os
AWS_ACCESS_KEY_ID = os.environ.get("AWS_ACCESS_KEY_ID")
AWS_SECRET_ACCESS_KEY = os.environ.get("AWS_SECRET_ACCESS_KEY")
S3_BUCKET = os.environ.get("S3_BUCKET", "cv-bucket-demo")
AWS_REGION = os.environ.get("AWS_REGION", "us-east-1")
Terraform
terraform/main.tf

hcl
Copy code
terraform {
  required_version = ">= 1.5"
  required_providers {
    aws = { source="hashicorp/aws" version="~> 5.0" }
  }
}

provider "aws" { region = var.aws_region }

module "vpc" { source = "./modules/vpc" vpc_cidr = var.vpc_cidr }

module "s3" { source = "./modules/s3" bucket_name = var.s3_bucket_name }

module "rds" {
  source     = "./modules/rds"
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  db_name    = var.db_name
  db_username= var.db_username
  db_password= var.db_password
}

module "ec2" {
  source        = "./modules/ec2"
  vpc_id        = module.vpc.vpc_id
  subnet_ids    = module.vpc.public_subnets
  key_name      = var.ec2_key_name
  instance_type = var.ec2_instance_type
  s3_bucket     = module.s3.bucket_name
}
terraform/variables.tf

hcl
Copy code
variable "aws_region" { default = "us-east-1" }
variable "vpc_cidr" { default = "10.0.0.0/16" }
variable "s3_bucket_name" { default = "cv-bucket-demo" }
variable "db_name" {}
variable "db_username" {}
variable "db_password" {}
variable "ec2_key_name" {}
variable "ec2_instance_type" { default = "t2.micro" }
terraform/outputs.tf

hcl
Copy code
output "ec2_public_ip" { value = module.ec2.public_ip }
output "s3_bucket_name" { value = module.s3.bucket_name }
output "rds_endpoint" { value = module.rds.db_endpoint }
Instructions Terraform
Initialiser le projet :

bash
Copy code
cd terraform
terraform init
Vérifier le plan :

bash
Copy code
terraform plan
Appliquer la configuration :

bash
Copy code
terraform apply
Inspecter les outputs :

bash
Copy code
terraform output
Détruire l’infrastructure si nécessaire :

bash
Copy code
terraform destroy
Bonnes pratiques
Ne jamais versionner le terraform.tfstate sur GitHub public. Utiliser backend distant (S3 + DynamoDB) en production.

Séparer environnements (dev/staging/prod) avec workspaces ou dossiers différents.

Stocker secrets dans AWS Secrets Manager ou Parameter Store.

Documenter chaque module et output.

Automatiser le déploiement avec CI/CD.
