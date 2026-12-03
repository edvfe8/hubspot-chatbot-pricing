# Chatbot IA HubSpot : l'agent intégré suffit-il, faut-il un outil tiers, et combien chacun coûte réellement ? (offres et tarifs vérifiés)

HubSpot facture son agent IA au résultat : **0,50 $ par résolution**. Une résolution ne compte que si la conversation n'a pas été transférée à un humain pendant 72 heures, et qualifier un lead en compte une aussi. L'agent est réservé aux abonnements Professional et Enterprise, et il consomme des HubSpot Credits. Ces trois contraintes suffisent souvent à trancher entre l'agent natif et un chatbot tiers branché sur le même CRM. Voici les deux scénarios chiffrés, avec les tarifs relevés sur les pages officielles.

> **L'essentiel.** Si votre besoin est de qualifier des leads et de remplir des rendez-vous sur HubSpot, l'offre gratuite de CloseBot couvre 100 messages par mois, puis 0,08 $ par message, et l'offre Business inclut 500 messages dans son palier de base. L'agent natif de HubSpot reste le bon choix si votre support tourne déjà sur Service Hub Professional et que vos tickets sont simples. 👉 [Voir les offres CloseBot et le détail des messages inclus](https://closebot.com/plans?fpr=li87)

## Ce que l'agent IA de HubSpot fait vraiment

L'agent client de HubSpot traite les demandes entrantes, résout des tickets et escalade le reste vers un humain avec le contexte complet de l'échange. Il comprend le langage naturel, travaille sur le chat, l'email, les réseaux sociaux et la voix, et tourne 24 heures sur 24 sans intervention.

Il est entraîné sur vos contenus, c'est-à-dire votre base de connaissances, votre site, vos données CRM et votre historique de conversations, plutôt que sur des réglages génériques. Vous fixez le ton, les règles de réponse, et vous pouvez tester des scénarios en lot avant une mise en ligne progressive. Il accepte aussi des PDF, des retranscriptions de réunions et des documents internes sans écrire une ligne de code.

Les chiffres publiés par HubSpot : **70 % de taux de résolution moyen**, 90 % pour les équipes les plus avancées, 74 % de tickets supplémentaires fermés par les clients eux-mêmes, et un taux de résolution en autonomie supérieur de 84 %. Synergym annonce 85 % de demandes traitées de façon satisfaisante sans intervention humaine. ISSA est passée d'un premier délai de réponse de 7,5 heures à 4 heures.

Côté sécurité, HubSpot publie des model cards décrivant le fonctionnement de chaque fonction IA et les garde-fous associés, applique des contrôles d'accès au moindre privilège, du chiffrement et de la journalisation, et fait valider le tout par des tests d'intrusion réguliers et des audits indépendants de type SOC 2 Type 2. Les fournisseurs d'IA tiers sont contractuellement empêchés d'entraîner leurs modèles sur vos données.

### Le point qui change la facture : 0,50 $ par résolution

HubSpot ne facture ni au siège ni à la conversation ouverte. L'unité est la résolution : le support doit avoir été fourni par l'agent et la conversation ne doit pas avoir été remise à un humain pendant 72 heures. Un lead qualifié par l'agent compte également comme une résolution.

La conséquence est contre-intuitive. Un agent qui transfère beaucoup coûte peu, un agent qui absorbe tout coûte cher. Votre facture suit donc la qualité de votre base de connaissances plus que le nombre de visiteurs sur le site.

L'accès est limité aux abonnements Professional et Enterprise, via HubSpot Credits. Certains abonnements incluent des crédits mensuels, d'autres s'achètent à l'unité. Le prix du crédit n'est pas affiché sur la page produit, il faut passer par la page tarifs.

### Les chatflows rule-based existent toujours, mais la documentation date de 2020

HubSpot conserve une seconde mécanique, plus ancienne : les chatflows à arbre de décision. La documentation officielle qui les décrit a été publiée le 9 mars 2020 et montre une interface d'avant l'IA générative. Elle reste utile pour une chose : savoir quel modèle est inclus dans quel abonnement.

- **Concierge bot** : Service Hub Professional ou Enterprise. Oriente le visiteur vers la bonne équipe, peut chercher dans la base de connaissances, transférer à un humain ou proposer un rendez-vous.
- **Knowledge base & support bot** : Service Hub Professional ou Enterprise. Propose des articles, puis un transfert ou un ticket.
- **Offline bot** : Sales Hub ou Service Hub Professional et Enterprise. Route vers un membre en ligne aux heures ouvrées, collecte l'email hors horaires.
- **Qualify leads bot, Meetings bot, Tickets bot** : disponibles plus largement, pour collecter des informations, partager un lien de réservation ou créer un ticket.

Trois limites à connaître avant de bâtir dessus. Les branches conditionnelles (selon la réponse du visiteur, une propriété du contact ou la disponibilité de l'équipe) demandent Professional ou Enterprise. Un chatflow relié au help desk n'accepte que trois modèles sur les six : Support bot, Knowledge base + support bot et Offline bot. Et le comportement quand tous les agents sont à pleine capacité est réservé à Service Hub Enterprise.

## Le coût côté HubSpot, en une table

| Poste | Montant ou règle vérifiée |
| --- | --- |
| Agent IA (Customer Agent) | **0,50 $ par résolution** |
| Ce qu'est une résolution | Conversation non transférée à un humain pendant 72 h ; un lead qualifié compte |
| Abonnements concernés | Professional et Enterprise uniquement |
| Unité de consommation | HubSpot Credits (crédits mensuels inclus selon l'abonnement, achat possible) |
| Connecteur ChatGPT | Gratuit côté HubSpot, mais abonnement OpenAI payant requis ; 25 $ de crédit ChatGPT pour les premiers utilisateurs |

Le connecteur ChatGPT mérite sa ligne : il compte 157 000 installations, respecte vos permissions CRM existantes et permet d'interroger vos contacts, deals et tickets depuis ChatGPT. Il exige en revanche un abonnement OpenAI payant (Plus, Pro, Team, Enterprise ou Edu). Les Super Admins peuvent en encadrer l'installation via App Governance, encore en bêta.

## CloseBot : trois offres, une facturation au message

CloseBot est une application du marketplace HubSpot, centrée sur la qualification de leads et la prise de rendez-vous. La connexion se fait en OAuth depuis la page Sources : vous choisissez HubSpot, vous autorisez le portail, c'est terminé. L'application qualifie les leads sur les canaux HubSpot (live chat, SMS, Facebook Messenger), réserve, décale ou annule des rendez-vous dans vos calendriers, et met à jour les propriétés et les listes de contacts pendant la conversation. Les données de contact restent dans HubSpot.

| Offre | Prix | Messages inclus | Facturation des messages | Lien |
| --- | --- | --- | --- | --- |
| Free | 0 $ | 100 par mois | 0,08 $ par message au-delà | [Créer un compte gratuit](https://app.closebot.com/a?fpr=li87) |
| Business | Abonnement mensuel, plafond de messages ajustable | 500 par mois dans le palier de base | Dépassement facturé au double du tarif, prélevé sur le wallet | [Voir les offres Business](https://closebot.com/plans?fpr=li87) |
| Agency | Abonnement mensuel, messages refacturables | Selon le palier choisi | Tarif au message refacturé avec votre marge, wallet client approvisionné par vos clients | [Voir l'offre Agency](https://closebot.com/plans?fpr=li87) |

CloseBot n'affiche pas un prix mensuel unique pour Business et Agency : le montant dépend du plafond de messages retenu et du stockage de la bibliothèque de connaissances. Le stockage démarre avec 1 Mo inclus, puis coûte de 0,10 $ à 3,00 $ par Mo et par mois selon le volume. Un mégaoctet de texte représente environ 1 000 pages.

Deux points de facturation que les pages de tarifs ne mettent pas en avant. D'abord, CloseBot V2 fonctionne avec **vos propres clés API** OpenAI ou Anthropic : les coûts de tokens facturés par ces fournisseurs ne sont pas couverts par l'abonnement. Ensuite, un message correspond à un segment, sauf si vous utilisez le nœud Agent avec ses outils débloqués, auquel cas la facturation passe aux tokens et peut consommer plusieurs segments par message.

Il n'y a pas de remboursement. En échange, l'offre gratuite est réelle et chaque offre payante s'essaie 7 jours avant la première facturation. Pour une agence, l'intérêt principal de l'offre Agency est ailleurs : gérer plusieurs portails HubSpot depuis un seul compte CloseBot, avec portail client en marque blanche et refacturation des coûts.

👉 [Ouvrir un compte CloseBot et connecter votre portail HubSpot en OAuth](https://app.closebot.com/a?fpr=li87)

## Brancher un chatbot tiers sur HubSpot : trois routes

Les options se rangent en trois familles, avec des niveaux d'effort très différents.

**1. Les solutions prêtes à l'emploi.** HubSpot Breeze, la suite IA de l'éditeur, avec son agent client intégré au CRM. Superchat, orienté messagerie multicanal, synchronise les conversations et l'historique avec HubSpot. CloseBot entre dans cette catégorie pour un usage précis : qualification et booking sur les canaux HubSpot, avec un constructeur glisser-déposer pour adapter le parcours.

**2. Les constructeurs de chatbots.** Botpress, open source et très personnalisable, ou Dialogflow, l'outil de Google avec un traitement du langage naturel avancé. Ces plateformes demandent un peu d'expertise technique dès qu'il faut mettre en place des workflows sur mesure et des intégrations API, et les ajustements se poursuivent après la mise en ligne.

**3. Le développement sur mesure.** L'API d'OpenAI pour bâtir un assistant avec des réponses personnalisées, ou Rasa, un framework auto-hébergé qui donne un contrôle total sur les données et les intégrations. C'est l'option la plus chère et la plus longue, réservée aux besoins qui ne rentrent dans aucune case.

Un chiffre pour situer l'enjeu : selon le rapport State of AI de HubSpot, 39 % des marketeurs utilisent déjà un chatbot IA pour la création de contenu et la recherche, et 43 % disent buter sur des informations générées inexactes. La qualité de la base de connaissances pèse plus lourd que le choix de la plateforme.

## Règles de décision

**Vous avez un site vitrine et un formulaire de contact, sans support entrant volumineux.** Un chatflow rule-based suffit. Vérifiez seulement le plan : les modèles les plus utiles (Concierge, Knowledge base & support) sont bloqués derrière Service Hub Professional ou Enterprise.

**Votre support entrant est déjà sur Service Hub Professional ou Enterprise, avec une base de connaissances à jour.** L'agent natif est le choix par défaut, parce qu'il est déjà dans le CRM et couvert par vos contrats. Faites le calcul sur votre propre historique : nombre de conversations par mois, multiplié par le pourcentage que l'agent peut réellement absorber. Les conversations transférées en moins de 72 heures ne sont pas facturées.

**Vous vendez des services avec rendez-vous, et la qualification compte plus que le support.** Un outil spécialisé sur ce parcours est plus rapide à régler qu'un agent généraliste. C'est le terrain de CloseBot : qualification multicanal, réservation dans les calendriers HubSpot, mise à jour des propriétés de contact. L'offre gratuite permet de mesurer le taux de conversion avant de payer.

**Vous gérez plusieurs portails HubSpot en tant qu'agence.** L'offre Agency a été conçue pour ça : compte unique, portails clients en marque blanche, refacturation au message avec votre marge, essai de 7 jours.

👉 [Comparer les offres CloseBot pour un seul portail ou pour une agence](https://closebot.com/plans?fpr=li87)

## Questions fréquentes

**Le chatbot de HubSpot est-il payant ?**
L'agent IA l'est : 0,50 $ par résolution, sur les abonnements Professional et Enterprise, via des HubSpot Credits. Les chatflows rule-based sont inclus dans Service Hub, mais plusieurs modèles sont réservés aux plans Professional et Enterprise.

**ChatGPT peut-il lire mes données HubSpot ?**
Oui, via le connecteur officiel de HubSpot, gratuit côté HubSpot. Il faut un abonnement OpenAI payant, et l'accès respecte vos permissions CRM existantes. Le connecteur permet aussi de lancer des actions dans HubSpot depuis la conversation.

**Quelle différence entre un chatbot rule-based et un chatbot IA ?**
Le premier suit un arbre de décision écrit à l'avance et casse dès qu'une question sort du scénario. Le second s'appuie sur le traitement du langage naturel pour comprendre le contexte, gérer plusieurs tours de conversation et décider quand escalader.

**Peut-on connecter CloseBot à plusieurs portails HubSpot ?**
Oui, l'offre Agency est prévue pour ça. Chaque portail s'ajoute comme source depuis la page Sources, avec sa propre autorisation OAuth.

**Faut-il payer pour tester CloseBot ?**
Non. L'offre gratuite inclut 100 messages par mois, et chaque offre payante dispose de 7 jours d'essai avant facturation. Il n'y a en revanche aucun remboursement une fois la facturation enclenchée.

## Avant de choisir

Deux vérifications avant de sortir la carte bancaire. Côté CloseBot, additionnez le coût des messages, celui des tokens de votre fournisseur d'IA et celui du stockage au-delà du mégaoctet inclus : l'abonnement seul ne dit pas tout. Côté HubSpot, sortez le pourcentage réel de conversations que l'agent peut clore sans transfert, parce que c'est ce chiffre, et pas le volume total, qui détermine la facture à 0,50 $ la résolution.

Si votre usage est la qualification et la prise de rendez-vous, commencez par l'offre gratuite : 100 messages suffisent à voir si le parcours tient. 👉 [Démarrer sur CloseBot sans frais et brancher HubSpot](https://app.closebot.com/a?fpr=li87)
