# Notes orales de la soutenance

Ce que chacun dit, slide par slide. Le temps total visé est d’environ 13 minutes, avant les questions. Les phrases sont écrites pour être dites telles quelles ; les mots entre crochets sont des gestes ou des actions.

| Membre | Slides | Temps |
| --- | --- | --- |
| Omar BOUCHENTOUF | 1, 2, 3, 6, 7 et la première moitié de la 11 | environ 5 min |
| Mohamed JOURFI | 4, 5 et la seconde moitié de la 11 | environ 3 min |
| Anass | 8 et 12 | environ 2 min 30 |
| Abdou Mohamed Cherif | 9, 10 et 13 | environ 2 min 30 |

## Slide 1 : titre

Omar, 30 secondes.

Bonjour à tous. Nous sommes l’équipe mlpipe : Mohamed Jourfi, Anass Aberkane, Abdou Mohamed Cherif et moi, Omar Bouchentouf.

Notre projet s’appelle « Analyse de sentiments d’avis clients ». Nous avons construit un pipeline de Machine Learning sur Azure qui se déclenche tout seul : on dépose un fichier d’avis, et chaque avis est classé positif ou négatif, puis affiché dans un tableau de bord. Tout tourne sur un compte Azure for Students, avec une limite de 25 dollars.

Le code est public sur GitHub, à l’adresse affichée en bas.

## Slide 2 : vue d’ensemble

Omar, 1 minute 15.

Voici le chemin d’un fichier, de gauche à droite sur la ligne du haut, puis de droite à gauche sur la ligne du bas.

[Montrer la première case.] On dépose un fichier texte dans le dossier input du stockage Azure, avec un avis par ligne. Event Grid détecte le dépôt et réveille une première fonction, le dispatcher. Elle vérifie le fichier : s’il est invalide, elle le met de côté dans un dossier rejected avec la raison du refus. S’il est valide, elle place un message dans une file d’attente.

[Montrer la case orange.] Cette file est la pièce centrale. Elle sépare la détection du traitement : si notre API est lente ou en panne, le message attend et rien n’est perdu. En cas d’erreur, le message est réessayé cinq fois, puis il part dans une file à part, la file « poison ».

Une seconde fonction, le worker, lit la file et appelle notre API de Machine Learning. Le résultat complet est écrit dans le dossier output, un résumé va dans Cosmos DB, et le tableau de bord affiche ces résumés.

Autour de tout ça, on a la supervision avec Application Insights, le déploiement avec GitHub Actions, des identités managées à la place des mots de passe, et un budget de 25 dollars.

## Slide 3 : la démarche

Omar, 30 secondes.

Nous avons construit le projet en huit étapes, dans cet ordre. D’abord le modèle, puis l’API qui le sert, puis le pipeline, puis le tableau de bord. Ensuite le déploiement automatique, les mesures et l’alerte, la démonstration, et enfin les deux bonus.

La barre en bas de chaque slide montre où nous en sommes. Je laisse la parole à Mohamed pour le modèle.

## Slide 4 : le modèle

Mohamed, 1 minute.

Merci Omar. Pour entraîner le modèle, nous avons pris un jeu de données public de l’UCI : 3 000 phrases d’avis venant d’Amazon, de Yelp et d’IMDb, chacune étiquetée positive ou négative.

Nous avons gardé 600 phrases de côté, que le modèle n’a jamais vues, pour le tester. Le modèle transforme chaque phrase en fréquences de mots et de groupes de lettres, puis une régression logistique décide du sentiment.

[Montrer le tableau.] Résultat : 86 % de bonnes réponses, contre 50 % pour un modèle naïf qui répondrait toujours la même chose. L’AUC est de 0,92.

Le modèle pèse 1,1 mégaoctet et classe 500 lignes en 46 millisecondes. Le sujet imposait au maximum 100 mégaoctets et une seconde, donc on est très en dessous.

## Slide 5 : l’API

Mohamed, 1 minute.

Ensuite, nous avons mis le modèle derrière une API web écrite avec FastAPI. Elle reçoit des avis et renvoie leur sentiment. 24 tests automatiques la vérifient, y compris les cas où on lui envoie des données invalides.

