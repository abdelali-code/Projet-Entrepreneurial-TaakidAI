# Projet Entrepreneurial – TaakidAI · Séance 3

**Livrables :** 1. Story mapping · 2. Macro estimation en story points · 3. Product backlog priorisé · 4. Objectifs et résultats clés (OKR)

Personas de référence (voir Séance 2) : **Yassine**, e-commerçant COD (client principal) et **Salma**, responsable confirmation (utilisatrice).

---

## Livrable 1 : Story mapping

Le produit est découpé en 4 initiatives, 8 epics et 22 user stories. Les epics suivent le parcours du marchand, de la connexion de sa boutique au pilotage de son activité ; les stories sont réparties en trois releases selon leur priorité MoSCoW.

### Initiatives et epics

| Initiative (objectif business) | Epics rattachées |
| --- | --- |
| I1. Réduire les refus COD par une confirmation rapide | E2 Confirmation par appel IA · E3 Relances automatiques |
| I2. Fiabiliser les opérations du marchand | E1 Compte et connexion boutique · E5 Stock et alertes · E6 Envoi au livreur |
| I3. Ne perdre aucun prospect | E7 Chatbot WhatsApp / Instagram |
| I4. Superviser et piloter l'activité | E4 Supervision humaine · E8 Tableau de bord |

### Story map

Chaque ligne est une étape du parcours (epic) ; chaque colonne est une release. La release 1 contient uniquement les Must have et forme le MVP.

| Étape du parcours (epic) | Release 1 – MVP (Must) | Release 2 (Should) | Release 3 (Could) |
| --- | --- | --- | --- |
| E1. Connecter sa boutique | US1.1 Créer un compte · US1.2 Connecter YouCan · US1.4 Importer le catalogue | US1.3 Connecter Shopify / Google Sheets | — |
| E2. Confirmer la commande | US2.1 Appel IA en darija < 5 min · US2.2 Vérifier produit, prix, adresse · US2.3 Statut mis à jour | US2.4 Enregistrement et transcription | US2.5 Personnaliser script et voix |
| E3. Relancer les injoignables | US3.1 3 rappels automatiques | US3.2 Relance WhatsApp | — |
| E4. Superviser | — | US4.1 Cas difficiles transférés à un humain · US4.2 Liste des commandes à traiter | — |
| E5. Gérer le stock | US5.1 Stock décrémenté à la confirmation | US5.2 Alerte stock bas | US5.3 Produit épuisé : proposer une alternative |
| E6. Expédier | — | US6.1 Envoi automatique au livreur | — |
| E7. Répondre aux prospects | — | US7.1 Réponses automatiques WhatsApp | US7.2 Commande dans la conversation · US7.3 Messages Instagram |
| E8. Piloter | — | US8.1 Taux de confirmation, livraison, refus | US8.2 Coût par commande encaissée par campagne |

Le MVP couvre donc le cœur de la promesse : une commande arrive, l'IA appelle le client, le statut et le stock se mettent à jour.

---

## Livrable 2 : Macro estimation en story points

Le produit complet représente 142 story points, dont 50 pour le MVP. Chaque user story a été comparée à deux stories de référence et placée sur l'échelle de Fibonacci (1, 2, 3, 5, 8, 13, 21), en tenant compte de la complexité, du volume de travail et des risques.

### User stories de référence

| Référence | User story | Points | Pourquoi |
| --- | --- | --- | --- |
| Facile | US2.3 – En tant que marchand, je veux que le statut de la commande se mette à jour automatiquement (confirmée, annulée, injoignable) après l'appel, afin de savoir quoi expédier. | 3 | Fonction standard, une seule table à modifier, peu de risques |
| Complexe | US2.1 – En tant que marchand, je veux que chaque nouvelle commande déclenche un appel IA en darija en moins de 5 minutes, afin de confirmer le client tant qu'il est motivé. | 13 | Plusieurs systèmes (boutique, téléphonie, IA vocale), dépendance à un fournisseur externe, qualité du darija incertaine |

### Échelle utilisée

| Points | Niveau | Exemple TaakidAI |
| --- | --- | --- |
| 3 | Simple : fonction standard, faible dépendance | US1.1 Créer un compte |
| 5 | Modéré : quelques dépendances ou risques | US5.1 Décrémenter le stock |
| 8 | Moyen : plusieurs étapes ou une intégration externe | US1.2 Connecter YouCan |
| 13 | Complexe : plusieurs systèmes, inconnues techniques | US7.1 Chatbot WhatsApp |
| 21 | Très complexe : à découper avant d'entrer en sprint | Aucune story à ce niveau |

