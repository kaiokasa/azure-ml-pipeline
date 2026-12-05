# Journal de temps

Une ligne par séance de travail (budget : 12 h par étudiant sur 15 jours). Équipe de quatre : Omar BOUCHENTOUF, Mohamed JOURFI, Anass ABERKANE et Abdou Mohamed Cherif. L’abonnement d’intégration Azure for Students est celui de Mohamed JOURFI.

| Date | Membre | Tâche | Durée (h) | Blocage / remarque |
|---|---|---|---|---|
| 2026-11-24 | Omar BOUCHENTOUF | Lecture du sujet, choix du cas d’usage (avis clients), structure du dépôt | 0,25 | – |
| 2026-11-24 | Mohamed JOURFI | Modèle (TF-IDF + régression logistique, 0,86 d’accuracy), API FastAPI + tests, Dockerfile | 0,5 | Démon Docker arrêté : démarrage de Docker Desktop |
| 2026-11-24 | Omar BOUCHENTOUF | Functions (dispatcher, worker, recent), tableau de bord, scripts `infra/`, workflows CI/CD, README | 0,5 | – |
| 2026-11-24 | Anass ABERKANE | Dépôt GitHub public, environnement `production`, CI verte, image GHCR rendue publique | 0,25 | Paquet GHCR privé par défaut : visibilité changée à la main |
| 2026-11-24 | Mohamed JOURFI | Connexion Azure CLI à son abonnement, choix de la région (`germanywestcentral`) | 0,25 | MFA obligatoire (`AADSTS50076`) : `az login --tenant` |
| 2026-11-24 | Anass ABERKANE | `01-setup.sh` (Cosmos, stockage, supervision, Container Apps, Functions, alerte, budget), `02-roles.sh` | 0,5 | Git Bash réécrit les chemins `/…` : `MSYS_NO_PATHCONV` |
| 2026-11-24 | Anass ABERKANE | Premier déploiement GitHub Actions | 0,5 | `AADSTS700213` (sujet OIDC avec identifiants), `ExpressRevisionSuffixNotSupported` |
| 2026-11-24 | Omar BOUCHENTOUF | Event Grid, tests de bout en bout (valide, invalide, poison) | 0,25 | Nom d’hôte Function App vide (`properties.defaultHostName`) |
| 2026-11-24 | Abdou Mohamed Cherif | Alerte, requêtes KQL, métriques personnalisées | 0,5 | Métriques perdues sur Flex : export forcé à chaque exécution |
| 2026-11-24 | Abdou Mohamed Cherif | Démonstration (dépôt valide, invalide, message empoisonné), captures du portail Azure | 0,5 | Onglet bloqué par « Quitter la page ? » sur une requête non enregistrée |
| 2026-11-24 | Omar BOUCHENTOUF | Bonus test de charge : rafale de 100 fichiers, Locust, analyse KQL | 0,5 | Processeur du poste saturé pendant Locust : mesures côté serveur retenues |
| 2026-11-24 | Mohamed JOURFI | Bonus Infrastructure as Code : Bicep, what-if, redéploiement réel, vérification | 0,75 | Attributions de rôles existantes sous d’autres noms : paramètre `ASSIGN_ROLES` |
| 2026-11-24 | Abdou Mohamed Cherif | Présentation de soutenance (diapositives) | 0,5 | – |
| 2026-11-24 | Anass ABERKANE | Rapport écrit avec captures | 0,5 | – |
| 2026-11-25 | Omar BOUCHENTOUF | Vérification finale par rapport au sujet, schéma d’architecture dans `docs/` | 0,25 | – |

## Total par membre

| Membre | Total (h) |
|---|---|
| Omar BOUCHENTOUF | 1,75 |
| Mohamed JOURFI | 1,5 |
| Anass ABERKANE | 1,75 |
| Abdou Mohamed Cherif | 1,5 |
