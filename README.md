# PrestaShop sur AWS — Reproduction d'une infrastructure avec Terraform

Ce projet est la **reconstruction avec Terraform d'un précédent laboratoire de déploiement manuel de PrestaShop sur AWS**. Le premier projet consistait à héberger une boutique PrestaShop fictive sur une infrastructure comprenant un équilibreur de charge, plusieurs serveurs applicatifs, une base de données managée et des fichiers partagés.

**L'architecture cible est conservée : seule la méthode de déploiement change.** Les ressources AWS, initialement créées depuis la console, sont ici déclarées dans des fichiers Terraform (HCL). L'objectif est de comprendre et de pratiquer l'**Infrastructure as Code (IaC)** : traduire une architecture existante en code, gérer les dépendances entre services, déployer progressivement et pouvoir supprimer l'environnement de façon maîtrisée.

L'étude détaillée de PrestaShop, des sous-réseaux, du routage, de la sécurité et de l'architecture e-commerce appartient au **projet de déploiement manuel**. Ce dépôt se concentre volontairement sur **la démarche Terraform, l'installation initiale sur un builder et la reproductibilité des instances via une AMI**.

**Dépôt du déploiement manuel :** https://github.com/BadGhost66/prestashop-aws-deployment.git **.

## Objectifs

L'objectif principal de ce LAB est de mieux comprendre et pratiquer l'infrastructure as code en reproduisant avec Terraform l'architecture AWS déjà définie pour le projet manuel, organiser l'infrastructure en fichiers HCL lisibles, modifiables et versionnables et ainsi comprendre le fonctionnement du provider AWS et les interactions entre terraform et AWS.

## Infrastructure reproduite

```mermaid
flowchart TB
    U[Visiteur HTTPS de demonstration] --> ALB[Application Load Balancer public]
    ALB --> A[EC2 PrestaShop privee AZ A]
    ALB --> B[EC2 PrestaShop privee AZ B]
    A --> RDS[(RDS MySQL Single-AZ)]
    B --> RDS
    A --> EFS[(EFS regional partage)]
    B --> EFS
    A --> SEC[Secrets Manager]
    B --> SEC
    AMI[AMI issue du builder] -.-> A
    AMI -.-> B
```

Les services principaux sont EC2/AMI/ASG, ALB, RDS MySQL, EFS, Secrets Manager, VPC/IAM, Systems Manager et CloudWatch. **Le dimensionnement, les choix réseau et la justification de chacun de ces services sont documentés dans le projet manuel de référence.**

## Structure du dépôt

```text
PrestaShop_Terraform/
├── app/
│   ├── versions.tf
│   ├── providers.tf
│   ├── variables.tf
│   ├── terraform.tfvars.example
│   ├── network.tf
│   ├── iam.tf
│   ├── database.tf
│   ├── storage.tf
│   ├── load_balancer.tf
│   ├── compute.tf
│   ├── observability.tf
│   ├── outputs.tf
│   └── scripts/
│       ├── prepare-builder.sh
│       ├── upload-to-builder.sh
│       ├── show-builder-exports.sh
│       ├── install-prestashop.sh
│       ├── prestashop-runtime.sh
│       ├── prestashop-runtime.service
│       ├── cloudwatch-prestashop.json
│       ├── prepare-ami.sh
│       └── asg-user-data.sh
├
└── documentation_a_publier/
    ├── README.md
    ├── DEPLOIEMENT.md
```

`app/` contient le code d'infrastructure et les scripts et `documentation_a_publier`, contient la documentation synthétique destinée au portfolio.
[voir DEPLOIEMENT.md](DEPLOIEMENT.md) : rôle des fichiers et scripts, déroulement des phases et contrôles.


> [!IMPORTANT]
> **Statut du projet : déploiement AWS non effectué.**
>
> Ce projet a fait l'objet d'un travail approfondi de conception, de préparation technique et de documentation. L'architecture, les configurations, les scripts et les procédures de déploiement ont été préparés. Cependant, le déploiement sur une infrastructure AWS réelle n'a pas pu être exécuté en raison d'un problème d'accès à mon compte AWS.

