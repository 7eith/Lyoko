---
title: Obsidian — Sync et chiffrement
description: Synchroniser deux vaults Obsidian avec LiveSync, CouchDB, E2EE et Path Obfuscation, sans miroir serveur.
tags:
  - obsidian
  - livesync
  - couchdb
  - encryption
---

# Obsidian — Sync et chiffrement

Self-hosted LiveSync synchronise deux vaults Obsidian séparées via CouchDB.
Chaque vault a sa propre base, sa propre passphrase E2EE et son propre Setup URI.
Le serveur ne conserve aucun fichier Markdown en clair.

## Architecture

```text
Vault « perso »   ──E2EE + Path Obfuscation──> CouchDB `obsidian-perso`
Vault « projet »  ──E2EE + Path Obfuscation──> CouchDB `obsidian-projet`
```

- Un seul CouchDB, deux bases.
- Aucun conteneur `livesync-cli`, aucun miroir `/lyoko/obsidian`, aucun Quartz.
- CouchDB ne reçoit que des chunks chiffrés. Avec Path Obfuscation, les
  chemins et les noms de fichiers sont chiffrés eux aussi.
- Les fichiers restent en clair sur les appareils, car Obsidian doit pouvoir
  les lire. Le chiffrement du disque (LUKS, FileVault, FBE Android) protège
  les appareils au repos.

## Prérequis

- Le rôle `livesync` (câblé dans `ansible/lyoko.yml`).
- Un enregistrement DNS pour `sync.<domaine>`.
- Les secrets dans `ansible/group_vars/all.yml` :
  - `livesync_admin_password` — mot de passe admin CouchDB ;
  - `livesync_couchdb_secret` — secret de cookie CouchDB.
- Les vaults dans `livesync_vaults`.
- Obsidian desktop et, si besoin, Android avec le plugin
  **Self-hosted LiveSync**.

Générer les secrets :

```sh
openssl rand -base64 32   # livesync_admin_password
openssl rand -hex 32      # livesync_couchdb_secret
```

`group_vars/all.yml` est ignoré par Git. Ne le commit jamais.

## 1. Déclarer les deux vaults

Dans `ansible/group_vars/all.yml` (ou `group_vars/example.yml` pour un nouveau
déploiement) :

```yaml
livesync_vaults:
  - name: "perso"
    database: "obsidian-perso"
  - name: "projet"
    database: "obsidian-projet"
```

- `name` est le nom de la vault Obsidian. C'est une variable : change-la pour
  renommer la vault.
- `database` est la base CouchDB associée. Les noms de base doivent commencer
  par une lettre minuscule et ne contenir que des minuscules, des chiffres et
  `_ $ ( ) + -`.
- Une vault = une base. Ne mets jamais deux vaults dans la même base.
- Le rôle crée les bases, mais **ne crée pas** les vaults Obsidian et **ne
  configure pas** l'E2EE : cela se fait dans le plugin, sur chaque appareil.

## 2. Déployer CouchDB et les deux bases

```sh
cd ansible
ansible-playbook lyoko.yml -K -i inventory --tags livesync
```

Le rôle :

- crée ou met à jour le conteneur `livesync-couchdb` ;
- applique la configuration CORS/TLS ;
- provisionne chaque base listée dans `livesync_vaults`.

Vérifier :

```sh
docker logs -f livesync-couchdb
read -r -s -p "CouchDB password: " COUCHDB_PASSWORD; echo
curl -fsS -u "obsidian:${COUCHDB_PASSWORD}" https://sync.seith.online/
```

Une réponse valide contient `"couchdb":"Welcome"`.

## 3. Configurer la vault « perso »

1. Créer ou ouvrir la vault `perso` dans Obsidian.
2. Installer et activer **Self-hosted LiveSync**.
3. **Remote Configuration** :
   - **URI** : `https://sync.seith.online`
   - **Database** : `obsidian-perso`
   - **Username** : `obsidian`
   - **Password** : `livesync_admin_password`
4. **Privacy & Encryption** :
   - activer **End-to-End Encryption** ;
   - saisir une passphrase longue et **unique** pour cette vault ;
   - laisser **Encryption Algorithm** sur `v2` ;
   - vérifier **Independent ID derivation** et sauvegarder le code
     `sls-id-v1:...` (voir la sous-section ci-dessous) ;
   - activer **Path Obfuscation**.