### Charge par epic

| Epic | Description | Priorité principale | Dans le MVP | Charge totale (points) | Dont MVP (points) |
| --- | --- | --- | --- | --- | --- |
| E1. Compte et connexion boutique | Inscription, connexion YouCan / Shopify / Sheets, import catalogue | Must | Partiel | 21 | 16 |
| E2. Confirmation par appel IA | Appel en darija, vérification de la commande, statut, enregistrements | Must | Partiel | 34 | 24 |
| E3. Relances automatiques | Rappels des injoignables, relance WhatsApp | Must | Partiel | 10 | 5 |
| E4. Supervision humaine | Transfert des cas difficiles, liste de travail des confirmatrices | Should | Non | 11 | 0 |
| E5. Stock et alertes | Décrément du stock, alerte de seuil, produit de remplacement | Must | Partiel | 16 | 5 |
| E6. Envoi au livreur | Transmission automatique des commandes confirmées | Should | Non | 8 | 0 |
| E7. Chatbot WhatsApp / Instagram | Réponses aux prospects, prise de commande | Should | Non | 29 | 0 |
| E8. Tableau de bord | Indicateurs de confirmation, livraison, refus, rentabilité pub | Should | Non | 13 | 0 |
| **Total** | | | | **142** | **50** |

### Charge par release

| Release | Contenu | Points | Durée estimée |
| --- | --- | --- | --- |
| Release 1 – MVP | Must have | 50 | 2 sprints |
| Release 2 | Should have | 55 | 3 sprints |
| Release 3 | Could have | 37 | 2 sprints |

Hypothèse de vélocité : 25 points par sprint de 2 semaines pour une équipe de 3 développeurs, soit environ 14 semaines pour le produit complet. La vélocité réelle sera mesurée après le premier sprint.

---

## Livrable 3 : Product backlog priorisé

Les 22 user stories sont classées par rang : d'abord les Must have dans l'ordre où elles doivent être construites, puis les Should et les Could par valeur décroissante pour les personas Yassine (marchand) et Salma (confirmatrice).

