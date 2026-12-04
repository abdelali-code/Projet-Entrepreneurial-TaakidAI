# Projet Entrepreneurial – TaakidAI · Séance 2

**Livrables :** 1. Fiches persona · 2. Value Proposition Canvas · 3. Value Stream

## Le projet en bref

TaakidAI (de « تأكيد », confirmation) est un assistant IA pour les e-commerçants marocains qui vendent en paiement à la livraison (COD). Dès qu'une commande arrive, l'IA appelle le client en darija pour la confirmer, répond aux messages WhatsApp et Instagram 24h/24, relance les prospects, met à jour le stock et alerte le marchand en cas de rupture.

**Pourquoi ce besoin existe :**

- Plus de 66 % des commandes en ligne sont encore payées en espèces à la livraison (enquête TIC de l'ANRT, citée par [Le Matin](https://lematin.ma/societe/e-commerce-le-maroc-peut-il-creer-son-propre-paypal/346218)).
- Dans le e-commerce non alimentaire, le taux de retour peut atteindre 30 à 40 %, et les frais d'expédition deviennent une perte nette ([Le360](https://fr.le360.ma/economie/e-commerce-marocain-pourquoi-le-paiement-a-la-livraison-resiste_GI6D4MDOZVBLZNGSR7A5Q67B3M/)).
- Pour limiter les refus, beaucoup de marchands paient des équipes dédiées à la confirmation téléphonique, ce qui alourdit leurs coûts (même source).

**Faisabilité technique :** l'appel vocal automatique en darija est déjà possible. Des acteurs comme [AtlasAI](https://atlasai.ma/en/solutions/ai-call-agents/) ou SAWT IA de [Sensei Prod](https://en.7news.ma/?p=14218) proposent des agents vocaux qui comprennent le darija, le français et l'arabe. TaakidAI s'appuie sur ce type de brique vocale et se différencie en couvrant toute la chaîne du marchand : confirmation, messages, prospects et stock dans un seul outil connecté à YouCan, Shopify ou un Google Sheet.

---

## Livrable 1 : Fiches Persona

Deux personas : Yassine, le client principal qui achète TaakidAI, et Salma, l'utilisatrice qui travaille avec l'outil au quotidien.

### Persona 1 (principal) : Yassine, le e-commerçant COD

| Rubrique | Description |
| --- | --- |
| Identité & profil | Yassine, 29 ans, Casablanca. Célibataire, licence en gestion. E-commerçant indépendant depuis 3 ans (boutique YouCan, produits maison et gadgets). Environ 80 commandes par jour, chiffre d'affaires mensuel autour de 150 000 DH. |
| Habitudes & comportements | Vend via des pubs Facebook et TikTok, reçoit les commandes sur YouCan et les messages sur WhatsApp. Suit ses chiffres dans un Google Sheet. S'informe dans des groupes Facebook d'e-commerçants et sur YouTube. Emploie 2 confirmatrices payées au fixe plus une prime. |
| Objectifs & motivations | Passer de 80 à 200 commandes par jour sans embaucher. Augmenter son taux de livraison. Passer moins de temps dans l'opérationnel et plus sur le marketing et les nouveaux produits. Valeurs : rapidité, autonomie, résultats chiffrés. |
| Problèmes & frustrations | Commandes confirmées trop tard : le client a changé d'avis ou ne répond plus. Taux de refus élevé qui « mange » la marge. Messages WhatsApp sans réponse le soir et le week-end, donc des ventes perdues. Ruptures de stock découvertes après avoir vendu le produit. Confirmatrices absentes ou qui partent. |
| Freins à l'achat | Peur que les clients raccrochent face à un robot. Doute sur la qualité du darija de l'IA. Coût mensuel si les résultats ne suivent pas. Crainte d'une intégration compliquée avec YouCan. |
| Déclencheurs d'achat | Une campagne pub qui explose et que son équipe ne peut pas suivre. Le départ d'une confirmatrice. Un mois où les retours font passer la marge sous zéro. Un essai gratuit avec un enregistrement d'appel réel en darija. |

**Citation clé :** « Je paie la pub pour avoir des commandes, et je perds la moitié parce que personne ne rappelle le client à temps. »

### Persona 2 (secondaire) : Salma, responsable confirmation

| Rubrique | Description |
| --- | --- |
| Identité & profil | Salma, 25 ans, Fès. Bac+2 en commerce. Responsable de la confirmation et du service client dans une marque de cosmétiques COD (environ 300 commandes par jour, 5 agents). |
| Habitudes & comportements | Passe ses journées entre le téléphone, WhatsApp Business et le tableau de commandes. Note les statuts à la main (confirmé, injoignable, annulé). Utilise beaucoup son smartphone. |
| Objectifs & motivations | Atteindre ses objectifs de taux de confirmation. Avoir une journée moins stressante. Évoluer vers un poste de superviseure. |
| Problèmes & frustrations | 60 à 70 appels par jour, souvent les mêmes questions. Clients injoignables à rappeler 3 ou 4 fois. Double saisie entre WhatsApp, la boutique et la société de livraison. Erreurs d'adresse découvertes trop tard. |
| Freins à l'achat | Peur que l'IA remplace son poste. Habitude de ses propres outils. Besoin de garder la main sur les cas difficiles. |
| Déclencheurs d'achat | Voir que l'IA traite les appels simples et lui laisse les cas complexes. Un tableau de bord qui montre ses résultats à la direction. Les pics de commandes (Ramadan, Black Friday). |

**Citation clé :** « Si quelqu'un pouvait passer les appels simples à ma place, je pourrais enfin m'occuper des clients qui ont vraiment besoin de moi. »

---

## Livrable 2 : Value Proposition Canvas

TaakidAI transforme une commande COD incertaine en commande confirmée, livrée et encaissée, sans que le marchand ait à embaucher. Le profil client a été rempli en premier, à partir du persona Yassine, puis la carte de valeur.

### Profil client (ce que nous observons)

| Tâches du client (Jobs) | Gains recherchés | Douleurs / irritants |
| --- | --- | --- |
| Confirmer chaque commande avant l'expédition | Taux de livraison plus élevé, donc plus de marge | Commandes confirmées trop tard, client injoignable |
| Répondre aux questions des clients (prix, taille, délai) | Répondre à tous les messages, même la nuit | Retours et refus qui coûtent les frais de livraison |
| Relancer les prospects et les paniers abandonnés | Grandir sans embaucher | Messages sans réponse le soir et le week-end |
| Suivre le stock et réapprovisionner à temps | Vision claire de l'activité en temps réel | Rupture découverte après la vente |
| Transmettre les commandes à la société de livraison | Moins de stress et de tâches répétitives | Coût et turnover des confirmatrices |
| Mesurer la rentabilité des campagnes pub | Savoir quelle pub rapporte vraiment (commandes encaissées) | Double saisie entre WhatsApp, boutique et livreur |

### Carte de valeur (ce que nous créons)

| Produits & services | Créateurs de gains | Anti-douleurs |
| --- | --- | --- |
| Agent vocal IA qui appelle le client en darija quelques minutes après la commande | Confirmation 24h/24, 7j/7, sans limite de volume | Appel immédiat, quand le client est encore motivé |
| Chatbot WhatsApp / Instagram connecté au catalogue | Réponses instantanées qui transforment les questions en commandes | Plus aucun message sans réponse |
| Relances automatiques des prospects et des injoignables (SMS, WhatsApp, rappel) | Récupération de ventes qui étaient perdues | Rappels automatiques à des heures différentes (3 tentatives) |
| Gestion du stock synchronisée avec les commandes confirmées | Croissance du volume sans nouvelle embauche | Alerte avant rupture et blocage des ventes d'un produit épuisé |
| Alertes (WhatsApp ou e-mail) : stock bas, pic de refus, ville à risque | Tableau de bord : taux de confirmation, taux de livraison, coût par commande encaissée | Vérification et correction de l'adresse pendant l'appel |
| Intégrations YouCan, Shopify, Google Sheets et sociétés de livraison | Les cas difficiles sont transférés à un humain, avec le résumé de l'appel | Envoi automatique au livreur, sans double saisie |

### Correspondance douleur → solution

| Douleur du client | Comment TaakidAI la supprime |
| --- | --- |
| Client injoignable ou qui a changé d'avis | Appel IA en moins de 5 minutes + 3 relances automatiques |
| Refus à la livraison | Confirmation de l'adresse, du prix et de la date pendant l'appel ; client à risque signalé |
| Messages sans réponse la nuit | Chatbot 24h/24 qui répond et prend la commande |
| Rupture de stock après la vente | Stock mis à jour à chaque confirmation + alerte de seuil |
| Coût et turnover des confirmatrices | L'IA traite les appels simples ; l'équipe garde les cas complexes |
| Peur que les clients raccrochent face à un robot (frein) | Voix naturelle en darija, essai gratuit avec écoute des enregistrements |

### Pitch de valeur

**Notre projet aide les e-commerçants marocains en paiement à la livraison qui souhaitent confirmer et livrer plus de commandes, en réduisant les refus, les messages sans réponse et le coût des équipes de confirmation, et en apportant une croissance sans embauche et une vision claire de leur activité, grâce à un agent IA qui appelle les clients en darija, répond aux messages et gère le stock automatiquement.**

---

## Livrable 3 : Value Stream du traitement d'une commande COD

Le processus analysé va de la commande du client jusqu'à l'expédition du colis. Sur environ 24 h de délai, le travail utile ne dure qu'une douzaine de minutes : le reste est de l'attente et de la ressaisie.

**Aujourd'hui : environ 24 h, deux étapes de gaspillage (marquées ⚠)**

```
[Commande reçue] → [⚠ File d'attente] → [Appel manuel]     → [⚠ Saisie livreur] → [Expédition]
     0 min            2 à 14 h            1 à 4 tentatives     double saisie        environ 24 h après
```

**Avec TaakidAI : tout est automatique jusqu'à la préparation du colis**

```
[Commande reçue] → [Appel IA]       → [Stock à jour] → [Envoi livreur] → [Expédition]
     0 min           moins de 5 min     automatique      automatique       le jour même
```

TaakidAI supprime les deux gaspillages en appelant le client tout de suite et en transmettant la commande automatiquement.

### État actuel (avant)

| Étape | Temps de travail | Temps d'attente | Gaspillage identifié |
| --- | --- | --- | --- |
| 1. Réception de la commande sur la boutique | 1 min | — | — |
| 2. Commande en file avant traitement | — | 2 à 14 h (nuit, week-end, pic de volume) | Attente : le client perd sa motivation |
| 3. Appel de confirmation par une confirmatrice | 3 min | rappels sur 1 à 2 jours si injoignable | Tentatives répétées, appels répétitifs |
| 4. Mise à jour du statut et saisie chez le livreur | 3 min | 1 à 3 h (traitement par lots) | Double saisie, erreurs d'adresse |
| 5. Vérification du stock et préparation du colis | 5 min | — | Rupture découverte trop tard, commande annulée |
| 6. Livraison et encaissement | — | 1 à 3 jours | Refus à la porte : frais de livraison et de retour perdus |

### État cible (après TaakidAI)

1. La commande arrive sur YouCan ou Shopify et déclenche TaakidAI automatiquement.
2. L'agent IA appelle le client en darija en moins de 5 minutes : il confirme le produit, le prix, l'adresse et la date. S'il ne répond pas, 3 relances automatiques (appel, WhatsApp, SMS).
3. Une fois la commande confirmée, le stock est décrémenté et la commande est envoyée à la société de livraison, sans saisie manuelle.
4. Si le stock passe sous le seuil ou si les refus augmentent, le marchand reçoit une alerte WhatsApp.
5. L'équipe ne fait plus que la préparation du colis et les cas difficiles transférés par l'IA.

### Indicateurs de suivi

| Indicateur | Aujourd'hui (estimation) | Objectif avec TaakidAI |
| --- | --- | --- |
| Délai commande → confirmation | 2 à 14 h | moins de 5 min |
| Délai commande → expédition | environ 24 h | le jour même |
| Temps humain par commande | environ 12 min | environ 5 min (préparation seulement) |
| Taux de refus à la livraison | 30 à 40 % (non alimentaire, selon Le360) | moins de 20 % |
| Messages sans réponse | soirs et week-ends | 0 (réponse 24h/24) |

Les durées sont des hypothèses à vérifier lors d'entretiens avec des e-commerçants. Gaspillages Lean couverts : attente, double saisie, retouches (erreurs d'adresse) et transport inutile (colis refusés).