5. Lancer **Check database configuration**, puis la première synchronisation.
6. Garder Obsidian ouvert jusqu'à la fin de la réplication initiale.

> La passphrase E2EE et le code de récupération ne se stockent pas dans Git.
> Garde-les dans un gestionnaire de mots de passe.

### Independent ID derivation : la clé d'ID

Ce réglage crée une clé **distincte de la passphrase E2EE**. Elle sert à
calculer :

- les IDs des chunks chiffrés ;
- les IDs des documents de métadonnées quand **Path Obfuscation** est actif.

Sans cette clé (mode historique), ces IDs sont dérivés de la passphrase E2EE :
changer la passphrase change alors les IDs et impose une reconstruction.

#### Nouvelle vault

1. Active d'abord **End-to-End Encryption** et saisis la passphrase.
2. Dans **Independent ID derivation**, garde **Generate a random ID key**.
   C'est le choix par défaut quand E2EE est activé sur une nouvelle vault.
3. Clique sur **Show current recovery code**.
4. Copie le code `sls-id-v1:...` dans le gestionnaire de mots de passe, avec un
   libellé du type `livesync-perso-id-key`.
5. Active **Path Obfuscation** avant la première synchronisation.

#### Ajouter un autre appareil

- Le plus simple : importer le **Setup URI** de la vault. Il transporte la clé
  d'ID, protégée par la passphrase du Setup URI.
- En configuration manuelle : **Set an ID key → Import an ID recovery code**,
  puis coller le code `sls-id-v1:...`.
- Avec Path Obfuscation, ne jamais choisir **Generate a random ID key** sur un
  appareil qui rejoint une vault existante : la clé serait différente et les
  documents existants ne seraient pas retrouvés.

#### Changer la clé plus tard

Sur une vault qui a déjà synchronisé avec Path Obfuscation, changer la clé
d'ID change les IDs des documents. Il faut alors :

1. sauvegarder la vault et la base CouchDB ;
2. mettre à jour tous les appareils avec la même clé ;
3. lancer une reconstruction (**Rebuild**) depuis la vault de référence ;
4. faire un **Fetch** sur les autres appareils avant de reprendre la sync.

Pour les deux nouvelles vaults, fais-le avant la première synchronisation :
aucune reconstruction n'est nécessaire.

#### Choix de la source

- **Generate a random ID key** : recommandé. Clé imprévisible, à sauvegarder
  via le code de récupération.
- **Derive from current E2EE passphrase** : garde les IDs stables si tu changes
  la passphrase, mais ne sépare pas la passphrase des IDs. Moins intéressant
  pour l'isolation.
- **Enter an ID source** : tu fournis une phrase longue et aléatoire. Elle est
  transformée en clé et ne peut plus être affichée ; sauvegarde le code de
  récupération après application.

Chaque vault doit avoir sa propre clé d'ID. Ne réutilise pas le code de
`perso` dans `projet`.

| Secret | Rôle |
| --- | --- |
| Mot de passe admin CouchDB | Accès au serveur CouchDB. |
| Passphrase E2EE | Chiffrement du contenu des notes. |
| Code `sls-id-v1:...` | Dérivation des IDs des chunks et des métadonnées. |
| Passphrase du Setup URI | Protection du Setup URI exporté. |

Ces quatre secrets sont différents. Le code d'ID ne permet pas de déchiffrer
les notes : il sert uniquement à calculer leurs identifiants.

## 4. Configurer la vault « projet »

Même procédure, avec :

- **Database** : `obsidian-projet` ;
- une **autre passphrase E2EE** ;
- son propre code de récupération.

Les deux vaults ont des réglages de plugin séparés. Modifier l'une ne modifie
pas l'autre.

## 5. Ajouter un autre appareil

Depuis la vault déjà configurée :

1. **Copy Setup URI** (le libellé dépend de la version du plugin).
2. Définir une passphrase pour le Setup URI. C'est une passphrase différente
   de l'E2EE.
