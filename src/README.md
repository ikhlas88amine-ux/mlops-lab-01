# MLOps Lab 01

## 1. Présentation du projet

Ce projet a pour objectif de mettre en pratique les principes du MLOps à travers un pipeline de Machine Learning pour la prédiction du churn client.

Il permet de gérer le code source, les données, l'entraînement du modèle, son évaluation et l'automatisation de sa livraison.

## 2. Technologies utilisées

- Python
- Git et GitHub
- GitFlow
- DVC (Data Version Control)
- GitHub Actions
- Pandas, NumPy et Scikit-learn
- FastAPI
- Joblib

## 3. Installation

Créer un environnement virtuel :

```bash
python -m venv venv_mlops
```

Activer l'environnement sous Windows (CMD) :

```bash
venv_mlops\Scripts\activate.bat
```

Installer les dépendances principales :

```bash
pip install dvc pandas numpy scikit-learn joblib fastapi uvicorn
```

## 4. Lab 1 : Git, GitFlow et pipeline DVC

Git permet de versionner le code source et de suivre les modifications du projet.

La stratégie GitFlow repose sur les branches suivantes :

- `main` : version stable du projet.
- `develop` : intégration des développements.
- `feature/*` : développement de nouvelles fonctionnalités.
- `release/*` : préparation des nouvelles versions.
- `hotfix/*` : correction des problèmes urgents.

Le pipeline Machine Learning comprend quatre étapes :

1. Génération des données.
2. Préparation des données.
3. Entraînement du modèle.
4. Évaluation du modèle.

## 5. Lab 2 : Automatisation CI/CD

Le workflow GitHub Actions est défini dans le fichier `.github/workflows/mlops-ci-cd.yml`.

Il comprend trois jobs :

- **CI** : installation des dépendances et vérification de la syntaxe Python.
- **ML Validation** : reproduction du pipeline DVC, vérification du score F1 et publication des artefacts.
- **CD** : simulation du déploiement dans l'environnement staging après validation sur la branche main.

Le Quality Gate utilise un seuil F1 de 0,70 pour accepter ou refuser le modèle.

| Événement | CI | ML Validation | CD |
|---|---|---|---|
| Push sur feature ou hotfix | Oui | Non | Non |
| Push sur develop | Oui | Oui | Non |
| Push sur release | Oui | Oui | Non |
| Push sur main | Oui | Oui | Oui |
| Pull Request vers main ou develop | Oui | Non | Non |

## 6. Lab 3 : Initialisation de DVC

DVC permet de gérer les données et les artefacts Machine Learning sans les versionner directement avec Git.

L'initialisation a été réalisée à la racine du projet avec la commande :

```bash
dvc init
```

Cette commande crée notamment :

- `.dvc/` : dossier de configuration DVC.
- `.dvc/config` : fichier de configuration.
- `.dvc/.gitignore` : exclusion des fichiers internes de DVC.
- `.dvcignore` : définition des fichiers ignorés par DVC.

Ces fichiers sont versionnés avec Git et disponibles sur la branche main.

Le fichier `dvc.yaml` définit les étapes du pipeline, tandis que `dvc.lock` conserve les informations relatives aux dépendances et aux sorties.

Pour afficher le graphe des dépendances :

```bash
dvc dag
```

Pour reproduire le pipeline :

```bash
dvc repro
```

Pour vérifier son état :

```bash
dvc status
```

## 7. Structure du projet

```text
mlops-lab-01/
├── .dvc/
├── .github/
│   └── workflows/
│       └── mlops-ci-cd.yml
├── data/
├── models/
├── registry/
├── reports/
├── src/
│   ├── api.py
│   ├── generate_data.py
│   ├── prepare_data.py
│   ├── train.py
│   ├── evaluate.py
│   ├── monitor_drift.py
│   ├── pipeline_utils.py
│   ├── register.py
│   └── rollback.py
├── .dvcignore
├── .gitignore
├── dvc.yaml
├── dvc.lock
└── README.md
```

## 8. Conclusion

Ces travaux pratiques permettent de mettre en place un projet Machine Learning reproductible en combinant le versionnement du code avec Git, la gestion des données avec DVC et l'automatisation du pipeline avec GitHub Actions.

## 9. Réponses aux questions du Lab 2

### Étape 1 : Configuration du dépôt GitHub

**1. Quelle est la différence entre un dépôt local et un dépôt distant ?**

Un dépôt local se trouve sur notre ordinateur, tandis qu'un dépôt distant est hébergé sur GitHub. Le dépôt distant permet de partager le code et de collaborer avec d'autres développeurs.

**2. Pourquoi utiliser la branche develop ?**

La branche `develop` permet d'intégrer et de tester les nouvelles fonctionnalités avant de les publier sur la branche stable `main`.

**3. Quel est le rôle de la commande git push -u ?**

Elle permet de publier une branche locale sur GitHub et de l'associer à sa branche distante. Les prochains push et pull peuvent ainsi être effectués sans préciser la branche distante.

### Étape 2 : Configuration des variables, secrets et environnements

**4. Pourquoi utiliser une variable F1_GATE_THRESHOLD plutôt qu'une valeur directement écrite dans le workflow ?**

Cela permet de modifier le seuil de validation du modèle depuis les paramètres GitHub, sans modifier le fichier YAML du workflow.

**5. Pourquoi stocker les tokens et les clés SSH dans les secrets GitHub ?**

Ces informations sont sensibles. Les secrets GitHub permettent de les utiliser dans les workflows sans les exposer directement dans le code source.

**6. Quelle est la différence entre une branche et un environnement GitHub ?**

Une branche représente une version du code, tandis qu'un environnement représente une cible de déploiement, comme staging ou production. Un environnement peut également imposer des règles de protection.

### Étape 4 : Exécution et validation du workflow

**7. Pourquoi effectuer le premier commit du workflow sur develop ?**

Cela permet de tester le workflow avant son intégration dans la branche stable main.

**8. Pourquoi le job CD est-il ignoré sur une branche feature/* ?**

Les branches feature sont destinées au développement de nouvelles fonctionnalités. Dans notre workflow, le job CD est réservé aux push sur main, après validation du modèle.

**9. Quel est le rôle de needs: ci ?**

Cette instruction indique que le job de validation MLOps dépend du job CI. Il ne peut s'exécuter que si celui-ci réussit, à condition que ses autres conditions d'exécution soient satisfaites.

**10. Quelle est la différence entre le cache pip et les artefacts ML ?**

Le cache pip permet d'accélérer l'installation des dépendances lors des prochaines exécutions. Les artefacts ML permettent de conserver et de transférer les résultats du pipeline, notamment les modèles et les rapports d'évaluation.

**11. Que se passe-t-il si le score F1 est inférieur au seuil défini ?**

Le Quality Gate échoue et le job de validation MLOps s'arrête en erreur. Le job CD ne peut donc pas être exécuté.

**12. Pourquoi les contrôles sont-ils différents sur une branche release et une branche feature ?**

Une branche feature nécessite principalement une vérification rapide du code. Une branche release doit également valider le pipeline Machine Learning et les performances du modèle avant son intégration dans main.

**13. Pourquoi réintégrer la branche release dans develop ?**

Cela permet de récupérer les éventuelles corrections réalisées pendant la préparation de la release et d'éviter de les perdre dans les futurs développements.

**14. Pourquoi ajouter une approbation manuelle avant un déploiement en production ?**

Une approbation manuelle permet à une personne responsable de vérifier et d'autoriser le déploiement avant sa mise en production. Cela réduit le risque de publier une version non conforme.
