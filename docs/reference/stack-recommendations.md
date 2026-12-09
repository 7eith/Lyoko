---
title: Ajouts recommandés au stack
description: Services, plugins et outils à considérer pour compléter l'infrastructure Lyoko.
tags:
  - stack
  - veille
  - médias
---

# Ajouts recommandés au stack

Des idées pour faire évoluer Lyoko, vérifiées par rapport aux projets actuels en
**octobre 2026**. Rien ici n'est installé : c'est une liste de courses. Les
éléments marqués ⭐ sont les priorités.

> **Note :** Jellyseerr et Overseerr ont fusionné en un seul projet appelé
> **[Seerr](https://seerr.dev)** en février 2026. Déploie Seerr, pas Jellyseerr.

## Conteneurs

### Requêtes média

- ⭐ **[Seerr](https://seerr.dev)** — Portail de requêtes pour
  Jellyfin/Emby/Plex. Les utilisateurs demandent des films et des séries, Seerr
  parle à Sonarr/Radarr, s'authentifie auprès de Jellyfin et envoie des
  notifications Discord. Prend en charge les métadonnées TVDB (cohérentes avec
  Sonarr) et PostgreSQL en option.
- **[Wizarr](https://wizarr.dev)** — Système d'invitation et d'onboarding :
  envoie aux nouveaux utilisateurs un lien de configuration guidée (URL du
  serveur, applications, demande d'accès). Se marie bien avec Seerr si tu
  partages ta bibliothèque.

### Sous-titres et traitement média

- **[Tdarr](https://tdarr.io)** — Transcodage/remux automatisé pour gagner de la
  place et normaliser les formats. Accélération matérielle Intel QuickSync
  disponible (le rôle `core` installe déjà `intel-microcode`).

### Maintenance et nettoyage

- **[qbit_manage](https://github.com/StuffAnThings/qbit_manage)** — Entretien
  planifié de qBittorrent : supprime les fichiers orphelins (laissés par les
  upgrades de Sonarr/Radarr), tague les torrents sans hardlink, retire les
  torrents non enregistrés, applique des limites de partage par
  catégorie/tracker. Compatible avec le stack : se connecte à `gluetun:8080` et
  a besoin du dossier de téléchargements monté.
- **[qbt-orphaned-downloads](https://github.com/JakeWharton/qbt-orphaned-downloads)**
  — Alternative légère : tague uniquement les torrents dont les fichiers n'ont
  pas de hardlink en dehors du dossier de téléchargements (sans suppression).
- **[Unpackerr](https://unpackerr.zip)** — Extrait automatiquement les archives
  pour que Sonarr/Radarr puissent importer les releases compressées.

### Bibliothèque et statistiques

- **[Jellystat](https://github.com/CyferShepard/Jellystat)** — Statistiques de
  visionnage façon Tautulli pour Jellyfin (qui a regardé quoi, quand, et depuis
  où).
- **[Maintainerr](https://github.com/Maintainerr/Maintainerr)** — Nettoyage des
  médias vus/inactifs basé sur des règles.
- **[Tunarr](https://tunarr.com)** — Crée des chaînes TV en direct à partir de
  la bibliothèque pour le Live TV de Jellyfin. Alternatives : ErsatzTV,
  Threadfin (pour les sources IPTV).

### Monitoring et infrastructure

- ⭐ **[Uptime Kuma](https://uptime.kuma.pet)** — Monitoring de disponibilité
  de tous les endpoints (Jellyfin, Seerr, *arrs) avec alertes Discord.
- **[Scrutiny](https://github.com/AnalogJ/scrutiny)** — Tableau de bord de santé
  des disques SMART ; utilise `smartmontools`, déjà installé par le rôle `core`.
- **[Authentik](https://goauthentik.io)** /
  **[Authelia](https://www.authelia.com)** — SSO / forward-auth devant Traefik
  pour les applications web. À combiner avec le plugin SSO Jellyfin pour un
  login unique.
- **[Notifiarr](https://notifiarr.com)** — Notifications Discord pour les
  événements *arr (grab, import, problèmes de santé). Optionnel : Diun couvre
  déjà les alertes de mise à jour, et Seerr notifie nativement les requêtes.

## Plugins Jellyfin

- ⭐ **Intro Skipper** — Détecte et saute les intros/génériques. Le plugin
  indispensable. ([dépôt](https://github.com/intro-skipper/intro-skipper))
- **JellyBridge** — Parcourt et demande des médias depuis l'interface Jellyfin
  directement dans Seerr.
  ([dépôt](https://github.com/kinggeorges12/JellyBridge))
- **TMDb Box Sets** — Collections automatiques de films.
- **Trakt** — Scrobble de la lecture vers Trakt.
- **Open Subtitles** — Recherche/téléchargement de sous-titres dans Jellyfin.
- **Playback Reporting** — Statistiques détaillées de visionnage.
- **Reports** — Rapports sur la bibliothèque et l'utilisation.
- **Newsletter** — E-mails/messages Discord périodiques « récemment ajouté ».
- **Jellyfin Enhanced** — Améliorations UI/qualité de vie (vérifier la
  compatibilité des versions).
- **SSO (OpenID)** — Connexion via Authentik/Authelia si tu ajoutes un SSO.
- ~~Jellyscrub~~ — Obsolète : les aperçus trickplay/scrub sont natifs depuis
  Jellyfin 10.9.

> ⚠️ **Jellyfin 12** est sorti récemment et les plugins communautaires sont
> parfois en retard sur les versions majeures. Le rôle `jellyfin` suit
> actuellement `latest` ; si tu dépends des plugins, envisage d'épingler
> `jellyfin_image_version`.

## Clients

- **[Streamyfin](https://github.com/streamyfin/streamyfin)** — Client mobile
  moderne.
- **[Findroid](https://github.com/jarnedemeulemeester/findroid)** — Client
  Android.
- **[Wholphin](https://github.com/damontecres/Wholphin)** — Client Android TV.
- **[Swiftfin](https://github.com/jellyfin/Swiftfin)** — Client iOS/tvOS.
- **[Finamp](https://github.com/jmshrv/finamp)** /
  **[Symfonium](https://symfonium.app)** — Clients musique.
- **[Feishin](https://github.com/jeffvli/feishin)** — Client musique desktop.

## Déjà couvert par le stack actuel

Pas besoin d'ajouter un équivalent de :

| Recommandation | Déjà présent |
| --- | --- |
| Recyclarr | Profilarr (profils de qualité / formats personnalisés) |
| cross-seed | QUI |
| Jackett / NZBHydra2 | Prowlarr |
| Watchtower / vérificateurs de mises à jour | Diun |
| Reverse proxy / certificats | Traefik |
| Dashboard | Homepage (la plupart des apps ci-dessus ont des widgets) |
| Gestion des sous-titres | Bazarr |
| Métriques / monitoring serveur | Beszel |

## Priorités

1. **Uptime Kuma** — savoir quand un service est down, avec alertes Discord.

Ajoute **Wizarr** si d'autres personnes utilisent ton serveur.

Les nouvelles applications suivent le modèle Ansible existant
(`ansible/roles/<app>/` + entrée dans `lyoko.yml`). Les clés API (Jellyfin,
Sonarr, Radarr, …) sont des variables `group_vars`.

---

[← Retour à la référence](index.md)
