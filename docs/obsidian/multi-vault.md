---
title: Plusieurs vaults Obsidian
description: Configurer, renommer ou ajouter des vaults synchronisées et chiffrées sur Lyoko.
tags:
  - obsidian
  - livesync
  - couchdb
  - encryption
  - multi-vault
---

# Plusieurs vaults Obsidian

Lyoko est configuré pour deux vaults, mais le rôle accepte n'importe quelle
liste. Le principe :

> **Une vault = une base CouchDB = une passphrase E2EE = un Setup URI.**

Un seul conteneur CouchDB suffit. Chaque vault a sa propre base, ses propres
réglages de plugin et ses propres secrets.

## 1. Configuration actuelle

Dans `ansible/group_vars/all.yml` :

```yaml
livesync_vaults:
  - name: "perso"
    database: "obsidian-perso"
  - name: "projet"
    database: "obsidian-projet"
```

| Champ | Rôle |
| --- | --- |
| `name` | Nom logique de la vault, utilisé dans les messages Ansible. |
| `database` | Base CouchDB associée, créée et initialisée par le rôle. |

Le rôle vérifie que les noms et les bases sont uniques, et que chaque base
respecte `^[a-z][a-z0-9_$()+-]*$`.

> `name` ne renomme pas le dossier de la vault sur ton disque et ne renomme pas
> la base CouchDB. C'est un libellé de configuration. Pour renommer la vault
> dans Obsidian, utilise l'interface d'Obsidian ; pour changer la base, change
> `database` et reconfigure le plugin.

## 2. Déployer ou mettre à jour

```sh
cd ansible
ansible-playbook lyoko.yml -K -i inventory --tags livesync
```

Le rôle :

- crée ou met à jour le conteneur `livesync-couchdb` ;
- applique la configuration CORS/TLS ;
- provisionne chaque base de `livesync_vaults` ;
- ne crée pas les vaults Obsidian et ne configure pas l'E2EE.

Retirer une entrée de `livesync_vaults` **ne supprime pas** la base CouchDB.
C'est volontaire : une erreur de configuration ne doit pas effacer des notes.
La suppression d'une base reste une opération manuelle.

## 3. Renommer une vault

### 3.1 Renommer seulement le libellé

Change `name` dans `livesync_vaults`, puis relance le rôle. La base et le plugin
ne changent pas. C'est utile si tu veux garder la même base mais un nom plus
clair dans la configuration.

### 3.2 Changer le nom de la vault dans Obsidian

1. Ferme Obsidian.
2. Renomme le dossier de la vault sur le disque.
3. Rouvre le dossier renommé dans Obsidian.
4. Le plugin LiveSync garde sa configuration : la base ne change pas.

### 3.3 Changer la base CouchDB

Changer `database` crée une nouvelle base, vide. Il faut ensuite :

1. modifier la base dans la configuration distante du plugin ;
2. refaire la première synchronisation ;
3. supprimer l'ancienne base manuellement, après vérification.

Pour une vault qui contient déjà des notes, préfère garder la même base et
changer seulement `name`.

## 4. Ajouter une troisième vault

Ajoute une entrée à la liste :

```yaml
livesync_vaults:
  - name: "perso"
    database: "obsidian-perso"
  - name: "projet"
    database: "obsidian-projet"
  - name: "docs"
    database: "obsidian-docs"
```

Puis :

```sh
cd ansible
ansible-playbook lyoko.yml -K -i inventory --tags livesync
```

Enfin, dans la nouvelle vault Obsidian :

1. installer **Self-hosted LiveSync** ;
2. pointer vers `https://sync.<domaine>`, base `obsidian-docs` ;
3. activer **E2EE V2** avec une passphrase **distincte** ;
4. vérifier **Independent ID derivation** : garder **Generate a random ID key**,
   puis sauvegarder le code `sls-id-v1:...` ;
5. activer **Path Obfuscation** si les noms de fichiers sont sensibles ;
6. lancer la première synchronisation.

Chaque vault supplémentaire ajoute une passphrase, un Setup URI et un code de
récupération à gérer. C'est le vrai coût d'une vault de plus.

## 5. Ce que le serveur voit

| Donnée | Visible par CouchDB |
| --- | --- |
| Contenu des notes | Non (E2EE V2) |
| Noms et chemins des fichiers | Non (Path Obfuscation) |
| Nombre de documents et taille | Oui |
| Dates de révision et adresses IP | Oui |

Le compte admin CouchDB peut lire toutes les bases, mais il ne peut pas
déchiffrer les notes sans la passphrase E2EE. Pour un cloisonnement plus
strict, crée un utilisateur CouchDB par vault et ajoute-le aux `members` de la
base.

Recommandations :

- une passphrase E2EE par vault, jamais réutilisée ;
- une clé d'ID indépendante par vault, avec son code `sls-id-v1:...` ;
- un Setup URI par vault ;
- les passphrases et codes de récupération dans un gestionnaire de mots de
  passe, pas dans Git ;
- ne jamais activer deux outils de synchronisation sur le même dossier.

## 6. Checklist

- [ ] entrée ajoutée ou modifiée dans `livesync_vaults` ;
- [ ] noms et bases uniques ;
- [ ] rôle `livesync` relancé sans erreur ;
- [ ] base visible dans CouchDB ;
- [ ] plugin LiveSync configuré avec la bonne base ;
- [ ] E2EE V2 activé avec une passphrase distincte ;
- [ ] clé d'ID indépendante générée et code `sls-id-v1:...` sauvegardé ;
- [ ] Path Obfuscation activé si nécessaire ;
- [ ] code de récupération sauvegardé ;
- [ ] première synchronisation terminée ;
- [ ] sauvegarde CouchDB vérifiée.

## Voir aussi

- [Obsidian — Sync et chiffrement](sync.md)
- [Accueil de la documentation](../index.md)
