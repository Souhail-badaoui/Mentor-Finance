# Mentor Finance --- Cahier des charges

> **Version :** 1.0\
> **Statut :** Document de cadrage fonctionnel et technique\
> **Produit :** Mentor Finance --- AI Finance Learning & Intelligence
> Platform\
> **Canal initial :** Telegram Bot + Telegram Mini App\
> **Moteur d'automatisation actuel :** n8n\
> **Langue du document :** Français

------------------------------------------------------------------------

## 1. Présentation du projet

### 1.1 Contexte

Mentor Finance est un assistant intelligent spécialisé dans
l'apprentissage de la finance, la compréhension de l'actualité
économique et financière, ainsi que l'analyse de données financières.

Le projet existe déjà sous la forme d'un workflow n8n connecté à
Telegram. Il dispose notamment d'une mémoire conversationnelle et
exploite des sources externes telles que Reddit, des API financières et
des flux d'actualité.

L'objectif est de faire évoluer cette première version vers un produit
structuré, accessible à plusieurs utilisateurs et commercialisable
auprès des étudiants, des professionnels et des personnes souhaitant
améliorer leurs connaissances financières.

### 1.2 Vision

Mentor Finance ne doit pas être un simple chatbot qui répond à des
questions. Il doit devenir un **compagnon intelligent d'apprentissage et
de recherche financière**, capable de :

-   expliquer des notions financières selon le niveau de l'utilisateur ;
-   proposer des exercices et corriger les réponses ;
-   suivre la progression pédagogique ;
-   rechercher et synthétiser des informations financières ;
-   présenter des données de marché avec leurs sources et leur date ;
-   aider à analyser des documents et des états financiers ;
-   personnaliser les échanges grâce à un profil et une mémoire
    d'apprentissage.

### 1.3 Proposition de valeur

**Mentor Finance helps users understand, analyze and master finance.**

La valeur du produit repose sur quatre éléments :

1.  **Apprendre :** comprendre les concepts et progresser avec un
    parcours adapté.
2.  **Pratiquer :** résoudre des exercices, études de cas et
    simulations.
3.  **Comprendre l'actualité :** suivre les marchés et les événements
    économiques.
4.  **Analyser :** exploiter des documents et des données financières
    avec une assistance guidée.

### 1.4 Public cible

  -----------------------------------------------------------------------
  Segment                             Besoins principaux
  ----------------------------------- -----------------------------------
  Étudiants en finance, gestion et    Cours, explications, exercices,
  économie                            révisions et études de cas

  Étudiants en comptabilité et        Ratios, états financiers, calculs
  contrôle de gestion                 et interprétations

  Jeunes diplômés                     Consolidation des compétences et
                                      préparation professionnelle

  Professionnels                      Recherche, veille financière et
                                      aide à l'analyse

  Personnes intéressées par la        Compréhension des notions et
  finance                             actualité financière
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Périmètre du produit

### 2.1 Version existante

Les éléments suivants sont considérés comme présents, sur la base des
informations communiquées :

-   un workflow construit avec n8n ;
-   un bot Telegram ;
-   une interaction conversationnelle avec un agent IA ;
-   une mémoire qui conserve le contexte des conversations ;
-   une collecte d'informations depuis Reddit ;
-   une connexion à des API financières ;
-   une collecte ou consultation d'actualités financières ;
-   l'envoi de contenus financiers, de notions et d'exercices à
    l'utilisateur.

**À vérifier pendant l'audit technique :** les fournisseurs exacts, les
limites d'utilisation, les autorisations commerciales, la structure de
la mémoire, la qualité des données, la gestion des erreurs et la
sécurité des webhooks.

### 2.2 Évolution prévue

Le projet doit évoluer vers une architecture comprenant :

-   une Telegram Mini App comme interface utilisateur ;
-   un backend sécurisé servant d'intermédiaire entre l'interface, n8n
    et la base de données ;
-   PostgreSQL pour les données structurées ;
-   une base documentaire et, si nécessaire, une recherche vectorielle
    pour les contenus pédagogiques ;
-   plusieurs workflows spécialisés orchestrés par n8n ;
-   un système de comptes, de profils, de progression et de gestion des
    abonnements ;
-   un dispositif de suivi, de journalisation et de contrôle de qualité.

### 2.3 Hors périmètre initial

Les fonctionnalités suivantes ne sont pas prioritaires pour le MVP :

-   exécution automatique d'ordres d'achat ou de vente ;
-   gestion de portefeuille ou conservation de fonds ;
-   conseil personnalisé d'investissement ;
-   connexion directe aux comptes bancaires des utilisateurs ;
-   application mobile native iOS ou Android ;
-   marketplace de cours ou de formateurs ;
-   système complexe de trading algorithmique.

Ces fonctionnalités pourraient faire l'objet d'une étude séparée, avec
les exigences réglementaires et de sécurité correspondantes.

------------------------------------------------------------------------

## 3. Utilisateurs et rôles

### 3.1 Visiteur / nouvel utilisateur

-   ouvrir la Mini App depuis Telegram ;
-   consulter une présentation du service ;
-   découvrir les fonctionnalités ;
-   démarrer l'inscription ou l'activation du compte.

### 3.2 Utilisateur inscrit

-   discuter avec Mentor Finance ;
-   consulter les actualités et briefs ;
-   suivre des cours ;
-   faire des exercices ;
-   consulter son historique et sa progression ;
-   envoyer des documents autorisés ;
-   gérer ses préférences.

### 3.3 Utilisateur premium

