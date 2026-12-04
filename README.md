# MLOps Lab 01 --- Prédiction du churn client

## Présentation

Ce projet est un petit laboratoire MLOps qui montre les principales
étapes du cycle de vie d'un modèle de Machine Learning, depuis la
génération des données jusqu'à la mise à disposition du modèle via une
API.

Le modèle prédit si un client risque de quitter un service (*churn*).
Les données utilisées dans ce TP sont **synthétiques** : elles sont
générées pour l'exercice et ne représentent pas de vrais clients.

## Objectifs

-   Générer et préparer un jeu de données.
-   Entraîner un modèle de classification.
-   Choisir un seuil de prédiction à partir des données de validation.
-   Évaluer le modèle sur un jeu de test séparé.
-   Accepter ou rejeter un modèle avec une règle de qualité (*quality
    gate*).
-   Enregistrer les versions et les métadonnées du modèle.
-   Exposer les prédictions avec une API FastAPI.
-   Surveiller un éventuel changement dans les données (*data drift*).
-   Revenir à une version précédente du modèle en cas de besoin
    (*rollback*).

## Technologies utilisées

-   Python
-   pandas et NumPy
-   scikit-learn
-   joblib
-   FastAPI
-   Uvicorn

## Structure du projet

``` text
mlops-lab-01/
├── data/
│   ├── raw.csv
│   ├── processed.csv
│   └── splits/
├── models/
│   ├── candidate.joblib
│   ├── model.joblib
│   └── churn_model_<runid>.joblib
├── registry/
│   ├── candidate.json
│   ├── current_model.txt
│   ├── current_model.json
│   ├── metadata.json
│   └── train_stats.json
├── logs/
│   └── predictions.log
├── reports/
│   └── metrics.json
├── src/
│   ├── generate_data.py
│   ├── prepare_data.py
│   ├── pipeline_utils.py
│   ├── train.py
│   ├── evaluate.py
│   ├── register.py
│   ├── api.py
│   ├── monitor_drift.py
│   └── rollback.py
└── venv_mlops/
```

Certains fichiers et dossiers sont créés automatiquement pendant
l'exécution des scripts.

## Installation

Les commandes suivantes sont prévues pour **Windows PowerShell**, depuis
le dossier `mlops-lab-01`.

### 1. Créer et activer l'environnement virtuel

``` powershell
python -m venv venv_mlops
.\venv_mlops\Scripts\Activate.ps1
```

Si PowerShell bloque l'activation du script, appliquez uniquement une
solution adaptée à votre configuration et aux règles de sécurité de
votre ordinateur.

### 2. Installer les dépendances

``` powershell
python -m pip install --upgrade pip
pip install pandas numpy scikit-learn fastapi uvicorn joblib
```

## Exécution du pipeline

Exécutez les étapes dans l'ordre suivant, depuis la racine du projet :

### 1. Générer les données

``` powershell
python src/generate_data.py
```

Le script génère un jeu de données synthétique dans `data/raw.csv`.

### 2. Préparer les données

``` powershell
python src/prepare_data.py
```

Cette étape vérifie et prépare les données, puis enregistre le résultat
dans `data/processed.csv`.

### 3. Entraîner le modèle

``` powershell
python src/train.py
```

Le script entraîne un pipeline de classification basé sur une régression
logistique. Il sépare les données en trois parties :

-   **Entraînement : 60 %** --- pour apprendre les paramètres du modèle.
-   **Validation : 15 %** --- pour choisir le seuil de prédiction.
-   **Test : 25 %** --- pour mesurer les performances finales.

Le modèle candidat et les informations associées sont enregistrés dans
`models/` et `registry/`.

### 4. Évaluer le modèle

``` powershell
python src/evaluate.py
```

L'évaluation calcule notamment l'accuracy, la précision, le rappel et le
F1-score. Les résultats sont enregistrés dans `reports/metrics.json`.

### 5. Enregistrer le modèle si les critères sont respectés

``` powershell
python src/register.py
```

