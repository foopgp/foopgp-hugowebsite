---
title: "2026 S48 Rapport Hebdomadaire"
lang: fr
date: 2026-11-24T21:00:00+01:00
draft: true
bg_image: "images/backgrounds/puzzle.jpg"
description : "Compte rendu du conseil du Mardi soir"
image: "images/banner/foopgp+dji+djibian.png"
type: "meeting"
---

***Présents :*** *…*

### Ordre du jour prochaine visio mardi 1er décembre 2026 à 21h sur NextCloud : <https://cloud.foopgp.org/call/yfomgu8q>

*Note : Si problème, on se retrouve sur notre salon JITSI : [https://meet.jit.si/foopgp](https://meet.jit.si/foopgp).*

- Points habituels : (revue de presse + déplacements + revue des travaux réalisés, en cours, ou à prévoir **pour l’association**).

### Ordres du soir (mardi 24 novembre)

- Points habituels : (revue de presse + déplacements et actions réalisés, en cours, ou à prévoir).
- **beedjis**, l'application qui montre les cotisations et les djis : première version d'essai.
- Relecture du compte rendu du 17 novembre.

### Stingynalty

Pour novembre : ***stingynalty = 1.15562197303019481437***

**Simulateur de cotisation initiale** (2 dimensions) → <https://foopgp.org/djis-simulator/?lang=fr>

**Graphique en 3 dimensions** → <https://www.math3d.org/xzuclzIbuZ>

*Rappel :* si vous avez déjà cotisé, il faut appliquer la formule :

> **jₙ = log₂( (dₙ+dₜ) + 1 ) / *stingynaltyₙ* – jₜ**

Confer [règlement intérieur](https://foopgp.org/fr/about/rules-of-procedures/).

#### Chiffres de l’association

*Le journal des cotisations va désormais jusqu’au 31 octobre 2026 : les paiements HelloAsso de septembre et d’octobre sont tirés directement de HelloAsso, sans reprise manuelle.*

*Depuis la création de l’association le 3 avril 2023 : **113 cotisations, 67 104,51 €**, versées depuis 65 adresses courriel (une même personne peut en avoir plusieurs).*

*Parmi les cotisants, **22 sont certifiés** dans la Toile de Confiance : **76 % des euros** y sont adossés. Ces 22 identités totalisent 50 cotisations, 50 777,07 € et **165,584838 Ɉ** à créer.*

*Ces chiffres sont en train d’être automatisés avec le développement de **beedjis** (<https://beedjis.foopgp.org/>) : sa première version d’essai montre déjà le journal public des cotisations, leurs totaux par année et le nombre de certificats certifiés ; elle montrera bientôt l’ensemble des chiffres.*

***Seuls les adhérents dont l’identité PGP ID est certifiée par la Toile de Confiance voient leurs djis effectivement créés et utilisables.***

*Aux adhérents pas encore certifiés : venez nous rencontrer lors d’un de nos prochains ateliers pour finaliser la certification de votre identité, débloquer la création de vos djis et pouvoir les échanger au sein de l’association.*

### Revue de presse

- …

### Au cœur de la réunion

- …

### Production de la semaine (17 — 24 novembre)

- **beedjis-dev 0.0.2**, première version d’essai de l’application des djis, sur <https://beedjis.foopgp.org/> (Android, hors magasin) :
  - saisir une ou plusieurs adresses courriel, les prendre dans son certificat configuré dans foodjis, ou les lire sur une clé de sécurité NFC ;
  - retrouver les cotisations correspondantes dans le **journal public des cotisations**, où chaque cotisation n’apparaît que par sa date, une adresse courriel anonymisée et son montant ;
  - les totaux par année.
- **La chaîne des djis** prend forme : un registre public, signé, où chaque bloc doit être approuvé par plusieurs validateurs avant de compter. Trois rôles distincts : les référents prêtent leurs notes de crédibilité, les validateurs approuvent, les greffiers proposent. Le premier bloc qui porte le journal attend ses approbations.
- **foodjis sort en versions 1.8.2 puis 1.8.3**, sur le Google store, et la 1.8.3 sur <https://foodjis.foopgp.org/> :
  - la confiance *partielle* compte désormais pour 40 : il en faut trois pour valider un certificat, comme dans GnuPG ;
  - les **notes de crédibilité** se règlent avec un curseur, et s’exportent signées, pour être partagées ;
  - certifier une identité propose d’emblée une crédibilité partielle ;
  - une nouvelle icône, aux yeux de beedjis ;
  - d’autres applications, comme beedjis, peuvent demander à foodjis de lire une clé de sécurité.
- **foomms sort en version 1.4.7**, sur <https://foomms.foopgp.org/> et le Google store ; foomms+ 1.4.7 est proposée à F-Droid :
  - dans une conversation à un seul numéro, le bouton d’appel est à portée de main ;
  - « Tout supprimer » dans la fenêtre des messages non lus ;
  - foodjis est trouvé sur les tout derniers Android ;
  - une réponse à une citation plus étroite n’est plus coupée.

### TODO — Tâches à faire

Liste non-exhaustive des tâches à réaliser ou chantiers en cours :

- **Comptabilité €** ([dépôt](https://codeberg.org/foopgp/foopgp-cashflow) git non-public) — automatiser la chaîne HelloAsso : les paiements se reprennent désormais par l’API de HelloAsso (septembre et octobre) ; reste à la faire tourner seule, au plus près du temps réel, et à remercier automatiquement.
- **Comptabilité Ɉ** — publier les deux certifications en attente, puis faire passer le registre au format courant : l’outil de promotion ne lit plus la version dans laquelle il est écrit. Finaliser par ailleurs [les innovations et concepts sous-jacents](https://foopgp.org/documents/en/), comme celui d’**arbres universels d’entités** ([spécifications](https://foopgp.org/documents/en/draft-foopgp-uetree-00.txt) et [code](https://codeberg.org/foopgp/bash-libs/src/branch/main/bin/bl-uetree)). Et démarrer le frontend (dépôt et paquet à créer).
- **beedjis** — publier le journal public jusqu’à octobre dans la chaîne des djis, puis le journal interne : les djis que chaque adhérent certifié peut créer, et les chiffres complets de l’association.
- **Bibliothèque d’identité pgpid** — les neuf catalogues de traduction sont désormais complets ; restent quelques points de forme dans le paquet avant de la présenter à une communauté extérieure (Debian, LibrePGP).
- **Serveur de certificats** ([onak-foopgp](https://codeberg.org/foopgp/onak) → <https://keys.foopgp.org/>) — durcissement et redondance.
- **Adresses de courriel** — publier les clés de `*@foopgp.org` par le mécanisme standard de découverte (WKD).
- **Messagerie foomms** — éprouver les **groupes MMS** avec de vrais groupes, et foomms sur d’autres téléphones que les nôtres. L’édition **foomms+**, qui glisse l’historique des appels entre les messages (le magasin Google ne l’autorise pas à une messagerie), est proposée à F-Droid : attendre sa relecture.
- **Bibliothèque système** — reprendre la bibliothèque bl-djibian qui crée les comptes sur les postes : trois fonctions, dont une à refaire entièrement. Elle aura son propre paquet.
- **Infrastructure** — migrer la chaîne de construction sur un serveur à jour, puis mettre nos deux serveurs en redondance, afin qu’une panne de l’un ne coupe rien. La machine de construction actuelle n’a plus assez de mémoire pour la dernière version de l’assistant.
- **Djibian** (la plupart de [nos dépôts git](https://codeberg.org/djibian)) — Maintenance continue : prise en compte des retours utilisateur, présélection de logiciels pertinents, pré-configuration des logiciels que nous mettons en avant (eg: xfce, evolution, thunderbird, …), etc.

### Agenda

- 9 et 10 décembre 2026 : [OSXP Paris — Porte de Versailles](https://www.opensource-experience.com/)
- 27 février 2027, à Échirolles : <https://alposs.fr/>
- [… agenda du libre](https://www.agendadulibre.org)
