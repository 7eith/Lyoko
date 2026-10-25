---
title: Hardlinks Sonarr / Radarr / qBittorrent
description: Importer les téléchargements dans la bibliothèque sans dupliquer les fichiers sur le disque.
tags:
  - arr
  - qbittorrent
  - jellyfin
  - stockage
---

# Hardlinks Sonarr / Radarr / qBittorrent

Objectif : quand Sonarr ou Radarr importe un téléchargement, il doit créer un
**hardlink** dans `/data/media` au lieu de copier le fichier. Un seul fichier
sur le disque, deux chemins, le seeding et la bibliothèque en même temps, sans
espace dupliqué.

## Pourquoi ça fonctionne déjà sur Lyoko

- Tout est sur le même système de fichiers (`/lyoko`).
- Les conteneurs partagent un même point de montage parent :
  - Sonarr / Radarr : `/lyoko/alexandria` → `/data`
  - qBittorrent : `/lyoko/alexandria/torrents` → `/data/torrents`
  - Jellyfin : `/lyoko/alexandria/media` → `/data/media`
- PUID/PGID = 1000 partout.

Un hardlink est impossible entre deux systèmes de fichiers. Comme les chemins
sont identiques dans tous les conteneurs, **aucun Remote Path Mapping n'est
nécessaire**.

---

## 1. qBittorrent

**Réglages (icône engrenage) → Downloads**

| Champ | Valeur |
|---|---|
| Default save path | `/data/torrents` |
| Keep incomplete torrents in | `/data/torrents/incomplete` |
| Append `.!qB` extension to incomplete files | ✅ (par défaut) |

**Catégories** (clic droit sur *Categories* dans la barre latérale → *Add
category…*) :

| Catégorie | Chemin de sauvegarde |
|---|---|
| `tv` | `/data/torrents/tv` |
| `movies` | `/data/torrents/movies` |

> ⚠️ Ne jamais activer une option « supprimer les fichiers » à la fin du
> téléchargement. Le fichier source doit rester pour le seeding : la copie de la
> bibliothèque est un hardlink vers ce fichier.

---

## 2. Sonarr

| Réglage | Chemin dans l'interface | Valeur |
|---|---|---|
| Hardlinks | Settings → **Media Management** → *File Management* → **Use Hardlinks instead of Copy** | ✅ |
| Dossier racine | Settings → **Media Management** → **Root Folders** → *Add Root Folder* | `/data/media/tv` |
| Client de téléchargement | Settings → **Download Clients** → **+** → *qBittorrent* | Hôte `gluetun`, port `8080`, catégorie `tv` |
| Supprimer après import | Settings → **Download Clients** → *Completed Download Handling* → **Remove** | ✅ (voir la note sur le seeding) |
| Remote path mapping | Settings → **Download Clients** → *Remote Path Mapping* | laisser vide |

---

## 3. Radarr

| Réglage | Chemin dans l'interface | Valeur |
|---|---|---|
| Hardlinks | Settings → **Media Management** → *File Management* → **Use Hardlinks instead of Copy** | ✅ |
| Dossier racine | Settings → **Media Management** → **Root Folders** → *Add Root Folder* | `/data/media/movies` |
| Client de téléchargement | Settings → **Download Clients** → **+** → *qBittorrent* | Hôte `gluetun`, port `8080`, catégorie `movies` |
| Supprimer après import | Settings → **Download Clients** → *Completed Download Handling* → **Remove** | ✅ (voir la note sur le seeding) |
| Langue des métadonnées | Settings → **UI** → *Movie Info Language* | `French` (métadonnées uniquement) |
| Remote path mapping | Settings → **Download Clients** → *Remote Path Mapping* | laisser vide |

> ⚠️ L'hôte du client de téléchargement est `gluetun`, **pas** `qbittorrent` :
> qBittorrent partage le namespace réseau de gluetun
> (`network_mode: container:gluetun`) et n'a donc pas sa propre entrée DNS
> Docker. C'est `gluetun` qui expose le port 8080.

### Seeding

- **Remove = ON** → après l'import, Sonarr/Radarr retirent le torrent de
  qBittorrent. Le hardlink de la bibliothèque reste, le seeding s'arrête, et le
  fichier source reste dans `/data/torrents` jusqu'au nettoyage.
- **Remove = OFF** → qBittorrent continue à seeder selon ses limites
  (Settings → BitTorrent → *Upload ratio limiting* / *Seeding time*). Les deux
  chemins ne consomment pas deux fois l'espace : c'est le même fichier sur le
  disque.

---

## 4. Vérifier qu'un hardlink existe

Sur le serveur :

```sh
stat -c '%i %h %n' \
  "/lyoko/alexandria/torrents/tv/File.mkv" \
  "/lyoko/alexandria/media/tv/Series/Season 01/File.mkv"
```

Même **inode** et compteur de liens **2** = hardlink. Des inodes différents
signifient que le fichier a été copié : revérifie les réglages ci-dessus.

Autre méthode :

```sh
find /lyoko/alexandria/media -samefile "/lyoko/alexandria/torrents/tv/File.mkv"
```

---

## 5. Pièges courants

- Deux montages séparés (`/downloads` + `/media`) → `Invalid cross-device
  link` ; Sonarr/Radarr copient au lieu de lier.
- Torrents et médias sur deux partitions différentes → hardlink impossible.
- Client de téléchargement configuré avec `qbittorrent:8080` → le nom ne
  résout pas ; utiliser `gluetun:8080`.
- Remote Path Mapping configuré alors que les chemins sont identiques → casse
  les imports ; laisser vide.

---

[← Retour aux guides](index.md)
