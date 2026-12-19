# TP4 — DevSecOps : sécurisation d'applications avec Docker, Trivy et Argo CD

[![CI Docker / Trivy](https://github.com/KarimGASMI-IT/gitops-demo/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/KarimGASMI-IT/gitops-demo/actions/workflows/ci-cd.yml)
[![Scan Python](https://github.com/KarimGASMI-IT/gitops-demo/actions/workflows/trivy-scan.yml/badge.svg?branch=main)](https://github.com/KarimGASMI-IT/gitops-demo/actions/workflows/trivy-scan.yml)

> **Travaux pratiques DevSecOps (TP4)** — Mise en place d'un contrôle de sécurité dans un pipeline CI/CD, publication conditionnelle sur Docker Hub et déploiement GitOps dans Kubernetes avec Argo CD.
>
> **Note :** le workflow Python est volontairement en échec tant que l'image `app-vuln` contient des vulnérabilités HIGH/CRITICAL. Son badge rouge démontre le fonctionnement du contrôle de sécurité.

## Objectifs

- Construire et exécuter des applications conteneurisées avec **Docker**.
- Scanner les images avec **Trivy** et détecter les vulnérabilités **HIGH** et **CRITICAL**.
- **Bloquer le pipeline** lorsqu'une image ne respecte pas le seuil de sécurité.
- Publier sur **Docker Hub** uniquement l'image Node.js validée.
- Déployer l'image référencée dans les manifestes Kubernetes via **Argo CD**.
- Comparer une application Python Flask corrigée et une application volontairement vulnérable.

## Technologies utilisées

| Outil | Rôle |
| --- | --- |
| Ubuntu 24.04 / VMware | Environnement de laboratoire |
| Docker | Construction et exécution des images |
| Node.js 20 / Express | Application web principale |
| Python / Flask | Comparaison des images sécurisée et vulnérable |
| Trivy | Analyse des vulnérabilités des images |
| GitHub Actions | Automatisation des builds et des scans |
| Docker Hub | Registre de l'image Node.js validée |
| Minikube / Kubernetes | Exécution de l'application conteneurisée |
| Argo CD | Synchronisation GitOps des manifestes Kubernetes |

## Architecture

```mermaid
flowchart TD
    A[Push sur main : app-secure ou workflow CI] --> B[GitHub Actions : ci-cd.yml]
    B --> C[Docker build Node.js]
    C --> D{Trivy : HIGH / CRITICAL ?}
    D -->|Oui| E[Pipeline en échec : aucun push]
    D -->|Non| F[Push Docker Hub : tag SHA du commit]

    G[Commit de manifests/deployment.yaml] --> H[Argo CD : synchronisation automatique]
    H --> I[Kubernetes / Minikube]
    F -. Image référencée par le manifeste .-> I

    J[Push sur main : app-sec, app-vuln ou workflow Python] --> K[GitHub Actions : trivy-scan.yml]
    K --> L[Scan app-sec : accepté]
    K --> M[Scan app-vuln : bloqué]
```

**Important :** le pipeline Node.js construit, scanne puis publie l'image, **mais ne met pas automatiquement à jour** `manifests/deployment.yaml`. Le nouveau tag doit être inscrit et commité dans ce manifeste. **Argo CD déploie ensuite automatiquement** l'état déclaré dans Git.

## Structure du dépôt

```text
gitops-demo/
├── .github/
│   └── workflows/
│       ├── ci-cd.yml                  # Build, scan Trivy et push Node.js
│       └── trivy-scan.yml             # Matrice de scans Python
├── app-secure/
│   ├── .dockerignore
│   ├── Dockerfile                     # Image Node.js multi-stage
│   ├── app.js
│   └── package.json
├── app-sec/
│   ├── Dockerfile                     # Python 3.13 / Alpine, image corrigée
│   └── app.py
├── app-vuln/
│   ├── Dockerfile                     # Python 3.10 / Flask 1.1.1, test volontaire
│   └── app.py
├── manifests/
│   ├── deployment.yaml               # Image Docker Hub à déployer
│   ├── service.yaml                  # Service Kubernetes NodePort
│   └── node-app-secure-argocd.yaml   # Application Argo CD
├── .gitignore
└── README.md
```

## 1. Application Node.js sécurisée

L'application expose le port **3000** et répond :

```text
Node app secure is running!
```

Son Dockerfile utilise une **construction multi-stage**, une image `node:20-alpine3.22`, un nettoyage des outils inutiles dans l'image finale et une exécution sous un utilisateur non-root (`node`). Les dépendances de l'application utilisent notamment **Express 4.22.3**.

### Construire et tester localement

```bash
git clone https://github.com/KarimGASMI-IT/gitops-demo.git
cd gitops-demo

docker build -t node-app-secure:local ./app-secure
docker run --rm -p 3000:3000 node-app-secure:local
```

Dans un second terminal :

```bash
curl http://localhost:3000
```

### Scanner avec Trivy

```bash
trivy image --scanners vuln --severity HIGH,CRITICAL \
  --exit-code 1 node-app-secure:local
```

- **Code retour `0`** : aucune vulnérabilité HIGH/CRITICAL détectée selon la base Trivy utilisée.
- **Code retour `1`** : au moins une vulnérabilité HIGH/CRITICAL détectée ; le contrôle bloque la suite du pipeline.

Le scan ne constitue pas une garantie d'absence de toute vulnérabilité ou de tout risque.

## 2. Pipeline CI Node.js : `ci-cd.yml`

Fichier : [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml)

Le workflow se lance sur les changements de `app-secure/**` ou de son propre fichier, lors d'un **push sur `main`**. Il peut aussi être lancé manuellement (`workflow_dispatch`).

**Étapes :**

1. Récupération du code avec `actions/checkout`.
2. Construction de l'image Docker, identifiée par le SHA du commit GitHub.
3. Scan Trivy sur les vulnérabilités **HIGH** et **CRITICAL** (`exit-code: '1'`).
4. **Uniquement si le scan réussit** : connexion à Docker Hub avec les secrets GitHub.
5. Publication de l'image validée sur Docker Hub.

### Secrets GitHub requis

Dans **Settings → Secrets and variables → Actions**, créer :

| Secret | Contenu |
| --- | --- |
| `DOCKERHUB_USERNAME` | Nom d'utilisateur Docker Hub |
| `DOCKERHUB_TOKEN` | Jeton Docker Hub autorisé à publier une image |

Ne jamais enregistrer le token dans le dépôt, un Dockerfile ou un README.

**Registre Docker Hub :** [karim69009/node-app-secure](https://hub.docker.com/r/karim69009/node-app-secure)

## 3. Déploiement Kubernetes avec Argo CD

Les ressources de l'application Node.js se trouvent dans [`manifests/`](manifests/).

- **Namespace :** `node-app-secure`
- **Deployment :** `node-app-secure`, avec une réplique
- **Service :** `node-app-service`, port `3000`, type `NodePort`
- **Application Argo CD :** `node-app-secure`
- **Dépôt GitOps :** branche `main`, chemin `manifests/`
- **Synchronisation :** automatique, `prune: true` et `selfHeal: true`

### Installer l'application sur un cluster déjà configuré

Pré-requis : cluster Kubernetes accessible et Argo CD installé dans le namespace `argocd`.

```bash
kubectl create namespace node-app-secure
kubectl apply -f manifests/node-app-secure-argocd.yaml
```

> **Sur la VM utilisée pendant le TP**, `kubectl` peut être remplacé par `sudo minikube kubectl --` si nécessaire.

Vérifier l'état :

```bash
kubectl get applications -n argocd
kubectl get pods,deployments,services -n node-app-secure
```

Accéder à l'application via un port-forward (dans un terminal dédié) :

```bash
kubectl port-forward -n node-app-secure svc/node-app-service 3001:3000
```

Puis :

```bash
curl http://localhost:3001
# Node app secure is running!
```

### Image déployée lors de la validation du TP

```text
karim69009/node-app-secure:c656db1752d583a94f87dfde35b32f4908acf3d9
```

Cette référence est définie dans [`manifests/deployment.yaml`](manifests/deployment.yaml). Pour déployer une nouvelle version, modifier le tag de l'image dans ce fichier et pousser le commit sur `main` : Argo CD détectera le changement.

## 4. Test négatif : Trivy bloque une image Node.js vulnérable

Une branche distincte, **`tp4-test-vulnerable`**, a servi à tester temporairement **Express 4.17.2** sans modifier le déploiement stable sur `main`.

Le workflow Node.js a été lancé **manuellement en sélectionnant cette branche**, car le déclencheur `push` du pipeline vise `main` uniquement.

**Résultat observé :**

- Build Docker : **réussi**.
- Scan Trivy : **6 vulnérabilités HIGH détectées**.
- Job GitHub Actions : **échec avec code retour `1`**.
- Connexion et publication Docker Hub : **non exécutées**.

Ce test démontre le blocage de la publication d'une image vulnérable **par le pipeline CI**.

## 5. Comparaison Python Flask

Deux applications distinctes illustrent le comportement du scanner.

| Caractéristique | `app-sec` | `app-vuln` |
| --- | --- | --- |
| Objectif | Image corrigée | Image volontairement vulnérable |
| Base finale | `python:3.13-alpine3.23` | `python:3.10-slim` |
| Flask | Version récente | Version figée `1.1.1` |
| Renforcement | Mise à jour Alpine, retrait de `pip` après installation, utilisateur non-root | Configuration de démonstration non sécurisée |
| Scan final HIGH/CRITICAL | **Accepté** | **Bloqué** |

L'image `app-vuln` est réservée à l'apprentissage : **ne pas la publier ni la déployer en production**.

### Construire et analyser les images

```bash
docker build -t app-sec ./app-sec
docker build -t app-vuln ./app-vuln

trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 1 app-sec
trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 1 app-vuln
```

Tester la réponse de l'application corrigée :

```bash
docker run --rm app-sec python -c \
  "from app import app; print(app.test_client().get('/').get_data(as_text=True))"
# App secure is running!
```

### Workflow Python : `trivy-scan.yml`

Fichier : [`.github/workflows/trivy-scan.yml`](.github/workflows/trivy-scan.yml)

Ce second workflow utilise une **matrice GitHub Actions** avec deux jobs indépendants, `Scan app-sec` et `Scan app-vuln` (`fail-fast: false`). Il se déclenche sur les modifications des dossiers Python ou de son fichier YAML sur `main`, ainsi que manuellement.

Les deux images sont construites puis scannées avec la **même politique Trivy** :

```yaml
severity: HIGH,CRITICAL
exit-code: '1'
vuln-type: os,library
```

**Exécution observée :**

| Job | Résultat GitHub Actions | Signification |
| --- | --- | --- |
| `Scan app-sec` | ✅ Réussi | Image acceptée par le contrôle |
| `Scan app-vuln` | ❌ Échoué | Vulnérabilités HIGH détectées |
| **Workflow global** | ❌ Échoué (attendu) | Le contrôle n'a pas laissé passer le job vulnérable |

Le rapport du job vulnérable indiquait notamment **3 vulnérabilités HIGH parmi les paquets Python**, dont `CVE-2023-30861` affectant Flask 1.1.1. Les résultats des scans peuvent évoluer avec les images de base et les bases de vulnérabilités.

## 6. Résultats du TP

| Contrôle | Validation |
| --- | --- |
| Image Node.js construite et exécutée | ✅ |
| Image Node.js corrigée acceptée par Trivy | ✅ |
| Publication conditionnelle sur Docker Hub | ✅ |
| Image Node.js vulnérable bloquée avant publication | ✅ |
| Déploiement GitOps de l'image Node.js via Argo CD | ✅ |
| Image Python corrigée : scan accepté | ✅ |
| Image Python vulnérable : scan bloqué | ✅ |
| Applications Argo CD : `Synced / Healthy` | ✅ |

Lors de la vérification finale, les applications **`guestbook`**, **`guestbook-cli`**, **`nginx-demo`** et **`node-app-secure`** étaient toutes `Synced` et `Healthy`.

## 7. Pistes d'amélioration

- Automatiser la mise à jour du tag dans `manifests/deployment.yaml` **après** validation et publication, avec une étape GitOps dédiée.
- Épingler les dépendances Python et Node.js avec des fichiers de verrouillage et contrôler leur mise à jour.
- Épingler les images de base Docker par digest et automatiser leur maintenance.
- Ajouter des tests applicatifs, un scan de secrets et des contrôles de configuration Kubernetes.
- Utiliser des environnements séparés pour les essais vulnérables et les déploiements réels.

## Liens utiles

- **Dépôt GitHub :** https://github.com/KarimGASMI-IT/gitops-demo
- **GitHub Actions :** https://github.com/KarimGASMI-IT/gitops-demo/actions
- **Docker Hub :** https://hub.docker.com/r/karim69009/node-app-secure
- **Trivy :** https://trivy.dev/
- **Argo CD :** https://argo-cd.readthedocs.io/

---

**Conclusion :** ce TP met en pratique le principe *shift-left security* : le contrôle des vulnérabilités intervient **avant la publication** d'une image Docker. Kubernetes et Argo CD appliquent ensuite l'état déclaré dans Git, sans déployer automatiquement une image simplement parce qu'elle vient d'être construite.
