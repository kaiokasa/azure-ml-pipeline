# Rapport de projet : analyse de sentiments d’avis clients

Pipeline de Machine Learning événementiel sur Azure. ECE Paris, module Systèmes distribués et IA, 2026-2027. Encadrante : Dr. BENNAI Soufia. Équipe mlpipe : Omar BOUCHENTOUF, Mohamed JOURFI, Anas, Abdou Mohamed Cherif. Rapport du 28 novembre 2026.

## Résumé transmis dans le chat

> Le pipeline tourne de bout en bout sur Azure. Un fichier d’avis déposé dans le stockage est classé puis affiché dans le tableau de bord en 29 secondes, réveil de l’API compris, et en environ 1 seconde quand l’API est déjà active. Le socle demandé par le sujet est terminé, les deux bonus aussi (test de charge et Bicep), pour un coût estimé à 0,35 $ sur les 25 $ autorisés. Il reste trois tâches : relever le coût réel au 15e jour, enregistrer la vidéo de 5 minutes et supprimer les ressources dans les 48 h qui suivent la soutenance.

## Présentation du projet

Le sujet demande un pipeline de Machine Learning déclenché par des événements, hébergé sur un compte Azure for Students, sans dépasser 25 $. Nous avons choisi l’analyse de sentiments : un fichier .txt contient un avis client par ligne, et chaque ligne reçoit une prédiction positive ou négative. Le modèle reste léger, la validation d’un fichier est simple et le résultat se lit facilement dans un tableau de bord.

Les objectifs fixés par le sujet :

- traiter automatiquement chaque fichier déposé, sans perdre ni dupliquer de fichier ;
- servir le modèle par une API conteneurisée qui ne coûte rien sans trafic ;
- afficher les résultats dans un tableau de bord ;
- mesurer le pipeline et alerter en cas d’erreur ;
- tester et déployer chaque modification sans stocker de secret ;
- rester sous 25 $ et tout supprimer après la soutenance.

Nous avons retenu trois critères de réussite mesurables : moins d’une minute entre le dépôt et l’affichage, aucune clé ni chaîne de connexion dans le dépôt public, et une dépense inférieure à 25 $.

| Élément | Valeur |
| --- | --- |
| Abonnement | Azure for Students de Mohamed JOURFI (crédit de 100 $), enveloppe projet de 25 $ |
| Région | germanywestcentral |
| Groupe de ressources | rg-projet-mlpipe |
| Dépôt | github.com/kaiokasa/azure-ml-pipeline (public) |

### Répartition du travail

Le projet a demandé 6,5 heures de travail au total, réparties entre les quatre membres. Le détail séance par séance est dans docs/time-log.md.

| Membre | Responsabilités | Temps (h) |
| --- | --- | --- |
| Omar BOUCHENTOUF | Cadrage du sujet, Functions (dispatcher, worker, recent), tableau de bord, Event Grid et tests de bout en bout, bonus test de charge, vérification finale | 1,75 |
| Mohamed JOURFI | Modèle, API FastAPI et ses tests, Dockerfile, abonnement et choix de la région, bonus Bicep | 1,5 |
| Anas | Dépôt GitHub, CI/CD et connexion OIDC, scripts de création de la plateforme, premier déploiement, rapport | 1,75 |
| Abdou Mohamed Cherif | Alerte et requêtes KQL, démonstration et captures, présentation | 1,5 |

## Déroulement

Les heures ci-dessous sont celles des commits du dépôt (heure de Paris).

| Date | Heure | Étape |
| --- | --- | --- |
| 24/11 | 09:52 | Premier commit : modèle, API, Functions, tableau de bord, scripts d’infrastructure, workflows CI/CD |
| 24/11 | 10:04 | Région germanywestcentral retenue, chemins Git Bash corrigés |
| 24/11 | 10:19 | Déploiement OIDC réparé (sujet à identifiants immuables, suffixe de révision retiré) |
| 24/11 | 11:14 | Adresse de l’API corrigée dans le tableau de bord, requêtes KQL ajustées |
| 24/11 | 11:44 | Export des métriques forcé à chaque exécution, premières preuves KQL |
| 24/11 | 12:08 | Captures du portail : requêtes, alerte, API à 0 réplica, budget |
| 24/11 | 16:16 | Démonstration des trois scénarios |
| 24/11 | 16:39 | Bonus test de charge (rafale de 100 fichiers et Locust) |
| 24/11 | 16:54 | Bonus Bicep : what-if puis redéploiement réel |
| 25/11 | 16:08 | Schéma d’architecture ajouté au dépôt |
| 25/11 | 16:23 | Déploiement : repli sur la dernière image construite |
| 28/11 | 13:40 | Présentation en HTML et en PowerPoint |