| Rang | ID | User story | Epic | MoSCoW | Points | Release |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | US1.1 | En tant que marchand, je veux créer un compte et me connecter, afin d'accéder à mon espace TaakidAI. | E1 | Must | 3 | MVP |
| 2 | US1.2 | En tant que marchand, je veux connecter ma boutique YouCan, afin que mes nouvelles commandes soient importées automatiquement. | E1 | Must | 8 | MVP |
| 3 | US1.4 | En tant que marchand, je veux importer mon catalogue (produits, prix, variantes, stock), afin que l'IA connaisse ce que je vends. | E1 | Must | 5 | MVP |
| 4 | US2.1 | En tant que marchand, je veux que chaque nouvelle commande déclenche un appel IA en darija en moins de 5 minutes, afin de confirmer le client tant qu'il est motivé. | E2 | Must | 13 | MVP |
| 5 | US2.2 | En tant que client acheteur, je veux que l'IA me rappelle le produit, le prix et mon adresse, afin de confirmer ou corriger ma commande. | E2 | Must | 8 | MVP |
| 6 | US2.3 | En tant que marchand, je veux que le statut de la commande se mette à jour automatiquement après l'appel, afin de savoir quoi expédier. | E2 | Must | 3 | MVP |
| 7 | US3.1 | En tant que marchand, je veux que les clients injoignables soient rappelés 3 fois à des heures différentes, afin de ne pas perdre ces commandes. | E3 | Must | 5 | MVP |
| 8 | US5.1 | En tant que marchand, je veux que le stock soit décrémenté à chaque commande confirmée, afin de ne jamais vendre un produit épuisé. | E5 | Must | 5 | MVP |
| 9 | US4.1 | En tant que confirmatrice, je veux recevoir les cas difficiles avec le résumé de l'appel, afin de les traiter sans tout réécouter. | E4 | Should | 8 | R2 |
| 10 | US3.2 | En tant que client acheteur, je veux recevoir un message WhatsApp si je n'ai pas pu répondre, afin de confirmer quand je suis disponible. | E3 | Should | 5 | R2 |
| 11 | US6.1 | En tant que marchand, je veux que les commandes confirmées soient envoyées automatiquement à ma société de livraison, afin d'éviter la double saisie. | E6 | Should | 8 | R2 |
| 12 | US7.1 | En tant que prospect, je veux recevoir une réponse immédiate sur WhatsApp à mes questions (prix, tailles, délai), afin de décider d'acheter sans attendre. | E7 | Should | 13 | R2 |
| 13 | US5.2 | En tant que marchand, je veux recevoir une alerte WhatsApp quand un produit passe sous un seuil, afin de me réapprovisionner à temps. | E5 | Should | 3 | R2 |
| 14 | US8.1 | En tant que marchand, je veux voir mes taux de confirmation, de livraison et de refus par jour, afin de suivre la santé de mon activité. | E8 | Should | 5 | R2 |
| 15 | US2.4 | En tant que marchand, je veux écouter l'enregistrement et lire la transcription de chaque appel, afin de contrôler la qualité de l'IA. | E2 | Should | 5 | R2 |
| 16 | US1.3 | En tant que marchand, je veux connecter une boutique Shopify ou un Google Sheet, afin d'utiliser TaakidAI quelle que soit ma plateforme. | E1 | Should | 5 | R2 |
| 17 | US4.2 | En tant que confirmatrice, je veux une liste des commandes à traiter filtrée par statut, afin d'organiser ma journée. | E4 | Should | 3 | R2 |
| 18 | US5.3 | En tant que marchand, je veux que l'IA propose un produit de remplacement quand l'article est épuisé, afin de sauver la vente. | E5 | Could | 8 | R3 |
| 19 | US7.2 | En tant que prospect, je veux passer commande directement dans la conversation WhatsApp, afin de ne pas remplir de formulaire. | E7 | Could | 8 | R3 |
| 20 | US8.2 | En tant que marchand, je veux voir le coût par commande encaissée pour chaque campagne pub, afin de savoir quelle pub est vraiment rentable. | E8 | Could | 8 | R3 |
| 21 | US2.5 | En tant que marchand, je veux personnaliser le script et la voix de l'IA, afin qu'elle parle comme ma marque. | E2 | Could | 5 | R3 |
| 22 | US7.3 | En tant que prospect, je veux recevoir les mêmes réponses automatiques sur Instagram, afin d'être aidé sur le réseau que j'utilise. | E7 | Could | 8 | R3 |

### Won't have (hors périmètre de cette version)

- Paiement en ligne à la commande : le marché reste majoritairement en COD.
- Application mobile native : une interface web responsive suffit pour le MVP.
- Langues autres que le darija et le français (tamazight, anglais).
- Score prédictif de risque client par IA : nécessite d'abord des données d'historique.

### Exemple de découpage en tâches (US2.1)

1. Recevoir la commande via le webhook YouCan.
2. Choisir et intégrer le fournisseur de voix IA darija.
3. Rédiger le script de confirmation et les réponses aux objections courantes.
4. Programmer l'appel dans les 5 minutes et gérer les erreurs (numéro invalide, ligne occupée).
5. Enregistrer le résultat de l'appel et tester sur 50 commandes réelles.

---

## Livrable 4 : Objectifs et résultats clés (OKR)

Les OKR relient le backlog à l'impact attendu : chaque initiative du story mapping sert au moins un objectif, et chaque objectif est mesuré par des résultats clés chiffrés. Période : T1 2027 (janvier à mars 2027). Le tableau de suivi complet est dans le fichier Excel *Séance 3 - OKR - TaakidAI.xlsx*.

### Objectif 1 : Permettre aux e-commerçants COD de confirmer leurs commandes sans équipe dédiée

| Code | Résultat clé | Type de métrique | Valeur initiale | Valeur cible | Valeur actuelle | Porteur | Confiance /5 | Jalon | Avancement | Commentaire / action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 11 | Part des commandes appelées par l'IA en moins de 5 minutes | % | 10 % | 90 % | 65 % | Équipe produit | 4 | 28/02/2027 | 69 % | Optimiser la file d'appels aux heures de pointe |
| 12 | Taux de confirmation des commandes reçues | % | 55 % | 70 % | 62 % | Département Opérations | 3 | 31/03/2027 | 47 % | Améliorer le script sur les objections prix |
| 13 | Appels traités par l'IA sans transfert à un humain | % | 0 % | 80 % | 68 % | Équipe produit | 3 | 31/03/2027 | 85 % | Enrichir le vocabulaire darija (villes, quartiers) |
| 14 | Délai moyen entre commande et expédition | Chiffre (heures) | 24 | 6 | 12 | Département Opérations | 4 | 15/03/2027 | 67 % | Activer l'envoi automatique au livreur (US6.1) |

