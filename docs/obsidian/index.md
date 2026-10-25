---
title: Obsidian
description: Synchronisation auto-hébergée et chiffrée de deux vaults Obsidian avec LiveSync et CouchDB.
tags:
  - obsidian
  - livesync
  - couchdb
  - encryption
---

# Obsidian

Obsidian Sync est pratique, mais payant et fermé. Lyoko héberge à la place
[Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) avec CouchDB.

Deux vaults séparées sont synchronisées :

| Vault | Base CouchDB | Chiffrement |
| --- | --- | --- |
| `perso` | `obsidian-perso` | E2EE V2 + Path Obfuscation |
| `projet` | `obsidian-projet` | E2EE V2 + Path Obfuscation |

Le nom des vaults et des bases est configurable dans `livesync_vaults`. Chaque
vault a sa propre passphrase E2EE et son propre Setup URI.

> Le serveur ne conserve **aucun fichier Markdown en clair**. CouchDB ne reçoit
> que des données chiffrées, et les chemins sont eux aussi chiffrés par Path
> Obfuscation. Il n'y a plus de site public ni de miroir serveur.

## Choisir son guide

| Besoin | Page |
| --- | --- |
| Installer la synchronisation et activer le chiffrement | [Guide complet](sync.md) |
| Renommer les vaults ou en ajouter une | [Plusieurs vaults](multi-vault.md) |
| Comprendre l'architecture | [Architecture](sync.md#architecture) |
| Résoudre un problème | [Dépannage](sync.md#dépannage) |

## En bref

1. Déclarer les vaults dans `livesync_vaults`.
2. Déployer le rôle : `ansible-playbook lyoko.yml -K -i inventory --tags livesync`.
3. Dans chaque vault Obsidian, installer **Self-hosted LiveSync**, pointer le
   plugin vers sa base CouchDB, puis activer **E2EE V2** et **Path
   Obfuscation** avec une passphrase distincte.
4. Laisser la première synchronisation se terminer avant d'ajouter un autre
   appareil.

## Architecture

```text
Vault « perso »   ── E2EE V2 + Path Obfuscation ──> CouchDB `obsidian-perso`
Vault « projet »  ── E2EE V2 + Path Obfuscation ──> CouchDB `obsidian-projet`

Obsidian desktop / Android
  └─ LiveSync ── HTTPS 443 ──> sync.<domaine> ──> CouchDB
```

- Un seul conteneur CouchDB, une base par vault.
- Aucun conteneur `livesync-cli`, aucun miroir `/lyoko/obsidian`, aucun Quartz.
- Les fichiers restent en clair sur les appareils, protégés par le chiffrement
  du disque. C'est inévitable : Obsidian doit pouvoir lire le Markdown.
- La documentation du dépôt (`docs/`) reste dans Git. Elle n'est plus publiée
  ni copiée dans une vault.