### Étape 1 : le modèle

Le modèle 1.0.0 classe correctement 86 % des phrases de test, contre 50 % pour un modèle naïf qui répond toujours la classe majoritaire. Nous l’avons entraîné sur Sentiment Labelled Sentences (UCI ML Repository n° 331, licence CC BY 4.0) : 3 000 phrases d’avis Amazon, Yelp et IMDb, étiquetées positives ou négatives. Il combine deux TF-IDF, l’un sur les mots (1 à 2 mots), l’autre sur les caractères (2 à 5 caractères), suivis d’une régression logistique scikit-learn 1.6.1. Le jeu de test garde 20 % des phrases (600), tirées de façon stratifiée avec la graine 42.

| Métrique (600 phrases) | Modèle 1.0.0 | Modèle naïf |
| --- | --- | --- |
| Accuracy | 0,860 | 0,500 |
| F1 (classe positive) | 0,862 | 0,000 |
| ROC AUC | 0,924 | 0,500 |

Le fichier model-1.0.0.joblib pèse 1,1 Mo et prédit 500 lignes en 46 ms sur CPU. Le sujet fixait 100 Mo et 1 seconde.

### Étape 2 : l’API

L’API FastAPI expose quatre routes : GET /health, GET /version, POST /predict et GET /metrics. 24 tests pytest couvrent les réponses valides, les entrées refusées (code 422) et les corps absents. L’image Docker multi-étapes fait 380 Mo, tourne avec un utilisateur non root et déclare un HEALTHCHECK. Azure Container Apps la fait passer de 0 à 2 copies selon le trafic. Sans appel, elle reste à 0 copie et n’est pas facturée ; le premier appel la réveille en une quinzaine de secondes.

![Figure 1. L’API à 0 réplica dans le portail Azure (« Scaled to 0 »).](docs/presentation/img/api-zero.jpg)

### Étape 3 : le pipeline événementiel

Huit services s’enchaînent. Un dépôt dans input/ déclenche Event Grid, qui réveille la fonction dispatcher. Celle-ci vérifie le fichier : un fichier invalide est copié dans rejected/ avec la raison du refus, un fichier valide devient un message dans la file inference-requests. La fonction worker lit la file, appelle l’API, écrit le résultat complet dans output/ et un résumé dans Cosmos DB. La file sépare la détection du traitement : si l’API est lente ou en panne, le message attend et rien n’est perdu.

![Figure 2. Architecture du pipeline : aller par la ligne du haut, retour par la ligne du bas.](docs/architecture.png)

| Mécanisme | Mise en œuvre |
| --- | --- |
| Validation | Extension .txt, taille d’au plus 1 Mo, encodage UTF-8, 1 à 500 lignes non vides d’au plus 5 000 caractères |
| Reprises | Un message en échec redevient visible après 10 s, jusqu’à 5 tentatives |
| File poison | Après 5 échecs, le message part dans inference-requests-poison |
| Idempotence | Chaque résultat porte l’identifiant sha256(nom du fichier + ETag) ; un résultat déjà présent est ignoré |
| Accès | Les fonctions lisent et écrivent le stockage et Cosmos DB avec leur identité managée, sans clé |

Les trois fonctions sont regroupées dans une seule Function App en Flex Consumption (Python 3.12).

### Étape 4 : stockage et tableau de bord

Chaque résultat est enregistré deux fois : le JSON complet dans output/, et un résumé (prédiction, durée, version du modèle) dans Cosmos DB en offre gratuite. Une page web statique hébergée dans le stockage lit les vingt derniers résumés par la fonction recent et les affiche dans un tableau et deux graphiques, rafraîchis toutes les 30 secondes.

![Figure 3. Le tableau de bord en ligne après la démonstration.](docs/presentation/img/dashboard.jpg)

### Étape 5 : intégration et déploiement continus

Chaque commit sur main passe par deux workflows GitHub Actions. ci.yml vérifie le style avec ruff, lance les 24 tests, construit l’image, la publie sur GitHub Container Registry (étiquettes 1.0.0 et SHA du commit) et contrôle qu’elle reste sous 500 Mo. deploy.yml attend ensuite l’accord d’un membre de l’équipe dans l’environnement production, se connecte à Azure par OIDC, met à jour l’API, les fonctions et le tableau de bord, puis vérifie que GET /version renvoie le SHA déployé.

GitHub ne stocke que trois identifiants non sensibles : client, tenant et abonnement. L’identité de déploiement a le rôle Contributor sur le seul groupe de ressources, plus le droit d’écrire dans le site statique.

![Figure 4. Un déploiement réussi : connexion OIDC, API, fonctions, tableau de bord, test final.](docs/presentation/img/deploy.jpg)

### Étape 6 : mesures et alerte