En fonction de l'offre commerciale retenue, il peut bénéficier de :

-   quotas de messages plus élevés ;
-   analyses documentaires plus nombreuses ;
-   rapports plus détaillés ;
-   parcours pédagogiques avancés ;
-   fonctionnalités de recherche approfondie ;
-   historique et exports étendus.

Les limites exactes doivent être définies après estimation des coûts des
modèles IA, des API et de l'hébergement.

### 3.4 Administrateur

-   gérer les utilisateurs et les accès ;
-   gérer les contenus pédagogiques ;
-   consulter les erreurs et les journaux ;
-   surveiller les coûts et les quotas ;
-   activer ou désactiver des fonctionnalités ;
-   vérifier les sources et la qualité des réponses ;
-   gérer les offres et abonnements.

------------------------------------------------------------------------

## 4. Expérience utilisateur et navigation

### 4.1 Accès à la Mini App

L'utilisateur ouvre le bot Telegram puis appuie sur un bouton tel que
**Open Mentor Finance**.

Le bot ouvre la Telegram Mini App dans Telegram. L'application récupère
les données d'initialisation fournies par Telegram et les transmet au
backend pour validation.

### 4.2 Navigation principale

La navigation recommandée comprend six espaces :

1.  Dashboard
2.  AI Mentor
3.  Market Intelligence
4.  Learning Center
5.  Financial Lab
6.  My Progress

La navigation doit rester simple, particulièrement sur mobile. Les
sections non disponibles dans le MVP peuvent être affichées
ultérieurement ou masquées.

### 4.3 Direction artistique proposée

La direction visuelle recommandée est **Premium Fintech** :

-   bleu marine et blanc comme couleurs principales ;
-   accent bleu clair ou turquoise ;
-   typographie lisible ;
-   cartes sobres et espacements réguliers ;
-   graphiques simples et lisibles ;
-   interface responsive ;
-   états de chargement, erreurs et absence de données clairement
    présentés.

Le thème final devra être validé par une maquette UI/UX avant
développement.

### 4.4 Langues

Le produit doit être conçu pour une expérience multilingue :

-   français ;
-   darija marocaine ;
-   anglais.

Le choix de langue doit pouvoir être défini dans le profil.
L'utilisateur peut aussi demander une explication dans une autre langue
pendant une conversation.

La darija doit être comprise comme une langue d'interaction naturelle,
et non comme une simple traduction mot à mot.

------------------------------------------------------------------------

## 5. Description fonctionnelle des modules

## 5.1 Dashboard

### Objectif

Présenter une vue synthétique et personnalisée de l'activité de
l'utilisateur.

### Éléments attendus

-   message de bienvenue ;
-   résumé financier du jour ;
-   principales actualités ;
-   défi ou objectif pédagogique du jour ;
-   reprise du dernier cours ;
-   progression hebdomadaire ;
-   raccourcis vers les fonctionnalités principales.

### Règles

-   les informations doivent être datées ;
-   les données de marché doivent afficher leur source et leur statut de
    fraîcheur ;
-   un contenu indisponible ne doit pas être remplacé par une donnée
    inventée ;
-   l'utilisateur doit pouvoir ouvrir le contenu complet depuis le
    résumé.

## 5.2 AI Mentor --- Assistant conversationnel

### Objectif

Permettre à l'utilisateur de poser des questions financières dans une
conversation naturelle.

### Fonctionnalités

-   conversation textuelle ;
-   compréhension du français, de la darija et de l'anglais ;
-   explication de concepts ;
-   exemples numériques ;
-   réponses adaptées au niveau ;
-   questions de suivi ;
-   génération d'exercices ;
-   aide à la révision ;
-   consultation du contexte et des préférences autorisées de
    l'utilisateur ;
-   réception éventuelle de messages vocaux et de documents selon les
    capacités techniques retenues.

### Comportement attendu

L'agent doit :

1.  identifier l'intention de l'utilisateur ;
2.  déterminer si la demande concerne l'apprentissage, l'analyse, la
    recherche ou l'actualité ;
3.  sélectionner le workflow ou l'outil approprié ;
4.  utiliser les données disponibles ;
5.  vérifier les calculs avec des fonctions dédiées lorsque nécessaire ;
6.  produire une réponse claire ;
7.  indiquer les sources et les limites lorsque la réponse utilise des
    données externes ;
8.  enregistrer les informations pédagogiques utiles, selon les règles
    de mémoire et de confidentialité.

### Exigences de qualité

-   ne pas inventer une source, un chiffre ou une citation ;
-   distinguer les faits, les estimations, les opinions et les
    prévisions ;
-   préciser les hypothèses de calcul ;
-   demander une précision lorsque les données fournies sont
    insuffisantes ;
-   reconnaître explicitement une incertitude.

## 5.3 Market Intelligence

### Objectif

Fournir une veille structurée sur les marchés et l'environnement
économique.

### Fonctionnalités prévues

-   actualités financières ;
-   suivi d'indices et d'actifs sélectionnés ;
-   indicateurs économiques ;
-   calendrier des événements économiques ;
-   synthèse des tendances ;
-   sentiment des communautés financières ;
-   comparaison entre discussions publiques et sources
    institutionnelles.

### Sources potentielles