L’API est emballée dans un conteneur Docker et hébergée sur Azure Container Apps, qui ajoute ou retire des copies selon le trafic, entre zéro et deux.

[Montrer la capture.] Ici, on voit l’API à zéro copie : « Scaled to 0 ». Quand personne ne l’appelle, elle ne tourne pas et ne coûte rien. Le premier appel la réveille en une quinzaine de secondes. Je rends la parole à Omar pour le pipeline.

## Slide 6 : le pipeline événementiel

Omar, 1 minute.

Le pipeline a deux promesses : aucun fichier perdu, aucun fichier traité deux fois.

[Montrer le tableau, ligne par ligne.] Si l’API est lente ou en panne, le message attend dans la file. Si une erreur passagère arrive, il y a cinq nouvelles tentatives, à dix secondes d’intervalle. Si un message est impossible à traiter, il part dans la file poison au bout de cinq échecs, pour qu’on puisse l’analyser.

Et si Azure envoie deux fois le même événement, ce qui peut arriver, le worker calcule un identifiant à partir du nom du fichier et de sa version. S’il a déjà traité ce fichier, il ne refait rien.

Dernier point : aucune clé n’est écrite dans le code. Les fonctions accèdent au stockage et à la base avec leur propre identité Azure.

## Slide 7 : stockage et tableau de bord

Omar, 45 secondes.

Chaque résultat est enregistré deux fois : le détail complet dans le stockage, et un résumé dans Cosmos DB, qui est gratuit à notre échelle.

[Montrer la capture.] Le tableau de bord est une simple page web. Il lit les vingt derniers résumés et se met à jour toutes les 30 secondes, sans action de notre part. En haut, le nombre de fichiers et d’avis traités ; au milieu, la part d’avis négatifs par fichier et le temps de traitement ; en bas, les dernières inférences. Anass va maintenant présenter le déploiement.

## Slide 8 : intégration et déploiement continus

Anass, 1 minute 15.

Merci. Toute la chaîne est automatisée avec GitHub Actions.

À chaque modification envoyée sur GitHub, un premier workflow vérifie le style du code, lance les tests, construit l’image Docker et la publie sur le registre de GitHub. Il vérifie aussi que l’image reste sous 500 mégaoctets.

Le second workflow déploie, mais pas tout seul : il attend l’accord d’un membre de l’équipe. Ensuite, il se connecte à Azure avec OIDC, donc sans aucun mot de passe stocké dans GitHub. Il met à jour l’API, les fonctions et le tableau de bord, puis vérifie que l’API en ligne répond bien avec la version qu’on vient de déployer.

[Montrer la capture.] Voici un déploiement réussi, avec chaque étape en vert. Je passe la parole à Cherif pour la supervision.

## Slide 9 : mesurer et alerter

Abdou Mohamed Cherif, 1 minute.

Merci Anass. L’API et les fonctions envoient toutes leurs traces à Application Insights. Nous suivons sept mesures : les fichiers traités, le nombre d’avis, le temps de réponse du modèle, la durée totale, les erreurs, les rejets et les prédictions de l’API.

Nous avons aussi écrit trois requêtes d’analyse : les inférences par heure, les fichiers les plus lents et les codes de réponse HTTP.

[Montrer les deux captures.] En haut, les mesures après notre démonstration : 10 erreurs, qui correspondent à deux messages malformés essayés cinq fois chacun, et 6 fichiers rejetés. En bas, l’alerte : dès qu’une erreur apparaît, elle nous envoie un e-mail. Elle s’est déclenchée à 16 h 18 pendant la démonstration.

## Slide 10 : la démonstration

Abdou Mohamed Cherif, 1 minute 15.

Le 24 novembre, à 16 h 16, nous avons joué les trois scénarios demandés par le sujet.

[Capture de gauche.] Premier scénario, un fichier valide de 8 avis. Il est traité à 16 h 17 et 27 secondes, soit 29 secondes après le dépôt, réveil de l’API compris. Résultat : positif, avec 50 % d’avis négatifs.

[Capture du milieu.] Deuxième scénario, un fichier avec la mauvaise extension, un .csv. Il est mis de côté avec la raison du refus : extension non autorisée.

[Capture de droite.] Troisième scénario, un message malformé directement dans la file. Le worker échoue cinq fois, le message arrive dans la file poison à 16 h 17 et 57 secondes, et l’alerte suit à 16 h 18.

