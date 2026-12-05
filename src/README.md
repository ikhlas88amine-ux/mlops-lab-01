
# MLOps Lab 01

## Description

Ce projet a pour objectif de mettre en pratique les concepts
fondamentaux du MLOps, notamment le versionnement du code,
la gestion des branches Git et la reproductibilité des
pipelines de Machine Learning.

## Fonctionnalités

- Génération de données synthétiques.
- Préparation des données.
- Entraînement et évaluation du modèle.
- Prédiction via une API.
- Surveillance de la dérive des données.
- Gestion du rollback.

## Prérequis

- Python
- Git
- Environnement virtuel Python
- Bibliothèques nécessaires au projet

## Exécution du pipeline Machine Learning

Exécuter les scripts suivants dans l'ordre :

```bash
python src/generate_data.py
python src/prepare_data.py
python src/train.py
python src/evaluate.py
```

## Gestion des branches Git

- main : versions stables.
- develop : intégration des développements.
- feature/* : nouvelles fonctionnalités.
- release/* : préparation des versions.
- hotfix/* : corrections urgentes.

## Version 1.2.0

Cette version prépare la stabilisation du projet et améliore
la documentation des instructions d'exécution.


---

## Réponses aux questions du lab

### Étape 2 : Premier commit et historique

**Question 1 : Quelle est la différence entre `git add` et `git commit` ?**

`git add` permet de placer les modifications dans la zone d'indexation
(Staging Area) afin de préparer le prochain commit.

`git commit` permet d'enregistrer les modifications indexées dans
l'historique du dépôt Git, en leur associant un message descriptif.

---

### Étape 5 : Développement isolé d'une fonctionnalité

**Question 2 : Pourquoi utilise-t-on une branche `feature/*` ?**

Une branche `feature/*` permet de développer et de tester une nouvelle
fonctionnalité de manière isolée, sans perturber les branches principales
du projet. Une fois la fonctionnalité validée, elle peut être intégrée
dans la branche `develop`.

**Question 3 : Quelle est la différence entre développer directement
dans `develop` et travailler dans une branche isolée ?**

Développer directement dans `develop` expose la branche d'intégration
à des modifications potentiellement incomplètes ou instables.

Une branche isolée permet de développer, tester et corriger une
fonctionnalité avant son intégration, ce qui facilite la collaboration
et réduit les risques d'instabilité.

**Question 4 : Pourquoi un conflit peut-il encore apparaître lors
d'un merge ?**

Un conflit peut apparaître lorsque deux branches contiennent des
modifications incompatibles sur une même partie d'un fichier.

Git ne peut alors pas déterminer automatiquement quelle modification
conserver. Une intervention manuelle est nécessaire pour résoudre
le conflit.

---

### Étape 8 : Comprendre git reset

**Question 5 : Pourquoi `git reset --hard` est-il dangereux lorsqu'il
existe des modifications locales importantes non enregistrées dans
un commit ?**

La commande `git reset --hard` réinitialise la zone d'indexation et
les fichiers suivis du répertoire de travail selon le commit ciblé.

Les modifications locales non enregistrées peuvent être définitivement
perdues. Il est donc recommandé de sauvegarder les modifications
importantes avec un commit ou un stash avant d'utiliser cette commande.

---

### Étape 9 : Annulation sécurisée d'un commit avec git revert

**Question 6 : Pourquoi `git revert` est-il généralement préférable
à `git reset` pour annuler un changement déjà partagé avec
d'autres développeurs ?**

`git revert` crée un nouveau commit qui annule les effets d'un commit
précédent, tout en conservant l'historique existant.

Contrairement à `git reset`, il ne réécrit pas l'historique de la
branche. Il est donc préférable dans un environnement collaboratif,
car il évite de perturber le travail des autres développeurs.

---

### Étape 11 : Préparer une release avec GitFlow et créer les tags

**Question 7 : Quelle est la différence entre `release/1.2.0`
et `v1.2.0` ?**

`release/1.2.0` est une branche temporaire utilisée pour préparer,
tester et stabiliser la version 1.2.0 du projet.

`v1.2.0` est un tag qui identifie un commit précis correspondant
à la version stable publiée.

La branche peut évoluer avec de nouveaux commits, tandis que le tag
sert de référence fixe à une version particulière.

**Question 8 : Pourquoi créer une release candidate avant de publier
une version stable ?**

Une release candidate (RC) représente une version potentiellement
finale du projet. Elle permet d'effectuer les dernières vérifications,
de détecter les anomalies restantes et de valider la stabilité
du logiciel avant sa publication officielle.

**Question 9 : Pourquoi faut-il réintégrer les modifications de
release dans develop ?**

Les modifications effectuées pendant la stabilisation d'une release
doivent être réintégrées dans `develop` afin que les futures versions
bénéficient également des corrections et des améliorations apportées.

Cela permet de maintenir la cohérence entre les branches principales
et d'éviter la réapparition de problèmes déjà corrigés.

---

### Étape 12 : Correction urgente avec une branche hotfix

**Question 10 : Pourquoi une branche `hotfix/*` est-elle créée
depuis `main` et non depuis `develop` ?**

La branche `main` représente la version stable du projet.

Créer une branche `hotfix/*` depuis `main` permet de corriger rapidement
une anomalie présente dans la version stable, sans intégrer les nouvelles
fonctionnalités potentiellement incomplètes de `develop`.

**Question 11 : Que se passerait-il si le correctif était fusionné
uniquement dans main ?**

Le correctif serait présent dans la version stable, mais absent de
la branche `develop`.

L'anomalie pourrait donc réapparaître dans une future version du projet.
Il est nécessaire de réintégrer le correctif dans les deux branches.

**Question 12 : Quelle est la différence entre `feature/*`,
`release/*` et `hotfix/*` ?**

| Type de branche | Origine | Objectif | Destination |
| --- | --- | --- | --- |
| `feature/*` | `develop` | Développer une nouvelle fonctionnalité | `develop` |
| `release/*` | `develop` | Préparer et stabiliser une version | `main` et `develop` |
| `hotfix/*` | `main` | Corriger une anomalie urgente | `main` et `develop` |

---

### Étape 13 : Versionnement des données avec DVC

**Question 13 : Pourquoi les configurations DVC sont-elles versionnées
dans Git, contrairement aux fichiers de données volumineux ?**

Les fichiers de configuration DVC sont légers et contiennent les
informations nécessaires au suivi des données, des dépendances
et des sorties du pipeline.

Les fichiers volumineux, tels que les datasets et les modèles
entraînés, sont gérés par DVC afin de ne pas alourdir le dépôt Git.

Cette séparation facilite le versionnement du code et des données,
la collaboration et la reproduction des expérimentations
Machine Learning.


---

## Résultats du pipeline DVC

### Étape 14 : Création d'un pipeline reproductible

Le pipeline DVC est composé de quatre étapes :

1. `generate` : génération des données synthétiques.
2. `prepare` : préparation et prétraitement des données.
3. `train` : entraînement du modèle candidat.
4. `evaluate` : évaluation des performances du modèle.

Les quatre étapes ont été exécutées avec succès à l'aide de
la commande `dvc repro`.

### Résultats obtenus

| Indicateur | Valeur |
| --- | --- |
| Nombre d'observations générées | 1200 |
| Seed | 42 |
| Seuil de classification | 0.31 |
| F1-score de validation | 0.7216 |
| F1-score de test | 0.7081 |
| F1-score de la baseline | 0.6957 |
| Gain absolu de F1-score | 0.0124 |

Le modèle candidat obtient un F1-score supérieur à celui de la
baseline, avec une amélioration de 1,24 point de pourcentage.

### Rôle des fichiers DVC

| Élément | Rôle |
| --- | --- |
| `dvc.yaml` | Définition des étapes, commandes, dépendances et sorties |
| `dvc.lock` | Enregistrement des empreintes des dépendances et sorties |
| `.gitignore` | Exclusion des sorties DVC du suivi Git |
| Cache DVC | Conservation du contenu des sorties du pipeline |

### Étape 15 : Reproduction automatique du pipeline

DVC détecte les modifications des dépendances et réexécute
uniquement les étapes nécessaires.

Lorsqu'aucune modification n'est détectée, les étapes déjà
à jour sont ignorées.

Une modification du script de préparation entraîne la réexécution
de l'étape `prepare`. Si les données produites restent identiques,
les étapes `train` et `evaluate` peuvent être ignorées.

La reproductibilité dépend également des versions des bibliothèques,
des paramètres et du comportement des scripts.

---

## Conclusion

Ce lab permet de comprendre les principales pratiques de gestion
de versions appliquées au MLOps.

Git assure le versionnement du code source, la gestion des branches,
la résolution des conflits et la gestion des versions du projet.

DVC complète Git en assurant le suivi des données, des modèles
et des dépendances du pipeline Machine Learning.

L'association de Git, GitFlow et DVC facilite la collaboration,
la traçabilité et la reproductibilité des expérimentations.


## Expérimentation CI/CD

Test du workflow GitHub Actions sur la branche feature/ci-experiment.