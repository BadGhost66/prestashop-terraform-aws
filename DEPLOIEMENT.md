# Déploiement de PrestaShop sur AWS avec Terraform

## 1. Périmètre

Ce document présente **la méthode de déploiement avec Terraform** d'une architecture PrestaShop déjà conçue et documentée dans un précédent projet AWS manuel. L'objectif n'est pas de réexpliquer la conception réseau ou les composants de la boutique, mais de montrer comment cette infrastructure a été **traduite en code**, puis organisée en phases de déploiement reproductibles.

Le travail combine deux opérations : **Terraform provisionne les ressources AWS**, tandis que des scripts Bash préparent PrestaShop sur une instance EC2 temporaire (*builder*). Après l'installation initiale, une AMI permet le lancement de deux serveurs applicatifs privés sans réinstallation du logiciel.

L'accès au compte AWS est configuré au préalable au moyen d'un profil AWS CLI / IAM Identity Center autorisé. Le provider Terraform utilise ces identifiants pour appeler les API AWS ; aucune clé d'accès n'est écrite en dur dans les fichiers Terraform.

## 2. Organisation des fichiers Terraform

Tous les `.tf` situés à la racine de `app/` forment **une seule configuration**, même si les ressources sont réparties en plusieurs fichiers. Cette séparation sert à rendre l'architecture plus lisible. Terraform déduit l'ordre de création des ressources à partir de leurs références et dépendances.

| Fichier | Rôle et configurations essentielles |
|---|---|
| `versions.tf` | Définit les contraintes de version de Terraform et du provider `hashicorp/aws`. |
| `providers.tf` | Configure AWS dans la région souhaitée, applique des tags communs et découvre les zones de disponibilité ainsi que l'AMI Amazon Linux 2023 du builder. |
| `variables.tf` | Regroupe les paramètres modifiables : région, types EC2, classe/version MySQL, activation des phases et option d'affinité ALB. |
| `terraform.tfvars.example` | Fournit un modèle de valeurs à copier localement en `terraform.tfvars` avant le déploiement, sans inclure de secret. |
| `network.tf` | Déclare le VPC, les six sous-réseaux, les tables de routage, l'IGW et les Security Groups. La NAT et sa route privée ne sont créées qu'à la dernière phase. |
| `iam.tf` | Crée deux rôles/profils EC2 : un pour le builder, un pour les serveurs PrestaShop. Le premier prépare la configuration, le second ne fait que la lire. |
| `database.tf` | Crée RDS MySQL Single-AZ et son subnet group, ainsi qu'un secret maître géré directement par RDS. |
| `storage.tf` | Provisionne EFS, deux points de montage réseau, un Access Point et le secret contenant ultérieurement le fichier `parameters.php` de PrestaShop. |
| `load_balancer.tf` | Décrit l'ALB public, son listener HTTP et le Target Group avec un contrôle de santé `/healthz.php`. |
| `compute.tf` | Déclare le builder EC2, la capture conditionnelle de son AMI, le Launch Template et l'Auto Scaling Group de deux instances privées. |
| `observability.tf` | Crée des groupes CloudWatch Logs pour les journaux Apache et le démarrage des EC2 applicatives. |
| `outputs.tf` | Affiche les identifiants et endpoints nécessaires aux étapes suivantes : EC2, RDS, EFS, ALB, AMI et ASG. |

### Les variables de progression

Trois variables pilotent l'ordre des grandes étapes : `enable_services`, `enable_ami` et `enable_runtime`. Au début, elles valent toutes `false`. L'activation progressive de ces valeurs crée les composants nécessaires **dans le même projet et le même state Terraform**.

Cette approche est volontaire, RDS, EFS et l'ALB ne sont déployés qu'après validation des logiciels sur le builder, et la NAT Gateway n'est créée qu'une fois l'AMI prête. Cela réduit les frais liés aux services inutilisés pendant la préparation.

## 3. Organisation des scripts

Terraform ne configure pas automatiquement toutes les applications hébergées sur EC2. Pour cela, le projet comprend des scripts Linux exécutés sur le builder ou dans les instances lancées depuis l'AMI.

| Script | Fonction dans le déploiement |
|---|---|
| `prepare-builder.sh` | Installe Apache, PHP 8.3, les extensions, le client SQL et les outils EFS/CloudWatch, puis prépare les fichiers de PrestaShop 9.1.5 sans lancer son installateur. |
| `upload-to-builder.sh` | Depuis Ubuntu, utilise AWS Systems Manager Run Command pour copier les scripts non secrets sur l'EC2 builder sans ouvrir de port SSH. |
| `show-builder-exports.sh` | Récupère les identifiants et DNS générés par Terraform afin de les utiliser dans la session distante du builder. |
| `install-prestashop.sh` | Monte EFS, crée l'utilisateur MySQL applicatif `ps_app`, lance une installation unique de PrestaShop sur RDS et enregistre `parameters.php` dans Secrets Manager. |
| `prestashop-runtime.sh` | Au démarrage des EC2 privées, monte EFS, récupère la configuration depuis Secrets Manager dans un répertoire en RAM, démarre Apache/PHP et vérifie l'application. |
| `prestashop-runtime.service` | Définit le service systemd appelé sur les EC2 applicatives. |
| `cloudwatch-prestashop.json` | Configure l'agent CloudWatch pour transmettre des métriques et journaux. |
| `prepare-ami.sh` | Place les scripts nécessaires dans l'image, nettoie le builder, vérifie l'absence de `parameters.php` sur son volume EBS avant capture. |
| `asg-user-data.sh` | Exécuté au premier boot d'une EC2 ASG, active le service de runtime déjà installé dans l'AMI. |