Les sources définitives doivent être choisies après vérification de leur
disponibilité, de leur fiabilité, de leurs coûts et de leurs licences.

  -----------------------------------------------------------------------
  Source potentielle                  Utilisation
  ----------------------------------- -----------------------------------
  API financières                     Prix, historiques et indicateurs

  Fournisseurs d'actualités           Articles et actualités financières

  Reddit                              Discussions publiques et tendances
                                      communautaires

  Bank Al-Maghrib                     Informations et publications
                                      économiques marocaines

  Bourse de Casablanca                Informations sur le marché marocain

  FMI et Banque mondiale              Données macroéconomiques
  -----------------------------------------------------------------------

### Règles de traitement

Chaque donnée externe doit, lorsque disponible, comporter :

-   le nom de la source ;
-   l'URL ou la référence ;
-   la date de publication ;
-   la date de récupération ;
-   la période couverte ;
-   la devise et l'unité ;
-   le statut de vérification.

Les données de marché peuvent être différées selon le fournisseur.
L'interface doit afficher ce statut et ne doit jamais présenter une
donnée différée comme temps réel.

### Traitement de Reddit

Reddit doit être utilisé comme source de discussions et de perception
communautaire, et non comme source officielle de données financières.

Les commentaires doivent être traités comme des opinions. Il faut
vérifier les conditions d'accès, les licences et les autorisations
d'utilisation commerciale avant de proposer cette fonctionnalité dans
une offre payante.

## 5.4 Learning Center

### Objectif

Organiser l'apprentissage financier de manière progressive.

### Domaines pédagogiques

-   comptabilité générale ;
-   analyse financière ;
-   contrôle de gestion ;
-   finance d'entreprise ;
-   marchés financiers ;
-   économie et macroéconomie ;
-   fintech ;
-   gestion des risques ;
-   analyse des investissements.

### Fonctionnalités

-   catalogue de cours ;
-   catégories et niveaux ;
-   leçons structurées ;
-   objectifs d'apprentissage ;
-   exercices liés aux leçons ;
-   quiz ;
-   études de cas ;
-   historique des leçons ;
-   recommandations de contenu.

### Parcours personnalisé

Le système doit pouvoir proposer un parcours selon :

-   le niveau déclaré ;
-   les objectifs ;
-   les réponses aux évaluations ;
-   les difficultés observées ;
-   les cours déjà terminés.

Les recommandations doivent rester modifiables par l'utilisateur.

## 5.5 Daily Finance Challenge

### Objectif

Encourager une pratique régulière.

### Fonctionnement

Le système propose périodiquement un exercice ou un défi adapté au
niveau de l'utilisateur.

Exemples :

-   calculer et interpréter un BFR ;
-   analyser l'évolution d'un ratio ;
-   comprendre une variation de trésorerie ;
-   interpréter une actualité économique ;
-   comparer deux scénarios d'investissement ;
-   identifier les risques dans un cas d'entreprise.

### Correction

Après soumission de la réponse :

-   présenter une évaluation ;
-   identifier les éléments corrects ;
-   expliquer les erreurs ;
-   fournir une correction détaillée ;
-   enregistrer le résultat ;
-   proposer une révision si nécessaire.

L'utilisateur doit pouvoir demander un indice avant de recevoir la
correction complète.

## 5.6 Financial Lab

### Objectif

Mettre à disposition des outils pédagogiques et des calculateurs
financiers.

### Calculateurs prioritaires

  Outil                                Résultat attendu
  ------------------------------------ --------------------------------------------
  Fonds de roulement (FR)              Calcul et interprétation
  Besoin en fonds de roulement (BFR)   Calcul et interprétation
  Trésorerie nette (TN)                Calcul et cohérence avec FR et BFR
  Ratios financiers                    Calcul, formule et interprétation
  VAN                                  Valeur actuelle nette selon les hypothèses
  TRI                                  Taux de rentabilité interne selon les flux
  Analyse des états financiers         Lecture et explication des postes

### Règle technique

Les calculs doivent être effectués par des fonctions déterministes,
testées et documentées. Le modèle de langage doit expliquer les
résultats, mais ne doit pas être l'unique mécanisme de calcul.

Chaque calcul doit afficher :

-   les données d'entrée ;
-   les unités ;
-   la formule utilisée ;
-   les hypothèses ;
-   le résultat ;
-   une interprétation pédagogique ;
-   les limites éventuelles.

## 5.7 Ask Your Financial Documents

### Objectif

Permettre à l'utilisateur de poser des questions sur ses documents
financiers.

### Formats envisagés

-   PDF ;
-   DOCX ;
-   XLSX ;
-   CSV ;
-   autres formats à étudier selon les besoins et les risques.

### Exemples de documents

-   rapports annuels ;
-   états de synthèse ;
-   rapports de gestion ;
-   cours universitaires ;
-   études financières ;
-   tableaux de données.

### Fonctionnement cible

1.  réception du document ;
2.  contrôle du format et de la taille ;
3.  analyse antivirus ou contrôle de sécurité adapté ;
4.  extraction du texte et des tableaux ;
5.  découpage et indexation ;
6.  recherche des passages pertinents ;
7.  génération d'une réponse basée sur le document ;
8.  affichage des références de pages ou sections.

Le système doit distinguer le contenu du document des instructions
système. Un document ne doit jamais pouvoir modifier les règles de
sécurité de l'agent.

Les documents doivent être privés par utilisateur et soumis à une
politique claire de conservation et de suppression.

## 5.8 Financial Research Assistant

### Objectif

Produire des recherches synthétiques et structurées.

### Exemples

-   expliquer un indicateur économique ;
-   comparer des notions financières ;
-   résumer un rapport ;
-   analyser une tendance ;
-   identifier les principaux arguments d'une étude ;
-   préparer une synthèse avec références.