3. Sur le nouvel appareil, importer le Setup URI avec **Setup → Import setup
   URI**, puis choisir **Join this device** (ou l'équivalent).
4. Garder Obsidian ouvert pendant la première synchronisation.

Chaque vault a son propre Setup URI. Ne réutilise jamais celui de l'autre
vault.

## 6. Android

1. Installer Obsidian depuis le Play Store.
2. Activer les plugins communautaires et installer **Self-hosted LiveSync**.
3. Importer le Setup URI de la vault, ou saisir manuellement l'URL, la base,
   l'utilisateur, le mot de passe et la passphrase E2EE.
4. Garder Obsidian ouvert jusqu'à la fin de la première réplication.
5. La barre de statut affiche l'état de LiveSync (⏹️ arrêté, 💤 en attente,
   ⚡️ synchronisation, ⚠️ erreur).

Pour deux vaults, répéter l'opération dans chaque vault. Ne pas activer
Obsidian Sync, iCloud, Syncthing ou un autre outil de synchronisation sur les
mêmes dossiers.

## 7. Chiffrement : ce qui est protégé

| Donnée | Protection |
| --- | --- |
| Contenu des notes et pièces jointes | E2EE V2 (AES-256-GCM + HKDF) |
| Noms, chemins et extension `.md` dans CouchDB | Path Obfuscation |
| Fichiers `.md` sur le serveur | Aucun : il n'y a plus de miroir serveur |
| Fichiers `.md` sur les appareils | Chiffrement du disque (LUKS, FileVault, FBE) |
| Sauvegardes | restic/borg chiffrés |

CouchDB voit encore le nombre de documents, la taille des ciphertexts, les
dates de révision et les adresses IP. L'E2EE ne protège pas contre un appareil
compromis, un plugin malveillant ou une passphrase faible.

## 8. Vérifier

```sh
docker ps --format '{{.Names}}'
```

Ne doit plus afficher `quartz` ni `livesync-cli`.

```sh
find /lyoko -name '*.md' -print
```

Ne doit retourner aucun fichier de vault. Les seuls Markdown éventuels sont
ceux du dépôt, hors de `/lyoko`.

Dans CouchDB, un document de métadonnées doit ressembler à :

```json
{
  "_id": "f:...",
  "path": "/\\:%=...",
  "e_": true
}
```

## 9. Supprimer l'ancien Quartz et le miroir

Le playbook de nettoyage supprime les conteneurs `quartz` et `livesync-cli`,
leurs images et les dossiers `/lyoko/apps/quartz`, `/lyoko/apps/livesync/cli`
et `/lyoko/obsidian`.

```sh
cd ansible
ansible-playbook cleanup-legacy.yml -K -i inventory
```

Il demande une confirmation explicite. Sauvegarde d'abord la vault et la base
CouchDB. Supprimer aussi l'enregistrement DNS `notes.<domaine>` et le lien
correspondant dans Homepage.

## Dépannage

| Problème | Piste |
| --- | --- |
| `401 Unauthorized` | Vérifier `livesync_admin_password` et relancer le rôle. |
| Erreur CORS dans Obsidian | Vérifier le middleware `livesync-cors` et `livesync.ini`. |
| La base n'existe pas | `docker logs livesync-couchdb` ; vérifier `livesync_vaults` ; relancer `--tags livesync`. |
| Import du Setup URI échoue | URI expiré ou mauvaise passphrase ; générer un nouvel URI. |
| Base verrouillée / corrompue | Utiliser **Unlock** ou **Reset synchronisation** dans le plugin. |
| Les deux vaults se mélangent | Vérifier que chaque plugin pointe vers sa propre base. |
| Un fichier n'arrive pas | Vérifier la base, les filtres et la fin de la réplication. |

## Variables

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `livesync_vaults` | `perso`, `projet` | Liste des vaults et de leurs bases. |
| `livesync_vaults[*].name` | — | Nom de la vault Obsidian. |
| `livesync_vaults[*].database` | — | Base CouchDB associée. |
| `livesync_admin_password` | — | Mot de passe admin CouchDB. |
| `livesync_couchdb_secret` | — | Secret de cookie CouchDB. |
| `livesync_domain` | `sync` | Sous-domaine CouchDB. |
| `livesync_cors_origins` | origines Obsidian | Origines autorisées par CORS. |

## Voir aussi

- [Plusieurs vaults](multi-vault.md)
- [Accueil de la documentation](../index.md)
