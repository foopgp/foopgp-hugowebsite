---
title: "2026 S49 Rapport Hebdomadaire"
lang: fr
date: 2026-12-01T21:00:00+01:00
draft: false
bg_image: "images/backgrounds/puzzle.jpg"
description : "Compte rendu du conseil du Mardi soir"
image: "images/banner/foopgp+dji+djibian.png"
type: "meeting"
---

**Attention : pas de visio le mardi 8 décembre prochain, pour cause de déplacement d'au moins Éric et Jean-Jacques sur Paris.**


***Présents : Eric L, Aveline G, Laurent C, Jean-Jacques B.***

### Ordre du jour prochaine visio mardi 15 décembre 2026 à 21h sur NextCloud : <https://cloud.foopgp.org/call/yfomgu8q>

*Note : Si problème, on se retrouve sur notre salon JITSI : [https://meet.jit.si/foopgp](https://meet.jit.si/foopgp).*

- Points habituels : (revue de presse + déplacements + revue des travaux réalisés, en cours, ou à prévoir **pour l’association**).
- Retour sur **OSXP Paris** des 9 et 10 décembre.

### Ordres du soir (mardi 1er décembre)

- Points habituels : (revue de presse + déplacements et actions réalisés, en cours, ou à prévoir).
- **Djibian** : une nouvelle image d’installation, à essayer : <https://iso.foopgp.org/djibian/test/>
- **OSXP Paris** les 9 et 10 décembre : qui y va, et quand.

### Stingynalty

Pour décembre : ***stingynalty = 1.16140008289534578844***

**Simulateur de cotisation initiale** (2 dimensions) → <https://foopgp.org/djis-simulator/?lang=fr>

**Graphique en 3 dimensions** → <https://www.math3d.org/xzuclzIbuZ>

*Rappel :* si vous avez déjà cotisé, il faut appliquer la formule :

> **jₙ = log₂( (dₙ+dₜ) + 1 ) / *stingynaltyₙ* – jₜ**

Confer [règlement intérieur](https://foopgp.org/fr/about/rules-of-procedures/).

#### Chiffres de l’association

*Les paiements HelloAsso de novembre sont tirés directement de HelloAsso.*

*Depuis la création de l’association le 3 avril 2023 : **117 cotisations, 67 514,81 €**, versées depuis 68 adresses courriel (une même personne peut en avoir plusieurs).*

*Parmi les cotisants, **22 sont certifiés** dans la Toile de Confiance : **75 % des euros** y sont adossés. Ces 22 identités totalisent 50 cotisations, 50 777,07 € et **165,584838 Ɉ** à créer.*

*Ces chiffres sont en train d’être automatisés avec le développement de **beedjis** ([https://beedjis.foopgp.org/](https://beedjis.foopgp.org/)).*

***Seuls les adhérents dont l’identité PGP ID est certifiée  par la Toile de Confiance voient leurs djis effectivement créés et  utilisables.***

*Aux adhérents pas encore certifiés : venez nous rencontrer lors  d’un de nos prochains ateliers pour finaliser la certification de votre  identité, débloquer la création de vos djis et pouvoir les échanger au  sein de l’association.*

### Revue de presse

- Claude cherche à casser le RSA-2048 : <https://www.journaldugeek.com/2026/12/01/claude-na-pas-casse-le-chiffrement-rsa-2048-voici-ce-quanthropic-a-reellement-decouvert>
- Certains modèles d’IA sont jugés trop puissant pour être lancés sans risque : <https://www.lesnumeriques.com/intelligence-artificielle/openai-et-anthropic-pourquoi-leurs-futurs-modeles-d-ia-inquietent-leurs-propres-employes-n268513.html>
- Anthropic permet désormais à Claude de valider son propre code : les développeurs vont-ils devenir inutiles ? <https://www.lesnumeriques.com/intelligence-artificielle/anthropic-permet-desormais-a-claude-de-valider-son-propre-code-les-developpeurs-vont-ils-devenir-inutiles-n268405.html>
- Les cyberattaques continuent : <https://www.journaldugeek.com/2026/12/01/cyberattaque-2-milliards-de-mots-de-passe-voles-mauvaise-nouvelle-si-vous-habitez-en-france>

### Au cœur de la réunion

- Aveline pourrait venir nous rejoindre au Salon de l’Open Source Experience à Paris
- Préparation du Salon : liste des entreprises et personnes à y rencontrer
- Essayer la nouvelle ISO djibian : <https://iso.foopgp.org/djibian/test/>
- Laurent et Eric sont d’accord pour être validateurs dans le bloc 0 pour le bloc 1 de beedjis
- Il nous faudra imprimer des cartes de visite pour Paris. Du coup JJ a montré à  2ric la fonctionnalité qui les génère dans foodjis sur PC.

### Production de la semaine (24 novembre — 1er décembre)

- **foodjis sort en version 1.9.0**, sur le Google store et sur <https://foodjis.foopgp.org/> :
  - une clé de sécurité peut aussi se **brancher en USB** ; une clé déjà branchée sert directement ;
  - une clé qui doit être touchée le dit : la toucher quand elle clignote ;
  - foodjis s’installe aussi sur un appareil sans NFC, une **tablette** par exemple ;
  - d’autres applications, comme beedjis, peuvent ouvrir l’export de vos notes de crédibilité.
- **foomms sort en version 1.4.8**, sur le Google store et sur <https://foomms.foopgp.org/> :
  - « Colorisation des bulles » : un curseur atténue les bulles ou les colore davantage ;
  - la configuration devient une page principale, comme « Mon profil » ;
  - le thème sombre prend le fond de foodjis ;
  - la demande d’entrée de foomms+ dans F-Droid est rouverte : l’application a déjà des utilisateurs, dont certains la réclament sur F-Droid.
- **beedjis-dev 0.0.3**, sur <https://beedjis.foopgp.org/> (Android, hors magasin) :
  - une page d’accueil ;
  - une page qui montre **la chaîne des djis** : ses blocs, les visages de ses référents, validateurs et greffiers, et ce que chacun peut y faire ;
  - la recherche par adresses courriel devient un filtre du journal public des cotisations.
- **Djibian** (<https://djibian.foopgp.org/>) :
  - **foodjis pour PC sort en version 2.3.0** : il s’appuie désormais sur pgpid pour toutes ses opérations PGP, et prend le nouveau visage de foodjis ;
  - **pgpid sort en version 0.1.2** ;
  - le serveur de construction a été réinstallé ; il garde désormais le dernier journal de chaque construction, et conserve la version précédente de chaque paquet pour pouvoir revenir en arrière ;
  - une nouvelle image d’installation de test, **Djibian 2026.12.01-test**, sur <https://iso.foopgp.org/djibian/test/>.
- **Comptabilité €** : la reprise des paiements HelloAsso ne réécrit plus que les mois demandés, et garde les corrections faites à la main.

### TODO — Tâches à faire

Liste non-exhaustive des tâches à réaliser ou chantiers en cours :

- **beedjis** & **Comptabilité Ɉ** — tâche prioritaire en cours. (Drafts des Innovations et concepts sous-jacents : [ici](https://foopgp.org/documents/en/).)
- **Comptabilité €** ([dépôt](https://codeberg.org/foopgp/foopgp-cashflow) git non-public) — automatiser la chaîne HelloAsso : les paiements se reprennent désormais par l’API de HelloAsso (de septembre à novembre), sans écraser les corrections faites à la main ; reste à la faire tourner seule, au plus près du temps réel, et à remercier automatiquement.
- **Outil en ligne de commande pgpid** — Une complète revue de code est necessaie avant toute présentation à une communauté extérieure (Debian, LibrePGP).
- **Serveur de certificats** ([onak-foopgp](https://codeberg.org/foopgp/onak) → <https://keys.foopgp.org/>) — durcissement et redondance.
- **Adresses de courriel** — publier les clés de `*@foopgp.org` par le mécanisme standard de découverte (WKD).
- **Messagerie foomms** — L’édition **foomms+**, qui glisse l’historique des appels entre les messages (le magasin Google ne l’autorise pas à une messagerie), a été refusée par F-Droid faute de trois mois d’existence ; la demande est rouverte, en faisant valoir que l’application a déjà des utilisateurs et est déjà sur le Play Store.
- **foodjis pour PC** — Le refaire plus sobre, avec les leçons de foodjis-android : moins de dépendances, une construction plus légère et plus rapide.
- **bl-djibian** — Reprendre la bibliothèque GNU/Linux bl-djibian qui crée et gèrent les comptes Unix à partir des certificats PGP ID : trois fonctions, dont une à refaire entièrement. Elle aura son propre paquet.
- **Infrastructure (build)** — Migrer la chaîne de construction sur un serveur à jour et avec suffisament de mémoire vive, puis mettre nos serveurs en redondance, afin qu’une panne de l’un ne coupe rien. La machine de construction, réinstallée, construit désormais tous nos paquets, mais lentement : foodjis pour PC y demande près d’une heure.
- **Djibian** (la plupart de [nos dépôts git](https://codeberg.org/djibian)) — Maintenance continue : prise en compte des retours utilisateur, présélection de logiciels pertinents, pré-configuration des logiciels que nous mettons en avant (eg: xfce, evolution, thunderbird, …), etc.

### Agenda

- 9 et 10 décembre 2026 : [OSXP Paris — Porte de Versailles](https://www.opensource-experience.com/)
- 27 février 2027, à Échirolles : <https://alposs.fr/>
- [… agenda du libre](https://www.agendadulibre.org)