### Format recommandé d'un rapport

1.  question de recherche ;
2.  résumé exécutif ;
3.  données et sources ;
4.  analyse ;
5.  limites ;
6.  conclusion ;
7.  références.

## 5.9 My Progress

### Objectif

Montrer l'évolution de l'utilisateur.

### Indicateurs

-   cours commencés et terminés ;
-   exercices réalisés ;
-   taux de réussite ;
-   progression par domaine ;
-   notions à réviser ;
-   régularité d'apprentissage ;
-   évolution des résultats.

Les indicateurs doivent refléter des résultats réellement enregistrés.
Le système ne doit pas inventer un score de compétence à partir de
simples conversations.

## 5.10 Voice Mentor

### Objectif

Permettre une interaction vocale plus naturelle.

### Fonctionnalités envisagées

-   réception d'un message vocal ;
-   transcription ;
-   identification de la langue ;
-   traitement par l'agent ;
-   réponse textuelle ;
-   réponse audio si un service de synthèse vocale est intégré.

Cette fonctionnalité peut être ajoutée après stabilisation du chat
textuel.

------------------------------------------------------------------------

## 6. Architecture technique cible

### 6.1 Vue d'ensemble

``` text
                 TELEGRAM
                    |
                    v
          TELEGRAM MINI APP
             React / Vite
                    |
             HTTPS requests
                    |
                    v
             BACKEND API
          Node.js / Express
                    |
          Authentication Layer
          Validation / Rate Limit
                    |
          +---------+----------+
          |                    |
          v                    v
     PostgreSQL           n8n Webhooks
          |                    |
          |             Main Orchestrator
          |                    |
          |        +-----------+-----------+
          |        |           |           |
          |        v           v           v
          |      Tutor       Research    Market
          |      Workflow    Workflow    Workflow
          |        |           |           |
          +--------+-----------+-----------+
                    |
                    v
             AI / External APIs
```

### 6.2 Frontend

**Technologies recommandées :**

-   React ;
-   Vite ;
-   TypeScript ;
-   Tailwind CSS ;
-   Telegram Web Apps SDK ;
-   Recharts pour les graphiques ;
-   bibliothèque de composants accessible et responsive.

**Responsabilités :**

-   afficher les pages ;
-   gérer la navigation ;
-   envoyer les demandes au backend ;
-   afficher les réponses ;
-   gérer les états de chargement et d'erreur ;
-   respecter le thème Telegram lorsque pertinent ;
-   adapter l'affichage aux écrans mobiles.

Le frontend ne doit pas contenir de clés API privées ni appeler
directement les webhooks internes sensibles de n8n.

### 6.3 Backend

**Technologies recommandées :**

-   Node.js ;
-   Express ;
-   TypeScript recommandé ;
-   validation des entrées ;
-   authentification Telegram ;
-   contrôle des permissions ;
-   limitation du nombre de requêtes ;
-   journalisation ;
-   communication avec PostgreSQL et n8n.

**Responsabilités :**

-   vérifier l'identité Telegram ;
-   créer ou récupérer le compte ;
-   vérifier les droits et quotas ;
-   contrôler les données reçues ;
-   appeler les workflows n8n autorisés ;
-   stocker les résultats nécessaires ;
-   retourner une réponse normalisée ;
-   protéger les endpoints.

### 6.4 n8n

n8n reste le moteur d'automatisation principal.

Il doit gérer :

-   l'orchestration ;
-   le routage des demandes ;
-   les appels aux modèles IA ;
-   les connexions aux API externes ;
-   les traitements planifiés ;
-   les notifications ;
-   les workflows spécialisés.

Les responsabilités métier doivent être réparties dans des workflows
lisibles et réutilisables. Il faut éviter un workflow monolithique
contenant toutes les fonctionnalités.

### 6.5 Base de données

PostgreSQL est recommandé pour les données structurées.

Une extension vectorielle peut être ajoutée pour la recherche sémantique
documentaire si le besoin est confirmé. Elle n'est pas obligatoire dès
la première version.

### 6.6 Hébergement

Les composants doivent être hébergés sur des services compatibles avec
HTTPS et les exigences de disponibilité retenues.

À décider :

-   hébergement du frontend ;
-   hébergement du backend ;
-   hébergement de n8n ;
-   hébergement de PostgreSQL ;
-   sauvegardes ;
-   stockage des documents ;
-   monitoring.

------------------------------------------------------------------------

## 7. Modèle de données prévisionnel

Le schéma ci-dessous constitue une base de conception. Il devra être
ajusté à la structure actuelle du projet et aux choix
d'authentification.

  -----------------------------------------------------------------------
  Table                   Champs principaux       Description
  ----------------------- ----------------------- -----------------------
  users                   id, telegram_id,        Comptes utilisateurs
                          username, created_at,   
                          status                  

  user_preferences        user_id, language,      Préférences
                          level, interests,       
                          timezone                

  conversations           id, user_id,            Conversations
                          created_at, title       

  messages                id, conversation_id,    Messages
                          role, content,          
                          created_at              

  learning_profiles       user_id, objectives,    Profil pédagogique
                          current_level           

  learning_paths          id, title, level,       Parcours
                          domain                  

  lessons                 id, path_id, title,     Leçons
                          content, order_index    

  exercises               id, lesson_id,          Exercices
                          question, answer_data,  
                          difficulty              

  exercise_attempts       id, user_id,            Tentatives
                          exercise_id, answer,    
                          score, created_at       

  learning_progress       id, user_id, lesson_id, Progression
                          status, completed_at    

  market_assets           id, symbol, name,       Actifs suivis
                          market                  

  market_snapshots        id, asset_id, price,    Données de marché
                          currency, observed_at,  
                          source_id               

  research_sources        id, source_name, url,   Sources
                          published_at,           
                          retrieved_at            

  daily_reports           id, user_id,            Rapports
                          report_type, content,   
                          created_at              

  documents               id, user_id, file_name, Documents privés
                          storage_key, status     

  subscriptions           id, user_id, plan,      Abonnements
                          status, started_at,     
                          expires_at              

  usage_events            id, user_id,            Consommation
                          event_type, units,      
                          created_at              

  audit_logs              id, user_id, action,    Journal d'audit
                          metadata, created_at    
  -----------------------------------------------------------------------