L’API et les fonctions envoient leurs traces à Application Insights par OpenTelemetry. Sept métriques suivent le pipeline : inférences, avis traités, latence du modèle, durée de bout en bout, erreurs, rejets et prédictions de l’API. Une règle évalue pipeline.errors toutes les 15 minutes et envoie un e-mail dès qu’une erreur apparaît. Le journal Log Analytics est plafonné à 0,2 Go par jour.

| Requête KQL | Résultat du 24/11/2026 |
| --- | --- |
| Inférences par heure | 1 fichier (8 avis) à 09:00 UTC, 6 fichiers (128 avis) à 10:00 UTC |
| 5 fichiers les plus lents | 1 339,8 à 1 385,3 ms de traitement, dont 161 à 216 ms d’appel au modèle |
| Codes HTTP | API : 280 réponses 200 ; fonctions : 68 réponses 200 et 21 exécutions déclenchées par la file ou Event Grid |

![Figure 5. Métriques après la démonstration : 10 erreurs KeyError (deux messages malformés, 5 tentatives chacun) et 6 rejets.](docs/presentation/img/metriques.jpg)

![Figure 6. L’alerte alert-pipeline-errors déclenchée à 16:18.](docs/presentation/img/alerte.jpg)

### Étape 7 : la démonstration

Le 24 novembre à 16:16:58, nous avons joué les trois scénarios du sujet, et chacun a donné le résultat attendu.

| Scénario | Action | Résultat |
| --- | --- | --- |
| Fichier valide | demo-avis-valides.txt (8 avis) dans input/ | Traité à 16:17:27 : positif, confiance 91,1 %, 50 % d’avis négatifs |
| Fichier invalide | demo-mauvaise-extension.csv et demo-fichier-vide.txt | Copiés dans rejected/ avec leur motif |
| Message malformé | JSON invalide dans inference-requests | Dans la file poison à 16:17:57, après 5 tentatives ; alerte à 16:18 |

Les 29 secondes du fichier valide comprennent le réveil de l’API.

![Figure 7. Le résultat complet du fichier valide.](docs/presentation/img/output-json.jpg)

![Figure 8. Le motif de rejet du fichier .csv.](docs/presentation/img/rejet.jpg)

![Figure 9. Le message malformé dans la file poison.](docs/presentation/img/poison.jpg)

### Étape 8 : les deux bonus

Pour le test de charge, nous avons déposé 100 fichiers de 50 avis en rafale. Les 100 ont été traités environ 32 secondes après le premier dépôt, sans erreur, doublon ni rejet. Azure a ajouté seul 21 instances du dispatcher et 8 du worker. La durée par fichier était de 7,6 s en médiane et 17,8 s au 95e centile, à cause du réveil de l’API. Sous Locust (20 utilisateurs pendant 60 s), l’API a répondu à 1 632 requêtes sans échec, en 6 ms en médiane et 38 ms au 95e centile côté serveur, avec 2 copies actives.

Garder une copie de l’API toujours active supprimerait l’attente du réveil, mais l’API serait facturée en permanence. Nous gardons 0 copie au repos, puisque la rafale reste sous la minute.

![Figure 10. Mise à l’échelle pendant le test de charge.](docs/presentation/img/charge.jpg)

Pour l’Infrastructure as Code, nous avons décrit les 29 ressources du projet dans un fichier Bicep. Le what-if sur l’environnement existant annonçait 0 création et 0 suppression. Le redéploiement réel a pris 2 minutes et a retiré les dernières chaînes de connexion de la Function App. Un fichier déposé à 15:53:18 UTC juste après a été traité à 15:53:45.

## Entrées et sorties

En entrée, nous avons utilisé le sujet du projet (PROJET_FR.pdf), le jeu de données UCI, l’abonnement Azure for Students et le dépôt GitHub. Les dépendances Python sont figées dans model/requirements.txt et api/requirements.txt.

| Sortie | Contenu |
| --- | --- |
| model/ | Script d’entraînement, model-1.0.0.joblib, metrics.json |
| api/ | Application FastAPI, tests, Dockerfile |
| functions/ | dispatcher, worker, recent, validation des fichiers, tests |
| web/ | Tableau de bord statique |
| infra/ | Scripts de création, des rôles, d’Event Grid, de démonstration et de suppression ; fichiers Bicep |
| .github/workflows/ | ci.yml et deploy.yml |
| loadtest/ | Rafale, scénario Locust, requête d’analyse |
| docs/ | Requêtes KQL, rapport de coûts, journal de temps, script de démonstration, captures, présentation |
| GHCR | Image ghcr.io/kaiokasa/azure-ml-pipeline/api, étiquetée 1.0.0 et par SHA |
| Azure | rg-projet-mlpipe : stockage, files, Cosmos DB, Container Apps, Function App, Event Grid, Application Insights, alerte, budget |