Le *quality gate* accepte le modèle si les deux conditions définies dans
le TP sont respectées :

-   le F1-score est supérieur ou égal à `0.70` ;
-   le F1-score est strictement supérieur à celui du modèle de référence
    (*baseline*).

Si le candidat est accepté, une version est enregistrée et la référence
du modèle actif est mise à jour. Si les critères ne sont pas respectés,
le modèle actif reste inchangé. Un rejet peut entraîner un code de
sortie non nul : cela signifie que le contrôle a refusé le candidat, pas
nécessairement que le script contient une erreur.

### 6. Lancer l'API

Après l'acceptation d'un modèle, lancez :

``` powershell
uvicorn src.api:app --reload
```

L'API est alors accessible localement, généralement à l'adresse
`http://127.0.0.1:8000`.

Routes disponibles :

-   `GET /health` : vérifie l'état de l'API.
-   `POST /predict` : reçoit les caractéristiques d'un client et renvoie
    une prédiction.

La documentation interactive de FastAPI est disponible à l'adresse
`http://127.0.0.1:8000/docs`.

Les prédictions sont enregistrées dans `logs/predictions.log`.

### 7. Surveiller le data drift

``` powershell
python src/monitor_drift.py
```

Le script compare certaines moyennes des caractéristiques numériques
observées dans les logs aux statistiques de référence de l'entraînement.
Il signale un écart lorsque le score calculé atteint le seuil configuré
dans le script.

Cette surveillance est volontairement simple : elle constitue un
indicateur de changement dans les données, mais ne prouve pas à elle
seule que la qualité des prédictions a diminué. Le script ne met pas en
place un service complet d'alertes externes.

### 8. Revenir à une version précédente

``` powershell
python src/rollback.py
```

Le script tente de restaurer une version précédemment acceptée et de
mettre à jour la référence du modèle actif. Utilisez-le après avoir
vérifié que l'historique contient bien une version précédente valide.

## Comprendre `models/` et `registry/`

  -----------------------------------------------------------------------
  Dossier                             Rôle
  ----------------------------------- -----------------------------------
  `models/`                           Contient les fichiers du modèle
                                      entraîné, par exemple
                                      `candidate.joblib` et les versions
                                      enregistrées.

  `registry/`                         Contient les métadonnées, les
                                      statistiques de référence et les
                                      fichiers qui indiquent quelle
                                      version est active.
  -----------------------------------------------------------------------

Le fichier `registry/current_model.txt` indique le nom du fichier du
modèle actif. L'API utilise cette référence pour charger le modèle.

## Cycle de vie résumé

``` text
Génération des données
        ↓
Préparation des données
        ↓
Entraînement du modèle candidat
        ↓
Évaluation sur le jeu de test
        ↓
Quality gate
   ┌────┴────┐
Accepté    Rejeté
   ↓          ↓
Version      Modèle actif
enregistrée  inchangé
   ↓
API de prédiction
   ↓
Logs et surveillance du drift
   ↓
Rollback si nécessaire
```

## Points à connaître

-   Le projet est conçu pour l'apprentissage et la démonstration des
    concepts MLOps, pas comme une plateforme de production complète.
-   Les données sont synthétiques.
-   Le seuil utilisé par l'API doit rester cohérent avec celui retenu
    pendant l'entraînement. Dans la version actuelle du TP,
    l'entraînement sélectionne un seuil de validation, alors que l'API
    utilise un seuil fixe de `0.5` : ce point peut être amélioré en
    enregistrant le seuil choisi avec le modèle et en le réutilisant
    dans l'API.
-   Le contrôle du *data drift* est basique et porte sur les
    caractéristiques numériques.
-   Pour un déploiement réel, il faudrait notamment ajouter des tests
    automatisés, une gestion plus robuste des versions et des erreurs,
    une sécurité de l'API et une surveillance plus complète.

## Auteur

Projet réalisé dans le cadre d'un laboratoire d'initiation au MLOps.