Le compte maître RDS est utilisé **uniquement pendant l'installation initiale**, pour créer `ps_app` et lui accorder des privilèges dans la base PrestaShop. Les instances définitives utilisent les paramètres générés par l'installateur, sans devoir connaître le mot de passe administrateur RDS.

## 4. Déroulement du déploiement

### Phase A — Initialisation Terraform et préparation AWS

Sur le PC operateur, l'opérateur installe Terraform et AWS CLI, configure son profil d'identité AWS puis se place dans le répertoire `app/`. Le fichier `terraform.tfvars` contient les valeurs de son environnement.

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=ps-A.tfplan
terraform show ps-A.tfplan
terraform apply ps-A.tfplan
```

`init` prépare le projet et installe le provider. `plan` calcule les modifications envisagées et produit le fichier `ps-A.tfplan` ; `show` permet d'en contrôler le contenu ; `apply` appelle les API AWS pour créer les ressources prévues. Le plan est relu avant exécution.

La première phase crée le réseau, les règles de sécurité, les rôles IAM et le builder EC2 accessible via Session Manager, sans créer encore les services RDS/ALB/EFS facturables.

### Phase B — Installation des logiciels sur le builder

Le builder est préparé avec `prepare-builder.sh`, transféré via SSM Run Command puis exécuté sur Amazon Linux 2023. Les vérifications portent sur PHP 8.3, Apache et la disponibilité de l'installateur PrestaShop. La boutique n'est pas encore initialisée dans MySQL.

### Phase C — Création des services de données et de publication

L'opérateur active `enable_services=true` dans `terraform.tfvars`, prépare et applique un nouveau plan. Terraform ajoute RDS MySQL, EFS régional avec son Access Point, le secret applicatif, les permissions IAM nécessaires et l'ALB.

Les commandes `terraform output` fournissent ensuite le DNS RDS, le DNS ALB, les ARN des secrets et les identifiants EFS utilisés par les scripts sur le builder.

### Phase D — Installation unique de PrestaShop

`install-prestashop.sh` monte EFS, prépare les répertoires de médias partagés et utilise temporairement les identifiants maître RDS pour créer l'utilisateur SQL `ps_app`. L'installateur officiel `install/index_cli.php` configure la boutique une seule fois avec le DNS ALB et la base déjà créée.

Le fichier de paramètres généré par l'installateur est envoyé dans Secrets Manager. Les futurs serveurs utiliseront **la même configuration**, les mêmes médias EFS et la même base RDS.

### Phase E — Préparation et capture de l'AMI

Le script `prepare-ami.sh` installe les fichiers du runtime, le service systemd et la configuration CloudWatch ; il nettoie les données temporaires, démonte les répertoires montés en RAM et vérifie l'absence du fichier de paramètres sur le disque du builder. L'opérateur active ensuite `enable_ami=true` pour que Terraform crée l'image EC2 privée.

### Phase F — Déploiement des instances applicatives

Avec `enable_runtime=true`, Terraform crée la NAT Gateway tardive, le Launch Template, l'ASG désirant deux instances privées et les groupes CloudWatch Logs. Les nouvelles EC2 démarrent avec le code Presta déjà présent dans l'AMI. Leur `user_data` active le service Linux qui remonte EFS, lit la configuration applicative en RAM et démarre Apache/PHP.

L'ALB transmet les requêtes aux cibles déclarées saines par le contrôle `/healthz.php`.

### Phase G — Validation et suppression

Les tests prévus vérifient l'affichage de la boutique, les deux cibles ALB, le partage des fichiers EFS entre AZ, la persistance MySQL, les logs, le remplacement d'un nœud ASG et l'absence d'accès public direct aux serveurs privés. Les résultats et captures sont ensuite effectué

Pour terminer le laboratoire :

```bash
terraform plan -destroy
terraform destroy
```

Les ressources suivies par le state sont supprimées après confirmation. Un contrôle supplémentaire des snapshots EBS/AMI, des secrets, des sauvegardes et des ressources facturables est effectué dans la console AWS.

## 5. Ce que démontre cette variante Terraform

La reproduction de PrestaShop permet de travailler l'IaC dans un environnement plus complexe qu'une simple VM.