## Gestion des erreurs

Sept incidents ont bloqué un déploiement ou faussé une mesure. Chacun a été corrigé dans le code ou les scripts.

| Message ou symptôme | Cause | Correction |
| --- | --- | --- |
| AADSTS50076, puis « No subscriptions found » | MFA obligatoire sur le tenant de l’abonnement | Connexion avec az login --tenant dans le navigateur |
| Chemins comme /fileName transformés en chemins Windows | Git Bash réécrit les arguments qui commencent par / | MSYS_NO_PATHCONV=1 et une fonction de conversion dans infra/config.sh |
| AADSTS700213 au déploiement | GitHub présente un sujet OIDC avec des identifiants immuables | Seconde information d’identification fédérée, créée aussi par le script et par Bicep |
| ExpressRevisionSuffixNotSupported | L’environnement Container Apps est de type express | Suffixe retiré ; la version est vérifiée par GET /version |
| Tableau de bord publié avec apiBase « https:// » | Le nom d’hôte Flex est dans properties.defaultHostName | Requête corrigée et contrôle ajouté au déploiement |
| Métriques absentes pour certains fichiers | Instance Flex gelée avant l’export périodique de 60 s | Export forcé à la fin de chaque exécution |
| Déploiement n° 6 en échec : image introuvable | Le commit portait [skip ci], donc aucune image n’avait été construite | Le déploiement reprend la dernière image construite sur main |

Les cas limites du sujet sont tous traités : fichier vide, mauvaise extension, fichier trop gros, message malformé et événement reçu deux fois. Les trois premiers finissent dans rejected/, le quatrième dans la file poison, et le cinquième est ignoré grâce à l’identifiant.

## Statut final

Le socle est complet et a été prouvé sur l’environnement réel, avec les deux bonus.

| Critère du barème | Points | Preuve |
| --- | --- | --- |
| Modèle et API conteneurisée | 4 | Métriques et version, 4 routes, 24 tests, image multi-étapes, 0 réplica au repos |
| Pipeline événementiel | 4 | Event Grid filtré, rejet, file avec reprises et file poison, worker idempotent |
| Persistance et tableau de bord | 2 | Cosmos DB en offre gratuite, rafraîchissement toutes les 30 s |
| Observabilité | 3 | OpenTelemetry, 7 métriques, 3 requêtes KQL, alerte déclenchée |
| CI/CD et sécurité | 3 | CI au vert, déploiement OIDC avec approbation, aucun secret, moindre privilège |
| Coûts et conformité | 2 | Région justifiée, budget avec alertes, estimation, suppression prévue |
| Bonus | jusqu’à 3 | Test de charge et Bicep |

### Coûts

Le budget de 25 $ envoie un e-mail à 20, 50 et 80 % de la somme. Il affichait 0,00 $ au premier jour.

| Service | Hypothèse sur 15 jours | Estimation |
| --- | --- | --- |
| Functions, Container Apps, Event Grid | Dans l’offre gratuite, API à 0 copie au repos | 0,00 $ |
| Cosmos DB | Offre gratuite, 400 RU/s | 0,00 $ |
| Application Insights et Log Analytics | Moins de 0,5 Go | 0,00 $ |
| Stockage | Moins de 50 Mo | 0,10 $ |
| Alerte | 1 règle évaluée toutes les 15 min | 0,25 $ |
| GitHub Actions et GHCR | Dépôt public | 0,00 $ |
| Total estimé | | 0,35 $ |

![Figure 11. Le budget de 25 $ au premier jour.](docs/presentation/img/budget.jpg)

### Limites

L’API met environ 15 secondes à se réveiller après une période sans trafic ; c’est le prix de ne rien payer au repos. Le coût réel n’est pas encore connu, car Azure affiche les coûts avec 8 à 24 heures de retard. Le nom de famille d’Anas manque encore dans ce rapport.

### Suivi

- [ ] Relever le coût réel au 15e jour dans Cost Management (filtre projet=dscc) et compléter docs/cost-report.md
- [ ] Enregistrer la vidéo de démonstration de 5 minutes en suivant docs/demo-script.md
- [ ] Lancer infra/99-cleanup.sh dans les 48 h suivant la soutenance et garder les captures de la suppression

### Ressources

Le code est sur github.com/kaiokasa/azure-ml-pipeline. Le README décrit l’installation, docs/kql-queries.kql contient les requêtes, docs/loadtest/ les données du test de charge et docs/bicep/ la sortie du what-if et du redéploiement. Le dernier commit de code est f8fa6bb (déploiement de secours), suivi des commits de documentation jusqu’à 3c9f501.
