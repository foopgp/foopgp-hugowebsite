---
title: "2026 S47 Rapport Hebdomadaire"
lang: fr
date: 2026-11-17T21:00:00+01:00
draft: false
bg_image: "images/backgrounds/puzzle.jpg"
description : "Compte rendu du conseil du Mardi soir"
image: "images/banner/foopgp+dji+djibian.png"
type: "meeting"
---

***Présents : Éric L., Laurent C., Jean-Jacques B.***

### Ordre du jour prochaine visio mardi 24 novembre 2026 à 21h sur NextCloud : <https://cloud.foopgp.org/call/yfomgu8q>

*Note : Si problème, on se retrouve sur notre salon JITSI : [https://meet.jit.si/foopgp](https://meet.jit.si/foopgp) .*

- Points habituels : (revue de presse + déplacements + revue des travaux réalisés, en cours, ou à prévoir **pour l’association**).

### Ordres du soir (mardi 17 novembre)

- Points habituels : (revue de presse + déplacements et actions réalisés, en cours, ou à prévoir).
- Retour sur le **Forum de l’innovation à Tallard** du jeudi 12 novembre.
- Les **argumentaires** pour les commerciaux et formateurs : entreprises, métiers du juridique, jeune public.

### Stingynalty

Pour novembre : ***stingynalty = 1.15562197303019481437***

**Simulateur de cotisation initiale** (2 dimensions) → <https://foopgp.org/djis-simulator/?lang=fr> 

**Graphique en 3 dimensions** → <https://www.math3d.org/xzuclzIbuZ> 

*Rappel :* si vous avez déjà cotisé, il faut appliquer la formule :

> **jₙ = log₂( (dₙ+dₜ) + 1 ) / *stingynaltyₙ* – jₜ**

Confer [règlement intérieur](https://foopgp.org/fr/about/rules-of-procedures/) .

#### Chiffres de l’association

*Chiffres inchangés depuis le compte rendu précédent : le journal des cotisations s’arrête toujours au 7 août 2026.*

*Depuis la création de l’association le 3 avril 2023 : **106 cotisations, 66 588,68 €, 58 cotisants**.*

*Parmi eux, **22 cotisants sont certifiés** dans la Toile de Confiance : **71 % des euros** y sont adossés, mais seulement **38 % des cotisants**  — l’écart tient aux plus grosses contributions, qui viennent de  personnes déjà certifiées. Ces 22 identités totalisent 52 cotisations,  47 253,05 € et **162,721425 Ɉ créés**.*

***Seuls les adhérents dont l’identité PGP ID est certifiée  par la Toile de Confiance voient leurs djis effectivement créés et  utilisables.***

*Aux adhérents pas encore certifiés : venez nous rencontrer lors  d’un de nos prochains ateliers pour finaliser la certification de votre  identité, débloquer la création de vos djis et pouvoir les échanger au  sein de l’association.*

### Revue de presse

*Pas de revue de presse cette semaine*

### Au cœur de la réunion

- Notre NextCloud (cloud.foopgp.org) ; Maj du logiciel et de nos comptes.
- Tests  de groupes foomms : Aveline  
- Très bon contact avec Raoul Delpech : <https://souverainete-avocats.fr/?ref=libre>
- Gabriel Ananda a fait un guide pour foomms : <https://guide.gabriel-ananda.org/fiche/68-chiffrez-vos-sms-avec-foomms-et-foodjis>

###  Production de la semaine (10 — 17 novembre)

- **foomms sort en version 1.4.6**, sur <https://foomms.foopgp.org/> et sur le Google store, qui ne met plus que quelques minutes à valider une version. Depuis la 1.4.1 :
  - dans un groupe, un appui sur le visage d’un membre propose de **converser individuellement** avec lui ;
  - un groupe mis en sourdine se reconnaît, même sans nom ;
  - dans la recherche de contacts, un appui ouvre directement le menu du contact ;
  - **tant que « Mon profil » n’est pas défini**, foomms s’ouvre dessus et montre comment relier sa fiche ;
  - **bloquer un expéditeur**, même désigné par un nom, depuis le menu de sa conversation ;
  - une photo, une vidéo ou un son se vérifient avant l’envoi ;
  - **tout sauvegarder**, en un fichier ou un par conversation, et restaurer plusieurs sauvegardes d’un coup ;
  - dans « Détails du message », un appui sur un destinataire ou sur le signataire ouvre un menu pour afficher, chercher ou copier son certificat ;
  - la demande de clé de sécurité et la liste des certificats de foodjis s’affichent enfin sur les téléphones **Android 14** qui les bloquaient — vérifié chez des utilisateurs ;
  - un message lu quitte aussitôt les notifications, et les messages vocaux ne passent plus pour des vidéos.
- **foomms+ est proposée à F-Droid**, le magasin d’applications libres : l’édition qui glisse les appels entre les messages. Elle y attend sa relecture.
- **foodjis sort en version 1.8.1**, sur <https://foodjis.foopgp.org/> et le Google store :
  - sur la page « Chiffrer / Déchiffrer », une photo, une vidéo ou un son déchiffrés **se regardent ou s’écoutent sur place**, avant d’être partagés ou enregistrés ;
  - « Configurer une clé » commence directement par la clé de sécurité ; une clé déjà remplie se consulte d’un bouton, et l’écran du scan des feuillets ne peut plus être capturé ni partagé ;
  - dans la sélection des certificats, « Tous » et « Aucun ».

### TODO — Tâches à faire

Liste non-exhaustive des tâches à réaliser ou chantiers en cours :

- **Comptabilité €** ([dépôt](https://codeberg.org/foopgp/foopgp-cashflow) git non-public) — automatiser la chaîne HelloAsso : se rapprocher du temps réel plutôt que d’une reprise manuelle, et remercier automatiquement. L’essentiel est écrit et testé depuis juin ; ce qui manque est une mise en service.
- **Comptabilité Ɉ** — publier les deux certifications en attente, puis faire passer le registre au format courant : l’outil de promotion ne lit plus la version dans laquelle il est écrit. Finaliser par ailleurs [les innovations et concepts sous-jacents](https://foopgp.org/documents/en/) , comme celui d’**arbres universels d’entités** ([spécifications](https://foopgp.org/documents/en/draft-foopgp-uetree-00.txt) et [code](https://codeberg.org/foopgp/bash-libs/src/branch/main/bin/bl-uetree) ). Et démarrer le frontend (dépôt et paquet à créer).
- **Bibliothèque d’identité pgpid** — les neuf catalogues de traduction sont désormais complets ; restent quelques points de forme dans le paquet avant de la présenter à une communauté extérieure (Debian, LibrePGP).
- **Serveur de certificats** ([onak-foopgp](https://codeberg.org/foopgp/onak) → <https://keys.foopgp.org/> ) — durcissement et redondance.
- **Adresses de courriel** — publier les clés de `*@foopgp.org` par le mécanisme standard de découverte (WKD).
- **Messagerie foomms** — éprouver les **groupes MMS** avec de vrais groupes, et foomms sur d’autres téléphones que les nôtres. L’édition **foomms+**, qui glisse l’historique des appels entre les messages (le magasin Google ne l’autorise pas à une messagerie), est proposée à F-Droid : attendre sa relecture.
- **Bibliothèque système** — reprendre la bibliothèque bl-djibian qui crée les comptes sur les postes : trois fonctions, dont une à refaire entièrement. Elle aura son propre paquet.
- **Infrastructure** — migrer la chaîne de construction sur un serveur à jour, puis mettre nos deux serveurs en redondance, afin qu’une panne de l’un ne coupe rien. La machine de construction actuelle n’a plus assez de mémoire pour la dernière version de l’assistant.
- **Djibian** (la plupart de [nos dépôts git](https://codeberg.org/djibian) ) — Maintenance continue : prise en compte des retours utilisateur, présélection de logiciels pertinents, pré-configuration des logiciels que nous mettons en avant (eg: xfce, evolution, thunderbird, …), etc.

### Agenda

- 9 et 10 décembre 2026 : [OSXP Paris — Porte de Versailles](https://www.opensource-experience.com/)
- 27 février 2027, à Échirolles : <https://alposs.fr/>
- [… agenda du libre](https://www.agendadulibre.org)
