# Dexter 🤖

Dexter est un agent autonome de recherche financière qui réfléchit, planifie et apprend en travaillant. Il effectue des analyses en utilisant la planification de tâches, l'auto-réflexion et des données de marché en temps réel. Pensez à Claude Code, mais conçu spécifiquement pour la recherche financière.

## Vue d'ensemble

Dexter transforme des questions financières complexes en plans de recherche clairs et structurés, étape par étape. Il exécute ces tâches en utilisant des données de marché en direct, vérifie son propre travail et affine les résultats jusqu'à obtenir une réponse confiante et étayée par des données.

**Capacités principales :**
- **Planification intelligente des tâches** : Décompose automatiquement les requêtes complexes en étapes de recherche structurées
- **Exécution autonome** : Sélectionne et exécute les bons outils pour collecter des données financières
- **Auto-validation** : Vérifie son propre travail et itère jusqu'à ce que les tâches soient complètes
- **Données financières en temps réel** : Accès aux comptes de résultat, bilans et tableaux de flux de trésorerie
- **Fonctionnalités de sécurité** : Détection de boucles intégrée et limites d'étapes pour éviter l'exécution incontrôlée

## Prérequis

- Python 3.10 ou supérieur
- Gestionnaire de paquets [uv](https://github.com/astral-sh/uv)
- Clé API OpenAI (obtenir [ici](https://platform.openai.com/api-keys))
- Clé API Financial Datasets (obtenir [ici](https://financialdatasets.ai))

## Installation

1. Cloner le dépôt :
```bash
git clone https://github.com/virattt/dexter.git
cd dexter
```

2. Installer les dépendances avec uv :
```bash
uv sync
```

3. Configurer vos variables d'environnement :
```bash
# Copier le fichier d'exemple d'environnement
cp env.example .env

# Modifier .env et ajouter vos clés API
# OPENAI_API_KEY=votre-clé-api-openai
# FINANCIAL_DATASETS_API_KEY=votre-clé-api-financial-datasets
```

## Utilisation

Exécuter Dexter en mode interactif :
```bash
uv run dexter-agent
```

## Exemples de requêtes

Essayez de poser à Dexter des questions comme :
- "Quelle a été la croissance du chiffre d'affaires d'Apple au cours des 4 derniers trimestres ?"
- "Compare les marges opérationnelles de Microsoft et Google pour 2023"
- "Analyse les tendances des flux de trésorerie de Tesla au cours de l'année passée"
- "Quel est le ratio d'endettement d'Amazon basé sur les données financières récentes ?"

Dexter va automatiquement :
1. Décomposer votre question en tâches de recherche
2. Récupérer les données financières nécessaires
3. Effectuer des calculs et des analyses
4. Fournir une réponse complète et riche en données

## Architecture

Dexter utilise une architecture multi-agents avec des composants spécialisés :

- **Agent de planification** : Analyse les requêtes et crée des listes de tâches structurées
- **Agent d'action** : Sélectionne les outils appropriés et exécute les étapes de recherche
- **Agent de validation** : Vérifie l'achèvement des tâches et la suffisance des données
- **Agent de réponse** : Synthétise les résultats en réponses complètes

## Structure du projet

```
dexter/
├── src/
│   ├── dexter/
│   │   ├── agent.py      # Logique principale d'orchestration de l'agent
│   │   ├── model.py      # Interface LLM
│   │   ├── tools.py      # Outils de données financières
│   │   ├── prompts.py    # Prompts système pour chaque composant
│   │   ├── schemas.py    # Modèles Pydantic
│   │   ├── utils/        # Fonctions utilitaires
│   │   └── cli.py        # Point d'entrée CLI
├── pyproject.toml
└── uv.lock
```

## Configuration

Dexter supporte la configuration via l'initialisation de la classe `Agent` :

```python
from dexter.agent import Agent

agent = Agent(
    max_steps=20,              # Limite de sécurité globale
    max_steps_per_task=5       # Limite d'itération par tâche
)
```

## Comment contribuer

1. Forker le dépôt
2. Créer une branche de fonctionnalité
3. Committer vos changements
4. Pousser vers la branche
5. Créer une Pull Request

**Important** : Veuillez garder vos pull requests petites et ciblées. Cela facilitera la révision et la fusion.

## Licence

Ce projet est sous licence MIT.