### Principes de conception

-   utiliser des identifiants internes stables ;
-   rendre `telegram_id` unique ;
-   indexer les colonnes de recherche fréquente ;
-   stocker les dates en UTC ;
-   conserver les unités et devises des données financières ;
-   isoler les données de chaque utilisateur ;
-   ne pas stocker de secrets dans les tables applicatives ;
-   définir une politique de conservation des messages et documents.

------------------------------------------------------------------------

## 8. Workflows n8n à prévoir

### WF-01 --- Telegram / Main Orchestrator

**Déclencheur :** demande reçue depuis le backend.

**Étapes :**

1.  recevoir la demande ;
2.  vérifier les paramètres attendus ;
3.  identifier l'intention ;
4.  récupérer le contexte utilisateur autorisé ;
5.  choisir le workflow spécialisé ;
6.  transmettre les données nécessaires ;
7.  récupérer le résultat ;
8.  normaliser la réponse ;
9.  enregistrer les événements utiles ;
10. retourner la réponse au backend.

### WF-02 --- AI Finance Tutor

-   identifier la notion demandée ;
-   déterminer le niveau ;
-   rechercher dans la base pédagogique ;
-   construire une explication ;
-   proposer un exemple ;
-   proposer un exercice si approprié ;
-   enregistrer les progrès pertinents.

### WF-03 --- Daily Finance Brief

-   récupérer les actualités ;
-   récupérer les indicateurs configurés ;
-   filtrer les doublons ;
-   vérifier les dates et sources ;
-   classer les informations ;
-   générer une synthèse ;
-   envoyer le rapport selon les préférences.

### WF-04 --- Market Intelligence

-   récupérer les données autorisées ;
-   contrôler leur fraîcheur ;
-   calculer les variations nécessaires ;
-   produire une synthèse descriptive ;
-   afficher les limites des données.

### WF-05 --- Reddit / Community Intelligence

-   rechercher les discussions pertinentes selon les accès autorisés ;
-   éliminer les doublons ;
-   classer les sujets ;
-   distinguer opinions et faits ;
-   résumer les tendances sans présenter les commentaires comme des
    données officielles ;
-   respecter les licences et conditions commerciales.

### WF-06 --- Financial Analysis

-   recevoir les données financières ;
-   contrôler les champs et unités ;
-   appeler les fonctions de calcul ;
-   vérifier les résultats ;
-   générer une interprétation ;
-   conserver les hypothèses et résultats nécessaires.

### WF-07 --- Learning Challenge

-   sélectionner un thème ;
-   choisir la difficulté ;
-   générer ou récupérer un exercice validé ;
-   recevoir la réponse ;
-   corriger selon un barème ;
-   enregistrer le résultat ;
-   proposer une révision.

### WF-08 --- Document Analysis

-   recevoir les métadonnées du document ;
-   vérifier les autorisations ;
-   extraire le contenu ;
-   indexer les passages ;
-   rechercher les passages pertinents ;
-   répondre avec références ;
-   appliquer la politique de suppression.

### WF-09 --- Weekly Progress Report

-   récupérer les résultats de la semaine ;
-   calculer les indicateurs ;
-   identifier les notions à réviser ;
-   produire un rapport ;
-   envoyer le rapport à l'utilisateur.

### WF-10 --- Subscription & Usage

-   vérifier le statut du compte ;
-   contrôler le plan ;
-   vérifier les quotas ;
-   enregistrer la consommation ;
-   refuser proprement une action non autorisée ;
-   informer l'utilisateur des limites.

------------------------------------------------------------------------

## 9. API Backend prévisionnelle

Les endpoints suivants sont proposés à titre de contrat initial. Les
routes exactes seront fixées lors de la conception technique.

  Méthode   Endpoint                               Fonction
  --------- -------------------------------------- -----------------------------------------
  POST      /api/auth/telegram                     Validation de l'initialisation Telegram
  GET       /api/me                                Profil courant
  PATCH     /api/me/preferences                    Modifier les préférences
  GET       /api/dashboard                         Données du dashboard
  POST      /api/chat/messages                     Envoyer un message au mentor
  GET       /api/chat/conversations                Historique des conversations
  GET       /api/learning/paths                    Parcours disponibles
  GET       /api/learning/lessons/:id              Détail d'une leçon
  POST      /api/learning/exercises/:id/attempts   Soumettre une réponse
  GET       /api/progress                          Progression utilisateur
  GET       /api/market/overview                   Vue marché
  GET       /api/news                              Actualités
  POST      /api/documents                         Envoyer un document
  GET       /api/documents/:id                     Consulter le statut d'un document
  GET       /api/reports                           Rapports disponibles
  GET       /api/subscription                      État de l'abonnement

