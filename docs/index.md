---
title: Lyoko Docs
description: Guides, notes et retours d'expérience sur l'infrastructure self-hosted Lyoko.
tags:
  - accueil
  - documentation
---

# Bienvenue sur Lyoko Docs

> Un labo self-hosted, documenté simplement.

Ce dépôt rassemble les guides d'installation, les astuces et les notes de mon
infrastructure. Les pages sont écrites en Markdown dans le dossier `docs/` et
versionnées avec le code. Elles ne sont plus publiées sur un site public.

## Démarrer ici

| Je veux… | Page |
| --- | --- |
| Synchroniser Obsidian sans Obsidian Sync | [Obsidian — Sync et chiffrement](obsidian/) |
| Comprendre les deux vaults chiffrées | [Guide complet](obsidian/sync.md) |
| Ajouter ou renommer une vault | [Plusieurs vaults](obsidian/multi-vault.md) |
| Éviter de dupliquer les fichiers *arr | [Hardlinks Sonarr / Radarr / qBittorrent](guides/arr-hardlinks.md) |
| Trouver des idées pour le stack | [Ajouts recommandés](reference/stack-recommendations.md) |

## Le stack en un coup d'œil

- **Obsidian** — deux vaults synchronisées en E2EE avec LiveSync + CouchDB.
- **Médias** — Jellyfin, Sonarr, Radarr, Lidarr, Bazarr, Prowlarr,
  qBittorrent.
- **Infrastructure** — Docker, Traefik, Cloudflare, Ansible, Homepage.
- **Monitoring** — Beszel et Diun.

## Parcourir la documentation

### Obsidian

Tout ce qu'il faut pour retrouver ses notes sur plusieurs appareils, sans
stockage en clair sur le serveur.

- [Vue d'ensemble](obsidian/)
- [Guide complet : sync et chiffrement](obsidian/sync.md)
- [Plusieurs vaults](obsidian/multi-vault.md)

### Guides

Des procédures concrètes, testées sur Lyoko.

- [Hardlinks Sonarr / Radarr / qBittorrent](guides/arr-hardlinks.md)

### Référence

Les choix techniques, les idées d'évolution et les notes de veille.

- [Ajouts recommandés au stack](reference/stack-recommendations.md)

## Comment cette documentation est organisée

```text
docs/ (dépôt Git) ── commit ──> historique versionné
```

1. Une page est ajoutée ou modifiée dans `docs/`.
2. Elle est relue et commitée avec le reste du dépôt.
3. Elle reste privée : aucun site public ne la sert.

> Aucune synchronisation Obsidian ni aucun conteneur ne copie `docs/`. La
> documentation du dépôt et les vaults Obsidian sont deux ensembles séparés.

> Les commandes de ce site sont prévues pour mon labo. Adapte les chemins, les
> domaines et les identifiants à ton environnement avant de les réutiliser.