Avancement moyen de l'objectif 1 : **67 %**

### Objectif 2 : Réduire les pertes liées aux refus à la livraison chez les marchands pilotes

| Code | Résultat clé | Type de métrique | Valeur initiale | Valeur cible | Valeur actuelle | Porteur | Confiance /5 | Jalon | Avancement | Commentaire / action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 21 | Taux de refus à la livraison | % | 35 % | 20 % | 28 % | Département Opérations | 3 | 31/03/2027 | 47 % | Signaler les adresses incomplètes pendant l'appel |
| 22 | Commandes injoignables récupérées grâce aux relances | % | 0 % | 40 % | 25 % | Département Service client | 3 | 28/02/2027 | 63 % | Ajouter la relance WhatsApp (US3.2) |
| 23 | Coût par commande encaissée | Chiffre (DH) | 45 | 30 | 38 | Département Finance | 2 | 31/03/2027 | 47 % | Suivre les frais de retour par marchand |

Avancement moyen de l'objectif 2 : **52 %**

### Objectif 3 : Valider l'intérêt du marché auprès de marchands pilotes

| Code | Résultat clé | Type de métrique | Valeur initiale | Valeur cible | Valeur actuelle | Porteur | Confiance /5 | Jalon | Avancement | Commentaire / action |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 31 | Marchands pilotes actifs sur la plateforme | Chiffre (marchands) | 0 | 10 | 4 | Département Marketing | 4 | 15/02/2027 | 40 % | Prospecter dans les groupes d'e-commerçants YouCan |
| 32 | Marchands pilotes passés à l'abonnement payant | % | 0 % | 50 % | 25 % | Département Finance | 3 | 31/03/2027 | 50 % | Proposer une offre de lancement à -30 % |
| 33 | Score de recommandation des marchands (NPS) | Chiffre (points) | 0 | 40 | 30 | Département Service client | 3 | 31/03/2027 | 75 % | Appeler chaque pilote après 2 semaines d'usage |

Avancement moyen de l'objectif 3 : **55 %**

### Suivi des initiatives

| Initiative | Epics du backlog | OKR lié | Porteur | Statut | Jalon | Avancement |
| --- | --- | --- | --- | --- | --- | --- |
| I1. Réduire les refus COD par une confirmation rapide | E2 Confirmation par appel IA · E3 Relances | Objectifs 1 et 2 | Équipe produit | En cours | 28/02/2027 | 60 % |
| I2. Fiabiliser les opérations du marchand | E1 Connexion boutique · E5 Stock · E6 Livreur | Objectif 1 (KR 14) | Département Opérations | En cours | 15/03/2027 | 40 % |
| I3. Ne perdre aucun prospect | E7 Chatbot WhatsApp / Instagram | Objectif 3 | Département Marketing | À démarrer | 31/03/2027 | 0 % |
| I4. Superviser et piloter l'activité | E4 Supervision humaine · E8 Tableau de bord | Objectifs 2 et 3 | Département Service client | À démarrer | 31/03/2027 | 0 % |

### Notes

- Avancement = (valeur actuelle − valeur initiale) / (valeur cible − valeur initiale), borné entre 0 et 100 %. La formule fonctionne aussi pour un indicateur à faire baisser (délai, taux de refus, coût).
- Niveau de confiance /5 : 1 = très peu probable, 5 = quasi certain d'atteindre la cible au jalon.
- Les valeurs actuelles sont un point de suivi simulé à fin janvier 2027 pour illustrer le tableau, car le projet n'est pas encore lancé.
- Valeur initiale du taux de refus : 30 à 40 % dans le e-commerce non alimentaire au Maroc ([Le360](https://fr.le360.ma/economie/e-commerce-marocain-pourquoi-le-paiement-a-la-livraison-resiste_GI6D4MDOZVBLZNGSR7A5Q67B3M/), oct. 2026). Les autres valeurs initiales sont des estimations.