### Format de réponse recommandé

``` json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": {
    "requestId": "unique-request-id"
  }
}
```

Les erreurs doivent utiliser des codes HTTP cohérents et des messages
compréhensibles. Les détails internes et secrets ne doivent jamais être
renvoyés au frontend.

------------------------------------------------------------------------

## 10. Sécurité et confidentialité

La sécurité est une exigence centrale, car le produit traite des
conversations, documents et données financières.

### 10.1 Authentification Telegram

-   récupérer les données d'initialisation officielles ;
-   transmettre les données au backend par HTTPS ;
-   vérifier leur signature côté serveur selon la documentation Telegram
    ;
-   contrôler la date d'authentification et rejeter les données trop
    anciennes selon une durée définie ;
-   ne jamais faire confiance à un identifiant utilisateur envoyé
    librement par le frontend ;
-   ne pas utiliser `initDataUnsafe` comme preuve d'identité.

### 10.2 Sécurité des workflows

-   protéger les webhooks n8n ;
-   utiliser des secrets stockés dans le gestionnaire de credentials ;
-   ne pas exposer les URLs internes et clés privées ;
-   limiter les appels ;
-   valider les paramètres ;
-   journaliser les erreurs sans enregistrer de secrets ;
-   appliquer le principe du moindre privilège.

### 10.3 Isolation des utilisateurs

Chaque requête doit être associée à un utilisateur authentifié.

Les requêtes SQL et les accès aux documents doivent toujours être
limités au propriétaire autorisé. Les identifiants fournis par le client
ne suffisent jamais pour autoriser l'accès à une ressource.

### 10.4 Documents

-   contrôler les types et tailles de fichiers ;
-   stocker les documents dans un espace privé ;
-   utiliser des liens temporaires lorsque nécessaire ;
-   éviter l'exécution de fichiers ;
-   appliquer une durée de conservation ;
-   permettre la suppression selon la politique retenue ;
-   protéger le système contre les instructions malveillantes contenues
    dans les documents.

### 10.5 Confidentialité

-   expliquer quelles données sont enregistrées ;
-   préciser les finalités ;
-   définir les durées de conservation ;
-   prévoir la suppression des données ;
-   limiter les données personnelles collectées ;
-   protéger les sauvegardes ;
-   contrôler l'accès administrateur.

Une vérification des obligations applicables au Maroc et aux autres
marchés ciblés devra être effectuée avant la commercialisation.

------------------------------------------------------------------------

## 11. Fiabilité, qualité et limites financières

### 11.1 Fiabilité des réponses

Le système doit :

-   afficher les sources utilisées ;
-   afficher les dates des données ;
-   signaler les données manquantes ;
-   distinguer les opinions des informations confirmées ;
-   ne pas fabriquer de chiffres ;
-   demander des précisions lorsque nécessaire.

### 11.2 Fiabilité des calculs

Les calculs financiers doivent être réalisés dans des fonctions
déterministes et testées.

Des tests unitaires doivent couvrir :

-   cas standards ;
-   valeurs nulles ;
-   valeurs négatives ;
-   données manquantes ;
-   unités incohérentes ;
-   arrondis ;
-   périodes différentes ;
-   cas limites propres à chaque formule.

### 11.3 Limites de l'outil

Mentor Finance est un produit d'information et d'éducation financière.
Il ne doit pas garantir des performances, promettre un rendement ou
présenter ses analyses comme des certitudes.

Les réponses liées aux marchés doivent préciser les limites des données.
Les décisions d'investissement restent sous la responsabilité de
l'utilisateur.

------------------------------------------------------------------------

## 12. Modèle économique envisagé

Le modèle commercial pourra être basé sur un accès gratuit limité et des
abonnements payants.

### 12.1 Offre Free

-   accès limité au chat ;
-   nombre limité d'exercices ;
-   brief financier simplifié ;
-   accès à une sélection de cours.

### 12.2 Offre Student

-   parcours pédagogiques ;
-   exercices et corrections ;
-   suivi de progression ;
-   chat avec quotas adaptés ;
-   outils de calcul financier ;
-   accès à des contenus de révision.

### 12.3 Offre Professional

-   recherche financière plus avancée ;
-   analyses documentaires ;
-   rapports plus détaillés ;
-   quotas supérieurs ;
-   fonctionnalités de veille.

### 12.4 Paramètres à déterminer

Les tarifs ne sont pas fixés dans ce cahier des charges.

Avant de les définir, il faudra mesurer :

-   coût moyen des appels aux modèles ;
-   coût des API de données ;
-   coût d'hébergement ;
-   stockage et traitement documentaire ;
-   volume d'utilisation ;
-   marge nécessaire ;
-   volonté de payer des segments cibles.

Les paiements et abonnements doivent être intégrés après validation du
MVP et des règles commerciales applicables.

------------------------------------------------------------------------

## 13. Exigences non fonctionnelles

  -----------------------------------------------------------------------
  Domaine                             Exigence
  ----------------------------------- -----------------------------------
  Responsive design                   Utilisable sur les petits écrans et
                                      desktop

  Performance                         Afficher rapidement l'interface et
                                      les réponses disponibles

  Disponibilité                       Surveiller les services et prévoir
                                      une gestion des indisponibilités

  Sécurité                            Authentification, isolation,
                                      validation et contrôle d'accès

  Maintenabilité                      Workflows et modules documentés

  Scalabilité                         Supporter une augmentation
                                      progressive des utilisateurs

  Observabilité                       Logs, erreurs, temps de réponse et
                                      consommation

  Accessibilité                       Contrastes, textes lisibles et
                                      navigation compréhensible

  Internationalisation                Français, darija et anglais

  Traçabilité                         Sources et dates pour les données
                                      externes
  -----------------------------------------------------------------------