Les trois chemins ont donc fonctionné comme prévu. Omar et Mohamed vont présenter les bonus.

## Slide 11 : les deux bonus

Omar puis Mohamed, 1 minute 30.

Omar : Pour le test de charge, nous avons déposé 100 fichiers de 50 avis d’un coup, soit 5 000 avis. Les 100 ont été traités environ 32 secondes après le premier dépôt, sans erreur et sans doublon. Azure a ajouté tout seul 21 copies du dispatcher et 8 du worker. Avec l’outil Locust, 20 utilisateurs simultanés ont envoyé 1 632 requêtes à l’API : aucun échec, et un temps de réponse médian de 6 millisecondes.

Mohamed : Pour le second bonus, nous avons décrit toute l’infrastructure dans un fichier Bicep : 29 ressources Azure. Avant de l’appliquer, nous avons demandé à Azure ce qui changerait : zéro ressource à créer, zéro à supprimer, donc le fichier décrit exactement ce qui tourne. Le redéploiement complet prend 2 minutes en une seule commande, et nous avons retesté le pipeline juste après. Anass va parler des coûts.

## Slide 12 : les coûts

Anass, 1 minute.

Le sujet nous donnait 25 dollars au maximum. Nous estimons le coût du projet à environ 35 centimes pour 15 jours.

[Montrer le tableau.] Presque tout reste dans les offres gratuites d’Azure : les fonctions, l’API, Event Grid, Cosmos DB et les journaux. Les seuls coûts viennent du stockage, environ 10 centimes, et de l’alerte vérifiée toutes les 15 minutes, environ 25 centimes.

Trois choix expliquent ce chiffre : l’API descend à zéro copie au repos, Cosmos DB est en offre gratuite, et l’image Docker est sur GitHub plutôt que dans un registre Azure payant.

[Montrer la capture.] Un budget de 25 dollars envoie un e-mail à 20, 50 et 80 % de la somme. Au premier jour, il affichait 0 dollar dépensé. Nous relèverons le coût réel au 15e jour, et nous supprimerons toutes les ressources dans les 48 heures qui suivent la soutenance.

## Slide 13 : merci

Abdou Mohamed Cherif, 15 secondes.

Pour résumer : le pipeline fonctionne de bout en bout, un avis déposé est affiché en moins d’une minute, et le projet coûte quelques centimes. Merci pour votre attention. Nous sommes prêts à répondre à vos questions.

## Réponses préparées aux questions probables

Ces points ne sont plus sur les slides ; gardez-les en tête pour les questions.

| Question probable | Réponse | Qui répond |
| --- | --- | --- |
| Pourquoi la région germanywestcentral ? | L’abonnement étudiant n’autorise que cinq régions. Celle-ci propose Azure Functions en Flex Consumption, et Cosmos DB, Container Apps et les fonctions y ont été créés du premier coup, sans refus de capacité. | Mohamed |
| Pourquoi ne pas garder l’API toujours active ? | Le réveil coûte une quinzaine de secondes, mais une copie permanente serait facturée en continu. Même en rafale, on reste sous la minute. | Mohamed |
| Comment évitez-vous les secrets ? | GitHub ne stocke que trois identifiants non sensibles ; la connexion à Azure passe par OIDC, et les fonctions utilisent leur identité managée. | Anass |
| Quelle difficulté vous a le plus bloqués ? | Le premier déploiement : GitHub présentait un identifiant OIDC dans un format inattendu (erreur AADSTS700213). Nous avons ajouté une seconde information d’identification fédérée. | Anass |
| Pourquoi des mesures manquaient au début ? | Sur Flex Consumption, une instance peut être mise en pause avant d’envoyer ses mesures. Nous forçons maintenant l’envoi à la fin de chaque exécution. | Abdou Mohamed Cherif |
| Que se passe-t-il si un fichier est déposé deux fois ? | Le nom et la version du fichier donnent le même identifiant, donc le worker ignore le doublon. | Omar |
| Qu’est-ce qui n’est pas encore fait ? | Le relevé du coût réel au 15e jour, la vidéo de 5 minutes et la suppression des ressources après la soutenance. | Omar |
