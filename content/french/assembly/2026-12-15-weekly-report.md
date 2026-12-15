---
title: "2026 S51 Rapport Hebdomadaire"
lang: fr
date: 2026-12-15T21:00:00+01:00
draft: true
bg_image: "images/backgrounds/puzzle.jpg"
description : "Compte rendu du conseil du Mardi soir"
image: "images/banner/foopgp+dji+djibian.png"
type: "meeting"
---

***Présents : [À COMPLÉTER — JJB].***

### Ordre du jour prochaine visio mardi [À COMPLÉTER — JJB : 22 décembre, ou pause des fêtes ?] à 21h sur NextCloud : <https://cloud.foopgp.org/call/yfomgu8q>

*Note : Si problème, on se retrouve sur notre salon JITSI : [https://meet.jit.si/foopgp](https://meet.jit.si/foopgp).*

- Points habituels : (revue de presse + déplacements + revue des travaux réalisés, en cours, ou à prévoir **pour l’association**).

### Ordres du soir (mardi 15 décembre)

- Points habituels : (revue de presse + déplacements et actions réalisés, en cours, ou à prévoir).
- Retour sur **OSXP Paris** des 9 et 10 décembre.

### Stingynalty

Pour décembre : ***stingynalty = 1.16140008289534578844***

**Simulateur de cotisation initiale** (2 dimensions) → <https://foopgp.org/djis-simulator/?lang=fr>

**Graphique en 3 dimensions** → <https://www.math3d.org/xzuclzIbuZ>

*Rappel :* si vous avez déjà cotisé, il faut appliquer la formule :

> **jₙ = log₂( (dₙ+dₜ) + 1 ) / *stingynaltyₙ* – jₜ**

Confer [règlement intérieur](https://foopgp.org/fr/about/rules-of-procedures/).

#### Chiffres de l’association

| | Entités | € | Ɉ |
|---|---:|---:|---:|
| Certifiés (u4) | 22 identités (24 adresses) | 50 777,07 € | 165,584838 Ɉ à créer |
| Non certifiés | 44 adresses | 16 737,74 € | — |
| **Total** | **68 adresses courriel** | **67 514,81 €** | **165,584838 Ɉ** à créer |

*Le journal des cotisations va jusqu’au 30 novembre 2026 : les paiements de décembre n’ont pas encore été relevés.*

*Depuis la création de l’association le 3 avril 2023 : **117 cotisations, 67 514,81 €**, versées depuis 68 adresses courriel (une même personne peut en avoir plusieurs).*

*Parmi les cotisants, **22 sont certifiés** dans la Toile de Confiance : **75 % des euros** y sont adossés. Ces 22 identités totalisent 50 cotisations, 50 777,07 € et **165,584838 Ɉ** à créer.*

*Ces chiffres sont en train d’être automatisés avec le développement de **beedjis** ([https://beedjis.foopgp.org/](https://beedjis.foopgp.org/)).*

***Seuls les adhérents dont l’identité PGP ID est certifiée  par la Toile de Confiance voient leurs djis effectivement créés et  utilisables.***

*Aux adhérents pas encore certifiés : venez nous rencontrer lors  d’un de nos prochains ateliers pour finaliser la certification de votre  identité, débloquer la création de vos djis et pouvoir les échanger au  sein de l’association.*

### Revue de presse

- [À COMPLÉTER — JJB]

### Au cœur de la réunion

- [À COMPLÉTER — JJB : retour sur OSXP Paris]

### Production des deux semaines (1er — 15 décembre)

- **L’identifiant d’entité (eid) se lit désormais dans une identité dédiée du certificat**, et plus au milieu du nom : foodjis, pgpid et les bash-libs ont changé ensemble, et le brouillon de spécification [draft-foopgp-openpgp-vcard-01](https://foopgp.org/documents/en/draft-foopgp-openpgp-vcard-01.txt) l’écrit. Un certificat à l’ancien format se met à jour **en un geste** depuis foodjis (voir ci-dessous).
- **foodjis sort en version 1.9.4**, sur le Google store et sur <https://foodjis.foopgp.org/> :
  - la page « Dernière clé connectée » juge à part l’identité et la clé de sécurité, chacune avec son action : **« Passer au format PGP ID »** inscrit l’identifiant d’entité (repris de l’ancienne identité, de la clé, ou établi par les pages de l’étape I) ; **« Configurer pour PGP ID »** écrit sur la clé ce qui lui manque ;
  - les clés de sécurité **RSA et NIST** signent, déchiffrent et ouvrent des sessions SSH ; jusqu’ici, seules les clés Ed25519 y parvenaient ;
  - prolonger une sous-clé la prolonge vraiment (pour une sous-clé déjà prolongée, il suffit de recommencer) ;
  - une signature faite par une clé expirée n’est plus dite cassée : foodjis dit qui a signé, et que son certificat a expiré ;
  - rafraîchir un certificat montre ses **nouvelles certifications**, même celles d’inconnus : touchez-en une pour aller chercher son certificat ;
  - sur une fiche, le chevron ‹ ou un glisser vers la droite ramène à la liste ; un appui long copie une valeur ;
  - la date d’expiration d’un certificat peut aussi être rapprochée ;
  - trois serveurs de certificats au plus, au lieu de cinq.
- **foomms sort en version 1.4.9**, sur le Google store et sur <https://foomms.foopgp.org/> :
  - un message signé par une clé expirée dit qui l’a signé, et que sa clé a expiré ;
  - « ⚿ Refermer ce message » referme un message ouvert ;
  - quand un correspondant signe avec un autre certificat, foomms propose de nouveau de le reconnaître, et va chercher ce certificat sur les serveurs ;
  - la recette de **foomms+** pour F-Droid suit la version 1.4.9 ; la demande d’entrée attend toujours la réponse de F-Droid.
- **foocks, notre nouveau serveur de certificats**, est presque prêt à remplacer celui de <https://keys.foopgp.org/> (onak-foopgp). Écrit depuis le 3 décembre, il en est à la **version 0.0.7**, à l’essai sur un serveur de test ; son code est public : <https://github.com/foopgp/foocks>.
  - il vérifie chaque signature, et ne garde un certificat que tant que des certifications le relient à la toile de confiance : pas de certificats empoisonnés ni impossibles à effacer, comme sur les anciens serveurs publics ;
  - on y cherche un certificat par adresse courriel, par **nom exact**, ou par une partie de l’**identifiant d’entité** ;
  - jusqu’à **100 certificats en une seule demande**, ce qui accélère le rafraîchissement d’un trousseau ;
  - il sert lui-même ses pages : la recherche, la carte de visite tirée d’un certificat, les générateurs d’identifiant d’entité, et une **FAQ** qui explique PGP ID ;
  - [À COMPLÉTER — JJB : date de la bascule de keys.foopgp.org vers foocks]
- **foopgp.org** : près d’une centaine de **liens morts réparés** — liens internes, ancres, et liens vers des sites disparus remplacés par leur nouvelle adresse ou par une copie d’archive datée.
- [À COMPLÉTER — JJB : keys.foopgp.org (onak 0.6.5.foopgp19, 3 décembre) signale désormais aux administrateurs une adresse courriel revendiquée par deux identités différentes — déployé ? à mentionner ?]

### TODO — Tâches à faire

Liste non-exhaustive des tâches à réaliser ou chantiers en cours :

- **beedjis** & **Comptabilité Ɉ** — tâche prioritaire en cours. (Drafts des Innovations et concepts sous-jacents : [ici](https://foopgp.org/documents/en/).)
- **Comptabilité €** ([dépôt](https://codeberg.org/foopgp/foopgp-cashflow) git non-public) — automatiser la chaîne HelloAsso : les paiements se reprennent désormais par l’API de HelloAsso (de septembre à novembre), sans écraser les corrections faites à la main ; reste à la faire tourner seule, au plus près du temps réel, et à remercier automatiquement.
- **Outil en ligne de commande pgpid** — Une complète revue de code est necessaie avant toute présentation à une communauté extérieure (Debian, LibrePGP).
- **Serveur de certificats** (<https://keys.foopgp.org/>) — remplacer [onak-foopgp](https://codeberg.org/foopgp/onak) par [foocks](https://github.com/foopgp/foocks), désormais proche ; puis durcissement et redondance.
- **Adresses de courriel** — publier les clés de `*@foopgp.org` par le mécanisme standard de découverte (WKD).
- **Messagerie foomms** — L’édition **foomms+**, qui glisse l’historique des appels entre les messages (le magasin Google ne l’autorise pas à une messagerie), a été refusée par F-Droid faute de trois mois d’existence ; la demande est rouverte, en faisant valoir que l’application a déjà des utilisateurs et est déjà sur le Play Store.
- **foodjis pour PC** — Le refaire plus sobre, avec les leçons de foodjis-android : moins de dépendances, une construction plus légère et plus rapide.
- **bl-djibian** — Reprendre la bibliothèque GNU/Linux bl-djibian qui crée et gèrent les comptes Unix à partir des certificats PGP ID : trois fonctions, dont une à refaire entièrement. Elle aura son propre paquet.
- **Infrastructure (build)** — Migrer la chaîne de construction sur un serveur à jour et avec suffisament de mémoire vive, puis mettre nos serveurs en redondance, afin qu’une panne de l’un ne coupe rien. La machine de construction, réinstallée, construit désormais tous nos paquets, mais lentement : foodjis pour PC y demande près d’une heure.
- **Djibian** (la plupart de [nos dépôts git](https://codeberg.org/djibian)) — Maintenance continue : prise en compte des retours utilisateur, présélection de logiciels pertinents, pré-configuration des logiciels que nous mettons en avant (eg: xfce, evolution, thunderbird, …), etc.

### Agenda

- 27 février 2027, à Échirolles : <https://alposs.fr/>
- [… agenda du libre](https://www.agendadulibre.org)