Les objectifs chiffrés de disponibilité, de temps de réponse et de
capacité seront définis après les premiers tests de charge.

------------------------------------------------------------------------

## 14. Tests et critères d'acceptation

### 14.1 Tests fonctionnels

-   un utilisateur peut ouvrir la Mini App depuis Telegram ;
-   un utilisateur authentifié peut consulter son dashboard ;
-   le chat transmet correctement une demande au backend ;
-   le backend appelle le workflow n8n prévu ;
-   la réponse revient à la bonne session ;
-   l'historique est associé au bon utilisateur ;
-   les exercices enregistrent les tentatives ;
-   les préférences de langue sont respectées ;
-   les rapports affichent leurs sources et dates.

### 14.2 Tests de sécurité

-   une personne non authentifiée ne peut pas accéder aux données
    privées ;
-   un utilisateur ne peut pas lire les documents d'un autre ;
-   les données Telegram falsifiées ou expirées sont rejetées ;
-   les webhooks internes ne sont pas accessibles sans autorisation ;
-   les quotas sont appliqués ;
-   les secrets ne sont pas présents dans le code frontend ou les logs.

### 14.3 Tests de qualité IA

Créer un jeu de tests avec :

-   questions financières dont les réponses sont vérifiées ;
-   exercices avec corrections attendues ;
-   données de marché datées ;
-   documents de test ;
-   questions ambiguës ;
-   demandes contenant des informations insuffisantes ;
-   tentatives d'obtenir une réponse sans source.

Mesurer la justesse, la pertinence, la présence des sources et le
respect des limites.

### 14.4 Tests de calcul

Comparer chaque calculateur à des résultats de référence établis
indépendamment.

Aucun calculateur ne doit être mis en production sans tests unitaires et
validation des formules.

------------------------------------------------------------------------

## 15. Plan de développement

Le développement doit suivre des phases avec des livrables vérifiables.
Les durées seront estimées après audit de l'existant.

### Phase 0 --- Audit de l'existant

**Objectifs :**

-   examiner les workflows n8n ;
-   identifier les modèles IA et outils utilisés ;
-   examiner la mémoire actuelle ;
-   cartographier les sources de données ;
-   identifier les webhooks ;
-   vérifier les credentials et permissions ;
-   mesurer les coûts et limites.

**Livrable :** rapport d'audit et architecture cible validée.

### Phase 1 --- Fondations techniques

**Objectifs :**

-   initialiser le projet frontend ;
-   initialiser le backend ;
-   configurer PostgreSQL ;
-   définir le schéma initial ;
-   intégrer l'authentification Telegram ;
-   mettre en place les environnements ;
-   sécuriser la communication avec n8n.

**Livrable :** Mini App accessible et compte utilisateur authentifié.

### Phase 2 --- MVP fonctionnel

**Fonctionnalités :**

-   Dashboard ;
-   AI Mentor Chat ;
-   Daily Finance Brief ;
-   Learning Center de base ;
-   My Progress de base ;
-   stockage des conversations ;
-   préférences utilisateur.

**Livrable :** première version utilisable par un groupe pilote.

### Phase 3 --- Intelligence financière et pédagogique

**Fonctionnalités :**

-   base de connaissances ;
-   RAG documentaire ;
-   Financial Calculation Engine ;
-   exercices adaptatifs ;
-   correction et suivi ;
-   recherche financière sourcée ;
-   amélioration de la qualité des réponses.

**Livrable :** version enrichie avec capacités pédagogiques et
analytiques.

### Phase 4 --- Analyse documentaire et fonctionnalités avancées

**Fonctionnalités :**

-   dépôt de documents ;
-   extraction de contenu ;
-   références de pages ;
-   rapports ;
-   Voice Mentor ;
-   Market Intelligence avancée ;
-   calendrier économique.

**Livrable :** version avancée destinée aux utilisateurs pilotes.

### Phase 5 --- Commercialisation

**Fonctionnalités :**

-   gestion des plans ;
-   quotas ;
-   abonnements ;
-   suivi de consommation ;
-   support utilisateur ;
-   monitoring ;
-   documentation publique ;
-   conditions d'utilisation et politique de confidentialité.

**Livrable :** version commerciale après validation technique, juridique
et opérationnelle.

------------------------------------------------------------------------

## 16. Priorisation du MVP

### Must Have --- indispensable

-   Telegram Mini App ;
-   authentification Telegram vérifiée côté serveur ;
-   backend sécurisé ;
-   PostgreSQL ;
-   AI Mentor Chat ;
-   mémoire conversationnelle ;
-   profil utilisateur ;
-   Dashboard ;
-   actualités sourcées et datées ;
-   Learning Center de base ;
-   logs et gestion des erreurs ;
-   isolation des utilisateurs.

### Should Have --- important

-   Learning Memory ;
-   exercices et corrections ;
-   progression ;
-   calculateurs FR/BFR/TN ;
-   recherche documentaire ;
-   Market Intelligence ;
-   préférences de notification.

### Could Have --- évolution

-   analyse avancée de PDF et Excel ;
-   Voice Mentor ;
-   VAN et TRI ;
-   rapports hebdomadaires ;
-   calendrier économique ;
-   Mini App avec tableaux de bord personnalisés plus avancés.

### Won't Have --- pas dans la première version

-   trading automatique ;
-   conseil d'investissement personnalisé ;
-   connexion bancaire ;
-   gestion de fonds ;
-   application native séparée.

------------------------------------------------------------------------

## 17. Risques et mesures de réduction

  -----------------------------------------------------------------------
  Risque                  Conséquence             Mesure
  ----------------------- ----------------------- -----------------------
  Données financières     Mauvaise interprétation Validation, horodatage
  incorrectes                                     et sources

  Hallucinations du       Perte de confiance      RAG, tests et réponses
  modèle                                          avec limites

  Coûts IA élevés         Modèle économique non   Quotas, cache et suivi
                          viable                  des coûts

  API externe             Fonctionnalités         Gestion des erreurs et
  indisponible            interrompues            sources alternatives
                                                  autorisées

  Conditions commerciales Risque juridique        Vérifier les licences
  non respectées                                  avant exploitation

  Fuite de données        Atteinte à la           Isolation, contrôle
                          confidentialité         d'accès et audit

  Workflow trop complexe  Maintenance difficile   Modules spécialisés et
                                                  documentation

  Réponses trop longues   Mauvaise expérience     Réponses structurées et
                                                  niveau de détail
                                                  configurable

  Dépendance à Telegram   Limitation de           Architecture
                          distribution            frontend/backend
                                                  indépendante du canal
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 18. Indicateurs de performance (KPI)

  -----------------------------------------------------------------------
  KPI                                 Définition
  ----------------------------------- -----------------------------------
  Answer Accuracy                     Taux de réponses correctes sur un
                                      jeu de tests vérifiés

  Source Coverage                     Part des réponses factuelles
                                      externes accompagnées de références

  Learning Improvement                Évolution des résultats aux
                                      évaluations

  Exercise Completion                 Taux d'exercices terminés

  User Retention                      Part des utilisateurs qui
                                      reviennent

  Active Users                        Utilisateurs actifs sur une période

  Response Time                       Temps de réponse moyen et
                                      percentiles

  Workflow Success Rate               Part des exécutions terminées sans
                                      erreur

  Cost per User                       Coût moyen par utilisateur

  Conversion Rate                     Part des utilisateurs qui passent à
                                      une offre payante
  -----------------------------------------------------------------------

Les définitions et périodes de mesure doivent être documentées pour
éviter les interprétations différentes.

------------------------------------------------------------------------

## 19. Organisation du projet et livrables

### Livrables techniques

-   dépôt Git ;
-   code frontend ;
-   code backend ;
-   exports n8n versionnés ;
-   migrations SQL ;
-   documentation API ;
-   documentation des workflows ;
-   configuration des environnements ;
-   tests unitaires et d'intégration ;
-   documentation de déploiement ;
-   politique de sauvegarde et de restauration.

### Environnements

Prévoir au minimum :

-   **Development :** développement local ;
-   **Staging :** tests avant publication ;
-   **Production :** service utilisé par les clients.

Les secrets et bases de données doivent être séparés entre les
environnements.

### Versionnement

-   utiliser Git ;
-   documenter les changements ;
-   versionner les workflows n8n ;
-   ne jamais publier les fichiers `.env` ;
-   utiliser des branches ou pull requests pour les changements
    importants ;
-   conserver une version stable avant chaque mise à jour majeure.

------------------------------------------------------------------------

## 20. Décisions restant à confirmer

Les points suivants doivent être décidés pendant l'audit et la
conception :

1.  fournisseur du modèle IA principal ;
2.  fournisseur de transcription et synthèse vocale ;
3.  API financières définitives ;
4.  fournisseur d'actualités ;
5.  autorisation et conditions d'utilisation commerciale des données
    Reddit ;
6.  hébergement de n8n, du backend et de PostgreSQL ;
7.  solution de stockage documentaire ;
8.  choix éventuel d'une base vectorielle ;
9.  tarifs et limites des offres ;
10. politique de conservation des conversations et documents ;
11. identité visuelle définitive ;
12. langues disponibles au lancement.

------------------------------------------------------------------------

## 21. Documentation technique officielle

-   Telegram Mini Apps : https://core.telegram.org/bots/webapps
-   Telegram Bot API : https://core.telegram.org/bots/api
-   n8n Documentation : https://docs.n8n.io/
-   PostgreSQL Documentation : https://www.postgresql.org/docs/
-   React Documentation : https://react.dev/
-   Vite Documentation : https://vite.dev/guide/
-   Express Documentation : https://expressjs.com/
-   TypeScript Documentation : https://www.typescriptlang.org/docs/
-   Reddit Developer Terms :
    https://redditinc.com/policies/data-api-terms

------------------------------------------------------------------------

## 22. Conclusion

Mentor Finance a pour ambition de devenir une plateforme intelligente
qui réunit apprentissage financier, veille économique, recherche et
analyse.

La stratégie recommandée est de conserver n8n comme moteur
d'automatisation, de construire une Telegram Mini App comme interface,
d'ajouter un backend sécurisé et de structurer les données dans
PostgreSQL.

Le développement doit commencer par un audit de l'existant, puis par la
construction d'un MVP fiable. Les fonctionnalités avancées et la
commercialisation ne doivent être ajoutées qu'après validation de la
qualité, de la sécurité, des coûts et des droits d'utilisation des
sources.

**Principe directeur : construire un produit utile, vérifiable, évolutif
et commercialement viable --- plutôt qu'accumuler des agents et des
fonctionnalités sans objectif mesurable.**
